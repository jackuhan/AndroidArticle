原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247483770&idx=1&sn=cc5815b21835a929e6b99bff4bbd1271&chksm=f47f3d78c308b46e04482a4973222c48f2dcb9ca8d0352f2a643691ab49017b7b4d8f13ddbbd

# Agent与AIOS技术洞察3：Android AppFunctions，Google悄悄做了一个「移动端MCP」

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-04-24 20:56

![封面图](Agent与AIOS技术洞察3：Android_AppFunctions，Google悄悄做了一个「移动端MCP」_img_04.jpg)


> 🔬 两种哲学 · 同一终局 · 为什么App的未来是被Agent调用

---

最近在研究端侧Agent架构的时候，顺手翻了一遍Android 16的AOSP提交记录。

翻到AppFunctions这块的时候，我愣了一下。

不是因为它多复杂，而是因为它和另一个东西长得太像了。

你把AppFunctions的`@AppFunctionSignature`注解和MCP的Tool Manifest放在一起看，几乎是同一个东西的两种写法。一个用Java注解声明函数签名，一个用JSON Schema描述工具接口。但它们解决的是**完全相同的问题**，让AI Agent在运行时发现、理解、调用外部工具，并安全地拿到结构化结果。

这不是巧合。这是两家公司从完全不同的出发点，走到了同一个终点。

说真的，我越研究越觉得这个事情有意思。

---

## 🧬 同一个问题，两种哲学

先说MCP。这是Anthropic搞的，做模型的人搞的协议。它的设计假设是「我不知道你的OS是什么」。所以它用最通用的JSON-RPC + HTTP，让所有平台都能接。Mac能用，Linux能用，Windows能用，甚至树莓派也能用。

再看AppFunctions。这是Google搞的，做操作系统的人搞的协议。它的设计假设完全反过来，「我就是OS」。所以它直接用Binder IPC走system_server，跟AMS、WMS这些系统服务站在同一层。

> 💡 **一句话总结这个差异**，MCP是「协议层通用性」，AppFunctions是「平台层深度集成」。这跟REST vs gRPC、POSIX vs Win32是同构问题。

你想想看，MCP的安全模型是「应用层自行负责」，文档里写了一堆建议但不强制。AppFunctions的安全模型是system_server强制检查 + SELinux MAC，你绕不过去。

MCP的发现机制是Agent主动问Server「你有什么工具」（pull模式）。AppFunctions的发现机制是把所有函数索引到**AppSearch**全文检索引擎里，Agent直接搜（reactive模式）。

MCP的返回值是`content[]`数组，里面塞text、image、audio随便你，反正LLM能理解就行。AppFunctions的返回值是`AppFunctionData`，强类型的key-value容器，程序能直接解析。

**这些差异不是随意的选择，每一个都来自一个根本性的假设差异。**

![](Agent与AIOS技术洞察3：Android_AppFunctions，Google悄悄做了一个「移动端MCP」_img_01.png)

---

## 🏗️ Android 16的双路径Agent架构

但AppFunctions只是Google布局的一半。

我在翻AOSP代码的时候发现一个很有意思的细节，AppFunctions模块和ComputerControl模块在代码层面**零交叉引用**。两个目录完全独立，没有任何import指向对方。

这不是偶然的。这是有意为之的架构决策。

因为Android 16给Agent提供了**两条完全独立的路径**来操控App。

> **结构化路径（AppFunctions）** — App主动暴露函数，Agent精确调用**通用路径（ComputerControl）** — 截屏 + VLM推理 + 手势注入，App无需任何修改

为什么需要两条路？因为它们的trade-off完全互补。

AppFunctions精度100%（Schema约束，类型安全），延迟**50-200ms**（Binder IPC + 函数执行）。但前提是App必须主动适配，声明Service和元数据。

ComputerControl覆盖率100%（任何有UI的App都行），但延迟**3-8秒**（截屏→VLM推理→手势注入→等待页面稳定），而且依赖UI布局的稳定性，改个版就可能挂。

我自己的感受是，这个双路径设计特别像TCP和UDP的关系。一个可靠但重，一个轻但不保证。只不过在Agent世界里，「可靠」意味着App适配了，「不可靠」意味着靠视觉硬扛。

---

## 🔬 深入Binder管线，AppFunctions到底怎么跑的

这块是我觉得最精妙的部分。

当Agent调用一个AppFunction的时候，请求走的路径是这样的。

Agent App调用`AppFunctionManager.executeAppFunction()`，这个调用通过Binder IPC到达system_server里的`AppFunctionManagerService`。然后system_server做三件事，验证调用者身份（UID↔包名校验，防止身份伪造）、检查权限（`EXECUTE_APP_FUNCTIONS`权限 + Access Flags）、路由请求到目标App。

目标App的`AppFunctionService`收到请求后执行函数，结果原路返回。

> 📊 整个链路，**调用者不需要知道目标App在不在运行**。如果目标App没在跑，system_server会先把它拉起来（`bindServiceAsUser`），等bind完成再转发请求。5秒超时，超了就取消。

这跟你在浏览器里调一个REST API完全不一样。这是OS级别的进程编排，跟ActivityManagerService启动Activity是同一套机制。

