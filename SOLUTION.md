# SCH-P729 跑 Android 11：完整解决方案

生成时间：2026-12-05
设备：Samsung SCH-P729（Galaxy Mega 6.3 DUOS 中国电信版），代号 `melius3gduosctc`

## 最终状态

| 项 | 状态 | 说明 |
|---|---|---|
| 系统 | Android 11 / API 30 | LineageOS 18.1 system + CTC 内核 |
| 屏幕 | 正常 | 720×1280 |
| 触控 | 正常 | `sec_touchscreen` |
| WiFi | 正常 | wlan0 关联 + DHCP |
| 蓝牙 | 正常 | ON，0 崩溃 |
| 无 SIM 进系统 | 正常 | 无服务但系统可用 |
| 通知栏 | 正常 | DISABLE_EXPAND 已解除 |
| root | 正常 | Magisk 26.4，`su -c` 可用 |
| 模拟点击 | 正常 | `su -c input tap/swipe/text` |

## 核心问题链与根因

### 问题 1：第三方 recovery 刷不进去

- 现象：Odin 报 `Unassigned file` → `Complete(Write) operation failed`
- 根因：**Odin 按文件名匹配 PIT 分区**。tar 内文件名为 `twrp-3.7.0_a9-melius.img` 时无法映射
- 修复：把 tar 内文件改名为 `recovery.img` → PASS

### 问题 2：melius 内核在这台机器上起不来

- 现象：`RECOVERY BOOTING.....` 后停在 SAMSUNG logo
- 根因：原厂内核启用 `CONFIG_MACH_MELIUS_CHN_CTC=y`（6.66 MiB），而 melius（I9200/I9205）内核启用 `CONFIG_MACH_MELIUS_EUR_LTE=y`（3.80 MiB）。板级配置不同，且 `CONFIG_USE_OF` 关闭、无 FDT/QCDT，硬件描述完全编译进内核
- 修复：用 sileshn 内核源码 + `msm8930_melius_chn_ctc_defconfig` 编译自己的 zImage

### 问题 3：蓝牙开不起来（最关键）

- 现象：
  ```
  BluetoothManagerService: Bluetooth persisted state: 0
  Trying to bind to profile: 1, while Bluetooth was disabled
  设置页无蓝牙开关，state 永远 OFF
  ```
- 根因：**内核 defconfig 缺 `CONFIG_BT_HCISMD=y`**
  ```
  原厂 stock-p729.config          编译出的 CTC 内核
  CONFIG_BT_HCISMD=y         →   # CONFIG_BT_HCISMD is not set
  CONFIG_BT_HCIUART=y        →   # CONFIG_BT_HCIUART is not set
  CONFIG_BT_RFCOMM=y         →   # CONFIG_BT_RFCOMM is not set
  CONFIG_BT_BNEP=y           →   # CONFIG_BT_BNEP is not set
  ```
  蓝牙协议栈（`CONFIG_BT=y`）编了，但没有任何一条 HCI 传输通道 → HAL 连不上 → `BluetoothAdapter` 不可用
- 修复：向 `msm8930_melius_chn_ctc_defconfig` 追加 10 项蓝牙配置后重编

### 问题 4：联系人存储无限崩溃

- 现象：`android.process.acore` 反复 FATAL EXCEPTION
  ```
  SQLiteException: no such column: phonebook_bucket
  ```
- 根因：4.2.2 时代的联系人数据库缺 Android 11 新增列
- 修复：`pm clear com.android.providers.contacts`（只清联系人库，其它数据不动）

### 问题 5：通知栏拉不下来

- 现象：状态栏无法展开
- 根因：`org.lineageos.setupwizard` 持有 `DISABLE_EXPAND`（0x00010000）
  ```
  mDisabled1=0x3a50000
  [0] pkg=org.lineageos.setupwizard
  ```
- 修复：
  ```
  settings put secure user_setup_complete 1
  settings put global device_provisioned 1
  am force-stop org.lineageos.setupwizard
  pm disable-user --user 0 org.lineageos.setupwizard
  ```

### 问题 6：shell 模拟点击被拒

- 现象：`input swipe` → `SecurityException: INJECT_EVENTS permission`
- 根因：这个 ROM 的 shell 用户缺 `INJECT_EVENTS`
- 修复：装 Magisk 拿 root，用 `su -c input ...`

## 内核重编流程（QEMU + Alpine）

环境在 `p729-port/`：QEMU 便携版 + Alpine ISO + 内核源码 + 工具链 + `guest-console.py`（串口 `127.0.0.1:17429`）+ `host-bridge.py`（HTTP `10.0.2.2:17430`）

```sh
# 1. 改 defconfig（关键）
cat >> /work/kernel/arch/arm/configs/msm8930_melius_chn_ctc_defconfig << 'EOF'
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
EOF

# 2. 生成 .config
cd /work/kernel && ARCH=arm CROSS_COMPILE=/work/gcc/bin/arm-linux-androideabi- \
  make O=/work/out VARIANT_DEFCONFIG=msm8930_melius_chn_ctc_defconfig samsung_melius_defconfig

# 3. 编译（约 15 分钟）
cd /work/kernel && nohup make O=/work/out ARCH=arm \
  CROSS_COMPILE=/work/gcc/bin/arm-linux-androideabi- \
  CC=/work/gcc/bin/arm-linux-androideabi-gcc \
  KBUILD_BUILD_USER=p729 KBUILD_BUILD_HOST=melius-ctc KCONFIG_NOTIMESTAMP=1 \
  -j8 zImage > /work/build-bt.log 2>&1 &

# 4. 取回
curl -fsS --data-binary @/work/out/arch/arm/boot/zImage http://10.0.2.2:17430/zImage
```

