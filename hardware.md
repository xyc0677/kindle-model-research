[English](hardware.en.md) | 中文

# 各机型硬件和内核一览

数据来源：带 * 的内存是用户诊断里实测的 `MemTotal`（内核可用内存，比标称少一些）；带 † 的是模拟器里给这个机型配的内存，没有真机实测。核数来自 `/proc/cpuinfo`（i.MX7 Dual 平时可能只开一个核）。触摸、Wi-Fi 芯片从内核日志里的驱动名认出来。主板代号来自固件和模拟器。“最后固件”是亚马逊给这个机型发的最后一个版本（截至 2026-12）；“—”表示我们没有可靠数据。

| 机型 | 主板代号 | 芯片（SoC） | 核数 | 内存 | 内核 | 屏宽（帧缓冲） | 触摸控制器 | Wi-Fi | 最后固件 |
|---|---|---|---|---|---|---|---|---|---|
| PW2 | pinot | i.MX6 SoloLite (wario) | 1 | 256 MB* | 3.0.35 | 758 | Cypress TrueTouch (cyttsp4) | Atheros AR6003 (ath6kl) | 5.12.2.2 |
| KT2 | bourbon | i.MX6 SoloLite (wario) | 1 | 256 MB* | 3.0.35 | 600 | — | Atheros AR6003 (ath6kl) | 5.12.2.2 |
| Voyage | icewine | i.MX6 SoloLite (wario) | 1 | 512 MB* | 3.0.35 | 1072 | Cypress TrueTouch (cyttsp4) | Atheros AR6003 (ath6kl) | 5.13.6 |
| PW3 | muscat | i.MX6 SoloLite (wario) | 1 | 512 MB* | 3.0.35 | 1072 | Cypress TrueTouch (cyttsp4) | Atheros AR6003 (ath6kl) | 5.16.2.1.1 |
| Oasis 1 | duet | i.MX6 SoloLite | 1 | 512 MB* | 3.0.35 | 1072 | Cypress TrueTouch (cyttsp4) | Broadcom (bcmdhd) | 5.16.2.1.1 |
| KT3 | eanab | i.MX6 SoloLite | 1 | 512 MB* | 3.10.53 | 600 | Neonode zForce (zforce2) | Broadcom (bcmdhd) | 5.16.2.1.1 |
| PW4 | rex | i.MX6 SLL | 1 | 480 MB* | 4.1.15 | 1072 | Goodix | Broadcom (bcmdhd) | 5.18.1.1.1 |
| KT4 | jaeger | i.MX6 SLL | 1 | 480 MB* | 4.1.15 | 600 | Cypress TrueTouch (cyttsp5) | Broadcom (bcmdhd) | 5.18.1.1.1 |
| Oasis 2 | zelda | i.MX7 Dual | 2 | 480 MB* | 4.1.15 | 1264 | Cypress TrueTouch (cyttsp5) | Broadcom (bcmdhd) | 5.16.2.1.1 |
| Oasis 3 | stinger | i.MX7 Dual | 2 | 480 MB* | 4.1.15 | 1264 | Cypress TrueTouch (cyttsp5) | Broadcom (bcmdhd) | 5.18.2.1.1 |
| PW5 | malbec | MediaTek MT8110 (bellatrix) | — | 480 MB* | 4.9.77 | 1236 | Parade TrueTouch TT7000 (pt_mt) | — | — |
| KT5 (2022) | cava | MediaTek MT8110 (bellatrix) | — | 480 MB* | 4.9.77 | 1072 | — | — | — |
| KT6 (2024) | rossini | MediaTek MT8110 (bellatrix) | — | 960 MB* | 4.9.77 | 1072 | — | — | — |
| Scribe 1 | barolo | MediaTek MT8113 (bellatrix3) | — | 1 GB† | 4.9.77 | — | — | — | — |
| Scribe 2 | pisco | MediaTek MT8113 (bellatrix3) | — | 1 GB† | 4.9.77 | — | — | — | — |
| PW6 | sangria | MediaTek MT8113 (bellatrix4) | — | 2 GB† | 5.15.41 | — | — | — | — |
| Colorsoft | sangria-color | MediaTek MT8113 (bellatrix4) | — | 2 GB† | 5.15.41 | — | — | — | — |
| PW7 | amaro | MediaTek MT8113 (bellatrix4) | — | 960 MB* | 5.15.41 | 1272 | — | — | — |

## 怎么认机型

- 机型在 `/proc/usid` 序列号前几位（亚马逊有对照表；VeraDroid 的修复脚本里有一份），认不出时可以看设备树的 `compatible` / `model`。
- 同一个 SoC 系列的机器，内核和驱动基本通用：i.MX6 SoloLite（wario）这一组共用 3.0.35 内核，i.MX6 SLL / i.MX7 这一组共用 4.1.15，MediaTek 的 4.9.77 / 5.15.41 自带 binder。
- 内核功能差别见 [kernel-features.md](kernel-features.md)，各固件的内核编译串见 [kernel-coverage.md](kernel-coverage.md)。
