[English](emulator.en.md) | 中文

# 用模拟器测全部 Kindle 机型

我们用开源的 [katadelos/eink-emulator](https://github.com/katadelos/eink-emulator)（QEMU）跑真实的 Kindle 固件。它不附带固件，固件要自己从亚马逊下载。这里只记录我们的用法，不分发任何固件、系统盘或内核文件。

## 机型

在这台模拟器上建过、跑过的机型：PW2（5.12.2）、KT2、Voyage（5.13.6）、PW3（5.16.2）、KT3（5.16.2.1.1）、Oasis 1、Oasis 2（5.16.2）、PW4（5.18.1）、KT4（5.18.1）、Oasis 3（5.18.2）、PW5（5.18.2 / 5.19.2）、PW6（5.20.2）。

## 做法

1. **模板机**：每个机型先装好一次（解好离线包、建好系统盘），存成模板。每次测试在模板上叠一层临时覆盖盘（qcow2 overlay），测完丢掉。一次门禁从半小时缩到几分钟。
2. **看门狗**：启动参数加 `-action watchdog=debug`。否则宿主机一忙，模拟的硬件看门狗就会在测试途中把 Kindle 复位。
3. **防屏保**：测试期间每 15 秒执行一次 `lipc-set-prop -i com.lab126.powerd preventScreenSaver 1`，否则模拟器会进屏保。客户机重启后要重新执行。
4. **并行**：16 核的宿主机同时跑 12–14 台没有问题，再多客户机就会被饿死，被看门狗重启（3.0 内核的机型最先出问题）。
5. **截屏**：Android 的 `screencap` 在墨水屏桥接下得到的是空文件，可以直接读 Kindle 的帧缓冲 `/dev/fb0`（8 位灰度，按 `stride` 读每行），再转成图片。
6. **点按**：`uiautomator dump` 在 512 MB 机型上经常被系统杀掉。可以先截屏，从图上找到坐标，再用 `input tap` 点。

## 局限

- 部分很老的固件在模拟器上跑不起来，见 [lessons.md](lessons.md) 第 16 条。
- 模拟器上 CPU、存储速度和真机不同，耗时类结论要回到真机或用户诊断里核对。
- 有些机型的模板，`/mnt/us` 分区只有 1 GB 左右，装不下大应用。
