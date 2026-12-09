[中文](lessons.md) | English

# Running Android 7.1 on Old Kindles: Pitfalls and Conclusions

These conclusions come from porting VeraDroid / VeraDroid Mini to PW2 through PW7, KT2 through KT7, Voyage, and Oasis 1–3, plus statistics from user diagnostic reports and reproductions in the emulator. Most of them are not specific to any product; anyone who wants to run something on an old Kindle can use them.

## Kernel and system

1. **The 3.0 / 3.10 / 4.1 kernels have no binder**; kernels from 4.9 on (PW5 and later) include it. On old kernels you have to build the binder module yourself; see [kernel-coverage.en.md](kernel-coverage.en.md) for details.
   - 3.0.35 does not enable MODVERSIONS and only checks vermagic; but some firmware enables `COMPAT_BRK` and needs a separately built module.
   - 4.1.15 enables MODVERSIONS, so the CRC of every imported symbol must match the device kernel. Several versions of Amazon's GPL packages ship the wrong source, and building from them yields over a thousand mismatched CRCs. If you have verified that the struct offsets match, changing only the CRCs of the few affected symbols is enough to make the module load.
   - On KT3 (3.10.53) Amazon changed the calling convention of `__put_user_N`, so `put_user/get_user` in binder must be switched to `copy_to/from_user`; otherwise `BINDER_VERSION` returns -22.
   - Oasis 1 uses a 2G/2G address split (`VMSPLIT_2G`); binder is not affected.
2. **The minimum firmware is 5.10.2.** Firmware 5.10.1.x and earlier ships BusyBox 1.17: the shell has no `command`, `dd` does not accept `conv=`, and `grep` does not accept `-E`. Typical install scripts simply fail on these firmware versions.
3. **No seccomp.** Neither the 3.0 nor the 4.1 Kindle kernels enable seccomp, so Android's mediacodec / mediaextractor abort as soon as they enter minijail, and init restarts them every few seconds. They have to be stopped during boot, or they will max out the CPU.
4. **The 3.0 kernel logs signals that ART handles itself as segfaults.** Most app-process segfaults / undefined instructions in dmesg are ART's normal implicit null-pointer checks; the process keeps running and has not crashed.

## Memory and startup

5. **On a 512 MB single-core device, a slow cold start gets killed by the system as unresponsive.** Large apps (e.g. the 120 MB WeChat Read) run in interpreted mode without AOT precompilation, and a broadcast taking more than 10 seconds to handle during cold start triggers an ANR; if the error dialog is hidden, the system kills the process outright. The fix is to get the app its precompiled code (AOT) as soon as possible after installation; you cannot count on users triggering it manually.
6. **Precompiled files record the install directory.** After an app is reinstalled its directory changes from `-1` to `-2`; if the dex path recorded in the odex does not match, it cannot be used, so you need to prepare one per directory.
7. **Local compilation overwrites better precompilation.** Local speed-profile compilation while charging may replace the full (space) precompilation delivered from the cloud; space must be treated as "already compiled".
8. **On slow models, `monkey` / `am start` alone takes 35–80 seconds** (each call starts a new JVM). If the watchdog script gives it a 10-second timeout, the launch will never succeed; if it treats "still launching" as "died again", it will log three in a row and wrongly conclude the app keeps crashing.
9. **Do not start counting "deaths" before the app's first launch after boot.** On slow models, cold start plus the series of post-boot setup steps takes one to two minutes, and it is normal for the process to be absent during that time.
10. **When recording the system_server pid to detect framework (system_server) restarts, reset the baseline on every boot.** Otherwise, comparing against the pid from the previous run logs a false "framework (system_server) restart" every time Android is re-entered.

## Power and screensaver

11. **The power service (powerd) briefly not responding during the screensaver does not necessarily mean it is hung.** When the device is truly asleep the CPU is halted, so lipc calls naturally time out; this is also common right after USB is plugged or unplugged. Before concluding it is hung, look at the fraction of time the CPU was actually awake between two polls, and ignore timeouts within 60 seconds after USB is plugged or unplugged.

## E-ink experience

12. **On the same model, some users find it laggy and others don't; the biggest difference is the refresh mode.** In user diagnostic reports, the "struggling" group of a given model chose the "HD (most accurate grayscale)" refresh noticeably more often; on old models this refresh is noticeably slower every time. See [ux-findings.en.md](ux-findings.en.md) for details.
13. **The fuller the storage, the slower it gets.** Within the same model, devices with fuller Kindle storage are slower both to boot and to open books.

## Emulator

14. **When emulating a Kindle with QEMU, add `-action watchdog=debug`.** When the host is busy, the emulated hardware watchdog will reset the Kindle in the middle of installation.
15. **Models with the 3.0 kernel are more sensitive to host load.** When running a dozen or more at once, the 3.0-model guests are the first to be starved and restarted by the watchdog.
16. **Old firmware the emulator cannot run:** the KT4 5.12–5.13 stock kernel panics at boot; Oasis 2 5.9.5 / 5.10.3 and PW4 5.10.1.2 reboot on their own after booting; KT3 5.8.2.1, as well as the 5.6.x and 5.4.x firmware for Voyage / PW2 / KT2, have no U-Boot in the firmware package, so a machine cannot be built.
