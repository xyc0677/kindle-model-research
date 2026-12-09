# Kindle 全机型、全固件适配研究

在越狱的 Kindle 上运行 Android 7.1（[VeraDroid](https://github.com/xyc0677/veradroid) / [VeraDroid Mini](https://github.com/xyc0677/veradroid-mini)）的过程中，我们把 PW2 到 PW7、KT2 到 KT7、Voyage、Oasis 1–3 的固件和内核逐个过了一遍。这里整理出对其他人也有用的部分。

| 文档 | 内容 |
|---|---|
| [kernel-coverage.md](kernel-coverage.md) | 10 个老机型、407 个正式固件对应的内核版本、编译串，binder / uinput / zram 模块从哪来、怎么验证的 |
| [lessons.md](lessons.md) | 在老 Kindle 上跑 Android 踩过的坑：内核、内存、启动、电源、墨水屏、模拟器 |
| [ux-findings.md](ux-findings.md) | 用户诊断的聚合统计：各机型开机耗时、应用死掉的原因、同机型体验差别从哪来 |
| [emulator.md](emulator.md) | 用 QEMU 模拟器测全部机型的做法 |

## 说明

- 本仓库只有文档，不含任何亚马逊固件、系统盘或内核文件。内核源码来自亚马逊公开的 GPL 包。
- 统计数据只公开聚合结果，不含任何用户的原始日志、设备序列号或网络信息。
- 与亚马逊无关。越狱和在 Kindle 上运行第三方系统有风险，请自行判断。
- 文档按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 共享，转载请注明出处。

---

**English summary.** Notes from porting Android 7.1 (VeraDroid) to every jailbroken Kindle from PW2 to PW7: a kernel/firmware table for 407 firmware releases of 10 older models (where binder/uinput/zram modules come from and how they were verified), lessons learned on 256–512 MB devices, aggregated field statistics, and how we test all models in QEMU. Documentation only — no Amazon firmware or kernel binaries. Not affiliated with Amazon.
