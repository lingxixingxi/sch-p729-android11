# 一台没人管的电信定制机，怎么跑上了 Android 11

> 记录时间：2026-12-05
> 设备：Samsung SCH-P729（Galaxy Mega 6.3 DUOS 中国电信版）
> 起点：Android 4.2.2，2013 年出厂
> 终点：Android 11 可用，WiFi + 蓝牙 + root 全通

---

## 引子

这台手机是机缘巧合拿到的。SCH-P729，2013 年三星给中国电信做的双卡定制版 Galaxy Mega 6.3，6.3 寸大屏、骁龙 400、1.5 GB 内存，出厂系统 Android 4.2.2。

它有个残忍的特点：**没有任何第三方 ROM 支持它。** B站零条、XDA 零条、供体 ROM 的机型清单里没有它。三星的公开设备表里当然有这台机器——那是出厂信息——但没有任何 ROM 作者把它列为支持机型。国际上所有 Galaxy Mega 6.3 的移植——从 CyanogenMod 11 一路到 LineageOS 18.1、甚至 2026 年还有人做的 Android 14——统统只覆盖国际单卡版（I9200/I9205）。中国电信这台，从来不在名单上。

在刷机圈里，这就是**死刑**。

---

## 第一幕：死刑是怎么判的

定制机的"死"，不是硬件坏，是三件事同时成立：

1. **运营商定制 = 硬件变种**。P729 是双卡 CDMA2000 + GSM，基带、RIL、双卡逻辑全与国际版不同。设备树（device tree）是按板子写的，国际版的树不认识这块板。
2. **没有第三方 ROM = 没有设备树 = 没人给你编译**。想刷现成包，包会先拒绝你——OTA 包里有个断言（assert），会读设备代号，对不上就中止。
3. **就算强行刷进去，内核也起不来**。这是最要命的一条，也是这次真正卡住的地方。

前两条是"规矩问题"，第三条是"物理问题"。

---

## 第二幕：四个问题，一层比一层深

### 问题一：Odin 说"这个文件我不知道往哪放"

第一关不是内核，是刷写工具。

用 Odin（三星的线刷工具）刷 TWRP（第三方恢复模式），日志长这样：

```
<ID:0/008> NAND Write Start!!
<ID:0/008> SingleDownload.
<ID:0/008> twrp-3.7.0_a9-melius.img
<ID:0/008> Unassigned file        ← 就是这行
<ID:0/008> Complete(Write) operation failed.
```

![Odin Unassigned file](figures/06-odin-unassigned-fail.png)

`Unassigned file`——Odin 拿到了镜像，却不知道往哪个分区写。原因是它**按文件名匹配 PIT 分区表**，`twrp-3.7.0_a9-melius.img` 这个名字里没有 `recovery`，它认不出来。

把 tar 里的文件改名成 `recovery.img`，再刷：

![Odin PASS](figures/05d-odin-twrp-pass.png)

```
<ID:0/008> recovery.img
<ID:0/008> RQT_CLOSE !!
<ID:0/008> RES OK !!
<OSM> All threads completed. (succeed 1 / failed 0)
```

**PASS。** 第一个问题解决，代价是"文件名"两个字。

但真正的麻烦才刚开始。

---

### 问题二：内核在开机那一刻就死了

TWRP 写进去了，重启进恢复模式，屏幕显示：

![卡在 SAMSUNG logo](figures/04-twrp-stuck-samsung-logo.jpg)

```
RECOVERY BOOTING.....
Set Warranty Bit : recovery
WP_STATUS_CHECK sector = 0, wp_status_buf = 0x0000000000000000
```

然后停在 SAMSUNG logo，不动了。adb 完全看不到设备——**连 init 都没跑到**。

这不是刷写失败（Odin 明明 PASS 了），是**内核启动失败**。

对比三张镜像的头部：

| 镜像 | 内核大小 | ramdisk | 加载地址 | dt_size |
|---|---|---|---|---|
| 原厂 boot.img | **6.66 MiB** | 1.24 MiB | 0x80208000 | 0 |
| 原厂 recovery.img | **6.66 MiB** | 2.12 MiB | 0x80208000 | 0 |
| TWRP 3.7.0（melius） | **3.80 MiB** | 5.90 MiB | 0x80208000 | 0 |

