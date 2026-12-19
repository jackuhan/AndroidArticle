原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247488913&idx=1&sn=d957a3f60781fa03ff692a0dec90b0a2&chksm=f47f2993c308a0857908622c64151617d6686f9b85633727e72aa1ef413d3701f4909733099a

# 高通8397量产架构实战10：Android GVM与AAOS：VHAL、显示、相机、音频怎么接

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-10-21 07:55

![封面图](高通8397量产架构实战10：Android_GVM与AAOS：VHAL、显示、相机、音频怎么接_img_05.jpg)


![](高通8397量产架构实战10：Android_GVM与AAOS：VHAL、显示、相机、音频怎么接_img_01.jpg)

📖 约25分钟阅读 · HAL职责 · 车辆状态 · 多媒体会话 · 重连恢复

读完能得到：一套承接第⑧、⑨篇的Android接入方案，明确每条接口怎么实现、哪些能力不开放，以及出问题后谁负责恢复。

想象一次联调：Android里的车窗按钮能点，Camera预览能出，音乐也能播。然后重启Android。

页面回来后，车窗还显示重启前的位置；相机重新打开，旧回调却晚了一拍；音乐恢复了，后排用户的路由没有恢复。

如果只看「HAL接口有没有接通」，这几项都可能被算作完成。可真正暴露的问题，是接口背后的状态、资源和生命周期没有接好。

**我的判断：Android GVM的改造重点，不是给每个HAL加一个跨VM调用，而是让标准接口在共享硬件上仍然保持正确的行为。**

第⑧篇分清资源与权限，第⑨篇设计PVM服务。这一篇从Android往下看，我会保留什么、改造什么，怎样把VHAL、Display、Camera和Audio接进去。

本文沿用R1参考设计。目标Android版本、8397 BSP与平台能力仍需逐项确认。

![](高通8397量产架构实战10：Android_GVM与AAOS：VHAL、显示、相机、音频怎么接_img_02.png)

## 专栏路线｜30篇总目录，本文第⑩篇

![](高通8397量产架构实战10：Android_GVM与AAOS：VHAL、显示、相机、音频怎么接_img_03.png)

沿用前篇总架构的布局与内容，只把篇次和橙框定位移到Android GVM。它是系列范围图，不是芯片规格图；资源管理组件、设备Owner和Hypervisor仍按第⑧篇的职责分工理解。

**✅ 稿件完成 · 📍 本文 · ⬜ 未开始。** 当前推进至第⑩篇；成稿不代表已经群发。后续正式标题随写作细化。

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
| 10 | 📍本文 | Android GVM与AAOS改造 设计VHAL、Display/Camera/Audio HAL与Host协作。 |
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

## 01｜Android保留应用生态，设备所有权不要跟着搬进去

我会保留Android的应用、Framework和标准系统服务。需要改变的主要是HAL实现、平台适配和产品配置，不是把CarService、SurfaceFlinger、CameraService全部改写一遍。

这个选择有一个很实际的理由。第⑧篇已经把共享设备的权限、DMA和复位范围划好了，第⑨篇又拆出了PVM设备服务。如果到了Android这一侧，再让每个HAL自行复位整颗设备，前面两篇的隔离就白做了。

![](高通8397量产架构实战10：Android_GVM与AAOS：VHAL、显示、相机、音频怎么接_img_04.png)