![](Agent与AIOS技术洞察3：Android_AppFunctions，Google悄悄做了一个「移动端MCP」_img_02.png)

再看发现机制。AppFunctions不是靠`AndroidManifest.xml`静态注册的（那是老路子），而是用`@AppFunctionSchemaDefinition`注解在**编译期**生成元数据，然后运行时写入AppSearch索引。

**AppSearch**这个名字你可能不熟悉，但它其实是Android里一个被严重低估的系统服务。说到底它就是一个端侧的全文检索引擎（底层用Icing，Google自研的C++搜索库），原来主要给系统搜索用。现在Google把它复用成了Agent的工具发现引擎。

Agent想知道当前设备上有哪些可调用的函数？搜一下就行了。不需要挨个bind每个App去问，一个全局索引全搞定。

这个设计让我想到了MCP的`tools/list`。MCP是Agent主动向每个Server询问工具列表，点对点的。AppFunctions是所有App把自己的函数注册到一个全局搜索引擎里，Agent去搜。

**从分布式系统的角度看，这是去中心化发现 vs 中心化索引的经典trade-off。**

---

## 🍎 Apple也在做同样的事

顺带提一嘴，Apple的App Intents其实比Android AppFunctions早了三年（iOS 16，2022年）。

但有意思的是，两者的设计哲学完全不同。Apple把App Intents定位成**全场景统一框架**，Siri用它、Spotlight用它、Shortcuts用它、Widget用它、Control Center用它。一套Intent声明，五个入口复用。

Android AppFunctions的定位更纯粹，**就是给AI Agent的function calling用的**。不跟Widget搅在一起，不跟Notification搅在一起。

> **反直觉的是**，Apple的方案看起来更「传统」（Protocol驱动），Google的看起来更「AI Native」（函数调用），但实际上**Apple的端侧AI集成更深**。App Intents已经和Apple Intelligence的on-device orchestrator深度耦合了，而Android AppFunctions目前仍然依赖cloud-side Gemini做函数路由。

不过Google有一个Apple没有的东西，ComputerControl。Apple没有提供任何官方的UI自动化路径给AI Agent（辅助功能API被Apple管得很死）。Google给了两条路，Apple只给了一条。

这又是一个有趣的架构决策。Apple选择了「纯粹的结构化路径」，赌的是生态会适配。Google选择了「结构化 + 通用兜底」，对生态适配速度更悲观（或者说更现实）。

---

## 🎯 99%的App不会适配，然后呢

这才是这个话题最核心的问题。

我自己的判断，AppFunctions的技术设计**几乎无可挑剔**。Binder IPC的性能、system_server的安全强制、AppSearch的发现效率、编译期Schema的类型安全，每一层都是Android系统团队二十年积累的精华。

但技术完美不等于生态成功。

Play Store上有几百万个App。适配AppFunctions需要开发者做什么？声明一个Service、加几个注解、处理权限回调。工作量不大，可能半天就搞定。

问题是，**谁来推动这件事？**

这个问题跟微信小程序推开放API、跟iOS推App Clips、跟Web推Service Worker是一模一样的。技术门槛不高，但动力不足。App开发者的核心KPI是用户增长和留存，不是「让AI能调用我的功能」。除非Google把AppFunctions适配作为上架Play Store的要求（或者在搜索排名里加权），否则生态驱动力不够。

> 💡 所以短期内（2-3年），**GUI Agent仍然是覆盖长尾App的唯一方案**。AppFunctions覆盖头部App（Google自家生态 + 大厂合作伙伴），ComputerControl/GUI Agent覆盖剩下的99%。

中期来看，我觉得最终会形成一个三层架构。

![](Agent与AIOS技术洞察3：Android_AppFunctions，Google悄悄做了一个「移动端MCP」_img_03.jpg)

顶层是**AppFunctions / App Intents**这种结构化接口，头部App适配，精度最高、速度最快。

中间层是**MCP/A2A**这种协议层工具，通过标准化协议连接各种后端服务。

底层是**ComputerControl / GUI Agent**这种视觉兜底，覆盖一切没适配的App。

Agent运行时根据目标App的「适配程度」自动选择路径，优先结构化调用，其次协议层，最后视觉操控。这不是预测，这是正在发生的事。

---

所以回到标题。

Android AppFunctions确实是一个「移动端MCP」，但它比MCP多了一层，**OS级的安全强制和进程管理**。MCP的安全靠应用层自觉，AppFunctions的安全靠system_server和SELinux铁腕。

这个差异背后是一个更深的洞见。

> 🔑 **Agent的安全边界，最终会下沉到OS层。**

今天MCP还能靠应用层自律，是因为MCP主要跑在开发者的本地IDE里，用户和开发者是同一个人。但当Agent要操控你手机上的银行App、支付App、通讯App的时候，安全不能靠自觉，必须靠OS强制。

Google已经开始做这件事了。Apple也在做。

**Agent时代的OS之争，才刚刚开始。**

反正我是挺期待的。

---

以上，既然看到这里了，如果觉得不错，随手点个赞、在看、转发三连吧，如果想第一时间收到推送，也可以给我个星标⭐～

谢谢你看我的文章，我们，下次再见。

> / AI架构前哨
> / AI资深系统架构师 · 端侧AI × Agent设计