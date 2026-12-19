原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247485606&idx=1&sn=09b61a592580158943df6f27966351c2&chksm=f47f34a4c308bdb24f43ea8d889b905502d2bbb663924162ed72c95ea5612d3e8900270b5651

# Agent与AIOS技术洞察22：Android 17 深度解读·Google 把 AI 揉进了系统骨头里

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-05-20 08:16

![封面图](Agent与AIOS技术洞察22：Android_17_深度解读·Google_把_AI_揉进了系统骨头里_img_10.jpg)


> 🔍 从 The Android Show 看 Gemini Intelligence、Gen UI、Googlebooks 三大信号背后的系统级野心

---

前几天 The Android Show 2026 开完，我把发布会的所有材料过了一遍。

坦率的讲，看完之后我整个人是有点恍惚的。

不是因为它发布了多少花里胡哨的新功能，而是因为我突然意识到，Google 这次真的不一样了。Android 17 不是一次常规的版本更新，它是一个信号，AI 正在从 app 层往下沉，沉到系统服务那一层去。

![](Agent与AIOS技术洞察22：Android_17_深度解读·Google_把_AI_揉进了系统骨头里_img_01.jpg)

我自己作为做系统架构的人，对这种 OS 级的范式迁移特别敏感。今天就跟你聊聊我看到的这些信号到底是个什么信号，以及为什么我觉得这是 Android 自 Material Design 之后最大的一次结构性转变。

---

## 🎯 先理一下 Android 17 到底发了什么

发布会内容很多，但我觉得真正重要的就三件事，剩下的都是周边。

**第一件**，**Gemini Intelligence** 正式作为一个独立的产品线推出。注意这个名字，它不叫 Gemini App，也不叫 Gemini for Android，叫 Gemini Intelligence。这是 Google 在重新定义什么叫智能设备。

**第二件**，**Gen UI**（生成式 UI）落地到 widget 和 Wear OS Tiles 上。你想想看，过去 widget 是开发者写死的，现在你跟系统说一句话，它给你生成一个。

**第三件**，**Googlebook** 这个新品类发布。Google 要做一种 Gemini Intelligence 为核心的笔记本，Acer、Asus、Dell、HP、Lenovo 全是首发伙伴。

![](Agent与AIOS技术洞察22：Android_17_深度解读·Google_把_AI_揉进了系统骨头里_img_02.jpg)

至于 Noto 3D emoji、Material You 自选色、Screen Reactions 这些，我后面会讲，但说真的，这些都是糖衣，核心还是上面三件事。

> 💡 **一句话总结**，Android 17 表面看是个普通版本，底子里是 Android 从「移动 OS」往「AI 原生 OS」的范式切换起点。

---

## 🧠 Gemini Intelligence · AI 正式成为系统服务

先聊 Gemini Intelligence。

这玩意最有意思的不是它能做什么，而是它的**调用方式**。

Google 演示了一个场景，你在备忘录里写了一长串购物清单，长按电源键，调出 Gemini，跟它说「把这些加到购物车里」，它就会去打开购物 app、识别每一项、加进去、下单。

发现没有？这套流程里有几个关键技术点，

第一，**系统级唤起入口**。长按电源键这事过去只能厂商定，现在 Google 直接把它绑定给 Gemini 了。这相当于在 OS 层面给 AI 留了一个永远在线的快捷键。

第二，**屏幕和图像作为上下文**。Gemini 不是在跟你聊天，是在「看」你的屏幕。它知道你现在打开的是哪个 app、屏幕上有什么文字、有什么图。这个能力以前只有无障碍服务（Accessibility Service）有，现在 Gemini 拿到了同等权限。

第三，**跨 app 任务自动化**。从备忘录到购物车，跨了多少个 app？这背后是一套完整的 Agent 调度框架，能识别意图、规划步骤、执行操作、处理异常。

> 💥 这跟 iOS 的 Siri 完全不是一个量级的东西。Siri 是 app 之间的桥，Gemini Intelligence 是凌驾于 app 之上的另一层 OS。

我做端侧 Agent 架构这两年，最深的一个感受就是，AI Agent 想要做得好，**必须有 OS 级的 hook**。你只在 app 层做 Agent，永远只能是个加强版聊天框。要真正能帮人「做事」，必须能看屏幕、能调底层 API、能跨 app 编排。

Google 这次做的事，就是把这些 OS hook 标准化、白名单化、产品化。

### Gboard Rambler · 键盘也变 Agent 了

