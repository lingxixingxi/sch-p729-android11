# SCH-P729 内核适配复盘

这台电信版 Galaxy Mega 6.3 的代号是 `melius3gduosctc`。原厂 Android 4.2.2 能启动，供体 TWRP 卡在三星标志。恢复 CTC 板级配置并补齐旧代码后，新内核先带原厂 Recovery 用户态启动，再带精简 TWRP 启动。DSH 接手安装 LineageOS 18.1 并修复蓝牙等问题，最后实测 Android 11、屏幕、触控、Wi‑Fi、蓝牙和 root 可用。通话及移动数据在本次无 SIM 的验收范围之外。 [实机结果与后续修复](../dev/tmp/melius/p729-port/SOLUTION.md)

## 1. `p729-ctc.patch` 逐块说明

| 文件 | 改动及原因 |
| --- | --- |
| `arch/arm/configs/msm8930_melius_chn_ctc_defconfig` | 新增 CTC 的 variant 配置。实际有四行，分别请求 `MACH_MELIUS_EUR_OPEN`、`MACH_MELIUS_CHN_CTC`、`WCNSS_CCX` 和 `RD_GZIP`。最后一项允许新内核解压原厂 Recovery 的 gzip ramdisk，用于启动对照。 |
| `arch/arm/mach-msm/Kconfig` | 恢复 `MACH_MELIUS_CHN_CTC`，依赖 `MACH_MELIUS`。新树仍留有不少 `#if CONFIG_MACH_MELIUS_CHN_CTC` 条件，但删掉了 Kconfig 定义。恢复定义后，variant 才能真正选中这些代码。 |
| `arch/arm/mach-msm/board-melius.c` | 两套 CTC 耳机 ADC 表共八处 `delay_ms = 10` 换成 `delay_us = 10000`，保留 10 ms 采样间隔及阈值。新版 `sec_jack_platform_data` 也没有 `zones_rev08` 和 `buttons_zones_rev08`。板级初始化在注册设备前按 `system_rev > 7 || system_rev < 2` 选择 CTC 的 rev08 表并更新两个计数。在同时启用 `EUR_OPEN` 的构建里，把驱动可能读到的 `buttons_zones_rev06` 指向同一套已选按键表。旧 CTC 驱动原来读取 NV 的 `nv_hw_revision`，本次改用 bootloader 提供的 `system_rev`，实机读到 `0x000b`。该替代用于这台机器的适配，所有板次的耳机阈值仍缺实测。 |
| `arch/arm/mach-msm/include/mach/melius-gpio.h` | 在 CTC 板型下保留原有引脚分配 `GPIO_UART_SEL = GPIO_MSM8930_48`、`GPIO_SIM_SEL = GPIO_MSM8930_52`。新树原先只在启用 `GSM_MODEM_SPRD6500` 时定义这两个名字，导致 CTC gpiomux 编译报未声明。把引脚归属和旧基带驱动配置分开后，沿用原厂布线，也能编译无 SIM 的目标。 |

