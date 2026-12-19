原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247489593&idx=1&sn=010e23a7c8368ca23ebb6eb22ef38ec5&chksm=f47f243bc308ad2ddf755d56c61b4b87e5f51c4c7031dea943b8a913e166e251611aab5821a9

# 高通8397量产架构实战19：座舱AIOS：Context、Memory与Agent任务执行

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-11-10 21:09

![封面图](高通8397量产架构实战19：座舱AIOS：Context、Memory与Agent任务执行_img_04.jpg)


![](高通8397量产架构实战19：座舱AIOS：Context、Memory与Agent任务执行_img_01.jpg)

📖 约25分钟阅读 · AIOS · Context · Memory · Agent Runtime

读完能得到：我的设计边界、模块关系、请求路径和异常恢复方法。

后排乘客说：“我有点冷，把我这边调暖一点，再继续刚才那首歌。”

模型把话听懂了，还生成了两次工具调用。接下来，真正的问题才开始。

“我这边”是哪一片空调区域？“刚才那首歌”属于谁的媒体会话？驾驶员正在通话，恢复音乐能不能抢掉他的音频？用户补了一句“算了”，已经送出的动作还要不要继续？

第⑰篇安排模型、权重和KV，第⑱篇把推理请求送到后端。这篇把这些能力接成一个能管理任务的Agent Runtime。

**我的方案不是让一个大模型接管整车，而是让它提出候选计划，由确定的程序管理身份、状态、执行和结果。** 模型可以换，任务不能因此失去主人。

这篇先把Runtime怎么搭起来说清楚。下一篇继续细化工具授权和端云协同。这里已经保留执行前的权限检查，不会为了章节分工把它暂时拿掉。

![](高通8397量产架构实战19：座舱AIOS：Context、Memory与Agent任务执行_img_02.png)

## 专栏目录与本篇位置

![](高通8397量产架构实战19：座舱AIOS：Context、Memory与Agent任务执行_img_03.png)

沿用首篇总架构，标记本篇关联范围。它是专栏范围索引，不是具体BSP部署图；本篇模块划分是作者参考设计。

**✅ 稿件完成 · 📍 本文 · ⬜ 未开始。** 当前第⑲篇，稿件完成不代表已群发。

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
| 19 | 📍本文 | AIOS与Agent Runtime 设计Context、Memory、任务编排和Tool执行。 |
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

## 01 我的AIOS，不替换Android，也不接管安全域

我先限定AIOS这个词。在这套方案里，它是座舱应用之上的智能任务运行环境，不是又写一个内核，更不是把Gunyah、Linux、Android Framework重新命名。