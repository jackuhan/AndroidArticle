原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247489105&idx=1&sn=fa04a562e759b9f8f9afb066aab32646&chksm=f47f2a53c308a345be1ad05414d6f315db3f97c5b9477ebdab26d808b179e6c43e9c3e4f2b4f

# 高通8397量产架构实战11：座舱Gunyah多VM与LXC设计：分区、管理和恢复

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-10-26 07:19

![封面图](高通8397量产架构实战11：座舱Gunyah多VM与LXC设计：分区、管理和恢复_img_04.jpg)


![](高通8397量产架构实战11：座舱Gunyah多VM与LXC设计：分区、管理和恢复_img_01.jpg)

📖 约25分钟阅读 · Gunyah · 多VM管理 · Linux PVM · LXC部署

读完能得到：一套从VM划分到容器部署、资源配置、启动顺序和故障恢复的完整设计。

乘客屏黑了，只重启Passenger GVM，中控、仪表和相机还能继续工作吗？

我会在8397架构里把这条恢复要求写清楚。两个系统共用同一个设备后端时，单独重启的风险就来自这条共同依赖；容器部署之后，同样要查它占着哪些设备。

**我的方案从VM、管理进程和设备的部署关系开始。** 这篇会讲Gunyah怎么创建Guest、VMM能否放进LXC，以及启动和故障时这些组件怎样配合。

我的选择是用Gunyah划分独立内核的VM，在Linux PVM中部署需要共享内核的LXC业务。接下来的重点，是把两层的资源和恢复关系设计清楚。

全文是R1参考设计，计算标注L0假设；具体8397 BSP支持的接口与设备组合需要核对目标板。文中的场景用于说明设计，不作为亲测记录。

![](高通8397量产架构实战11：座舱Gunyah多VM与LXC设计：分区、管理和恢复_img_02.png)

## 专栏路线｜30篇总目录，本文第⑪篇

![](高通8397量产架构实战11：座舱Gunyah多VM与LXC设计：分区、管理和恢复_img_03.png)

本篇展开Linux PVM内的LXC，以及它与Gunyah、其他VM的管理和共享关系。下面的新部署图给出具体层级。

**✅ 稿件完成 · 📍 本文 · ⬜ 未开始。** 本文为第⑪篇修订，当前专栏已写至第⑫篇，草稿完成不代表群发。

| 篇次 | 进度 | 文章主题与要解决的问题 |
| --- | --- | --- |
| 01 | ✅ | 专栏总纲与整车架构 从0设计8397参考座舱R1，明确系统边界与完整路线。 |
| 02 | ✅ | 12个高频场景与需求 把守卫、迎宾、倒车、多屏和Agent转成需求与并发约束。 |
| 03 | ✅ | 8屏、12路Camera与7B Agent资源计算 计算算力、Buffer、DDR带宽、内存与热需求。 |
| 04 | ✅ | 8397 SoC能力与芯片选型 比较8155、8295与8397，区分平台上限、Tier和Offering。 |
| 05 | ✅ | DDR、UFS、PMIC与具体配置 估算容量、持续带宽、存储寿命与供电时序。 |
| 06 | ✅ | 外围接口与整板BOM 设计显示、相机、Audio、网络连接与局部恢复。 |
| 07 | ✅ | 从上电到Driving Ready 安排Gunyah、Linux PVM、Android GVM启动依赖与设备归属。 |
| 08 | ✅ | Hypervisor资源分区 分配vCPU、Memory、IRQ、IOMMU；取舍直通与VirtIO。 |
| 09 | ✅ | Linux PVM服务设计 组织设备服务、systemd、跨VM调用、日志与服务恢复。 |
| 10 | ✅ | Android GVM与AAOS改造 设计VHAL、Display/Camera/Audio HAL与Host协作。 |
| 11 | 📍本文 | Gunyah多VM与LXC设计 设计VM部署、管理、资源分配、容器与共享Buffer恢复。 |
| 12 | ✅ | Display多屏显示链路 串起合成、DPU、DP/DSI、跨VM显示与黑屏恢复。 |
| 13 | ⬜ | Camera与ISP处理链路 拆解Sensor、SerDes、CSI、ISP、同步与首帧。 |
| 14 | ⬜ | Audio与四音区 设计DSP Graph、通话、AEC/ECNR、路由与时钟。 |
| 15 | ⬜ | Video与媒体会话 分配Codec、DRM、后排娱乐、会议与跨屏播放资源。 |
| 16 | ⬜ | 多媒体并发与资源仲裁 统一Buffer生命周期、带宽、同步和过载降级。 |
| 17 | ⬜ | 座舱模型部署与容量 规划ASR、TTS、VLM、LLM的权重、KV和运行内存。 |
| 18 | ⬜ | NPU推理与运行时调度 拆解QNN、量化、模型并发、TTFT、吞吐与热限制。 |
| 19 | ⬜ | AIOS与Agent Runtime 设计Context、Memory、任务编排和Tool执行。 |
| 20 | ⬜ | Agent权限与端云协同 让Policy Gateway约束工具调用，设计弱网回退与隐私边界。 |
| 21 | ⬜ | SOA与Vehicle Service 建立车辆能力接口、服务地图与跨域调用约定。 |
| 22 | ⬜ | Scene、Session与Resource服务 协调场景切换、会话状态、资源抢占和释放。 |
| 23 | ⬜ | 整车网络与QoS 划分SOME/IP、DDS、Ethernet、CAN和VLAN的职责。 |
| 24 | ⬜ | Power与休眠唤醒 设计MCU、PMIC、Partial Wake、Deep Sleep与恢复。 |
| 25 | ⬜ | FOTA升级与失败回滚 组织分区依赖、A/B、模型升级和掉电恢复。 |
| 26 | ⬜ | 安全域、权限与故障隔离 分别梳理功能安全与信息安全的边界、机制和证据。 |
| 27 | ⬜ | 性能定位与热稳态 建立跨域Trace，定位CPU/GPU/NPU/DDR瓶颈及尾延迟。 |
| 28 | ⬜ | 故障注入与长时稳定性 验证服务、Guest、外设、网络和电源异常后的行为。 |
| 29 | ⬜ | 车型变体与8295迁移 管理高低配资源裁剪、共享基线和BSP/HAL迁移成本。 |
| 30 | ⬜ | R1全架构复盘与SOP交付 串回需求、设计、测试与交付资产，核查尚未关闭的问题。 |

## 01｜我的部署方案：Linux PVM放基础服务，Android GVM放交互

我会先固定一个小规模的部署，再决定要不要增加VM。

这套R1设计有Linux PVM、Android IVI GVM，以及按车型配置启用的Passenger GVM。Linux PVM负责平台管理和需要被共享的设备服务；Android IVI GVM运行AAOS、座舱界面与常规应用；乘客域只有在需要独立内核、独立重启或独立系统版本时，才增加自己的Guest。