原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247493534&idx=1&sn=781f6dae0810f8f35b66f1389aec6c43&chksm=c1e6c5d17527fb956fff687ded6d4c97f82d7f20fa527777a852dd92f32b36e6c26dbe5553db

# AAOS系统架构5：Android Automotive 系统定制Launcher、SystemUI 与 Settings 改造

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-11-19 07:00

![封面图](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_24.jpg)


做 Android Automotive OS（AAOS）项目时，真正到了 OEM 定制阶段，开发工作往往会从「开发一个 App」变成：

| 定制目标   我要把整个车机桌面、状态栏、系统设置，改成自己的产品形态。

这时候很多开发者会发现：

| •　为什么改 Launcher 后，按 Home 键的行为还是不对？   •　为什么 SystemUI 和普通 App 完全不是一个开发模式？   •　Settings 页面改了 UI，却影响不了车辆配置？   •　空调、音量、用户切换到底应该放在哪里？   •　一个车机厂商为什么经常需要同时修改 Launcher、SystemUI、Settings 和 CarService？

原因在于：

| 核心判断   AAOS 的系统 UI 并不是一个普通 App，而是 Android Framework、系统服务、车辆服务和 OEM UI 的组合。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_01.png)

图 1　系统 UI 定制：不是「改一个 App」

| 一、AAOS 的「车机桌面」到底由谁负责？

普通 Android 手机大致是 Launcher 加上 App 图标、Widget 与最近任务；但 AAOS 的桌面通常更加复杂——上面还有 SystemUI，下面还连着 CarService 与车辆能力。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_02.png)

图 2　普通手机桌面 vs AAOS 车机桌面

所以 OEM 定制时，通常需要区分：

| •Launcher：负责「桌面」。   •SystemUI：负责「系统级 UI」。   •Settings：负责「系统配置入口」。

三者不是同一个东西。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_03.png)

图 3　Launcher、SystemUI、Settings 不是同一个东西

| 二、Launcher：车机的第一层产品形象

Launcher 本质上是 Home 应用，负责 Home、应用入口、最近任务、Dock、快捷入口、桌面卡片与用户相关入口。最简单的模型是 Home Key 触发 Launcher，再展开 App List、Favorite Apps、Media、Navigation、Vehicle Controls 等入口。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_04.png)

图 4　Launcher 本质上是 Home 应用

对于 OEM 来说，Launcher 往往是最先定制的部分。例如一个典型的车机桌面，已经不是手机 Launcher 的简单图标网格，而是一个围绕驾驶场景设计的 HMI。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_05.png)

图 5　车机 Launcher 是围绕驾驶场景设计的 HMI

| 三、AAOS Launcher 定制，首先不要急着改 UI

真正开始改 Launcher 前，建议先搞清楚两个问题。

| 1. 谁负责启动 Launcher？

系统启动后走的是 SystemServer → ActivityManagerService → Home Activity → Launcher，所以 Launcher 并不是「开机脚本启动的一个普通 Activity」。

| 2. Home Activity 怎么声明？

通常需要下面这样的 intent-filter：

| AndroidManifest.xml · intent-filter | <category< span>   　　　　android:name="android.intent.category.HOME" />      　　           <category< span>   　　　　android:name="android.intent.category.DEFAULT" />               </category<></category<>

这意味着系统通过 Home Intent 的 Activity Resolver 找到 Launcher。因此 OEM 替换 Launcher 时，本质上是在替换系统 Home Provider。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_06.png)

图 6　Launcher 到底由谁启动、如何声明

| 四、不要把车辆业务全部塞进 Launcher

这是车载项目中非常常见的架构问题。例如开发人员直接在 Launcher 里写：

| 空调控制 | 座椅控制 | 车窗控制 | 车辆状态 |
| --- | --- | --- | --- |
| 音频控制 | 蓝牙 | 导航 | 用户管理 |

最后 Launcher 变成几万行代码。更合理的方式是把展示和交互留在 Launcher，把具体能力下沉到 Media / Vehicle / User Service，再统一汇到 CarService。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_07.png)

图 7　不要把车辆业务全部塞进 Launcher

Launcher 应该负责展示和交互，而不是直接管理车辆能力。

| 五、SystemUI 才是车机真正的「系统外壳」

如果 Launcher 是「车机桌面」，那么 SystemUI 就是「整个 Android 系统的 UI 外壳」。典型功能包括：

| 状态栏 | 导航栏 | 通知 | 系统面板 | 音量面板 |
| --- | --- | --- | --- | --- |
| 电源菜单 | 锁屏 | 系统对话框 | 用户切换 | 快捷设置 |

车机中的 SystemUI 还经常需要增加：

| 空调状态 | 驾驶模式 | 车辆告警 | 充电状态 |
| --- | --- | --- | --- |
| 车门状态 | 驻车状态 | 麦克风状态 | 摄像头状态 |

一个负责「应用桌面」，一个负责「系统级 UI」。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_08.png)

图 8　SystemUI 才是车机真正的「系统外壳」

| 六、为什么 AAOS 的 SystemUI 定制难度更高？

