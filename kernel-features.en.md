[中文](kernel-features.md) | English

# Which kernel features each Kindle generation has

Kernel configs (IKCONFIG) pulled from Amazon's official firmware. For the older models (3.0 / 3.10 / 4.1) all 407 releases were scanned; for the newer ones (4.9 / 5.15) the latest 2026 firmware. Each column shows the newest firmware of that kernel family; features that appear part-way through are footnoted.

✅ built in　M module　— absent

If you want to run containers, Android or another Linux userspace on a Kindle, start here: whichever of binder, namespaces, cgroups, seccomp or zram is missing, you have to ship a module or work around it. How we build binder / uinput / zram modules: [kernel-coverage.en.md](kernel-coverage.en.md).

| Feature | 3.0.35<br><small>PW2 / KT2 / Voyage / PW3 / Oasis 1</small> | 3.10.53<br><small>KT3</small> | 4.1.15<br><small>PW4 / KT4 / Oasis 2 / Oasis 3</small> | 4.9.77<br><small>PW5 / KT5 / KT6 / Scribe 1 / Scribe 2</small> | 5.15.41<br><small>PW6 / Colorsoft</small> |
|---|---|---|---|---|---|
| **Android** | | | | | |
| binder IPC <small>`ANDROID_BINDER_IPC`</small> | — | — | — | ✅ | ✅ |
| binderfs <small>`ANDROID_BINDERFS`</small> | — | — | — | — | — |
| ashmem <small>`ASHMEM`</small> | — | — | — | — | — |
| ION <small>`ION`</small> | — | — | — | — | — |
| in-kernel LMK <small>`ANDROID_LOW_MEMORY_KILLER`</small> | — | — | — | — | — |
| **Containers** | | | | | |
| namespaces <small>`NAMESPACES`</small> | — | — | ✅<sup>c</sup> | ✅ | ✅ |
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
| **Memory** | | | | | |
| swap <small>`SWAP`</small> | ✅ | ✅ | ✅ | ✅ | ✅ |
| zram <small>`ZRAM`</small> | — | — | ✅<sup>b</sup> | ✅ | ✅ |
| zsmalloc <small>`ZSMALLOC`</small> | — | — | ✅<sup>b</sup> | ✅ | ✅ |
| KSM <small>`KSM`</small> | ✅ | — | — | — | — |
| CMA <small>`CMA`</small> | — | ✅ | ✅ | ✅ | — |
| highmem <small>`HIGHMEM`</small> | — | ✅ | ✅<sup>d</sup> | ✅ | ✅ |
| 2G/2G split <small>`VMSPLIT_2G`</small> | ✅<sup>e</sup> | ✅ | ✅ | — | — |
| PSI <small>`PSI`</small> | — | — | — | — | — |
| **Filesystems** | | | | | |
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
| **Networking** | | | | | |
| tun/tap <small>`TUN`</small> | — | — | — | ✅ | ✅ |
| veth <small>`VETH`</small> | — | — | — | — | — |
| bridge <small>`BRIDGE`</small> | — | — | — | ✅ | ✅ |
| netfilter <small>`NETFILTER`</small> | ✅ | — | ✅ | ✅ | ✅ |
| conntrack <small>`NF_CONNTRACK`</small> | ✅ | — | ✅ | ✅ | ✅ |
| iptables <small>`IP_NF_IPTABLES`</small> | ✅ | — | ✅ | ✅ | ✅ |
| NAT <small>`NF_NAT`</small> | — | — | ✅ | ✅ | ✅ |
| IPv6 <small>`IPV6`</small> | — | — | — | ✅ | ✅ |
| WireGuard <small>`WIREGUARD`</small> | — | — | — | — | — |
| **Input & USB** | | | | | |
| uinput <small>`INPUT_UINPUT`</small> | ✅ | — | — | ✅ | ✅ |
| HID <small>`HID`</small> | — | ✅ | ✅ | ✅ | ✅ |
| hidraw <small>`HIDRAW`</small> | — | — | — | ✅ | ✅ |
| Bluetooth <small>`BT`</small> | — | — | ✅ | — | — |
| USB gadget <small>`USB_GADGET`</small> | M | ✅ | ✅ | ✅ | ✅ |
| USB configfs <small>`USB_CONFIGFS`</small> | — | — | M | M | M |
| FunctionFS <small>`USB_FUNCTIONFS`</small> | — | — | M | M | M |
| **Kernel** | | | | | |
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

**Notes**

- <sup>a</sup> 4.1.15: memory cgroup only from 5.12.5 (PW4, Oasis 2/3) or 5.13.1 (KT4); the cgroups switch on PW4/KT4 turns on at the same time.
- <sup>b</sup> 4.1.15: zram/zsmalloc only from 5.16.2.1; earlier firmware needs your own module.
- <sup>c</sup> 4.1.15: namespaces only from 5.18.1 (PW4, KT4, Oasis 3). Oasis 2's last firmware is 5.16.2.1.1, so it never gets them.
- <sup>d</sup> 4.1.15: Oasis 2/3 only.
- <sup>e</sup> 3.0.35: only Oasis 1 uses the 2G/2G split.
- <sup>f</sup> KT3: squashfs from 5.8.5.
- <sup>g</sup> 3.0.35: PW2 5.4.x has no PREEMPT; 5.6.5 and later do.
- 3.0.35 has no ext4 but does have ext2/ext3 (`EXT2_FS`, `EXT3_FS`), so an ext3 system image works.
