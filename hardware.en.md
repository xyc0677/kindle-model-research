[中文](hardware.md) | English

# Hardware and kernel by model

Sources: RAM marked * is the `MemTotal` measured in user diagnostic reports (usable kernel memory, a little below the nominal size); RAM marked † is what the emulator gives that model, not measured on a real device. Core counts come from `/proc/cpuinfo` (the i.MX7 Dual often runs with one core online). Touch and Wi-Fi chips are identified from driver names in the kernel log. Board codenames come from the firmware and the emulator. "Last firmware" is the last release Amazon shipped for that model (as of 2026-12); "—" means we have no reliable data.

| Model | Board codename | SoC | Cores | RAM | Kernel | Width (framebuffer) | Touch controller | Wi-Fi | Last firmware |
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

## Identifying a model

- The model is encoded in the first characters of the serial in `/proc/usid` (Amazon publishes a list; VeraDroid's repair script carries one). When the serial is unknown, read the device tree's `compatible` / `model`.
- Machines on the same SoC family share kernels and drivers: the i.MX6 SoloLite (wario) group shares 3.0.35, the i.MX6 SLL / i.MX7 group shares 4.1.15, and the MediaTek 4.9.77 / 5.15.41 kernels have binder built in.
- Kernel feature differences: [kernel-features.en.md](kernel-features.en.md). Kernel build strings per firmware: [kernel-coverage.en.md](kernel-coverage.en.md).
