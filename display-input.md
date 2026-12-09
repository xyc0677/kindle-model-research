[English](display-input.en.md) | 中文

# 各机型屏幕、触摸、传感器和无线驱动

从用户诊断里汇总：帧缓冲的分辨率和位深、亚马逊原厂加载的驱动模块（不含我们自己加载的 binder / uinput / zram 等）、触摸输入设备节点和坐标范围、背光最大档位、能不能通过 lipc 读到色温属性、屏幕密度、在线 CPU 核数。“—”表示没有数据。原始聚合值在 [data/field-aggregates.json](data/field-aggregates.json)。

| 机型 | 帧缓冲 | 屏幕驱动 | 触摸设备 / 坐标范围 | 触摸芯片 | Wi-Fi 驱动 | 传感器 | 背光最大档 | lipc 色温属性 | 密度 (dpi) | 在线核数 |
|---|---|---|---|---|---|---|---|---|---|---|
| PW2 | 758x1024 8bpp | mxc_epdc_fb | /dev/input/event1 758x1024 | Cypress cyttsp4 | Atheros ath6kl | — | 25 | 无 | 213 | 1 |
| KT2 | 600x800 8bpp | — | /dev/input/event1 600x800 | — | — | — | — | — | — | — |
| Voyage | 1072x1448 8bpp | mxc_epdc_fb | /dev/input/event1 1072x1448 | Cypress cyttsp4 | Atheros ath6kl | ALS MAX44009 | 24 | 无 | 300 | 1 |
| PW3 | 1072x1448 8bpp | mxc_epdc_fb | /dev/input/event1 1072x1448 | Cypress cyttsp4 | Atheros ath6kl | — | 25 | 无 | 300 | 1 |
| Oasis 1 | 1072x1448 8bpp | mxc_epdc_fb | /dev/input/event3 1072x1448 | Cypress cyttsp4 | — | accel bma2x2 | 24 | 无 | 300 | 1 |
| KT3 | 600x800 8bpp | — | /dev/input/event0 600x800 | — | — | — | — | — | — | — |
| PW4 | 1072x1448 8bpp | mxc_epdc_v2_fb | /dev/input/event2 1072x1448 | Goodix gt9xx | Broadcom bcmdhd | — | 24 | 无 | 300 | 1 |
| KT4 | 600x800 8bpp | mxc_epdc_v2_fb | /dev/input/event2 600x800 | Cypress cyttsp5 | Broadcom bcmdhd | — | 24 | 无 | 160 | 1 |
| Oasis 2 | 1264x1680 8bpp | mxc_epdc_v2_fb | /dev/input/event9 1264x1680 | Cypress cyttsp5 | Broadcom bcmdhd | accel bma2x2 + ALS MAX44009 | 24 | 无 | 300 | 2 |
| Oasis 3 | 1264x1680 8bpp | mxc_epdc_v2_fb | /dev/input/event8 1264x1680 | Cypress cyttsp5 | Broadcom bcmdhd | accel bma2x2 + ALS MAX44009 | 24 | 有 | 300 | 2 |
| PW5 | 1236x1648 8bpp | hwtcon_v2 | /dev/input/event1 1236x1648 | Parade (pt) | MediaTek gen4m | ALS OPT3001 | 24 | 有 | 300 | 2 |
| KT5 | — | — | — | — | — | — | — | — | — | — |
| KT6 | 1072x1448 8bpp | hwtcon_v2 | /dev/input/event1 1072x1448 | Goodix + Parade (pt) | MediaTek gen4m | — | 24 | 无 | 300 | 2 |
| PW6 | 1272x1696 8bpp | hwtcon_v2 | /dev/input/event1 1272x1696 | Parade (pt) | MediaTek gen4m | accel LIS2DU12 + ALS OPT3001 | — | 无 | 300 | 2 |
| PW7 | 1272x1696 8bpp | hwtcon_v2 | /dev/input/event3 1272x1696 | Parade (pt) | MediaTek gen4m | accel LIS2DU12 + ALS OPT3001 | 24 | 无 | 300 | 2 |
| KT7 (2026) | 1072x1448 8bpp | hwtcon_v2 | /dev/input/event1 1072x1448 | Goodix + Parade (pt) | MediaTek gen4m | — | 24 | 无 | 300 | 2 |
| Scribe 3 | 1986x2648 8bpp | hwtcon | /dev/input/event3 1986x2648 | Parade (pt) + Wacom (pen) | MediaTek gen4m | IMU LSM6DSO16IS + ALS OPT3001 | 24 | 无 | 300 | 4 |
| Scribe Colorsoft | 1986x2648 32bpp | hwtcon | /dev/input/event3 1986x2648 | Parade (pt) + Wacom (pen) | MediaTek gen4m | IMU LSM6DSO16IS + ALS OPT3001 | 24 | 有 | 300 | 4 |

## 要点

- **屏幕驱动分三代**：i.MX6 SoloLite 的老机型是 `mxc_epdc_fb`（3.0 内核），PW4 / KT4 / Oasis 2 / Oasis 3 是 `mxc_epdc_v2_fb`（4.1），MediaTek 的新机型是 `hwtcon_v2`（Scribe 3 / Scribe Colorsoft 是 `hwtcon`）。刷新的 ioctl 完全不同，写墨水屏程序要分别处理；[FBInk](https://github.com/NiLuJe/FBInk) 把前两代都封装好了。
- **FBInk 还认不出 2026 年的 KT7**（诊断里是 “Unidentified Kindle device 6HR / 6HN”）。它的帧缓冲 id 是 `hwtcon_v2`，和 KT6 / PW6 同一类，可以直接用 MTK 的刷新 ioctl 自己刷；我们就是这么绕过去的。
- **帧缓冲都是 8 位灰度**（Scribe Colorsoft 是 32 位彩色）。行宽（stride）往往比可见宽度大一点，比如 PW3 宽 1072、stride 1088，按行读写时要用 stride。
- **触摸设备节点不固定**：同样是 1072×1448 的屏，PW3 是 event1、PW4 是 event2、Oasis 1 是 event3；Oasis 2 / 3 在 event8 或 event9。不要写死，按 `/proc/bus/input/devices` 或坐标范围去找。
- **触摸芯片**：老机型多是 Cypress（cyttsp4 / cyttsp5），PW4 是 Goodix gt9xx，KT3 是 Neonode zForce（红外），MediaTek 机型多是 Parade；同一型号的不同批次也可能换芯片（KT6 / KT7 都见到了 Goodix 和 Parade 两种）。Scribe 系列另有 Wacom 笔。
- **背光**一般是 0–24 档（PW2 / PW3 是 0–25）。色温在 Oasis 3、PW5 上能通过 lipc 的 `currentAmberLevel` 读到；PW6 等新机型读不到，并不代表硬件没有暖光。
- **传感器**：Oasis 系列有加速度计（翻转屏幕、翻页键方向）和环境光传感器；PW6 / PW7 有加速度计 LIS2DU12 和光线传感器 OPT3001；Scribe 3 是六轴 IMU。
- **Wi-Fi 驱动**：Atheros ath6kl（老机型）→ Broadcom bcmdhd（PW4 / KT4 / Oasis 2 / 3）→ MediaTek gen4m（PW5 以后）。
- **在线核数**：i.MX7 Dual 的 Oasis 2 / 3 平时开两个核，偶尔只开一个；MediaTek 机型是两核，Scribe 3 是四核。