地址完全一致，说明是同平台。但**内核大小差了将近一半**。

原因在这里——把内核里的编译配置扒出来看：

```
原厂内核（P729）：CONFIG_MACH_MELIUS_CHN_CTC=y
melius 内核：     CONFIG_MACH_MELIUS_EUR_LTE=y
```

**板级配置不同。** 而且三者的 `CONFIG_USE_OF` 都是关闭的，zImage 里没有 FDT/QCDT——**硬件描述不是通过设备树传递的，是直接编译进内核的**。

原厂为什么同时开 `MACH_MELIUS_EUR_OPEN` 和 `MACH_MELIUS_CHN_CTC`？因为在这棵树里它们是两个独立的布尔值：`EUR_OPEN` 让共享的 3G/Open 路径继续参与编译，`CHN_CTC` 才让 CTC 专属分支接管耳机 ADC 表、部分传感器 I²C、GPIO 复用和 A2220 音频固件的选择。melius 用的是 `EUR_LTE`，这两个 CTC 路径一个都进不来。

这意味着：melius 的内核里根本没有 P729 这块板子的描述。bootloader 把控制权交给它，它按错误的硬件信息初始化，在第一个驱动上就停了。

**这一条决定了：所有基于 melius 内核的 ROM（LineageOS 18.1、b11、任何第三方 recovery）在这台机器上都起不来。** 不是刷法问题，是物理问题。

解法只有一个：**用 P729 自己的板级配置，重新编译内核。**

---

### 问题三：蓝牙永远打不开（最深的坑）

有了自己的内核之后，系统能起来了。Android 11 界面正常、触控正常、WiFi 正常。

但蓝牙是死的：

```
Bluetooth Status
  enabled: false
  state: OFF
  address: F0:72:8C:66:6B:0C
  name: SCH-P729

Bluetooth never enabled!
```

设置页里**没有蓝牙开关**：

![蓝牙设置页没有开关](figures/12-bluetooth-no-switch.png)

只有"与新设备配对"和"查看全部"，底部还写着"开启蓝牙即可连接到其他设备"——但就是没有那个开关。

从应用层往下挖：

```
BluetoothManagerService: Bluetooth persisted state: 0
Trying to bind to profile: 1, while Bluetooth was disabled
```

服务框架活着、名字和地址都读到了，但**从未被启用**。而启用它的前提是 `BluetoothAdapter` 可用——设置页不显示开关，说明系统认为蓝牙硬件不可用。

再往下：

```
/vendor/bin/hw/ 里没有 android.hardware.bluetooth@1.0-service
```

HAL 服务二进制不在。但库都在（`libbluetooth.so`、`libbluetooth_jni.so`、`android.hardware.bluetooth@1.0-impl.so`）。

再往下——**挖到内核配置**：

```
CONFIG_BT=y                    ← 蓝牙协议栈编进去了
CONFIG_BT_HIDP=y
# CONFIG_BT_HCISMD is not set   ← ★ SMD 传输驱动没编
# CONFIG_BT_HCIUART is not set  ← ★ UART 传输驱动也没编
```

**找到了。**

蓝牙协议栈在，但**没有任何一条通往硬件的传输通道**。这台机器的蓝牙走 SMD（旧系统的 `ro.qualcomm.bt.hci_transport=smd` 就是证据，`/dev/smd2`、`/dev/smd3` 也都在），而内核里 `CONFIG_BT_HCISMD` 没启用。

一层套一层：

```
内核缺 CONFIG_BT_HCISMD
  → HAL 连不上硬件
    → BluetoothAdapter 不可用
      → 设置页不显示开关
        → persisted state 永远 0
          → 蓝牙永远打不开
```

**这不是配置问题，是编译选项问题。** 而从应用层一路看到这一行，中间隔了四层。

对比原厂内核的配置，一目了然：

| 选项 | 原厂 P729 | 编译出的内核 |
|---|---|---|
| `CONFIG_BT_HCISMD` | **y** | not set |
| `CONFIG_BT_HCIUART` | **y** | not set |
| `CONFIG_BT_RFCOMM` | **y** | not set |
| `CONFIG_BT_BNEP` | **y** | not set |

