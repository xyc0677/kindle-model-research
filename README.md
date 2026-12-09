# Kindle 全机型、全固件适配研究 · Kindle all-model, all-firmware research

[中文](#中文) | [English](#english)

---

## 中文

在越狱的 Kindle 上运行 Android 7.1（[VeraDroid](https://github.com/xyc0677/veradroid) / [VeraDroid Mini](https://github.com/xyc0677/veradroid-mini)）的过程中，我们把 PW2 到 PW7、KT2 到 KT7、Voyage、Oasis 1–3 的固件和内核逐个过了一遍。这里整理出对其他人也有用的部分：想在 Kindle 上跑 Android、容器、Linux 用户空间，或者给 Kindle 写插件、做越狱工具的人，都可以参考。

| 文档 | 内容 |
|---|---|
| [hardware.md](hardware.md) | 各机型硬件和内核一览：主板代号、芯片、核数、实测内存、内核版本、屏宽、触摸和 Wi-Fi 芯片 |
| [kernel-features.md](kernel-features.md) | 各代内核支持哪些功能：binder、命名空间、cgroup、seccomp、zram、overlayfs、FUSE、tun、uinput 等 64 项，以及它们从哪个固件开始打开 |
| [kernel-coverage.md](kernel-coverage.md) | 10 个老机型、407 个正式固件逐个的内核编译串，binder / uinput / zram 模块从哪来、怎么验证的 |
| [lessons.md](lessons.md) | 在老 Kindle 上跑 Android 踩过的坑：内核、内存、冷启动、屏保电源、墨水屏、模拟器 |
| [ux-findings.md](ux-findings.md) | 用户诊断的聚合统计：各机型开机耗时、应用死掉的原因、同一机型为什么有人觉得卡有人不觉得 |
| [emulator.md](emulator.md) | 用 QEMU 模拟器测全部机型的做法：模板机、看门狗、并行、截屏、点按 |
| [memory-storage.md](memory-storage.md) | 各机型内存和存储：MemTotal、Android 运行时还剩多少、只读根分区、/var、/var/local、/mnt/us 的文件系统和大小 |
| [display-input.md](display-input.md) | 各机型屏幕、触摸、传感器和 Wi-Fi 驱动：帧缓冲、驱动模块、触摸设备节点和坐标范围、背光、FBInk 认不出的新机型 |
| [powerd-lipc.md](powerd-lipc.md) | 电源服务和 lipc 实用手册：常用属性和事件、powerd 状态、超时和屏保的坑 |
| [data/](data/README.md) | 原始数据：28 份内核配置、26 组 4.1 内核符号 CRC 表（拿来给 PW4 / KT4 / Oasis 2/3 编模块）、414 个固件的索引、诊断聚合值 |
| [tools/](tools/README.md) | 工具源码（MIT）：从固件内核里提取配置和符号、读写模块 CRC、比对结构体偏移、binder 自检 |

### 几个最有用的结论

- **binder**：3.0 / 3.10 / 4.1 内核（PW2–PW4、KT2–KT4、Voyage、Oasis 1–3）都没有，要自己编模块；4.9 起（PW5 及以后）自带。
- **容器**：4.1 内核的 PW4 / KT4 / Oasis 3 从固件 5.18.1 起才有命名空间，5.16.2.1 起才有 zram；Oasis 2 停在 5.16，一直没有命名空间。3.0 内核什么都没有。
- **seccomp**：3.0 / 3.10 / 4.1 都没有，Android 的媒体服务一进 minijail 就会崩，要在开机时停掉。
- **固件下限**：5.10.1.x 及以前带 BusyBox 1.17，一般的 shell 脚本跑不起来；5.10.2 起是 BusyBox 1.28.3。
- **体验**：老机型上最影响“卡不卡”的是墨水屏刷新模式和存储占用，其次是大应用有没有预编译。

### 说明

- 不含任何亚马逊固件、系统盘或内核二进制文件；内核配置和符号 CRC 是从固件里提取的事实数据。内核源码来自亚马逊公开的 GPL 包，模拟器用的是开源的 [katadelos/eink-emulator](https://github.com/katadelos/eink-emulator)。
- 统计数据只公开聚合结果，不含任何用户的原始日志、设备序列号或网络信息。
- 与亚马逊无关。越狱和在 Kindle 上运行第三方系统有风险，请自行判断。
- 文档和数据按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 共享，`tools/` 里的代码按 [MIT](tools/LICENSE)，转载请注明出处。欢迎提 issue 补充你手上机型的数据。

---

## English

While porting Android 7.1 to jailbroken Kindles ([VeraDroid](https://github.com/xyc0677/veradroid) / [VeraDroid Mini](https://github.com/xyc0677/veradroid-mini)), we went through the firmware and kernel of every model from PW2 to PW7, KT2 to KT7, Voyage and Oasis 1–3. This repository collects the parts that are useful to others: anyone who wants to run Android, containers or a Linux userspace on a Kindle, or who writes Kindle extensions or jailbreak tools.

| Document | What's in it |
|---|---|
| [hardware.en.md](hardware.en.md) | Hardware and kernel by model: board codename, SoC, cores, measured RAM, kernel, screen width, touch and Wi-Fi chips |
| [kernel-features.en.md](kernel-features.en.md) | Which kernel features each generation has — binder, namespaces, cgroups, seccomp, zram, overlayfs, FUSE, tun, uinput and the rest of 64 options — and the firmware release where each one appears |
| [kernel-coverage.en.md](kernel-coverage.en.md) | Kernel build strings for all 407 official releases of 10 older models, and where the binder / uinput / zram modules come from and how they were verified |
| [lessons.en.md](lessons.en.md) | Lessons from running Android on old Kindles: kernel, memory, cold start, screensaver power, e-ink, emulator |
| [ux-findings.en.md](ux-findings.en.md) | Aggregated field statistics: boot times by model, why apps die, why the same model feels slow to some users and fine to others |
| [emulator.en.md](emulator.en.md) | How we test every model in QEMU: templates, watchdog, parallel runs, screenshots, taps |
| [memory-storage.en.md](memory-storage.en.md) | Memory and storage by model: MemTotal, what's left with Android running, read-only root, /var, /var/local, /mnt/us filesystem and size |
| [display-input.en.md](display-input.en.md) | Display, touch, sensors and Wi-Fi drivers by model: framebuffer, driver modules, touch device node and range, front light, newer models FBInk doesn't recognise |
| [powerd-lipc.en.md](powerd-lipc.en.md) | powerd and lipc reference: common properties and events, powerd states, timeout and screensaver pitfalls |
| [data/](data/README.md) | Raw data: 28 kernel configs, 26 sets of 4.1 kernel symbol CRCs (for building modules for PW4 / KT4 / Oasis 2/3), an index of 414 firmware releases, field aggregates |
| [tools/](tools/README.md) | Tool sources (MIT): extract configs and symbols from firmware kernels, read/write module CRCs, compare struct offsets, binder self-test |

### Key findings

- **binder**: missing on the 3.0 / 3.10 / 4.1 kernels (PW2–PW4, KT2–KT4, Voyage, Oasis 1–3), so you have to build a module; built in from 4.9 (PW5 and later).
- **Containers**: on the 4.1 kernel, PW4 / KT4 / Oasis 3 only get namespaces from firmware 5.18.1 and zram from 5.16.2.1; Oasis 2 stops at 5.16 and never gets namespaces. The 3.0 kernel has none of it.
- **seccomp**: absent on 3.0 / 3.10 / 4.1, so Android's media services crash as soon as they enter minijail and must be stopped at boot.
- **Firmware floor**: 5.10.1.x and older ship BusyBox 1.17, which breaks ordinary shell scripts; 5.10.2 and later have BusyBox 1.28.3.
- **Experience**: on older models, the e-ink refresh mode and how full the storage is matter most for how fast it feels, followed by whether large apps are AOT-precompiled.

### Notes

- No Amazon firmware, system images or kernel binaries; kernel configs and symbol CRCs are factual data extracted from the firmware. Kernel sources are Amazon's public GPL packages; the emulator is the open-source [katadelos/eink-emulator](https://github.com/katadelos/eink-emulator).
- Statistics are published only in aggregate: no raw user logs, device serials or network details.
- Not affiliated with Amazon. Jailbreaking and running third-party software on a Kindle is at your own risk.
- Documents and data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); code in `tools/` under [MIT](tools/LICENSE). Issues with data from your own model are welcome.