再说一个我觉得特别值得展开的细节，**Gboard Rambler**。

简单说，就是你对着 Gboard 说话，它不是逐字转录，是理解你在说什么。

举个例子。你说「我要苹果、香蕉、橙子，啊不对，苹果我不要了」，传统语音输入会原样写下来，Rambler 会直接给你写成「香蕉、橙子」。

它还能在你说到一半的时候改语言。一句话里中英文混着说，它也能正确处理。

这个功能技术上不复杂，难点在于**端侧推理的延迟控制**。你说话的时候，模型要实时跟着推理，还要做语义级的编辑判断。这种实时性要求基本只能跑在端侧 NPU 上，云端来回一趟用户体验直接崩。

所以你看，Rambler 表面是个键盘功能，背后是 Google 在向你证明，**Gemini Nano 在 Tensor G5 上已经能做到流式语义编辑了**。

这是个能力背书。

---

## 🎨 Gen UI · widget 变成「说出来」的东西

第二件大事，Gen UI。

过去十几年 Android 的 widget 系统，骨子里是个固化的开发者协议。你写个 widget provider，规定好长宽、规定好刷新频率、规定好支持哪些操作，用户能装但不能改。

Gen UI 直接把这套范式炸了。

现在用户在 widget 选择器里点「Create」，可以输入一段话，比如，

「帮我做一个每周三餐建议的 widget，要高蛋白的」

系统会**实时生成**一个 widget，从布局到数据源到刷新逻辑都自动配好。

你想要的天气 widget 只看风速和降雨？说一句话就行。你要一个倒计时到老妈生日的 widget？说一句话就行。

这个能力在架构上是个非常激进的设计。

传统 widget 是「**编译期决定一切**」，开发者写好代码、用户安装、运行时只能用预设功能。

Gen UI 是「**运行时生成一切**」，用户描述需求、LLM 实时生成 UI 描述、系统渲染、数据源动态绑定。

这背后的技术栈大致是，

```
    
    
    
  用户 prompt
   ↓
Gemini 模型 (端侧/云端)
   ↓
生成 UI DSL (JSON/Compose-like)
   ↓
系统渲染器 (Jetpack Compose)
   ↓
数据源 binding (Web API + Google apps)
   ↓
定时刷新 + 用户交互回路
```

注意这里的几个关键设计，

**第一**，UI 描述用 DSL，不直接生成代码。因为生成代码不安全，DSL 可以白名单化、可以沙箱执行。

**第二**，数据源是 binding 进来的，不是 LLM 自己跑去取的。这样既保证了数据真实性，也避免了每次刷新都要调一次 LLM 的成本灾难。

**第三**，端侧+云端混合推理。简单 widget 端侧搞定，复杂的（比如要分析新闻、规划行程）走云端。

> 🤔 反直觉的点是，Gen UI 看起来很 AI，但它的可控性其实比 ChatGPT 还高，因为生成的东西是结构化的 DSL，不是自由文本。

这也是为什么 Google 敢把它放到系统级。如果是自由文本生成 widget，可能哪天 widget 突然在你手机首屏写出「炸药配方」，那 Sundar 就要被国会传唤了。

---

## 💻 Googlebook · Gemini 反过来定义硬件

第三件事，Googlebook。

Google 要做一种叫 Googlebook 的笔记本品类，**以 Gemini Intelligence 为核心**做硬件定义。Acer、Asus、Dell、HP、Lenovo 全部签了首发。

听起来好像没什么特别的对吧？不就是带 AI 助手的笔记本嘛，Copilot+ PC 已经在做了。

但我觉得 Googlebook 的野心要更大一些。

Copilot+ PC 是「**在传统 PC 上加 AI 加速能力**」，OS 还是 Windows，硬件还是常规笔记本，AI 是个 feature。

Googlebook 是「**以 AI 为中心重新定义 PC 形态**」。包括，

- • **Magic Pointer**，鼠标移到屏幕任何地方，按一下就能问 Gemini，让它就这块内容做事
- • **Create Your Widget**，桌面上可以摆 AI 生成的卡片
- • **Cast my apps**，手机 app 直接 cast 到 Googlebook 上跑
- • **Quick Access**，在笔记本上看到手机里所有文件

这套设计里，**笔记本和手机不是两个独立设备，是同一个 Agent 的两块屏幕**。

这才是真正的范式转变。

回到架构师的视角，做端侧 AI 这么多年，我们一直在解决一个根本问题，**模型在哪个设备上跑**。

