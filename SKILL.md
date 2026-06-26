---
name: ov5640-troubleshooting
description: 排查 ESP32/ESP32-S3 上 OV5640 兼容自动对焦摄像头模组（AX5640、FD5640、FB5640 等 AF 克隆模组）的硬件/固件故障时使用本 skill。本 skill 适用于摄像头模组本身出问题的场景：AF 对焦失败或假对焦（AF 报成功但画面模糊、hill-climb 爬坡陷入局部极值）、VCM/音圈马达写寄存器后无动作、AF 固件/微码加载或校验失败、SCCB/I2C 返回 NACK、模组异常发热或待机漏电、低光粉色竖线/噪点、曝光上限被 AEC 绕过、AF 状态机卡住不推进、拍照后 AF 马达归位声/镜头回弹、release focus 触发异常。寄存器 0x3022、0x3029、0x3602、0x3603 出现在摄像头调试语境中是强触发信号。即使用户没说 "OV5640"，只要提到 AX5640/FD5640/兼容 AF 模组、esp32-camera AF、VCM seed、爬坡假对焦、release focus、拍照后异响也应触发。不要触发：系统级 ESP32 功耗预算优化（摄像头仅是多个外设之一）、WiFi/BLE 问题、镜头清洁、屏幕集成、通用 OV5640 数据手册查阅、OV2640/其他传感器、STM32/非 ESP32 平台、JPEG 上传协议。
---

# OV5640 兼容模组排障

本 skill 用于排查 OV5640 及其兼容 AF 模组的真实硬件/固件问题。它沉淀了 ESP32-S3-PICO-1 + AX5640 500W-V11 / FD5640 的实机经验，但这些经验只是可复测样本，不是所有 OV5640 模组的通用定值。回答时先给通用诊断方法，再把本项目数值作为参考起点。

## 经验边界（先确认适用性）

| 维度 | 覆盖 | 不覆盖 |
| --- | --- | --- |
| 模组 | AX5640 500W-V11、FD5640（OV5640 AF 兼容 DVP 模组） | MC5640（尚未实际使用，不要把这里的结论直接套用） |
| 平台 | ESP32-S3-PICO-1，长时间实机调试 | 其他 MCU 可参考寄存器层面结论，但时序/驱动细节需自行验证 |
| 驱动 | Espressif `esp32-camera` OV5640 驱动 + OV5640 AF 固件微码 | 非 esp32-camera 的私有驱动 |
| XCLK 与 AF | FD5640 在非 24MHz AF XCLK 下稳定假对焦；AX5640 不敏感。AF 微码按 24MHz 编译 | 其他 XCLK 值/其他模组的 AF 行为未测，需单独验证 |

> 遇到 MC5640 时：明确告知"本 skill 经验不覆盖 MC5640"，可参考 `references/mc5640`（本项目）的资料做下一版设计，但不能直接套到已打板硬件。

## 什么是"OV5640 兼容模组"

OV5640 是 OmniVision 500 万像素 DVP 传感器，自带 AF，需上传约 4KB AF 固件微码到片内 RAM。市场上大量"OV5640 AF 模组"并非原厂芯片，而是兼容/替代芯片（AX5640、FD5640、FB5640 等），引脚和寄存器兼容，但有实际差异：SCCB 时序裕量、AF 固件 ACK 行为、VCM 驱动器、镜头行程、发热和噪声特性都可能不同。因此不要把某块板子的 VCM 值、XCLK、超时、fallback 阈值直接照搬到另一块板子。

## 如何用本 skill

1. 先按下面的**症状诊断决策树**定位问题类别。
2. 读对应的 `references/<文件>.md` 获取根因、实测数据、代码级方案。
3. 涉及具体寄存器/数值时查 `references/registers.md`。
4. 需要官方依据时先读 `references/ov5640-dvp-r2.13c-map.md`，再按索引打开 skill 内置的 `references/ov5640-dvp-r2.13c.pdf` 对应章节。不要一次性读整本 PDF。
5. 如果用户正在处理本 workspace，再对照 `firmware/src/main.cpp` 和 `firmware/lib/esp32-camera/sensors/ov5640_af.c` 确认当前实现。若用户是在别的项目/别的 PCB 上排障，把本项目代码只当作一个实现样例。

