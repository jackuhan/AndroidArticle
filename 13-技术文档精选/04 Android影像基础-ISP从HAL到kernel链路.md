https://mp.weixin.qq.com/s?__biz=MzkxMTUyNTkyNw==&mid=2247485130&idx=1&sn=f8264a6b3673893200fb49711b04c97d&chksm=c11b9782f66c1e94cc64be267c94efd96177273ecf05252831e7276e68fab9dac85e472153f7&token=868791261&lang=zh_CN#rd


**安卓影像入门系列**

**HAL ISP到kernel链路基础**

**第九期**

**(Qcom和MTK)**

最近月更没跟上，所以不得不晚上赶进度了。招呼同门兄弟一起回母校了一趟，拜访了带我入门的恩师，恍如隔世，一如初见，师恩依旧，彷佛自己还是不争气的学生，旁边还是同窗，对面还是严厉的老师，言语不足表达，希望自己做的更好，也希望恩师一切都好。

承接上一期的内容：[Android影像基础-3A在系统平台中的实现](https://mp.weixin.qq.com/s?__biz=MzkxMTUyNTkyNw==\&mid=2247485066\&idx=1\&sn=726a6c9fba56bd659bf3e7d1d6448f9a\&scene=21#wechat_redirect)


一、前言


图片(assets/image_003_485e44b32f10.jpg

**本期总结一下高通和联发科HAL底层控制ISP到kernel内核直至硬件的链路，高通软件有UDM-CSL-KDM架构，联发科有HALISP/NormalPipe-V4L2-cameraisp；高通硬件有IFE/IPE，联发科有P1/P2；掌握ISP基础有助于让影像软件和效果的业务语言一致，掌握ISP控制逻辑才能更好的配合效果完成功能开发。**

最近也有人问我学习高通相关的资料，我在最后一节高通和联发科的常见芯片系列有哪些，你可以在一些平台对应找找。

图像处理ISP以及图像3A因为和效果的联系比较紧密，所以承接上一章介绍3A软件，本章我们整理了ISP软件，在一些公司是HAL以及HALISP和HAL3A、IQ都是独立的软件岗位，也可以简单的分为影像软件和影像效果两个岗位。

**森哥谈成像技术**


二、ISP落地方法


图片(assets/image_004_f9e62305c223.jpg

学习高通先学camX基础，以及平台客制化适配CHI和配置XML;高通改能力常改xml、override、feature。

学习MTK先区分新旧架构，本文主要以联发科老架构为例，也是开放资料较多，在架构基础上学习P1/P2 和halisp/hal3a设计，以及平台客制化代码插入；MTK改能力则主要是改scenario、metadata、config。


**设计风格**

高通影像强调可扩展性，软件HAL使用CamX + CHI架构，骁龙平台的ISP品牌Spectra ISP，核心代码vendor/qcom/proprietary/camx/ + chi-cdk/；而联发科平台强调模块化与场景适配，天玑平台的ISP品牌Imagiq ISP，软件HAL分新旧架构，旧架构的核心代码路径：vendor/mediatek/proprietary/hardware/mtkcam3/，新架构为vendor/mediatek/proprietary/hardware/mtkcam-core/等。


**相通点**

平台在HAL层通过HALISP层通过V4L2调用driver控制寄存器，从而控制ISP硬件控制链路；高通HAL层通过UMD → CSL → KMD→ CDM实现对ISP寄存器的控制，其中CSL(Camera Stream Layer)是高通自定义的抽象层，基于V4L2设备节点实现的非标准V4L2。

总结不同平台的ISP相同点，首先在HAL ISP层面一般遵循相同的底层设计原则，比如在HAL到驱动一般都基于Linux V4L2框架，同时支持标准ioctl接口；其次在底层都依赖硬件中断SOF/EOL来驱动数据流处理；数据一般都会采用DMA的方式进行Sensor数据到内存的零拷贝传输；ISP硬件都分为多段式处理，分raw域和YUV域处理等；Tuning系统都是由效果人员通过Tuning Tool工具实现ISP参数精细化调节。

**森哥谈成像技术**


三、高通ISP


图片(assets/image_005_378d4ed8b3e7.jpg

 **01** ISP HAL

HAL不是本文重点，Qcom HAL详细可以查看：[https://mp.weixin.qq.com/s/c2ZfGI4qYw8-72gTs4MvUg](https://mp.weixin.qq.com/s?__biz=MzkxMTUyNTkyNw==\&mid=2247484359\&idx=1\&sn=4e9059e8638724ea12979599c87fe2d1\&scene=21#wechat_redirect)

高通HAL的架构camX-CHI，camX（Camera Engine）核心框架层中，UseCase负责场景管理包括Preview/Capture/Video，Feature进行功能封装比如HDR/ZSL/MFNR等，Pipeline负责Node连接拓扑，session进行硬件资源管理，高通HAL通过XML文件定义Node连接关系，支持动态路由 ,灵活性更高。

CHI（Camera Hardware Interface）插件层中Extend Module中实现了OEM自定义算法接口，Vendor Tag是厂商自定义Metadata，以及并实现了客制化的feature、Node等等。

**02 CSL控制ISP**

这里不得不提到高通的UMD->KMD的用户态到内核态的解耦设计，用户态 CamX Core管理Pipeline/Node，通过CSL与KMD通信接口，高通的架构通过CSL Packet隔离UMD和KMD。

高通的CHI层和CamX层通过CSL提供用户态到内核态的统一接口，本质是通过统一接口从而屏蔽V4L2细节，从而在驱动侧实现控制ISP硬件，降低UMD开发复杂度，支持跨平台。IFE/BPS/IPE/Sensor等均可以为独立的V4L2 subdev或可动态组合，比如在HAL的camX中的IFENode，通过CSL的ioctl控制到IFE的设备节点/dev/v4l-subdevX。

高通CSL控制流程包括：

App → CHI → CamX Node → CSL → V4L2 Subdev → CRM → CDM → ISP HW


**用户态**

用户态UMD (User Mode Driver)的CamX Core 中实现了Node/Feature/Pipeline，比如在AECNode::ProcessRequest中接收的输入是statNode的输入AECStats统计值，输出是包含曝光信息的FrameControlAEC结构体，由statNode汇总3A信息后打包成一个FrameControl结构体，之后由IFENode将FrameControl转为寄存器值，构造成CDM命令序列，之后封装为CSLPacket；

之后通过CSL::Submit()调用ioctl下发至内核态的KMD；然后在驱动侧，CDM接收CSLPacket，解析CDM命令序列，将寄存器地址和数据写入硬件命令队列，最后触发硬件Spectra ISP执行。


**内核态**

内核空间CRM (Camera Request Manager)  实现主设备节点/dev/video0，管理Session/Link/Request，ISP的子设备有cam-isp实现IFE/BPS/IPE硬件控制，cam-ope/cam-icp实现离线处理引擎，cam-csiphy实现MIPI CSI物理层，cam-sensor代表Sensor子设备。

CDM（Command Data Manager）是命令队列，负责命令解析与执行，命令结构体包括命令类型、地址和数据，实现函数cam\_cdm\_submit\_commands，把命令配置给ISP硬件寄存器。CDM命令序列批量写入，通过硬件队列执行，减少CPU干预，提升配置效率。关键命令包括获取设备上下文CAM\_ACQUIRE\_DEV、配置硬件参数CAM\_CONFIG\_DEV、启动数据流CAM\_START\_DEV、停止数据流CAM\_STOP\_DEV；

 **03** Spectra ISP 

高通 Spectra ISP 说起来有些多余，就简单补充一下。

Spectra ISP是分布式的Pipeline结构，代表着IFE/BPS/IPE分离，分别是独立时钟和电源域。

IFE（Image Front End）处理预览/视频流，负责颜色校正、下采样、3A统计等；

BPS（Bayer Processing Segment）则是离线拍照处理，负责坏点去除、PDAF、HDR、Bayer域降噪 以及HDR/MFNR等

IPE（Image Processing Engine）是后处理，主要实现降噪NPS和颜色PPS等；

经典的数据流如下：

Sensor(RAW) → CSID → IFE → (分流)\
                    ├→ IPE → YUV →预览/视频显示（预览/视频路径）\
                    ├→ BPS → IPE → JPEG → 存储（拍照路径）\
                    └→ Stats Node → 3A算法 → 参数更新 → sensor

图片(assets/image_006_6cb9595094cd.png

四、联发科ISP

图片(assets/image_007_0a92fcf07442.png

图片(assets/image_008_92a7d130494b.jpg

 **01** ISP HAL

HAL不是本文重点，MTK HAL详细可以查看：[https://mp.weixin.qq.com/s/dpKjfBKGWQgxsOLxevVbVQ](https://mp.weixin.qq.com/s?__biz=MzkxMTUyNTkyNw==\&mid=2247484500\&idx=1\&sn=9c8907072c4d4a920eb399ad7966eae8\&scene=21#wechat_redirect)

HAL均遵从Android标准接口Camera HAL3，联发科HAL常用的有新旧两个架构，分仓和整体实现进行了重构，但内部的核心语言和组成元素一脉相承。Kernel层Sensor驱动与ISP驱动紧密耦合，P1/P2节点承担固定功能分工，其中P1负责Bayer域前端处理与3A统计，P2负责YUV域后处理。旧架构整体强调高集成度与快速量产，但模块间耦合强、定制化灵活性略显薄弱。

图片(assets/image_009_1d8a5029a470.png

**旧架构**

MTK旧架构采用集中式分层架构，旧架构 mtkcam基于Android Camera HAL1时代的紧耦合分层架构，同时在HAL3早期延续使用，Kernel层通过imgsensor驱动直接控制Sensor和ISP硬件，HAL层以mtkcam为核心，3A算法内聚于aaa\_hal，且与P1Node深度绑定，Tuning参数以硬编码寄存器表形式直接映射到Imagiq ISP。

MTK旧架构 mtkcam3就是向Android HAL3标准演进时的过渡性架构，在兼容HAL3接口的同时保留大量mtkcam的代码，重点引入基础的Request/Result机制对接上层Frwk，但底层仍延续imgsensor直接寄存器控制，通过aaa\_mgr集中式3A管理，Pipeline虽支持异步但Node间耦合度高，Tuning工具链开始支持场景化参数切换。

图片(assets/image_010_57f370c018aa.png

**新架构**

MTK新架构演进为模块化管线架构，包括引入FeaturePipe作为核心中间层进行节点化编排，pipelineModel统一调度，支持动态Feature组合与场景自适应切换，HAL层Buffer管理与Kernel DMA解耦，整体更加强调场景化与模块化扩展。

**02 控制ISP** 

新旧架构关于HALISP以及NormalPipe/ Normal stream的使用发生了一些变化，本节以旧架构为例，旧架构常用在一些对性能要求较低，便于快速集成的场景中。(联发科平台的变化要想说清楚还要对照比较多，且千丝万缕，头大，之后有机会再单独展开来说)

整个控制流程如下：

App → Featurepipe → HALISP → NormalPipe/Normalstream → ISP\_drv →V4L2 → kernel Driver → SCQ引擎 → ISP HW

图片(assets/image_011_f5c4f3987318.png

**用户态**

用户态中，通过session管理会话，通过Per-frame每帧请求调度，通过pipeMgr收集请求，HAL层代码从feature调用，到转为ISP控制负责的HALISP，halisp实现的ISP Tuning 和ISP控制，职责核心是把 3A 结果、NVRAM/Tuning DB计算ISP各模块的最佳配置，包括CCM/gamma/EE等模块参数，并将配置打包成 ISP 硬件可消费使用的 Meta Buffer，halisp根据Tuning参数计算ISP模块配置，并经结果传递下去。

最后进入HAL最底层NormalPipe，NormalPipe接收Meta Buffer和图像Buffer，封装V4L2 ioctl命令，NormalPipe通过调用V4L2从而访问到内核态中，关键接口包括enque和的queue以及流控start/stop streaming。核心使用V4L2标准接口VIDIOC\_STREAMON等，通过ioctl系统调用与内核驱动交互；HAL层通过ioctl传递寄存器值，核心的控制类型包括使能/禁用binning：V4L2\_CID\_MTK\_CAM\_BIN；设置resizer比例：V4L2\_CID\_MTK\_CAM\_FRZ；Sensor模式切换：V4L2\_CID\_MTK\_CAM\_RAW\_RESOURCE\_UPDATE以及不同feature的功能特性位掩码V4L2\_CID\_MTK\_CAM\_FEATURE等。

图片(assets/image_012_edf4bf9bde59.png

**内核态**

内核态中，Sensor驱动与ISP驱动在Kernel层深度集成，Kernel层ISP驱动是基于V4L2 Media Controller框架实现，最终实现了主设备节点/dev/videoX，以及子设备控制节点/dev/v4l-subdevX，实现了imagsensor和kernel ISP driver，其中ISP Pass 1 Driver处理Bayer数据流， Sensor Driver则是通过I2C控制Sensor寄存器。

通过Inter-Processor Interface IPI与协处理器SCP/CCD通信，其中SCP用于低功耗；固件Firmware层中ISP Handler负责把meta转换成reg，并生成寄存器命令队列Command Queue以及描述符来配置硬件寄存器，其中CQ本质就是一段硬件命令buffer。也有通过SCQ引擎实现硬件读CQ,批量写ISP寄存器。本质是通过寄存器CAM\_CTL\_\*直接配置Imagiq ISP模块开关和参数，比如CAM\_CTL\_EN配置模块使能控制，CAM\_CTL\_FMT\_SEL配置数据格式选择，ISP\_TUNING\_REGS实现3A参数映射.

 **03** Imagiq ISP 

MTK imgiq说起来有些多余，同步简单补充一下。

imgiq采用统一Pipeline结构，单一处理路径，关键硬件模块是P1、P2，硬件Pipeline相对固定，通过寄存器配置模块参数。

P1负责raw域，包括BPC、LSC等；P2负责YUV域，后处理包括CCM、EE、GMA等。

Sensor(RAW) → MIPI → P1\[BPC/BLC/LSC]  

                                              ↓\
                                           AE/AWB/AF统计

→ P2\[CCM/GGM] → YUV输出 → 显示/存储

图片(assets/image_013_c8917b1837cb.png

五、ISP平台对比

图片(assets/image_014_afa6e1426160.png

图片(assets/image_015_ebb61596485f.jpg

 **01** 设计逻辑对比

高通和联发科都遵循Android HAL3标准，在Buffer管理、3A闭环、Tuning系统上概念保持一致，但在控制链路、硬件抽象、架构设计、内存管理等存在根本性差异。

图片(assets/image_016_d0481ff662ef.png

**架构设计对比**

高通采用水平分层思路，是KMD + UMD 分层架构；UMD通过Node拓扑构建Pipeline，使用XML配置 + 动态Node扩展，插件化设计是松耦合，KMD通过V4L2子设备抽象硬件，内核驱动通过V4L2暴露接口；高通具备较高的抽象，即通过Node抽象屏蔽硬件差异；高通是命令级控制，通过CDM下发命令包配置硬件；从而强调模块化以及可扩展性，更适合高端机型深度定制。

MTK采用垂直集成思路，是Kernel + HAL 紧耦合，单一路径控制设计，使用固定分层接口，分层明确但相对固定；联发科抽象层次低，通过HALISP可直接感知和控制具体ISP模块寄存器，从而强调寄存器级精确控制和低延迟；联发科是HALISP寄存器级控制，直接操作CAM\_CTL\_EN等寄存器；更适合快速部署以及标准化调校。

图片(assets/image_017_47ecbb3d1072.png

**用户态和内核态连接层对比**

在HAL链路控制中，两者都遵循V4L2标准，高通通过CamX Node + CSL实现了与HALISP/NormalPIpe类似角色的控制逻辑。

不同的是高通的架构一如既往的强调Pipeline管道化以及灵活性，而MTK则是固定分层模式。MTK更依赖固件抽象硬件细节，而高通在Kernel层保留更多硬件控制逻辑。

高通CSL通过V4L2子设备和CRM管理ISP，使用CDM处理命令队列，提供更细粒度的硬件控制和更好的跨平台兼容性。

MTK HALISP通过V4L2 Media Controller框架控制ISP，依赖SCP/CCD Firmware生成CQ硬件配置，更适合高度集成的SoC设计。

 **01** 录像pipeline

图片(assets/image_018_1c2f90693b0c.png

结构对应

举例说明，以高通和MTK ISP在录像的处理pipeline流程为例，

高通采用IFE→IPE架构，IPE内部通过NPS/PPS分段，整体流水线更紧凑，预览/录像共用IFE+IPE，BPS仅用于拍照；

联发科采用P1→P2架构，P2功能更丰富，但流水线更长，分阶段处理，P1负责RAW域，P2负责YUV域。

从录像pipeline链路中的图像数据来看，高通和联发科的总体划分和设计基本类似，均已sensor输出RAW10/12/14为例。

高通IFE的主要职责是前端校正和统计生成，输出为YUV，IPE作为后端处理引擎，接受IFE的输入后进行降噪锐化和色彩校正、缩放等后处理，最终输出YUV420给显示/编码/存储；

联发科P1的职责和高通IFE类似，输出YUV:RRZO用于预览，P2接收P1的输入进行图像降噪锐化后处理，最终输出YUV420。

图片(assets/image_019_92fd45e6f87d.png

**细节差异**

虽然从整体分段和职责角色来看是相似的，但内部实现和划分差异就比较大，比如分别以录像的IPE和P2为例展开来看，以下仅为展示差异，因为芯片手册官方没公开，且高通和联发科均有几代模块的变动。

高通的Spectra ISP架构IPE中，NPS包括ICA1处理镜头畸变校正和电子防抖，ICA2为时域滤波进行输入帧对齐，TF/ANR则是时域降噪和空域降噪，以及MCTF运动补偿时域滤波，专门用于录像降噪。PPS 则包括颜色处理：CCM、LTM、2D LUT、CV，细节锐化增强ASF，色彩SCE、MCE、CS等。

联发科Imagiq ISP架构P2中包括CCM/GGM/Gamma色彩空间转换和色调映射，EE边缘增强/锐化，NR3D3D降噪，又包括运动检测、空域降噪、时域降噪以及融合输出，以及MFB多帧融合等等。

**森哥谈成像技术**

图片(assets/image_020_7e0901a46f4d.png

六、高通和联发科芯片系列

图片(assets/image_021_b2fa9143b1f7.png

图片(assets/image_022_d88923acd20c.jpg

图片(assets/image_023_2023dc853968.png

高通芯片系列

高通芯片平台命令规律，骁龙系列前缀是SMxxxx，包含8/7/6/4系列，比如 SM8650就是骁龙8 Gen3；早期的骁龙是SDMxxx系列，比如SDM855 就是骁龙855；QSC系列QSCxxxx，是专用AI边缘计算和嵌入式设备，比如高端的AI的QCS8550以及中端物联网的QCS6490 / QCS5430。

跃龙系列前缀是QRBxxxx，是为Arduino开发板定制的芯片，专用机器人与物联网，比如QRB2210；

还有SnapdragonX系列用于PC，比如X Elite用于Windows on ARM笔记本，游戏掌机Snapdragon G 系列，5G调制解调器与射频如X85、X82等5G基带芯片。

Snapdragon和Snapdragon Mobile图表如下：

图片(assets/image_024_e33eca13a184.png

图片(assets/image_025_271cb4c19de9.png

联发科芯片系列

联发科芯片平台命令规律，旗舰的Dimensity天玑系列前缀是MT68xx / MT69xx，比如MT6989对应天玑9300；中端Helio曦力 G/P系列前缀是MT67xx，比如MT6789对应Helio G99；网络芯片前缀是MT76xx / MT79xx，比如Wi-Fi路由器芯片  MT7628，其他还有物联网/边缘AI平台Genio等。

天玑系列和曦力系列详细图表如下：

图片(assets/image_026_9232e337f254.png


七、总结


最近面试遇到一些求职者对于基本的影像ISP业务都不熟悉，认为其只有效果模块清楚就行，这样是没办法分析系统性问题的。对于软件来说，HAL层的影像业务最终就是落地在ISP硬件模块；而对于效果来说，就是使用和调教ISP的参数和功能使其达到局部或者全局最优解。

本文原本规划的过于庞大，使得要核准以及确认和的细节越来越多，最后不得不尽量缩减再缩减，但又力求不那么深陷其中，耗费心神！

核心落脚于HAL底层 到内核态的ISP控制链路，通过对比高通和联发科平台的控制链路特点，既是体现了实现的多元性又体现的影像的通用性，力求更好的理解以及记忆。

账号检测发现，竟有导流行为，不符合内容推荐条件。原创不易，嗷嗷叹气，觉得有收获的朋友帮忙点赞关注转发，这会鼓励我继续创作。