云端跑，延迟高、隐私差、成本高。端侧跑，能力弱、内存紧、续航差。

Googlebook 给出的答案是，**让数据和算力都在你的「设备群」里流动**。手机收到的消息，笔记本能看到。笔记本截的图，手机能继续操作。

这套设计要做好，需要的不是模型变强，而是设备间的**统一身份、统一权限、统一上下文**。

> 💡 我个人的判断是，未来 5 年最大的 OS 战争，不是 Android vs iOS，而是**设备群操作系统** vs **设备群操作系统**。Apple 有生态优势，Google 有 AI 优势，Microsoft 有企业优势。看谁先把「设备群 OS」做扎实。

---

## 🚗 Android Auto · AI 进了驾驶舱

聊完三大件，再说几个支线但同样重要的更新。

![](Agent与AIOS技术洞察22：Android_17_深度解读·Google_把_AI_揉进了系统骨头里_img_03.jpg)

Android Auto 这次也大改了，主要三点，

**Material 3 Expressive 渗透进车机**，字体、壁纸、动画都跟手机同步，给你「车机就是手机延伸」的感觉。

**全屏接管**，过去 Android Auto 总是窝在车机屏幕一小块区域里，现在它可以接管整块屏，地图作为底图，其他 UI 浮在上面。

**Widget 支持**，车机上可以放天气、时钟、Google Home 控制等 widget。

![](Agent与AIOS技术洞察22：Android_17_深度解读·Google_把_AI_揉进了系统骨头里_img_04.jpg)

车机这块我做过两年座舱架构，特别能体会 Google 这次设计的用心。

传统 Android Auto 是「**手机投屏**」逻辑，车机只是显示器。这次的设计是把车机当作一块**响应式画布**，根据车机屏幕的形状（横屏、竖屏、L形、双联屏）自适应布局。

这其实是把 Android Auto 从「app cast」升级成了「**adaptive UI runtime**」。

### 🎬 充电/停车期间的视频播放，首批 11 个车厂落地

这是这次 Android Auto 更新里被低估的一个大动作。

![](Agent与AIOS技术洞察22：Android_17_深度解读·Google_把_AI_揉进了系统骨头里_img_05.jpg)

支持的车型来自 **BMW、Ford、Genesis、Hyundai、Kia、Mahindra、Mercedes-Benz、Renault、Škoda、Tata、Volvo** 这 11 家，可以在 Android Auto 上跑视频 app，**Full HD 60 FPS**。

注意，这不是边开车边看视频（合规上不可能允许），而是在「**电车充电期间**」「**停车场等人**」「**长途休息**」这些场景下用。

这背后是车机视频解码硬件能力被 Google 真正利用起来了。视频在车机上播，需要打通 app 沙箱、显示通道、音频路由、SoC 解码器，要让第三方视频 app 跑得稳，等于是 Google 把车机当成了一个**可信赖的视频终端**，而不是一块仅显示导航的辅助屏。

同时这批车里还有 **BMW、Genesis、Mahindra、Mercedes-Benz、Renault、Škoda、Tata、Volvo** 拿到了 **Dolby Atmos 杜比全景声**支持。车内空间封闭，是天然的 Atmos 场景。

### 🗺️ Google Maps 沉浸式导航·把地图变成主屏

![](Agent与AIOS技术洞察22：Android_17_深度解读·Google_把_AI_揉进了系统骨头里_img_06.jpg)

跟全屏接管配套的，是 **Google Maps Immersive Navigation 边到边重设计**。

地图是底图，撑满整个车机屏。建筑物、路口、车道用 3D 实时渲染，定位提示、转向气泡、车速面板都浮在地图之上。

这其实是 Google 一直在主推的 3D 地图能力（之前在手机和 VR 上演示过）首次进入车机生产环境。背后是矢量地图 + 实时 GPU 合成 + Vulkan 渲染管线，车机 SoC 的 GPU 这次终于派上了用场。

### 🎵 媒体 app 视觉重设计

YouTube Music、Spotify 以及其他媒体 app 也在视觉导航上做了统一重设计，配合 Material 3 Expressive 的整体语言。一致性这件事，Google 这次终于动了。

### 🤖 Gemini Intelligence 进车机·真正的车载 Agent 来了

而且 Gemini Intelligence 也会进车机。你可以想象一下，在车里跟 AI 说，「我饿了，找一个附近的拉面店，要 4.5 分以上，能停车的」。它直接帮你订位+导航。

