# Changelog

## 0.5.2

- Build NeoHub fork commit 308d51b https://github.com/lurisin/NeoHub/compare/24e2f03..308d51b
- Fixed: Panel Config showed zones on the wrong partition. NeoHub read the zone map (sections [201] and up) with the bits of each byte in reverse, so it could show zones 17, 18 and 19 without a partition although they had one. It also wrote the map in reverse: taking zone 20 off a partition took zone 21 off instead, and zone 20 stayed on it. Reading and writing are corrected together, with the fix of upstream NeoHub (its pull request 65)
- Fixed: the partition enable setting (section [200]) is one byte for all partitions, not one byte for each. Partitions 2 and up showed values that belong to the zone map, and changing the status of a partition could change the others (upstream pull request 68)
- **Do not change zones or partitions on Panel Config with 0.5.1 or older.** If you did, press **Read Panel** after the update and check the partitions of all zones and the status of all partitions: the panel may have got the wrong ones, and the update does not correct them
- Panel Config changes a setting only when the panel still has the values that the page showed. Before the first write of a save, NeoHub reads everything that the save changes again, also for **Load**. When the partitions of a zone change, it also checks that the zone is still on the other partitions that the page showed, and that the same partitions are enabled. When something differs (a change at the keypad or in another browser tab, a read that the panel did not answer) nothing is written: press **Read Panel** and make the change again. A change of the partitions of a zone takes a few seconds longer
- A zone that moves to another partition is added there before it is taken off the old one. When the panel refuses the first step, the second is left out, so the zone is never without a partition
- A write that the panel refuses is no longer shown as saved. When a save cannot start, the edit window stays open and says why: the panel refuses programming mode or does not answer, NeoHub is still busy with the panel, or the panel was read again or must be read again first. After a later failure the window closes. The page then shows what the panel accepted, and a red message says what failed and what was written. The message stays until it is closed, the panel is read or another page is opened. Closing a window before its save has started drops the save
- When the panel does not answer a command of a read or a save on Panel Config within 8 seconds, the page says so and leaves programming mode instead of waiting without end. After a write without an answer the panel must be read again before anything else can be changed. A **Read Panel** that fails keeps the values of the last read
- **Load** writes only the changes that its window lists, and shows them in full. A file from a panel with another number of zones or partitions is refused. **Preview Only** is marked on the page and in the printout: nothing can be written or saved from a preview until **Read Panel**
- Configuration files saved by older versions load with the right zones and partitions. A file without the data of a section is refused. A configuration that was not read completely is marked and is not saved to a file. A file that an older version saved after such a read cannot be recognised: check the differences before writing it to the panel
- WebSocket clients: the `partitions` of a zone follow the corrected zone map, which NeoHub reads when the panel connects and only with the installer code in the connection settings. A change on Panel Config reaches them at the next connect, as before. `full_state` can now list partitions that were missing, and no longer lists a partition that is not enabled but was shown because of the wrong read. The format of the messages does not change, and no change in the DSC Neo integration is needed: v1.5.0 is still the matching version
- Not yet run on a real panel. The bit order of the zone map was confirmed with messages of one PowerSeries Neo panel; writing was tested only with a simulated panel. If the panel does not answer a read while it is in programming mode for a change, the change is refused and nothing is written

## 0.5.1

