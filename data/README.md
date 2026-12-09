# 数据文件 · Data files

[中文](#中文) | [English](#english)

## 中文

| 文件 | 内容 |
|---|---|
| `kernel-configs/*.config` | 从亚马逊正式固件里取出的内核配置（IKCONFIG），去重后 28 份：老机型 24 份（PW2、KT2、Voyage、PW3、Oasis 1、KT3、PW4、KT4、Oasis 2、Oasis 3 的全部 407 个固件），新机型 4 份（PW5、KT5、KT6、Scribe 1/2、PW6、Colorsoft 的最新固件） |
| `kernel-crcs/*.crcs` | 4.1.15 内核（PW4、KT4、Oasis 2、Oasis 3）导出符号的 CRC，去重后 26 组。每行 `0x<crc>\t<符号名>`，相当于 Module.symvers 的前两列 |
| `firmware-index.tsv` / `.json` | 每个固件一行：机型、固件版本、内核版本、`uname -v` 编译串、对应的配置文件和 CRC 文件名 |
| `field-aggregates.json` | 用户诊断按机型汇总后的数字（内存、分区大小、文件系统、驱动模块、触摸设备等），[memory-storage.md](../memory-storage.md) 和 [display-input.md](../display-input.md) 的表格就是从它生成的；只有聚合值，没有任何单台设备的数据 |

**文件名规则**：`<内核版本>_<机型>_<最早固件>-<最晚固件>_<内容哈希>`。同一份配置可能跨好几个机型、好几段固件，以 `firmware-index.tsv` 为准。

### 怎么用来给 4.1 内核编模块

1. 在 `firmware-index.tsv` 里找到目标机型和固件，拿到它的 `config_file` 和 `crcs_file`。
2. 用亚马逊对应固件的 GPL 源码（`Kindle_src_<固件>_<编号>.tar.gz`）加这份配置编模块。
3. 用 [`tools/modcrc.py`](../tools/modcrc.py) `check <模块.ko> <crcs 文件>` 核对模块导入的每个符号 CRC 和设备一致。对不上的，insmod 会直接拒绝。
4. 亚马逊有几个版本的源码包放错了源码，导致 CRC 对不上；处理办法见 [kernel-coverage.md](../kernel-coverage.md) 第 2 条说明。

3.0.35 和 3.10.53 内核没开 MODVERSIONS，只要 vermagic 对上，所以没有 CRC 表。4.9 及以后的内核自带 binder，一般不需要编模块。

## English

| File | Contents |
|---|---|
| `kernel-configs/*.config` | Kernel configs (IKCONFIG) pulled from Amazon's official firmware, 28 after de-duplication: 24 for the older models (all 407 releases of PW2, KT2, Voyage, PW3, Oasis 1, KT3, PW4, KT4, Oasis 2, Oasis 3) and 4 for the newer ones (latest firmware of PW5, KT5, KT6, Scribe 1/2, PW6, Colorsoft) |
| `kernel-crcs/*.crcs` | Exported-symbol CRCs of the 4.1.15 kernels (PW4, KT4, Oasis 2, Oasis 3), 26 distinct sets. One `0x<crc>\t<symbol>` per line, i.e. the first two columns of a Module.symvers |
| `firmware-index.tsv` / `.json` | One row per firmware release: model, version, kernel version, `uname -v` build string, and the matching config and CRC file names |
| `field-aggregates.json` | Per-model aggregates from user diagnostic reports (memory, partition sizes, filesystems, driver modules, touch devices, …); the tables in [memory-storage.en.md](../memory-storage.en.md) and [display-input.en.md](../display-input.en.md) are generated from it. Aggregates only, no data from any single device |

**File names**: `<kernel>_<models>_<first firmware>-<last firmware>_<content hash>`. One config can span several models and firmware ranges; `firmware-index.tsv` is authoritative.

### Building a module for a 4.1 kernel

1. Look up the model and firmware in `firmware-index.tsv` to get its `config_file` and `crcs_file`.
2. Build against Amazon's GPL source for that firmware (`Kindle_src_<firmware>_<build>.tar.gz`) with that config.
3. Run [`tools/modcrc.py`](../tools/modcrc.py) `check <module.ko> <crcs file>` to confirm every imported symbol's CRC matches the device; insmod refuses the module otherwise.
4. Some of Amazon's source packages contain the wrong source, so CRCs don't match; how we handled that is in [kernel-coverage.en.md](../kernel-coverage.en.md), note 2.

The 3.0.35 and 3.10.53 kernels don't use MODVERSIONS (only vermagic must match), so there are no CRC tables for them. 4.9 and later kernels have binder built in and usually need no modules.
