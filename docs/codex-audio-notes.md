# SCH-P729 Android 11 扬声器无声排查

## 先恢复原厂的两项音频硬件配置

这台 SCH-P729 的板级版本是 0x0b。对照原厂 boot 内的配置和实机 /proc/config.gz，发现两处差异。扬声器优先看 codec 主时钟。

| 项目 | 原厂 SCH-P729 | 当前 LineageOS 18.1 实机 |
| --- | --- | --- |
| WCD9304（Sitar）MCLK | WCD9304_USE_MI2S_CLK_9600=y，板级驱动选择 GPIO53 和 MI2S osr_clk | 选项关闭，Open 板分支选择 GPIO66 和 pcm_clk。播放期间实机 GPIO66 登记为 I2S_MCLK |
| Audience A2220 的 I²C | 2MIC_QUP_I2C_GSBI2=y，GSBI2，地址 0x3e | 供体 Kconfig 丢失 GSBI2 选项，板级代码回退到 GSBI5，实机 5-003e 反复写入超时（-110，ETIMEDOUT） |

使用 48 kHz、660 Hz 的低电平测试音观察了无声问题涉及的 PCM 输出路径。应用的播放头走过 430080 帧，ALSA pcm0p 进入 RUNNING 且 hw_ptr 前进，ASoC 的 MCLK、RX_I2S、DAC、LINEOUT1/2 和 Ext Spk 路径通电，GPIO165 随播放变高。测试期间没有调 mixer。上述结果确认采样数据到达 PCM、驱动打开了扬声器路径，仍需靠实机听音或测量确认物理输出。A2220 主要用于语音处理，其超时与扬声器播放无声的直接因果关系尚未验证。

## ACDB 和供体 ROM

- 原厂 system 没有独立 .acdb 文件，但有 libacdbloader.so（21,536 B）和 libaudcal.so（1,907,768 B）。新版实机 /vendor/lib 的对应文件为 25,648 B 和 1,894,752 B。两代加载器均依赖 libaudcal.so、调用 acdb_ioctl 并使用 /dev/msm_acdb。两代 libaudcal.so 均包含 AcdbData 系列数据符号，例如 AcdbDataAudProcGainDepCOPPTopology1 和 AcdbDataIoctl，并保留 /etc/audio_cal.acdb 等外部路径。最符合证据的解释是原厂可用库内的旧式校准表，外部文件可用于附加或覆盖。尚未逐项追踪执行中的表选择。没有证据表明 modem 提供了缺失的 AudProc/AFE 表，MBHC、ANC 文件分别服务于耳机检测和降噪。
- 核对了 sileshn 的 lineage-18.1 vendor 树 cc233fcd5。melius 相关路径没有 .acdb 或 acdbdata，melius-common 的 libacdbloader.so 和 meliusltexx 的 libaudcal.so 和实机文件分别逐字节相同。这解释了独立文件为什么缺席。没有找到足以确认同一构建在 GT-I9200 扬声器上表现的实测记录，不能由文件清单推断 I9200 也无声。[sileshn vendor 源码](https://github.com/sileshn/proprietary_vendor_samsung/tree/cc233fcd5b64b977caa5114aea4ec99d6708dd7e)
- 原厂 snd_soc_msm_Sitar 的扬声器设备也使用 ACDB ID 15。15 是 HAL 选取扬声器校准的设备键，与音量档位无关。AudProc/AFE 返回 -8 表明本次表查询失败，仅凭返回值无法确定 DSP 最终使用旧表、默认值还是其他状态。AudioFlinger 的 Signal power history 是软件音频流的电平历史，-87 dB 无法说明数字音量被设为 0，也无法衡量扬声器端信号。

## 复测顺序与成功判据

1. 在现有 CTC 内核树上应用 p729-audio-kconfig.patch。它只恢复 GSBI2 的 Kconfig 定义，board-melius.c 已有对应的控制器、平台配置和 A2220 注册分支。将 p729-audio.config 中两个选项合并到当前 Android 11 的 msm8930_melius_chn_ctc_defconfig 中，每个选项保留一个定义。沿用当前带 HCI SMD 的 Android 11 boot 构建流程。编译前和生成 zImage 后，分别核对两项音频开关及 CONFIG_BT_HCISMD=y。准备当前可引导的 boot 备份，再以相同 Android 11 ramdisk 打包，方便只替换 boot 做一次 A/B。若新 boot 需要 Magisk，用当前流程重新修补后再刷。
2. 开机后核对 /proc/config.gz。播放短测试音时，debugfs 应把 I2S_MCLK 登记在 GPIO53，/sys/bus/i2c/devices/2-003e 应出现并绑定 Audience 驱动。用本轮启动日志观察是否还重复报 -110，再用实际扬声器确认铃声和媒体可听、音量能调整，并复验蓝牙。若扬声器恢复，即使 ACDB 仍有日志报错，也记录它与实测的关系后再决定是否继续调校。
3. 若时钟和总线均恢复但仍无声，先在相同 PCM 下读回 mixer 并比对原厂 UCM。两代路由在 DAC1/2/3 选择和 RX 通道上匹配，但 LINEOUT/Digital Volume 控件值可能使用不同标尺，勿照搬数值。如果仍能重现相关校准错误，接着核对同机型原厂 libacdbloader.so＋libaudcal.so 的动态依赖和导出符号，再用可撤销的 overlay 成对试验，同时看 audioserver 是否正常及 ACDB 日志是否变化。
4. 固定增益只适合在确认时钟、路径和相应 mixer 控件标尺后做低电平定向实验。其他机型的 .acdb 可能使用不同拓扑和设备映射，且当前加载器引用的是旧式文件路径，直接复制到 acdbdata 目录缺乏依据。整套替换原厂 HAL 的成本最高，4.2.2 HAL 依赖 libalsa-intf、libmedia、Samsung RIL 等老接口，直接换到 Android 11 有 ABI 不兼容风险。

两个产物位于 dev/tmp/melius/p729-port/。补丁已在现有 CTC 工作树通过 git apply --check。当前未编译、未刷入测试内核，扬声器是否恢复待上机验证。

[板级代码](https://github.com/sileshn/android_kernel_samsung_msm8930-common/blob/729a1942f9a1373d59e589c8a266943e63302454/arch/arm/mach-msm/board-melius.c) · [GPIO 定义](https://github.com/sileshn/android_kernel_samsung_msm8930-common/blob/729a1942f9a1373d59e589c8a266943e63302454/arch/arm/mach-msm/include/mach/melius-gpio.h) · [MSM8930 音频驱动](https://github.com/sileshn/android_kernel_samsung_msm8930-common/blob/729a1942f9a1373d59e589c8a266943e63302454/sound/soc/msm/msm8930.c)\n