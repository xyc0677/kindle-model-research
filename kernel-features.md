[English](kernel-features.en.md) | 中文

# 各代 Kindle 内核支持哪些功能

从亚马逊正式固件里取出的内核配置（IKCONFIG）。老机型（3.0 / 3.10 / 4.1）逐个扫了全部 407 个固件；新机型（4.9 / 5.15）取的是 2026 年的最新固件。每列取该内核家族里最新固件的状态，中途才打开的功能见脚注。

✅ 编进内核　M 编成模块　— 没有

想在 Kindle 上跑容器、Android 或其他 Linux 用户空间，先看这张表：binder、命名空间、cgroup、seccomp、zram 缺哪个，就要自己补模块或绕开。补 binder / uinput / zram 模块的办法见 [kernel-coverage.md](kernel-coverage.md)。

| 功能 | 3.0.35<br><small>PW2 / KT2 / Voyage / PW3 / Oasis 1</small> | 3.10.53<br><small>KT3</small> | 4.1.15<br><small>PW4 / KT4 / Oasis 2 / Oasis 3</small> | 4.9.77<br><small>PW5 / KT5 / KT6 / Scribe 1 / Scribe 2</small> | 5.15.41<br><small>PW6 / Colorsoft</small> |
|---|---|---|---|---|---|
| **Android** | | | | | |
| binder IPC <small>`ANDROID_BINDER_IPC`</small> | — | — | — | ✅ | ✅ |
| binderfs <small>`ANDROID_BINDERFS`</small> | — | — | — | — | — |
| ashmem <small>`ASHMEM`</small> | — | — | — | — | — |
| ION <small>`ION`</small> | — | — | — | — | — |
| 内核 LMK <small>`ANDROID_LOW_MEMORY_KILLER`</small> | — | — | — | — | — |
| **容器** | | | | | |
| 命名空间总开关 <small>`NAMESPACES`</small> | — | — | ✅<sup>c</sup> | ✅ | ✅ |
| UTS ns <small>`UTS_NS`</small> | — | — | ✅<sup>c</sup> | ✅ | ✅ |
| IPC ns <small>`IPC_NS`</small> | — | — | ✅<sup>c</sup> | ✅ | ✅ |
| PID ns <small>`PID_NS`</small> | — | — | ✅<sup>c</sup> | ✅ | ✅ |
| network ns <small>`NET_NS`</small> | — | — | ✅<sup>c</sup> | ✅ | ✅ |
| user ns <small>`USER_NS`</small> | — | — | ✅<sup>c</sup> | ✅ | ✅ |
| cgroups <small>`CGROUPS`</small> | — | ✅ | ✅<sup>a</sup> | ✅ | ✅ |
| freezer cgroup <small>`CGROUP_FREEZER`</small> | — | — | — | ✅ | ✅ |
| memory cgroup <small>`MEMCG`</small> | — | — | ✅<sup>a</sup> | ✅ | ✅ |
| cpusets <small>`CPUSETS`</small> | — | — | — | ✅ | ✅ |
| CPU cgroup <small>`CGROUP_SCHED`</small> | — | — | — | ✅ | ✅ |
| seccomp <small>`SECCOMP`</small> | — | — | — | ✅ | ✅ |
| seccomp-bpf <small>`SECCOMP_FILTER`</small> | — | — | — | ✅ | ✅ |
| SELinux <small>`SECURITY_SELINUX`</small> | — | — | — | ✅ | ✅ |
| **内存** | | | | | |
| swap <small>`SWAP`</small> | ✅ | ✅ | ✅ | ✅ | ✅ |
| zram <small>`ZRAM`</small> | — | — | ✅<sup>b</sup> | ✅ | ✅ |
| zsmalloc <small>`ZSMALLOC`</small> | — | — | ✅<sup>b</sup> | ✅ | ✅ |
| KSM <small>`KSM`</small> | ✅ | — | — | — | — |
| CMA <small>`CMA`</small> | — | ✅ | ✅ | ✅ | — |
| highmem <small>`HIGHMEM`</small> | — | ✅ | ✅<sup>d</sup> | ✅ | ✅ |
| 2G/2G split <small>`VMSPLIT_2G`</small> | ✅<sup>e</sup> | ✅ | ✅ | — | — |
| PSI <small>`PSI`</small> | — | — | — | — | — |
| **文件系统** | | | | | |
| overlayfs <small>`OVERLAY_FS`</small> | — | — | — | — | — |
| FUSE <small>`FUSE_FS`</small> | M | M | ✅ | ✅ | ✅ |
| squashfs <small>`SQUASHFS`</small> | ✅ | ✅<sup>f</sup> | ✅ | ✅ | ✅ |
| squashfs xz <small>`SQUASHFS_XZ`</small> | — | — | — | — | — |
| ext4 <small>`EXT4_FS`</small> | — | ✅ | ✅ | ✅ | ✅ |
| f2fs <small>`F2FS_FS`</small> | — | — | — | — | — |
| vfat <small>`VFAT_FS`</small> | ✅ | ✅ | ✅ | ✅ | ✅ |
| exfat <small>`EXFAT_FS`</small> | — | — | — | — | — |
| ntfs <small>`NTFS_FS`</small> | — | — | — | — | — |
| loop <small>`BLK_DEV_LOOP`</small> | ✅ | ✅ | ✅ | ✅ | ✅ |
| devtmpfs <small>`DEVTMPFS`</small> | — | ✅ | ✅ | ✅ | ✅ |
| **网络** | | | | | |
| tun/tap <small>`TUN`</small> | — | — | — | ✅ | ✅ |
| veth <small>`VETH`</small> | — | — | — | — | — |
| bridge <small>`BRIDGE`</small> | — | — | — | ✅ | ✅ |
| netfilter <small>`NETFILTER`</small> | ✅ | — | ✅ | ✅ | ✅ |
| conntrack <small>`NF_CONNTRACK`</small> | ✅ | — | ✅ | ✅ | ✅ |
| iptables <small>`IP_NF_IPTABLES`</small> | ✅ | — | ✅ | ✅ | ✅ |
| NAT <small>`NF_NAT`</small> | — | — | ✅ | ✅ | ✅ |
| IPv6 <small>`IPV6`</small> | — | — | — | ✅ | ✅ |
| WireGuard <small>`WIREGUARD`</small> | — | — | — | — | — |
| **输入与 USB** | | | | | |
| uinput <small>`INPUT_UINPUT`</small> | ✅ | — | — | ✅ | ✅ |
| HID <small>`HID`</small> | — | ✅ | ✅ | ✅ | ✅ |
| hidraw <small>`HIDRAW`</small> | — | — | — | ✅ | ✅ |
| Bluetooth <small>`BT`</small> | — | — | ✅ | — | — |
| USB gadget <small>`USB_GADGET`</small> | M | ✅ | ✅ | ✅ | ✅ |
| USB configfs <small>`USB_CONFIGFS`</small> | — | — | M | M | M |
| FunctionFS <small>`USB_FUNCTIONFS`</small> | — | — | M | M | M |
| **内核** | | | | | |
| SMP <small>`SMP`</small> | — | — | ✅ | ✅ | ✅ |
| PREEMPT <small>`PREEMPT`</small> | ✅<sup>g</sup> | ✅ | ✅ | ✅ | ✅ |
| modules <small>`MODULES`</small> | ✅ | ✅ | ✅ | ✅ | ✅ |
| MODVERSIONS <small>`MODVERSIONS`</small> | — | — | ✅ | ✅ | ✅ |
| module signing <small>`MODULE_SIG`</small> | — | — | — | — | — |
| /proc/config.gz <small>`IKCONFIG_PROC`</small> | ✅ | ✅ | ✅ | ✅ | ✅ |
| kallsyms (all) <small>`KALLSYMS_ALL`</small> | — | — | ✅ | — | — |
| SysV IPC <small>`SYSVIPC`</small> | ✅ | ✅ | ✅ | ✅ | ✅ |
| POSIX mqueue <small>`POSIX_MQUEUE`</small> | — | — | — | — | — |
| fhandle <small>`FHANDLE`</small> | — | ✅ | ✅<sup>d</sup> | ✅ | ✅ |

**脚注**

- <sup>a</sup> 4.1.15：PW4 从 5.12.5、KT4 从 5.13.1、Oasis 2 / 3 从 5.12.5 起才有 memory cgroup（PW4、KT4 的 cgroups 总开关同时打开）。
- <sup>b</sup> 4.1.15：zram / zsmalloc 从 5.16.2.1 起才有，之前的固件要自带模块。
- <sup>c</sup> 4.1.15：命名空间从 5.18.1 起才有（PW4、KT4、Oasis 3）。Oasis 2 的最后一版固件是 5.16.2.1.1，一直没有。
- <sup>d</sup> 4.1.15：只有 Oasis 2 / 3 有。
- <sup>e</sup> 3.0.35：只有 Oasis 1 是 2G/2G 地址划分。
- <sup>f</sup> KT3：5.8.5 起才有 squashfs。
- <sup>g</sup> 3.0.35：PW2 5.4.x 没开 PREEMPT，5.6.5 起有。
- 3.0.35 没有 ext4，但有 ext2 / ext3（`EXT2_FS`、`EXT3_FS`），系统盘可以用 ext3。
