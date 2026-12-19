原文地址：https://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247486622&idx=1&sn=27a3f76ff1508771f5686cefbb03be2d&chksm=f50ece0dbd9e906c22eeb6151c5edb72ef2a6d9f52cc964e039629b079c001adad958ddee7fe

# 座舱Camera深度拆解6：QCX架构，高通Camera子系统全解

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-06-22 20:26

![封面图](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_12.jpg)


> 📷 系列导航 ｜ 本文是「座舱Camera深度拆解」系列第6篇/共10篇

> 🎯 前五篇从 sensor、MIPI、ISP 管线一路拆到 3A 算法。这一篇往上走一层，看高通座舱芯片怎么用一套框架，把这些硬件编排成几十种拍摄拓扑。

---

高通座舱芯片这几代的相机子系统悄悄换了底座。从早年的 AIS（Automotive Imaging System）迁到了 QCX（Qualcomm Camera Experience）。

换的不是名字，是整套编程模型。AIS 是「硬件直通」的管线，一路相机配一条写死的 ISP 通路，简单、延迟稳，适合早期那种几路录像的场景。QCX 把管线变成了一张可编程的图，同一套硬件能拼出几十种拍摄拓扑。

在高通座舱平台上做相机，QCX 的架构吃透到什么程度，直接决定你能不能把多路并发、Zero-Shutter-Lag、多帧 HDR 这些复杂场景调顺。

## 先理清，相机数据怎么进 SoC

往下拆 QCX 之前，先把相机怎么接进 SoC 理清楚，车载这块常见两条路。

一条是 sensor 出来先过一颗外部 ISP 芯片，把成像处理掉，再经 MIPI 把处理过的图像送进 SoC。这条路在多摄、长线缆、强 HDR sensor 的场景里常见，外部 ISP 先把脏活干了，给 SoC 的是已经处理过的图像。另一条更直接，sensor 的 RAW 经 MIPI 直进 SoC，成像全程交给 SoC 内部 ISP。

要紧的是，不管走哪条，数据进了 SoC 就得走 CSIPHY/CSID 接入、进 SoC 相机子系统，由 QCX 这套框架统一编排。这一篇拆的 QCX，正是这两条路在 SoC 侧的共同归宿。

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_01.png)

再往物理层看一眼。车上这些摄像头离域控往往一两米甚至更远，MIPI 这种短距并行信号扛不住这个距离。所以实车里 sensor 出来先过一颗序列器，GMSL2 或者 FPD-Link III，把图像数据、控制信令和供电（POC）全压到一根同轴电缆上做长距传输，到域控这侧再用解串器还原成 MIPI CSI-2 喂给 SoC。新能源车上前视、四路环视、后视、舱内这一圈摄像头，物理上就是这么连到中央域控的。

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_02.jpg)

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_03.png)

## 从 AIS 到 QCX，为什么非重构不可

AIS 那个年代（SA8155）的设计很直白。每路相机对应一条固定的 ISP 管线，sensor 到 CSID 到 IFE 到 IPE 到输出，中间是硬连线。每路独占一组 IFE 加 IPE 资源。好处是简单、延迟确定，坏处也很致命，资源死死绑定，真要上 8 路相机就得堆 8 组 ISP 硬件，芯片面积根本扛不住。

QCX 的转变是把管线做成了可编程的 DAG（有向无环图）。Node 是最小计算单元，IFE Node、IPE Node、JPEG Node 各管一段。Port 定义 Node 之间的数据流向。同一块 IFE 硬件可以被多条管线分时复用，谁用、什么时候用，交给 CRM（Camera Resource Manager）动态分配。

> **反直觉**：8 路相机不需要 8 套 ISP。物理上只有 2 个 IFE 的芯片，靠分时复用能虚拟出 8 条逻辑管线，ISP 硬件面积省下一大块，BOM 跟着往下走（具体省多少跟配置强相关，这里只说量级）。

