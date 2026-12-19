原文地址：https://mp.weixin.qq.com/s/1-d3TVyTZMJtzTafyI0GAg

# 02 支付宝 MYKMP 原生跨平台解决方案

公众号：支付宝体验科技 | 作者：支付宝技术 | 发布时间：2025-10-22 22:22

![封面图](02_支付宝_MYKMP_原生跨平台解决方案_img_01.jpg)


> 本文作者：依希、法慧、重吾

![](02_支付宝_MYKMP_原生跨平台解决方案_img_02.png)

# 什么是 MYKMP

MYKMP 是支付宝基于社区 Kotlin MultiPlatform 与 Compose MultiPlatform 研发的原生跨平台解决方案，三端（Android、iOS、HarmonyOS）一码地共享业务逻辑与 UI 代码，减少为不同平台编写和维护相同代码所花费的时间，同时保留了原生编程的灵活性和优势。在支付宝内部我们也称之为 “Bundle 3.0”。

去年 8 月，我们开始研发整个框架，历经一年有余，目前支付宝每天已经有亿级稳定流量运行着，在此向大家正式介绍我们的解决方案。

本文会概述性地介绍我们的整体建设，并详细讲讲我们鸿蒙版本的架构方案与工程建设。

![](02_支付宝_MYKMP_原生跨平台解决方案_img_02.png)

# 为什么我们要研发这个框架

过去移动端平台，我们只需要应对 Android 与 iOS，跨平台技术上，面对开放场景，对外有小程序技术栈；面向内部区块级，则有 Cube 卡片技术栈。在对体验要求极高的场景下，采用的是双端各自研发。

在鸿蒙系统诞生后，双端变成了三端，如何高效迭代三端业务，保持三端业务的一致性，变成了一个巨大挑战。C++ 是一种解法，但是无法大规模应用在跨平台渲染，同时也有研发难度高、问题难排查的痛点；而 Kotlin 作为现代化、类型安全、函数式与面向对象并存的语言，一方面原来的 Android、Java 开发者很容易升级上来（服务端研发也有不少已经使用），另一方面 JetBrain 也在 2023 年底发布了稳定版本的 Kotlin MultiPlatform（虽然 Compose MultiPlatform 还没有，但是我们有信心自行先解决问题）。

因此，我们决定自研 MYKMP 框架，为支付宝端业务提供“三端一码”的统一研发体系，并承诺提供实现接近甚至超越原生的使用体验，又能显著降低相较于三端独立开发的整体研发成本。

![](02_支付宝_MYKMP_原生跨平台解决方案_img_02.png)

# 在社区基础上
我们做了哪些差异化？

对 CMP（1.8.2）和 KMP（2.1.0）本身，我们做的差异化有：

- 优化包大小、GC、运行时内存占用
- 优化启动链路、运行链路
- 提升滑动体验
- 提升稳定性（闪退、ANR）
- 优化多指点击态、混合渲染问题
- 解决字体渲染与原生系统的差异
- 解决 Android 国产 Rom 的兼容性问题
- 支持原生渲染管线、异步渲染（开启和解决官方问题）
- 等等

![](02_支付宝_MYKMP_原生跨平台解决方案_img_02.png)

# 面向亿级应用的建设

我们直接基于社区 Android/iOS 版本从零到一构建自己的 APP，似乎直接学、用、修 BUG 就行了，但支付宝作为一个诞生了十几年的应用，无论是工程架构、体验要求、研发上线过程都远比上述过程复杂。