补丁本身没有携带 A2220 固件头或后续蓝牙改动。启用 CTC 后，`drivers/misc/a2220_firmware.h` 的 CTC 条件命中 `a2220_melius_chn_ctc.h`，新树缺少该文件。构建脚本从早期 Samsung 衍生树的 `55208d90…` 取回该头，并验证 SHA-256 `e09dce05dc7fe204dc70827320dc924f806a189657a6b929f295156123a248d7`。 [完整补丁](../dev/tmp/melius/p729-port/p729-ctc.patch) · [A2220 固件头来源](https://github.com/LineageOS/android_kernel_samsung_msm8930-common/blob/55208d90dfdd4ae9adc226623d966ccdf1f48769/drivers/misc/a2220_melius_chn_ctc.h)

## 2. 为什么同时开 `EUR_OPEN` 和 `CHN_CTC`

以实机原厂 `boot.img` 中的配置为准。原厂同时开 `MACH_MELIUS`、`MACH_MELIUS_EUR_OPEN`、`MACH_MELIUS_CHN_CTC`，关闭 `MACH_MELIUS_EUR_LTE`。后两项板型标志在这棵树里是独立布尔值。`EUR_OPEN` 让共享的 3G/Open 路径继续参与编译，`CHN_CTC` 则让相应的 CTC 分支接管耳机 ADC 表、部分传感器 I²C 和 GPIO，以及专用 A2220 固件选择。供体 TWRP 与 LineageOS 启用的是 `EUR_LTE`，无法选中这些 CTC 路径。SIM/UART 复用说明了板上布线，不能据此判断双卡或 CDMA 已经可用。 [原厂配置](../dev/tmp/melius/p729-port/sources/stock-p729.config) · [供体内核源码](https://github.com/sileshn/android_kernel_samsung_msm8930-common/tree/729a1942f9a1373d59e589c8a266943e63302454)

`WCNSS_CCX=y` 沿自原厂和供体 3G variant。这个分支的 Kconfig 没有可用的同名定义，首版和蓝牙版成品的 IKCONFIG 都没有该行。能确认编入的是 `WCNSS_CORE=y`，Wi‑Fi 由实机连接和 DHCP 验收。文章无需把 Wi‑Fi 成功归到 `WCNSS_CCX`。

## 3. 复现编译和验成品

当时 Windows 的 WSL 未装好，也没有可用的 Docker 服务。用便携 QEMU 启动 Alpine Linux 3.22.4 x86_64，8 个虚拟 CPU、6 GiB 内存、TCG，在临时 Linux 环境里做 ARM 交叉编译。Windows 串口连接 `127.0.0.1:17429`，客户机经 `10.0.2.2:17430` 从本机 HTTP 桥取补丁并回传结果。Alpine 临时环境装了 `build-base`、`bash`、`git`、`bc`、`bison`、`flex`、`openssl-dev`、`elfutils-dev`、`gcompat`、`lzop`、`perl`、`python3`、`linux-headers`、`curl`、`xz`、`cpio`、`file`，并将根 tmpfs 扩至 5 GiB。已有 Linux 环境可沿用同样的源码和工具链。 [完整脚本](../dev/tmp/melius/p729-port/build.sh)

- 内核固定到 sileshn 的 `729a1942…`，交叉工具链固定到 LineageOS 的 `111258a1…`，版本为 GCC `4.9.x 20150123 (prerelease)`，前缀 `arm-linux-androideabi-`。工具链默认的 `ld` 链到 `ld.gold`，后者在 Alpine 的 glibc 兼容层上缺 `posix_fallocate64`。在这份私有工具链中，把指向 `.gold` 的链接改指同包的 `.bfd` 后继续。老 `gcc-wrapper.py` 的错误输出用了 Python 2 的 `print >>`，在 Python 3 下抛异常并遮住真实输出。构建时用 `CC=` 直接调用 GCC 4.9。 [固定工具链](https://github.com/LineageOS/android_prebuilts_gcc_linux-x86_arm_arm-linux-androideabi-4.9/tree/111258a10e017f067b27e6cfcea7619d753f3309)
- `samsung_melius_defconfig` 提供基础配置。这个下游 Kbuild 把 `VARIANT_DEFCONFIG` 映射为 `KCONFIG_VARIANT`，`conf.c` 读完基础配置再读 variant，之后写 `.config`。符号是否保留由 Kconfig 的定义和依赖决定。历史片段只保留必要差异，验收同时检查生成的 `.config` 和 zImage 内嵌的配置。
- `-fcommon` 是给现代**宿主** GCC 编译 Kconfig 等旧 C 工具时的兼容选项。GCC 10 开始默认使用 `-fno-common`，重复的暂定全局定义可能在链接时变成 `multiple definition`。当前 Makefile 自己赋值 `HOSTCFLAGS`，`build.sh` 中的 `export` 会被覆盖。现有记录没有证明本次编译必需它。若复现遇到该类错误，用 Make 命令行显式传入原有宿主参数加 `-fcommon`。 [GCC 10 移植说明](https://gcc.gnu.org/gcc-10/porting_to.html#common)

素材和 A2220 头就绪后，关键两条构建命令如下。要复现蓝牙版，先把 DSH 后续的十项蓝牙配置追加到同一个 variant，再运行两条命令。 [后续 variant 与编译记录](../dev/tmp/melius/p729-port/SOLUTION.md#内核重编流程qemu--alpine)

```sh
cd /work/kernel
export ARCH=arm CROSS_COMPILE=/work/gcc/bin/arm-linux-androideabi-
make O=/work/out VARIANT_DEFCONFIG=msm8930_melius_chn_ctc_defconfig samsung_melius_defconfig
make O=/work/out CC="${CROSS_COMPILE}gcc" -j8 zImage
```

Alpine 自带 `grep` 与旧版 `extract-ikconfig` 的调用不兼容。当时 `zImage` 已生成，失败发生在验成品脚本。Python 在 zImage 里枚举 XZ 魔数，试解有效内核负载，在展开后的字节中找 `IKCFG_ST` 紧接的 gzip 流，再用 zlib 解出 ASCII 配置。这样检查的就是被打包的内核。当前 `compiled/zImage.config` 仍是首版，`compiled/zImage` 已换成蓝牙版。复盘以重新解出的成品配置为准。

## 4. 编译期和运行期的坑

- **写入和启动各有验证信号。** 这次 Odin 报 `Unassigned file` 是因为 TAR 内成员名无法映射到 Recovery，改为根目录的 `recovery.img` 后写入通过。随后用相同原厂 Recovery 用户态验证新 CTC 内核能启动，再用同一内核进精简 TWRP，触控可用且 ADB 枚举为 `recovery`。看到 Odin `PASS` 还要观察实机界面或日志。
- **旧 Boot Image 按原模板重组。** 实测 `ANDROID!` 头，页对齐 `2048` 字节，内核地址 `0x80208000`、ramdisk 地址 `0x82200000`、tags 地址 `0x80200100`。段大小字段记有效字节，段起点按页向上取整。Boot 和 Recovery 分区各 10 MiB。精简 TWRP 的 `recovery.img` 为 10,375,168 字节，去掉了多余终端资源、编辑器和非英语语言包，保留启动所需内容。PC 打包时保持原 ramdisk 的压缩格式，更新大小与 Boot ID。旧字段通常读成 `dt_size`，此处为 0，表示模板没有独立 DTB 段。首轮对比实际还查到 `CONFIG_USE_OF` 关闭、内核内无 FDT/QCDT，因此板级适配追的是 C 代码。 [本机镜像打包器](../dev/tmp/melius/p729-port/pack-recovery.py) · [AOSP 镜像头参考](https://source.android.com/docs/core/architecture/bootloader/boot-image-header)
- **蓝牙版 Boot ID 的实测细节。** DSH 留存的 `p729-android11-boot-BT.img` 已更换内核，但头中仍是旧 ID `47fb5afd…`。按相同 Lineage 模板规则重算，预期是 `d1b235ca…`。这台机的实测能启动。复现规范应在换内核后按模板重算 ID，避免把这次引导器接受旧 ID 写成通用规则。原厂模板和 Lineage 模板用的 SHA‑1 输入也略有差异，后者在段长度字段之后额外计入一个 32 位的零。本次通过原镜像字节重组比对验证了这两个规则。
- **蓝牙要区分协议栈和传输。** 首版 CTC 内核已有 `CONFIG_BT=y` 和 `CONFIG_MSM_SMD=y`，但 `CONFIG_BT_HCISMD` 关闭。原厂属性 `ro.qualcomm.bt.hci_transport=smd` 指出传输类型。内核 Makefile 只在 `BT_HCISMD` 启用时编入 `hci_smd.o`，该驱动打开对应 SMD 通道并注册 HCI 设备。Kconfig 中设备驱动的菜单还依赖 `BT`。用同一套 Android 11 用户态、补回含 `BT_HCISMD` 的十项配置重编后，DSH 实测蓝牙能打开。`HCIUART` 与 RFCOMM 等一并补齐，未单项做消融实验。`persisted state: 0` 只表明当时处于关闭状态，驱动线索来自实机传输属性与两版成品配置的对比。 [HCI SMD 驱动](https://github.com/sileshn/android_kernel_samsung_msm8930-common/blob/729a1942f9a1373d59e589c8a266943e63302454/drivers/bluetooth/hci_smd.c)
- **启动后的两个故障在 Android 用户态。** `dumpsys statusbar` 指向 `org.lineageos.setupwizard` 持有 `DISABLE_EXPAND`，完成／解除首次向导后通知栏恢复。`android.process.acore` 的 `no such column: phonebook_bucket` 来自旧联系人库，清 Contacts Provider 数据后恢复。此操作会删除该 Provider 的本地联系人数据。 [实机日志摘录](../dev/tmp/melius/p729-port/SOLUTION.md#核心问题链与根因)

## 5. 视频和文字版的主线

最值得拍的是**同一块板子两次用成品反证判断**。开头用 Odin 的 `PASS` 接三星标志卡住，让观众看到写进分区和跑起来之间还有一段距离。中段把原厂与供体的 IKCONFIG 放到同屏，解释 CTC 配置过去被关掉后，后面的耳机结构、GPIO 和固件代码也失去了日常编译覆盖。然后给出新内核先跑原厂 Recovery、再跑 TWRP 的实机对照。蓝牙适合作为高潮。观众已看到 Android 11 桌面，开关仍然打不开，把界面症状一路追到 SMD 传输和 `hci_smd.o`，最后用重编前后对照收束。视频可直接用这四幕，知乎保留四文件表和编译命令。

发布时可把覆盖范围写成“这次找到的供体 ROM 没有把 SCH-P729 列为支持机型”。P729 的型号和代号已在公开设备表中出现，现有证据允许确认本次移植与验收，无法证明全网无人做过。 [Google 公开设备表](https://storage.googleapis.com/support-kms-prod/DAC06E7D1302B790429AF6E84696FCFAB20B#page=190)