因为 SystemUI 的生命周期和普通 Activity 不一样。它通常由系统进程体系启动，并且长期运行，下辖 StatusBar、NavigationBar、Notification、Volume、Power、Car UI 等模块。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_09.png)

图 9　为什么 AAOS 的 SystemUI 定制难度更高

因此 SystemUI 出问题，不是「一个 App 闪退」，而可能变成：

| 状态栏消失 | 导航栏消失 | 音量面板无法弹出 | 系统交互异常

所以 SystemUI 的稳定性要求远高于普通应用。

| 七、车机 SystemUI 最典型的改造：状态栏

例如 OEM 想实现一个同时显示时间、温度、网络、电量的状态栏（10:25 / 23℃ / LTE / Wi-Fi / 85%），但这些数据来源并不一样：

| 状态项 | 数据来源 |
| --- | --- |
| 时间 | System Clock |
| 温度 | Vehicle / HVAC |
| 网络 | ConnectivityService |
| 电量 | Power / Battery |
| 用户 | CarUserManager |

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_10.png)

图 10　状态栏最典型的改造：数据来自哪里

所以 SystemUI 不应该自己访问所有底层系统。更合理的设计是把 Connectivity、Car、Power 等能力汇聚成统一的 UI Model，让系统 UI 和底层能力解耦。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_11.png)

图 11　更合理的设计：SystemUI 只消费 UI Model

| 八、Settings：为什么它不是普通设置 App？

AAOS Settings 看起来像「设置 → 网络 / 蓝牙 / 声音 / 显示 / 用户 / 系统」，但实际上它承担的是系统配置入口。很多配置最终会影响：

| SettingsProvider | SharedPreferences | System Properties |
| --- | --- | --- |
| DeviceConfig | CarService | Vehicle HAL |
| AudioService | PowerManager | UserManager |

例如「设置空调温度单位」这条链路会一路走到车辆：

| Settings | → | Controller | → | Car API | → | CarService | → | Vehicle |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

因此 Settings 不是简单地「修改一个 TextView」。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_12.png)

图 12　Settings 不是普通设置 App

| 九、OEM 定制 Settings，最重要的是 Controller 层

很多人改 Settings 的方式是直接修改 Fragment 的 onCreate() 与 onPreferenceClick()，然后把大量业务代码塞进去，长期来看很容易失控。

| Java · 不推荐的做法 | onCreate()   onPreferenceClick()

更合理的结构是 Fragment → Preference → Controller → Service / Car API → System / Vehicle。例如 ClimateSettingsFragment → ClimatePreferenceController → CarPropertyManager → CarService。这样 UI 和车辆逻辑可以独立演进。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_13.png)

图 13　OEM 定制 Settings，最重要的是 Controller 层

| 十、Launcher、SystemUI、Settings 应该怎么分工？

这是 OEM 架构中非常重要的一张表。

| 模块 | 核心职责 | 是否长期运行 | 典型能力 |
| --- | --- | --- | --- |
| Launcher | 车机桌面 | 是 | Home、应用入口 |
| SystemUI | 系统 UI | 是 | 状态栏、导航、通知 |
| Settings | 系统配置 | 否 | 网络、声音、显示 |
| CarService | 车辆服务 | 是 | 车辆能力 |
| VHAL | 车辆硬件抽象 | 是 | ECU / CAN |

因此：

| •Launcher → 「我看到什么」   •SystemUI → 「系统状态怎么呈现」   •Settings → 「系统怎么配置」   •CarService → 「车辆能力怎么提供」   •VHAL → 「车辆硬件怎么连接」

这个边界非常重要。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_14.png)

图 14　五个模块各自解决什么问题

| 十一、一个完整的 OEM UI 架构

实际项目可以设计成下面这样的分层结构：Launcher 与 SystemUI 通过 UI Service / ViewModel 访问 CarService，CarService 再经 VHAL 连接 Vehicle ECU。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_15.png)

图 15　一个完整的 OEM UI 架构（本文核心）

| 结论   UI 不直接绑定硬件。 | 十二、车机 UI 定制的另一个关键：多用户

AAOS 和手机最大的区别之一，就是车机天然存在驾驶员、乘客、访客。因此 Launcher 和 Settings 都不能只考虑 currentUser，而需要考虑 CarUserManager 所管理的用户状态。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_16.png)

图 16　车机 UI 定制的另一个关键：多用户

例如驾驶员 A 有自己的桌面、自己的设置、自己的媒体账号；切换到驾驶员 B，就是另一套用户状态。因此 OEM Launcher 的数据模型最好明确区分下面三者，而不是把所有状态存成全局单例。

| UserId　+　Profile　+　Vehicle State | 十三、SystemUI 还要考虑驾驶安全

车机 UI 和手机 UI 最大的不同之一，是驾驶过程中，不是什么内容都应该允许用户操作。

| 视频播放：限制 | 某些设置：限制 | 键盘输入：限制 | 车辆核心控制：允许必要操作

因此 UI 层需要结合下面四类状态，形成「UI Action → UX Restriction → 允许 / 禁止」的决策链：

