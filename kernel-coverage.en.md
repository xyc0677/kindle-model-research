[中文](kernel-coverage.md) | English

# Kindle models × firmware × kernels: binder / uinput / zram coverage

Updated 2026-12-08. These modules ship with [VeraDroid](https://github.com/xyc0677/veradroid) / [VeraDroid Mini](https://github.com/xyc0677/veradroid-mini); sources and build steps are in those repositories. For which kernel features each generation has, see [kernel-features.en.md](kernel-features.en.md).

## How this was put together

- **Firmware list**: eink-emulator reads FTVDB's firmware list for 10 older models (PW2, KT2, Voyage, PW3, KT3, Oasis 1, Oasis 2, PW4, KT4, Oasis 3). All 407 official releases FTVDB knows (5.4 – 5.18) were downloaded from Amazon one by one, keeping only the kernel: `uname -r` / `uname -v`, the kernel config (IKCONFIG) and the CRCs of all exported symbols.
- **Sources**: Amazon's GPL packages `Kindle_src_<firmware>_<build>.tar.gz` (`kindledownloads.s3.amazonaws.com`; build = the firmware update package number).
- **Real-device evidence**: 771 diagnostic reports uploaded voluntarily by users (counted only, never published), grouped by `uname -v`: "kmod loaded binder" and "Android finished booting".
- **Emulator** (QEMU with `-action watchdog=debug`, otherwise the emulated watchdog resets the Kindle mid-install when the host is busy): new machines for KT3 5.16.2.1.1 / 5.14.1 / 5.12.1 / 5.9.7, PW4 5.12.4 / 5.13.3, Oasis 2 5.11.2 / 5.12.1 / 5.12.3 / 5.12.4 / 5.13.3 and more. On the stock kernel: insmod + `bindertest` (protocol version 7, context manager, cross-process transaction round trip) + rmmod; KT3 5.16.2.1.1 and PW4 5.12.4 went through a full install to Android boot.

## Per kernel

| Kernel | Models / firmware | binder built in | How the modules are set up |
|---|---|---|---|
| 3.0.35 | PW2, KT2 (≤5.12.2.2), Voyage (≤5.13.6), PW3, Oasis 1 (≤5.16.2.1.1) | No | No MODVERSIONS, only vermagic is checked. The 5.7 – 5.11 configs match the reference config; 5.6.x (no DYNAMIC_DEBUG) and PW2 5.4.x (no PREEMPT) got their own builds `boot/kmod/3.0.35-lab126/{kv-565,pw2-5451}`. `binder.ko` (PW3 config) / `binder-compatbrk.ko` (kernels with `COMPAT_BRK`: all Voyage, and PW2 / KT2 / PW3 / Oasis 1 5.12.1 – 5.13.7); the loader picks one from `/proc/config.gz`. |
| 3.10.53 | **KT3, all firmware (5.8.2.1 – 5.16.2.1.1, 44 releases)** | No (no uinput / zram / namespaces either) | **New build** `boot/kmod/3.10.53-lab126/kt3-5162/{binder,uinput,zram}.ko`. 43 kernel configs are identical (5.8.2.1 only adds IPv6), no MODVERSIONS. |
| 4.1.15 | PW4, KT4, Oasis 2, Oasis 3 | No (no uinput; no zram before 5.16) | MODVERSIONS on: every imported symbol's CRC must match the kernel. Kernels are grouped by "config + all exported CRCs", one module set per group, matched exactly on `uname -v`. |
| 4.9.77 / 5.10 / 5.15.41 / 6.6.77 | PW5, KT5, KT6, PW6, Colorsoft, Scribe series, PW7, KT7 | **Yes** (`ANDROID_BINDER_IPC=y`: binder / hwbinder / vndbinder or binderfs) | No modules needed. All 29 PW5 firmware kernels were checked one by one; diagnostic reports show many completed boots on 4.9 / 5.15 / 6.6. |

## Notes

1. **KT3**: built from Amazon `Kindle_src_5.16.2.1.1_4097490002` (linux-3.10.53) with the device config; the binder device is named vndbinder, and `put_user/get_user` are routed through `copy_to/from_user` (Amazon changed the calling convention of `__put_user_N`). That is why early hand-placed modules always returned -22 for BINDER_VERSION. Struct offsets were checked with `fieldcmp.py` against 21 firmware kernels; every field binder uses matches.
2. **4.1.15, 5.12.2 – 5.12.4**: Amazon's GPL packages for these three releases contain the same, older source; a build from it differs from the shipped kernel in 1750 CRCs (all in networking structures). binder is pulled in only through type closure, on 3 imported symbols (`task_tgid_nr_ns`, `task_active_pid_ns`, `set_user_nice`): first `fieldcmp.py` confirmed that the task_struct / files_struct / mm / vma offsets binder uses all match, then only those 3 CRCs were replaced with the device's values. uinput needs no change. All three sets (`pw4-5124`, `oa2-5123`, `oa2-5124`) load and pass bindertest in the emulator on the matching firmware.
3. **Oasis 1** uses a 2G/2G split (`VMSPLIT_2G`); the other differences are drivers. binder's virtual/physical conversion goes through the p2v runtime patching and the user-space limit through the runtime addr_limit, so it is unaffected. Real devices: all 24 reports on 5.16.2.1.1 loaded the module and finished booting.
4. **Old firmware the emulator can't run**: the stock KT4 5.12 – 5.13 kernel panics at boot; stock Oasis 2 5.9.5 / 5.10.3 and PW4 5.10.1.2 reboot themselves after booting; KT3 5.8.2.1 and the Voyage / PW2 / KT2 5.6.x and 5.4.x update packages contain no U-Boot, so no machine can be built. For these, the evidence is identical CRCs (4.1.15) or verified offsets (3.x) plus real-device confirmation.
5. **3.0.35 before 5.12**: Amazon's source packages for 5.6.x and PW2 5.4.x are gone (403), so those modules were built from the 5.16.2.1.1 3.0.35 source with the device config, offsets verified with `fieldcmp.py`. PW2 5.4.x is 2014 firmware; the host scripts have never been tested on a system that old, so having binder doesn't mean the whole stack runs.
6. **Firmware floor**: 5.10.1.x and older ship BusyBox 1.17 (the shell has no `command`, `dd` doesn't know `conv=`, `grep` doesn't know `-E`), so the installer and boot scripts can't run (in the emulator, KT3 5.9.7 fails while building the system image). Their binder modules exist, but the installer stops at the first step with "please update to 5.10.2 or later" and changes nothing. From 5.10.2 on it's BusyBox 1.28.3 (same as 5.12 – 5.16): Mini boots on the Oasis 2 5.11.2 emulator.
7. **Where the modules live**: per kernel under `boot/kmod/<kernel version>/<set>/`; each set has a `uname-v` file listing the exact kernel build strings it matches. The loader picks a set by `uname -r` + `uname -v`; on 4.1.15 all imported CRCs must also match.

## Legend

- **Shipped**: module already in the current offline package's `kmod/`.
- **New build**: a new set built from Amazon's source this time.
- **Added**: module files unchanged; only kernels whose "config and all exported CRCs are identical to the set's kernel" were added to the set's `uname-v`.
- Verification column: "Emulator: …" was tested this time on that firmware's stock kernel; "Real devices: …" comes from user diagnostic reports; everything else says "needs real-device confirmation".

## Coverage table (407 firmware releases)

| Model | Firmware | Kernel | uname -v | binder source | Verification |
|---|---|---|---|---|---|
| PW2 (gen 6) | 5.12.2.2 | 3.0.35 | `#2 PREEMPT Fri Dec 3 04:41:57 UTC 2021` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | Real devices: module loaded in 15 reports, Android booted in 14 |
| PW2 (gen 6) | 5.12.2.1.1 | 3.0.35 | `#2 PREEMPT Tue Mar 2 17:21:29 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 1 reports, Android booted in 1 |
| PW2 (gen 6) | 5.12.2.1 | 3.0.35 | `#2 PREEMPT Wed Jan 13 15:02:49 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.12.2 | 3.0.35 | `#2 PREEMPT Wed Sep 25 00:44:40 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 4 reports, Android booted in 3 |
| PW2 (gen 6) | 5.12.1 | 3.0.35 | `#2 PREEMPT Sat Jun 29 10:35:45 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.11.2 | 3.0.35 | `#2 PREEMPT Wed May 22 22:20:20 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 1 reports, Android booted in 1 |
| PW2 (gen 6) | 5.11.1.1 | 3.0.35 | `#2 PREEMPT Fri Mar 22 18:08:46 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.10.3 | 3.0.35 | `#2 PREEMPT Wed Feb 6 22:47:02 PST 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.10.2.1 | 3.0.35 | `#2 PREEMPT Thu Jan 17 01:45:37 PST 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.10.2 | 3.0.35 | `#2 PREEMPT Tue Dec 4 17:14:27 PST 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.10.1.1 | 3.0.35 | `#2 PREEMPT Fri Oct 12 06:16:25 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.9.7 | 3.0.35 | `#2 PREEMPT Tue Jul 24 06:43:56 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.9.6.1 | 3.0.35 | `#2 PREEMPT Thu Jun 7 13:29:36 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.9.6 | 3.0.35 | `#2 PREEMPT Thu May 24 09:17:54 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.9.5.1 | 3.0.35 | `#2 PREEMPT Thu Apr 19 09:48:57 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.9.5 | 3.0.35 | `#2 PREEMPT Sun Mar 25 16:36:27 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.9.4 | 3.0.35 | `#2 PREEMPT Wed Jan 24 12:54:43 PST 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.9.2.0.1 | 3.0.35 | `#2 PREEMPT Wed Nov 29 11:25:56 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.11 | 3.0.35 | `#2 PREEMPT Wed Oct 4 23:32:42 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.10 | 3.0.35 | `#2 PREEMPT Sun Jul 2 01:50:33 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.9.2 | 3.0.35 | `#2 PREEMPT Thu May 4 10:07:10 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.9 | 3.0.35 | `#2 PREEMPT Tue Mar 28 07:51:29 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.8 | 3.0.35 | `#2 PREEMPT Tue Feb 28 10:55:49 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.7.0.1 | 3.0.35 | `#2 PREEMPT Mon Jan 16 03:49:25 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.7 | 3.0.35 | `#2 PREEMPT Fri Nov 25 06:52:32 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.5.0.2 | 3.0.35 | `#2 PREEMPT Fri Nov 4 12:03:52 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.5.0.1 | 3.0.35 | `#2 PREEMPT Fri Oct 21 14:34:54 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.5 | 3.0.35 | `#2 PREEMPT Wed Aug 31 23:15:39 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.2.1 | 3.0.35 | `#1 PREEMPT Sun Aug 28 23:11:15 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.2 | 3.0.35 | `#1 PREEMPT Tue Jul 26 06:10:59 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.8.1 | 3.0.35 | `#1 PREEMPT Fri Jun 3 00:56:12 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.7.4 | 3.0.35 | `#1 PREEMPT Mon Apr 4 08:33:38 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.7.3 | 3.0.35 | `#1 PREEMPT Fri Feb 26 00:03:50 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.7.2.1 | 3.0.35 | `#1 PREEMPT Sun Feb 7 22:33:21 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.7.2 | 3.0.35 | `#1 PREEMPT Thu Jan 28 04:19:04 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW2 (gen 6) | 5.6.5 | 3.0.35 | `#1 PREEMPT Fri Jul 31 15:04:21 PDT 2015` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| PW2 (gen 6) | 5.4.5.1 | 3.0.35 | `#1 Tue Aug 5 05:01:21 PDT 2014` | New build: 3.0.35/pw2-5451 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| PW2 (gen 6) | 5.4.5 | 3.0.35 | `#1 Thu Jul 10 20:20:00 PDT 2014` | New build: 3.0.35/pw2-5451 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| PW2 (gen 6) | 5.4.3.2 | 3.0.35 | `#1 Wed Apr 23 01:26:01 PDT 2014` | New build: 3.0.35/pw2-5451 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| PW2 (gen 6) | 5.4.3.1 | 3.0.35 | `#1 Fri Apr 4 21:56:59 PDT 2014` | New build: 3.0.35/pw2-5451 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| PW2 (gen 6) | 5.4.3 | 3.0.35 | `#1 Thu Feb 27 16:02:19 PST 2014` | New build: 3.0.35/pw2-5451 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| PW2 (gen 6) | 5.4.2 | 3.0.35 | `#1 Mon Dec 30 11:12:29 PST 2013` | New build: 3.0.35/pw2-5451 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| KT2 (basic, gen 7) | 5.12.2.2 | 3.0.35 | `#2 PREEMPT Fri Dec 3 04:41:57 UTC 2021` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | Real devices: module loaded in 15 reports, Android booted in 14 |
| KT2 (basic, gen 7) | 5.12.2.1.1 | 3.0.35 | `#2 PREEMPT Tue Mar 2 17:21:29 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 1 reports, Android booted in 1 |
| KT2 (basic, gen 7) | 5.12.2.1 | 3.0.35 | `#2 PREEMPT Wed Jan 13 15:02:49 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.12.2 | 3.0.35 | `#2 PREEMPT Wed Sep 25 00:44:40 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 4 reports, Android booted in 3 |
| KT2 (basic, gen 7) | 5.12.1 | 3.0.35 | `#2 PREEMPT Sat Jun 29 10:35:45 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.11.2 | 3.0.35 | `#2 PREEMPT Wed May 22 22:20:20 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 1 reports, Android booted in 1 |
| KT2 (basic, gen 7) | 5.11.1.1 | 3.0.35 | `#2 PREEMPT Fri Mar 22 18:08:46 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.10.3 | 3.0.35 | `#2 PREEMPT Wed Feb 6 22:47:02 PST 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.10.2 | 3.0.35 | `#2 PREEMPT Tue Dec 4 17:14:27 PST 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.10.1.1 | 3.0.35 | `#2 PREEMPT Fri Oct 12 06:16:25 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.9.7 | 3.0.35 | `#2 PREEMPT Tue Jul 24 06:43:56 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.9.6.1 | 3.0.35 | `#2 PREEMPT Thu Jun 7 13:29:36 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.9.6 | 3.0.35 | `#2 PREEMPT Thu May 24 09:17:54 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.9.5.1 | 3.0.35 | `#2 PREEMPT Thu Apr 19 09:48:57 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.9.5 | 3.0.35 | `#2 PREEMPT Sun Mar 25 16:36:27 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.9.4 | 3.0.35 | `#3 PREEMPT Wed Jan 24 14:10:58 PST 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.9.2.0.1 | 3.0.35 | `#3 PREEMPT Wed Nov 29 12:31:59 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.11 | 3.0.35 | `#3 PREEMPT Thu Oct 5 00:22:32 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.10 | 3.0.35 | `#3 PREEMPT Sun Jul 2 02:36:34 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.9.2 | 3.0.35 | `#3 PREEMPT Thu May 4 11:17:33 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.9 | 3.0.35 | `#3 PREEMPT Tue Mar 28 08:58:28 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.8 | 3.0.35 | `#3 PREEMPT Tue Feb 28 12:02:16 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.7.0.1 | 3.0.35 | `#3 PREEMPT Mon Jan 16 04:39:05 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.7 | 3.0.35 | `#3 PREEMPT Fri Nov 25 07:45:13 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.5.0.2 | 3.0.35 | `#3 PREEMPT Fri Nov 4 12:52:26 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.5.0.1 | 3.0.35 | `#3 PREEMPT Fri Oct 21 15:26:38 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.5 | 3.0.35 | `#3 PREEMPT Thu Sep 1 00:08:34 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.2.1 | 3.0.35 | `#1 PREEMPT Sun Aug 28 23:11:15 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.2 | 3.0.35 | `#1 PREEMPT Tue Jul 26 06:10:59 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.8.1 | 3.0.35 | `#1 PREEMPT Fri Jun 3 00:56:12 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.7.4 | 3.0.35 | `#1 PREEMPT Mon Apr 4 08:33:38 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.7.3 | 3.0.35 | `#1 PREEMPT Fri Feb 26 00:03:50 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.7.2.1 | 3.0.35 | `#1 PREEMPT Sun Feb 7 22:33:21 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.7.2 | 3.0.35 | `#1 PREEMPT Thu Jan 28 04:19:04 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| KT2 (basic, gen 7) | 5.6.5 | 3.0.35 | `#1 PREEMPT Fri Jul 31 15:04:21 PDT 2015` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| KT2 (basic, gen 7) | 5.6.2.1 | 3.0.35 | `#1 PREEMPT Wed Apr 15 11:43:56 PDT 2015` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| KT2 (basic, gen 7) | 5.6.1.0.6 | 3.0.35 | `#1 PREEMPT Tue Feb 17 15:18:09 PST 2015` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| KT2 (basic, gen 7) | 5.6.1.0.2 | 3.0.35 | `#1 PREEMPT Wed Dec 10 13:49:16 PST 2014` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| KT2 (basic, gen 7) | 5.6.1 | 3.0.35 | `#1 PREEMPT Sun Nov 2 01:45:40 PDT 2014` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| Voyage | 5.13.6 | 3.0.35 | `#2 PREEMPT Thu Apr 8 09:39:57 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 51 reports, Android booted in 50 |
| Voyage | 5.13.5 | 3.0.35 | `#2 PREEMPT Wed Feb 17 16:32:48 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.13.4 | 3.0.35 | `#2 PREEMPT Thu Nov 12 00:00:52 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 4 reports, Android booted in 4 |
| Voyage | 5.13.3 | 3.0.35 | `#2 PREEMPT Fri Sep 25 23:12:57 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 2 reports, Android booted in 2 |
| Voyage | 5.13.2 | 3.0.35 | `#2 PREEMPT Wed Aug 19 23:07:18 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.13.1 | 3.0.35 | `#2 PREEMPT Fri Jun 26 13:19:17 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.12.5 | 3.0.35 | `#2 PREEMPT Thu Mar 19 22:41:02 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.12.4 | 3.0.35 | `#2 PREEMPT Tue Feb 4 08:13:40 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.12.3 | 3.0.35 | `#2 PREEMPT Fri Nov 15 00:20:46 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.12.2 | 3.0.35 | `#2 PREEMPT Wed Sep 25 00:44:40 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 4 reports, Android booted in 3 |
| Voyage | 5.12.1 | 3.0.35 | `#2 PREEMPT Sat Jun 29 10:35:45 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.11.2 | 3.0.35 | `#2 PREEMPT Wed May 22 22:20:20 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 1 reports, Android booted in 1 |
| Voyage | 5.11.1.1 | 3.0.35 | `#2 PREEMPT Fri Mar 22 18:08:46 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.10.3 | 3.0.35 | `#2 PREEMPT Wed Feb 6 22:47:02 PST 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.10.2 | 3.0.35 | `#2 PREEMPT Tue Dec 4 17:14:27 PST 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.10.1.1 | 3.0.35 | `#2 PREEMPT Fri Oct 12 06:16:25 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.9.7 | 3.0.35 | `#2 PREEMPT Tue Jul 24 06:43:56 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.9.6.1 | 3.0.35 | `#2 PREEMPT Thu Jun 7 13:29:36 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.9.6 | 3.0.35 | `#2 PREEMPT Thu May 24 09:17:54 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.9.5.1 | 3.0.35 | `#2 PREEMPT Thu Apr 19 09:48:57 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.9.5 | 3.0.35 | `#2 PREEMPT Sun Mar 25 16:36:27 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.9.4 | 3.0.35 | `#3 PREEMPT Wed Jan 24 14:10:58 PST 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.9.2.0.1 | 3.0.35 | `#3 PREEMPT Wed Nov 29 12:31:59 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.11 | 3.0.35 | `#3 PREEMPT Thu Oct 5 00:22:32 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.10 | 3.0.35 | `#3 PREEMPT Sun Jul 2 02:36:34 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.9.2 | 3.0.35 | `#3 PREEMPT Thu May 4 11:17:33 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.9 | 3.0.35 | `#3 PREEMPT Tue Mar 28 08:58:28 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.8 | 3.0.35 | `#3 PREEMPT Tue Feb 28 12:02:16 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.7.0.1 | 3.0.35 | `#3 PREEMPT Mon Jan 16 04:39:05 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.7 | 3.0.35 | `#3 PREEMPT Fri Nov 25 07:45:13 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.5.0.2 | 3.0.35 | `#3 PREEMPT Fri Nov 4 12:52:26 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.5.0.1 | 3.0.35 | `#3 PREEMPT Fri Oct 21 15:26:38 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.5 | 3.0.35 | `#3 PREEMPT Thu Sep 1 00:08:34 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.2.1 | 3.0.35 | `#1 PREEMPT Sun Aug 28 23:11:15 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.2 | 3.0.35 | `#1 PREEMPT Tue Jul 26 06:10:59 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.8.1 | 3.0.35 | `#1 PREEMPT Fri Jun 3 00:56:12 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.7.4 | 3.0.35 | `#1 PREEMPT Mon Apr 4 08:33:38 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.7.3 | 3.0.35 | `#1 PREEMPT Fri Feb 26 00:03:50 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.7.2.1 | 3.0.35 | `#1 PREEMPT Sun Feb 7 22:33:21 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.7.2 | 3.0.35 | `#1 PREEMPT Thu Jan 28 04:19:04 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| Voyage | 5.6.5 | 3.0.35 | `#1 PREEMPT Fri Jul 31 15:04:21 PDT 2015` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| Voyage | 5.6.2.1 | 3.0.35 | `#1 PREEMPT Wed Apr 15 11:43:56 PDT 2015` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| Voyage | 5.6.1.0.1 | 3.0.35 | `#1 PREEMPT Wed Dec 10 13:44:25 PST 2014` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| Voyage | 5.6.1 | 3.0.35 | `#1 PREEMPT Sun Nov 2 01:45:40 PDT 2014` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| PW3 (gen 7) | 5.16.2.1.1 | 3.0.35 | `#8 PREEMPT Tue Aug 1 12:49:59 UTC 2023` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | Real devices: module loaded in 53 reports, Android booted in 62 |
| PW3 (gen 7) | 5.16.2.1 | 3.0.35 | `#8 PREEMPT Sat Jun 10 02:35:08 UTC 2023` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | — |
| PW3 (gen 7) | 5.15.1.1 | 3.0.35 | `#2 PREEMPT Fri Feb 10 04:02:50 UTC 2023` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | — |
| PW3 (gen 7) | 5.15.1 | 3.0.35 | `#2 PREEMPT Wed Sep 21 17:12:47 UTC 2022` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | — |
| PW3 (gen 7) | 5.14.3.2 | 3.0.35 | `#2 PREEMPT Wed Jul 27 16:36:45 UTC 2022` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | — |
| PW3 (gen 7) | 5.14.3.0.1 | 3.0.35 | `#2 PREEMPT Wed May 4 18:14:12 UTC 2022` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | — |
| PW3 (gen 7) | 5.14.3 | 3.0.35 | `#2 PREEMPT Sat Apr 9 01:11:42 UTC 2022` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | — |
| PW3 (gen 7) | 5.14.2 | 3.0.35 | `#2 PREEMPT Tue Feb 1 01:29:54 UTC 2022` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | Real devices: module loaded in 1 reports, Android booted in 1 |
| PW3 (gen 7) | 5.14.1 | 3.0.35 | `#2 PREEMPT Thu Sep 23 01:26:19 UTC 2021` | Shipped: 3.0.35 binder.ko (config identical to PW3 5.16.2.1.1) | — |
| PW3 (gen 7) | 5.13.7 | 3.0.35 | `#2 PREEMPT Sat Jul 31 01:22:30 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.13.6 | 3.0.35 | `#2 PREEMPT Thu Apr 8 09:39:57 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 51 reports, Android booted in 50 |
| PW3 (gen 7) | 5.13.5 | 3.0.35 | `#2 PREEMPT Wed Feb 17 16:32:48 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.13.4 | 3.0.35 | `#2 PREEMPT Thu Nov 12 00:00:52 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 4 reports, Android booted in 4 |
| PW3 (gen 7) | 5.13.3 | 3.0.35 | `#2 PREEMPT Fri Sep 25 23:12:57 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 2 reports, Android booted in 2 |
| PW3 (gen 7) | 5.13.2 | 3.0.35 | `#2 PREEMPT Wed Aug 19 23:07:18 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.12.3 | 3.0.35 | `#2 PREEMPT Fri Nov 15 00:20:46 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.12.2 | 3.0.35 | `#2 PREEMPT Wed Sep 25 00:44:40 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 4 reports, Android booted in 3 |
| PW3 (gen 7) | 5.12.1 | 3.0.35 | `#2 PREEMPT Sat Jun 29 10:35:45 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.11.2 | 3.0.35 | `#2 PREEMPT Wed May 22 22:20:20 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | Real devices: module loaded in 1 reports, Android booted in 1 |
| PW3 (gen 7) | 5.11.1.1 | 3.0.35 | `#2 PREEMPT Fri Mar 22 18:08:46 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.10.3 | 3.0.35 | `#2 PREEMPT Wed Feb 6 22:47:02 PST 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.10.2 | 3.0.35 | `#2 PREEMPT Tue Dec 4 17:14:27 PST 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.10.1.1 | 3.0.35 | `#2 PREEMPT Fri Oct 12 06:16:25 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.9.7 | 3.0.35 | `#2 PREEMPT Tue Jul 24 06:43:56 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.9.6.1 | 3.0.35 | `#2 PREEMPT Thu Jun 7 13:29:36 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.9.6 | 3.0.35 | `#2 PREEMPT Thu May 24 09:17:54 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.9.5.1 | 3.0.35 | `#2 PREEMPT Thu Apr 19 09:48:57 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.9.5 | 3.0.35 | `#2 PREEMPT Sun Mar 25 16:36:27 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.9.4 | 3.0.35 | `#3 PREEMPT Wed Jan 24 14:10:58 PST 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.9.2.0.1 | 3.0.35 | `#3 PREEMPT Wed Nov 29 12:31:59 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.9.2 | 3.0.35 | `#3 PREEMPT Tue Oct 24 13:22:56 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.8.10 | 3.0.35 | `#3 PREEMPT Sun Jul 2 02:36:34 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.8.9.2 | 3.0.35 | `#3 PREEMPT Thu May 4 11:17:33 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.8.9 | 3.0.35 | `#3 PREEMPT Tue Mar 28 08:58:28 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.8.8 | 3.0.35 | `#3 PREEMPT Tue Feb 28 12:02:16 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.8.7.0.1 | 3.0.35 | `#3 PREEMPT Mon Jan 16 04:39:05 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.8.7 | 3.0.35 | `#3 PREEMPT Fri Nov 25 07:45:13 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.8.5.0.2 | 3.0.35 | `#3 PREEMPT Fri Nov 4 12:52:26 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.8.5.0.1 | 3.0.35 | `#3 PREEMPT Fri Oct 21 15:26:38 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.8.5 | 3.0.35 | `#3 PREEMPT Thu Sep 1 00:08:34 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.7.4.1 | 3.0.35 | `#1 PREEMPT Sun Apr 17 11:46:34 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.7.4 | 3.0.35 | `#1 PREEMPT Mon Apr 4 08:33:38 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.7.3.1 | 3.0.35 | `#1 PREEMPT Fri Mar 11 10:10:57 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.7.3 | 3.0.35 | `#1 PREEMPT Fri Feb 26 00:03:50 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.7.2.1 | 3.0.35 | `#1 PREEMPT Sun Feb 7 22:33:21 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.7.2 | 3.0.35 | `#1 PREEMPT Thu Jan 28 04:19:04 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config identical to Voyage 5.13.6) | — |
| PW3 (gen 7) | 5.6.5 | 3.0.35 | `#1 PREEMPT Fri Jul 31 15:04:21 PDT 2015` | New build: 3.0.35/kv-565 (built for this firmware's config, offsets verified) | No U-Boot in the update package, no emulator machine possible; needs real-device confirmation |
| KT3 (basic, gen 8) | 5.16.2.1.1 | 3.10.53 | `#8 PREEMPT Tue Aug 1 12:47:03 UTC 2023` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | Emulator: install + Android boot + all three modules |
| KT3 (basic, gen 8) | 5.16.2.1 | 3.10.53 | `#8 PREEMPT Sat Jun 10 02:31:33 UTC 2023` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.15.1.1 | 3.10.53 | `#2 PREEMPT Fri Feb 10 03:51:38 UTC 2023` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.15.1 | 3.10.53 | `#2 PREEMPT Wed Sep 21 17:13:50 UTC 2022` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.14.3.2 | 3.10.53 | `#2 PREEMPT Wed Jul 27 16:43:27 UTC 2022` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.14.3.0.1 | 3.10.53 | `#2 PREEMPT Wed May 4 18:41:35 UTC 2022` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.14.3 | 3.10.53 | `#2 PREEMPT Sat Apr 9 01:10:36 UTC 2022` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.14.2 | 3.10.53 | `#2 PREEMPT Tue Feb 1 01:28:30 UTC 2022` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.14.1 | 3.10.53 | `#2 PREEMPT Thu Sep 23 01:50:27 UTC 2021` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | Emulator: insmod + bindertest + zram |
| KT3 (basic, gen 8) | 5.13.7 | 3.10.53 | `#2 PREEMPT Sat Jul 31 01:12:03 UTC 2021` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.13.6 | 3.10.53 | `#2 PREEMPT Thu Apr 8 10:04:59 UTC 2021` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.13.5 | 3.10.53 | `#2 PREEMPT Wed Feb 17 16:43:49 UTC 2021` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.13.4 | 3.10.53 | `#2 PREEMPT Wed Nov 11 23:49:51 UTC 2020` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.13.3 | 3.10.53 | `#2 PREEMPT Fri Sep 25 23:10:22 UTC 2020` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.13.2 | 3.10.53 | `#2 PREEMPT Wed Aug 19 23:17:19 UTC 2020` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.13.1 | 3.10.53 | `#2 PREEMPT Fri Jun 26 13:17:00 UTC 2020` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.12.5 | 3.10.53 | `#2 PREEMPT Thu Mar 19 22:40:36 UTC 2020` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.12.4 | 3.10.53 | `#2 PREEMPT Tue Feb 4 08:24:45 UTC 2020` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.12.3 | 3.10.53 | `#2 PREEMPT Fri Nov 15 00:14:29 UTC 2019` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.12.2 | 3.10.53 | `#2 PREEMPT Wed Sep 25 00:45:08 UTC 2019` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.12.1 | 3.10.53 | `#2 PREEMPT Sat Jun 29 10:31:01 UTC 2019` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | Emulator: insmod + bindertest + zram |
| KT3 (basic, gen 8) | 5.11.2 | 3.10.53 | `#2 PREEMPT Wed May 22 22:15:07 UTC 2019` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.11.1.1 | 3.10.53 | `#2 PREEMPT Fri Mar 22 18:01:36 UTC 2019` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.10.3 | 3.10.53 | `#2 PREEMPT Wed Feb 6 15:48:38 PST 2019` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.10.2 | 3.10.53 | `#2 PREEMPT Tue Dec 4 15:30:51 PST 2018` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.10.1.1 | 3.10.53 | `#2 PREEMPT Fri Oct 12 06:22:23 PDT 2018` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.9.7 | 3.10.53 | `#2 PREEMPT Tue Jul 24 06:48:09 PDT 2018` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | Emulator: insmod + bindertest + zram |
| KT3 (basic, gen 8) | 5.9.6.1 | 3.10.53 | `#2 PREEMPT Thu Jun 7 13:12:41 PDT 2018` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.9.6 | 3.10.53 | `#2 PREEMPT Thu May 24 09:15:20 PDT 2018` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.9.5.1 | 3.10.53 | `#2 PREEMPT Thu Apr 19 09:49:43 PDT 2018` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.9.5 | 3.10.53 | `#2 PREEMPT Sun Mar 25 16:34:54 PDT 2018` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.9.4 | 3.10.53 | `#2 PREEMPT Wed Jan 24 12:47:05 PST 2018` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.9.2.0.1 | 3.10.53 | `#2 PREEMPT Wed Nov 29 11:28:27 PST 2017` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.11 | 3.10.53 | `#2 PREEMPT Wed Oct 4 23:33:45 PDT 2017` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.10 | 3.10.53 | `#2 PREEMPT Sun Jul 2 01:50:09 PDT 2017` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.9.2 | 3.10.53 | `#2 PREEMPT Thu May 4 10:09:07 PDT 2017` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.9 | 3.10.53 | `#2 PREEMPT Tue Mar 28 07:51:28 PDT 2017` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.8 | 3.10.53 | `#2 PREEMPT Tue Feb 28 11:06:51 PST 2017` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.7.0.1 | 3.10.53 | `#2 PREEMPT Mon Jan 16 03:51:14 PST 2017` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.7 | 3.10.53 | `#2 PREEMPT Fri Nov 25 06:54:41 PST 2016` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.5.0.2 | 3.10.53 | `#2 PREEMPT Fri Nov 4 12:09:55 PDT 2016` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.5.0.1 | 3.10.53 | `#2 PREEMPT Fri Oct 21 14:37:45 PDT 2016` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.5 | 3.10.53 | `#2 PREEMPT Wed Aug 31 16:03:38 PDT 2016` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| KT3 (basic, gen 8) | 5.8.2.1 | 3.10.53 | `#1 PREEMPT Sun Aug 28 23:13:16 PDT 2016` | New build: boot/kmod/3.10.53-lab126/kt3-5162 (Amazon 5.16.2.1.1 source, identical config) | config (5.8.2.1 only adds IPv6) + offsets match verified firmware; same modules verified in the emulator (KT3 5.16.2.1.1, KT3 5.14.1); this firmware needs real-device confirmation |
| Oasis 1 | 5.16.2.1.1 | 3.0.35 | `#6 PREEMPT Tue Aug 1 12:57:50 UTC 2023` | Shipped: 3.0.35 binder.ko (config differs from PW3 5.16.2.1.1 only in drivers / VMSPLIT_2G, see notes) | Real devices: module loaded in 24 reports, Android booted in 24 |
| Oasis 1 | 5.16.2.1 | 3.0.35 | `#7 PREEMPT Sat Jun 10 02:34:02 UTC 2023` | Shipped: 3.0.35 binder.ko (config differs from PW3 5.16.2.1.1 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.15.1.1 | 3.0.35 | `#2 PREEMPT Fri Feb 10 03:55:42 UTC 2023` | Shipped: 3.0.35 binder.ko (config differs from PW3 5.16.2.1.1 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.15.1 | 3.0.35 | `#2 PREEMPT Wed Sep 21 17:08:02 UTC 2022` | Shipped: 3.0.35 binder.ko (config differs from PW3 5.16.2.1.1 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.14.3.2 | 3.0.35 | `#2 PREEMPT Wed Jul 27 16:24:27 UTC 2022` | Shipped: 3.0.35 binder.ko (config differs from PW3 5.16.2.1.1 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.14.3.0.1 | 3.0.35 | `#2 PREEMPT Wed May 4 18:09:21 UTC 2022` | Shipped: 3.0.35 binder.ko (config differs from PW3 5.16.2.1.1 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.14.3 | 3.0.35 | `#2 PREEMPT Sat Apr 9 01:10:50 UTC 2022` | Shipped: 3.0.35 binder.ko (config differs from PW3 5.16.2.1.1 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.14.2 | 3.0.35 | `#2 PREEMPT Tue Feb 1 01:27:09 UTC 2022` | Shipped: 3.0.35 binder.ko (config differs from PW3 5.16.2.1.1 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.14.1 | 3.0.35 | `#2 PREEMPT Thu Sep 23 01:25:26 UTC 2021` | Shipped: 3.0.35 binder.ko (config differs from PW3 5.16.2.1.1 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.13.7 | 3.0.35 | `#2 PREEMPT Sat Jul 31 01:22:55 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.13.6 | 3.0.35 | `#2 PREEMPT Thu Apr 8 09:40:48 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.13.5 | 3.0.35 | `#2 PREEMPT Wed Feb 17 16:35:17 UTC 2021` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.13.4 | 3.0.35 | `#2 PREEMPT Wed Nov 11 23:51:39 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.13.3 | 3.0.35 | `#2 PREEMPT Fri Sep 25 23:13:37 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.13.2 | 3.0.35 | `#2 PREEMPT Wed Aug 19 23:11:20 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.13.1 | 3.0.35 | `#2 PREEMPT Fri Jun 26 13:19:17 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.12.5 | 3.0.35 | `#2 PREEMPT Thu Mar 19 22:48:49 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.12.4 | 3.0.35 | `#2 PREEMPT Tue Feb 4 08:00:19 UTC 2020` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.12.3 | 3.0.35 | `#2 PREEMPT Fri Nov 15 00:14:44 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.12.2 | 3.0.35 | `#2 PREEMPT Wed Sep 25 00:54:19 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.12.1 | 3.0.35 | `#2 PREEMPT Sat Jun 29 10:35:24 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.11.2 | 3.0.35 | `#2 PREEMPT Wed May 22 22:20:26 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.11.1.1 | 3.0.35 | `#2 PREEMPT Fri Mar 22 17:59:47 UTC 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.10.3 | 3.0.35 | `#2 PREEMPT Wed Feb 6 15:58:23 PST 2019` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.10.2 | 3.0.35 | `#2 PREEMPT Tue Dec 4 15:45:24 PST 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.9.7 | 3.0.35 | `#2 PREEMPT Tue Jul 24 06:45:16 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.9.6.1 | 3.0.35 | `#2 PREEMPT Thu Jun 7 13:11:16 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.9.6 | 3.0.35 | `#2 PREEMPT Thu May 24 09:15:57 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.9.5.1 | 3.0.35 | `#2 PREEMPT Thu Apr 19 09:46:59 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.9.5 | 3.0.35 | `#2 PREEMPT Sun Mar 25 16:33:41 PDT 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.9.4 | 3.0.35 | `#2 PREEMPT Wed Jan 24 12:52:49 PST 2018` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.10 | 3.0.35 | `#2 PREEMPT Sun Jul 2 01:49:49 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.9.2 | 3.0.35 | `#2 PREEMPT Thu May 4 10:12:29 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.9 | 3.0.35 | `#2 PREEMPT Tue Mar 28 07:56:17 PDT 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.8 | 3.0.35 | `#2 PREEMPT Tue Feb 28 10:57:34 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.7.0.1 | 3.0.35 | `#2 PREEMPT Mon Jan 16 03:59:15 PST 2017` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.7 | 3.0.35 | `#2 PREEMPT Fri Nov 25 06:52:46 PST 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.5.0.2 | 3.0.35 | `#2 PREEMPT Fri Nov 4 12:03:24 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.5.0.1 | 3.0.35 | `#2 PREEMPT Fri Oct 21 14:37:33 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.5 | 3.0.35 | `#2 PREEMPT Wed Aug 31 21:13:34 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.2 | 3.0.35 | `#1 PREEMPT Tue Jul 26 03:20:50 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.1.0.1 | 3.0.35 | `#1 PREEMPT Tue Jun 21 23:57:54 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.8.1 | 3.0.35 | `#1 PREEMPT Fri Jun 3 00:58:13 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 1 | 5.7.4 | 3.0.35 | `#1 PREEMPT Mon Apr 4 08:37:23 PDT 2016` | Shipped: 3.0.35 binder-compatbrk.ko (COMPAT_BRK; config differs from Voyage 5.13.6 only in drivers / VMSPLIT_2G, see notes) | — |
| Oasis 2 | 5.16.2.1.1 | 4.1.15 | `#1 SMP PREEMPT Tue Aug 1 11:50:12 UTC 2023` | Shipped: 4.1.15/oa2-5162 | Real devices: module loaded in 25 reports, Android booted in 25 |
| Oasis 2 | 5.16.2.1 | 4.1.15 | `#1 SMP PREEMPT Sat Jun 10 01:56:56 UTC 2023` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 2 | 5.15.1.1 | 4.1.15 | `#1 SMP PREEMPT Fri Feb 10 03:42:48 UTC 2023` | Shipped: 4.1.15/ko3-5151 | — |
| Oasis 2 | 5.15.1 | 4.1.15 | `#1 SMP PREEMPT Wed Sep 21 16:53:02 UTC 2022` | Shipped: 4.1.15/ko3-5151 | Real devices: module loaded in 1 reports, Android booted in 1 |
| Oasis 2 | 5.14.3.2 | 4.1.15 | `#1 SMP PREEMPT Wed Jul 27 16:18:57 UTC 2022` | Shipped: 4.1.15/ko3-5151 | — |
| Oasis 2 | 5.14.3.0.1 | 4.1.15 | `#1 SMP PREEMPT Wed May 4 17:57:25 UTC 2022` | Shipped: 4.1.15/ko3-5151 | Real devices: module loaded in 1 reports, Android booted in 1 |
| Oasis 2 | 5.14.3 | 4.1.15 | `#1 SMP PREEMPT Sat Apr 9 01:19:24 UTC 2022` | Shipped: 4.1.15/ko3-5151 | — |
| Oasis 2 | 5.14.2 | 4.1.15 | `#1 SMP PREEMPT Tue Feb 1 01:31:42 UTC 2022` | Shipped: 4.1.15/ko3-5151 | Real devices: module loaded in 4 reports, Android booted in 4 |
| Oasis 2 | 5.14.1 | 4.1.15 | `#1 SMP PREEMPT Thu Sep 23 01:14:43 UTC 2021` | Shipped: 4.1.15/ko3-5151 | — |
| Oasis 2 | 5.13.7 | 4.1.15 | `#1 SMP PREEMPT Sat Jul 31 01:05:46 UTC 2021` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.13.6 | 4.1.15 | `#1 SMP PREEMPT Thu Apr 8 09:27:28 UTC 2021` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.13.5 | 4.1.15 | `#1 SMP PREEMPT Wed Feb 17 16:21:53 UTC 2021` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.13.4 | 4.1.15 | `#1 SMP PREEMPT Wed Nov 11 23:36:17 UTC 2020` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.13.3 | 4.1.15 | `#1 SMP PREEMPT Fri Sep 25 23:01:49 UTC 2020` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Emulator: insmod + bindertest |
| Oasis 2 | 5.13.2 | 4.1.15 | `#1 SMP PREEMPT Wed Aug 19 22:56:31 UTC 2020` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.13.1 | 4.1.15 | `#1 SMP PREEMPT Fri Jun 26 13:26:49 UTC 2020` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.12.5 | 4.1.15 | `#1 SMP PREEMPT Fri Mar 20 08:01:56 UTC 2020` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.12.4 | 4.1.15 | `#1 SMP PREEMPT Tue Feb 4 08:37:16 UTC 2020` | New build: 4.1.15/oa2-5124 (CRC fix-up on 3 binder imports, offsets verified) | Emulator: insmod + bindertest |
| Oasis 2 | 5.12.3 | 4.1.15 | `#1 SMP PREEMPT Fri Nov 15 00:04:28 UTC 2019` | New build: 4.1.15/oa2-5123 (CRC fix-up on 3 binder imports, offsets verified) | Emulator: insmod + bindertest |
| Oasis 2 | 5.12.2 | 4.1.15 | `#1 SMP PREEMPT Wed Sep 25 00:36:15 UTC 2019` | New build: 4.1.15/oa2-5123 (CRC fix-up on 3 binder imports, offsets verified) | Same modules verified in the emulator (Oasis 2 5.12.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.12.1 | 4.1.15 | `#1 SMP PREEMPT Sat Jun 29 10:24:31 UTC 2019` | New build: 4.1.15/oa2-5121 (Amazon source, all CRCs match the device) | Emulator: insmod + bindertest |
| Oasis 2 | 5.11.2 | 4.1.15 | `#1 SMP PREEMPT Wed May 22 22:08:24 UTC 2019` | New build: 4.1.15/oa2-5112 (Amazon source, all CRCs match the device) | Emulator: insmod + bindertest |
| Oasis 2 | 5.11.1.1 | 4.1.15 | `#1 SMP PREEMPT Fri Mar 22 17:54:32 UTC 2019` | New build: 4.1.15/oa2-5112 (Amazon source, all CRCs match the device) | Same modules verified in the emulator (Oasis 2 5.11.2); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.10.3 | 4.1.15 | `#1 SMP PREEMPT Wed Feb 6 22:46:13 PST 2019` | New build: 4.1.15/oa2-5102 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.10.2 | 4.1.15 | `#1 SMP PREEMPT Tue Dec 4 15:30:48 PST 2018` | New build: 4.1.15/oa2-5102 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.10.1.1 | 4.1.15 | `#1 SMP PREEMPT Fri Oct 12 08:30:52 PDT 2018` | New build: 4.1.15/oa2-51011 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.9.7 | 4.1.15 | `#1 SMP PREEMPT Tue Jul 24 06:38:56 PDT 2018` | New build: 4.1.15/oa2-51011 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.9.6.1 | 4.1.15 | `#1 SMP PREEMPT Thu Jun 7 13:09:28 PDT 2018` | New build: 4.1.15/oa2-51011 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.9.6 | 4.1.15 | `#1 SMP PREEMPT Thu May 24 09:15:31 PDT 2018` | New build: 4.1.15/oa2-51011 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.9.5.2 | 4.1.15 | `#1 SMP PREEMPT Thu Apr 19 11:31:40 PDT 2018` | New build: 4.1.15/oa2-51011 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.9.5 | 4.1.15 | `#1 SMP PREEMPT Sun Mar 25 18:24:33 PDT 2018` | New build: 4.1.15/oa2-595 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.9.4 | 4.1.15 | `#1 SMP PREEMPT Wed Jan 24 12:51:43 PST 2018` | New build: 4.1.15/oa2-595 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.9.2.0.1 | 4.1.15 | `#1 SMP PREEMPT Tue Dec 5 16:19:50 PST 2017` | New build: 4.1.15/oa2-595 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 2 | 5.9.2 | 4.1.15 | `#1 SMP PREEMPT Tue Oct 24 12:16:55 PDT 2017` | New build: 4.1.15/oa2-595 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.18.1.1.1 | 4.1.15 | `#1 SMP PREEMPT Thu May 21 05:14:34 UTC 2026` | Shipped: 4.1.15/pw4-5181 | Real devices: module loaded in 53 reports, Android booted in 60 |
| PW4 (gen 10) | 5.18.1 | 4.1.15 | `#1 SMP PREEMPT Fri Mar 14 08:45:24 UTC 2025` | Added: 4.1.15/pw4-5181 (config and all exported CRCs identical to the set's kernel) | Real devices: module loaded in 1 reports, Android booted in 1 |
| PW4 (gen 10) | 5.17.1.0.3 | 4.1.15 | `#1 SMP PREEMPT Thu Nov 28 11:38:31 UTC 2024` | Shipped: 4.1.15/pw4-5171003 | Real devices: module loaded in 8 reports, Android booted in 10 |
| PW4 (gen 10) | 5.17.1 | 4.1.15 | `#1 SMP PREEMPT Sun Oct 6 01:20:36 UTC 2024` | Shipped: 4.1.15/pw4-5171003 | — |
| PW4 (gen 10) | 5.16.21 | 4.1.15 | `#1 SMP PREEMPT Mon Aug 19 05:23:06 UTC 2024` | Shipped: 4.1.15/pw4-5171003 | — |
| PW4 (gen 10) | 5.16.10.0.1 | 4.1.15 | `#1 SMP PREEMPT Thu Jul 18 04:03:56 UTC 2024` | Shipped: 4.1.15/pw4-5161001 | — |
| PW4 (gen 10) | 5.16.9 | 4.1.15 | `#1 SMP PREEMPT Fri May 31 08:28:03 UTC 2024` | Shipped: 4.1.15/pw4-5161001 | — |
| PW4 (gen 10) | 5.16.8 | 4.1.15 | `#1 SMP PREEMPT Wed Mar 20 09:52:38 UTC 2024` | Shipped: 4.1.15/pw4-5161001 | — |
| PW4 (gen 10) | 5.16.7 | 4.1.15 | `#1 SMP PREEMPT Sat Feb 10 01:27:01 UTC 2024` | Shipped: 4.1.15/pw4-5161001 | — |
| PW4 (gen 10) | 5.16.6 | 4.1.15 | `#1 SMP PREEMPT Wed Dec 20 01:34:18 UTC 2023` | Shipped: 4.1.15/pw4-5161001 | Real devices: module loaded in 1 reports, Android booted in 1 |
| PW4 (gen 10) | 5.16.5 | 4.1.15 | `#1 SMP PREEMPT Wed Nov 1 10:04:01 UTC 2023` | Shipped: 4.1.15/pw4-5161001 | — |
| PW4 (gen 10) | 5.16.4 | 4.1.15 | `#1 SMP PREEMPT Fri Oct 6 10:08:05 UTC 2023` | Shipped: 4.1.15/pw4-5161001 | — |
| PW4 (gen 10) | 5.16.3.1 | 4.1.15 | `#2 SMP PREEMPT Fri Sep 29 05:35:53 UTC 2023` | Shipped: 4.1.15/pw4-5161001 | — |
| PW4 (gen 10) | 5.16.3 | 4.1.15 | `#1 SMP PREEMPT Wed Aug 23 04:14:03 UTC 2023` | Shipped: 4.1.15/pw4-5161001 | — |
| PW4 (gen 10) | 5.16.2.1.1 | 4.1.15 | `#2 SMP PREEMPT Tue Aug 1 12:31:36 UTC 2023` | Shipped: 4.1.15/pw4-5161001 | Real devices: module loaded in 16 reports, Android booted in 17 |
| PW4 (gen 10) | 5.16.2.1 | 4.1.15 | `#1 SMP PREEMPT Sat Jun 10 02:05:10 UTC 2023` | Shipped: 4.1.15/pw4-5161001 | Real devices: module loaded in 3 reports, Android booted in 3 |
| PW4 (gen 10) | 5.15.1.1 | 4.1.15 | `#1 SMP PREEMPT Fri Feb 10 03:39:26 UTC 2023` | Shipped: 4.1.15/pw4-5151 | Real devices: module loaded in 3 reports, Android booted in 3 |
| PW4 (gen 10) | 5.15.1 | 4.1.15 | `#1 SMP PREEMPT Wed Sep 21 17:03:05 UTC 2022` | Shipped: 4.1.15/pw4-5151 | — |
| PW4 (gen 10) | 5.14.3.2 | 4.1.15 | `#1 SMP PREEMPT Wed Jul 27 16:24:15 UTC 2022` | Shipped: 4.1.15/pw4-5151 | — |
| PW4 (gen 10) | 5.14.3.0.1 | 4.1.15 | `#1 SMP PREEMPT Wed May 4 18:23:15 UTC 2022` | Shipped: 4.1.15/pw4-5151 | — |
| PW4 (gen 10) | 5.14.3 | 4.1.15 | `#1 SMP PREEMPT Sat Apr 9 01:07:20 UTC 2022` | Shipped: 4.1.15/pw4-5151 | — |
| PW4 (gen 10) | 5.14.2 | 4.1.15 | `#1 SMP PREEMPT Tue Feb 1 01:27:23 UTC 2022` | Shipped: 4.1.15/pw4-5151 | — |
| PW4 (gen 10) | 5.14.1 | 4.1.15 | `#1 SMP PREEMPT Thu Sep 23 01:13:49 UTC 2021` | Shipped: 4.1.15/pw4-5151 | Real devices: module loaded in 1 reports, Android booted in 1 |
| PW4 (gen 10) | 5.13.7 | 4.1.15 | `#1 SMP PREEMPT Sat Jul 31 01:05:30 UTC 2021` | Added: 4.1.15/pw4-5151 (config and all exported CRCs identical to the set's kernel) | Needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.13.6 | 4.1.15 | `#1 SMP PREEMPT Thu Apr 8 09:28:53 UTC 2021` | Added: 4.1.15/pw4-5151 (config and all exported CRCs identical to the set's kernel) | Needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.13.5 | 4.1.15 | `#1 SMP PREEMPT Wed Feb 17 16:29:21 UTC 2021` | New build: 4.1.15/pw4-5135 (Amazon source, all CRCs match the device) | Same modules verified in the emulator (PW4 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.13.4 | 4.1.15 | `#1 SMP PREEMPT Wed Nov 11 23:40:16 UTC 2020` | New build: 4.1.15/pw4-5135 (Amazon source, all CRCs match the device) | Same modules verified in the emulator (PW4 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.13.3 | 4.1.15 | `#1 SMP PREEMPT Fri Sep 25 22:58:45 UTC 2020` | New build: 4.1.15/pw4-5135 (Amazon source, all CRCs match the device) | Emulator: insmod + bindertest |
| PW4 (gen 10) | 5.13.2 | 4.1.15 | `#1 SMP PREEMPT Wed Aug 19 22:53:46 UTC 2020` | New build: 4.1.15/pw4-5135 (Amazon source, all CRCs match the device) | Same modules verified in the emulator (PW4 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.13.1 | 4.1.15 | `#1 SMP PREEMPT Fri Jun 26 13:27:46 UTC 2020` | New build: 4.1.15/pw4-5135 (Amazon source, all CRCs match the device) | Same modules verified in the emulator (PW4 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.12.5 | 4.1.15 | `#1 SMP PREEMPT Thu Mar 19 22:35:13 UTC 2020` | New build: 4.1.15/pw4-5135 (Amazon source, all CRCs match the device) | Same modules verified in the emulator (PW4 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.12.4 | 4.1.15 | `#1 SMP PREEMPT Tue Feb 4 08:35:11 UTC 2020` | New build: 4.1.15/pw4-5124 (CRC fix-up on 3 binder imports, offsets verified) | Emulator: insmod + bindertest; install + Android boot |
| PW4 (gen 10) | 5.12.3 | 4.1.15 | `#1 SMP PREEMPT Fri Nov 15 00:05:58 UTC 2019` | New build: 4.1.15/pw4-5124 (CRC fix-up on 3 binder imports, offsets verified) | Same modules verified in the emulator (PW4 5.12.4); this firmware needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.12.2 | 4.1.15 | `#1 SMP PREEMPT Wed Sep 25 00:39:34 UTC 2019` | New build: 4.1.15/pw4-5124 (CRC fix-up on 3 binder imports, offsets verified) | Same modules verified in the emulator (PW4 5.12.4); this firmware needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.12.1 | 4.1.15 | `#1 SMP PREEMPT Sat Jun 29 10:22:36 UTC 2019` | New build: 4.1.15/pw4-5121 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.11.2 | 4.1.15 | `#1 SMP PREEMPT Wed May 22 22:08:03 UTC 2019` | New build: 4.1.15/pw4-5121 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.11.1 | 4.1.15 | `#1 SMP PREEMPT Wed Mar 20 01:53:16 UTC 2019` | New build: 4.1.15/pw4-5121 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.10.3 | 4.1.15 | `#1 SMP PREEMPT Wed Feb 6 22:53:11 PST 2019` | New build: 4.1.15/pw4-5121 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.10.2 | 4.1.15 | `#1 SMP PREEMPT Tue Dec 4 15:27:56 PST 2018` | New build: 4.1.15/pw4-5121 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| PW4 (gen 10) | 5.10.1.2 | 4.1.15 | `#1 SMP PREEMPT Tue Oct 16 15:54:38 PDT 2018` | New build: 4.1.15/pw4-51012 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.18.1.1.1 | 4.1.15 | `#1 SMP PREEMPT Thu May 21 05:15:30 UTC 2026` | Shipped: 4.1.15/kt4-5181 | Real devices: module loaded in 20 reports, Android booted in 20 |
| KT4 (basic 2019) | 5.18.1 | 4.1.15 | `#1 SMP PREEMPT Fri Mar 14 08:41:04 UTC 2025` | Added: 4.1.15/kt4-5181 (config and all exported CRCs identical to the set's kernel) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.17.1.0.3 | 4.1.15 | `#1 SMP PREEMPT Thu Nov 28 11:37:06 UTC 2024` | Shipped: 4.1.15/kt4-5171003 | — |
| KT4 (basic 2019) | 5.17.1 | 4.1.15 | `#1 SMP PREEMPT Sun Oct 6 01:20:33 UTC 2024` | Shipped: 4.1.15/kt4-5171003 | — |
| KT4 (basic 2019) | 5.16.21 | 4.1.15 | `#1 SMP PREEMPT Mon Aug 19 05:28:51 UTC 2024` | Shipped: 4.1.15/kt4-5171003 | — |
| KT4 (basic 2019) | 5.16.10.0.1 | 4.1.15 | `#1 SMP PREEMPT Thu Jul 18 04:04:56 UTC 2024` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.16.9 | 4.1.15 | `#1 SMP PREEMPT Fri May 31 08:26:15 UTC 2024` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.16.8 | 4.1.15 | `#1 SMP PREEMPT Wed Mar 20 09:49:09 UTC 2024` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.16.7 | 4.1.15 | `#1 SMP PREEMPT Sat Feb 10 01:28:47 UTC 2024` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.16.6 | 4.1.15 | `#1 SMP PREEMPT Wed Dec 20 01:31:50 UTC 2023` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.16.5 | 4.1.15 | `#2 SMP PREEMPT Wed Nov 1 10:19:37 UTC 2023` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.16.4 | 4.1.15 | `#2 SMP PREEMPT Fri Oct 6 10:24:28 UTC 2023` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.16.3.1 | 4.1.15 | `#1 SMP PREEMPT Fri Sep 29 05:26:48 UTC 2023` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.16.3 | 4.1.15 | `#1 SMP PREEMPT Wed Aug 23 04:14:02 UTC 2023` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.16.2.1.1 | 4.1.15 | `#1 SMP PREEMPT Tue Aug 1 11:50:21 UTC 2023` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.16.2.1 | 4.1.15 | `#1 SMP PREEMPT Sat Jun 10 01:58:12 UTC 2023` | Shipped: 4.1.15/kt4-5161001 | — |
| KT4 (basic 2019) | 5.15.1.1 | 4.1.15 | `#1 SMP PREEMPT Fri Feb 10 03:42:49 UTC 2023` | Shipped: 4.1.15/kt4-5151 | — |
| KT4 (basic 2019) | 5.15.1 | 4.1.15 | `#1 SMP PREEMPT Wed Sep 21 16:56:32 UTC 2022` | Shipped: 4.1.15/kt4-5151 | — |
| KT4 (basic 2019) | 5.14.3.2 | 4.1.15 | `#1 SMP PREEMPT Wed Jul 27 16:12:20 UTC 2022` | Shipped: 4.1.15/kt4-5151 | — |
| KT4 (basic 2019) | 5.14.3.0.1 | 4.1.15 | `#1 SMP PREEMPT Wed May 4 17:58:56 UTC 2022` | Shipped: 4.1.15/kt4-5151 | — |
| KT4 (basic 2019) | 5.14.3 | 4.1.15 | `#1 SMP PREEMPT Sat Apr 9 01:21:39 UTC 2022` | Shipped: 4.1.15/kt4-5151 | — |
| KT4 (basic 2019) | 5.14.2 | 4.1.15 | `#1 SMP PREEMPT Tue Feb 1 01:31:59 UTC 2022` | Shipped: 4.1.15/kt4-5151 | — |
| KT4 (basic 2019) | 5.14.1 | 4.1.15 | `#1 SMP PREEMPT Thu Sep 23 01:27:40 UTC 2021` | Shipped: 4.1.15/kt4-5151 | — |
| KT4 (basic 2019) | 5.13.7 | 4.1.15 | `#1 SMP PREEMPT Sat Jul 31 01:06:00 UTC 2021` | Added: 4.1.15/kt4-5151 (config and all exported CRCs identical to the set's kernel) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.13.6 | 4.1.15 | `#1 SMP PREEMPT Thu Apr 8 09:26:23 UTC 2021` | Added: 4.1.15/kt4-5151 (config and all exported CRCs identical to the set's kernel) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.13.5 | 4.1.15 | `#1 SMP PREEMPT Wed Feb 17 16:21:20 UTC 2021` | New build: 4.1.15/kt4-5135 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.13.4 | 4.1.15 | `#1 SMP PREEMPT Wed Nov 11 23:33:35 UTC 2020` | New build: 4.1.15/kt4-5135 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.13.3 | 4.1.15 | `#1 SMP PREEMPT Fri Sep 25 23:01:26 UTC 2020` | New build: 4.1.15/kt4-5135 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.13.2 | 4.1.15 | `#1 SMP PREEMPT Wed Aug 19 22:58:29 UTC 2020` | New build: 4.1.15/kt4-5135 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.13.1 | 4.1.15 | `#1 SMP PREEMPT Fri Jun 26 14:11:48 UTC 2020` | New build: 4.1.15/kt4-5135 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.12.5 | 4.1.15 | `#1 SMP PREEMPT Thu Mar 19 22:35:25 UTC 2020` | New build: 4.1.15/kt4-5125 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.12.4 | 4.1.15 | `#1 SMP PREEMPT Tue Feb 4 08:36:32 UTC 2020` | New build: 4.1.15/kt4-5125 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.12.3 | 4.1.15 | `#1 SMP PREEMPT Fri Nov 15 00:09:16 UTC 2019` | New build: 4.1.15/kt4-5125 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.12.2 | 4.1.15 | `#1 SMP PREEMPT Wed Sep 25 00:39:29 UTC 2019` | New build: 4.1.15/kt4-5125 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.12.1 | 4.1.15 | `#1 SMP PREEMPT Sat Jun 29 10:24:43 UTC 2019` | New build: 4.1.15/kt4-5121 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.11.2 | 4.1.15 | `#1 SMP PREEMPT Wed May 22 22:05:28 UTC 2019` | New build: 4.1.15/kt4-5121 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| KT4 (basic 2019) | 5.11.1 | 4.1.15 | `#1 SMP PREEMPT Wed Mar 20 02:00:34 UTC 2019` | New build: 4.1.15/kt4-5121 (Amazon source, all CRCs match the device) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.18.3 | 4.1.15 | `#1 SMP PREEMPT Thu Apr 24 01:42:55 UTC 2025` | Added: 4.1.15/ko3-5182 (inferred: Amazon hasn't published 5.18.3, so its CRCs can't be checked one by one; the 5.18.1, 5.18.2 and 5.18.2.1.1 kernels have identical configs and all 8200 exported CRCs identical, and 5.18.3's kernel build date falls between them. If a CRC doesn't match, insmod refuses the module outright) | Needs real-device confirmation (a user has reported this firmware) |
| Oasis 3 | 5.18.2.1.1 | 4.1.15 | `#1 SMP PREEMPT Fri Jul 17 06:31:29 UTC 2026` | Shipped: 4.1.15/ko3-5182 | Real devices: module loaded in 77 reports, Android booted in 78 |
| Oasis 3 | 5.18.2 | 4.1.15 | `#1 SMP PREEMPT Thu Apr 10 01:17:06 UTC 2025` | Shipped: 4.1.15/ko3-5182 | Real devices: module loaded in 5 reports, Android booted in 4 |
| Oasis 3 | 5.18.1 | 4.1.15 | `#1 SMP PREEMPT Fri Mar 14 08:44:30 UTC 2025` | Added: 4.1.15/ko3-5182 (config and all exported CRCs identical to the set's kernel) | Needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.17.1.0.3 | 4.1.15 | `#1 SMP PREEMPT Thu Nov 28 11:50:55 UTC 2024` | Shipped: 4.1.15/ko3-5171003 | — |
| Oasis 3 | 5.17.1 | 4.1.15 | `#1 SMP PREEMPT Sun Oct 6 01:36:55 UTC 2024` | Shipped: 4.1.15/ko3-5171003 | — |
| Oasis 3 | 5.16.21 | 4.1.15 | `#1 SMP PREEMPT Mon Aug 19 05:25:03 UTC 2024` | Shipped: 4.1.15/ko3-5171003 | — |
| Oasis 3 | 5.16.10.0.1 | 4.1.15 | `#1 SMP PREEMPT Thu Jul 18 03:57:00 UTC 2024` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 3 | 5.16.9 | 4.1.15 | `#1 SMP PREEMPT Fri May 31 08:29:12 UTC 2024` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 3 | 5.16.8 | 4.1.15 | `#1 SMP PREEMPT Wed Mar 20 09:54:47 UTC 2024` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 3 | 5.16.7 | 4.1.15 | `#1 SMP PREEMPT Sat Feb 10 01:31:13 UTC 2024` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 3 | 5.16.6 | 4.1.15 | `#1 SMP PREEMPT Wed Dec 20 01:30:35 UTC 2023` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 3 | 5.16.5 | 4.1.15 | `#1 SMP PREEMPT Wed Nov 1 10:08:51 UTC 2023` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 3 | 5.16.4 | 4.1.15 | `#1 SMP PREEMPT Fri Oct 6 09:51:36 UTC 2023` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 3 | 5.16.3.1 | 4.1.15 | `#1 SMP PREEMPT Fri Sep 29 05:27:04 UTC 2023` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 3 | 5.16.3 | 4.1.15 | `#1 SMP PREEMPT Wed Aug 23 04:04:05 UTC 2023` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 3 | 5.16.2.1.1 | 4.1.15 | `#1 SMP PREEMPT Tue Aug 1 11:50:12 UTC 2023` | Shipped: 4.1.15/oa2-5162 | Real devices: module loaded in 25 reports, Android booted in 25 |
| Oasis 3 | 5.16.2.1 | 4.1.15 | `#1 SMP PREEMPT Sat Jun 10 01:56:56 UTC 2023` | Shipped: 4.1.15/ko3-5161001 | — |
| Oasis 3 | 5.15.1.1 | 4.1.15 | `#1 SMP PREEMPT Fri Feb 10 03:42:48 UTC 2023` | Shipped: 4.1.15/ko3-5151 | — |
| Oasis 3 | 5.15.1 | 4.1.15 | `#1 SMP PREEMPT Wed Sep 21 16:53:02 UTC 2022` | Shipped: 4.1.15/ko3-5151 | Real devices: module loaded in 1 reports, Android booted in 1 |
| Oasis 3 | 5.14.3.2 | 4.1.15 | `#1 SMP PREEMPT Wed Jul 27 16:18:57 UTC 2022` | Shipped: 4.1.15/ko3-5151 | — |
| Oasis 3 | 5.14.3.0.1 | 4.1.15 | `#1 SMP PREEMPT Wed May 4 17:57:25 UTC 2022` | Shipped: 4.1.15/ko3-5151 | Real devices: module loaded in 1 reports, Android booted in 1 |
| Oasis 3 | 5.14.3 | 4.1.15 | `#1 SMP PREEMPT Sat Apr 9 01:19:24 UTC 2022` | Shipped: 4.1.15/ko3-5151 | — |
| Oasis 3 | 5.14.2 | 4.1.15 | `#1 SMP PREEMPT Tue Feb 1 01:31:42 UTC 2022` | Shipped: 4.1.15/ko3-5151 | Real devices: module loaded in 4 reports, Android booted in 4 |
| Oasis 3 | 5.14.1 | 4.1.15 | `#1 SMP PREEMPT Thu Sep 23 01:14:43 UTC 2021` | Shipped: 4.1.15/ko3-5151 | — |
| Oasis 3 | 5.13.7 | 4.1.15 | `#1 SMP PREEMPT Sat Jul 31 01:05:46 UTC 2021` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.13.6 | 4.1.15 | `#1 SMP PREEMPT Thu Apr 8 09:27:28 UTC 2021` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.13.5 | 4.1.15 | `#1 SMP PREEMPT Wed Feb 17 16:21:53 UTC 2021` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.13.4 | 4.1.15 | `#1 SMP PREEMPT Wed Nov 11 23:36:17 UTC 2020` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.13.3 | 4.1.15 | `#1 SMP PREEMPT Fri Sep 25 23:01:49 UTC 2020` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.13.2 | 4.1.15 | `#1 SMP PREEMPT Wed Aug 19 22:56:31 UTC 2020` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.13.1 | 4.1.15 | `#1 SMP PREEMPT Fri Jun 26 13:26:49 UTC 2020` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.12.5 | 4.1.15 | `#1 SMP PREEMPT Fri Mar 20 08:01:56 UTC 2020` | Added: 4.1.15/ko3-5151 (config and all exported CRCs identical to the set's kernel) | Same modules verified in the emulator (Oasis 2 5.13.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.12.4 | 4.1.15 | `#1 SMP PREEMPT Tue Feb 4 08:37:16 UTC 2020` | New build: 4.1.15/oa2-5124 (CRC fix-up on 3 binder imports, offsets verified) | Same modules verified in the emulator (Oasis 2 5.12.4); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.12.3 | 4.1.15 | `#1 SMP PREEMPT Fri Nov 15 00:04:28 UTC 2019` | New build: 4.1.15/oa2-5123 (CRC fix-up on 3 binder imports, offsets verified) | Same modules verified in the emulator (Oasis 2 5.12.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.12.2 | 4.1.15 | `#1 SMP PREEMPT Wed Sep 25 00:36:15 UTC 2019` | New build: 4.1.15/oa2-5123 (CRC fix-up on 3 binder imports, offsets verified) | Same modules verified in the emulator (Oasis 2 5.12.3); this firmware needs real-device confirmation (CRCs checked one by one) |
| Oasis 3 | 5.12.1.1 | 4.1.15 | `#1 SMP PREEMPT Wed Jul 17 18:15:40 UTC 2019` | New build: 4.1.15/oa2-5121 (Amazon source, all CRCs match the device) | Same modules verified in the emulator (Oasis 2 5.12.1); this firmware needs real-device confirmation (CRCs checked one by one) |

Totals: shipped 275, new builds 109, added 23.