从 AIS 迁到 QCX 代价不小，API 完全不兼容，HAL 层基本是重写。但收益很硬，用两组 IFE 加一组 IPE 撑住 8 路的分时复用。站在架构师视角，这就是一次经典的「固定管线到可编程管线」演进，和 GPU 从固定功能管线走到可编程 Shader 是同一个剧本。

QCX 这套框架代码量在十万行 C/C++ 量级（不含驱动），大致分几摊。chi-cdk 管 Pipeline、Node、Port 的定义和编排，camx 是核心调度引擎、内存管理和同步原语，sensor driver 负责每颗传感器的寄存器配置和时序，chromatix 装的是 IQ 调参数据，一个场景的参数能到上千项。

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_04.jpg)

## Pipeline-Node-Port，把硬件拼成一张图

QCX 最核心的抽象是三层，看懂这三层，整套框架就通了。

**Pipeline** 是一个完整的相机用例。后视录像是一条 Pipeline，前视 ADAS 是另一条，它定义了数据从 sensor 到最终输出的整条路径。

**Node** 是 Pipeline 里的计算单元，每个 Node 封一段特定功能。下面这张表是常用的几类。

| Node 类型 | 硬件绑定 | 功能 | 输入 / 输出 |
| --- | --- | --- | --- |
| Sensor Node | CSIPHY + CSID | 接收 RAW 数据 | 输出 RAW Bayer |
| IFE Node | IFE 硬件 | 前端 ISP（去马赛克、统计） | RAW 进，YUV / Stats 出 |
| IPE Node | IPE 硬件 | 后端 ISP（降噪、锐化） | YUV 进，YUV 出 |
| BPS Node | BPS 硬件 | 离线重处理 RAW | RAW 进，YUV 出 |
| JPEG Node | JPEG 编码器 | 编码 | YUV 进，JPEG 出 |
| FD Node | FD 硬件 | 人脸检测 | YUV 进，ROI 坐标出 |
| Stats Node | 虚拟 | 统计数据路由 | Stats 进，3A 结果出 |

**Port** 是 Node 的输入输出接口，一个 Node 可以挂好几个 Port。IFE Node 就有 RDI Port（直出 RAW）、Full Port（全尺寸 YUV）、DS4 Port（四分之一降采样）、Stats Port（3A 统计）。IPE Node 那头有 Full Input、Video、Display 几个 Port。**Link** 把两个 Port 连起来，定义谁的数据流向谁。

一条后视 30fps 录像的 Pipeline，串起来就是 Sensor Node 的 RDI 出来进 IFE Node 的 Full Port，IFE 处理完从 Video 通路给到 IPE Node，IPE 出来送编码器。同时 IFE 的 Stats Port 把统计量分流给 Stats Node，喂 3A 算法。

这套图式模型真正的威力在组合爆炸。换一种 Node 的连法，同一套硬件就能从普通录像切成 ZSL、切成多帧 HDR、切成多摄虚化，模式天差地别，硬件一颗没多加。

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_05.png)

## IFE / IPE / BPS，Spectra ISP 的三台引擎

座舱这代 Spectra ISP 内部是三台各管一摊的处理引擎，分工很清楚。

**IFE（Image Front End）是实时流处理引擎。** 它接 sensor 的 RAW，干 demosaic、镜头阴影校正、颜色校正、统计量计算这些活。特点是固定的低延迟、逐像素流水线、尽量在片上 SRAM 里跑完不碰外部 DDR。座舱这代芯片上有两个 IFE 实例，单个 IFE 的吞吐量级够喂一路 4K 高帧率或者两路 1080p。

**IPE（Image Processing Engine）是块处理引擎。** 高级降噪（多帧降噪 MFNR）、锐化、色调映射、缩放都在这。它按 tile 切块处理，要读写 DDR，延迟比 IFE 高一截，到毫秒量级。它还能串两趟跑，第一趟降噪，第二趟锐化。

**BPS（Bayer Processing Segment）是离线 RAW 处理引擎。** 它专门对已经存下来的 RAW 做重处理，ZSL 抓拍时给 RAW 做最终成像、多帧 HDR 合成都靠它。它不在实时路径上，没有帧率约束，所以可以把成像质量拉到最满。