## 症状诊断决策树

### 症状 A：AF 对不上焦 / 画面模糊

最常见、最严重。先读 `references/af-focus.md`。

1. **读 `0x3029` 确认 AF 固件已加载**：应为 `0x70`（IDLE）。不是 → 固件没加载/加载失败，见 af-focus.md「AF 固件加载基础」。
2. **检查 AF 时 XCLK 是否为 24MHz**：AF 固件微码按 24MHz XCLK 编译。非 24MHz 下 AF 内部时序计算（曝光行、帧率、爬坡采样间隔）偏差，可直接导致假对焦。**不同模组对 XCLK 偏差的敏感度不同**：FD5640 在 20MHz 下稳定假对焦（VCM 锁近端 42–156），24MHz 下正常；AX5640 在 20MHz 下仍正常。排查 AF 假对焦时，先把 AF 时 XCLK 设 24MHz，再判断是否还有问题。见 af-focus.md「XCLK 与 AF 假对焦」。
3. **AF 报 FOCUSED 但画面模糊（假对焦）**：AF 报 `0x3029=0x10` 但画面软。读 VCM（`0x3603`/`0x3602`），再和该模组的距离-VCM 标定对比：
   - 若 VCM 落在明显不符合拍摄距离的端点区间 → **假对焦**（爬坡局部极值陷阱）。见 af-focus.md。
   - 通用修法是先做 VCM sweep 标定，再选择 AF 前 seed、假对焦阈值和手动 fallback 值；不要直接照搬本项目的阈值。
   - 本项目 AX5640 样例：AF 前 seed=500；fakeFocus 主路径阈值<250/fallback=384；near-retry 兜底阈值<180/fallback=440。它们是可复测起点，不是通用值。
4. **换模组对照**：如果怀疑 AF 假对焦是模组缺陷，换一个不同厂商的 OV5640 AF 兼容模组测同一固件。若换上后 AF 正常 → 原模组问题；若都假对焦 → 驱动/固件层面问题。注意不同模组 VCM↔距离映射不同，不能跨模组比较 VCM 绝对值，要看图片清晰度。
5. **确认不是连续 AF**：正常使用**不要**启用连续 AF（`0x3022=0x04`），会持续发热。预览只构图，拍照前单次 AF（`0x3022=0x03`）。
6. **AF 超时后"永久跳过"**：超时后状态标志没清，后续 AF 全被跳过。见 af-focus.md「AF 超时状态损坏」。

> **不要用"离散 VCM 候选点扫描"替代 AF。** 用几个固定 VCM 点扫锐度选峰，只能覆盖候选点对应的几个距离，中间距离必然糊，且扫描慢（每点要 settle+采帧）。官方文档没有这种做法。正确方向是让 AF 本身工作（XCLK 24MHz + VCM seed），AF 能自适应连续距离且只要 ~5s。

### 症状 B：SCCB / I2C 通信 NACK

先读 `references/sccb-xclk-power-noise.md`。

1. **降 SCCB 时钟**：克隆模组 400kHz 不可靠（AF 固件 4077 字节批量写入 NACK），默认用 ~100kHz。
2. **检查上拉电阻**：SIOC/SIOD 是否外部上拉到 DOVDD。
3. **PCB 走线**：SCCB 是否离 XCLK/PCLK 太近。无示波器时用 SCCB 压力测试命令跑 50+ 次覆盖各种工作状态，要求零 NACK。

### 症状 C：模组发热 / 待机功耗高

先读 `references/sccb-xclk-power-noise.md`「电源管理」。

1. 确认不在使用时已休眠：检查 PWDN、XCLK、DVP、AF MCU 状态。
2. 暖待机（PWDN）超 30 秒应转硬休眠（`esp_camera_deinit`）。
3. 确认没有连续 AF 在跑。
4. 把 XCLK 当作排查变量：对比不同 XCLK 下温升、粉线和成像清晰度，但不要默认认定高 XCLK 一定是根因。

