原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247489447&idx=2&sn=95dfa86aaa719674fec924228fc407eb&chksm=f47f2ba5c308a2b33f25295c9fe980354c4cc4b57bd978ee1a3b3c6f6776b7636f896ff195ad

# 高通8397量产架构实战13：Camera与ISP链路：接入、跨VM与倒车首帧

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-11-04 07:40

![封面图](高通8397量产架构实战13：Camera与ISP链路：接入、跨VM与倒车首帧_img_04.jpg)


![](高通8397量产架构实战13：Camera与ISP链路：接入、跨VM与倒车首帧_img_01.jpg)

📖 约30分钟阅读 · Sensor / SerDes · QCX · IFE / IPE · 倒车首帧

读完能得到：从相机接入到屏端呈现的设计方案，包含跨VM部署、多路同步、Buffer策略、资源计算与恢复步骤。

四路AVM已经出图，录像正在运行，AI又想订阅一份画面。这时挂入倒挡。

我最不愿意看到的结果，不是AI少处理一帧，而是它扣住一份Buffer，把倒车画面一起拖旧了。

所以，这一篇我先定一条原则，关键画面不等慢业务。共享采集可以，控制权、处理资源和帧的有效期必须分清。

第⑫篇从Buffer讲到了DPU和Panel。这篇往前接，拆Sensor、SerDes、CSI、QCX与ISP，再把倒车首帧接回显示链路。

![](高通8397量产架构实战13：Camera与ISP链路：接入、跨VM与倒车首帧_img_02.png)

## 专栏路线｜30篇总目录，本文第⑬篇

![](高通8397量产架构实战13：Camera与ISP链路：接入、跨VM与倒车首帧_img_03.png)

沿用原总架构，仅把本篇的Camera SerDes、ISP、Camera Fabric及共享访存范围标出来。它是功能索引，不是驱动部署或芯片规格图。

**✅ 稿件完成 · 📍 本文 · ⬜ 未开始。** 当前推进至第⑬篇，成稿不代表群发，后续标题随写作细化。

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
| 13 | 📍本文 | Camera与ISP处理链路 拆解Sensor、SerDes、CSI、ISP、同步与首帧。 |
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

## 01｜我先确认Camera占用的硬件，不从相机数量倒推能力

如果倒车画面、四路AVM、录像和舱内AI要同时运行，我会先列出它们各自需要的输入、处理和输出，再去匹配芯片资源。

原因很简单，一路Sensor可以派生多份输出，多个Sensor也可能共享一组接收链路。应用里开了几个camera ID，不能直接换算成用了几个ISP。