三台引擎怎么配合，看一个多帧 HDR 的例子就懂。IFE 实时处理每一帧出低延迟预览，同时它的 RDI Port 把 RAW 直接甩到 DDR 存着。一旦判定是 HDR 场景，多帧不同曝光的 RAW 走离线重处理链路，由 BPS、IPE 加上层算法协同完成融合、降噪和色调映射，最后落一张 HDR 照片。具体哪一步落在 BPS、哪一步落在 IPE 或 DSP/NPU，跟平台实现有关，这里说的是协同关系。

硬件面积上，IFE 占大头，IPE 次之，BPS 和控制逻辑加 SRAM 分掉剩下的（精确比例跟具体型号有关，这里给的是相对量级）。

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_06.png)

## RDI 直出与 Group，多摄协同的系统抽象

**RDI（Raw Dump Interface）是 IFE 上一个特殊的输出口**，它把 sensor 的 RAW 不经任何 ISP 处理，直接 DMA 到 DDR。别小看这个「啥都不干」的口，它是好几个关键场景的命门。

ZSL 的环形缓冲靠它，持续把 RAW 帧塞进环形 buffer，留最近几到十帧，拍照那一瞬间从 buffer 里挑最好的一帧送 BPS。AI 成像也常用它，把 RAW 保留在内存里，再交给 NPU、DSP 这类单元跑神经网络成像（是不是零拷贝直连，看具体平台）。调试标定还靠它，把原始 RAW 存下来离线调 IQ。多帧合成同样靠它存素材。

RDI 的代价是带宽。一路 4K RAW10 在 30fps 下，3840×2160×10bit×30 大约 2.5Gbps，折合 310MB/s 上下（估算值，实际跟对齐和打包有关）。8 路全开 RDI，DDR 上就压着 2GB/s 量级的持续写入，这在座舱多摄场景里是要认真算进带宽预算的。

**多摄协同得在好几个层次上对齐**，部分平台把这套对齐收敛成 Group 这类抽象（叫法和确切语义按 SDK 文档为准）。sensor 侧靠 FSIN 帧同步信号和时间戳，让几路同时曝光。框架侧靠 usecase、topology、session 描述多摄拓扑，靠 buffer 和 fence 对齐数据，再靠资源调度协调硬件分时。要紧的是这几路得能一起起、一起停，别出现半开半关的中间态。

典型的分组是这样。一组放前视窄角加前视广角，共享前方感知资源。一组放四路环视鱼眼，必须严格帧同步，AVM 拼接才不会错位。再一组放后视加车内，各跑各的。

> **反直觉**：四路环视拼一张俯视图，难的不是拼接算法，是四个 sensor 得把帧间曝光偏差压到足够小。能容忍多少跟车速、视场、曝光时间和标定都有关，动态场景下偏差一大，车一动拼缝就裂开。把这种同步从应用层下沉到框架层，是对的抽象层次。

**资源仲裁是这套框架的核心。** 它盯着所有 IFE/IPE/BPS 硬件的状态（空闲、占用、待释放），在配置、启动、请求这些边界上按优先级分配硬件。高优先级用例优先拿到资源，低优先级的可能被延后、降级甚至拒绝，而不是在帧中途硬抢。它还靠 fence 这类机制保证硬件释放时上一个用户的数据已经写完。

优先级怎么排，是产品和平台策略，不是框架写死的。量产里通常按安全相关性和实时性来配，安全相关的感知排前面，法规要求的录像不能断，环视和舱内监测居中，用户触发的拍照可以等。具体梯队各家 OEM 按自己的 ASIL 划分和系统策略来定。

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_07.jpg)

## 多流，一次 capture 喂饱所有 client

前面拆 Port 的时候埋了个伏笔，IFE 一个 Node 挂好几个输出 Port。这就是 QCX 解多流（multi-stream）的根。

一颗 sensor 一次曝光，下游往往要同时供好几路，而且各家要的还不一样。预览要低分辨率、低延迟，录像要全尺寸 YUV，ADAS 感知要它自己那个分辨率和格式，拍照又要 RAW。最笨的做法是每一路单独抓一帧，那 8 路相机早就把 IFE 榨干了。

