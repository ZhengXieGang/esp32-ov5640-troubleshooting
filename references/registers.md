# 寄存器速查表

> 查具体地址时读本文件。寄存器地址和位域相对通用；VCM、XCLK、曝光、防抖等数值来自本项目 AX5640/FD5640 实机样例，只能作为标定起点，不能跨模组直接照搬。
>
> 官方依据先查 `ov5640-dvp-r2.13c-map.md`，再按索引打开同目录的 `ov5640-dvp-r2.13c.pdf`：3.1 描述 PWDN/XCLK power down/up 时序，4.10 描述 AF 命令和状态，4.11/附录描述曝光、增益和 banding filter 计算。

## AF 命令

| 地址 | 名称 | 说明 |
| --- | --- | --- |
| `0x3000` | MCU 控制 | `0x20` = 复位 AF MCU，`0x00` = 启动 AF MCU |
| `0x3022` | CMD_MAIN | 主命令：`0x03` = 单次 AF，`0x04` = 连续 AF，`0x06` = pause/保持镜头位置，`0x08` = release focus 回初始无穷远位置，`0x12` = 重设对焦区域，`0x00` = 命令完成 |
| `0x3023` | CMD_ACK | 命令确认，官方语义 `0x01` = 命令运行中，`0x00` = 命令完成 |
| `0x3024`–`0x3028` | PARA0–4 | 命令参数 |
| `0x3029` | FW_STATUS | `0x7F` = 固件已下载但未运行/错误，`0x7E` = STARTUP，`0x70` = IDLE，`0x00` = FOCUSING，`0x10` = FOCUSED，其他 = clone 未知状态 |

> warm resume / retained 判断只应把 `0x70` 和 `0x10` 视为已知可用。`0xFF` 是 SCCB/供电未就绪常见值；`0x7F`/`0x7E`/`0x00`/未知值都不能直接标记 AF ready。

## 电源 / XCLK / DVP

| 项 | 说明 |
| --- | --- |
| PWDN 引脚 | 高有效，进入 power down；官方要求 PWDN 拉高后 XCLK 至少保持 0.1ms，再停止 XCLK |
| XCLK 唤醒顺序 | 从 power down 唤醒时先加 XCLK，等待至少 0.1ms，再拉低 PWDN |
| DVP 输出 | PWDN 高电平时 HREF/VSYNC/DATA/PCLK 等输出为三态；主机侧仍需防漏电 |
| `0x3008[7]` | software reset |
| `0x3008[6]` | software power down；官方初始化表常见 `0x42` 进入 software power down，`0x02` wake up |
| `0x3017` / `0x3018` | DVP/同步/GPIO 输出使能，官方初始化表常见全使能 |
| `0x300E` | 接口控制，官方 DVP 初始化表常见 `0x58` 表示 MIPI power down、DVP enable |

> 代码里如果有 warm standby safe guard，要同时检查 PWDN、DVP/DMA、XCLK GPIO/LEDC 和软件跟踪值（如 `gCameraXclkHz`）。只 assert PWDN 但 XCLK 没停，仍有功耗/发热风险。

## VCM（音圈马达）

| 地址 | 位 | 说明 |
| --- | --- | --- |
| `0x3603` | [5:0] | VCM code[9:4]（高 6 位） |
| `0x3603` | [6] | 保留（写时保持原值 `& 0x40`） |
| `0x3602` | [7:4] | VCM code[3:0]（低 4 位） |
| `0x3602` | [3:0] | VCM slew mode（`0x09` = 多码快速步进，减少振铃） |

**VCM code 读取：** `((0x3603 & 0x3F) << 4) | ((0x3602 >> 4) & 0x0F)`

**VCM code 写入：**
- `0x3603 = (before & 0x40) | ((code >> 4) & 0x3F)`
- `0x3602 = ((code & 0x0F) << 4) | 0x09`
- 写后 `delay(settleMs)`，读回 readback 校验 `readback == code`。
- code 范围 0–1023，settle 限制 [20, 1200]ms。

> **注意：** `0x3022=0x08` 是显式 release focus 动作，可能让镜头回到 home/default 位并发出可听见的归位声。照片已经清楚时，不要默认把它当成必要收尾。

## VCM 经验值样例（AX5640 vcm_sweep 实测）

先做自己的 VCM sweep。下面数值只说明本项目这颗 AX5640 的距离-VCM 映射，不能代表所有 OV5640/兼容模组。

| 距离 | 正确对焦 VCM 值 |
| --- | --- |
| 15cm | ~608 |
| 25cm | ~500–650（真近距区间） |
| 30cm | ~400（曲线估计） |
| 35cm | ~384（center_lap 峰值，主用例） |
| 40cm | ~350（投影） |

