[中文](powerd-lipc.md) | English

# powerd and lipc: a practical reference

Kindle system services talk to each other over lipc (`lipc-get-prop` / `lipc-set-prop` / `lipc-wait-event` / `lipc-send-event`). Below are the properties and events VeraDroid has actually used and confirmed on PW2 to PW7, KT2 to KT7, Voyage, Oasis and Scribe, plus the pitfalls we hit. Property names are case-sensitive.

## Common properties

| Service | Property | Read / write | Use and notes |
|---|---|---|---|
| `com.lab126.powerd` | `state` | read | Current power state, see "States" below |
| `com.lab126.powerd` | `isScreenSaver` | read | 1 = screensaver is on. Not readable on KS3 / Scribe Colorsoft |
| `com.lab126.powerd` | `preventScreenSaver` | read / write | Write 1 to keep the screensaver off (tests, long jobs); reset when powerd restarts, so rewrite it periodically |
| `com.lab126.powerd` | `screenSaverTimeout` / `touchScreenSaverTimeout` | read / write | Idle time before the screensaver |
| `com.lab126.powerd` | `powerButton` | write | Simulates a power-button press (in/out of the screensaver) |
| `com.lab126.powerd` | `battLevel` / `isCharging` | read | Battery percentage, charging or not |
| `com.lab126.powerd` | `flIntensity` / `flAuto` | read / write | Front-light level (usually 0–24), auto brightness |
| `com.lab126.powerd` | `currentAmberLevel` | read / write | Warmth. Readable/writable on Oasis 3 and PW5; some newer models don't have the property |
| `com.lab126.wifid` | `enable` / `cmState` / `currentEssid` / `scanState` | read / write | Wi-Fi switch, connection state, current network, scan state |
| `com.lab126.wifid` | `scan` / `cmConnect` / `deleteProfile` | write | Scan, connect, forget a saved network |
| `com.lab126.cmd` | `wirelessEnable` / `ensureConnection` | read / write | Wireless master switch, ask to stay connected |
| `com.lab126.appmgrd` | `activeApp` / `start` | read / write | Foreground app, start an app (e.g. back to the library) |
| `com.lab126.pillow` | `disableEnablePillow` | write | Hide / restore the Kindle status bar and other system UI |
| `com.lab126.scanner` | `doFullScan` / `reScanFile` | write | Make the library rescan (newly added books) |
| `com.lab126.kaf` | `frameworkStarted` | read | Whether the Kindle Java framework is up |
| `com.lab126.kppsettings` | `timeFormat` | read | 12 / 24-hour clock |
| `com.lab126.mtp` | `isMtpStarted` | read | Whether USB uses MTP (newer models) |
| `com.lab126.amazonRegistrationService` | `isRegistered` | read | Whether an Amazon account is signed in |

## Common events

| Service | Event | When |
|---|---|---|
| `com.lab126.powerd` | `goingToScreenSaver` | About to enter the screensaver |
| `com.lab126.powerd` | `outOfScreenSaver` / `exitingScreenSaver` | Leaving the screensaver (firmware versions use different names; subscribe to both) |
| `com.lab126.powerd` | `wakeupFromSuspend` | Woke up from suspend |
| `com.lab126.hal` | `usbPlugIn` / `usbPlugOut` | USB cable plugged / unplugged (simulate with `lipc-send-event com.lab126.hal usbPlugIn`) |

Subscribe with `lipc-wait-event -s <seconds> <service> <event1>,<event2>`: wait for one event with a timeout, then subscribe again. Avoid the resident `-m` mode on older firmware.

## powerd states

`state` values seen in practice: `active`, `screenSaver`, `readyToSuspend`, `suspended`, plus `charging` and others while charging. Casing and exact names differ between firmware versions (`screenSaverOn`, `preSuspend`, `deferSuspend`, …), so matching on "contains ScreenSaver / Suspend / Sleep" is more robust. powerd's debug output also shows fields such as `defer_suspend`, `suspend_grace`, `prevent_screen_saver` and `drive_mode_state`.

## Pitfalls

1. **A lipc timeout doesn't necessarily mean powerd is stuck.**
   - While the device is really suspended, the CPU is stopped, so a lipc call in flight times out.
   - Right after waking from suspend, or right after USB is plugged / unplugged, powerd is busy and a few seconds without an answer is normal.

   Before calling it stuck, check how much of the time between two checks the CPU was actually awake (ticks in `/proc/stat`), and ignore timeouts within 60 seconds of a USB plug/unplug. When powerd really hangs, the CPU stays awake and the timeouts keep coming.
2. **Every lipc call starts a new process, which isn't cheap.** Don't poll too often (during the screensaver we poll once a second for the first 15 times, then every 5 seconds); subscribe to events where you can.
3. **Always put a timeout on lipc calls** (e.g. with `timeout`). When powerd really hangs, a call without one hangs your script too.
4. **`preventScreenSaver` is reset when powerd restarts**; for long jobs, rewrite it every dozen seconds or so.
5. **`lipc-wait-event` output once showed up on the screen on 5.19**: capture its stdout in a pipe or variable, discard stderr, close stdin.
6. **Event names differ between old and new firmware** (`outOfScreenSaver` vs `exitingScreenSaver`); subscribe to both.
