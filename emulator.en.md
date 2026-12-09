[中文](emulator.md) | English

# Testing All Kindle Models with the Emulator

We use the open-source [katadelos/eink-emulator](https://github.com/katadelos/eink-emulator) (QEMU) to run real Kindle firmware. It does not include firmware; you have to download the firmware from Amazon yourself. This document only records how we use it; we do not distribute any firmware, system disks, or kernel files.

## Models

Models we have built and run on this emulator: PW2 (5.12.2), KT2, Voyage (5.13.6), PW3 (5.16.2), KT3 (5.16.2.1.1), Oasis 1, Oasis 2 (5.16.2), PW4 (5.18.1), KT4 (5.18.1), Oasis 3 (5.18.2), PW5 (5.18.2 / 5.19.2), PW6 (5.20.2).

## Approach

1. **Template machines**: Each model is installed once first (offline package unpacked, system disk built) and saved as a template. Each test layers a temporary overlay disk (qcow2 overlay) on top of the template, which is discarded after the test. This cut one gate run from half an hour to a few minutes.
2. **Watchdog**: Add `-action watchdog=debug` to the launch arguments. Otherwise, as soon as the host gets busy, the emulated hardware watchdog will reset the Kindle in the middle of a test.
3. **Preventing the screensaver**: During tests, run `lipc-set-prop -i com.lab126.powerd preventScreenSaver 1` every 15 seconds; otherwise the emulator goes into the screensaver. It must be run again after the guest reboots.
4. **Parallelism**: A 16-core host can run 12–14 instances at once without problems; with more, guests get starved and restarted by the watchdog (models with the 3.0 kernel fail first).
5. **Screenshots**: Android's `screencap` produces an empty file under the e-ink bridge; instead, read the Kindle framebuffer `/dev/fb0` directly (8-bit grayscale, reading each row by `stride`) and then convert it to an image.
6. **Tapping**: `uiautomator dump` is often killed by the system on 512 MB models. Instead, take a screenshot first, find the coordinates on the image, and then tap with `input tap`.

## Limitations

- Some very old firmware cannot run on the emulator; see item 16 in [lessons.en.md](lessons.en.md).
- CPU and storage speeds on the emulator differ from real devices, so timing-related conclusions should be checked against real devices or user diagnostic reports.
- For some models' templates, the `/mnt/us` partition is only about 1 GB, too small to hold large apps.