我们的兄弟部门 mPaas 曾分享过[《支付宝客户端架构解析：Android 容器化框架初探》](https://mp.weixin.qq.com/s?__biz=MzUyMDk2MzUzMQ==&mid=2247483765&idx=1&sn=563f6ed65a408c63fcdc4ac7b35d77e4&scene=21#wechat_redirect)，其中提到了支付宝应用的多 Bundle 工程模块架构，我们的业务模块，是以一个 Bundle 的模块化粒度进行打包并作为工程单位集成到客户端应用的。所以首先我们设计了 MYKMP 的工程结构：

```
SampleProject
|--androidProject
|--common
   |--kmp
|--gradle
|--iosProject
|--ohosProject
|--略
```

这样的工程模块我们称为 Bundle 3.0 模块，在我们的工程平台可以一键打包三端产物。同时我们设计了三层接入结构及对应的脚手架：

![](02_支付宝_MYKMP_原生跨平台解决方案_img_03.png)

以磨平不同系统的繁琐接入层代码编写，生命周期差异，来提升效率，能更聚焦到 common 下的业务实现。

通过架构图更全面来看：

![](02_支付宝_MYKMP_原生跨平台解决方案_img_04.png)

底层跨端基座，我们通过 C++ 及自研 IDL 申明为设计理念的 Tecla API 来打通 APP 建设数十年的各种能力，并在各原生平台对 KMP 本身能力及性能做增强对接。

以社区版本为基础的 MYKMP 及 MYCMP 上，我们也做了一系列面向体验优化、研发提效、能力增强的改造。后续会逐个展开向大家介绍其中的一些深入探索、踩坑爬坑之旅、业务难点攻坚实践。

业务落地上，蚂蚁集团的多个 APP 都已经有 KMP 业务在线上稳定运行，在支付宝中也有很多核心场景上线数月。下文会通过图片形式为大家介绍。

纵向贯穿的建设则是工程体系，面向基础及业务研发团队的工程提效。

![](02_支付宝_MYKMP_原生跨平台解决方案_img_02.png)

# 鸿蒙版本的架构方案设计与工程建设

## 整体架构

Kotlin 鸿蒙侧适配有两种技术选型（Kotlin-Native/Kotlin-JS），在先期深入调研后，组织了多轮次方案选型、编译与适配工作评估，最终选定在现有官方社区 compose 实现的基础上，通过新增 nativeTarget-> ohosMain 作为对接目标，从 skia -> skiko -> compose-multiplatform-core -> compose multiplatform，自底向上依照项目依赖关系逐层适配鸿蒙系统，并将最终产出的 klib 编译成动态库，集成到现有的支付宝鸿蒙工程中，打通上下游基建能力，提供了一整套适配鸿蒙侧的完整解决方案。在与业务协作反复打磨后，稳定上线高 PV 复杂场景。多轮升级后，目前支付宝端侧采用的 kotlin 版本为 2.1.0，compose 版本为 1.8.2。

从整体的架构上来看，鸿蒙侧主要依托系统侧提供的自定义渲染组件 XComponent 来对接 Skiko 以完成渲染上屏动作，XComponent组件作为一种渲染组件，持有一个 Surface，可用于EGL/OpenGLES和媒体数据写入。将 XCompoennt 持有的 Surface 作为 Skia 的目标画布，从而使得 compose ui 能够借由 Skiko 直接绘制到画布上，同时通过监听系统的 vsync 信号，完成逐帧渲染。在 Kotlin 与鸿蒙平台层的跨语言交互方面，KMP 框架层设计了 Kotlin 和 ArkTS 的互调通道，用于简化各业务的跨语言交互的步骤，减轻对接成本。

![](02_支付宝_MYKMP_原生跨平台解决方案_img_05.png)

## 具体实现

### 框架设计

依托上述的整体架构，在对客的业务侧，我们也构建了一整套完整的框架能力，有效的组织和串联起原生和 cmp 业务。鸿蒙侧的设计实现有其平台特殊性，在 kmp 的整个流程中，数据和状态需要多次的跨语言交互。为了尽可能的对业务屏蔽细节，我们在 C++ 侧实现了一套 native framework bridge，尽可能抹平跨语言带来的交互成本。使得业务可以聚焦在具体实现上。

为了降低业务的接入成本，对照着目前端内大多数业务接入原生框架的业务场景，我们在鸿蒙上设计了一套 Native 侧的 `MicroPage/Page/App` 三级架构，在 ets 侧暴露给业务两个关键组件：`XComponentPage` 和 `XComponentWidget`，前者是 EntryPage 类型，后者是一个随意嵌入的 Component，这保证了我们在不同场景下都有着比较好的通用适配能力，业务可以通过接入的粒度决定使用哪种组件和哪些能力。更提供了未来的可拓展性，即 kmp 页面可伸缩、可嵌入、多维度、多场景覆盖能力。

在 KT 侧，提供了一揽子 Delegate ，用来同步原生平台侧组件 和 App 的生命周期，并且提供了 `MicroActivity`和 `MicroPage`抽象类暴露 `Composable` 布局入口，让业务只需关心自己的布局与逻辑，不需过于关注与原生框架的交互，并且将 `MicroActivity`和 `MicroPage` 同 `ComposeWindow`的生命周期联系起来，用户无需关注组件的生命周期状态，框架侧保证其强一致性。

![](02_支付宝_MYKMP_原生跨平台解决方案_img_06.png)

借以上述架构设计，我们成功打通了 ETS 和 Kotlin 之间跨越语言的鸿沟，为了无缝融入当下鸿蒙原生的框架能力，kmp 框架中所描述的 `MicroPage/Page/App` 分别对应着原生框架中的 `MicroApplication`、`NavDestianionPage`、`Component`，这种层次化的三级结构保障了业务在 kotlin 侧也能找到自己所需的任意 Delegate 实体。

### 渲染上屏

对于业务来说，这部分细节是屏蔽的，业务并不需要关心 `XComponent` 是如何实现绘制的。在 kmp 框架侧视角来看，主要是保障 `XComponent` 的两个生命周期回调 `onLoad`和 `onDestroy`正常触发，同时通过 kmp 框架来路由对整个窗体的生命周期管理，即保证 `Composable` 和 `XComponent` 同生共死。从适配的角度看，主要需要在 skiko 中新增 `SkiaLayer.ohos.kt`

简要的设计链路如下所示：

![](02_支付宝_MYKMP_原生跨平台解决方案_img_07.png)

不同于 Android 的半自绘方式，鸿蒙结合 XComponent 采用了全自绘的方式来做渲染上屏，为了上述适配业务原生组件嵌入的诉求，我们设计实现了两条通路：

1. 平台侧采用 XComponentPage/Widget 来透出，利用 XComponent 的 Egl Surface 来承载 Compose 渲染、绘制；
2. 将平台侧组件封装后通过 Compose 暴露到 kt 侧，使得业务能够在 kt 中直接使用原生组件能力（类似 webview 的同层能力），屏蔽掉平台实现差异后，使得业务的 UI 布局以及与之相关的逻辑动作都内聚到 kt 侧，实现真正的三端一码。

### 跨语言交互

由于 Kotlin 语言最终编译成动态库运行于鸿蒙平台上，所以 Kotlin 语言于鸿蒙原生语言 ArkTs 之间的交互需要通过 C 层作为桥梁，这给业务方带来了较大的使用成本。在支付宝场景下为了解决这个问题，我们在 KMP 框架侧提供了双向信道。ArkTs 侧提供`KotlinChannel`可以调用 Kotlin 暴露出的方法；Kotlin 侧提供`ArkTsChannel`用于操作平台层注册进来对象。

整体跨平台通道实现方案如下所示：

![](02_支付宝_MYKMP_原生跨平台解决方案_img_08.png)

Kotlin <-> ArkTs 通道主要完成以下几个工作：

1. KMP 框架提供 ArkTs 接口在 C 侧通过 dlopen / dlsym 方式调用 KT 函数，业务侧 Kotlin 函数按照格式编写的出入参，并用 @CName 暴露后即可在 ArkTS 中调用
2. 通过 cinterop 暴露出 napi 相关的接口，在 KT 侧提供 Koltin 数据类型和 napi 转换接口
3. KT 侧维护一个 ArkTs 对象表，为每个业务分配独立字段，业务方将 ArkTs Object 存入对象表中即可在 KT 侧完成调用 ArkTS 函数， 获取 ArkTs 对象属性等功能
4. 线程安全保证：由于 NAPI 调用需要在主线程中进行，KMP 框架侧提供了两种调用 ArkTs 方法的形式

- 主线程调用：函数发起之前会强校验主线程，需要业务方自主保证在主线程调用相关接口
- 子线程调用：函数发起之前同样会强校非主线程，业务方可以使用该形式实现 ArkTs 异步函数在 KT 侧同步调用的能力

5. Kotlin 回调函数与 ArkTs 异步函数：KMP 框架侧支持将 KT 回调函数转化成`StableRef`，并返回该指针地址值，通过这个地址值便可实现 ArkTs 函数执行完后回调回 KT 侧的能力，可用于处理 async 函数的结果

### 产物集成

在鸿蒙平台上我们使用 Kotlin Native 方案，通过 `cinterop` 和 C 侧代码直接交互，业务和框架的 klib 最终都会编译成一个大的动态库，各业务模块的原生 ets 代码仍组织成对应的 har。从包大小上来看，新增的 Kotlin Runtime 约为 12 MB，主要包含以下基础库：

- kotlinx-atomicfu
- kotlinx.coroutines
- kotlinx-io
- okio
- kotlinx-datetime
- kotlinx.serialization
- kotlinx.collections.immutable
- skia binary
- compose ui/foundation/...
- etc...

为了最终将各业务的 klib 和基础运行环境所需的 klib 打包成最终的目标产物 so，在壳工程中通过基线解析和依赖分析，最终决定需要打入 so 的 klib 版本。同时，将各业务模块本地的资源文件在打包构建时统一移动到 project rawfile 指定目录下，通过代理 ResourceLoader 来保障业务能够在包内/跨包正常访问资源文件。

考虑包大小的缘故，我们对 so 暴露的符号进行了裁剪，只导出通过 `CName`注解的 kt 函数，不向外暴露 kt 类、接口等复杂数据类型。

### GC 性能优化

Kotlin Native 的原生 GC 方案官方实现是 PMCS，支持多线程 GC，但是线下实验看 STW 的时间随对象量线性增长。囿于目前鸿蒙/iOS 侧的渲染动作都发生在主线程，用户持续滑动时，compose 不断分配大量小对象，在默认实现下会频繁触达 targetHeapSize，从而触发 GC，带来的主线程挂起耗时会显著影响滑动体感，用户肉眼可见掉帧/滑动不跟手，为了解决以上问题，我们针对原生实现做了一定的改造适配。

#### GC 算法切换

目前支付宝使用的 kotlin 2.1.0 默认采用 PMCS 回收策略，在线下实验后，我们最终将其改为 CMS，以降低 STW 带来的卡顿问题。

#### GC 阈值调优

kotlin 内部在对象内存分配时，有四种分配方式，FixedBlockPage、NextFitPage、SingleObjectPage、ExtraObjectPage。这四种分配方式针对不同大小的对象。

> 一个 cell 为 8 字节

```
uint8_t* CustomAllocator::Allocate(AllocationSize size) noexcept {
    RuntimeAssert(size > AllocationSize::cells(0), "CustomAllocator::Allocate cannot allocate 0 bytes");
    CustomAllocDebug("CustomAllocator::Allocate(%" PRIu64 ")", size.inBytes());
    uint64_t cellCount = size.inCells();
    if (cellCount <= FixedBlockPage::MAX_BLOCK_SIZE) {
        return AllocateInFixedBlockPage(cellCount);
    } else if (cellCount > NextFitPage::maxBlockSize()) {
        return AllocateInSingleObjectPage(cellCount);
    } else {
        return AllocateInNextFitPage(cellCount);
    }
}
```

FixedBlockPage 是固定页分配，即总内存固定（默认是 256 KiB），最大 block 大小默认为 128 cells，即对象大小 < 128 cells 时使用 FixedBlockPage 承接。

NextFitPage 是按需分配，但最大默认阈值为 256KiB，与 FixedBlockPage 不同的是，可以分配不同 cell 数量的对象。

SingleObjectPage 每次只创建一个对象，当分配超过 256KiB 的大对象时，通常使用 SingleObjectPage，会直接通过 mmap 来分配内存。

ExtraObjectPage 主要存放一些运行时所需的信息，按下不表。

但是通过线下的实验发现，GC 触发时，堆内存中存活对象所占用的内存相较于整体堆内存而言，比例较低，换言之，内存实际使用率偏低，内存呈现碎片化分布，且在快速滑动时，内存增长极快。究其本源，有以下几点潜在的原因

1. FixedBlockPage 尺寸较大，compose 重组时会创建非常多小对象。存活的一些小对象会阻碍整页回收。
2. GC Adaptive 策略会导致频繁堆伸缩，也会导致碎片化。
3. 在GC 适应性伸缩时，GC 阈值快速膨胀，未做平滑策略调整，导致内存增长过快。

为了解决以上问题，我们做了一些阈值调整

1. 固定页的大小（SIZE）调整为 16 KiB
2. 固定页的最大 block数（MAX_BLOCK_SIZE）调整为 64
3. 初始设定的`targetHeapBytes`和 `minHeapBytes`均调整为 20 MB（支付宝场景针对性调优），规避启动时就触发 GC 以及频繁堆伸缩问题，提升内存分配的稳定性
4. 平滑调整堆大小，理论目标值和当前堆大小取平均，作为新的目标堆大小。通过渐进式调整，规避短时间内超量分配带来的堆内存峰值问题，降低内存抖动。

在线下反复实验后，在支付宝场景下，峰值内存收益在 180 MB，GC 回收效率明显提升。从线上数据看，鸿蒙侧 90 分位 nativeHeap 相较基线下降 176 MB。

#### GC 滑动抑制

鸿蒙滑动场景下，会频繁触发 GC，以支付宝场景为例，缓慢滑动时，会因为 GC STW 导致主线程卡顿，从体感上来看，用户会感觉到画面闪动、不跟手、卡顿。在这类用户主动触发的滑动场景，我们通过对 GC 进行抑制来保证。在 KN Runtime 中，GC 有两种触发场景

1. 定时 GC，在固定的`<font style="color:rgb(51, 51, 51);">regularGCInterval</font>`时间稳定触发一次
2. 分配触达阈值，触发 GC 回收内存

换用 CMS 算法后，通过在滑动开始后，暂停 STW，滑动结束后恢复，来降低 GC 在用户滑动时带来的负面影响。另外，在未进入 Compose 相关页面/退出 Compose 页面一段时间后，通过调整 `<font style="color:rgb(51, 51, 51);">regularGCInterval</font>`来降低对系统侧资源的占用，降低 STW 对应用产生的非必要影响。

![](02_支付宝_MYKMP_原生跨平台解决方案_img_02.png)

# 目前的应用范围

![](02_支付宝_MYKMP_原生跨平台解决方案_img_09.png)

上面是我们的部分落地场景，目前也有越来越多的高体验要求业务直接使用 MYKMP 来做新版本。从24年四季度，支付宝第一个业务上线到目前成为一个逐渐成熟的跨端技术栈过程中，我们也看到国内越来越多的应用选择了 KMP/CMP 技术栈来作为跨平台研发的选择，侧面也让我们增强了信心。

业务研发团队也给到我们反馈，研发成本相较于三端各自研发至少降低一半，且通过 MYKMP 方案解决了过去不同平台业务逻辑实现上的不对齐。

![](02_支付宝_MYKMP_原生跨平台解决方案_img_02.png)

# 未来我们还会分享

我们团队的马静将于 10 月 23 日 在 Qcon 上海分享《AI Agent 编码助手实战：面向 KMP 原生跨端实现研发提效》，围绕支付宝 KMP 原生跨端框架，分享 KMP AI Agent 编码助手相关实战经验，以及如何帮助 KMP 开发者进行研发提效。

![](02_支付宝_MYKMP_原生跨平台解决方案_img_10.png)

未来我们还会在社区分享 MYTAB 三端一码业务架构升级、MYKMP 滑动体验优化、MYKMP 工程体系建设、MYKMP 启动优化、MYKMP AI 研发实践、MYKMP 渲染架构升级、MYKMP 编译构建突破、MYKMP 监控体系建设等专题，敬请期待！

![](02_支付宝_MYKMP_原生跨平台解决方案_img_02.png)

# 加入我们

我们是支付宝终端技术部的「支付宝终端基础平台」团队，负责蚂蚁终端基础设施、平台能力建设。致力于提升用户体验与研发效率，并持续降低技术风险与研发成本。

目前团队急需客户端基础技术专家、AI 多模态技术专家、AI 工程技术专家，诚邀有志之士与我们一起构建蚂蚁终端的底盘。

| ![](02_支付宝_MYKMP_原生跨平台解决方案_img_11.png) | ![](02_支付宝_MYKMP_原生跨平台解决方案_img_12.png) | ![](02_支付宝_MYKMP_原生跨平台解决方案_img_13.png) |
| --- | --- | --- |
| 客户端基础技术专家 | 客户端 AI 多模态技术专家 | 客户端 AI 工程技术专家 |

如果希望进一步沟通，或者想交流 KMP 技术，也可以加作者微信进一步交流：

![](02_支付宝_MYKMP_原生跨平台解决方案_img_14.png)