QCX 的解法是一次 capture、多 Port 输出。IFE 一次硬件处理，同时从 Full（全尺寸 YUV）、DS4（四分之一降采样）、DS16（十六分之一）、RDI（直出 RAW）这几个 Port 吐出多路不同尺寸、不同格式的流，下游各取所需。一次进、多路出，硬件只跑一遍。

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_08.jpg)

这里要分清一件容易混的事，多流到底是硬件复制的还是软件共享的。答案是两者都有，分工不同。**不同规格的多路，是硬件真并行产出，不是复制。** IFE 硬件本身就有多个输出抽头加内置 downscaler，一个 pass 里全尺寸从 Full 出、四分之一从 DS4 出、RAW 从 RDI 出，几路是硬件不同的通路同时写出来的，不是先出一路再软件缩一份。

**而多个 client 要同一路（同规格）的时候，才是软件层的流共享。** 框架不会让 ISP 再跑一遍，也不复制 buffer，它产出一份 buffer 发给 N 个消费者，靠引用计数记着几个人在用、靠 fence 保证写完才读。预览和录像都要 YUV 但分辨率不同，走的是硬件多 Port 各出一路；而显示和某个感知任务如果要的预览流规格一致，走的就是软件共享同一份 buffer。一句话，硬件管「出几种规格」，软件管「同一种规格几个人分」。

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_09.jpg)

> **反直觉**：多流真正的难点不在「能不能同时出几路」，在「几个 client 抢同一路数据时，谁先读、buffer 什么时候能回收」。一帧 buffer 产出一次，被 N 个 client 消费，得靠引用计数撑到最后一个读完才回收，靠 fence 保证 producer 写完 consumer 才读。少了这两样，要么 buffer 被提前覆盖、画面撕裂，要么 buffer 泄漏、内存爆掉。

流共享省的是硬件 pass、是 DDR 带宽、是功耗。这三样恰恰是 8 路并发场景里最紧张的资源。所以流共享不是锦上添花，是多路并发能不能成立的前提。

## Spectra ISP 的代际演进

高通 Spectra ISP 随着 Snapdragon 平台一路演进。下面这张表整理自公开资料，「第几代」是非官方的粗略归类、个别单元格待核实，看能力趋势比抠单代数字更有意义。手机 SoC 的 ISP 和座舱平台的 ISP/QCX 也别混成同一档。

| 代际 | 大致平台 | 最大分辨率 | 关键特性 |
| --- | --- | --- | --- |
| Spectra 1st | SD820 | 量级数千万像素 | 基础 ISP |
| Spectra 2nd | SD835 | 更高 | 双摄支持 |
| Spectra 3rd | SD845 | 更高 | 多帧处理 |
| Spectra 4th | SD855 | 更高 | AI 辅助 3A |
| Spectra 5th | SD865 | 两亿像素级 | 8K 视频 |
| Spectra 6th | SD888 / 8Gen1 | 两亿像素级 | 高位深 HDR |
| Spectra 7th | 8Gen2 | 两亿像素级 | 语义分割辅助 ISP |
| Spectra 8th | 8Gen3 / 座舱平台 | 按场景裁剪 | QCX 框架、多路并发 |

座舱版和手机版的取舍不一样。座舱不追超高分辨率单摄，IFE 实例数往少了配，换来的是对多路分时复用和帧同步的强化，多摄的硬件同步逻辑往上加。手机那套人像、美颜类用例往下放，多摄同步、稳定性、温度漂移校准这些车规需求往上提，毕竟车规要在零下四十到八十五度的范围里都成像稳定。具体哪些是独立硬件、哪些是 ISP 加 DSP/NPU 加软件的组合，按 SoC datasheet 为准。

把这几代连起来看，四条趋势很清楚。ISP 里的 AI 加速越做越大，从没有，到内置 AISP 块，到直连 NPU。多路并发能力一路涨，从一路到分时八路。位深从 10bit 往上爬，动态范围越拉越宽。处理模型从固定管线走到可编程 DAG，这正是 QCX 这一篇的主线。

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_10.png)

