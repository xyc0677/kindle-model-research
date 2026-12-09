[中文](ux-findings.md) | English

# Experience Statistics from User Diagnostic Reports (2026-12)

The data comes from diagnostic reports voluntarily uploaded by VeraDroid / VeraDroid Mini users, about 850 in total. Only aggregated numbers are published here; no raw logs, serial numbers, or network information are published.
Numbers are either "number of diagnostic reports in which a phenomenon appeared" or medians; sample sizes are given alongside, and conclusions from small samples should only be taken as directional.

## Boot time (from start to Android boot completion, median / P90, seconds)

| Model | Median | P90 |
|---|---|---|
| PW6 | 16 | 21 |
| PW7 | 20 | 38 |
| PW5 | 33 | 77 |
| KT6 | 36 | 53 |
| Oasis 2 | 44 | 61 |
| Oasis 1 | 51 | 94 |
| PW3 | 53 | 100 |
| Oasis 3 | 56 | 68 |
| Voyage | 63 | 88 |
| KT4 | 64 | 96 |
| PW4 | 68 | 84 |
| KT2 (256 MB) | 199 | 244 |
| PW2 (256 MB) | 267 | 321 |

The 256 MB PW2 / KT2 take 3–5 minutes, the 512 MB older models 50–70 seconds, and PW6 and later about 20 seconds.

## Breakdown of causes for apps "dying while running"

Classified by what happened in the few minutes before each death (older models, about 520 deaths in total):

- **4.1 kernel (PW4 / Oasis 2 / Oasis 3)**: Where a cause was visible, it was always that the app ran too slowly in interpreted mode during cold start, triggered an ANR, and was killed by the system. It no longer occurs once AOT precompilation is installed.
- **3.0 kernel (Voyage / Oasis 1 / PW3)**:
  - A large share occurred within 3 minutes after boot, immediately followed by a "framework (system_server) restart" record. On checking, this record turned out to be false: the script was comparing against the system_server pid from the previous run.
  - Among the cases that fell back to the Kindle UI, 6 on Voyage and 4 on PW3 all occurred within 5 minutes after boot, before the app's first launch had completed; the watchdog script misjudged a slow cold start as repeated crashes.
- Another portion immediately followed the app being updated or reinstalled; the installation itself ended the old process, which is normal.

## Same model: why some find it laggy and others don't

Each model's devices were split into a "struggling" group (app repeatedly dying, falls back to the Kindle UI, or boot taking over 90 seconds) and a "smooth" group for comparison. Kernel, firmware, and memory are identical within a model; the differences lie in these areas:

| Model (struggling / smooth devices) | Share choosing "HD" refresh | Median Kindle storage usage | Median boot time |
|---|---|---|---|
| PW4 (6 / 9) | 4/6 vs 3/9 | 57.5% vs 47% | 116 s vs 61 s |
| PW3 (10 / 16) | 3/10 vs 2/16 | 72.5% vs 67% | 110 s vs 56 s |
| Voyage (6 / 9) | 5/6 vs 4/9 | 80% vs 62% | 69 s vs 52 s |
| Oasis 3 (4 / 5) | 3/4 vs 1/5 | 16% vs 57% (reversed) | 52 s vs 49 s |

Note: The refresh mode and storage columns only count diagnostic reports that include a settings file (the device counts in the table); the median boot time uses all diagnostic reports for that model (PW4 13 / 29 devices, PW3 16 / 22, Voyage 5 / 14, Oasis 3 8 / 17).

- **Refresh mode**: "HD (most accurate grayscale)" uses the most accurate grayscale refresh, which is noticeably slower on every refresh on older models; this is the most directly perceptible factor.
- **Storage usage**: The fuller the storage, the slower reads and writes become, affecting both boot and opening books.
- **Whether AOT precompilation is installed**: Little difference between the two groups (this has since been changed to install automatically after boot).
- Boot times differ by a factor of two, and the items above explain only part of it; the rest may relate to the Kindle's own background activity (library indexing, memory usage), which the diagnostic reports do not record and which has not yet been figured out.

## Method

1. From the diagnostic logs, extract the model (the `model profile` line), the kernel build string, the settings file, storage usage, and the timestamps of various events (boot completion, app launch, death, framework (system_server) restart, compilation).
2. Group by model, and for each "death" look at what happened within the preceding 10 seconds, 60 seconds, 3 minutes, and 15 minutes to classify the cause.
3. Compare settings and environment item by item between the "struggling" / "smooth" groups, find the items with the largest between-group differences, then reproduce them in the emulator to confirm.
