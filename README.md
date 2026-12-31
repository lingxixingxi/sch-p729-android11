# SCH-P729 · Android 11

把一台 2013 年的三星电信定制机（SCH-P729 / Galaxy Mega 6.3 DUOS，代号 `melius3gduosctc`），从 Android 4.2.2 刷成了可用的 Android 11。

**屏幕、触控、WiFi、蓝牙、声音、root 全部可用。**

> 这台机器的代号不在任何第三方 ROM 的支持列表里。它的内核板级配置是 `CONFIG_MACH_MELIUS_CHN_CTC`，而所有现成的 melius 内核用的都是 `EUR_LTE`。
> 这份仓库记录了从零适配它的完整过程——不是「照教程刷机」，是「内核级救援」。

---

## 成果

| 项 | 状态 |
|---|---|
| 系统 | Android 11（LineageOS 18.1 用户态 + 重编的 CTC 内核） |
| 屏幕 / 触控 | 720×1280，正常 |
| WiFi | 正常（关联 + DHCP） |
| 蓝牙 | 正常（ON，0 崩溃） |
| 音频 | 正常（扬声器有声） |
| root | Magisk 26.4 |
| 模拟点击 | `su -c input` 可用 |
| 无 SIM 进系统 | 正常 |

---

## 这个仓库里有什么

| 文件 | 说明 |
|---|---|
| `STORY.md` | 完整故事线——六个问题，一层比一层深 |
| `SOLUTION.md` | 技术方案（含内核重编流程） |
| `AI-PROMPT.md` | **给 AI 的刷机提示词**——复制给你的 AI，让它带你刷 |
| `docs/codex-kernel-notes.md` | 内核适配技术底稿（Codex 撰写） |
| `docs/codex-audio-notes.md` | 音频修复技术底稿 |
| `figures/` | 过程截图（15 张） |
| `firmware/` | 固件、boot、recovery、校验清单 |

**刷机包与镜像**在 [Releases](https://github.com/lingxixingxi/sch-p729-android11/releases) 里：

- `EXPERIMENTAL-lineage-18.1-SCH-P729-CTC.zip` — 完整刷机包（483 MB）
- `05-p729-ctc-twrp-test.tar` — 精简 TWRP（Odin 刷入用）
- `p729-android11-boot-AUDIO.img` — 当前生效的 boot（含蓝牙 + 音频内核）
- `boot-magisk-backup.img` — 回滚备份

---

## 六个问题

```
Odin "Unassigned file"    → tar 内文件名必须叫 recovery.img
内核卡 SAMSUNG logo       → 板级配置 EUR_LTE vs CHN_CTC
蓝牙永不开启              → 内核缺 CONFIG_BT_HCISMD
通知栏拉不下来            → setupwizard 的 DISABLE_EXPAND
联系人崩溃循环            → 旧 Schema 不兼容
没有声音                  → codec MCLK 走错引脚 + A2220 挂错总线
```

每一个的解法都不在应用层——全在内核配置、设备树和系统属性里。

---

## 想要自己刷？

1. **先读 `STORY.md`**——知道每一步在干什么
2. **把 `AI-PROMPT.md` 复制给 AI**——它会带你走完整流程
3. **看 `SOLUTION.md`**——需要技术细节时查
4. **回滚**：`firmware/README.md` 里有三档回滚路径（Magisk 备份 / 首版内核 / 官方固件）

⚠️ **警告**：刷机有风险。请先备份数据，并确保能拿到官方固件。

---

## 致谢

内核适配与音频修复由 **Codex** 完成（补丁、设备定义、诊断），Fairy 负责执行与验证。

特别感谢 sileshn 的内核源码与 LineageOS 社区。

---

## License

文档与脚本：MIT。
固件：各自原始许可（LineageOS / GPL）。