原厂本来是开的，编译时被丢了。

---

### 问题四：那些被连带炸掉的东西

蓝牙那条链只是冰山。同一时期还有三个独立故障：

**通知栏拉不下来。**

```
mDisabled1=0x3a50000
  [0] pkg=org.lineageos.setupwizard   ← 元凶
```

`0x3a50000` 里包含 `DISABLE_EXPAND`（0x00010000）——**通知面板被禁止展开**。禁令来自首次设置向导，它没结束，就一直攥着状态栏的锁。

解法：把 setup wizard 标记为完成并停用它，`mDisabled1` 立刻变成 `0x0`。

**联系人存储无限崩溃。**

```
Process: android.process.acore
SQLiteException: no such column: phonebook_bucket
UPDATE raw_contacts SET phonebook_bucket = 213 ...
```

这是 4.2.2 时代的联系人数据库缺了 Android 11 新增的列，provider 每次初始化都抛异常、被杀、重启、再崩。屏幕上的"未响应"就是它。

解法：只清联系人库（`pm clear com.android.providers.contacts`），其它数据一点不动。

**shell 没法模拟点击。**

```
SecurityException: Injecting to another application requires INJECT_EVENTS permission
```

这个 ROM 的 shell 用户缺 `INJECT_EVENTS`。解法是拿 root。

---

## 第三幕：从内核开始

真正的工作量在这里。

**第一步：补配置。**

内核配置不是改一个总文件，是"基础 defconfig + 变体 defconfig"叠加。变体文件只有 4 行：

```
CONFIG_MACH_MELIUS_EUR_OPEN=y
CONFIG_MACH_MELIUS_CHN_CTC=y
CONFIG_WCNSS_CCX=y
CONFIG_RD_GZIP=y
```

往里面追加 10 项蓝牙配置：

```
CONFIG_BT_RFCOMM=y
CONFIG_BT_RFCOMM_TTY=y
CONFIG_BT_BNEP=y
CONFIG_BT_BNEP_MC_FILTER=y
CONFIG_BT_BNEP_PROTO_FILTER=y
CONFIG_BT_HCISMD=y
CONFIG_BT_HCIUART=y
CONFIG_BT_HCIUART_H4=y
CONFIG_BT_HCIUART_ATH3K=y
CONFIG_BT_HCIUART_IBS=y
```

**第二步：编译。**

这台机器上没有 Linux 环境，没有交叉编译工具链，WSL 没装、Docker 也没有。用的是 **QEMU 虚拟机 + Alpine Linux 3.22.4**：8 个虚拟 CPU、6 GiB 内存、TCG 模式，虚拟机里跑 sileshn 的内核源码（固定 commit `729a1942…`）和 LineageOS 的 GCC 4.9 交叉工具链（`111258a1…`，`arm-linux-androideabi-` 前缀）。宿主机通过串口 `127.0.0.1:17429` 发命令，客户机经 `10.0.2.2:17430` 走 HTTP 桥取补丁、回传产物。

工具链有个坑：它的 `ld` 默认链到 `ld.gold`，而后者在 Alpine 的 glibc 兼容层上缺 `posix_fallocate64`。把这个私有工具链里指向 `.gold` 的链接改指同包的 `.bfd` 才能继续。

编译大概十几分钟。产出：

```
LD      arch/arm/boot/compressed/vmlinux
OBJCOPY arch/arm/boot/zImage
Kernel: arch/arm/boot/zImage is ready
```

新内核 5,081,824 字节——比旧的大了约 250 KB，正好是蓝牙驱动的体积。

**第三步：重组 boot.img。**

boot 分区不是直接放一个 zImage，而是一个有头的容器：

```
header (2048 字节)
kernel  (新 zImage)
ramdisk (原来的 665,700 字节 LineageOS ramdisk)
```

把旧 boot 的 ramdisk 提取出来，配上新内核，重新组装、重算头部。

**一个诚实的技术瑕疵**：这次手工重组时更新了 `kernel_size`，却没有重算 boot ID 字段——它沿用了模板的旧值 `47fb5afd…`，按规则应当是 `d1b235ca…`。实机验证它能正常启动，但复现时应当按模板规则重算，不能把"bootloader 接受了旧 ID"当成通用规律。