## boot.img 重组

以 `p729-android11-boot-UNTESTED.img` 为模板（kernel 5,062,768 / ramdisk 665,700 / page 2048）：

- 新 boot = 原 header（更新 kernel_size）+ 新 zImage（5,081,824）+ 原 ramdisk（665,700）
- 结果：`p729-android11-boot-BT.img`，5,752,832 字节
- 刷入：`su -c "dd if=/sdcard/boot-bt.img of=/dev/block/mmcblk0p16 bs=4096; sync"`

## 关键文件

| 文件 | 作用 |
|---|---|
| `p729-port/compiled/p729-android11-boot-BT.img` | **当前生效的 boot**（含蓝牙内核） |
| `p729-port/compiled/zImage` | 重编的 CTC 内核（含蓝牙） |
| `p729-port/compiled/boot-magisk-backup.img` | 刷 BT 前带 Magisk 的 boot 备份 |
| `p729-port/compiled/EXPERIMENTAL-lineage-18.1-SCH-P729-CTC.zip` | LineageOS 安装包 |
| `p729-port/compiled/05-p729-ctc-twrp-test.tar` | 精简 TWRP（能进、触控正常） |
| `fw/P729KEUCNI1_P729CTCCNI1_P729KEUCNI1_HOME.tar.md5` | 官方固件（回滚用，MD5 `aa1bfeb9…`） |
| `Magisk-v26.4.zip` | root 包 |

## 回滚路径

1. **恢复带 Magisk 的旧 boot**：`dd boot-magisk-backup.img → mmcblk0p16`
2. **恢复无 Magisk 的 LineageOS boot**：`dd p729-android11-boot-UNTESTED.img → mmcblk0p16`
3. **完全回官方**：Odin AP 刷 `P729KEUCNI1_..._HOME.tar.md5`

## 遗留项

- 设备名显示 `GT-I9205`（system 来自 meliusltexx），未改
- 通话/移动数据未验证（无 SIM，也不需要）
- `/vendor` 未改动（蓝牙问题已在内核层解决，不需要补 HAL）

---

## 音频修复（2026-12-06）

### 现象
Android 11 起来后媒体播放无声。第一版判断是 ACDB 校准数据缺失，证据：全盘 `.acdb` 计数为 0、`ACDB AudProc vol returned = -8`、`ACDB AFE returned = -8`、HAL 信号功率 -87 dB。

### 真正根因（Codex 诊断）
| 项目 | 原厂 P729 | 修复前 |
|---|---|---|
| WCD9304（Sitar）MCLK | `WCD9304_USE_MI2S_CLK_9600=y` → GPIO53 / MI2S osr_clk | 选项关闭 → GPIO66 / pcm_clk |
| A2220 的 I²C | `2MIC_QUP_I2C_GSBI2=y` → GSBI2 / 2-003e | 供体 Kconfig 丢失 → GSBI5 / 5-003e，`-110` 无限重试 |

结论：通路是开的（PCM 指针前进、DAPM 路径开启、GPIO165 功放变高），但 **codec 主时钟走错引脚**，没有工作时钟。acdb 的 -8 只是表查询失败，两代 ROM 都有内含 AcdbData 的 `libaudcal.so`，不等于坏。

### 修复内容
1. `arch/arm/mach-msm/Kconfig`：恢复 `2MIC_QUP_I2C_GSBI2` 选项
2. defconfig 增加两项：
   ```
   CONFIG_2MIC_QUP_I2C_GSBI2=y
   CONFIG_WCD9304_USE_MI2S_CLK_9600=y
   ```
3. `devices-8960.c`：恢复 `qup_i2c.2` 的 platform_device（MMIO `0x16180000`、IRQ `GIC_SPI_START+149`、GPIO12/13 作 SDA/SCL）
4. `msm_clocks_8930`：补 `qup_i2c.2` 的 `core_clk` 与 `iface_clk` 绑定
5. 重编 zImage（含 `CONFIG_BT_HCISMD=y`），用当前 Magisk ramdisk 重组 boot，`dd` 写回 boot 分区

### 验证结果
| 项 | 结果 |
|---|---|
| 内核配置 | `2MIC_QUP_I2C_GSBI2=y`、`WCD9304_USE_MI2S_CLK_9600=y`、`BT_HCISMD=y`、`CHN_CTC=y` |
| A2220 的 I²C | `/sys/bus/i2c/devices/2-003e`，`audience_a2220` 已绑定 |
| I2C 超时 `-110` | 0 次 |
| 蓝牙 | `enabled: true, state: ON` |
| 扬声器 | 有声 |

### 产物
- `p729-story/firmware/boot/p729-android11-boot-AUDIO.img`
- `p729-story/firmware/kernel/zImage-audio-gsbi2`
- `p729-story/firmware/kernel/p729-audio-gsbi2.patch`（符号定义）
- `p729-story/firmware/kernel/p729-audio-kconfig.patch`（Kconfig）
- `p729-story/firmware/kernel/p729-audio.config`（两项配置）
