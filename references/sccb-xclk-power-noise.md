# SCCB 通信、XCLK、电源管理与粉线/噪点

> 本文件是 `SKILL.md` 症状 B/C/D 的深度参考。本项目代码是一个实现样例；跨项目时以目标 PCB 的上拉、FPC、DOVDD、XCLK、SCCB 压测结果为准。

经验模组：AX5640 500W-V11、FD5640。MC5640 未实测。

## 目录

1. [SCCB 400kHz NACK](#sccb-400khz-nack)
2. [PCB 设计建议](#pcb-设计建议)
3. [XCLK 频率与发热/噪点](#xclk-频率与发热噪点)
4. [粉色竖线/噪点](#粉色竖线噪点)
5. [电源管理：PWDN 暖待机 vs 硬休眠](#电源管理pwdn-暖待机-vs-硬休眠)
6. [待机发热](#待机发热)

---

## SCCB 400kHz NACK

**现象：** AX5640 500W-V11 在 400kHz SCCB 下，AF 固件批量写入（4077 字节）过程中 NACK。默认 ~100kHz 下稳定。

**验证方式：** 串口诊断命令 `CAM_AF_SCCB_TEST`（100kHz）和 `CAM_AF_SCCB_FAST_TEST`（400kHz）各跑 50 次压力测试，覆盖冷启动、热机、Wi-Fi 工作期、低电量、连续取景后拍照。

**通用结论：** 不要假设所有 OV5640 兼容模组都能稳定跑 400kHz。AF 微码是长时间连续 SCCB 写入，会放大上拉、总线电容、FPC、串扰、电源噪声和 clone timing 容差的问题。本项目第一版在 400kHz 偶发 NACK，默认保持 `esp32-camera` 的保守 SCCB 时钟（~100kHz）。其他项目可尝试 200/400kHz，但必须用压力测试证明零 NACK。

| SCCB 时钟 | AF 固件加载耗时 | 稳定性 |
| --- | --- | --- |
| ~100kHz（默认） | ~2030ms | 本项目稳定 |
| 400kHz | ~934ms | 本项目 clone 模组偶发 NACK |

---

## PCB 设计建议

PCB 设计阶段降低 SCCB 不稳定风险：

1. **SIOC/SIOD 外部上拉到 DOVDD**，官方 DVP R2.13C 给的标准值是 5.1k；实际 PCB 可预留 2.2k / 3.3k / 4.7k / 5.1k 焊盘位做边沿和功耗折中。
2. **SIOC/SIOD 和 XCLK/PCLK 预留串联阻尼位**（0Ω 起步，可换 22–33Ω）。
3. **SCCB 走线远离 XCLK/PCLK 长距离平行**，避免串扰。
4. **保证相机 DOVDD/AVDD/DVDD/AFVDD 近端去耦**，每个电源脚旁 100nF + 1µF。
5. **AFVDD 独立滤波/储能**，避免马达电流串到 DOVDD/AVDD 造成纹波。

> 没有示波器时，不要把“能跑一次”当稳定。用 SCCB 压力测试跑 50+ 次，覆盖冷启动、热机、Wi-Fi 工作、低电、连续取景后拍照和休眠恢复，要求零 NACK。若失败，先调上拉/串阻/FPC/供电，再考虑降速。

---

## XCLK 频率与发热/噪点

XCLK 影响传感器工作速度，也可能影响发热和噪声，但不是粉线/发热的唯一原因。默认值要按产品目标和用户实测选择：电池设备通常优先稳定/低热，若某批模组高 XCLK 下温升和粉线都可接受，也可以把高 XCLK 作为用户可选项。

> **2026-06 重大发现：XCLK 频率直接影响 AF 假对焦。** AF 固件微码按 24MHz 编译，非 24MHz 下 AF 时序错乱导致假对焦。**FD5640 在 20MHz AF XCLK 下稳定假对焦，24MHz 下正常；AX5640 不敏感。** 详见 `af-focus.md`「XCLK 与 AF 假对焦」。这意味着 AF XCLK 不能只考虑速度/发热，还必须考虑 AF 正确性——对敏感模组，AF 时必须用 24MHz。

| XCLK | AF 速度 | AF 正确性 | 发热 | 噪点 |
| --- | --- | --- | --- | --- |
| 10MHz | 较慢 | 未测 AF 假对焦 | 低 | 较好 |
| 12MHz | 中等 | 未测 AF 假对焦 | 中等 | 中等 |
| 20MHz | 快（~2550ms） | **FD5640 假对焦**；AX5640 正常 | 某批模组明显发热 | 某批模组粉线变差 |
| 24MHz | 快（~2187-4600ms） | **FD5640/AX5640 都正常** | 可能更热 | 需实测 |

> 本项目中 20MHz 能把 AF focused 时间从 ~4000ms（12MHz）降到 ~2550ms，但某批模组发热和粉线明显变差，且 FD5640 在 20MHz 下假对焦。不要把这条经验写成”所有模组高 XCLK 都会严重发热/粉线/假对焦”。通用建议是把 XCLK 当作对照变量：同场景拍 10/12/20/24MHz，比较温升、粉线、JPEG 可读性、AF 时间和 **AF 对焦正确性**，再决定默认值或用户可选范围。

**推荐策略：AF 时 XCLK 与捕获时 XCLK 分离。** AF 阶段临时切 24MHz（保证 AF 固件时序正确），AF 完成后恢复到 app 配置的较低捕获 XCLK（如 12-16MHz，控制发热/噪点）。本项目实现：`captureStableJpegFrame` 里 AF 前 boost 到 `gConfig.cameraAfXclkMhz`（默认 24），AF 后 restore 到捕获 XCLK。

**预览 XCLK 通常应更低**，预览只构图，不需要高分辨率高刷新。

**配置链路审查：** App 里有 `AF XCLK` / `拍照 XCLK` 滑条不等于算法已生效。要看固件是否在单次 AF 前切 XCLK、AF 后恢复、恢复后重新检查 `0x3029`，并在日志/状态里区分配置值和实际 `gCameraXclkHz`。**特别注意：固件里 AF XCLK 必须用 `gConfig.cameraAfXclkMhz`（app 配置值），不能写死常量——否则 app 设置不生效（本项目曾因写死 `kOv5640ProductionAfXclkMhz` 导致 app AF XCLK 设置被忽略）。**

持久化也要端到端审查：`AF XCLK` 和 `拍照 XCLK` 至少要同时覆盖配置解析、旧值快照、change detection、保存、状态 JSON、拍照前实际 `applyCameraXclkMhz()`、AF 后恢复。只看 UI 有滑条或状态 JSON 有字段，不足以证明设备重启后仍会按该值工作。

---

## 粉色竖线/噪点

**现象：** 暗光下画面出现粉色/紫色竖线或条纹噪点。它常和模组质量/批次、高模拟增益、供电噪声、温度、XCLK 相关，但不同模组差异很大；有的模组高 XCLK 下温升不明显，粉线也不影响可读性。

**相关因素（按实测相关性判断，不要预设单一原因）：**

1. **模组质量/批次**：这是优先级很高的因素。同一设计换模组后粉线和热表现可能明显不同。
2. **高模拟增益**：OV5640 默认 AEC 会把增益拉到很高（实测可达 6x+），高增益放大传感器底噪和供电纹波。
3. **模组温度**：若用户反馈“热了以后粉线明显增加”，再优先查休眠、连续 AF、XCLK 和供电。
4. **XCLK 频率**：XCLK 是排查变量，不是默认根因。某些模组高 XCLK 影响不大，某些会明显变差。
5. **供电噪声**：AVDD/DOVDD 滤波不足时纹波被增益放大。

**缓解方案（不能根治）：**

1. **限制增益上限**：通过 `0x3A18`/`0x3A19` 设 gain ceiling。文档拍摄场景建议 ~6x（`0x0060`），暗光保守可限 ~3x（`0x0030`）。
2. **按用户反馈做 XCLK A/B 测试**：如果 20/24MHz 图像仍可读、温升可接受，可以保留为可选；如果粉线或热明显变差，再降 XCLK 或只在 AF 阶段临时升频。
3. **控制不必要工作时间**：不用时让相机休眠（PWDN + 停 XCLK + 停 DVP），减少温度累积。
4. **保证供电去耦**：AVDD/DOVDD/DVDD 近端去耦，AFVDD 独立滤波。
5. **换模组验证**：如果某批模组粉线严重，换同规格不同批次/供应商模组往往比软件调参更有效。

> **粉线是硬件/模组层面问题，不能靠后处理根治。** 但不要把它简单归因成“XCLK 高导致发热，发热导致粉线”。正确做法是按用户实测反馈做对照测试，找出该批模组上最强相关因素。

---

## 电源管理：PWDN 暖待机 vs 硬休眠

电池供电设备相机不用时必须休眠。但 AF 固件加载 ~2s，频繁重载影响体验。

**PWDN 暖待机（短时间）：**
- 停止 AF 任务/命令，停止 DVP/DMA 输出。
- 拉高 PWDN 引脚；官方 DVP R2.13C 要求 PWDN 拉高后 XCLK 至少再保持 0.1ms，然后才能拉低/停止 XCLK。
- 停止 XCLK，并把软件跟踪值（例如 `gCameraXclkHz`）同步置 0。
- 保留 `esp_camera` 初始化状态和 AF 固件微码。
- 恢复时先加 XCLK，等待至少 0.1ms，再拉低 PWDN；随后读 `0x3029` 确认 AF 固件仍在（优先接受 `0x70` IDLE 或 `0x10` FOCUSED）。
- 恢复快（实测 ~177ms）。
- 适合 30 秒内可能重进取景的场景。
- 超时（如 30 秒）后自动转硬休眠。

**warm standby safe guard 审查：** 函数名如果像 `cameraWarmStandbyLooksSafe` / `inactiveCameraSleepGuard`，不能只检查 PWDN 或 DVP 状态。安全条件至少应包含：PWDN 已 assert、DVP/DMA 已停、XCLK GPIO/LEDC 已停且软件跟踪值为 0、AF task 未运行、无预览/拍照 session 持有相机。若 guard 忽略 XCLK，可能出现“看起来已 PWDN，实际仍给传感器送时钟”的长期发热/耗电回归。

**warm resume 的 SCCB 细节：** PWDN 释放后立刻读 SCCB 可能读到瞬态错误（如 `0xFF`）并误判 AF 固件丢失。通用做法是加短 settle 后再读，失败时再延迟重试一次；如果重试恢复，说明模组唤醒偏慢，不要马上付出 2s 微码重载代价。

**硬休眠（长时间）：**
- `esp_camera_deinit()` 完全释放相机。
- PWDN 拉高，XCLK 停止，DVP 信号脚设为高阻。
- AF 固件丢失，重进时需重新加载（~2s）。
- 功耗最低。
- 适合长时间空闲或深睡前。

**选择策略：**
- 退出取景后 30 秒内可能重进 → PWDN 暖待机。
- 超过 30 秒 / 深睡 / 异常恢复 / 冷启动 → 硬休眠。
- 暖待机超时自动转硬休眠，避免长期 PWDN 仍发热。

> PWDN 是否真有效取决于模组硬件。部分模组 PWDN 引脚可能没正确连接或不够彻底。PWDN 后仍发热需硬休眠。本项目 `Pins::CAM_PWDN` 若 < 0 表示无 PWDN，只能靠停 XCLK + deinit。

---

## 待机发热

**现象：** 相机不在使用中时模组仍发热。

**常见原因：**
1. PWDN 没拉高。
2. XCLK 没停（传感器仍在工作）。
3. DVP 输出没停（DMA/引脚仍活跃）。
4. AF MCU 没停（仍在跑固件）。
5. 暖待机超时但没转硬休眠。

**正确休眠流程：**
1. 停止 AF（release / hold MCU reset）。
2. 停止 DVP 输出。
3. PWDN 拉高。
4. 等待至少 0.1ms，停止 XCLK，并把软件跟踪值置 0。
5. DVP 信号脚设为高阻（避免漏电）。
6. 硬休眠则 `esp_camera_deinit()`。

**软件边界（重要）：**
- 只在 Preview 或 Capture 期间让相机工作。
- 主页、待机、上传等待、深睡前都要强制相机休眠。
- 上传等待模型阶段不能让相机维持活动状态。
- 深睡前必须执行完整相机休眠流程（`prepareCameraForDeepSleep`）。

**深睡 GPIO 保持：** 深睡时 PWDN 用 `holdOutputLevelDuringDeepSleep` 保持 HIGH，避免深睡期间 PWDN 电平漂移导致相机重新上电。唤醒后重新 `pinMode` + `digitalWrite` + `gpio_hold_dis`。

---

## 参考

- 本项目电源管理：`firmware/src/main.cpp` 的 `forceCameraHardwareSleep`、`prepareCameraForDeepSleep` 和 PWDN 控制逻辑
- 本项目硬件经验：`references/ax5640_ov5640_pico_notes.md`
- OmniVision OV5640 DVP R2.13C：先读 `references/ov5640-dvp-r2.13c-map.md`，再打开 `references/ov5640-dvp-r2.13c.pdf` 的 SIO_C/SIO_D 上拉、PWDN/XCLK power down/up、PWDN 高电平时 DVP 输出三态章节
- `esp32-camera` OV5640 发热 issue：<https://github.com/espressif/esp32-camera/issues/467>