**第四步：写回去。**

```
dd if=/sdcard/boot-bt.img of=/dev/block/mmcblk0p16
```

重启。

---

## 尾声：它现在是什么

```
Bluetooth Status
  enabled: true
  state: ON
  address: F0:72:8C:66:6B:0C
  time since enabled: 00:00:28.837
```

![蓝牙已开启](figures/16-bluetooth-on.png)

设置页现在显示"向其他设备显示为「GT-I9205」"，不再有"开启蓝牙即可连接"的灰提示，状态栏亮起了蓝牙图标。

最终验收：

| 项 | 状态 |
|---|---|
| 系统 | Android 11 / API 30 |
| 屏幕 | 720×1280，正常渲染 |
| 触控 | 正常 |
| WiFi | 关联 + DHCP + 局域网连通 |
| 蓝牙 | ON，0 崩溃 |
| 无 SIM 进系统 | 正常 |
| 通知栏 | 正常 |
| root | Magisk 26.4 |
| 模拟点击 | `su -c input` 可用 |

![Android 11 桌面](figures/15-android11-home.png)

一台 2013 年的电信定制机，装上了 2021 年的系统。

---

## 这件事的意义

定制机在很多人的认知里是**死刑**——运营商定制、没有第三方 ROM、刷机圈不认、教程全是国际版。

这台机器的答案是：**死刑不等于绝症**。

真正的门槛不是"有没有人做过"，而是三个可以拆解的问题：

1. **断言挡住了怎么办** → 绕过它（用第三方 recovery，或用正确的文件名让工具认路）
2. **内核不匹配怎么办** → 用正确的板级配置重编（`CONFIG_MACH_MELIUS_CHN_CTC`）
3. **功能缺失怎么办** → 一路挖到编译选项（`CONFIG_BT_HCISMD`）

第 3 条是最有价值的地方：**从"设置里没有开关"到"内核少了一行配置"，中间隔了四层抽象**。这个排查路径本身，比结论更重要。

所以这篇记录的价值不在"我成功刷了一台老手机"，而在：

> **面对那些被所有人跳过的定制机，我们仍然有办法。**

代价是：要会读内核配置、要会编译、要能接受"刷坏了再刷回去"。

---

## 附录

### A. 完整问题链

```
1. Odin Unassigned file
   └ 文件必须命名为 recovery.img 才能匹配 PIT 分区

2. 内核起不来（停在 SAMSUNG logo）
   └ melius 内核是 CONFIG_MACH_MELIUS_EUR_LTE
   └ P729 需要 CONFIG_MACH_MELIUS_CHN_CTC
   └ 无 FDT/QCDT，硬件描述直接编译进内核

3. 蓝牙永不开启
   └ CONFIG_BT_HCISMD 缺失
   └ 协议栈在但没有传输通道

4. 连锁故障
   ├ 通知栏被 setup wizard 的 DISABLE_EXPAND 锁住
   ├ 联系人库 Schema 不兼容导致 acore 崩溃循环
   └ shell 缺 INJECT_EVENTS，模拟点击不可用
```

### B. 关键文件

| 文件 | 说明 |
|---|---|
| `p729-port/SOLUTION.md` | 完整技术方案 |
| `p729-port/sources/stock-p729.config` | 原厂内核配置（对照基准） |
| `p729-port/compiled/p729-android11-boot-BT.img` | 当前生效的 boot（含蓝牙内核） |
| `p729-port/compiled/zImage` | 重编的 CTC 内核 |
| `p729-port/compiled/05-p729-ctc-twrp-test.tar` | 能进、触控正常的精简 TWRP |
| `fw/P729KEUCNI1_..._HOME.tar.md5` | 官方固件（回滚用） |

### C. 回滚路径

1. 恢复带 Magisk 的旧 boot → `dd boot-magisk-backup.img`
2. 恢复无 Magisk 的 LineageOS boot → `dd p729-android11-boot-UNTESTED.img`
3. 完全回官方 → Odin 刷 HOME.tar.md5

### D. 截图索引

