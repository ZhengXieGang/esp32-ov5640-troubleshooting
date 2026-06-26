# OV5640 DVP R2.13C 官方文档路由

本文件告诉使用本 skill 的 agent：遇到哪些问题时需要打开 `references/ov5640-dvp-r2.13c.pdf` 的哪些部分，而不是一次性读完整 PDF。

PDF 文件：`references/ov5640-dvp-r2.13c.pdf`

原始文档：OmniVision `OV5640 自动对焦摄像模组应用指南 (DVP 接口)`，版本 2.13，修改日期 Nov. 4th, 2011。该文档是寄存器和时序依据，不替代本项目的 AX5640/FD5640 实测结论。

## 使用方法

优先用 `pdftotext -layout` 抽取相关页段；如果环境没有 `pdftotext`，用 PDF 查看器或截图工具打开对应页码。

```bash
pdftotext -layout references/ov5640-dvp-r2.13c.pdf - | sed -n '<line_start>,<line_end>p'
```

页码以 PDF 文档页脚为准，`sed` 行号是当前 `pdftotext -layout` 输出中的近似位置，用于快速定位。

## 问题到章节映射

| 问题/关键词 | 先读 PDF 部分 | `pdftotext` 近似行号 | 应提取的官方事实 |
| --- | --- | --- | --- |
| SCCB/I2C 上拉、PWDN/RESETB 引脚电平、DVP 输出三态 | 2.2 主机接口 / 供电设计，文档页 6-7 | `175,235p` | SIO_C/SIO_D 需外接上拉，标准值 5.1k；RESETB 低有效且内置上拉；PWDN 高有效且内置下拉；PWDN 高时 HREF/VSYNC/DATA/PCLK 等输出三态；PWDN 和 XCLK 可用 2.8V 信号 |
| power up / power down / warm standby / inactive camera sleep guard / XCLK 不停导致发热 | 3.1 操作模式，文档页 10-11 | `300,410p` | power down 顺序：先拉高 PWDN，0.1ms 后拉低/停止 XCLK，PWDN 拉高后 XCLK 至少保持 0.1ms；唤醒顺序：先加 XCLK，0.1ms 后拉低 PWDN；硬断电先拉低 XCLK |
| `0x3008` software reset / software power down，DVP output enable | 4.1.1 初始设置，文档页 14-19 | `488,738p` | `0x3008=0x82` software reset，`0x3008=0x42` software power down，`0x3008=0x02` wake up；`0x3017/0x3018` 输出使能；`0x300e=0x58` DVP enable/MIPI power down |
| AF 命令、`0x3022`、`0x3023`、`0x3029`、warm resume retained 状态、release focus 异响 | 4.10 Auto Focus，文档页 42-44 | `1870,1970p` | `0x3022=0x03` 单点 AF，`0x06` pause/保持镜头，`0x08` release motor 回初始无穷远，`0x12` 重设对焦区域；`0x3023` 0/1 命令完成/运行中；`0x3029` 状态：`0x7F` firmware downloaded not run/error，`0x7E` startup，`0x70` idle，`0x00` focusing，`0x10` focused |
| AF 固件下载、MCU/AFC enable、是否需要多字节 I2C | 4.10.4 下载固件，文档页 43 | `1947,1952p` | 初始化完成后下载 AF 固件；建议 I2C 多字节写加速；下载后检查 `0x3000/0x3004` MCU bits 和 `0x3001/0x3005` AFC bits |
| 拍照前必须 AF 完成，成功后是否 pause/release | 4.10.5 / 4.10.6，文档页 43-44 | `1953,1966p` | 拍照前 AF 必须完成；`0x3029=0x10` 表示完成；`0x3022=0x06` pause 让镜头保持对焦；`0x3022=0x08` release 马达到初始无穷远 |
| 当前 gain、当前 shutter、AEC/AGC、曝光行单位 | 4.11.1 / 4.11.2，文档页 44 | `1970,1986p` | shutter 单位是 line period；最大快门与 `VTS(0x380e/0x380f)-4` 相关；shutter 寄存器 `0x3500/0x3501/0x3502` 是实际行数的 16 倍；gain 来自 `0x350a/0x350b` |
| AEC banding / 防抖曝光上限被绕过 / `0x3A0D` / `0x3A0E` | 4.11.3 / 4.11.4.6 / 附录 banding filter，文档页 44-46 和 57-59 | `1987,2068p` 和 `2887,2917p` | dummy exposure line 由 50/60Hz 寄存器控制；capture 曝光按 banding filter 取整；附录计算 `band_step60/50` 并写 `0x3a0d`/`0x3a0e` max band |
| 输入时钟不是 24MHz、banding 参数、XCLK 相关官方基准 | 4.8 去除灯光条纹 / 多个 mode 表 | `1858,1870p`、`488,491p`、`743,747p`、`1031,1035p` | 自动侦测功能参数与输入时钟相关，非 24MHz 需找 OmniVision FAE 取正确参数；官方参考配置大量以 24MHz input clock 为基准 |
| gain ceiling、低光粉线、暗光噪声配置 | 4.1.1 初始设置 / 附录初始化表 | `523,525p` 和 `2248,2250p` | `0x3a18/0x3a19` 是 AEC gain ceiling；官方样例出现 15.5x 或 7.75x，上限值是场景策略，不能当粉线保护默认值 |
| DVP 分辨率、PCLK divider、预览/拍照模式切换 | 4.1.2-4.1.7 / 4.11.4，文档页 19-46 | 按关键词 `DVPHO|DVPVO|PCLK|0x3824|0x4837` 搜索 | 官方配置表给不同分辨率、PCLK、DVP output size 和 capture flow；本项目低功耗/低热默认值仍以实测为准 |

## 推荐查找命令

```bash
pdftotext -layout references/ov5640-dvp-r2.13c.pdf - | rg -n -C 3 "PWDN|XCLK|Power Down|节电模式"
pdftotext -layout references/ov5640-dvp-r2.13c.pdf - | rg -n -C 3 "0x3022|0x3023|0x3029|S_FOCUSED|S_IDLE"
pdftotext -layout references/ov5640-dvp-r2.13c.pdf - | rg -n -C 3 "0x350a|0x350b|0x3500|0x3501|0x3502|Gain|Shutter"
pdftotext -layout references/ov5640-dvp-r2.13c.pdf - | rg -n -C 3 "0x3a0d|0x3a0e|band_step|max_band|banding"
pdftotext -layout references/ov5640-dvp-r2.13c.pdf - | rg -n -C 3 "0x3a18|0x3a19|gain ceiling"
pdftotext -layout references/ov5640-dvp-r2.13c.pdf - | rg -n -C 3 "0x3008|0x3017|0x3018|0x300e|DVP enable"
```

## 解释边界

- 官方文档给的是 OV5640 原厂流程和寄存器语义；AX5640/FD5640 等 clone 模组可能有 ACK 不清零、状态扩展、XCLK 敏感性差异。
- 引用官方 PDF 时，用它支持“这个寄存器/状态/时序的官方含义”；不要用它覆盖本项目实测的 clone 模组差异。
- 不要输出长段官方文档原文。只提炼必要事实，并说明来自 DVP R2.13C 的哪个章节。
