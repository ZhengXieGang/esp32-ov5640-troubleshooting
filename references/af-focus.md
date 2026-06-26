# AF（自动对焦）排障

> 本文件是 `SKILL.md` 症状 A 的深度参考。本项目代码（`firmware/src/main.cpp`、`firmware/lib/esp32-camera/sensors/ov5640_af.c`）只是一个已验证实现样例；跨项目使用时，以目标模组的实测 VCM sweep、SCCB 日志和实际驱动代码为准。

经验模组：AX5640 500W-V11、FD5640。MC5640 未实测。

> **重要更新（2026-06 实测）：AF 假对焦的一个关键根因是 XCLK 频率。** AF 固件微码按 24MHz XCLK 编译，非 24MHz 下 AF 内部时序错乱导致假对焦，且不同模组敏感度差异大。详见下方「XCLK 与 AF 假对焦」章节。排查 AF 假对焦时，**先确认 AF 时 XCLK=24MHz**，再查 seed/fallback。

## 目录

1. [AF 固件加载基础](#af-固件加载基础)
2. [XCLK 与 AF 假对焦（关键根因）](#xclk-与-af-假对焦关键根因)
3. [假对焦（爬坡局部极小值陷阱）](#假对焦爬坡局部极小值陷阱)
4. [VCM 种子法（通用方法）](#vcm-种子法通用方法)
5. [near-retry 固件重载路径](#near-retry-固件重载路径)
6. [假对焦直接 fallback（阈值需标定）](#假对焦直接-fallback阈值需标定)
7. [AF 固件运行后 VCM 驱动模式问题（已知限制）](#af-固件运行后-vcm-驱动模式问题已知限制)
8. [克隆模组 ACK 不清零容错](#克隆模组-ack-不清零容错)
9. [warm resume / retained 状态判定](#warm-resume--retained-状态判定)
10. [release-focus 与拍照后归位声](#release-focus-与拍照后归位声)
11. [AF 超时后状态永久损坏](#af-超时后状态永久损坏)
12. [不要用离散 VCM 扫描替代 AF](#不要用离散-vcm-扫描替代-af)
13. [AFC edge window 不可 host 控制](#afc-edge-window-不可-host-控制)

---

## AF 固件加载基础

OV5640 AF 依赖约 4KB 级固件微码，通过 SCCB 加载到传感器内部 AF MCU。具体加载流程以目标驱动/数据手册为准；排障重点应放在是否加载成功、SCCB 是否 NACK、AF 状态是否进入 IDLE，而不是某个驱动的实现细节。

**加载流程（实测验证）：**

1. 写 `0x3000 = 0x20`：复位 AF MCU。
2. 逐字节写入 AF 固件微码（本项目样例约 4077 字节）。
3. 清命令/ACK/参数寄存器（`0x3022`–`0x3028`）。
4. 写 `0x3029 = 0x7F`：清固件状态。
5. 写 `0x3000 = 0x00`：启动 AF MCU。
6. 轮询 `0x3029` 等待 `0x70`（IDLE）。

**耗时（默认 SCCB ~100kHz）：** 约 2030–2043ms。400kHz 下约 934–947ms，但克隆模组 400kHz 会 NACK（见 `sccb-xclk-power-noise.md`）。稳定性优先，默认保持 100kHz。

**AF 命令寄存器：**

| 寄存器 | 地址 | 用途 |
| --- | --- | --- |
| CMD_MAIN | `0x3022` | 主命令（写入触发 AF 动作） |
| CMD_ACK | `0x3023` | 命令确认，`0x01`=待处理，`0x00`=已接受 |
| PARA0–4 | `0x3024`–`0x3028` | 命令参数 |
| FW_STATUS | `0x3029` | 固件状态 |

**常用命令：**

| 命令值 | 含义 |
| --- | --- |
| `0x01` → `0x08` | Release Focus（先写 0x01 再写 0x08） |
| `0x03` | 单次自动对焦（Single AF） |
| `0x04` | 连续自动对焦（Continuous AF） |
| `0x06` | 暂停对焦过程，让镜头保持在当前对焦位置 |
| `0x12` | 重设对焦区域 |

**固件状态值（DVP R2.13C 4.10.2）：**

| 值 | 含义 |
| --- | --- |
| `0x7F` | 固件已下载但未运行，或 MCU 关闭/固件错误；不能当作 ready |
| `0x7E` | STARTUP，固件初始化中 |
| `0x70` | IDLE，镜头在初始/无穷远位置；可视为 AF 固件保留成功 |
| `0x00` | FOCUSING，自动对焦中 |
| `0x10` | FOCUSED，对焦完成；可视为 AF 固件保留成功 |
| 其他值 | 克隆模组未知/扩展状态；代码里按 busy/unknown 处理，不能仅因“非 0xFF”就当作 ready |

> **重要：正常使用不要启用连续 AF。** 连续 AF 让镜头马达和 AF MCU 持续工作，导致发热和功耗。预览只构图，拍照前执行一次单次 AF。

---

## XCLK 与 AF 假对焦（关键根因）

**这是 2026-06 实测发现的最重要根因之一，排查 AF 假对焦时应优先检查。**

**现象：** AF 报 FOCUSED（`0x3029=0x10`），但 VCM 停在近端假峰（如 42/14/128/156），画面模糊。VCM seed 到 500 后 AF 仍往近端跑，无法纠正。

**根因：** OV5640 AF 固件微码（约 4KB）是 OmniVision 针对 **24MHz XCLK** 编译的。固件内部的所有时序计算（曝光行数、帧率、AF 爬坡采样间隔、VCM 步进时序）都基于 24MHz 时钟。当 XCLK 不是 24MHz 时，这些时序偏差（如 20MHz 偏差 ~17%），AF 爬坡的采样和判断逻辑错乱，导致停在错误位置假对焦。

**关键发现：不同模组对 XCLK 偏差的敏感度差异极大。**

| 模组 | AF XCLK=20MHz | AF XCLK=24MHz |
| --- | --- | --- |
| AX5640 500W-V11 | AF 正常（vcm=256，图片清晰） | AF 正常 |
| FD5640 | **稳定假对焦**（vcm=42/14/128/156，近端假峰，图片糊） | **AF 正常**（vcm=779/114，图片清晰） |

FD5640 对 XCLK 偏差敏感，AX5640 不敏感。这符合克隆模组时序裕量更窄的普遍规律。

**验证方法：**
1. 把 AF 时 XCLK 设成 24MHz（本项目通过 `CAM_CONFIG_XCLK <capture> 24` 或 app AF XCLK 设置）。
2. 同一场景、同一距离拍一张，看 AF 选的 VCM 和图片清晰度。
3. 对比非 24MHz 下的结果。如果 24MHz 下 AF 正常、非 24MHz 下假对焦 → 根因确认。

**修法：** AF 阶段临时把 XCLK 切到 24MHz（AF XCLK boost），AF 完成后恢复到 app 配置的捕获 XCLK（通常更低，如 12-16MHz，用于控制发热/噪点）。本项目实现：`captureStableJpegFrame` 里 AF 前 `applyCameraXclkMhz(afXclkMhz)`，AF 后 `applyCameraXclkMhz(restoreXclkMhz)`。

**注意：**
- AF XCLK 必须用 app 配置值（`gConfig.cameraAfXclkMhz`），不能写死常量，否则 app 设置不生效。
- 24MHz 下 AF 可能不报标准 `0x10` FOCUSED（FD5640 实测出现过 `0xb0`），但图片仍清晰——克隆模组 ACK/状态容错问题，不影响实际对焦。看图片清晰度为准，不要只看状态码。
- 24MHz AF 耗时约 4600ms（FD5640 实测），比 20MHz 略慢但可接受。

> **排查 AF 假对焦的优先顺序：先查 XCLK（是否 24MHz）→ 再查 seed → 再查 fallback。** XCLK 是最容易被忽略但影响最大的根因。

---

## 假对焦（爬坡局部极小值陷阱）

**这是 OV5640 AF 在兼容 AF 模组上很常见、很隐蔽的问题。**

**现象：** 30cm 以上距离（中远距）拍照时，AF 报告对焦成功（`0x3029 = 0x10` FOCUSED），但画面模糊。15cm 近距离可正常对焦。

**根因：** OV5640 单次 AF 是基于对比度（contrast）的爬坡法（hill-climb），关键特性：

1. **爬坡起点是当前 VCM 位置**，不是从无穷远扫描。
2. 爬坡只向一个方向搜索，找到对比度极大值就停。
3. 当前 VCM 在近端（小值）时，爬坡在近端找到小峰值就报告 FOCUSED——局部极小值（假对焦）。

**VCM 为何在近端：** 相机断电/PWDN 后 VCM 回默认位置（接近近端，实测约 0–42）；上次对焦失败后 VCM 停在近端；release-focus 会重置 VCM。下次单次 AF 从近端起步，在近端找到局部峰值就报成功，镜头根本没走到中远距。

**判断方法：不要只看 `FOCUSED` 状态，要把 VCM 和距离联系起来。**

1. 拍摄多个已知距离（例如 15cm、25cm、35cm）的同一高对比度文字目标。
2. 记录每次 AF 结束后的 `0x3029`、`0x3023` 和 VCM（`0x3603`/`0x3602`）。
3. 做手动 VCM sweep，找出每个距离的清晰峰值。
4. 若 AF 报 `FOCUSED`，但 VCM 落在与目标距离明显不符的端点或局部峰值，就按假对焦处理。

**本项目 AX5640 样例（不是通用定值）：**
- 35cm 正确对焦 VCM 值约 384（center_lap 峰值）。
- 假对焦时 VCM 停在 42 左右，`0x3029` 却报 `0x10` FOCUSED。
- 15cm 能对焦是因为正确焦点 VCM 约 608，从近端起步的爬坡能到达（近距峰值就在近端附近）。

---

## VCM 种子法（通用方法）

**核心思路：发起单次 AF 命令前，手动把 VCM 设到中远距起始位置，让爬坡从中远距开始搜索。**

**VCM 寄存器格式（datasheet table 3-2 / 7-6）：**

```
0x3603[5:0] = code[9:4]   （高 6 位）
0x3603[6]   = 保留（写时保持原值 & 0x40）
0x3602[7:4] = code[3:0]   （低 4 位）
0x3602[3:0] = slew mode   （0x09 = 多码快速步进，减少镜头振铃）
```

VCM code 范围 0–1023。下面是本项目 AX5640 模组的 vcm_sweep 样例值；不同传感器批次、镜头、供电和模组驱动器会改变映射，必须自行标定。

| 距离 | 正确对焦 VCM 值（AX5640 实测） | 说明 |
| --- | --- | --- |
| 15cm | ~608 | 真近距对焦区间，<250 的都不会落这 |
| 25cm | ~500–650 区间 | 真近距对焦，fakeFocus 阈值 <250 安全低于此 |
| 30cm | ~400（曲线估计） | |
| 35cm | **~384**（center_lap 峰值 1099） | **主用例，fakeFocus fallback 目标值** |
| 40cm | ~350（投影） | |

> **不要跨模组照搬：** 早期同项目文档曾记录 15cm~270、35cm~440，后续实测同类模组又变为 15cm~608、35cm~384。VCM 数值对镜头/模组差异很敏感，先 sweep 再定阈值。

**通用实现要点：**

1. 在 release-focus **之后**、AF 命令**之前**插入种子逻辑。
   - 必须 release 之后：release 会重置 VCM，先种子会被覆盖。
   - 必须 AF 命令之前：爬坡需从种子位置开始。
2. 读当前 VCM；若它落在已标定的“错误端点区间”，手动写到一个中间/目标距离的 seed。
3. 等 120ms 让镜头物理到位，再发起 AF 命令。

本项目 AX5640 样例：`sendOv5640AfCommandStart` 在当前 VCM <300 时 seed 到 500，等待 120ms。

```c
// release-focus 完成后，AF 命令发起前
if (command == AF_TRIG_SINGLE_AUTO_FOCUS) {
    uint16_t currentVcm = readOv5640VcmPosition(sensor);
    if (currentVcm != UINT16_MAX && currentVcm < 300) {
        setOv5640ManualVcmPosition(sensor, 500, 120, "af-far-seed");
    }
}
// 然后写 0x3023=0x01, 0x3022=0x03 触发单次 AF
```

**如何选 seed：** seed 应落在目标工作距离的中间区间，而不是极近或极远端。以本项目 AX5640 为例，500 能覆盖 10–40cm 常用文档拍摄范围；但在另一颗镜头上，500 可能并不是合理起点。选择前先用手动 VCM sweep 找 15cm、25cm、35cm 的清晰峰值。

**配置语义不要混用：**

- 通用 AF 前 seed：每次发 `0x3022=0x03` 前用于避免从近端假峰起步，应有清楚的 `af_seed_vcm_code` 或等价语义。
- near-retry 重载后 seed：只属于“AF 搜索过但失败 → 重载 AF 固件 → 再试”的路径。
- fakeFocus fallback：AF 已报 FOCUSED 但 VCM 落在假峰后，直接写到主用距离标定值。

如果固件把 `near_retry_vcm_code` 当成通用 AF seed 使用，或在 near-retry 诊断里记录 `0`/默认值但实际 seed 来自另一个字段，要按配置语义 bug 处理。审查时看 `setOv5640ManualVcmPosition` 或等价 VCM 写函数的真实调用点，不要只看字段名。

**VCM 读写函数（`setOv5640ManualVcmPosition` / `readOv5640VcmPosition`）：**

- 读：`((0x3603 & 0x3F) << 4) | ((0x3602 >> 4) & 0x0F)`
- 写：`0x3603 = (before & 0x40) | ((code >> 4) & 0x3F)`，`0x3602 = ((code & 0x0F) << 4) | 0x09`
- 写后 `delay(settleMs)`，读回 readback 校验 `readback == code`。

> **setOv5640ManualVcmPosition 的 settle 限制：** `constrain(settleMs, 20, 1200)`，不在 [20, 1200] 内会被夹紧。

---

## near-retry 固件重载路径

种子法不能 100% 消除假对焦。当首次单次 AF 失败（AF 真的搜索过但没到 FOCUSED），可进入 near-retry 路径。本项目对应函数名是 `runOv5640NearRetryAutofocus`，只作为定位线索。

**为什么不是简单重新 seed：** OV5640 爬坡从给定起点是确定性的，直接重新 seed 同一场景往往收敛回同一局部极小值。旧固件曾试过固定 far seed=840，但有两个问题：(1) 绕过 AF MCU 的镜头控制器，固件内部"当前位置"状态与物理镜头不一致，后续爬坡仍可能出错；(2) 840 假设失败总是"卡在近端"，中距失败拿到同样的近种子仍卡住。

**robust 方案：重载 AF 固件 + 重新 seed + 再发单次 AF。** 重载把镜头停到已知复位位置并清除 MCU 位置跟踪，下次爬坡从干净的无穷远偏置起步，而不是上次拍照的残留位置。

**流程：**

1. `stopOv5640Autofocus` 停当前 AF，让重载路径看到静止的 MCU。
2. `reloadOv5640AutofocusFirmware`：重载固件微码（~2s）。
3. 重载后重新 seed 到已标定的中间/目标距离区间，再等待镜头 settle。本项目 AX5640 样例是 seed=550 + 200ms settle。
4. 再发 `AF_TRIG_SINGLE_AUTO_FOCUS`，用剩余预算等待 focused。

```c
stopOv5640Autofocus(sensor, "near-retry-stop");
reloadOv5640AutofocusFirmware(sensor, context);
setOv5640ManualVcmPosition(sensor, 550, 200, "near-retry-far-seed");
sendOv5640AfCommandStart(sensor, AF_TRIG_SINGLE_AUTO_FOCUS, context);
waitOv5640SingleAutofocusFocused(sensor, remainingTimeoutMs, context);
```

**预算管理（重要）：** near-retry 用 `retryDeadlineMs = millis() + timeoutMs` 一次性快照截止时间。固件重载（blob 上传 + boot）+ 新单次 AF 等待可能合计超过单周期 timeout，最后一次尝试会把总 AF 时间推过笔的 300s 上限。剩余预算 = `max(1000, deadline - now)`，至少留 1s 才有意义。

**near-retry 只在 AF 真的搜索过（`sawActivity`）但失败时进入。** 命令根本没被接受的情况通常应先排 SCCB/ACK/固件加载，不要盲目套 VCM seed。

**配置链路审查：** 如果 App、串口或 JSON 里有 `near_retry_vcm_code` / `manual_vcm` 之类配置，必须确认它真的被对应 AF 路径使用。检查点包括：配置解析、持久化、传入 `setOv5640ManualVcmPosition` 或等价 VCM 写函数、日志里打印的是“实际使用值”而不是“配置值”。否则它只是 UI/状态字段，不能当作对焦算法已经可调。

特别注意 `near_retry_vcm_code` 的命名边界：它应该只描述 near-retry 重载后的 seed。如果想调普通单次 AF 的起点，应单独建 `af_seed_vcm_code` 或等价字段，并在普通 AF start 路径中使用。

---

## 假对焦直接 fallback（阈值需标定）

near-retry 完整路径（重载 + seed + 重 AF）可能很慢。若已经确认是假对焦（AF 报 FOCUSED 但 VCM 落在错误区间），直接 fallback 到标定好的手动 VCM 通常比再跑一次 AF 更可靠。

**本项目 AX5640 样例：固件里有两套独立 fallback，阈值和值不同，不要混淆：**

| 路径 | 触发条件 | 阈值 | fallback VCM | 定位线索 |
| --- | --- | --- | --- | --- |
| **fakeFocus 直接 fallback**（主路径） | AF 报 FOCUSED 但 VCM 卡近端 | **< 250** | **384**（`kFallbackVcm`） | `runOv5640SingleAutofocusCycle` |
| **near-retry 兜底**（双保险） | near-retry 后仍卡近端 | **< 180** | **440** | `runOv5640NearRetryAutofocus` |

### fakeFocus 直接 fallback（主路径）

**检测条件（全部满足）：**
- `ok`（AF 命令成功）
- `allowFirmwareReloadRetry`
- `gLastAfDiagnostics.fwAfter == FW_STATUS_S_FOCUSED`（固件报对焦完成）
- `vcmAfterFocus != UINT16_MAX`
- **`vcmAfterFocus < 250`**

**阈值怎么定：** 阈值必须低于该模组真实近距对焦区间，否则会把清晰近距误判成假对焦。本项目 AX5640 曾从 <180 调到 <250，因为 180–250 也会出现假对焦，而真实 15–25cm 对焦在 500–650。这个逻辑可复用，数值不能直接复用。

**fallback 动作：**
1. `stopOv5640Autofocus`。
2. `holdOv5640AfMcuReset`：保持 AF MCU 复位（`0x3000=0x20`），让固件不干扰 VCM 寄存器写入。
3. `setOv5640ManualVcmPosition(sensor, kFallbackVcm=384, 200, "fake-focus-fallback-vcm")`。
4. `gOv5640AfFallbackApplied = true`，`ok = true`。

**fallback 值怎么定：** fallback 应该取目标产品最常见拍摄距离的 VCM sweep 峰值。以本 AX5640 样例，35cm 文档拍摄最佳 VCM=384；旧值 440 明显偏离峰值。另一个项目若主场景是 20cm 或镜头不同，应重新标定。

> **这是 skill 文档初版踩过的坑：** 早期把某次代码里的阈值和值写得像通用答案，后来同项目实测又改了标定。今后回答必须先讲“如何标定和判断”，再给本项目数值作为样例。

**耗时：** 直接 fallback 约 0.2s（vs near-retry 8s）。也省了不必要的 sensor + AF-MCU 功耗。

### near-retry 兜底（双保险）

即使走了 near-retry（AF 没到 FOCUSED 的情况），retry 后若仍 `finalVcm < 180`（比主路径的 250 更严格，因为 near-retry 已经尝试过重载仍未解决），也 fallback 到手动 440 + hold reset。本项目在 `runOv5640NearRetryAutofocus` 里实现。

> near-retry 兜底用更严的 <180 阈值和不同的 440 值，是有意的：near-retry 路径已经是"重载后再试"的第二次机会，能走到这步兜底说明问题很顽固，用 440（偏中远距）作为保底。主路径 fakeFocus 用 384（35cm 实测峰值）追求主用例最优。

---

## AF 固件运行后 VCM 驱动模式问题（已知限制）

**未完全解决，记录为已知限制。**

**现象：** AF 固件运行后，直接写 VCM 寄存器（`0x3603`/`0x3602`），SCCB 读回值正确（readback 匹配），但镜头不一定物理移动。导致 fallback 路径拍出的 JPEG 比手动 VCM 路径小约 20%。

**根因：** AF 固件运行后 `0x3603` 的 bit 6（`0x40`）可能被设置（固件接管 VCM 控制模式）。此模式下直接写 VCM code 被接受但可能不生效——固件继续用自己的算法控制 VCM。

**部分缓解：** 写 VCM 前先 `holdOv5640AfMcuReset`（`0x3000=0x20`），固件不干扰 VCM 写入。写完可保持复位（不再需要 AF）或释放复位。

```c
void holdAfMcuReset(sensor_t *sensor) {
    clearAfCommandState(sensor);
    writeReg(sensor, 0x3029, 0x7F);   // 清固件状态
    writeReg(sensor, 0x3000, 0x20);   // 复位 AF MCU
}
// 然后写 VCM 寄存器
```

**实测：** `holdAfMcuReset` + 直接写 VCM 比不 hold 效果好，但 fallback 路径 JPEG 仍偏小。当前接受为可用限制，因 VCM 种子法让 fallback 极少被触发。

**保留 `0x3603` bit 6：** 写 VCM 时 `(reg3603Before & 0x40) | ((code >> 4) & 0x3F)`，保留原 bit 6，只覆盖低 6 位 code。

---

## 克隆模组 ACK 不清零容错

**现象：** AX5640 发 AF 命令后，`0x3023`（CMD_ACK）有时不清零，或清零时机与官方时序不一致。严格等 ACK 清零才认为命令被接受，会导致不必要超时。

**方案：** 不要只依赖 ACK 清零。任一条件视为"命令已被接受"：

1. `ACK == 0x00`（ACK 清零）。
2. `FW_STATUS` 进 BUSY（非 IDLE、非 FOCUSED）。
3. `FW_STATUS` 从非 FOCUSED 变为 FOCUSED（直接跳到完成）。

```c
bool commandAccepted =
    acceptedByStatus ||                          // 状态进入 busy 或跳 focused
    ackCleared ||                                // ACK 清零
    (fwAfter == FOCUSED && statusBefore != FOCUSED) ||  // 直接跳 focused
    isOv5640AutofocusBusy(fwAfter);              // busy
```

**release-focus 也要容错：** 不要每次 AF 前无条件发 release（`0x3022=0x08`）。只在检测到以下状态才 release：
- `FW_STATUS == FOCUSED`
- AF 处于 BUSY
- `CMD_MAIN` 残留 pause/release 命令
- `ACK` 非零且状态非 IDLE

空闲状态下无条件发 release 会让克隆模组白等 ACK 超时。

---

## warm resume / retained 状态判定

PWDN 暖待机恢复后，固件可能真的保留，也可能因为 SCCB 尚未稳定、AF MCU 处在 startup/busy/错误状态而读到误导值。代码里不能把“能读到某个非 `0xFF` 状态”直接等价为 AF ready。

**保守判定：**

- `0x70`（IDLE）和 `0x10`（FOCUSED）：已知可用，可以认为 AF 固件保留成功。
- `0xFF`：优先按 SCCB/供电/XCLK 尚未就绪处理，先短延迟重试；连续失败再重载。
- `0x7F`：固件已下载但未运行或错误，不应标记 ready。
- `0x7E`：startup，继续等待或重载，不能立即发 AF。
- `0x00` 或其他未知值：按 busy/unknown 处理；如果超过短窗口仍不回到 `0x70`/`0x10`，清状态或重载 AF 固件。

**代码审查信号：** 函数名里有 `retained` / `looksRetained` / `warmResume` 时，重点查它是否只把 `0x70`/`0x10` 当作保留成功，以及是否在成功前确认 XCLK 已恢复、PWDN 已释放、SCCB 读数不是瞬态值。若逻辑是“`status != 0xFF` 即 retained”，这是状态恢复遗漏，会让后续 AF 跳过固件重载或在 busy/unknown 状态下发命令。

---

## release-focus 与拍照后归位声

**先按响声发生时机分流，不要直接把“咔哒一声”归因成 VCM 距离错了。**

### 1) AF 刚开始就响

这通常是 seed 跳变、镜头从默认位移动到起始位，或 slew mode / settle 时间过激进导致的振铃。先看：

- 当前 VCM 是否从近端直接跳到 seed。
- `0x3602` 的 slew mode 是否合理。
- seed 是否离真实工作距离太远。

### 2) AF 进行中反复响

这更像命令循环、状态抖动或 release/start 互相打架，而不是“最终焦点不对”。

优先看：

- `0x3022` 是否被重复写入。
- `0x3029` 是否在 IDLE / BUSY / FOCUSED 之间来回跳。
- `0x3023` ACK 是否按预期清零。

### 3) JPEG 已经成功、画面也清楚，随后才响

这时优先怀疑：

- `0x3022=0x08` release focus 被无条件执行。
- 相机成功后立即 PWDN / deinit / AF MCU reset，导致镜头回到 home/default 位。

**这类声音通常不是“VCM 距离不对”。** 如果照片已经清楚，说明拍照时的焦点大概率是对的，响声只是流程收尾把镜头放回去了。

**成功路径建议：**

- 成功抓到 JPEG 后，如果后续不再需要保持对焦状态，就只清命令/ACK/状态。
- 不要为了“保险”在成功路径里再补一次 release focus。
- 失败、取消、卡死、硬休眠路径仍保留完整 stop/release，用于确定性收尾。

**本项目样例：** 成功抓帧后改用 no-release disarm，避免在 `capture-frame-grabbed` 这类成功路径上发送 `0x3022=0x08`；失败/硬睡眠路径仍保留完整 stop/release。跨项目时看的是原则，不是这个函数名。

---

## AF 超时后状态永久损坏

**现象：** AF 任务超时后，`gOv5640AfTaskRunning` 等状态标志没清除，导致后续所有 AF 操作被跳过（"AF 永久跳过" bug）。

**方案：** `forceCameraHardwareSleep` 的超时分支必须清理 AF 任务状态：

1. `vTaskDelete` 残留的 AF 任务（兜底，不作为常规手段）。
2. 清除三个状态标志：`gOv5640AfTaskRunning`、`gOv5640AfReady`、`gOv5640AfTaskAbortRequested`。

> 反复出现 `deferred AF task timed out` 日志说明 AF 真的卡死，要单独排查根因，不要用 `vTaskDelete` 掩盖。

---

## 不要用离散 VCM 扫描替代 AF

**这是 2026-06 排障中走过的弯路，记录在此避免重蹈覆辙。**

当 AF 假对焦难以纠正时，一个诱人的错误方案是：绕过 AF，用几个固定 VCM 候选点逐个拍图测锐度，选锐度最高的作为对焦点。

**为什么这是错误方案：**

1. **离散点无法覆盖连续距离。** 候选集如 {250,350,450} 只对 20cm/15cm/10cm 清晰，拍 12cm（真焦点 ~400）或 18cm（真焦点 ~300）时，选最近的候选点仍离焦。用户反馈"只有特定距离清晰"。
2. **慢。** 每个候选点要 VCM settle + 丢弃帧 + 采样帧，3 点 ~10s，4-5 点 13-20s。而 AF 本身只要 ~5s。
3. **scan 循环锐度测量不可靠。** 连续 VCM 步进后 AEC 没收敛就采样，锐度系统性偏低（实测同 VCM scan=249 vs 手动=320，差 70 分），导致选峰不准。加 discard 帧无效（AEC 需要主动重设 ceiling 触发收敛，不是多丢几帧）。
4. **官方文档没有这种做法。** OmniVision AF 应用笔记的方案是让 AF 正常工作（必要时配合曝光/闪光灯），不是绕过 AF。

**正确方向：** 让 AF 本身工作——XCLK 24MHz + VCM seed。AF 能自适应连续距离、只要 ~5s、且准。只有在 AF 确实不可救（已验证 XCLK/seed/窗口都无效）时，才用 fakeFocus fallback 保底，且要明确告知用户那是单点覆盖、有距离限制。

---

## AFC edge window 不可 host 控制

**2026-06 实测发现：AF 固件内部自己维护 AFC edge window 寄存器（`0x6000-0x6014`），host 写入会被覆盖。**

**背景：** datasheet table 7-30 定义了 AFC edge windows（5 个可编程窗口，`0x6000-0x6014`），控制 AF hill-climb 在哪收集对比度统计。理论上把窗口设到中心主体区域、忽略亮背景，能让 AF 不被背景带偏。

**实测结果：**
- host 写入 `0x6000-0x6004`（window0 坐标）后，发 `0x3022=0x12` 重载区域。
- AF 运行后读回 `0x6000-0x6004`，值已被固件改回它自己的默认值（如 `[0x40,0x2c,0x5e,0x77]`），不是 host 写入的值。
- `0x3022=0x12` 重载反而让固件重新初始化窗口到默认值。

**结论：** AFC edge window 不是 host 可控的杠杆（至少在当前 AF 固件版本 + 这些克隆模组上）。不要尝试通过写 `0x6000-0x6014` 来约束 AF 统计区域。

**另一个坑：`0x5030-0x5034` 是画框显示寄存器，不是 AF 统计窗口。** datasheet 里 `0x5030` 系列是 "Draw Window" 控制（在画面上画框给用户看），不影响 AF hill-climb 的锐度测量。不要把 `0x5030` 当 AF 窗口用。

---

## 参考

- 本项目 AF 驱动：`firmware/lib/esp32-camera/sensors/ov5640_af.c`
- 本项目 AF 固件微码：`firmware/lib/esp32-camera/sensors/private_include/ov5640_af_firmware.h`
- 本项目 AF 调用层：`firmware/src/main.cpp`（函数名：`sendOv5640AfCommandStart`、`runOv5640NearRetryAutofocus`、`runOv5640SingleAutofocusCycle`、`setOv5640ManualVcmPosition`）
- Espressif `esp32-camera` OV5640 驱动：<https://github.com/espressif/esp32-camera/blob/master/sensors/ov5640.c>
- OmniVision OV5640 AF 应用笔记：先读 `references/ov5640-dvp-r2.13c-map.md`，再打开 skill 内置 `references/ov5640-dvp-r2.13c.pdf` 的 4.10 AF 章节；本 workspace `references/mc5640/4参考资料/` 下另有 MIPI R2.15 副本
