# 工具 · Tools

[中文](#中文) | [English](#english)

MIT 许可（见 [LICENSE](LICENSE)）。都是 VeraDroid 给老 Kindle 内核做 binder / uinput / zram 模块时写的，不需要设备、不需要开机，直接处理固件里的内核文件。

MIT licensed (see [LICENSE](LICENSE)). Written while building binder / uinput / zram modules for old Kindle kernels in VeraDroid. They work on the kernel files from a firmware update — no device and no boot needed.

## 中文

| 工具 | 做什么 | 用法 |
|---|---|---|
| `kimage.py` | 从 boot.img 或 zImage 解出原始内核（Image）和内核配置（IKCONFIG），打印编译串 | `kimage.py <boot.img\|zImage> <输出前缀>` |
| `kimg2.py` | 同上，处理 3.0.35 的 gzip zImage / uImage；不是 gzip 时转交 kimage.py | `kimg2.py <uImage\|zImage> <输出前缀>` |
| `kimgsyms.py` | 从原始内核 Image 还原 `/proc/kallsyms`（3.x / 4.1，需 `KALLSYMS_ALL`） | `kimgsyms.py <Image> [加载地址] > kallsyms` |
| `kcrc.py` | 读出内核全部导出符号的 CRC（MODVERSIONS），也就是模块必须带的那些 | `kcrc.py <Image> <kallsyms> > 设备.crcs` |
| `modcrc.py` | 查看、核对、改写模块的 `__versions` 表 | `modcrc.py show <ko>` / `check <ko> <crcs>` / `set <ko> <crcs> <输出.ko> <符号…>` |
| `fieldcmp.py` | 比较两个内核里同一函数用到的结构体字段偏移，不受寄存器分配影响；用来确认“源码和设备内核结构一致” | `fieldcmp.py <设备Image> <设备kallsyms> <我们Image> <System.map> <函数…>` |
| `funccmp.py` | 两个 ARM32 内核逐函数比较，找出亚马逊改过结构的地方 | `funccmp.py <设备Image> <设备kallsyms> <我们Image> <System.map> [函数…]` |
| `symclosure.py` | 用 genksyms 的类型展开判断哪些类型定义和设备一致 | `symclosure.py <带 KBUILD_SYMTYPES=1 编过的内核树> <设备.crcs> [类型…]` |
| `vd_compat.h` | 4.1 内核没导出给模块的几个函数，加载时经 `kallsyms_lookup_name` 解析 | 在 binder.c 里所有内核头文件之后 include |
| `vd_uaccess.h` | 把 `put_user` / `get_user` 改走 `copy_to/from_user`（亚马逊改了 `__put_user_N` 的调用约定，KT3 / PW3 上会 EFAULT） | 在 binder_main.c 里紧跟 binder.h include |
| `bindertest.c` | binder 驱动自检：协议版本、映射、context manager、跨进程事务往返；不依赖 libc | `arm-linux-gnueabihf-gcc -static -nostdlib -ffreestanding -fno-builtin -O2 -mcpu=cortex-a9 bindertest.c` |

`fieldcmp.py` / `funccmp.py` 需要 ARM 的 objdump，用环境变量 `OBJDUMP` 指定（默认找 `arm-linux-gnueabihf-objdump`）。整体做法见 [kernel-coverage.md](../kernel-coverage.md)。

## English

| Tool | What it does | Usage |
|---|---|---|
| `kimage.py` | Unpacks the raw kernel (Image) and kernel config (IKCONFIG) from a boot.img or zImage, prints the build string | `kimage.py <boot.img\|zImage> <out-prefix>` |
| `kimg2.py` | Same for 3.0.35 gzip zImages / uImages; hands non-gzip kernels to kimage.py | `kimg2.py <uImage\|zImage> <out-prefix>` |
| `kimgsyms.py` | Recovers `/proc/kallsyms` from a raw kernel Image (3.x / 4.1, needs `KALLSYMS_ALL`) | `kimgsyms.py <Image> [load-address] > kallsyms` |
| `kcrc.py` | Dumps every exported-symbol CRC (MODVERSIONS) — the CRCs a module must carry | `kcrc.py <Image> <kallsyms> > device.crcs` |
| `modcrc.py` | Shows, checks or rewrites a module's `__versions` table | `modcrc.py show <ko>` / `check <ko> <crcs>` / `set <ko> <crcs> <out.ko> <symbols…>` |
| `fieldcmp.py` | Compares the struct field offsets the same function uses in two kernels, independent of register allocation; used to confirm a source tree matches the device kernel | `fieldcmp.py <devImage> <devKallsyms> <ourImage> <System.map> <func…>` |
| `funccmp.py` | Function-by-function comparison of two ARM32 kernels, to find where Amazon changed structures | `funccmp.py <devImage> <devKallsyms> <ourImage> <System.map> [func…]` |
| `symclosure.py` | Uses genksyms type expansion to tell which type definitions provably match the device | `symclosure.py <tree built with KBUILD_SYMTYPES=1> <device.crcs> [type…]` |
| `vd_compat.h` | Resolves, at load time via `kallsyms_lookup_name`, the few functions the 4.1 kernels don't export to modules | Include in binder.c after all kernel headers |
| `vd_uaccess.h` | Routes `put_user` / `get_user` through `copy_to/from_user` (Amazon changed the `__put_user_N` calling convention; it EFAULTs on KT3 / PW3) | Include in binder_main.c right after binder.h |
| `bindertest.c` | binder driver self-test: protocol version, mmap, context manager, cross-process transaction round trip; no libc | `arm-linux-gnueabihf-gcc -static -nostdlib -ffreestanding -fno-builtin -O2 -mcpu=cortex-a9 bindertest.c` |

`fieldcmp.py` / `funccmp.py` need an ARM objdump; set `OBJDUMP` (default `arm-linux-gnueabihf-objdump`). The overall approach is described in [kernel-coverage.en.md](../kernel-coverage.en.md).