这就是 OpenAI Operator 那种 Agent 能力，但在车机上跑。安全性、延迟、上下文都得是车规级的。这事 Google 能做成，靠的就是 OS+硬件+AI 三层垂直整合。

---

## 🎨 那些「锦上添花」的视觉刷新

接下来快速过几个用户能感知的视觉变化。

### Noto 3D Emoji · blob 党的最后倔强已被压灭

![](Agent与AIOS技术洞察22：Android_17_深度解读·Google_把_AI_揉进了系统骨头里_img_07.jpg)

Google 推出了一整套新的 3D emoji，叫 Noto 3D。所有 emoji 都做了立体质感重制，看起来更接近 iOS 风格。

老 blob 党估计要哭。从 Android 8 开始，Google 就一直在远离 blob 风格，这次基本算是盖棺定论了，blob 永不归来，3D 才是未来。

我个人怎么看？emoji 这事不是 Android 17 的核心，但它是个**强烈的视觉信号**，Google 在让 Android 看起来更「**有质感**」，更**接近 iOS 那种「物理拟真」的审美**。

这背后是 Material 3 Expressive 整体路线的延续。

### Material You 真·自定义颜色

终于！终于！Material You 支持自选颜色了。

过去 Material You 是「从壁纸算配色」，算法说什么颜色就是什么颜色。现在你可以自己挑 accent color、挑 preset variants、加 blur 效果。

这一步走了三年才走通。Google 终于承认了一件事，**算法配色再聪明，也不如用户自己说了算**。

### Screen Reactions · 内置「绿幕」

![](Agent与AIOS技术洞察22：Android_17_深度解读·Google_把_AI_揉进了系统骨头里_img_08.jpg)

这是给创作者准备的功能。你可以同时录自己和屏幕，自动做绿幕抠像。系统会把你的人像扣出来，叠在屏幕录制的内容上面，做出那种「YouTuber 反应视频」的效果。

技术上靠的是端侧 segmentation 模型（应该是 MediaPipe 那套）。

### Pause Point · Digital Wellbeing 的新招

App 用得太多怎么办？Google 给出了一个新答案叫 Pause Point。

你打开某个 app（比如刷短视频的 app），系统会停 10 秒，问你，「你为什么打开它？」期间给你一个呼吸练习，或者让你看几张喜欢的照片，或者跳到一个替代 app（比如有声书）。

这个设计我觉得是 Digital Wellbeing 这几年最好的一次迭代。锁屏太硬，提醒太软，Pause Point 卡在中间，逼你做一次有意识的选择。

---

## 🔧 系统底层那些没人提的硬骨头

发布会不会讲，但 release notes 里能看到的几个修复，其实更能体现 Android 17 的成熟度。

| 修复点 | 涉及层 | 意义 |
| --- | --- | --- |
| AIDL audio HAL 长音频流（>5s）打不开 | HAL | AIDL 替代 HIDL 的最后收尾 |
| VoIP 通路硬件音频处理失控导致失真 | Audio Framework | 通话音质稳定性 |
| Terminal app ANR 锁死 | App | Linux Terminal in Android 正式可用 |
| Default Print Service 低墨量崩溃 | Service | 老 bug 终于修了 |

我特别想强调那个 AIDL audio HAL 的修复。

懂行的人都知道，Android 从 8.0 开始推 HIDL，从 11 开始推 AIDL 替代 HIDL，理由是 AIDL 更轻量、更易维护、能复用 Binder 的全部基础设施。

但音频 HAL 一直是个钉子户，因为它要处理低延迟流式数据，对 IPC 性能要求极高。这次 Android 17 把 AIDL audio HAL 长音频流的坑填了，**音频栈现代化的最后一块拼图补上了**。

这对车机、对耳机、对 VoIP 通话，都是底层级的提升。

---

## 🌐 Quick Share 全面互通 · AirDrop 防线被攻破

还有一个不能不提的，**Quick Share 跨厂商互通**。

Samsung、Oppo、OnePlus、Vivo、Xiaomi、Honor 全部要加入 Quick Share 联盟。

更狠的是，**Quick Share 还能通过 QR + 云中转，直接给 iOS 设备发文件**。

这事说明白点，Google 在用「**生态联盟 + 云中转兜底**」的策略，迫使 Apple 要么开放 AirDrop 互通，要么继续被 Quick Share 在隔壁打脸。

