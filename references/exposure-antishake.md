# 曝光与防抖

> 本文件是 `SKILL.md` 症状 E 的深度参考。AEC band 机制和寄存器地址相对通用；防抖等级、曝光行数和增益阈值是本项目策略样例，跨项目要按镜头、XCLK、照明频率和目标亮度重新验证。

经验模组：AX5640 500W-V11、FD5640。MC5640 未实测。

## 目录

1. [OV5640 AEC 绕过曝光上限](#ov5640-aec-绕过曝光上限)
2. [增益驱动的自适应防抖](#增益驱动的自适应防抖)
3. [配置持久化链路审查](#配置持久化链路审查)
4. [低光粉线与 gain ceiling](#低光粉线与-gain-ceiling)

---

## OV5640 AEC 绕过曝光上限

**现象：** 设了 `0x3A02`/`0x3A03`（50Hz 最大曝光行数）和 `0x3A14`/`0x3A15`（60Hz 最大曝光行数），但 OV5640 的 AEC 在 band 模式下实际曝光可以超过这个限制。

**根因：** OV5640 AEC 的 band 模式下，实际曝光 = `band_size × max_bands`。`0x3A02`/`0x3A03` 只限制单次曝光行数，AEC 可以通过增加 band 数量延长总曝光时间，绕过这个上限。

**方案：** 同时限制 band 数量（`0x3A0D` = 60Hz max bands，`0x3A0E` = 50Hz max bands）。本项目实测将 B50 限制 `0x03`、B60 限制 `0x04` 后，AEC 的 band 模式总曝光上限与 motion ceiling 对齐；其他 XCLK/帧率/照明环境应重新确认。

**关键曝光寄存器：**

| 寄存器 | 用途 |
| --- | --- |
| `0x3A02` / `0x3A03` | 50Hz 最大曝光行数（高/低字节） |
| `0x3A14` / `0x3A15` | 60Hz 最大曝光行数（高/低字节） |
| `0x3A0D` | 60Hz 最大 band 数 |
| `0x3A0E` | 50Hz 最大 band 数 |
| `0x3A18` / `0x3A19` | gain ceiling（增益上限，高/低字节） |
| `0x350A` / `0x350B` | 当前增益（高/低字节，AEC 实际增益） |

> 中国大陆照明是 50Hz，应优先确保 50Hz 相关寄存器正确。但 60Hz 寄存器也要设，避免 AEC 在 60Hz 模式下失控。

---

## 增益驱动的自适应防抖

**问题：** 防抖（短曝光）和亮度（长曝光）是矛盾的。固定一个曝光上限不能兼顾。

**核心洞察：** AEC 增益（gain）是场景亮度的实时指示器。增益低说明场景亮，可用短曝光（防抖）；增益高说明场景暗，应该用长曝光（保亮度）。暗光下运动模糊本来就不太明显（低对比度），所以暗光优先保亮度是合理的。

**通用方案：**

1. 拍照前读当前 AEC 增益（`0x350A`/`0x350B`，即 `before.gainRaw`）。
2. 增益 < 阈值（场景够亮）→ 用短曝光上限（防抖）。
3. 增益 >= 阈值（场景暗）→ 用长曝光上限（保亮度）。

**本项目用户可调等级样例（0–5，对应 `shortCeilings[]` / `gainThresholds[]`）：**

| 等级 | 短曝光上限（raw） | 增益阈值 | 说明 |
| --- | --- | --- | --- |
| 0 | — | — | 关闭防抖，始终用长曝光（最大亮度） |
| 1 | `0x0320`（800, ~27ms） | `< 0x10`（1x） | 仅在非常亮时防抖 |
| 2 | `0x02C0`（704, ~23ms） | `< 0x18`（1.5x） | |
| 3 | `0x0280`（640, ~21ms） | `< 0x20`（2x） | 默认 |
| 4 | `0x0240`（576, ~19ms） | `< 0x28`（2.5x） | |
| 5 | `0x0200`（512, ~17ms） | `< 0x30`（3x） | 激进防抖，较暗也会启用 |

> raw 值是 OV5640 的曝光行数。一行时间取决于 XCLK 和配置，10MHz 下约 34µs/行，800 行 ≈ 27ms。

**判定逻辑样例（本项目 `preparePreCaptureDocumentExposure`）：**

```c
const bool sceneBrightEnoughForAntiShake =
    antiShakeActive &&
    before.valid && before.ov5640RegistersValid &&
    before.gainRaw > 0 && before.gainRaw < gainThreshold;
const uint16_t exposureCeilingRaw =
    sceneBrightEnoughForAntiShake ? shortCeiling
                                  : (lowLight ? lowLightCeiling : defaultCeiling);
```

**实现要点：**

- 短曝光上限只在"场景够亮"时生效。增益超阈值时回退到长曝光上限。
- 等级越高，短曝光越短（防抖越强），增益阈值越高（在更暗场景也启用防抖）。
- 等级 0 = 完全关闭防抖，始终用长曝光上限。
- 还有低光分支（`lowLight`）：低光且有增益余量（`lowLightHasGainHeadroom`）用低光 motion ceiling，否则用默认 ceiling。

**后置钳位（防 AEC 不听话）：** 设完 ceiling 后再读一次 `after` 采样。如果实际曝光仍超过 ceiling，可以在增益上限允许时手动钳位曝光并补偿增益。本项目在 `preparePreCaptureDocumentExposure` 使用 `compensatedGain = gainRaw * exposureRaw / ceilingRaw` 作为兜底。跨项目要确认手动曝光/增益写入不会破坏自动白平衡和后续帧。

---

## 配置持久化链路审查

防抖、曝光和 XCLK 这类配置常见 bug 不是算法写错，而是配置链路漏了一环。审查一个字段是否真实生效时，按下面顺序走完：

1. **解析**：远程配置/串口/App 是否把字段解析进 `gConfig` 或等价结构。
2. **旧值快照**：拉取新配置前是否保存了旧值用于比较。
3. **change detection**：该字段是否参与“配置是否变化”的判断。
4. **保存**：变化后是否写入 NVS/flash/配置文件。
5. **状态输出**：状态 JSON/日志是否输出保存后的值和实际使用值。
6. **算法使用**：拍照/预览路径是否读取该字段，而不是仍用常量或旧默认值。

`anti_shake_level` 是典型检查项：如果它能解析、能用于 `preparePreCaptureDocumentExposure`，也能保存，但没有加入 `fetchRemoteConfig()` 或等价函数的 change detection，那么“只改防抖等级”不会触发持久化，重启后恢复旧值。`camera_af_xclk_mhz`、`camera_xclk_mhz`、低光 gain ceiling 也按同一链路审查。

---

## 低光粉线与 gain ceiling

OV5640 DVP R2.13C 明确当前增益来自 `0x350A`/`0x350B`，gain ceiling 由 `0x3A18`/`0x3A19` 控制。低光粉线/紫线场景里，gain ceiling 是噪声放大的关键旋钮。

文档拍摄默认增益上限和低光保守增益上限应分开审查：文档场景为了可读性可能允许约 6x（如 `0x0060`），低光粉线保护可能需要更低（如 `0x0030`）。如果把低光分支也提高到和普通文档分支一样的上限，暗光亮度会提高，但会削弱粉线/竖线保护，特别是在高 XCLK、温升或供电噪声同时存在时。

排查时记录三件事：`before.gainRaw` / `after.gainRaw`、实际写入的 `0x3A18`/`0x3A19`、低光分支选择原因（例如 `lowLightHasGainHeadroom`）。不要只看最终 JPEG 亮度判断配置正确。

---

## 参考

- 本项目防抖/曝光逻辑：`firmware/src/main.cpp` 的 `preparePreCaptureDocumentExposure`
- 寄存器速查：`registers.md`
- OmniVision OV5640 DVP R2.13C：先读 `references/ov5640-dvp-r2.13c-map.md`，再打开 `references/ov5640-dvp-r2.13c.pdf` 的 4.11 gain/shutter/capture flow 和附录 banding filter 计算
