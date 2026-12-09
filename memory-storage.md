[English](memory-storage.en.md) | 中文

# 各机型内存、存储和分区布局

想在 Kindle 上跑任何东西，先要知道还剩多少内存、能往哪儿写、每块空间有多大。下表从 516 份用户诊断里按机型汇总（取中位数或最常见的值），只有聚合结果。“—”表示这一项没有数据（老版本诊断不收这些文件）。原始聚合值在 [data/field-aggregates.json](data/field-aggregates.json)。

| 机型 | 诊断份数 | MemTotal (MB) | Android 运行时可用 (MB) | eMMC (GB) | 根分区 | 根分区大小 | /var | /var/local | /mnt/base-us 文件系统 | /mnt/us 大小 | squashfs 挂载数 |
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

## 怎么看这张表

- **MemTotal**：内核能用的内存，比标称少一截（512 MB 机型约 480–500 MB，1 GB 机型约 960 MB）。
- **Android 运行时可用**：Kindle 自己的界面和服务、再加上 VeraDroid 的 Android 一起跑着时，`MemAvailable` 还剩多少。差别很大：Oasis 3 只剩 150 MB 左右，PW4 约 260 MB。这一列反映的是“满载”时的余量，你自己的程序能用的大概就是这么多。
- **根分区是只读的**：所有机型的 `/` 都是只读挂载的 ext2 / ext3（个别越狱设备被改成了可写）。要改系统文件，得先重新挂成可写，或者用 bind mount、overlay 的办法；但老内核没有 overlayfs（见 [kernel-features.md](kernel-features.md)）。
- **/var 是 64 MB 的 tmpfs**（PW2 是 32 MB，Scribe 3 / Scribe Colorsoft 是 128 MB），断电就没；不要往里放大文件，它占的是内存。
- **/var/local** 是 ext3 / ext4 的持久分区，Kindle 自己的数据库、设置都在这里，从 60 MB（老机型）到 970 MB（新机型）不等。
- **/mnt/us**（用户在 USB 里看到的那块）是 `fuse.fsp`（亚马逊自己的 FUSE 层），底下的 **/mnt/base-us** 在老机型上是 vfat（FAT32：单文件不能超过 4 GB，不支持权限和软链接），从 KT6 / PW6 起换成了 ext4。要放大镜像或者需要 Linux 权限的东西，直接用 /mnt/base-us 并且注意它的文件系统。
- **squashfs 挂载数**：Kindle 把字体、键盘、语音、Java 库等放在一堆只读的 squashfs 镜像里，用 loop 挂上，一般 12–22 个。loop 设备不够用时要留意。
- **eMMC 容量**来自 `/proc/partitions`；新机型在 mmcblk0 上有 10–13 个分区，老机型的分区不直接暴露。

## 内存吃紧时的经验

- 512 MB 级的机器，Kindle 界面不停的话，能给别的程序的大约只有 250 MB；要跑大应用（比如 120 MB 的微信读书），通常要把 Kindle 的 Java 框架冻结或停掉，再加 zram / swap。
- zram 在 4.1 内核上从固件 5.16.2.1 起才有，3.0 内核没有，要自带模块（见 [kernel-coverage.md](kernel-coverage.md)）。
- swap 文件放在 /mnt/base-us 上时，vfat 也能用，但要用连续分配的文件。