| 本项目用途 | VCM 值 | 定位线索 |
| --- | --- | --- |
| AF 前种子（currentVcm<300 时） | 500 | `sendOv5640AfCommandStart` |
| near-retry 重载后种子 | 550 | `runOv5640NearRetryAutofocus` |
| **fakeFocus 直接 fallback**（主路径，阈值<250） | **384**（`kFallbackVcm`） | `runOv5640SingleAutofocusCycle` |
| **near-retry 兜底**（双保险，阈值<180） | 440 | `runOv5640NearRetryAutofocus` |

> **注意：** fakeFocus 主路径用 <250/384、near-retry 兜底用 <180/440 是本项目 AX5640 样例。通用原则是“阈值低于真实近距对焦区间，fallback 取主用距离 sweep 峰值”。

## 曝光 / 增益

| 地址 | 名称 | 说明 |
| --- | --- | --- |
| `0x3A02` / `0x3A03` | 50Hz 最大曝光行数 | 高/低字节 |
| `0x3A14` / `0x3A15` | 60Hz 最大曝光行数 | 高/低字节 |
| `0x3A0D` | 60Hz 最大 band 数 | 限制 AEC band 模式总曝光 |
| `0x3A0E` | 50Hz 最大 band 数 | 限制 AEC band 模式总曝光 |
| `0x3A18` / `0x3A19` | gain ceiling | 增益上限，高/低字节 |
| `0x350A` / `0x350B` | 当前增益 | 高/低字节（AEC 实际增益） |
| `0x3500` / `0x3501` / `0x3502` | 当前快门 | 实际曝光行数的 16 倍 |

## 防抖等级表示例（本项目 `shortCeilings[]` / `gainThresholds[]`）

| 等级 | 短曝光上限（raw） | 增益阈值 |
| --- | --- | --- |
| 0 | —（关） | — |
| 1 | `0x0320`（800, ~27ms） | `< 0x10`（1x） |
| 2 | `0x02C0`（704, ~23ms） | `< 0x18`（1.5x） |
| 3 | `0x0280`（640, ~21ms） | `< 0x20`（2x） |
| 4 | `0x0240`（576, ~19ms） | `< 0x28`（2.5x） |
| 5 | `0x0200`（512, ~17ms） | `< 0x30`（3x） |

## 典型配置值样例

| 参数 | 样例值 | 说明 |
| --- | --- | --- |
| 默认曝光上限 | `0x0320`（800 行） | ~27ms @ 10MHz XCLK |
| 防抖曝光上限（默认等级3） | `0x0280`（640 行） | ~21ms @ 10MHz XCLK |
| 文档增益上限 | `0x0060`（~6x） | 文档拍摄场景 |
| 暗光增益上限 | `0x0030`（~3x） | 暗光保守场景；不要无意和文档增益上限合并 |
| B50 max bands | `0x03` | 限制 50Hz band 模式总曝光 |
| B60 max bands | `0x04` | 限制 60Hz band 模式总曝光 |
| 本项目默认 XCLK | 10MHz | 电池设备里发热和噪点平衡优先 |
| 本项目默认 SCCB | ~100kHz | 第一版板上 400kHz 偶发 NACK |

## XCLK 频率影响

| XCLK | AF 正确性 | AF 速度 | 发热 | 噪点 |
| --- | --- | --- | --- | --- |
| 10MHz | 非官方 AF 常用基准，需实测 | 较慢 | 低 | 较好（默认推荐） |
| 12MHz | 非官方 AF 常用基准，需实测 | 中等 | 中等 | 中等 |
| 20MHz | FD5640 实测假对焦，AX5640 正常 | 快（本项目 AF focused ~2550ms） | 本项目某批模组明显发热 | 本项目某批模组粉线变差 |
| 24MHz | 官方参考设置大量假设 24MHz input；FD5640/AX5640 实测 AF 正常 | 快（本项目 AF focused ~2187-4600ms） | 可能更热 | 需实测 |

> XCLK 是排查变量，不是粉线/发热的唯一原因。本项目某批模组 20MHz 下热和粉线明显变差；其他模组可能可接受。默认值由同场景 A/B 测试的温升、粉线、功耗和清晰度决定。AF 阶段优先用 24MHz，拍照/预览阶段可恢复较低 XCLK。

## AF 固件加载耗时

| SCCB 时钟 | AF 固件加载耗时 | 稳定性 |
| --- | --- | --- |
| ~100kHz（本项目默认） | ~2030ms | 本项目稳定 |
| 400kHz | ~934ms | 本项目 clone 模组偶发 NACK |
