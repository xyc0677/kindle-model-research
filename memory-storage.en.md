[中文](memory-storage.md) | English

# Memory, storage and partition layout by model

Before running anything on a Kindle you need to know how much memory is left, where you can write, and how big each area is. The table aggregates 516 user diagnostic reports by model (median or most common value); aggregates only. "—" means no data for that field (older report versions don't collect those files). Raw aggregates: [data/field-aggregates.json](data/field-aggregates.json).

| Model | Reports | MemTotal (MB) | Available with Android running (MB) | eMMC (GB) | Root fs | Root size | /var | /var/local | /mnt/base-us fs | /mnt/us size | squashfs mounts |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PW2 | 12 | 248 | — | 2 | ext3 (ro) | 348.1M | tmpfs 32.0M | ext3 62.0M | vfat | 1.3G | 12 |
| KT2 | 3 | 248 | — | — | — | — | — — | — — | — | — | — |
| Voyage | 57 | 502 | — | 4 | ext3 (ro) | 437.4M | tmpfs 64.0M | ext3 62.0M | vfat | 3.0G | 12 |
| PW3 | 93 | 502 | — | 4 | ext3 (ro) | 437.4M | tmpfs 64.0M | ext3 62.0M | vfat | 3.0G | 13 |
| Oasis 1 | 29 | 498 | — | 4 | ext3 (rw) | 437.4M | tmpfs 64.0M | ext3 60.0M | vfat | 2.8G | 13 |
| KT3 | 13 | 500 | — | — | — | — | — — | — — | — | — | — |
| PW4 | 90 | 490 | 258 | — | ext3 (ro) | 493.6M | tmpfs 64.0M | ext3 231.9M | vfat | 6.2G | 16 |
| KT4 | 15 | 492 | 300 | — | ext3 (ro) | 493.6M | tmpfs 64.0M | ext3 86.0M | vfat | 2.8G | 15 |
| Oasis 2 | 37 | 482 | 251 | — | ext3 (ro) | 493.6M | tmpfs 64.0M | ext3 975.9M | vfat | 27.3G | 15 |
| Oasis 3 | 101 | 482 | 149 | — | ext3 (ro) | 493.6M | tmpfs 64.0M | ext3 975.9M | vfat | 27.3G | 16 |
| PW5 | 27 | 474 | 235 | 7 | ext3 (ro) | 493.6M | tmpfs 64.0M | ext3 229.9M | vfat | 6.2G | 18 |
| KT5 | 1 | 474 | — | — | — | — | — — | — — | — | — | — |
| KT6 | 7 | 970 | 502 | 14 | ext3 (ro) | 752.0M | tmpfs 64.0M | ext4 487.2M | ext4 | 11.5G | 16 |
| PW6 | 13 | 956 | 404 | 29 | ext3 (ro) | 748.2M | tmpfs 64.0M | ext4 973.4M | ext4 | 25.5G | 13 |
| PW7 | 7 | 956 | 325 | 29 | ext2 (ro) | 1.2G | tmpfs 64.0M | ext4 973.4M | ext4 | 25.0G | 15 |
| KT7 (2026) | 4 | 966 | 452 | 29 | ext2 (ro) | 1003.1M | tmpfs 64.0M | ext4 973.4M | ext4 | 25.2G | 14 |
| Scribe 3 | 6 | 1821 | 1032 | 58 | ext2 (ro) | 1.2G | tmpfs 128.0M | ext4 973.4M | ext4 | 52.2G | 22 |
| Scribe Colorsoft | 1 | 3767 | 2693 | 58 | ext2 (ro) | 1.5G | tmpfs 128.0M | ext4 973.4M | ext4 | 49.9G | 14 |

## Reading the table

- **MemTotal**: memory usable by the kernel, a bit below the nominal size (about 480–500 MB on 512 MB models, about 960 MB on 1 GB models).
- **Available with Android running**: `MemAvailable` while the Kindle's own UI and services *and* VeraDroid's Android are running. It varies a lot: about 150 MB on Oasis 3, about 260 MB on PW4. This is the headroom under full load — roughly what your own program can count on.
- **The root filesystem is read-only**: `/` is a read-only ext2 / ext3 mount on every model (a few jailbroken devices have it remounted read-write). To change system files you have to remount it read-write or use bind mounts / overlays — but the old kernels have no overlayfs (see [kernel-features.en.md](kernel-features.en.md)).
- **/var is a 64 MB tmpfs** (32 MB on PW2, 128 MB on Scribe 3 / Scribe Colorsoft); it is lost on power-off and lives in RAM, so don't put large files there.
- **/var/local** is a persistent ext3 / ext4 partition holding the Kindle's own databases and settings, from 60 MB (older models) to about 970 MB (newer models).
- **/mnt/us** (what users see over USB) is `fuse.fsp` (Amazon's own FUSE layer). Underneath, **/mnt/base-us** is vfat on the older models (FAT32: no files over 4 GB, no permissions, no symlinks) and ext4 from KT6 / PW6 on. For large images or anything that needs Linux permissions, use /mnt/base-us directly and mind its filesystem.
- **squashfs mounts**: the Kindle keeps fonts, keyboards, TTS, Java libraries and more in read-only squashfs images on loop devices, usually 12–22 of them. Watch out if you run short of loop devices.
- **eMMC size** comes from `/proc/partitions`; newer models expose 10–13 partitions on mmcblk0, older models don't expose them directly.

## When memory is tight

- On 512 MB-class devices, with the Kindle UI still running, roughly 250 MB is left for anything else. Running a large app (e.g. the 120 MB WeRead) usually means freezing or stopping the Kindle Java framework and adding zram / swap.
- On the 4.1 kernel, zram only exists from firmware 5.16.2.1; the 3.0 kernel has none, so you have to ship a module (see [kernel-coverage.en.md](kernel-coverage.en.md)).
- A swap file on /mnt/base-us works on vfat too, but it must be a contiguously allocated file.
