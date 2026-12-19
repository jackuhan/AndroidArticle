原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247488744&idx=1&sn=d021da75cf4434e24c3b89cb78ab1b1b&chksm=f47f28eac308a1fc7711183a71df9bc3d890be235f5adcf1dfa327beea8f63927738cfce343f

# 高通8397量产架构实战7：Driving Ready不是Android桌面，真正难的是PVM/GVM启动链

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-10-09 07:50

![封面图](高通8397量产架构实战7：Driving_Ready不是Android桌面，真正难的是PVM_GVM启动链_img_04.jpg)


![](高通8397量产架构实战7：Driving_Ready不是Android桌面，真正难的是PVM_GVM启动链_img_01.jpg)

📖 约18分钟阅读 · Driving Ready · Gunyah/PVM/GVM · 启动与恢复

读完你会知道：我怎样删除P0功能对Android桌面的错误依赖，怎样确定设备Owner、启动最长路径和Ready证据，以及Guest失败后为什么必须先Fence再Restart。

先给出我的判断：8397座舱启动真正难的，**不是Android/AAOS几秒亮桌面，而是Gunyah、Linux PVM、Android GVM尚未全部Ready时，Display、Camera和Audio由谁配置，关键功能怎样先到Driving Ready。** 如果Android桌面还没起来，倒车影像先由谁拉起，失败时谁恢复？

第⑥篇已经把硬件连接起来；第⑦篇开始决定谁先获得硬件、谁能宣布功能Ready、谁在失败后收回旧控制权。先看整套专栏走到哪里，再进入我的启动架构设计。

![](高通8397量产架构实战7：Driving_Ready不是Android桌面，真正难的是PVM_GVM启动链_img_02.png)

## 专栏路线｜30篇总目录，本文第⑦篇

第⑥篇把外围接口与整板连接画清楚了；**本文沿同一套R1架构进入系统底座**，设计Gunyah、Linux PVM和Android GVM的启动依赖、设备归属与故障恢复。下一篇再把vCPU、Memory、IRQ和IOMMU的分配展开。

![](高通8397量产架构实战7：Driving_Ready不是Android桌面，真正难的是PVM_GVM启动链_img_03.png)

沿用第①篇的整套参考架构，橙框标出本文涉及的Hypervisor、Linux PVM与Android GVM。这里只标文章范围，不把空间上下关系当成启动顺序；MCU唤醒、供电和关键功能的实际依赖将在正文的启动图里单独说明。

### 30篇内容与更新进度

按第①篇的八组专题继续展开，完整规划为**30篇**。目前稿件更新至第⑦篇。

**✅ 稿件完成 · 📍 本文 · ⬜ 未开始。** 完成状态只表示内容已成稿，不代表已经群发；第⑧—㉚篇列的是计划主题，正式标题随写作细化。

总纲①；场景②；选型与硬件③—⑥；系统底座⑦—⑪；多媒体⑫—⑯；AIOS与Agent⑰—⑳；SOA与网络㉑—㉓；Power/FOTA/安全㉔—㉖；性能与量产㉗—㉚。

| 篇次 | 进度 | 文章主题与要解决的问题 |
| --- | --- | --- |
| 01 | ✅ | 专栏总纲与整车架构 从0设计8397参考座舱R1，明确系统边界与完整路线。 |
| 02 | ✅ | 12个高频场景与需求 把守卫、迎宾、倒车、多屏和Agent转成需求与并发约束。 |
| 03 | ✅ | 8屏、12路Camera与7B Agent资源计算 计算算力、Buffer、DDR带宽、内存与热需求。 |
| 04 | ✅ | 8397 SoC能力与芯片选型 比较8155、8295与8397，区分平台上限、Tier和Offering。 |
| 05 | ✅ | DDR、UFS、PMIC与具体配置 估算容量、持续带宽、存储寿命与供电时序。 |
| 06 | ✅ | 外围接口与整板BOM 设计显示、相机、Audio、网络连接与局部恢复。 |
| 07 | ✅ 📍 | 从上电到Driving Ready 安排Gunyah、Linux PVM、Android GVM启动依赖与设备归属。 |
| 08 | ⬜ | Hypervisor资源分区 分配vCPU、Memory、IRQ、IOMMU；取舍直通与VirtIO。 |
| 09 | ⬜ | Linux PVM服务设计 组织设备服务、systemd、跨VM调用、日志与服务恢复。 |
| 10 | ⬜ | Android GVM与AAOS改造 设计VHAL、Display/Camera/Audio HAL与Host协作。 |
| 11 | ⬜ | LXC、共享Buffer与跨系统恢复 划分容器边界，管理共享内存、Fence与设备生命周期。 |
| 12 | ⬜ | Display多屏显示链路 串起合成、DPU、DP/DSI、跨VM显示与黑屏恢复。 |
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

## 进入第⑦篇｜启动设计先回答“谁能让车开起来”

第⑥篇把8屏、12路Camera、Audio与网络外围连成了一块参考整板。原理图评审结束时，我不会马上讨论开机动画，而会在电源树旁边补四列：谁拉起、谁确认、谁超时、失败后谁复位。否则每层都能证明自己活着，仪表、倒车影像和告警音却未必可用。