我觉得 Apple 大概率会扛到 EU 强制为止。但 Quick Share 这一招打得很漂亮。

---

## 📊 Android 17 的「跨域映射」（架构师视角）

最后给做技术的朋友一份**跨域类比表**，帮你把 Android 17 的这些新东西和已有领域的知识连起来。

| Android 17 新概念 | 已有领域类比 | 同构关键点 |
| --- | --- | --- |
| Gemini Intelligence 长按电源唤起 | iOS，长按侧键唤起 Siri | OS 级永远在线 hook |
| Gen UI widget | Web，JSX runtime / 飞书多维表格自定义视图 | DSL 描述 + 沙箱渲染 |
| Magic Pointer (Googlebook) | macOS，Spotlight + 划词翻译 | 点对点意图唤起 |
| Cast my apps | DLNA / Miracast / Apple Continuity | 设备群中的能力转移 |
| Quick Access (跨设备文件) | iCloud Drive / Samsung DeX | 统一身份 + 统一权限 |
| Android Auto adaptive UI | Web，响应式布局 + media query | 同一 UI 多形态画布 |
| Pause Point | iOS Screen Time + 番茄钟 | 行为干预的「中间档」 |
| AIDL audio HAL 收尾 | Linux，ALSA → PipeWire 迁移 | 音频栈现代化 |

---

## 🎯 我自己的判断 · Android 在变成「AI 原生 OS」的祖师爷

聊到这里，我想说我自己对 Android 17 整体的判断。

我觉得 Android 17 不是一次产品发布，是一次**架构表态**。

Google 在告诉所有 Android OEM 和开发者三件事，

**第一**，AI 是 OS 的核心组件，不是 app。所有跟 AI 集成的 hook 我都已经标准化了，你们用就行。

**第二**，UI 不再只能在编译期定，运行时生成的 UI 是未来。你们的 widget 系统该升级了。

**第三**，单设备时代结束了。Android 手机 + Wear OS + Android Auto + Googlebook + Android XR 是一个设备群，要按设备群来设计 app。

这三件事，每一件单独看都不算颠覆。但合在一起，**就是 Android 自 2014 年 Material Design 以来最大的一次架构转向**。

我做端侧 Agent 架构的朋友们最近都在感叹一件事，过去我们做 AI Agent，是在 OS 上层「贴」一层 AI。从 Android 17 开始，AI 已经被 Google「揉进」了 OS 的骨头里。

对开发者来说，**你要重新理解什么叫做一个 Android app**。它可能不是一个独立运行的程序了，可能只是 Gemini Intelligence 调度图里的一个节点。

对 OEM 来说，**你要重新理解你做的硬件是什么**。它可能不是一台手机了，可能是设备群里的一块屏。

对用户来说，**你和手机的交互方式会变**。从「打开 app 找功能」变成「说出意图，让 AI 编排」。

---

## 🤔 那 Android 17 有没有遗憾？

有。

最大的遗憾是，**Android 17 本身的稳定版要等到 Pixel 10 系列才能完全发挥**。Gemini Intelligence 首批落地的是 Pixel 10 和 Galaxy S26，老设备只能干瞪眼。

第二个遗憾是，Google 这次把太多东西混在「The Android Show」一次性发了，导致 Android 17 本身的关注度反而被 Gemini Intelligence 和 Googlebook 抢走。Android 17 看起来像是配角。

第三个遗憾是，**generative UI 目前还只在 widget 上**。我个人很期待它能扩展到整个 app 层，比如「帮我生成一个我的健身记录 app」这种能力。但 Google 这次明显是想先小范围试水。

---

## 📌 写在最后

以上，既然看到这里了，我猜你大概率也是个对 Android 系统底层有点研究、或者在做端侧 AI 的同行。

Android 17 这次的变化，对我们做架构的人是个**强烈的提醒信号**，AI Agent 不再是上层应用层的事，**它正在变成 OS 的核心服务**。

如果你也在做 Agent 框架、做端侧推理、做 OS 集成，那 Android 17 这套设计真的值得你深挖。我自己后面会专门拆一拆 Gemini Intelligence 的 IPC 机制和 widget 生成的 DSL 协议，到时候在公众号同步。

如果你觉得这篇还能看，欢迎转发。也欢迎在评论区聊聊你怎么看 Android 这次的转向，我会一条一条回复。

下期见。

![](Agent与AIOS技术洞察22：Android_17_深度解读·Google_把_AI_揉进了系统骨头里_img_09.png)