| Driving State | Vehicle State | UX Restrictions | User State

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_17.png)

图 17　SystemUI 还要考虑驾驶安全

这也是为什么 AAOS UI 定制不能完全照搬手机 Android 的交互设计。

| 十四、系统定制不要直接修改所有 Framework 代码

OEM 项目最容易出现一个问题：「这个需求改 Framework 最快。」于是 Launcher 改一点、SystemUI 改一点、Settings 改一点、Framework 改一点、CarService 再改一点。最后 Android 14 → 15 → 16 升级时，大量 Patch 无法合并。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_18.png)

图 18　不要直接修改所有 Framework 代码

更合理的原则是按优先级逐层尝试：

| 优先级 | 手段 | 具体内容 |
| --- | --- | --- |
| 第一优先级 | 配置 | config.xml、RRO、资源覆盖、DeviceConfig |
| 第二优先级 | 扩展点 | Controller、Service、Plugin、Provider |
| 第三优先级 | OEM 系统组件 | OEM Service、OEM Launcher、OEM SystemUI Extension |
| 最后才是 | 改 Framework | 直接修改 Framework 核心代码 |

如果只是修改颜色、尺寸、布局、字符串等资源，没有必要直接 Fork 整个系统 App。可以使用 Runtime Resource Overlay（RRO）。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_19.png)

图 19　RRO：Runtime Resource Overlay

它可以覆盖颜色、尺寸、字符串、Drawable、Layout、Boolean、Integer，这样可以减少对 AOSP 原始代码的侵入。对于 OEM 项目来说，这一点非常重要：

| 结论   能用资源覆盖解决的问题，不要用 Java / Kotlin Patch 解决。 | 十六、Launcher、SystemUI、Settings 的推荐定制策略

可以形成一套比较稳定的原则：

| 模块 | 推荐策略 | 原因 |
| --- | --- | --- |
| Launcher | 尽量 OEM 自研 | 直接体现品牌和 HMI |
| SystemUI | AOSP + OEM Extension | 尽量减少对核心系统逻辑的大规模修改 |
| Settings | AOSP Settings + Controller 扩展 | 把 OEM 特有配置放到独立模块中 |

最终形成 OEM UI → OEM Launcher / OEM SystemUI Extension / OEM Settings Extension → CarService → VHAL。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_20.png)

图 20　三个模块的推荐定制策略

| 十七、实际项目中的源码修改顺序

如果拿到一套新的 AAOS 源码，不建议直接开始改 UI。推荐顺序：

| 01第一步：找到 Launcher　搜索 HOME、CATEGORY_HOME、Launcher。   02第二步：找到 SystemUI　确认启动入口与 StatusBar / NavigationBar 模块。   03第三步：找到 Settings　梳理 SettingsActivity、Preference、Fragment、Controller。   04第四步：追车辆能力　从 Settings 一路追到 VHAL。

第一步要搞清楚：谁是默认 Home？启动流程是什么？Home 如何切换？第二步确认 SystemUI 从哪里启动、哪些模块负责 StatusBar、哪些模块负责 NavigationBar。第三步确认 SettingsActivity、Preference、Fragment、Controller 之间的关系。第四步追车辆能力，例如空调：

| Settings | → | Controller | → | Car API | → | CarService | → | VHAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

这样你才能知道：UI 到底应该改在哪里。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_21.png)

图 21　拿到一套新 AAOS 源码后的推荐顺序

| 十八、最容易踩的几个坑 | 坑 1：把 Launcher 当普通 App

Launcher 是系统 Home，生命周期和普通 App 不一样。

| 坑 2：SystemUI 里直接操作车辆硬件

不要直接访问 VHAL，而应经过 Car API 与 CarService：

| 错误 | SystemUI | → | VHAL |
| --- | --- | --- | --- |

不要让 Preference Controller 直接处理 CAN、Socket、VHAL，Settings 应该依赖系统服务。

| 坑 4：所有 OEM 需求都修改 Framework

短期快，长期维护成本非常高。

| 坑 5：忽略多用户

车机不是单用户手机，Launcher、Settings、SystemUI 都必须考虑 User 生命周期。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_22.png)

图 22　最容易踩的五个坑

| 十九、总结

AAOS 的系统 UI 定制，本质上不是简单的「把 Android 界面换个皮肤」——真正的 OEM 定制是一套完整的系统工程。

![](AAOS系统架构5：Android_Automotive_系统定制Launcher、SystemUI_与_Settings_改造_img_23.png)

图 23　总结：AAOS 系统 UI 定制的完整版图

可以把三个核心模块简单记成：

| •Launcher：负责「桌面」。   •SystemUI：负责「系统外壳」。   •Settings：负责「系统配置」。

而真正的车辆能力，应该继续沉淀到 CarService → VHAL。这样做最大的价值不是代码看起来更漂亮，而是：

| 结论   当 Android 版本从一个版本升级到下一个版本时，你的 OEM 定制仍然有机会稳定迁移。

对于 AAOS 项目来说，「少改 AOSP、合理利用扩展点、把车辆业务和 UI 解耦」，往往比单纯把界面做出来更加重要。