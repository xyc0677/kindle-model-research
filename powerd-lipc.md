[English](powerd-lipc.en.md) | 中文

# 电源服务（powerd）和 lipc 实用手册

Kindle 的系统服务之间用 lipc（`lipc-get-prop` / `lipc-set-prop` / `lipc-wait-event` / `lipc-send-event`）通信。这里列的是 VeraDroid 在 PW2 到 PW7、KT2 到 KT7、Voyage、Oasis、Scribe 上实际用过、确认能用的属性和事件，以及踩过的坑。属性名区分大小写。

## 常用属性

| 服务 | 属性 | 读 / 写 | 用途和注意 |
|---|---|---|---|
| `com.lab126.powerd` | `state` | 读 | 当前电源状态，见下面“状态”一节 |
| `com.lab126.powerd` | `isScreenSaver` | 读 | 1 = 正在屏保。KS3 / Scribe Colorsoft 上读不到 |
| `com.lab126.powerd` | `preventScreenSaver` | 读 / 写 | 写 1 不让进屏保（测试、长时间任务用）；powerd 重启后会被重置，要定期重写 |
| `com.lab126.powerd` | `screenSaverTimeout` / `touchScreenSaverTimeout` | 读 / 写 | 多久没操作进屏保 |
| `com.lab126.powerd` | `powerButton` | 写 | 模拟按一下电源键（进出屏保） |
| `com.lab126.powerd` | `battLevel` / `isCharging` | 读 | 电量百分比、是否在充电 |
| `com.lab126.powerd` | `flIntensity` / `flAuto` | 读 / 写 | 背光档位（一般 0–24）、自动亮度 |
| `com.lab126.powerd` | `currentAmberLevel` | 读 / 写 | 色温。Oasis 3、PW5 可读写；部分新机型没有这个属性 |
| `com.lab126.wifid` | `enable` / `cmState` / `currentEssid` / `scanState` | 读 / 写 | Wi-Fi 开关、连接状态、当前网络、扫描状态 |
| `com.lab126.wifid` | `scan` / `cmConnect` / `deleteProfile` | 写 | 扫描、连接、删除已保存网络 |
| `com.lab126.cmd` | `wirelessEnable` / `ensureConnection` | 读 / 写 | 无线总开关、要求保持连接 |
| `com.lab126.appmgrd` | `activeApp` / `start` | 读 / 写 | 当前前台应用、启动某个应用（比如回到书库） |
| `com.lab126.pillow` | `disableEnablePillow` | 写 | 隐藏 / 恢复 Kindle 顶部状态栏等系统界面 |
| `com.lab126.scanner` | `doFullScan` / `reScanFile` | 写 | 让书库重新扫描（新放进去的书） |
| `com.lab126.kaf` | `frameworkStarted` | 读 | Kindle 的 Java 框架是否起来了 |
| `com.lab126.kppsettings` | `timeFormat` | 读 | 12 / 24 小时制 |
| `com.lab126.mtp` | `isMtpStarted` | 读 | 新机型 USB 是否走 MTP |
| `com.lab126.amazonRegistrationService` | `isRegistered` | 读 | 是否登录了亚马逊账号 |

## 常用事件

| 服务 | 事件 | 什么时候发 |
|---|---|---|
| `com.lab126.powerd` | `goingToScreenSaver` | 即将进入屏保 |
| `com.lab126.powerd` | `outOfScreenSaver` / `exitingScreenSaver` | 离开屏保（不同固件用的名字不同，两个都要订） |
| `com.lab126.powerd` | `wakeupFromSuspend` | 从挂起中醒来 |
| `com.lab126.hal` | `usbPlugIn` / `usbPlugOut` | 插上 / 拔掉 USB 线（可以用 `lipc-send-event com.lab126.hal usbPlugIn` 模拟） |

订事件用 `lipc-wait-event -s <秒> <服务> <事件1>,<事件2>`：一次等一个事件、带超时，到点再订一次。老固件上不要用 `-m` 常驻模式。

## powerd 的状态

实际见过的 `state` 值：`active`、`screenSaver`、`readyToSuspend`、`suspended`，以及充电时的 `charging` 等；不同固件大小写和细名不完全一样（`screenSaverOn`、`preSuspend`、`deferSuspend`……），判断时按“包含 ScreenSaver / Suspend / Sleep”去匹配更稳。powerd 自己的状态输出里还能看到 `defer_suspend`、`suspend_grace`、`prevent_screen_saver`、`drive_mode_state` 这些字段。

## 踩过的坑

1. **lipc 调用会超时，不一定是 powerd 卡死。**
   - 设备真正挂起时 CPU 停着，正在进行的 lipc 调用自然会超时；
   - 刚从挂起醒来、刚插拔 USB 时，powerd 忙着处理，几秒不回话也很常见。

   判断"卡死"前，先看两次检查之间 CPU 实际醒着的时间占比（`/proc/stat` 的 tick），并忽略插拔 USB 后 60 秒内的超时。真卡死时，CPU 一直醒着，超时会连续出现。
2. **每次调用 lipc 都会起一个新进程，开销不小。** 轮询时间隔别太密（我们屏保期间前 15 次每秒一次，之后每 5 秒一次）；能订事件就别轮询。
3. **调用一定要加超时**（比如用 `timeout`）。powerd 真卡住时，不加超时的 lipc 调用会把你的脚本一起挂住。
4. **`preventScreenSaver` 会被 powerd 重启重置**，长时间任务要每隔十几秒重写一次。
5. **`lipc-wait-event` 的输出曾经出现在 5.19 的屏幕上**：把它的 stdout 接进管道或变量，stderr 丢掉，stdin 关掉。
6. **新旧固件事件名不同**（`outOfScreenSaver` 和 `exitingScreenSaver`），订事件时两个都写上。