| 编号 | 内容 |
|---|---|
| 04 | TWRP 卡在 SAMSUNG logo（内核起不来） |
| 05b | Odin 已加载 TWRP tar |
| 05c | Odin 准备刷写 |
| 05d | **Odin PASS（recovery.img 写入成功）** |
| 06 | **Odin Unassigned file 失败** |
| 07 | Odin PIT 警告 |
| 09 | Odin 加载官方固件 |
| 10 | 官方固件刷写中 |
| 11 | Android 11 权限对话框（360 卫士） |
| 12 | **蓝牙设置页没有开关** |
| 13 | 通知栏 |
| 14 | Magisk 修复运行环境提示 |
| 15 | **Android 11 桌面** |
| 16 | **蓝牙已开启** |

---

### E. 技术细节补充

内核适配的完整技术说明见 [codex-kernel-notes.md](codex-kernel-notes.md)——补丁逐行说明、板级配置的选择理由、QEMU + Alpine 编译流程、编译期与运行期的坑，由实际做内核适配的 Codex 撰写。本文档的叙事结构建立在那份事实之上。

### F. 固件归档

所有固件、镜像、ROM 与 root 包已归档到 [`firmware/`](firmware/README.md)，含 SHA-256 校验清单与回滚路径。

### G. 追加：声音是怎么回来的（2026-12-06）

刷完之后第一版是**没有声音**的。我先按 acdb 校准数据缺失去查——全盘 `.acdb` 文件数量为 0，日志里 `ACDB AudProc vol returned = -8`、`ACDB AFE returned = -8`，HAL 输出的信号功率从 -22 dB 衰减到 -87 dB。看起来证据链很完整。

**但这个判断是错的。** Codex 用更硬的证据推翻了它：

| 项目 | 原厂 P729 | 当时的内核 |
|---|---|---|
| WCD9304（Sitar）MCLK | `WCD9304_USE_MI2S_CLK_9600=y`，**GPIO53 / MI2S osr_clk** | 选项关闭，Open 板分支走 **GPIO66 / pcm_clk** |
| A2220 的 I²C | `2MIC_QUP_I2C_GSBI2=y`，**GSBI2 / 2-003e** | 供体 Kconfig 丢了 GSBI2，回退 **GSBI5 / 5-003e**，`-110` 无限重试 |

关键是他指出：**PCM 指针在前进、DAPM 扬声器路径开启、GPIO165 功放随播放变高**——通路是开的。问题是**主时钟走错了引脚**，codec 没有正确的工作时钟，自然出不了声。而 acdb 那两条错误只是“表查询失败”，原厂和供体都有内含 AcdbData 的 `libaudcal.so`（1.9 MB），独立文件缺席并不等于坏。

修法是把两处硬件配置改回原厂的：

```
CONFIG_2MIC_QUP_I2C_GSBI2=y
CONFIG_WCD9304_USE_MI2S_CLK_9600=y
```

外加一段代码：`devices-8960.c` 里恢复 `qup_i2c.2` 的 platform_device（MMIO `0x16180000`、IRQ `GIC_SPI_START+149`、GPIO12/13 作 SDA/SCL），并给 `msm_clocks_8930` 补上 `qup_i2c.2` 的 `core_clk` / `iface_clk`。

重编、用原来的 Magisk ramdisk 重组 boot、`dd` 写回。重启之后：

| 验证项 | 结果 |
|---|---|
| 内核配置 | GSBI2 / WCD9304 MI2S / BT_HCISMD / CHN_CTC 全为 y |
| A2220 的 I²C | `2-003e`，`audience_a2220` 已绑定 |
| `-110` 超时 | **0 次**（修复前是无限循环） |
| 蓝牙 | `enabled: true, state: ON`（没被弄丢） |
| **扬声器** | **有声** |

这一段的教训比结论更有价值：**“找不到文件”看起来像根因，其实只是现象之一。** acdb 的错误日志是真的，但它不是无声的原因。真正的原因是时钟走错了引脚——一个从应用层完全看不见的东西。

---

*本文档由 Fairy 整理，记录 2026-12-05 ~ 12-06 的实际操作过程。所有截图、日志与配置读数均为真实产出，非示意。*
