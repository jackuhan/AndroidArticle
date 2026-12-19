原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247489686&idx=1&sn=33e73630a4a5dffa26838d8d92e790ce&chksm=f47f2494c308ad826d696d79c45c3140a4cdcd6bd7f34e031ee8519ac09468f1fc173e39388a

# 高通8397量产架构实战22：座舱场景切换：Scene、Session与资源抢占恢复

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-11-13 20:27

![封面图](高通8397量产架构实战22：座舱场景切换：Scene、Session与资源抢占恢复_img_04.jpg)


![](高通8397量产架构实战22：座舱场景切换：Scene、Session与资源抢占恢复_img_01.jpg)

📖 约25分钟阅读 · Scene · Session · Resource · 场景切换

读完能得到：我的模块划分、接口约定、设计计算、故障路径与方案取舍。

会议开着，后排电影播着，车开始倒车。

我的第一个问题不是“再创建一个场景”，而是：原来的哪些东西必须保留，哪些可以暂停，谁来确认它们真的停了？

如果一条退出通知发出去，资源表就立即减掉一份占用，新的业务很可能已经开始，旧的设备却还没停。

第㉑篇把座舱SOA和Vehicle Service的接口、状态与结果拆开。这篇设计它们之间的运行协调：Scene表达业务意图，Session管理一次具体协作，Resource负责准入与占用核对，领域Owner继续管理真实设备。

**我的方案不让场景管理器接管每一帧，也不把TTL当成设备停止证据。**

![](高通8397量产架构实战22：座舱场景切换：Scene、Session与资源抢占恢复_img_02.png)

## 专栏目录与本篇位置

![](高通8397量产架构实战22：座舱场景切换：Scene、Session与资源抢占恢复_img_03.png)

沿用首篇总架构，只标记本篇关联范围。这是专栏范围索引，不是具体BSP部署图；业务模块是作者R1参考设计。

**✅ 稿件完成 · 📍 本文 · ⬜ 未开始。** 当前第22篇，完成不代表已群发。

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
| 11 | ✅ | Gunyah多VM与LXC设计 设计VM创建、分区、管理、容器部署与共享Buffer恢复。 |
| 12 | ✅ | Display多屏显示链路 串起合成、DPU、DP/DSI、跨VM显示与黑屏恢复。 |
| 13 | ✅ | Camera与ISP处理链路 拆解Sensor、SerDes、CSI、ISP、同步与首帧。 |
| 14 | ✅ | Audio与四音区 设计DSP Graph、通话、AEC/ECNR、路由与时钟。 |
| 15 | ✅ | Video与媒体会话 分配Codec、DRM、后排娱乐、会议与跨屏播放资源。 |
| 16 | ✅ | 多媒体并发与资源仲裁 统一Buffer生命周期、带宽、同步和过载降级。 |
| 17 | ✅ | 座舱模型部署与容量 规划ASR、TTS、VLM、LLM的权重、KV和运行内存。 |
| 18 | ✅ | NPU推理与运行时调度 拆解QNN、量化、模型并发、TTFT、吞吐与热限制。 |
| 19 | ✅ | AIOS与Agent Runtime 设计Context、Memory、任务编排和Tool执行。 |
| 20 | ✅ | Agent权限与端云协同 让Policy Gateway约束工具调用，设计弱网回退与隐私边界。 |
| 21 | ✅ | SOA与Vehicle Service 建立车辆能力接口、服务地图与跨域调用约定。 |
| 22 | 📍本文 | Scene、Session与Resource服务 协调场景切换、会话状态、资源抢占和释放。 |
| 23 | ⬜ | 整车网络与QoS 划分SOME/IP、DDS、Ethernet、CAN和VLAN的职责。 |
| 24 | ⬜ | Power与休眠唤醒 设计MCU、PMIC、Partial Wake、Deep Sleep与恢复。 |
| 25 | ⬜ | FOTA升级与失败回滚 组织分区依赖、A/B、模型升级和掉电恢复。 |
| 26 | ⬜ | 安全域、权限与故障隔离 分别梳理功能安全与信息安全的边界、机制和证据。 |
| 27 | ⬜ | 性能定位与热稳态 建立跨域Trace，定位CPU/GPU/NPU/DDR瓶颈及尾延迟。 |
| 28 | ⬜ | 故障注入与长时稳定性 验证服务、Guest、外设、网络和电源异常后的行为。 |
| 29 | ⬜ | 车型变体与8295迁移 管理高低配资源裁剪、共享基线和BSP/HAL迁移成本。 |
| 30 | ⬜ | R1全架构复盘与SOP交付 串回需求、设计、测试与交付资产，核查尚未关闭的问题。 |

## 01 Scene、Session、Resource，我给它们三种责任

Scene描述用户希望得到什么体验，以及允许牺牲什么。例如会议保留上行语音、后排娱乐允许降画质、倒车要求按产品定义优先获得关键显示链路。它是策略，不拥有Codec或Camera句柄。