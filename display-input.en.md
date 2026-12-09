[中文](display-input.md) | English

# Display, touch, sensors and wireless drivers by model

Aggregated from user diagnostic reports: framebuffer resolution and depth, the driver modules Amazon loads (excluding the binder / uinput / zram etc. we load ourselves), the touch input device node and coordinate range, maximum front-light level, whether the warmth property is readable over lipc, screen density, and CPU cores online. "—" means no data. Raw aggregates: [data/field-aggregates.json](data/field-aggregates.json).

| Model | Framebuffer | Display driver | Touch device / range | Touch chip | Wi-Fi driver | Sensors | Max light level | lipc warmth property | Density (dpi) | Cores online |
|---|---|---|---|---|---|---|---|---|---|---|
| PW2 | 758x1024 8bpp | mxc_epdc_fb | /dev/input/event1 758x1024 | Cypress cyttsp4 | Atheros ath6kl | — | 25 | no | 213 | 1 |
| KT2 | 600x800 8bpp | — | /dev/input/event1 600x800 | — | — | — | — | — | — | — |
| Voyage | 1072x1448 8bpp | mxc_epdc_fb | /dev/input/event1 1072x1448 | Cypress cyttsp4 | Atheros ath6kl | ALS MAX44009 | 24 | no | 300 | 1 |
| PW3 | 1072x1448 8bpp | mxc_epdc_fb | /dev/input/event1 1072x1448 | Cypress cyttsp4 | Atheros ath6kl | — | 25 | no | 300 | 1 |
| Oasis 1 | 1072x1448 8bpp | mxc_epdc_fb | /dev/input/event3 1072x1448 | Cypress cyttsp4 | — | accel bma2x2 | 24 | no | 300 | 1 |
| KT3 | 600x800 8bpp | — | /dev/input/event0 600x800 | — | — | — | — | — | — | — |
| PW4 | 1072x1448 8bpp | mxc_epdc_v2_fb | /dev/input/event2 1072x1448 | Goodix gt9xx | Broadcom bcmdhd | — | 24 | no | 300 | 1 |
| KT4 | 600x800 8bpp | mxc_epdc_v2_fb | /dev/input/event2 600x800 | Cypress cyttsp5 | Broadcom bcmdhd | — | 24 | no | 160 | 1 |
| Oasis 2 | 1264x1680 8bpp | mxc_epdc_v2_fb | /dev/input/event9 1264x1680 | Cypress cyttsp5 | Broadcom bcmdhd | accel bma2x2 + ALS MAX44009 | 24 | no | 300 | 2 |
| Oasis 3 | 1264x1680 8bpp | mxc_epdc_v2_fb | /dev/input/event8 1264x1680 | Cypress cyttsp5 | Broadcom bcmdhd | accel bma2x2 + ALS MAX44009 | 24 | yes | 300 | 2 |
| PW5 | 1236x1648 8bpp | hwtcon_v2 | /dev/input/event1 1236x1648 | Parade (pt) | MediaTek gen4m | ALS OPT3001 | 24 | yes | 300 | 2 |
| KT5 | — | — | — | — | — | — | — | — | — | — |
| KT6 | 1072x1448 8bpp | hwtcon_v2 | /dev/input/event1 1072x1448 | Goodix + Parade (pt) | MediaTek gen4m | — | 24 | no | 300 | 2 |
| PW6 | 1272x1696 8bpp | hwtcon_v2 | /dev/input/event1 1272x1696 | Parade (pt) | MediaTek gen4m | accel LIS2DU12 + ALS OPT3001 | — | no | 300 | 2 |
| PW7 | 1272x1696 8bpp | hwtcon_v2 | /dev/input/event3 1272x1696 | Parade (pt) | MediaTek gen4m | accel LIS2DU12 + ALS OPT3001 | 24 | no | 300 | 2 |
| KT7 (2026) | 1072x1448 8bpp | hwtcon_v2 | /dev/input/event1 1072x1448 | Goodix + Parade (pt) | MediaTek gen4m | — | 24 | no | 300 | 2 |
| Scribe 3 | 1986x2648 8bpp | hwtcon | /dev/input/event3 1986x2648 | Parade (pt) + Wacom (pen) | MediaTek gen4m | IMU LSM6DSO16IS + ALS OPT3001 | 24 | no | 300 | 4 |
| Scribe Colorsoft | 1986x2648 32bpp | hwtcon | /dev/input/event3 1986x2648 | Parade (pt) + Wacom (pen) | MediaTek gen4m | IMU LSM6DSO16IS + ALS OPT3001 | 24 | yes | 300 | 4 |

## Takeaways

- **Three generations of display driver**: `mxc_epdc_fb` on the older i.MX6 SoloLite models (3.0 kernel), `mxc_epdc_v2_fb` on PW4 / KT4 / Oasis 2 / Oasis 3 (4.1), and `hwtcon_v2` on the MediaTek models (`hwtcon` on Scribe 3 / Scribe Colorsoft). The refresh ioctls are completely different, so e-ink code has to handle each; [FBInk](https://github.com/NiLuJe/FBInk) wraps the first two.
- **FBInk doesn't recognise the 2026 KT7 yet** (reports show "Unidentified Kindle device 6HR / 6HN"). Its framebuffer id is `hwtcon_v2`, the same family as KT6 / PW6, so you can refresh it yourself with the MTK ioctl; that's how we work around it.
- **Framebuffers are 8-bit grayscale** (32-bit color on Scribe Colorsoft). The stride is often a little wider than the visible width — e.g. PW3 is 1072 wide with a 1088 stride — so use the stride when reading or writing rows.
- **Touch device nodes are not fixed**: on the same 1072×1448 panel, PW3 uses event1, PW4 event2, Oasis 1 event3; Oasis 2 / 3 use event8 or event9. Don't hard-code them; find the device via `/proc/bus/input/devices` or by its coordinate range.
- **Touch controllers**: mostly Cypress (cyttsp4 / cyttsp5) on older models, Goodix gt9xx on PW4, Neonode zForce (infrared) on KT3, Parade on most MediaTek models; different batches of one model can use different chips (both Goodix and Parade seen on KT6 and KT7). The Scribe series adds a Wacom pen digitizer.
- **Front light** usually has levels 0–24 (0–25 on PW2 / PW3). Warmth is readable over lipc as `currentAmberLevel` on Oasis 3 and PW5; on PW6 and other newer models it isn't, which doesn't mean the hardware lacks a warm light.
- **Sensors**: the Oasis line has an accelerometer (screen rotation, page-button orientation) and an ambient light sensor; PW6 / PW7 have a LIS2DU12 accelerometer and an OPT3001 light sensor; Scribe 3 has a 6-axis IMU.
- **Wi-Fi drivers**: Atheros ath6kl (older models) → Broadcom bcmdhd (PW4 / KT4 / Oasis 2 / 3) → MediaTek gen4m (PW5 and later).
- **Cores online**: the i.MX7 Dual in Oasis 2 / 3 normally runs two cores, occasionally one; MediaTek models have two cores, Scribe 3 has four.