- Build NeoHub fork commit 24e2f03 https://github.com/lurisin/NeoHub/compare/c1102f9..24e2f03
- Alarm: the `status` is `triggered` while the siren of a partition that is armed, or in its entry delay, sounds; it changes in the same `partition_update` that turns `siren` on. So an entry delay that runs out goes from `pending` to `triggered` (in 0.5.0 it went back to the armed status). A disarm gives `disarmed`. When the siren stops and nobody disarms (the panel's bell time-out), `siren` turns off at once and the armed status of before comes back 2 s later: the panel reports the siren off a moment before the disarm that stopped it, and without the wait an armed status would show between `triggered` and `disarmed`. Before, the `status` was `triggered` only when NeoHub connected to a panel that was in alarm, and the partition stayed armed during a live alarm
- A partition that is disarmed keeps `disarmed` when its siren sounds (a fire key, for example), an alarm that does not sound the siren is not shown as `triggered`, and neither is a siren that starts during the exit delay: for those use `siren` and `keypad_alarm`, as before
- What automations may notice: `triggered` while the siren of an armed partition sounds (from `pending` when the entry delay runs out, where 0.5.0 went back to `armed_home` or `armed_away`), and a change from `triggered` back to the armed status about 2 s after the siren stopped when nobody disarmed. After a restart or a reconnect the status can be `triggered` with no new alarm while the panel still reports one. Check the automations that read the alarm state before updating
- No change in the integration is needed: every version maps `triggered`. The DSC Neo integration fork v1.5.0 is still the matching version
- Not included: the zone that caused an alarm. The zone alarm message (0x0840) and message 0x0813 are not decoded, so `triggered` follows the siren alone: if the panel sounds the siren of an armed partition for something that is not an alarm, that shows as `triggered` too
- Not yet run on a real panel. For `triggered` only one alarm was captured, the expiry of an entry delay, and it was replayed; what the panel reports when the siren stops by itself, and its alarm flag after that, were not seen
- Version 0.5.0 was briefly on this branch with NeoHub fork commit c1102f9, without this change; 0.5.1 replaces it

## 0.5.0

- Build NeoHub fork commit c1102f9 https://github.com/lurisin/NeoHub/compare/a40f98e..c1102f9
- Entry delay: NeoHub decodes the panel's entry delay message (0x0231) and reports the partition `status` `pending` while the entry delay runs. Before, the partition stayed `armed_away` or `armed_home` from the moment a delay door was opened until the disarm. The entry delay ends with a disarm, with the panel's message that the delay is over, or with any other status the panel reports; without one of its own the partition goes back to the armed status it had. If none of these comes, NeoHub ends the entry delay 10 s after the last duration the panel reported and logs a Warning
- Delay details: every partition in `full_state` and `partition_update` carries `delay_type` (`"exit"`, `"entry"` or `null`), `delay_seconds` (the last duration the panel reported; not a countdown), `delay_urgent` (the last seconds of the delay) and `delay_audible` (`true` or `false` for an exit delay; `null` for an entry delay, whose message does not say it, and while no delay runs). A change of these alone sends one `partition_update`. `full_state` lists the capability `partition_delay`
- Arming: the `status` is `arming` for the whole exit delay, and the armed status comes when the panel names the mode. Before, an arming showed the armed status for a moment at its start, and an arming with a code that the panel turned into Stay showed `armed_away` for a moment before `armed_home`. If the panel does not name the mode within 2 s after the exit delay ends, NeoHub uses the last mode the panel named for this arming, else `armed_away`, and logs a Warning
- Changed for arms without exit delay (Stay Instant, and any other arm the panel starts at once): the armed status is sent about 0.25 s after the panel's arm message, not at once. The panel sends the arm message first, and only the exit delay message after it tells that the partition is still arming, so NeoHub waits 250 ms for that message. The statuses and their order are the same as before
- What automations may notice: `pending` during the entry delay (a disarm then is a change from `pending` to `disarmed`); a change from `pending` back to `armed_home` or `armed_away` when the entry delay runs out and the alarm starts; no armed status for a moment at the start of an arming; a change from `arming` to `armed_home` when the panel turns an arming with a code into Stay (before: `armed_away`, then `armed_home`). Check the automations that read the alarm state before updating
- Arm and disarm events: a new message `arm_disarm` for every arm or disarm the panel reports, with `partition`, `action` (`disarm`, `arm_away`, `arm_home`, `arm_night`, `arm` for an arm message that names no mode, `other`), `mode` (the panel's mode name), `method` (`access_code`, `function_key` or `null`), `user` (the panel's user number, `null` when it reports none), `user_label` (that user's name, or `null`) and `time` (NeoHub's clock, UTC). The access code is never sent or logged. An arming with an exit delay gives two messages, because the panel reports it when the exit delay starts and again when it ends (with a code at the keypad `arm`, then the mode; with a one-touch key the mode both times). The messages are live only: none is sent for what the panel reports when it connects, so a reconnect is never reported as an arm or a disarm; arm and disarm messages of the panel's first burst are logged at Information. `partition_update` and `full_state` do not change with these messages. `full_state` lists the capability `arm_disarm_events`
- User names: after each connect to the panel NeoHub reads the user labels (the names set on the panel), without an access code, so `user_label` is known without opening the Users page. The read comes after the state has been sent to the clients and takes 30 s at most; the Users page and the trouble re-reads start when it is over. An event in the first seconds after a connect can carry `user` without `user_label`
- The DSC Neo integration fork v1.5.0 adds, per partition, a delay sensor (`exit` / `entry` / `none`, with `seconds`, `urgent` and `audible`) and an arm/disarm event entity (with `user`, `user_label`, `method` and `mode`). Update the integration first, then this app. Integration 1.4.0 and older keep working and show `pending`, but they log a warning "Unknown message type" with the whole message, user number and name included, for each `arm_disarm` message
- Not included: the `triggered` status for a live alarm. Detect alarms with `siren` and `keypad_alarm`, as before. The zone alarm message (0x0840) and message 0x0813 are not decoded
- Not yet run on a real panel: this version was tested with the message sequences captured from one PowerSeries Neo panel and with a simulated panel

## 0.4.0

- Build NeoHub fork commit a40f98e https://github.com/lurisin/NeoHub/compare/90bc9d2..a40f98e
- Trouble types: NeoHub decodes the panel's trouble detail messages. Every partition in `full_state` and `partition_update` carries `trouble_types`, the list of active troubles: `ac_failure`, `tamper` (cabinet tamper), `battery_disconnected`, `unknown_<A>_<B>_<C>` (in hex) for any other trouble the panel names, and `unknown`, always last, when the panel reports troubles that no trouble message explains (for example ones that were active before NeoHub connected). The list is the same on every partition whose `troubles` is true and `[]` otherwise; the names do not change in later versions. A new trouble now turns `troubles` on at once instead of at the next re-read. A restore never turns it off by itself: about 3 s after the last trouble is restored NeoHub reads the partition status again, and `troubles` turns off when a read reports no troubles (with a Trouble Refresh Interval of 0 there is no extra read, and the flag follows the troubles the panel names). `full_state` lists the capability `trouble_types`
- Keypad alarms: a keypad alarm (the F / A / P keys) is sent to WebSocket clients as a new message `keypad_alarm` with `partition`, `alarm_type` (`fire` for code 3, `unknown` for any other code, such as 9, which is not identified), the panel's raw `code` and `time` (NeoHub's clock, UTC), also for a partition the client does not know. An `unknown` keypad alarm is not a confirmed Auxiliary or Panic key press. Each session in `full_state` carries the last one as `last_keypad_alarm` (or `null`); it is kept in memory while the panel stays connected and is lost when the panel disconnects or NeoHub restarts. `full_state` lists the capability `keypad_alarms`
- Siren and alarm memory: every partition in `full_state` and `partition_update` carries `siren` (the partition's siren is sounding, from the panel's bell messages; any arm or disarm of the partition also turns it off, so a missed "off" cannot hide the next alarm) and `alarm_memory` (an alarm is in the partition's memory; DSC panels clear it at the next arming). The status re-reads now update the trouble flag, the siren and the alarm memory, still nothing else. `full_state` lists the capability `partition_siren_memory`
- A keypad alarm does not change the partition `status`: it stays `disarmed` or `armed_*`, and clients see no `triggered` for keypad or other alarms. Detect alarms with `keypad_alarm` and `siren`
- A change of `trouble_types`, `siren` or `alarm_memory` alone sends one `partition_update`; no change sends nothing. Decoded trouble, keypad alarm, bell and alarm memory messages are logged at Information. Their layouts are inferred from what one PowerSeries Neo panel sent and are not documented; a message that does not fit is logged at Information with its bytes and ignored
- Clearer rejection texts: `command_result` carries `code_kind` next to `code`: `"response"` when the panel rejected the command, `"nack"` when the panel interface refused it (the two numberings overlap with different meanings), `null` when there is no panel code (session not found, invalid request, no answer in time). `message` is a short English text, for example "Invalid access code", "Panel busy" or "Keypad locked out"; response code 1 reads "Partition not ready to arm" only for arm commands. Replies to commands without `request_id` are unchanged
- A NACK now carries its NACK code in `code` (it was `null`). The DSC Neo integration up to 1.3.0 does not read `code_kind`, so it shows a NACK 1 on an arm as "Partition not ready to arm" (the arm still fails; a working panel is not expected to send that NACK). Update NeoHub and the integration together
- Session takeover fix: when the panel opens a new connection before NeoHub notices that the old one is gone, the new connection now takes over the session ("Session replaced by a newer connection" in the log), keeps the partition and zone state and reads the panel status again; commands go to the new connection. Before, the teardown of the old connection removed the session: the panel stayed connected, but its state was gone and every command failed with "Session ... not found" until the next reconnect, which could be hours later
- Experimental FAP command (Fire / Auxiliary / Panic), off by default. **It raises a REAL alarm: the panel sounds it and reports it to the monitoring station.** The WebSocket message `activate_fap` (`session_id`, `partition`, `fap_type` `fire` / `auxiliary` / `panic` and `request_id`, all required) works only after **Allow FAP commands** is turned on and saved on NeoHub's Settings page (Application Settings, "Panel control"); while it is off, `activate_fap` is refused with "FAP commands are disabled in the NeoHub settings" and nothing is sent to the panel. Only the value saved in NeoHub's settings file counts. While it is on, every page of NeoHub's web UI shows a red banner and `full_state` lists the capability `fap`; NeoHub sends a new `full_state` when the setting changes. The command is sent once and never retried; with no answer the reply is "No answer from the panel: the alarm may still have been triggered". There is no FAP button in the web UI, and the Dev Console does not offer the command. Untested on a real panel: the message layout comes from another open-source ITv2 integration. Turn the setting on only for a test agreed with the monitoring station, and off again afterwards
- The DSC Neo integration fork v1.4.0 adds, per partition, a keypad alarm event entity and "siren" and "alarm in memory" binary sensors, shows `trouble_types` as an attribute of the trouble sensor, uses NeoHub's new rejection texts and `code_kind`, and adds the experimental action `neohub.activate_fap` (no button or other entity). Integration 1.3.0 and older keep working; they ignore the new fields and log a warning "Unknown message type" for each `keypad_alarm` message

## 0.3.0

- Build NeoHub fork commit 90bc9d2 https://github.com/lurisin/NeoHub/compare/77784fa..90bc9d2
- NeoHub re-reads each partition's trouble flag from the panel while the panel is connected. The new per-connection setting "Trouble Refresh Interval" on the Connections page sets the seconds between re-reads: default 60, 0 = off, values from 1 to 9 count as 10. Settings saved before this version load with 60. The re-reads change only the trouble flag, and are skipped while a command, a configuration operation or programming mode is in progress
- `full_state` partitions and `partition_update` carry `troubles` (true while the panel reports a trouble for the partition). A change of `troubles` alone sends one `partition_update`; a re-read that finds no change sends nothing. `full_state` lists the capability `partition_troubles`
- After an arm is rejected with panel code 1, NeoHub re-reads that partition's trouble flag right away, in the background; the reply to the arm command does not wait for it. A Trouble Refresh Interval of 0 turns this re-read off too
- Panel notifications that NeoHub cannot decode are logged at Information once per command word per session, and with their payload in hex at Debug (length only for commands that can carry a code)
- Arm rejections with panel code 1 read "Partition not ready to arm" (was "Partition not ready to arm (zone open)"); the panel response code is still 1
- Live trouble notifications from the panel (0x023F) and the trouble detail messages (0x0817, 0x0823) are not implemented: their payload formats are not known, so `trouble_types` is not sent
- The DSC Neo integration fork v1.3.0 adds a trouble binary sensor per partition

## 0.2.0

- Build NeoHub fork commit 77784fa https://github.com/lurisin/NeoHub/compare/706e7f7..77784fa
- WebSocket commands that carry a `request_id` get a `command_result` reply (success, panel response code, message). Replies to commands without `request_id` are unchanged
- Arm rejections with panel code 1 read "Partition not ready to arm (zone open)"
- `full_state` and `partition_update` carry the partition `ready` flag, which is false while the partition is not disarmed. `full_state` lists `capabilities`
- The wait for the panel's answer is limited to 8 s
- Access codes are redacted from logged client messages
- A refusal by the panel interface (NACK) is reported as a failed `command_result`; replies to commands without `request_id` are unchanged
- After an unanswered request to enter programming for a zone bypass, NeoHub sends the exit request so programming is left
- The DSC Neo integration fork v1.1.0 keeps working unchanged; v1.2.0 uses the new replies

## 0.1.0

- Rename the app to "NeoHub (fork)". It installs as a new app; stop the old NeoHub app and turn off its Start on boot first (both use host ports 3072 and 8080)
- Build NeoHub from source instead of copying the prebuilt upstream image
- Build NeoHub fork commit 706e7f7 https://github.com/lurisin/NeoHub/compare/61a1a0e..706e7f7 - upstream 61a1a0e + upstream pull request 45 (remove the exact disconnected WebSocket client) + `arm_home_instant` / `arm_away_instant` WebSocket messages + "Stay Instant" arm button
- Pin the build images: dotnet/sdk 8.0.428, dotnet/aspnet 8.0.34, base-debian trixie-2026.11.0
- Remove the deprecated build.yaml

## 0.0.6

- Update NeoHub https://github.com/BrianHumlicek/NeoHub/compare/4604126..61a1a0e - Accesscode/User configuration

## 0.0.5

- Update NeoHub https://github.com/BrianHumlicek/NeoHub/compare/c4fb28a..4604126 - Installer configuration

## 0.0.4

- Update NeoHub https://github.com/BrianHumlicek/NeoHub/compare/b5e2b56..c4fb28a

## 0.0.3

- Use Home Assistant Base Images
- Add auto discovery

## 0.0.2

- Use image from official repository

## 0.0.1

- Initial release as Home Assistant add-on