## 实战，在 QCX 上调多路相机的几个坑

理论讲完，说点真在高通座舱平台上调相机会撞到的东西。具体属性名、工具形态随 BSP 版本会变，下面说的是思路和位置。

**自定义拓扑走 CHI override，别去改框架。** QCX 把厂商可定制的部分放在 CHI 这层，新场景的 pipeline 拓扑、Node 怎么连、Port 怎么接，都通过 CHI override 和 usecase 配置描述。调一个新用例，最稳的起手式是从一个最接近的 default usecase 拷出来改，而不是从零搭，更不是去动 camx 框架本身。

**日志要分层看，别只盯一处。** 相机出问题，先分清是哪一层。CamX-CHI 这层有自己的 log 开关（`persist.vendor.camera` 那一类属性加 log mask），打开能看到逐帧的 request、3A 状态、Node 调度。再往下是 CSL（Camera Sensor Lib）和 kernel 相机驱动的 log，看硬件有没有正常 ack、SOF/EOF 中断齐不齐。现场最常干的就是抓一段 log，先定位是 sensor、是 IFE 出图、还是后处理哪一环。

**工程版能 dump 中间数据，离线复现最省命。** 通过 override settings 里的 dump 开关，可以把中间的 RAW、YUV、3A 统计落盘（受工具和权限限制），拿离线工具回放。一个跑在车上偶现的问题，抓到 dump 在台架上复现，比在车上反复试效率高一个量级。

**多路并发最容易撞的是资源和带宽。** IFE/IPE 不够分时，pipeline 创建会失败，日志里能看到资源申请相关的报错，这时候要回去看 usecase 的优先级和并发配置对不对。还有 DDR 带宽，多路一起开 RDI 直出 RAW，带宽是实打实压上去的，bus voting、clock 配置漏配会丢帧或掉流。

**环视拼缝裂，先查同步不查算法。** AVM 四路拼出来错位，工程师第一反应常去调拼接，其实多半是帧同步没配对。先确认四路 sensor 的 FSIN/触发是不是真的同源、时间戳对不对，再看 buffer 和 fence 有没有对齐，最后才轮到算法。

**调通顺序别跳。** 一路新 sensor 起来，先把 CSIPHY/CSID 的 lane 和 MIPI 时序配对、能稳定出 RAW，再叠 IFE 出 YUV，再挂 3A，最后才接后处理和编码。顺序跳着调，出了问题分不清是物理层还是算法层。

## 我的判断

QCX 的 Pipeline-Node-Port 模型，是高通相机子系统里最精妙的一笔。

**图式模型的内核是硬件虚拟化。** 靠 Node 抽象加 CRM 调度，物理上两个 IFE 的芯片能虚拟出 8 条逻辑管线。这和操作系统拿少量物理 CPU 分时复用跑出一堆进程，是同一个思路，少量物理资源服务多个逻辑实体。

**Group 是多摄场景绕不开的抽象。** 没有 Group 的相机框架，做四路环视同步得在应用层手动管 FSIN 和 buffer 对齐，代码复杂度指数级炸开。把多路协同从应用逻辑下沉到框架层，是对的分层。

**代际演进对端侧 AI 有启发。** Spectra 从纯 ISP 走到 ISP 加 AI 加速，这条路和 NPU 从独立加速器走到异构融合是同一个方向。下一代相机子系统大概率会出现 ISP 与 NPU 的统一调度，ISP 输出直接进 NPU 做感知推理，中间不落 DDR、零拷贝。

下一篇聊 8 路相机并发场景下的资源仲裁，当多条 Pipeline 抢有限的 IFE/IPE 硬件时，QCX 到底怎么调。

---

以上，既然看到这里了，觉得有收获的话，点个关注不迷路。这个系列一共 10 篇，我们把座舱 Camera 从传感器一路拆到 AI 推理。

![](座舱Camera深度拆解6：QCX架构，高通Camera子系统全解_img_11.png)