暖待机的“安全”状态不能只看 PWDN：至少要确认 PWDN 已拉高、DVP/DMA 已停、XCLK 已停止/拉低且软件跟踪值为 0、AF 任务已停。官方 DVP R2.13C 的 power down 顺序是先拉高 PWDN，再等待 0.1ms 后拉低 XCLK；唤醒时先加 XCLK，0.1ms 后再拉低 PWDN。

### 症状 D：画面粉色/紫色竖线 / 暗光噪点

先读 `references/sccb-xclk-power-noise.md`「粉线/噪点」。

粉线是**硬件/模组层面问题，不能靠后处理根治**。排查顺序：先看模组批次/质量和用户实测反馈 → 对比温度、XCLK、增益（`0x350A`/`0x350B`）和供电状态 → 再决定是降 XCLK、限制 gain ceiling，还是接受该模组在高 XCLK 下的效果。

### 症状 E：曝光 / 防抖问题

先读 `references/exposure-antishake.md`。

- 设了曝光上限但 AEC 仍超限 → AEC band 模式绕过，需同时限 band 数（`0x3A0D`/`0x3A0E`）。
- 防抖和亮度矛盾 → 增益驱动的自适应防抖（按 `0x350A`/`0x350B` 增益切换长短曝光上限，0-5 级）。

### 症状 F：拍照后 AF 马达归位声 / 镜头回弹

先读 `references/af-focus.md`。

1. **先判断响声发生时机**：
   - AF 刚开始、VCM 从 seed 跳到目标点时响 → 多半是正常的镜头移动或振铃，先查 seed 是否过远、`0x3602` slew mode、settle 时间。
   - AF 进行中反复响、反复回位 → 查命令是否被重复发起、`0x3022`/`0x3029` 是否在 release/start 之间来回切换。
   - JPEG 已经成功抓到、画面也清楚，随后才“咔哒”回位 → 优先怀疑 `release focus` 或下电/PWDN/AF MCU reset，而不是 VCM 距离不对。
2. **成功路径不要无条件 release**：如果照片已清楚且后续不再继续 AF，成功抓图后只清命令/ACK/状态，避免把 `0x3022=0x08` 当作默认收尾动作。
3. **失败/取消/卡死/硬休眠路径仍保留完整 stop/release**：这些路径需要确定性清理，别为了消音把异常状态留在板子里。
4. **不要把“拍照后回位声”直接等同于假对焦**：先看响声发生在 AF 前、AF 中还是成功抓图后，再决定查 seed、AF 状态还是 `release focus` 流程。

## reference 文件索引

| 文件 | 何时读 |
| --- | --- |
| `references/af-focus.md` | AF 固件加载、假对焦、VCM 种子法、near-retry 重载、ACK 容错、AF 超时 |
| `references/sccb-xclk-power-noise.md` | SCCB NACK、XCLK/发热/粉线、PWDN 暖待机/硬休眠、PCB 设计 |
| `references/exposure-antishake.md` | AEC 绕过曝光上限、增益驱动自适应防抖 0-5 级 |
| `references/registers.md` | AF/VCM/曝光寄存器速查 + 典型配置值（查数值时读） |
| `references/ov5640-dvp-r2.13c-map.md` | 需要官方 PDF 依据时先读；按症状定位到 `ov5640-dvp-r2.13c.pdf` 的特定章节 |
| `references/ov5640-dvp-r2.13c.pdf` | OV5640 DVP R2.13C 官方应用指南；只按 map 的章节路由读取 |

## 给出方案时的原则

- **这是排障咨询，不是代码任务。** 用户问的是"怎么回事、怎么修"，你要解释根因和方案。**不要用 Edit/Write 去改 firmware/src/main.cpp 或任何固件文件**——除非用户明确要求改代码。固件里通常已经有这些修复，用户需要的是理解，不是你重新实现一遍。
- **区分通用规律和样例数值。** 通用规律是：读 AF 状态、读 VCM、做 VCM sweep、看 SCCB NACK、验证电源和 XCLK。样例数值是：某个 AX5640 模组的 VCM=384/500/550/608、某块 PCB 的 400kHz SCCB 失败率、某个固件的超时。样例数值只能作为起点，不能当作标准答案。
- **本 workspace 的固件代码只对本 workspace 是最新事实来源。** 回答本项目问题时可先读 `firmware/src/main.cpp` 核对具体实现；回答通用 OV5640 问题时，不要把当前项目实现当作通用结论。
- **标注实测边界**：区分"实测验证过"和"推测/未测"。涉及具体 VCM 值、寄存器值、耗时，说明来自哪个模组、什么条件。
- **不要把克隆模组的容错当原厂 OV5640 的通用做法**：原厂芯片可能不需要这些容错，反过来克隆模组没有这些容错会踩坑。
- **官方文档是时序/寄存器依据，不是产品策略答案。** DVP R2.13C 说明 PWDN/XCLK 顺序、AF 命令/状态、release focus、gain/exposure/banding 计算；具体 XCLK 默认值、低光 gain ceiling、VCM seed/fallback、warm standby 超时仍必须按模组和产品实测决定。
- **配置项要查是否真正端到端生效。** App/串口/状态 JSON 里出现 `near_retry_vcm_code`、`camera_af_xclk_mhz`、`camera_xclk_mhz`、`anti_shake_level`、低光 gain ceiling 等字段，只能证明有 UI/配置链路；必须检查解析、旧值快照、change detection、保存、状态 JSON、日志和实际算法调用。只改某个字段却不触发保存，是配置持久化 bug。
- **区分 VCM seed 与 near-retry seed 语义。** 通用 AF 前 seed、near-retry 重载后 seed、fakeFocus fallback 是三个概念。不要因为字段名叫 `near_retry_vcm_code` 就把它复用成所有 AF 的起点，也不要在诊断里记录一个没有真实写入 VCM 的配置值。
- **warm resume 的 AF retained 状态要保守。** `0x3029=0x70`（IDLE）和 `0x10`（FOCUSED）是已知可用状态；`0xFF` 是 SCCB/供电未就绪，`0x7F`/`0x7E`/`0x00`/未知值不能当作“固件已保留且可直接用”。不要把“非 0xFF”当作 AF ready。
- **代码级方案只作为定位线索**：本项目函数名如 `sendOv5640AfCommandStart`、`runOv5640NearRetryAutofocus`、`runOv5640SingleAutofocusCycle`、`setOv5640ManualVcmPosition` 可用于定位实现，但跨项目应映射到等价的 AF command / VCM write / SCCB read-write 逻辑。
- **换模组是区分模组问题 vs 驱动问题的最有效实验。** 当 AF 假对焦反复出现，换一个不同厂商的 OV5640 AF 兼容模组测同一固件。结论看图片清晰度（不是 VCM 绝对值，因为不同模组 VCM↔距离映射不同）。但先排除 XCLK：FD5640 在非 24MHz 下假对焦，换模组前先确认 AF XCLK=24MHz。
- **不要用离散 VCM 扫描替代 AF。** 用固定 VCM 候选点扫锐度选峰，只能覆盖候选点对应的距离，中间距离糊，且慢。官方文档没有这种做法。正确方向是让 AF 工作（XCLK 24MHz + VCM seed）。如果 AF 确实不可救（已验证 XCLK/seed/窗口都无效），最后保底是 fakeFocus fallback（检测假对焦 VCM → 用标定值），但那是单点覆盖，应明确告知用户距离限制。
- **AFC edge window（0x6000-0x6014）host 不可控。** AF 固件内部自己维护这些寄存器，外部写入会被固件覆盖（实测：写入后 AF 运行，读回值已被改）。`0x3022=0x12` 重载区域反而让固件重新初始化窗口到默认值。不要把"AFC 窗口限制 AF 统计区域"当作 host 可用的杠杆（至少在当前 AF 固件版本上）。`0x5030-0x5034` 是画框显示寄存器，不是 AF 统计窗口，别用错。
