# 零基础通关Android SDK开发：体系化梳理所有核心技术要点（上）

> 原文链接：https://mp.weixin.qq.com/s/8I8otvXvGcdLUs27KS2GfA
> 公众号：图解Android开发
> 发布时间：2026-03-11

---

在Android生态开发中，SDK开发是区别于普通App开发、更考验工程能力与兼容性思维的核心方向，无论是第三方功能SDK、组件化模块SDK，还是商业化SDK，都对低耦合、高兼容、稳性能、合规范、易接入有着极致要求，相较于聚焦业务实现的App开发，SDK开发需直面宿主环境差异、依赖冲突、生命周期管控、隐私合规等多重挑战，是中高级Android开发者的必备核心技能。

本文以问答形式、从0到1、由浅入深为核心思路，体系化梳理Android SDK开发全链路核心知识点，覆盖基础认知、架构设计、API封装、生命周期管理、资源与组件、性能优化、隐私合规、依赖管理、打包构建、混淆加固、集成调试、异常排查、版本发布、工程化规范、进阶兼容等十六大核心模块，无死角拆解SDK开发全流程问题，助力开发者构建完整、专业、可落地的SDK开发知识体系，轻松从入门走向精通。

## 知识点总结：

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/01-100001896.png)

## 一、基础认知篇

### 1.1、什么是Android SDK开发？SDK开发的核心目标是什么？

一、Android SDK 开发的定义

SDK（Software Development Kit，软件开发工具包）本质是一套封装了特定功能、逻辑、资源的可复用软件模块，Android SDK开发则是针对Android平台，开发供其他Android应用（简称“宿主App”）集成使用的标准化工具包，它并非面向终端用户的完整App，而是面向开发者的“功能组件集”，核心是隐藏复杂的内部实现，对外暴露简洁、统一、易用的API接口，让宿主App仅需少量接入代码就能快速使用封装好的功能（如支付、推送、地图等）。

简单来说，Android SDK开发是“造工具”，而普通App开发是“用工具造产品”。

二、SDK开发的核心目标

功能复用与标准化：将通用功能（如埋点、登录、支付）封装为SDK，实现跨App、跨团队复用，避免重复开发，同时统一功能的实现标准。

低侵入、高兼容：SDK接入后不能对宿主App的原有逻辑、性能、稳定性造成破坏性影响，需兼容不同Android系统版本（如Android 7.0到Android 14）、不同设备（手机/平板/折叠屏）、不同宿主工程配置（如AndroidX/旧 Support库）。

易用易集成：降低宿主App接入成本，尽可能做到“几行代码接入”，避免复杂的配置或依赖操作。

稳定可靠：SDK自身需具备高鲁棒性，能处理各种异常场景（如网络异常、权限缺失、宿主环境异常），避免因SDK问题导致宿主App崩溃、ANR。

合规性：满足隐私、权限、数据采集等法规要求（如GDPR、国内《个人信息保护法》），不违规获取设备信息、不强制申请非必要权限。

可维护、可扩展：SDK内部架构清晰，支持后续功能迭代、版本升级，且升级时能保证对旧版本的兼容。

### 1.2、Android SDK开发有哪些典型应用场景？

Android SDK开发覆盖从通用功能到垂直领域的各类场景，核心是“为其他App提供标准化能力”，典型场景包括如下。

第三方功能型SDK：最常见的场景，如支付SDK（微信支付/支付宝支付）、推送SDK（极光推送/个推）、统计分析SDK（友盟/百度统计）、地图SDK（高德/百度地图）、分享SDK（微信/QQ 分享）、广告SDK（穿山甲/广点通）。

企业内部通用组件SDK：大型企业为统一各业务线App的基础能力，开发的内部SDK，如统一登录SDK、统一埋点SDK、统一网络请求SDK、统一UI组件SDK（如按钮、弹窗）。

硬件适配SDK：面向智能硬件厂商，封装硬件交互逻辑，如蓝牙设备适配SDK、智能家居控制SDK、POS机/打印机外设适配SDK。

商业化/增值服务SDK：如视频播放SDK（腾讯云/阿里云）、人脸识别SDK（商汤/旷视）、语音识别SDK（科大讯飞）、短信验证SDK。

开放平台SDK：大厂开放自身能力给开发者，如微信开放平台SDK、抖音开放平台SDK、支付宝开放平台SDK。

组件化/模块化拆分SDK：大型App拆分为多个模块，将核心模块（如电商下单、物流查询）封装为SDK，供不同子App集成，实现“一次开发、多端复用”。

### 1.3、SDK开发与普通业务组件开发的核心区别是什么？

SDK开发和普通业务组件（如App内部的“订单组件”“个人中心组件”）虽都是“封装功能”，但核心目标、约束条件差异极大，具体对比如下。

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/02-100001897.png)

简单总结：业务组件是“对内服务”，只需满足自身App的需求，SDK是“对外服务”，需兼顾通用性、兼容性、易用性、稳定性等多重约束。

### 1.4、开发Android SDK前需要做哪些技术准备与环境配置？

一、技术准备（核心知识点储备）

Android基础能力：熟练掌握四大组件、Context生命周期、资源管理（布局/图片/字符串）、线程/Handler、权限申请、AndroidX兼容等核心知识点（SDK开发的基础）。

Gradle构建能力：掌握Android Gradle Plugin（AGP）的核心配置，包括依赖管理、打包配置（JAR/AAR）、构建变体（Build Variant）、自定义Task等（SDK打包/发布的核心）。

语言与设计能力：熟练使用Java/Kotlin（优先Kotlin），掌握面向接口编程、封装/抽象/解耦等设计原则，能设计简洁、稳定的API接口。

混淆与加固：了解Proguard/R8混淆规则、代码加固思路（保护SDK核心逻辑不被逆向）。

依赖管理能力：掌握Maven/Gradle依赖传递、冲突解决、依赖排除等技巧（避免SDK与宿主依赖冲突）。

合规知识：熟悉隐私合规（如设备标识获取、数据采集）、权限申请规范（如Android 13+权限适配）。

调试与问题排查：掌握Log定制、崩溃捕获、ClassNotFound/NoSuchMethod 等常见问题排查方法。

二、环境配置

开发工具：安装稳定版本的Android Studio，配套对应版本的Gradle（避免版本不兼容）。

SDK环境：下载多版本Android SDK Build Tools（如28.0.3、33.0.2、34.0.0）、Android平台版本（从minSdk到targetSdk，如Android 7.0到Android 14）。

测试环境：

多台测试设备/模拟器（覆盖不同Android版本、不同CPU架构：armeabi-v7a、arm64-v8a、x86\_64）。

可选：真机测试工具（如Firebase Test Lab、Testin）。

发布与调试环境：

1、本地Maven仓库（用于测试SDK发布与集成）。

2、可选：私有Maven仓库（如Nexus、Artifactory）或公共仓库（如JitPack、Maven Central）。

3、日志/监控工具（如Logcat、Android Profiler、Crashlytics）。

### 1.5、一个标准的Android SDK应该具备哪些基础能力？

一个可商用、易接入、稳运行的Android SDK，需具备以下核心基础能力，缺一不可。

标准化的初始化机制：提供简洁的初始化入口（如XXXSDK.init(context, appKey)），支持自定义配置（如日志开关、环境切换），且初始化过程不阻塞宿主主线程、不重复初始化。

简洁稳定的对外API：API命名规范、参数清晰、返回值明确，核心API不轻易变更，异步操作提供统一的回调/监听接口（如Callback、Flow），避免回调地狱。

完善的异常处理与错误码体系：内置异常捕获机制，避免SDK崩溃导致宿主App崩溃，定义统一的错误码（如1001：初始化失败、2001：网络异常），并提供错误码说明文档。

可管控的日志体系：支持日志级别（Debug/Info/Warn/Error）、日志开关（开发版开启、正式版关闭），日志信息包含SDK标识、关键流程、异常信息，便于接入方排查问题。

资源隔离能力：SDK自身的资源（布局、图片、字符串、组件）需做隔离处理（如命名加前缀），避免与宿主App资源冲突。

生命周期适配能力：正确处理Context依赖（不滥用Application/Activity Context），适配宿主Activity/Fragment生命周期，避免内存泄漏。

权限与隐私合规能力：按需申请权限，无权限时做功能降级，不违规采集设备信息（如IMEI、Android ID），采集用户数据需告知并获得授权。

依赖冲突规避能力：控制第三方依赖的传递（如exclude不必要的依赖），支持与宿主依赖版本兼容（如适配不同版本的OkHttp、Retrofit）。

版本兼容能力：适配指定的minSdk到targetSdk范围，对高版本系统的新特性做兼容处理（如Android 10+存储权限、Android 13+通知权限）。

完善的接入文档与示例：包含快速接入指南、API文档、常见问题（FAQ）、错误码说明，配套可运行的Demo工程（展示核心功能的接入方式）。

基础的监控能力：可选但建议具备，内置崩溃捕获、关键流程埋点能力，支持将异常信息上报给开发者（便于迭代优化）。

### 1.6、基础认知总结

1、Android SDK开发的核心是“为宿主App提供标准化、低侵入、高兼容的可复用能力”，区别于仅服务单一App的业务组件开发。

2、开发前需做好技术（Android基础、Gradle、合规）和环境（AS、多版本SDK、测试设备）双重准备。

3、标准SDK需具备初始化、API 设计、异常处理、资源隔离、合规等基础能力，核心目标是“易用、稳定、兼容、合规”。

## 二、架构设计篇

### 2.1、SDK架构设计需要遵循哪些核心原则？

SDK架构设计需围绕“对内易维护、对外易接入、整体高兼容”展开，核心原则如下。

单一职责原则：每个模块/类只负责一个核心功能，避免“大而全”的臃肿模块，例如：SDK的“网络请求模块”只处理请求发送/解析，“日志模块”只处理日志输出/管控，“权限模块”只处理权限申请/校验，互不交叉。

开闭原则：对扩展开放、对修改关闭，SDK核心逻辑稳定后，新增功能通过扩展（如新增接口实现、新增子类）完成，而非修改原有核心代码，例如：支付SDK新增“数字人民币支付”，无需修改原有微信/支付宝支付逻辑，只需新增支付渠道实现类。

最小暴露原则：仅对外暴露必要的API，隐藏所有内部实现细节（如工具类、中间态类、私有逻辑），这是SDK架构的核心原则，暴露越少，兼容性风险越低，宿主接入越简单。

高内聚、低耦合原则：

高内聚：相关功能聚合在同一模块，例如“用户认证”的登录、token刷新、登出逻辑归为同一模块。

低耦合：模块间通过接口交互，而非直接依赖具体实现，例如“支付模块”不直接依赖“网络模块”的具体类，而是依赖“网络请求接口”。

兼容性优先原则：架构需预留兼容层，适配不同Android系统版本、宿主依赖版本、设备特性，例如：针对Android 13+通知权限、Android 10+存储权限，单独设计“系统适配层”，核心功能层无需感知系统差异。

容错性原则：架构需考虑异常场景（如宿主传空Context、网络中断、权限缺失），每个核心模块需有降级策略，避免单个模块异常导致整个SDK崩溃，甚至影响宿主。

易用性原则：架构设计需简化宿主接入成本，例如：对外API尽量“一行代码调用”，避免宿主需理解SDK内部多层逻辑；初始化流程统一，不要求宿主配置过多参数。

资源隔离原则：SDK自身的资源（类、方法、布局、字符串）与宿主隔离，避免命名冲突、逻辑冲突，例如：SDK的布局文件命名加前缀（如sdk\_pay\_layout.xml），内部类放在独立包名（如com.xxx.sdk.internal）。

### 2.2、如何设计高内聚、低耦合的SDK分层架构？

高内聚、低耦合的分层架构核心是“分层隔离、接口通信、职责明确”，Android SDK通用的分层架构（从外到内）如下，每层仅与相邻层交互，不跨层依赖：

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/03-100001898.png)

实操示例：

以“推送SDK”为例，分层架构如下：

API层：PushSDK.init(context, config)（初始化）、PushSDK.setPushListener(listener)（设置回调）、PushSDK.sendMsg(msg)（发送消息）。

核心功能层：拆分为“连接管理模块”（与推送服务器建联）、“消息解析模块”（解析推送消息）、“回调分发模块”（将消息分发给API层的监听）。

适配层：“系统适配模块”（处理Android 8.0+通知渠道、Android 13+通知权限）、“网络适配模块”（适配不同网络环境）。

基础工具层：日志工具（SdkLog）、网络工具（SdkHttp）、线程池工具（SdkThreadPool）。

### 2.3、无UI纯功能SDK与带UI SDK的架构设计有何不同？

无UI SDK（如推送、统计、网络SDK）和带UI SDK（如支付、地图、登录SDK）的核心差异在于“是否需处理UI渲染、生命周期关联、资源适配”，架构设计的核心区别如下。

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/04-100001894.png)

实操示例：

无UI SDK（统计SDK）：架构聚焦“数据采集→数据封装→数据上报”，无需考虑UI相关逻辑，核心是异步线程处理数据，避免阻塞宿主主线程。

带UI SDK（登录SDK）：新增UI层（登录页面布局、验证码输入框、登录按钮），生命周期层（监听登录Activity的onCreate/onDestroy，在onDestroy时取消验证码倒计时、释放资源），且提供LoginConfig.setUiTheme(theme)接口让宿主定制登录页面样式。

### 2.4、如何设计SDK的对外暴露层与内部实现隔离？

对外暴露层（API层）与内部实现隔离的核心是“隐藏所有内部细节，仅暴露标准化接口”，避免宿主依赖SDK内部逻辑（否则SDK迭代时易导致宿主崩溃），具体实现方法如下。

一、严格控制访问修饰符

对外暴露的类/方法：仅用public，且放在独立的“对外包名”（如com.xxx.sdk）。

内部实现类/方法：用private（类内）、protected（子类）或default（同包），且放在“内部包名”（如com.xxx.sdk.internal）。

禁止对外暴露内部工具类、中间态类（如SdkHttp、SdkConfigInternal）。

二、使用接口隔离（Interface Segregation Principle）

对外暴露接口而非具体实现类，内部实现可灵活替换，例如：支付SDK对外暴露IPay接口（包含pay()方法），内部实现WechatPay、Alipay类，宿主仅依赖IPay接口，不感知具体支付渠道的实现。

三、封装内部依赖，避免透传

SDK内部依赖的第三方库（如OkHttp）、自定义类，不允许透传给宿主，例如：网络请求的Response对象需封装为SDK自定义的SdkResponse，而非直接返回OkHttp的Response（否则宿主需依赖OkHttp，易导致版本冲突）。

四、使用“门面模式（Facade）”简化对外接口

将多个内部模块的功能封装为一个统一的对外类，避免宿主接触多个内部类，例如：地图SDK对外仅暴露MapSDK类，内部的“定位模块”“渲染模块”“标记模块”均通过MapSDK封装，宿主无需调用LocationManager、MapRenderer等内部类。

五、禁止对外暴露可变的内部状态

内部变量（如SDK版本、初始化状态）需封装为private，对外仅提供只读方法（如getVersion()），不提供set方法，避免宿主修改内部状态导致SDK异常。

### 2.5、SDK如何做到与宿主App解耦，避免强依赖？

SDK与宿主强依赖的典型问题：依赖宿主的特定类/方法、依赖宿主的第三方库版本、强持有宿主Context、依赖宿主的资源/配置，最终导致“宿主升级/修改后SDK崩溃”，解耦的核心方法如下。

一、减少对宿主类的直接依赖

禁止SDK直接引用宿主的自定义类、全局变量、资源ID（如R.id.host\_btn），若需宿主提供数据，通过“接口回调”获取，例如：SDK需获取宿主的用户ID，不直接调用HostUser.getId()，而是定义IHostDataProvider接口，让宿主实现并传递给SDK。

二、抽象化宿主依赖，避免具体实现耦合

若SDK需依赖宿主的某些能力（如宿主的网络缓存），定义统一接口让宿主适配，而非直接依赖宿主的缓存类，例如：

```kotlin
// SDK定义接口
interface ICache {
    fun put(key: String, value: String)
    fun get(key: String): String?
}
// 宿主实现接口并传递给SDK
SDKConfig.setCache(object : ICache {
    override fun put(key: String, value: String) {
        // 宿主自身的缓存逻辑
  }
    override fun get(key: String): String? {
        // 宿主自身的缓存逻辑
    }
})
```

三、谨慎使用Context，避免强持有

1、优先使用Application Context（生命周期与App一致，无泄漏风险）。

2、若必须使用Activity Context（如带UI SDK），使用WeakReference弱引用，且监听Activity生命周期，在销毁时释放引用。

3、禁止SDK静态持有Context（如private static Context mContext）。

四、控制第三方依赖的传递与版本

1、SDK依赖的第三方库（如OkHttp、Gson），优先“打包进SDK”或“设置为非传递依赖”（避免强制宿主使用同一版本）。

2、对核心依赖（如AndroidX），设置版本兼容范围（如implementation 'com.google.android.material:material:1.4.0+'），适配宿主的版本。

五、资源完全隔离

1、SDK的资源（布局、字符串、图片、样式）命名加唯一前缀（如sdk\_xxx\_），避免与宿主同名资源冲突，SDK的四大组件（Activity/Service）放在独立包名，且通过清单文件合并（而非要求宿主手动配置）。

六、避免依赖宿主的编译/配置规则

禁止要求宿主修改build.gradle的编译参数（如minSdkVersion、compileSdkVersion），SDK自身适配不同编译配置。

### 2.6、如何设计SDK的扩展点，支持灵活定制？

SDK的扩展点设计目标是“在不修改SDK源码的前提下，让宿主定制SDK的行为/样式/逻辑”，核心思路是“预留接口、开放配置、支持替换”，常见扩展点设计方式如下。

一、接口回调扩展（最基础）

为核心流程预留回调接口，让宿主自定义逻辑，例如：

支付SDK：预留onPayBefore()回调，宿主可在支付前添加风控校验。

登录SDK：预留onLoginSuccess(userInfo)回调，宿主可自定义登录成功后的逻辑。

```kotlin
// SDK定义回调接口
interface PayCallback {
    fun onPayBefore(orderId: String): Boolean // 返回false则取消支付
    fun onPaySuccess(orderId: String, amount: String)
    fun onPayFail(orderId: String, errorCode: Int)
}
// 宿主实现回调
  PaySDK.setPayCallback(object : PayCallback {
    override fun onPayBefore(orderId: String): Boolean {
        // 宿主自定义风控校验
        return checkRisk(orderId)
    }
    // 其他方法实现...
})
```

二、配置类扩展

提供可配置的Config类，让宿主自定义SDK的行为（如日志开关、超时时间、UI样式），例如：

```kotlin
// SDK提供配置类
class MapConfig {
    var logEnable = false // 日志开关
    var locateTimeout = 5000 // 定位超时时间
    var mapTheme = MapTheme.DEFAULT // 地图主题
    // 自定义Setter
    fun setMapTheme(theme: MapTheme) {
        this.mapTheme = theme
    }
}
// 宿主配置
val config = MapConfig().apply {
logEnable = true
locateTimeout = 8000
setMapTheme(MapTheme.DARK)
  }
MapSDK.init(context, config)
```

三、策略模式扩展（复杂逻辑定制）

将SDK的核心逻辑（如支付渠道、加密方式、缓存策略）抽象为策略接口，允许宿主替换实现，例如：

```kotlin
// SDK定义加密策略接口
interface EncryptStrategy {
    fun encrypt(data: String): String
}
// SDK默认实现
class DefaultEncrypt : EncryptStrategy {
    override fun encrypt(data: String): String {
        // 默认MD5加密
        return MD5.encrypt(data)
    }
}
// 宿主自定义加密策略
class RsaEncrypt : EncryptStrategy {
    override fun encrypt(data: String): String {
        // 宿主自定义RSA加密
        return RSA.encrypt(data)
    }
}
// 宿主替换策略
SDKConfig.setEncryptStrategy(RsaEncrypt())
```

四、资源覆盖扩展（带UI SDK）

允许宿主通过“同名资源+更高优先级”覆盖SDK的UI资源（如布局、图片、字符串），例如：

SDK的字符串资源：strings.xml中定义<string name="sdk\_pay\_title">支付</string>，宿主可在自身strings.xml中定义同名字符串，覆盖SDK的文案：<string name="sdk\_pay\_title">确认支付</string>（注：需在SDK中设置资源优先级，允许宿主覆盖）

五、插件化扩展（进阶）

对大型SDK，可设计插件化架构，允许宿主按需接入功能插件（如支付SDK的“优惠券插件”“分账插件”），核心是通过“插件注册器”加载宿主的插件，SDK核心逻辑与插件解耦。

### 2.6、架构设计总结

1、SDK架构设计的核心是“最小暴露、高内聚低耦合、兼容优先”，需通过分层隔离实现内部逻辑清晰、外部接入简单。

2、无UI和带UI SDK的核心差异在于是否需新增UI层和生命周期管理层，带UI SDK需额外关注资源隔离和UI适配。

3、对外暴露层与内部实现隔离的关键是“控制访问修饰符、封装内部依赖、使用门面模式”。

4、与宿主解耦的核心是“抽象依赖、弱引用Context、隔离资源、控制依赖传递”。

5、扩展点设计可通过“回调、配置类、策略模式、资源覆盖”实现，核心是“预留接口，让宿主自定义行为而不修改SDK源码”。

## 三、API设计与封装篇

### 3.1、SDK对外API设计的规范与原则是什么？

SDK对外API的核心目标是“让宿主开发者无需理解内部逻辑，就能快速、正确使用”，需遵循以下核心原则和具体规范。

一、核心原则

易用性优先：API设计贴合开发者直觉，降低学习成本，例如：初始化接口命名为init()而非startSDK()，支付接口命名为pay()而非executePaymentTransaction()。

一致性原则：整个SDK的API命名、参数格式、回调风格、错误码体系保持统一，例如：所有异步接口的回调都包含onSuccess/onFail方法，所有参数的“AppKey”统一命名为appKey而非混用app\_key/appId。

最小惊喜原则：API行为符合开发者预期，避免“反直觉”设计，例如：调用logout()后，SDK应清空本地用户信息，而非仅修改标记位，参数传null时，SDK应明确抛异常或做降级处理，而非静默失败。

稳定性原则：核心API一旦发布，不轻易修改签名（类名、方法名、参数、返回值），保证向前兼容。

安全性原则：防止非法调用（如未初始化时调用功能接口抛明确异常）、参数校验（如校验appKey合法性、Context非空）、敏感数据脱敏（如返回的手机号隐藏中间四位）。

简洁性原则：仅暴露必要功能，避免冗余API，参数精简，非必要参数设为可选。

可扩展性原则：预留扩展空间，避免新增功能时被迫修改原有API，例如：用配置类传递参数，而非直接传多个零散参数。

二、具体规范

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/05-100001895.png)

### 3.2、如何设计安全、简洁、易用的SDK初始化入口？

初始化是SDK的“第一步”，设计不当会导致接入复杂、内存泄漏、重复初始化等问题，核心设计思路是“单一入口、参数精简、安全校验、异步非阻塞”。

一、核心设计要点

单一初始化入口：整个SDK对外仅暴露一个初始化方法，避免多个init/setup接口混淆开发者，例如：PaySDK.init(context, config)。

二、参数精简，配置类封装非必要参数

必选参数：仅保留Context（核心）、appKey/appId（身份校验）。

可选参数：封装到配置类（如PayConfig），默认值兜底，降低接入成本。

代码示例：

```kotlin
// 配置类（可选参数）
class PayConfig {
    var logEnable = false // 默认关闭日志
    var timeout = 5000 // 默认超时5秒
    var environment = Environment.PRODUCTION // 默认生产环境
}
// 初始化入口（仅2个参数，必选+可选配置）
object PaySDK {
fun init(context: Context, appKey: String, config: PayConfig = PayConfig()) {
        // 内部逻辑
     }
}
// 宿主接入（极简）
PaySDK.init(applicationContext, "your_app_key")
```

三、安全处理Context

1、强制校验Context非空，抛IllegalArgumentException。

2、内部将Activity Context转为Application Context（context.applicationContext），避免强持有Activity导致内存泄漏。

3、禁止宿主传null Context，明确提示“请传入有效的Application Context”。

四、防重复初始化

内部维护初始化状态标记（如isInitialized），重复调用init()时：静默成功（不重复执行初始化逻辑）或返回布尔值/抛异常（明确告知“已初始化”），避免重复创建资源（如线程池、网络连接）。

五、异步初始化，避免阻塞主线程

初始化若包含网络请求（如校验appKey）、文件读写等耗时操作，需放在子线程执行，通过回调告知结果，而非阻塞主线程，示例：

```kotlin
// 异步初始化（更友好）
fun init(context: Context, appKey: String, callback: InitCallback) {
    ThreadPoolExecutor.execute {
        try {
            // 耗时初始化逻辑（校验appKey、初始化网络等）
            callback.onSuccess()
        } catch (e: Exception) {
            callback.onFail(ERROR_CODE_INIT_FAILED, e.message)
        }
    }
}
interface InitCallback {
    fun onSuccess()
    fun onFail(errorCode: Int, errorMsg: String?)
}
```

六、安全校验

1、校验appKey/appSecret合法性（如非空、格式正确）。

2、校验SDK运行环境（如是否为恶意环境、是否被二次打包）。

3、初始化失败时，返回明确的错误码和错误信息，而非崩溃。

七、反例（需避免）

1、多初始化入口：

```swift
init()/initWithConfig()/setupSDK()
```

2、参数冗余：

```swift
init(context, appKey, appSecret, logEnable, timeout, environment)
```

3、同步耗时初始化：主线程执行网络请求校验appKey。

4、强持有Activity Context：

```java
private static Context mContext = activity
```

### 3.3、异步场景下SDK如何设计回调/监听接口？

SDK中80%以上的核心操作是异步（如网络请求、支付、定位），回调设计不当会导致“主线程阻塞、内存泄漏、回调丢失、跨平台兼容差”等问题，核心设计要点如下。

一、核心设计原则

回调结果统一分发到主线程：SDK内部异步操作（如子线程网络请求）完成后，需将回调切换到主线程（Android UI线程），避免宿主开发者处理线程切换，降低接入成本，示例：

```kotlin
// 内部切换到主线程回调
private fun onPaySuccess(result: PayResult) {
    Handler(Looper.getMainLooper()).post {
        callback.onSuccess(result)
    }
}
```

二、回调接口抽象化，区分成功/失败/取消场景

避免用单一onComplete方法让宿主判断结果，拆分onSuccess/onFail/onCancel，语义清晰，示例：

```kotlin
// 推荐设计
interface PayCallback {
    // 支付成功
    fun onSuccess(result: PayResult)
    // 支付失败（如网络异常、订单无效）
    fun onFail(errorCode: Int, errorMsg: String)
    // 支付取消（用户主动取消）
    fun onCancel()
}
// 反例（不推荐）
interface BadPayCallback {
    fun onComplete(isSuccess: Boolean, data: Any?)
}
```

三、避免回调内存泄漏

内部用WeakReference弱引用持有回调对象，避免因宿主未取消回调导致内存泄漏，提供removeCallback()方法，允许宿主主动取消回调（如Activity销毁时），示例：

```kotlin
class PaySDK {
    private var callback: WeakReference<PayCallback>? = null
    fun setPayCallback(callback: PayCallback) {
        this.callback = WeakReference(callback)
    }
    // 宿主主动取消回调
    fun removePayCallback() {
        callback?.clear()
        callback = null
    }
}
```

四、兼容Java/Kotlin双语言

1、对Java开发者：提供传统Callback接口。

2、对Kotlin开发者：可选提供Flow/Coroutine封装，贴合Kotlin协程生态，示例：

```kotlin
// Kotlin协程版（可选）
suspend fun pay(orderId: String): PayResult = suspendCancellableCoroutine { continuation ->
        val callback = object : PayCallback {
    override fun onSuccess(result: PayResult) {
        continuation.resume(result)
    }
    override fun onFail(errorCode: Int, errorMsg: String) {
        continuation.resumeWithException(PayException(errorCode, errorMsg))
    }
    override fun onCancel() {
        continuation.cancel(CancellationException("支付取消"))
    }
}
    // 内部支付逻辑
    internalPay(orderId, callback)
}
```

五、回调参数封装，避免透传内部对象

回调返回的结果封装为SDK自定义数据类（如PayResult），而非直接返回内部的JSONObject/OkHttp.Response，避免宿主依赖SDK内部类。

六、捕获回调内部异常

SDK内部捕获回调执行时的异常（如宿主在onSuccess中抛出的空指针），避免回调异常导致SDK崩溃，进而影响宿主，示例：

```kotlin
private fun invokeSuccess(result: PayResult) {
    try {
        callback?.get()?.onSuccess(result)
    } catch (e: Exception) {
        SdkLog.e("回调执行异常", e) // 仅日志记录，不崩溃
    }
}
```

七、支持批量回调（可选）

对高频事件（如推送消息、定位更新），提供addListener/removeListener接口，支持添加多个监听。

### 3.4、如何保证SDK API的向前兼容，避免升级崩溃？

API不兼容是宿主开发者最反感的问题（如SDK升级后宿主编译失败、运行崩溃），核心保障思路是“不删、不改、兼容、废弃”。

一、核心保障措施

1.1、遵循语义化版本规范：版本号格式：主版本号.次版本号.修订号（如2.1.0），明确版本兼容规则。

1、修订号（第三位）：仅修复Bug，API完全兼容。

2、次版本号（第二位）：新增功能，API向后兼容（新增API，不修改/删除旧API）。

3、主版本号（第一位）：不兼容变更（如删除旧API），需提前告知开发者。

1.2、不删除/不修改已有API的签名

1、禁止删除已发布的类/方法/字段。

2、禁止修改方法的参数（类型、数量、顺序）、返回值类型、访问修饰符（如public→protected）。

3、禁止修改常量值（如ERROR\_CODE\_INIT\_FAILED从1001改为2001）。

代码示例：

```kotlin
// V1.0 API
fun pay(orderId: String, callback: PayCallback)
// V1.1 新增API（兼容）
fun pay(orderId: String, callback: PayCallback, amount: String)
// 禁止V1.1修改原有API（不兼容）
fun pay(orderId: String, amount: String, callback: PayCallback) // 错误：参数顺序变更
```

1.3、废弃API的优雅处理

若需淘汰旧API，需经历“标记废弃→提供替代方案→主版本删除”三步。

1、用@Deprecated注解标记，并添加注释说明替代方案。

2、保留旧API的实现，内部转发到新API，保证功能可用。

3、主版本升级时再删除废弃API。

代码示例：

```kotlin
/**
* 【已废弃】请使用 pay(orderId: String, config: PayConfig, callback: PayCallback)
* @deprecated since version 1.2, use pay with PayConfig instead
*/
@Deprecated(
        message = "请使用带PayConfig的pay方法",
        replaceWith = ReplaceWith("pay(orderId, PayConfig(), callback)")
)
fun pay(orderId: String, callback: PayCallback) {
    // 内部转发到新API，保证兼容
    pay(orderId, PayConfig(), callback)
}

// 新API
fun pay(orderId: String, config: PayConfig, callback: PayCallback) {
    // 核心逻辑
}
```

1.4、配置兼容层设计

新增配置参数时，设置默认值，避免宿主未传新参数导致崩溃，示例：

```perl
// V1.0配置类
class PayConfig {
    var timeout = 5000
}

// V1.1新增参数（设置默认值，兼容）
class PayConfig {
    var timeout = 5000
    var enableRiskCheck = true // 默认开启，宿主无需修改代码
}
```

1.5、兼容测试

1、每次SDK升级后，用老版本的宿主Demo工程测试，确保编译、运行无异常。

2、提供“兼容清单”，明确新版本兼容的宿主最低SDK版本、依赖版本。

1.6、文档提前告知

发布新版本前，在Changelog中明确说明“兼容变更”，对不兼容变更（主版本），提供“迁移指南”。

### 3.5、如何设计SDK的错误码与异常返回体系？

SDK的错误码和异常体系是“问题排查的关键”，设计不当会导致开发者无法定位问题，核心思路是“分类清晰、语义明确、结构化返回、文档齐全”：

一、错误码设计

错误码分类（分层设计）：按“通用→系统→业务”分层，便于定位问题类型，推荐格式：模块码(2位)+错误类型码(2位)+具体错误码(2位)（共6位），或简化为3位（通用场景），示例：

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/06-100001899.png)

二、错误码规范

1、错误码唯一，不重复、不冲突。

2、错误码语义固定，不随版本变更。

3、新增错误码追加到对应分类末尾，不修改已有错误码。

4、提供错误码对照表（文档），包含“错误码、含义、排查建议”。

代码示例（常量定义）：

```kotlin
object ErrorCode {
// 通用错误
   const val INIT_FAILED = 100 // 初始化失败
   const val PARAM_ERROR = 101 // 参数错误
   const val NOT_INIT = 102 // 未初始化
// 系统错误
   const val NETWORK_ERROR = 200 // 网络异常
   const val PERMISSION_DENIED = 201 // 权限拒绝
   const val SDK_VERSION_LOW = 202 // SDK版本过低
// 业务错误（支付）
   const val ORDER_INVALID = 300 // 订单无效
   const val PAY_TIMEOUT = 301 // 支付超时
   const val BALANCE_NOT_ENOUGH = 302 // 余额不足
}
```

三、异常返回体系设计

自定义异常类，封装错误码和信息：避免直接抛出RuntimeException，自定义SDK专属异常类，携带错误码和详细信息，便于宿主捕获和处理，示例：

```kotlin
open class SdkException(val errorCode: Int, errorMsg: String, cause: Throwable? = null) : Exception(errorMsg, cause) {

        // 可选：添加错误信息本地化方法
      fun getLocalizedErrorMsg(context: Context): String {
        return context.getString(R.string.sdk_error_$errorCode, errorMsg)
      }
}

// 业务异常（如支付）
class PayException(errorCode: Int, errorMsg: String, cause: Throwable? = null) : SdkException(errorCode, errorMsg, cause)
```

四、异常不“裸抛”，优先回调返回

SDK内部异常（如网络请求失败）优先通过回调的onFail返回错误码/信息，而非直接抛给宿主（避免宿主未捕获导致崩溃），仅对“致命错误”（如未初始化调用功能）抛异常。

五、错误信息结构化

回调返回的错误信息需包含“错误码+错误描述+排查建议（可选）”，而非仅返回“失败”，代码示例：

```javascript
// 错误信息返回示例
callback.onFail(
    errorCode = ErrorCode.NETWORK_ERROR,
    errorMsg = "网络连接失败，请检查网络状态；排查建议：1. 确认设备联网 2. 检查防火墙配置"
)
```

六、日志关联错误码

SDK内部日志需打印错误码，便于开发者通过日志快速定位问题，代码示例：

SdkLog.e("支付失败，错误码：${ErrorCode.ORDER\_INVALID}，原因：$errorMsg")

七、错误码文档化

在SDK接入文档中提供完整的错误码对照表，包含：

```
1、错误码数值。
2、错误含义。
3、常见原因。
4、排查/解决方法。
```

### 3.6、哪些类、方法、字段需要对外暴露，哪些必须隐藏？

核心原则：最小暴露原则，仅暴露“宿主必须使用的内容”，其余全部隐藏，减少兼容风险和接入复杂度。

一、必须对外暴露的内容

SDK入口类：全局单例类（如PaySDK/MapSDK），包含初始化、核心功能调用方法。

对外API接口：回调/监听接口（如PayCallback/InitCallback）。

数据模型类：回调返回的结果类（如PayResult/UserInfo）、配置类（如PayConfig）。

常量类（必要）：通用错误码、枚举（如Environment.PRODUCTION/Environment.TEST）。

异常类：自定义异常（如SdkException/PayException），便于宿主捕获。

二、必须隐藏的内容

内部实现类：工具类（如SdkHttp/SdkEncrypt）、中间态类（如OrderParser/NetworkManager）。

内部方法/字段：

1、功能实现的私有方法（如parseOrderJson()/checkSign()）

2、内部状态字段（如mIsInitialized/mNetworkClient）

3、第三方库依赖的类（如OkHttp/Gson的内部调用）。

4、测试类/调试类：仅用于SDK开发测试的类（如TestPayUtils）。

5、临时类/废弃类：未稳定的功能类、已标记废弃的类。

三、实现“暴露/隐藏”的具体方式

访问修饰符控制（核心）：对外暴露：仅用public，内部隐藏：private（类内）、protected（子类）、internal（Kotlin，同模块可见）、默认访问修饰符（Java，同包可见）。

包隔离：对外类放在com.xxx.sdk根包下，内部类放在com.xxx.sdk.internal/com.xxx.sdk.core子包下，且对外隐藏。

Proguard/R8混淆（发布阶段）：混淆规则中明确保留对外类/方法，混淆内部类/方法，进一步隐藏实现细节，代码示例：

```perl
# 保留对外入口类
-keep public class com.xxx.sdk.PaySDK {
   public static <methods>;
}
# 保留对外回调接口
-keep public interface com.xxx.sdk.callback.PayCallback {
   public <methods>;
}
# 保留对外数据模型
-keep public class com.xxx.sdk.model.PayResult {
   public <fields>;
   public <methods>;
}
# 混淆内部类
-dontkeep class com.xxx.sdk.internal.** { *; }
```

### 3.7、如何避免SDK API过度设计与冗余？

过度设计的SDK API会导致“接入复杂、学习成本高、维护困难”，核心思路是“聚焦核心场景、遵循YAGNI原则、简化接口”。

一、核心规避措施

遵循YAGNI原则：“You Aren't Gonna Need It”，不要为“可能需要”的功能设计API，仅实现“当前必须”的功能，例如：支付SDK初期仅支持微信/支付宝支付，无需提前设计“数字人民币/银行卡支付”的API，待需要时再新增。

单一职责，避免大而全的API：一个方法仅做一件事，避免“万能方法”，代码示例：

```kotlin
// 反例（过度设计）
fun operateOrder(orderId: String, type: Int, params: Map<String, Any>): Any? {
    // type=1：创建订单；type=2：查询订单；type=3：取消订单
}

// 推荐（单一职责）
fun createOrder(amount: String): String // 创建订单，返回orderId
fun queryOrder(orderId: String): OrderResult // 查询订单
fun cancelOrder(orderId: String): Boolean // 取消订单
```

精简参数，避免参数爆炸：超过3个参数时，封装为配置类（如PayConfig），非必要参数设置默认值，避免方法重载过多，代码示例：

```kotlin
// 反例（参数冗余）
fun pay(orderId: String, appKey: String, logEnable: Boolean, timeout: Int, callback: PayCallback)

// 推荐（参数精简）
fun pay(orderId: String, config: PayConfig = PayConfig(), callback: PayCallback)
```

合并相似API，避免重复：功能相似的API合并为一个，通过参数区分场景，而非新增多个方法，代码示例：

```kotlin
// 反例（重复API）
fun payWithWechat(orderId: String, callback: PayCallback)
fun payWithAlipay(orderId: String, callback: PayCallback)

// 推荐（合并）
fun pay(orderId: String, payType: PayType, callback: PayCallback)
enum class PayType {
    WECHAT, ALIPAY
}
```

迭代式设计，逐步完善API：初期发布“最小可用API集”，仅覆盖核心场景，后续根据用户反馈，逐步新增API，而非一次性设计所有功能。

避免过度抽象：不要为了“扩展性”设计多层抽象接口，仅在确有必要时抽象，例如：初期支付SDK无需设计IPay/AbstractPay/PayFactory等多层结构，直接用PaySDK单例即可，待需要支持多支付渠道时再抽象。

聚焦核心用户场景：设计API前明确“80%的开发者会用80%的功能”，优先设计核心场景的API，边缘场景的API可作为“进阶功能”延后设计。

### 3.8、API设计与封装总结

1、SDK对外API设计的核心是“易用、一致、稳定、安全”，需严格遵循命名、参数、注释规范，贴合开发者直觉。

2、初始化入口需做到“单一、精简、异步、安全”，优先用Application Context，防重复初始化。

3、异步回调需切换到主线程、弱引用持有、区分成功/失败/取消场景，避免内存泄漏和崩溃。

4、API向前兼容的核心是“不删不改旧API，废弃API需标注并提供替代方案”，遵循语义化版本。

5、错误码需分层分类、语义明确，异常需封装为自定义类，优先通过回调返回而非裸抛。

6、API暴露遵循“最小原则”，仅暴露必要的入口类、回调、数据模型，内部实现通过修饰符/包隔离/混淆隐藏。

7、避免API过度设计需遵循YAGNI原则，精简参数、合并相似API、聚焦核心场景，迭代式完善。

## 四、Context与生命周期管理篇

### 4.1、SDK中如何正确使用Context，避免内存泄漏？

Context分为Application Context（生命周期与App进程一致）和Activity/Fragment Context（生命周期与页面一致），SDK中使用Context的核心原则是“按需选择、弱引用持有、及时释放”，具体正确用法和避坑措施如下。

一、核心正确用法

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/07-100001901.png)

二、避免内存泄漏的关键措施

优先使用Application Context：SDK内部接收到宿主传递的Context后，优先转换为Application Context（而非直接使用Activity Context），仅在必须时保留Activity Context（如启动页面），代码示例：

```kotlin
object SdkManager {
    private lateinit var appContext: Context // 仅持有Application Context

    fun init(context: Context) {
        // 强制转换为Application Context，避免持有Activity
        this.appContext = context.applicationContext
    }

    // 对外提供全局上下文（只读）
    fun getAppContext(): Context = appContext
}
```

禁止静态持有Context：

反例（绝对禁止）：

```java
// 错误：静态变量持有Activity Context，页面销毁后无法释放，导致内存泄漏
private static Context mContext = activity;
```

若必须临时持有Activity Context（如带UI场景），需用WeakReference弱引用：

```kotlin
class UISdk {
    // 弱引用持有Activity Context
    private var activityRef: WeakReference<Activity>? = null

    fun attachActivity(activity: Activity) {
        this.activityRef = WeakReference(activity)
    }

    // 使用时先判空
    fun showDialog() {
        val activity = activityRef?.get()
        if (activity != null && !activity.isFinishing && !activity.isDestroyed) {
            AlertDialog.Builder(activity).setMessage("SDK弹窗").show()
        }
    }

    // 宿主页面销毁时主动释放
    fun detachActivity() {
        activityRef?.clear()
        activityRef = null
    }
}
```

及时释放Context相关引用：提供detach/release方法，让宿主在页面销毁（如onDestroy）时主动释放SDK中的Context引用：

```kotlin
// 宿主Activity中调用
override fun onDestroy() {
    super.onDestroy()
    UISdk.detachActivity() // 释放SDK中的Activity引用
}
```

校验Context有效性：使用Context前，校验其是否有效（避免使用已销毁的Activity Context）：

```kotlin
fun isContextValid(context: Context): Boolean {
    if (context is Activity) {
        // 校验Activity是否已销毁/正在销毁
        return !context.isFinishing && !context.isDestroyed
    }
    // Application Context始终有效
    return true
}
```

避免Context透传到非生命周期组件：如将Context传递给子线程、单例工具类，若必须传递，仅传Application Context，且用弱引用。

### 4.2、为什么SDK不建议强持有Long Life Context？

“Long Life Context”通常指生命周期与App进程一致的Context（核心是Application Context，也包括被静态持有、导致生命周期被拉长的Activity Context），SDK不建议强持有这类Context的核心原因如下。

一、内存泄漏风险（最核心）

1、若强持有的是“伪装成Long Life”的Activity Context（如静态变量持有Activity）：Activity页面销毁后，GC无法回收该Activity实例（因为SDK还持有强引用），导致Activity及其所有关联对象（View、Bitmap、资源）都无法释放，引发内存泄漏，最终可能导致OOM。

2、即使强持有的是Application Context：若SDK长期持有且未释放，会导致SDK核心对象（如网络连接池、线程池）与App进程绑定，宿主无法按需释放SDK资源（如用户退出功能模块后，SDK仍占用内存）。

二、Context功能限制导致异常

Application Context是“全局上下文”，不具备页面相关的能力，若SDK强持有它并用于页面操作，会直接崩溃：

1、用Application Context启动Activity（未加FLAG\_ACTIVITY\_NEW\_TASK）：抛出

```cs
android.util.AndroidRuntimeException: Calling startActivity() from outside of an Activity context requires the FLAG_ACTIVITY_NEW_TASK flag
```

2、用Application Context创建Dialog/PopupWindow：抛出

```sql
android.view.WindowManager$BadTokenException: Unable to add window -- token null is not valid; is your activity running?
```

三、宿主进程状态异常影响

强持有Application Context会让SDK逻辑与宿主进程强绑定：

1、宿主进程因内存不足被系统回收后重启，SDK持有的Context可能变为“无效上下文”（僵尸对象），后续调用SDK方法会抛出NullPointerException或IllegalStateException。

2、若宿主多进程运行，Application Context的进程与SDK期望的进程不一致，会导致SDK功能异常（如数据存储到错误进程的SharedPreferences）。

四、增加宿主接入复杂度

强持有Long Life Context会要求宿主保证Context的“全程有效性”，若宿主因业务需要销毁相关上下文（如多进程切换），SDK会直接异常，降低SDK的兼容性。

### 4.3、SDK如何监听并适配宿主Activity/Fragment生命周期？

SDK需感知宿主页面的生命周期（如Activity的onCreate/onDestroy），才能做到“页面销毁时停止SDK逻辑、释放资源”，核心方案是基于Jetpack Lifecycle（官方推荐，最低兼容到Android 4.0），其次是自定义生命周期回调，具体实现如下。

一、基于Jetpack Lifecycle（最优）

Lifecycle是Android官方的生命周期感知组件，无需宿主手动传递生命周期状态，SDK可自动监听，步骤如下。

步骤一：SDK中依赖Lifecycle库（需兼容宿主是否引入，建议SDK内置轻量版或要求宿主依赖）

```javascript
// SDK的build.gradle
implementation "androidx.lifecycle:lifecycle-common:2.6.2"
implementation "androidx.lifecycle:lifecycle-runtime:2.6.2"
```

步骤二：SDK实现LifecycleObserver接口，定义生命周期回调

```kotlin
class SdkLifecycleObserver : LifecycleObserver {
     // 监听Activity onCreate
     @OnLifecycleEvent(Lifecycle.Event.ON_CREATE)
     fun onActivityCreate(owner: LifecycleOwner) {
         // SDK初始化页面相关逻辑（如初始化地图渲染、绑定视图）
         initPageResource(owner as Activity)
     }

     // 监听Activity onDestroy
     @OnLifecycleEvent(Lifecycle.Event.ON_DESTROY)
     fun onActivityDestroy(owner: LifecycleOwner) {
         // 释放页面相关资源（如停止定位、取消回调、释放Bitmap）
         releasePageResource(owner as Activity)
     }

     // 可选：监听其他生命周期（ON_START/ON_STOP/ON_RESUME/ON_PAUSE）
     @OnLifecycleEvent(Lifecycle.Event.ON_STOP)
     fun onActivityStop(owner: LifecycleOwner) {
         // 暂停SDK页面相关逻辑（如暂停视频播放、停止动画）
     }
}
```

步骤三：宿主绑定LifecycleObserver（SDK提供简洁接口，让宿主一键绑定）

```kotlin
// SDK对外暴露的绑定方法
object UISdk {
    fun bindLifecycle(activity: Activity) {
        // 将SDK的生命周期观察者绑定到宿主Activity
        activity.lifecycle.addObserver(SdkLifecycleObserver())
    }
}

// 宿主Activity中调用（接入成本极低）
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        UISdk.bindLifecycle(this) // 绑定生命周期
    }
}
```

二、自定义生命周期回调（兼容无Lifecycle的场景）

若宿主未接入AndroidX，SDK可提供自定义回调接口，让宿主在页面生命周期方法中主动调用：

```kotlin
// SDK定义生命周期回调接口
interface SdkActivityLifecycleCallback {
    fun onActivityCreate(activity: Activity)
    fun onActivityStart(activity: Activity)
    fun onActivityStop(activity: Activity)
    fun onActivityDestroy(activity: Activity)
}

// SDK对外暴露设置方法
object UISdk {
    private var lifecycleCallback: SdkActivityLifecycleCallback? = null

    fun setActivityLifecycleCallback(callback: SdkActivityLifecycleCallback) {
        this.lifecycleCallback = callback
    }
}

// 宿主Activity中主动调用
class MainActivity : Activity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        UISdk.setActivityLifecycleCallback(object : SdkActivityLifecycleCallback {
            override fun onActivityCreate(activity: Activity) {
                // 宿主传递生命周期状态给SDK
            }

            override fun onActivityDestroy(activity: Activity) {
                // 宿主传递销毁状态
            }

            // 实现其他方法...
        })
    }
}
```

三、关键注意事项

1、监听生命周期后，需在ON\_DESTROY/onActivityDestroy中释放所有页面相关资源（如回调、线程、Bitmap、传感器）。

2、避免在ON\_DESTROY中执行耗时操作（如网络请求），防止阻塞页面销毁。

3、用弱引用持有LifecycleOwner（Activity/Fragment），避免内存泄漏。

### 4.4、无Activity依赖的SDK如何处理页面相关逻辑？

无Activity依赖的SDK（如纯后台运行的推送、统计SDK）需处理页面相关逻辑（如启动页面、弹弹窗）时，核心思路是“借助Application Context+系统标记，或委托宿主处理”，具体方案如下。

一、启动Activity：Application Context + FLAG\_ACTIVITY\_NEW\_TASK

用Application Context启动Activity时，必须添加Intent.FLAG\_ACTIVITY\_NEW\_TASK标记（否则崩溃），示例：

```kotlin
fun startSdkPage(context: Context) {
    val intent = Intent(context, SdkInnerActivity::class.java)
    // 关键：添加NEW_TASK标记，适配Application Context
    intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK
    // 校验Context有效性
    if (isContextValid(context)) {
        context.startActivity(intent)
    }
}
```

注意事项：

1、该方式启动的Activity会创建新的任务栈，可能不符合宿主的页面导航逻辑，需在文档中告知宿主。

2、避免频繁用此方式启动页面，优先让宿主主动调用SDK的页面启动接口。

二、弹窗/浮窗类逻辑：降级处理或委托宿主

弹窗降级：Application Context无法直接弹Dialog，可降级为通知（Notification）。

```kotlin
fun showTip(context: Context, msg: String) {
    if (context is Activity && isContextValid(context)) {
        // 有Activity Context，弹Dialog
        AlertDialog.Builder(context).setMessage(msg).show()
    } else {
        // 无Activity Context，弹通知
        val notification = NotificationCompat.Builder(context, "SDK_CHANNEL_ID")
            .setContentTitle("SDK提示")
            .setContentText(msg)
            .setSmallIcon(R.drawable.sdk_ic_notification)
            .build()
        val notificationManager = context.getSystemService(NotificationManager::class.java)
        notificationManager.notify(1, notification)
    }
}
```

悬浮窗（需权限）：若需全局弹窗，可申请SYSTEM\_ALERT\_WINDOW权限，用Application Context创建悬浮窗（需适配Android 6.0+权限申请）。

委托宿主：将弹窗逻辑通过回调交给宿主处理，SDK仅传递内容，由宿主决定如何展示。

```kotlin
// SDK定义回调
interface SdkTipCallback {
    fun showTip(msg: String)
}

// 宿主实现回调（用自身Activity弹Dialog）
SdkManager.setTipCallback { msg ->
    AlertDialog.Builder(this@MainActivity).setMessage(msg).show()
}
```

三、页面回调逻辑：通过全局事件总线/广播

SDK需接收页面相关回调（如页面跳转完成），但无Activity依赖时，可通过LocalBroadcastManager或EventBus实现：

```kotlin
// SDK发送全局事件
fun sendPageEvent(eventName: String) {
    val intent = Intent(eventName)
    LocalBroadcastManager.getInstance(SdkManager.getAppContext()).sendBroadcast(intent)
}

// 宿主接收事件并处理页面逻辑
class MainActivity : Activity() {
    private val receiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context?, intent: Intent?) {
            // 处理SDK的页面事件
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        LocalBroadcastManager.getInstance(this).registerReceiver(
            receiver,
            IntentFilter("SDK_PAGE_EVENT")
        )
    }
}
```

### 4.5、SDK如何避免因宿主生命周期异常导致的崩溃？

宿主生命周期异常（如Activity提前销毁、进程被回收、生命周期方法执行顺序异常）是SDK崩溃的高频原因，核心规避措施是“校验、容错、降级、解耦”：

一、严格校验生命周期状态

所有依赖宿主生命周期的操作前，先校验状态是否有效：

```kotlin
// 通用校验方法
fun isActivityAvailable(activity: Activity?): Boolean {
    return activity != null
            && !activity.isFinishing
            && !activity.isDestroyed
            && activity.lifecycle.currentState.isAtLeast(Lifecycle.State.CREATED)
}
// 使用前校验
fun updateUI(activity: Activity) {
    if (!isActivityAvailable(activity)) {
        SdkLog.w("Activity已销毁，跳过UI更新")
        return // 不执行后续逻辑，避免崩溃
    }
    // 正常更新UI
}
```

二、捕获生命周期相关异常

对页面操作、资源访问等高频崩溃点，添加异常捕获，避免SDK崩溃影响宿主。

```kotlin
fun showDialog(activity: Activity) {
    try {
        if (isActivityAvailable(activity)) {
            AlertDialog.Builder(activity).show()
        }
    } catch (e: Exception) {
        // 捕获所有可能的异常（如BadTokenException、NullPointerException）
        SdkLog.e("弹窗展示失败", e)
        // 降级处理：弹通知
        showNotification(activity.applicationContext, "操作提示")
    }
}
```

三、弱引用解耦宿主生命周期

所有持有宿主Activity/Fragment的地方，均使用WeakReference弱引用，即使宿主生命周期异常，也不会导致内存泄漏或空指针崩溃：

```kotlin
class SdkPageManager {
    // 弱引用持有Activity
    private var currentActivity: WeakReference<Activity>? = null

    fun attach(activity: Activity) {
        currentActivity = WeakReference(activity)
    }

    fun doAction() {
        // 使用时先判空，再校验状态
        val activity = currentActivity?.get()
        if (isActivityAvailable(activity)) {
            // 执行逻辑
        } else {
            // 降级处理
        }
    }
}
```

四、不依赖宿主特定生命周期回调

避免假设宿主的生命周期执行顺序（如假设onResume一定在onCreate后执行），SDK逻辑需“无状态化”，每个操作独立，不依赖前序生命周期回调的执行结果。

五、监听宿主进程状态

通过ActivityManager监听宿主进程是否在前台，进程异常时暂停SDK核心逻辑：

```kotlin
fun isAppInForeground(context: Context): Boolean {
    val activityManager = context.getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager
    val runningAppProcesses = activityManager.runningAppProcesses ?: return false
    for (process in runningAppProcesses) {
        if (process.processName == context.packageName && process.importance == ActivityManager.RunningAppProcessInfo.IMPORTANCE_FOREGROUND) {
            return true
        }
    }
    return false
}
// SDK核心逻辑中判断
fun executeCoreLogic() {
    if (!isAppInForeground(SdkManager.getAppContext())) {
        SdkLog.w("App在后台，暂停SDK核心逻辑")
        return
    }
    // 执行核心逻辑
}
```

六、资源访问降级

当宿主生命周期异常导致资源访问失败（如布局加载失败），提供默认资源或跳过操作：

```kotlin
fun loadLayout(context: Context): View? {
    return try {
        LayoutInflater.from(context).inflate(R.layout.sdk_layout, null)
    } catch (e: Exception) {
        SdkLog.e("布局加载失败", e)
        // 返回默认View
        TextView(context).apply { text = "加载失败" }
    }
}
```

### 4.6、跨页面使用的SDK如何管理生命周期关联对象？

跨页面SDK（如地图SDK、播放器SDK，需在多个Activity中使用）的核心问题是“对象的生命周期需跨页面延续，但又不能泄漏”，核心管理方案如下。

方案一：Application级别的全局管理器（核心）

创建与Application生命周期绑定的单例管理器，统一管理跨页面对象（如地图实例、播放器实例），代码示例：

```kotlin
// 全局对象管理器（单例，与Application生命周期一致）
object SdkObjectManager {
    private val objectMap = HashMap<String, Any>() // 存储跨页面对象
    private lateinit var appContext: Context

    fun init(context: Context) {
        this.appContext = context.applicationContext
    }

    // 存储对象（关联唯一标识，如页面ID/用户ID）
    fun putObject(key: String, obj: Any) {
        objectMap[key] = obj
    }

    // 获取对象（使用前校验有效性）
    fun <T> getObject(key: String): T? {
        return objectMap[key] as? T
    }

    // 主动释放对象（宿主退出功能模块时调用）
    fun releaseObject(key: String) {
        objectMap.remove(key)
    }

    // 应用退出时释放所有对象（监听Application生命周期）
    fun releaseAll() {
        objectMap.clear()
    }
}
// 宿主跨页面使用
// Activity A中存储对象
SdkObjectManager.putObject("MAP_INSTANCE", mapInstance)
// Activity B中获取对象
val mapInstance = SdkObjectManager.getObject<MapInstance>("MAP_INSTANCE")
// 退出功能模块时释放
SdkObjectManager.releaseObject("MAP_INSTANCE")
```

方案二：基于LifecycleService管理后台对象

若SDK需在后台跨页面运行（如音频播放、定位），可使用LifecycleService（生命周期感知的Service），将核心对象与Service生命周期绑定：

```kotlin
// SDK内置LifecycleService
class SdkBackgroundService : LifecycleService() {
    private lateinit var locationManager: LocationManager

    override fun onCreate() {
        super.onCreate()
        // 初始化跨页面对象
        locationManager = LocationManager(applicationContext)
    }

    override fun onDestroy() {
        super.onDestroy()
        // 释放对象
        locationManager.stop()
    }

    // 对外提供对象访问接口
    fun getLocationManager(): LocationManager = locationManager
}
// 宿主启动Service（跨页面保持对象存活）
val intent = Intent(context, SdkBackgroundService::class.java)
ContextCompat.startForegroundService(context, intent)
```

方案三：ViewModel + 宿主共享（带UI SDK）

若SDK与宿主页面强关联，可借助ViewModel（生命周期跨页面重建）管理对象，由宿主持有ViewModel，SDK通过ViewModel获取对象：

```kotlin
// 宿主定义ViewModel
class SdkViewModel : ViewModel() {
    val playerInstance = PlayerManager() // 跨页面存活的对象

    override fun onCleared() {
        super.onCleared()
        // ViewModel销毁时释放对象
        playerInstance.release()
    }
}
// 宿主Activity A中初始化
val viewModel = ViewModelProvider(this)[SdkViewModel::class.java]
SdkManager.attachPlayer(viewModel.playerInstance)
// 宿主Activity B中复用
val viewModel = ViewModelProvider(this)[SdkViewModel::class.java]
SdkManager.attachPlayer(viewModel.playerInstance)
```

二、关键管理原则

唯一标识绑定：每个跨页面对象绑定唯一标识（如用户ID、功能模块ID），避免对象冲突。

主动释放机制：提供release/destroy方法，让宿主在退出功能模块时主动释放对象。

弱引用兜底：若对象需关联页面，用弱引用持有页面，避免泄漏。

状态持久化：跨页面对象的关键状态（如播放进度、地图缩放级别）持久化到SharedPreferences/数据库，页面重建后恢复状态。

### 4.7、Context与生命周期管理总结

1、SDK使用Context的核心是“优先Application Context、弱引用持有Activity Context、及时释放”，禁止静态强持有短生命周期Context。

2、监听宿主生命周期优先用Jetpack Lifecycle，无AndroidX时用自定义回调，核心是在页面销毁时释放资源。

3、无Activity依赖的SDK处理页面逻辑，可通过“NEW\_TASK启动Activity、通知降级、委托宿主”实现。

4、避免宿主生命周期异常崩溃的关键是“校验状态、捕获异常、弱引用解耦、降级处理”。

5、跨页面对象管理可通过“Application全局管理器、LifecycleService、ViewModel”实现，核心是“跨页面存活+可主动释放”。

## 五、资源与组件开发篇

### 5.1、SDK中如何使用布局、图片、字符串等资源？

SDK中使用资源的方式与普通Android项目一致，但需兼顾“资源隔离”和“上下文有效性”，核心步骤和注意事项如下。

一、资源存放规范（SDK工程内）

SDK工程的资源需放在src/main/res目录下，与普通项目结构一致：

```perl
sdk-module/
└── src/
    └── main/
        ├── res/
        │   ├── layout/       // 布局资源（如sdk_pay_layout.xml）
        │   ├── drawable/     // 图片资源（如sdk_ic_pay.png）
        │   ├── values/       // 字符串/颜色/尺寸（strings.xml/colors.xml/dimens.xml）
        │   ├── mipmap/       // 图标（避免占用宿主mipmap，优先用drawable）
        │   └── values-zh/    // 多语言资源
        └── AndroidManifest.xml
```

二、不同类型资源的使用方法

2.1、布局资源

```cs
// 方式1：通过LayoutInflater加载（推荐）
val view = LayoutInflater.from(context).inflate(R.layout.sdk_pay_layout, null)
// 方式2：绑定到父布局
val view = LayoutInflater.from(context).inflate(R.layout.sdk_pay_layout, parent, false)
```

关键注意事项：

1\. 优先使用Application Context，避免因Activity引用导致的内存泄漏问题。

2、布局ID需使用SDK自身的R类，禁止硬编码布局ID。

3、开发时避免依赖宿主App的布局容器属性（如宽高、内边距等），保证SDK布局独立性。

2.2、图片资源

```java
// 方式1：通过R类获取（推荐）
val drawable = ContextCompat.getDrawable(context, R.drawable.sdk_ic_pay)
// 方式2：通过Resources获取（适配多渠道）
val res = context.resources
val drawable = res.getDrawable(R.drawable.sdk_ic_pay, context.theme)
```

关键注意事项：

1、必须使用ContextCompat类获取图片资源，兼容Android 5.0及以上低版本系统。

2、图片资源需提供mdpi、xhdpi、xxhdpi等多分辨率版本，适配不同屏幕密度设备。

3、禁止使用已废弃的getResources().getDrawable()方法获取图片。

2.3、字符串资源

```java
// 方式1：基础用法
val text = context.getString(R.string.sdk_pay_title)
// 方式2：带占位符的字符串
val text = context.getString(R.string.sdk_pay_amount, "100")
// 方式3：多语言适配
val locale = Locale("en")
val config = Configuration(context.resources.configuration).apply {
    setLocale(locale)
}
val res = context.createConfigurationContext(config).resources
val textEn = res.getString(R.string.sdk_pay_title)
```

关键注意事项：

1、优先通过Context获取字符串，可自动适配宿主App的语言设置。

2、所有字符串需统一定义在strings.xml文件中，杜绝硬编码文本。

3、需配套提供values-zh（中文）、values-en（英文）等多语言资源文件，满足国际化需求。

2.4、颜色/尺寸资源

```java
// 颜色获取
val color = ContextCompat.getColor(context, R.color.sdk_color_primary)
// 尺寸（dp转px）
val dp10 = context.resources.getDimension(R.dimen.sdk_dp_10)
val dp10Px = TypedValue.applyDimension(
    TypedValue.COMPLEX_UNIT_DIP,
    10f,
    context.resources.displayMetrics
)
```

关键注意事项：

1、尺寸数值需在dimen.xml中统一定义，禁止硬编码具体数值。

2、颜色建议关联主题属性（如?attr/sdk\_color\_primary），便于宿主App灵活定制。

3、尺寸转换需基于当前设备的displayMetrics，保证多设备显示效果一致。

2.5、不同类型资源的使用方法总结

资源访问核心：所有资源均通过SDK自有R类调用，禁止硬编码，保障SDK独立性和可维护性。

兼容性要求：优先使用ContextCompat系列API，适配低版本系统，禁用已废弃方法。

适配原则：兼顾内存安全（Context使用）、多设备（尺寸/图片）、多语言（字符串）适配场景。

三、核心注意事项

1、禁止直接访问宿主的资源（如host.package.R.layout.xxx），SDK需内置所有依赖的资源。

2、资源使用前校验Context有效性（避免已销毁的Activity Context导致崩溃）。

3、大图片/大布局建议懒加载，避免SDK初始化时占用过多内存。

### 5.2、如何避免SDK资源与宿主App资源冲突？

资源冲突是SDK开发的高频问题（如SDK和宿主都定义了ic\_launcher.png、layout/main.xml），核心解决思路是“资源隔离”，具体方案如下。

一、强制添加统一资源前缀（核心方案）

为SDK所有资源添加唯一前缀（如sdk\_xxx\_），从命名层面避免冲突：

布局文件：sdk\_pay\_layout.xml（而非pay\_layout.xml）。

图片资源：sdk\_ic\_pay.png（而非ic\_pay.png）。

字符串：<string name="sdk\_pay\_title">支付</string>。

颜色：<color name="sdk\_color\_primary">#FF0000</color>。

组件ID：布局中android:id="@+id/sdk\_btn\_pay"（而非@+id/btn\_pay）。

二、Gradle配置自动添加资源前缀

在SDK的build.gradle中配置resourcePrefix，强制所有资源命名必须包含指定前缀，否则编译报错。

```javascript
android {
    // 配置SDK资源前缀，避免冲突
    resourcePrefix "sdk_"

    // 其他配置...
}
```

作用：若开发者在SDK中定义了ic\_pay.png（无sdk\_前缀），编译时会提示错误，强制规范命名。

三、使用自定义Resources加载SDK私有资源

将SDK资源打包为独立的assets或res文件，通过自定义Resources加载，不与宿主的Resources合并：

```kotlin
// SDK加载私有资源（示例：从assets加载资源包）
fun getSdkResources(context: Context): Resources {
    val assetManager = AssetManager::class.java.newInstance()
    // 加载SDK内置的资源包（sdk_res.apk）
    assetManager.addAssetPath(context.filesDir.absolutePath + "/sdk_res.apk")
    return Resources(
        assetManager,
        context.resources.displayMetrics,
        context.resources.configuration
    )
}

// 使用私有资源
val sdkRes = getSdkResources(context)
val drawable = sdkRes.getDrawable(R.drawable.sdk_ic_pay)
```

适用场景：需要完全隔离资源的核心SDK（如地图、支付SDK）。

四、避免使用系统通用资源名

禁止使用Android系统默认的资源名（如ic\_launcher、main、action\_bar），这类名称极易与宿主冲突。

五、利用AAR资源合并规则规避冲突

SDK打包为AAR后，宿主集成时的资源合并规则为：宿主资源覆盖SDK同名资源（若冲突），因此：

1、非核心资源（如文案）可允许宿主覆盖。

2、核心资源（如关键布局）需通过前缀+自定义Resources确保不被覆盖。

### 5.3、SDK中如何定义与使用Activity、Service、Receiver、Provider？

SDK中的四大组件分为“内部组件”（仅SDK自身使用，不对外暴露）和“导出组件”（允许宿主调用），定义和使用方式如下。

一、Activity（SDK内定义与使用）

定义：与普通Activity一致，放在SDK内部包名（如com.xxx.sdk.internal），按需设置exported属性：

```kotlin
// SDK内部Activity（仅SDK自身使用）
class SdkPayActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.sdk_pay_layout)
    }
}
```

注册：在SDK的AndroidManifest.xml中注册。

```javascript
<activity
     android:name="com.xxx.sdk.internal.SdkPayActivity"
     android:exported="false" <!-- 内部组件设为false，禁止外部调用 -->
     android:theme="@style/SDK.PayTheme"/>
```

使用：内部启动（SDK自身调用）：

```kotlin
fun startPayActivity(context: Context) {
      val intent = Intent(context, SdkPayActivity::class.java)
      intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK // 适配Application Context
      if (isContextValid(context)) {
          context.startActivity(intent)
      }
}
```

对外暴露（允许宿主启动）：封装为SDK接口，避免宿主直接依赖组件类：

```kotlin
// SDK对外接口
object PaySDK {
     fun startPay(context: Context, orderId: String) {
         val intent = Intent(context, SdkPayActivity::class.java)
         intent.putExtra("order_id", orderId)
         intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK
         context.startActivity(intent)
     }
}
```

二、Service（SDK内定义与使用）

定义：分为前台Service（长期运行）和后台Service（临时任务）：

```kotlin
// SDK后台Service（处理支付回调）
class SdkPayService : Service() {
    override fun onBind(intent: Intent): IBinder? = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        // 处理后台支付结果回调
        handlePayResult(intent)
        stopSelf(startId) // 任务完成后停止
        return START_NOT_STICKY
   }
}
```

注册：

```xml
<service
    android:name="com.xxx.sdk.internal.SdkPayService"
    android:exported="false"
    android:foregroundServiceType="dataSync"/> <!-- 前台Service需指定类型（Android 12+） -->
```

使用：启动Service：

```kotlin
fun startPayService(context: Context) {
     val intent = Intent(context, SdkPayService::class.java)
     ContextCompat.startForegroundService(context, intent) // 适配前台Service
}
```

绑定Service（需返回Binder）：

```kotlin
// 绑定Service示例
class SdkBinder : Binder() {
     fun getService(): SdkPayService = this@SdkPayService
}

override fun onBind(intent: Intent): IBinder {
     return SdkBinder()
}

// 宿主绑定Service（SDK封装接口）
fun bindPayService(context: Context, connection: ServiceConnection) {
     val intent = Intent(context, SdkPayService::class.java)
     context.bindService(intent, connection, Context.BIND_AUTO_CREATE)
}
```

三、BroadcastReceiver（SDK内定义与使用）

定义：分为静态注册（常驻）和动态注册（临时）：

```kotlin
// SDK动态注册的Receiver（监听网络变化）
class SdkNetworkReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context?, intent: Intent?) {
        // 处理网络变化
        if (intent?.action == ConnectivityManager.CONNECTIVITY_ACTION) {
            checkNetworkStatus(context)
        }
    }
}
```

注册：静态注册（SDKManifest.xml）：

```xml
<receiver
    android:name="com.xxx.sdk.internal.SdkPayReceiver"
    android:exported="false">
    <intent-filter>
        <action android:name="com.xxx.sdk.PAY_RESULT"/>
    </intent-filter>
</receiver>
```

动态注册（SDK代码中）：

```kotlin
fun registerNetworkReceiver(context: Context) {
     val receiver = SdkNetworkReceiver()
     val filter = IntentFilter(ConnectivityManager.CONNECTIVITY_ACTION)
     context.registerReceiver(receiver, filter)
}
```

使用：发送广播（SDK内部）：

```kotlin
fun sendPayResultBroadcast(context: Context, success: Boolean) {
     val intent = Intent("com.xxx.sdk.PAY_RESULT")
     intent.putExtra("success", success)
     LocalBroadcastManager.getInstance(context).sendBroadcast(intent)
}
```

注意：优先使用LocalBroadcastManager（仅应用内传播，安全），避免全局广播。

四、ContentProvider（SDK内定义与使用）

ContentProvider用于SDK与宿主/其他应用共享数据，需谨慎使用（避免数据泄露）：

定义：

```kotlin
class SdkDataProvider : ContentProvider() {
    override fun onCreate(): Boolean {
        // 初始化数据库
        initDb()
        return true
    }
    override fun query(uri: Uri, projection: Array<String>?, selection: String?, selectionArgs: Array<String>?, sortOrder: String?): Cursor? {
       // 处理查询请求（仅允许宿主查询指定数据）
       return db.query(TABLE_NAME, projection, selection, selectionArgs, null, null, sortOrder)
    }
    // 实现insert/update/delete（按需）
}
```

注册：

```sql
<provider
    android:name="com.xxx.sdk.internal.SdkDataProvider"
    android:authorities="com.xxx.sdk.dataprovider" <!-- 唯一authority -->
    android:exported="true" <!-- 需对外共享时设为true -->
    android:permission="com.xxx.sdk.READ_DATA"/> <!-- 访问权限 -->
```

使用：

```kotlin
// 宿主查询SDK数据（SDK提供封装接口）
fun querySdkData(context: Context, userId: String): Cursor? {
    val uri = Uri.parse("content://com.xxx.sdk.dataprovider/user")
    return context.contentResolver.query(
        uri,
        null,
        "user_id=?",
        arrayOf(userId),
        null
    )
}
```

### 5.4、SDK导出四大组件需要注意哪些配置与权限？

“导出组件”指允许宿主/外部应用调用的组件（android:exported="true"），需严格配置权限和属性，避免安全漏洞，具体要求如下。

一、核心配置：android:exported（Android 12+强制）

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/08-100001903.png)

二、分组件导出配置与权限要求

2.1、Activity

关键配置：（AndroidManifest.xml）

```xml
<activity
    android:name="com.xxx.sdk.SdkPayActivity"
    android:exported="true">
    <!-- 限制Intent过滤，仅响应指定Action -->
    <intent-filter>
        <action android:name="com.xxx.sdk.ACTION_PAY"/>
        <category android:name="android.intent.category.DEFAULT"/>
    </intent-filter>
    <!-- 访问权限 -->
    <permission android:name="com.xxx.sdk.LAUNCH_PAY_ACTIVITY"
        android:protectionLevel="normal"/>
    <uses-permission android:name="com.xxx.sdk.LAUNCH_PAY_ACTIVITY"/>
</activity>
```

权限要求：

1、需为Activity定义专属自定义权限（示例：com.xxx.sdk.LAUNCH\_PAY\_ACTIVITY）。

2、宿主应用必须声明<uses-permission>标签，才能启动该Activity。

3、权限保护级别建议设为normal（普通权限）或signature（仅同签名应用可访问）。

安全注意事项：

1、禁止在无Intent过滤的情况下设置exported="true"，防止任意应用启动。

2、在Activity内部校验调用者包名，非授权宿主直接关闭Activity：

if (callingPackage != "com.host.package") finish()

2.2、Service

关键配置：（AndroidManifest.xml）

```xml
<service
    android:name="com.xxx.sdk.SdkPayService"
    android:exported="true"
    android:permission="com.xxx.sdk.BIND_PAY_SERVICE">
    <!-- 绑定权限 -->
    <intent-filter>
        <action android:name="com.xxx.sdk.ACTION_BIND_PAY_SERVICE"/>
    </intent-filter>
</service>
```

权限要求：

1、通过android:permission属性定义Service的绑定权限。

2、宿主应用需声明<uses-permission android:name="com.xxx.sdk.BIND\_PAY\_SERVICE"/>，才能绑定该Service。

安全注意事项：

1、避免后台Service长期运行，减少设备资源消耗。

2、若使用前台Service，需为Android 10+设备申请FOREGROUND\_SERVICE权限。

2.3、Receiver（广播接收器）

关键配置（AndroidManifest.xml）

```xml
<receiver
    android:name="com.xxx.sdk.SdkPayReceiver"
    android:exported="true"
    android:permission="com.xxx.sdk.SEND_PAY_BROADCAST">
    <intent-filter>
        <action android:name="com.xxx.sdk.ACTION_PAY_RESULT"/>
    </intent-filter>
</receiver>
```

权限要求：

1、通过android:permission定义发送权限，仅授予该权限的应用可向此Receiver发送广播。

2、若接收系统广播（如开机广播），需申请对应系统权限（示例：RECEIVE\_BOOT\_COMPLETED）。

安全注意事项：

1、优先使用LocalBroadcastManager管理广播（无需设置exported，仅应用内可见）。

2、在onReceive方法中校验广播发送者，非授权来源直接忽略：

```kotlin
val pkg = context.packageManager.getNameForUid(callingUid)
if (pkg != "com.host.package") return
```

2.4、Provider（内容提供者）

关键配置：（AndroidManifest.xml）

```xml
<provider
    android:name="com.xxx.sdk.SdkDataProvider"
    android:authorities="com.xxx.sdk.dataprovider"
    android:exported="true"
    android:readPermission="com.xxx.sdk.READ_DATA"
    android:writePermission="com.xxx.sdk.WRITE_DATA"/>
```

权限要求：

1、拆分读写权限（readPermission/writePermission），精细化控制访问权限。

2、权限保护级别建议设为signature，仅同签名应用可访问。

3、宿主应用需声明对应读写权限，才能操作Provider中的数据。

安全注意事项：

1、禁止通过Provider暴露敏感数据（如用户手机号、token、支付信息等）。

2、严格校验传入的Uri和查询参数，防止SQL注入攻击。

3、authorities属性需保证唯一（建议格式：反向域名+SDK标识），避免与其他应用冲突。

2.5、分组件导出配置与权限要求总结

1、所有导出组件（exported="true"）必须配置专属权限，禁止无权限限制的暴露。

2、核心安全手段：校验调用者/发送者身份、拆分权限、限制Intent过滤范围。

3、敏感组件（如Provider）优先采用signature级权限，仅开放给可信的同签名宿主应用。

三、通用安全原则

最小权限原则：仅导出必要的组件，非核心组件一律设为exported=false。

权限校验：导出组件必须绑定自定义权限，避免任意应用调用。

调用者校验：在组件中校验调用者的包名/签名（如仅允许指定宿主包名调用）。

数据校验：接收宿主传递的参数（如Intent Extra）时严格校验，避免恶意参数导致崩溃/注入。

### 5.5、带UI的SDK如何做到主题与样式可被宿主定制？

带UI的SDK需支持宿主定制主题/样式（如颜色、字体、圆角），核心思路是“定义可覆盖的样式属性 + 暴露配置接口”，具体实现如下。

一、定义SDK专属的样式属性（核心）

在SDK的res/values/attrs.xml中定义可定制的属性，避免直接使用硬编码的颜色/尺寸：

```xml
<!-- SDK可定制的属性 -->
<resources>
    <!-- 支付按钮属性 -->
    <attr name="sdkPayButtonColor" format="color"/>
    <attr name="sdkPayButtonTextColor" format="color"/>
    <attr name="sdkPayButtonRadius" format="dimension"/>
    <attr name="sdkPayButtonTextSize" format="dimension"/>

    <!-- SDK主题属性（整合所有可定制属性） -->
    <declare-styleable name="SDKPayTheme">
        <attr name="sdkPayButtonColor"/>
        <attr name="sdkPayButtonTextColor"/>
        <attr name="sdkPayButtonRadius"/>
        <attr name="sdkPayButtonTextSize"/>
    </declare-styleable>
</resources>
```

二、SDK内部使用样式属性（而非硬编码）

在SDK的布局/样式中引用自定义属性，而非直接指定颜色/尺寸：

```javascript
<!-- SDK的支付按钮布局 -->
<Button
    android:id="@+id/sdk_btn_pay"
    android:layout_width="match_parent"
    android:layout_height="48dp"
    <!-- 使用自定义属性 -->
    android:background="?attr/sdkPayButtonColor"
    android:textColor="?attr/sdkPayButtonTextColor"
    android:textSize="?attr/sdkPayButtonTextSize"
    android:radius="?attr/sdkPayButtonRadius"/>

<!-- SDK默认主题（提供默认值） -->
<style name="SDK.PayTheme" parent="Theme.AppCompat.Light">
    <item name="sdkPayButtonColor">#FF0000</item>
    <item name="sdkPayButtonTextColor">#FFFFFF</item>
    <item name="sdkPayButtonRadius">8dp</item>
    <item name="sdkPayButtonTextSize">16sp</item>
</style>
```

三、允许宿主覆盖样式属性

宿主只需在自身的styles.xml中定义同名属性，即可覆盖SDK的默认样式：

```xml
<!-- 宿主覆盖SDK样式 -->
<style name="AppTheme" parent="Theme.AppCompat.Light.NoActionBar">
    <!-- 覆盖SDK支付按钮属性 -->
    <item name="sdkPayButtonColor">#00FF00</item>
    <item name="sdkPayButtonTextColor">#000000</item>
    <item name="sdkPayButtonRadius">16dp</item>
</style>
```

四、暴露样式配置接口（进阶）

对复杂样式（如动态修改颜色、字体），SDK提供接口让宿主动态配置：

```kotlin
// SDK提供样式配置类
class SdkPayStyleConfig {
    var buttonColor: Int = Color.RED // 默认值
    var buttonTextColor: Int = Color.WHITE
    var buttonRadius: Float = 8f // dp

    // 转换dp为px
    fun getButtonRadiusPx(context: Context): Float {
        return TypedValue.applyDimension(
            TypedValue.COMPLEX_UNIT_DIP,
            buttonRadius,
            context.resources.displayMetrics
        )
    }
}

// SDK对外配置接口
object PaySDK {
    private var styleConfig = SdkPayStyleConfig()

    fun setPayStyleConfig(config: SdkPayStyleConfig) {
        this.styleConfig = config
        // 刷新UI（如已加载的按钮）
        refreshPayButtonStyle()
    }

    // 内部应用样式
    private fun refreshPayButtonStyle() {
        val btn = findViewById<Button>(R.id.sdk_btn_pay)
        btn.setBackgroundColor(styleConfig.buttonColor)
        btn.setTextColor(styleConfig.buttonTextColor)
        btn.radius = styleConfig.getButtonRadiusPx(context)
    }
}

// 宿主动态配置
val config = SdkPayStyleConfig().apply {
    buttonColor = Color.BLUE
    buttonTextColor = Color.WHITE
    buttonRadius = 12f
}
PaySDK.setPayStyleConfig(config)
```

五、适配宿主的DayNight模式

SDK需跟随宿主的深色/浅色模式，通过AppCompatDelegate监听模式变化：

```kotlin
// SDK监听宿主主题模式
fun initThemeListener(context: Context) {
    val delegate = AppCompatDelegate.getDefaultNightMode()
    when (delegate) {
        AppCompatDelegate.MODE_NIGHT_YES -> applyDarkTheme() // 应用深色样式
        AppCompatDelegate.MODE_NIGHT_NO -> applyLightTheme() // 应用浅色样式
    }

    // 监听模式变化
    AppCompatDelegate.setDefaultNightMode(AppCompatDelegate.MODE_NIGHT_FOLLOW_SYSTEM)
}
```

### 5.6、SDK资源命名如何规范，防止冲突？

SDK资源命名需遵循“唯一性、可读性、规范性”三大原则，具体规范如下。

一、核心命名规则（强制）

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/09-100001904.png)

二、补充规范

全小写+下划线分隔：遵循Android官方资源命名规范，禁止大写/驼峰（如sdkPayBtn→sdk\_pay\_btn）。

模块名统一：模块名使用简短英文（如pay/login/map），避免拼音/中文。

状态区分：图片资源需区分状态（normal/press/disable/selected）。

避免通用词汇：禁止使用btn/icon/text等无意义的通用词汇（需加模块前缀）。

版本/环境区分（可选）：测试版资源可加\_test后缀（如sdk\_pay\_btn\_test.png），正式版移除。

文档化命名规则：在SDK开发文档中明确资源命名规范，团队协作时统一执行。

三、反例（需禁止）

无前缀：pay\_layout.xml（易与宿主冲突）。

通用名称：ic\_launcher.png、main.xml。

拼音/中文：sdk\_zhifu\_btn.png。

大小写混用：sdk\_Pay\_Btn.png。

无状态区分：sdk\_pay\_btn.png（无法区分正常/按下态）。

### 5.7、资源与组件开发总结

1、SDK使用资源需内置所有依赖资源，优先通过Application Context获取，避免访问宿主资源。

2、避免资源冲突的核心是“统一前缀+Gradle强制校验+自定义Resources”，从命名和加载层面隔离。

3、SDK四大组件分为内部/导出两类，内部组件设exported=false，导出组件需绑定权限、校验调用者。

4、带UI SDK的样式定制需“定义可覆盖的属性+暴露配置接口”，让宿主无需修改SDK源码即可定制样式。

5、资源命名需遵循“sdk\_模块\_功能\_描述”格式，全小写+下划线，避免通用词汇，确保唯一性。

## 六、线程、内存与性能篇

### 6.1、SDK内部线程如何管理，避免滥用主线程？

SDK中滥用主线程（如在主线程做网络请求、文件IO、耗时计算）是导致宿主ANR/卡顿的首要原因，线程管理的核心原则是：主线程仅处理UI/回调分发，耗时操作全部异步化，线程池统一管理，避免频繁创建销毁，线程生命周期与SDK/宿主绑定。

一、线程管理核心方案：统一线程池调度

避免直接new Thread（频繁创建销毁导致性能损耗），针对不同类型任务创建专用线程池（区分IO密集/CPU密集）：

```kotlin
// SDK统一线程管理类（单例）
object SdkThreadManager {
    // 1. IO密集型线程池（网络/文件IO，核心线程数=CPU核心数*2）
    private val ioThreadPool by lazy {
        val cpuCount = Runtime.getRuntime().availableProcessors()
        ThreadPoolExecutor(
            cpuCount * 2, // 核心线程数
            cpuCount * 4, // 最大线程数
            60L, TimeUnit.SECONDS, // 空闲线程存活时间
            LinkedBlockingQueue(100), // 任务队列（限制大小，避免OOM）
            ThreadFactory { r ->
                Thread(r, "Sdk-IO-Thread-${it.id}") // 命名线程，便于调试
            },
            ThreadPoolExecutor.DiscardOldestPolicy() // 队列满时丢弃最旧任务
        )
    }

        // 2. CPU密集型线程池（计算/数据处理，核心线程数=CPU核心数+1）
    private val cpuThreadPool by lazy {
        val cpuCount = Runtime.getRuntime().availableProcessors()
        ThreadPoolExecutor(
            cpuCount + 1,
            cpuCount + 1,
            60L, TimeUnit.SECONDS,
            LinkedBlockingQueue(50),
            ThreadFactory { r ->
                Thread(r, "Sdk-CPU-Thread-${it.id}")
            }
        )
    }

        // 对外提交任务的接口
    fun submitIoTask(task: Runnable) = ioThreadPool.submit(task)
    fun submitCpuTask(task: Runnable) = cpuThreadPool.submit(task)

    // 优雅关闭线程池（SDK退出时调用）
    fun shutdown() {
        ioThreadPool.shutdown()
        cpuThreadPool.shutdown()
        // 超时未结束则强制中断
        if (!ioThreadPool.awaitTermination(5, TimeUnit.SECONDS)) {
            ioThreadPool.shutdownNow()
        }
    }
}
```

二、避免滥用主线程的关键规则

主线程仅做二件事：UI相关操作（仅带UI SDK）、回调结果分发，禁止在主线程执行网络请求、文件IO、大数据计算、Bitmap解码等耗时操作。

统一主线程回调工具：子线程任务完成后，通过工具类切换到主线程回调，避免重复编写Handler：

```kotlin
object SdkMainThreadDispatcher {
    private val mainHandler = Handler(Looper.getMainLooper())

    fun postToMainThread(runnable: Runnable) {
        if (Looper.myLooper() == Looper.getMainLooper()) {
            runnable.run() // 已在主线程，直接执行
        } else {
            mainHandler.post(runnable)
        }
    }

    // 移除未执行的回调，避免内存泄漏
    fun removeCallbacks(runnable: Runnable) {
        mainHandler.removeCallbacks(runnable)
    }
}
```

线程生命周期管理：SDK初始化时创建线程池，宿主调用release时关闭线程池，避免“无限循环线程”，添加退出标记（如isPolling），确保线程可优雅终止。

三、调试与监控

1、所有线程添加Sdk-前缀命名，便于在Android Studio Profiler中区分。

2、定期监控线程池任务数、活跃线程数，避免任务堆积导致阻塞。

### 6.2、SDK开发中常见的内存泄漏场景有哪些？

内存泄漏是指对象不再被使用，但GC无法回收（被强引用持有），最终导致内存占用持续升高，SDK开发中高频泄漏场景及解决方案如下。

1、静态变量持有Activity Context

核心原因：静态变量的生命周期与应用进程一致，若直接持有Activity类型的Context，即使Activity销毁，该引用仍会导致Activity实例无法被GC（垃圾回收）回收，最终引发内存泄漏。

典型错误示例：

```kotlin
object SdkManager {
    var mContext: Context? = null
    fun init(activity: Activity) {
        mContext = activity // 错误：静态变量直接持有Activity实例
    }
}
```

解决方案：

方案一：优先转换为Application Context，规避Activity生命周期影响

mContext = activity.applicationContext

方案二：若业务必须持有Activity（如界面相关操作），使用WeakReference弱引用包裹：

```kotlin
var mContextRef: WeakReference<Context>? = null
fun init(activity: Activity) {
      mContextRef = WeakReference(activity)
}
// 使用时安全获取
val context = mContextRef?.get()
```

编码规范：禁止静态变量直接持有Activity、View等短生命周期对象。

2、非静态内部类持有外部引用

核心原因：Kotlin/Java中，非静态内部类会默认隐式持有外部类的引用，若外部类关联Activity，且内部类实例（如子线程）长期运行未终止，会导致Activity销毁后仍被引用，引发内存泄漏。

典型错误示例：

```kotlin
class SdkHelper {
    // 非静态内部类，默认持有外部SdkHelper的引用（若SdkHelper关联Activity则泄漏）
    inner class Task : Runnable {
        override fun run() {
            // 模拟耗时操作，线程未结束前外部引用不会释放
            Thread.sleep(10000)
        }
    }

    fun start() {
        // 启动子线程，内部类实例长期存活
        Thread(Task()).start()
    }
}
```

解决方案：

方案一：将非静态内部类改为静态内部类，切断对外部类的隐式引用：

```kotlin
class SdkHelper {
     // 静态内部类，无外部类引用
     static class Task : Runnable {
          override fun run() {
              Thread.sleep(10000)
         }
     }

     fun start() {
          Thread(Task()).start()
     }
}
```

方案二：若静态内部类需使用Context/外部类对象，通过WeakReference弱引用传入

```kotlin
class SdkHelper {
      static class Task(private val contextRef: WeakReference<Context>) : Runnable {
          override fun run() {
             val context = contextRef.get()
             // 仅在context不为空时执行操作
             context?.let { /* 业务逻辑 */ }
             Thread.sleep(10000)
          }
      }

     fun start(activity: Activity) {
         val task = Task(WeakReference(activity.applicationContext))
         Thread(task).start()
      }
}
```

3、回调/监听未移除

核心原因：动态注册的广播接收器（BroadcastReceiver）、EventBus监听、自定义回调等，若在组件销毁时未及时反注册/移除，这些监听会长期持有Context（如Activity）引用，导致内存泄漏。

解决方案：

方案一：组件生命周期对齐：在Activity/Fragment的onDestroy（或onStop）方法中反注册动态监听

```kotlin
// 动态注册Receiver示例
private val receiver = object : BroadcastReceiver() {
    override fun onReceive(context: Context?, intent: Intent?) { /* 业务逻辑 */ }
}

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    registerReceiver(receiver, IntentFilter("com.xxx.sdk.PAY_RESULT"))
}

override fun onDestroy() {
    super.onDestroy()
    // 必须反注册，否则泄漏
    unregisterReceiver(receiver)
}
```

方案二：SDK层面设计：提供明确的removeListener/unregister接口，引导宿主主动清理：

```kotlin
// SDK提供的清理接口示例
object SdkEventManager {

private val listeners = mutableListOf<PayResultListener>()
fun addListener(listener: PayResultListener) {
    listeners.add(listener)
}

// 宿主调用此方法清理监听
fun removeListener(listener: PayResultListener) {
    listeners.remove(listener)
}

// 清空所有监听（建议宿主退出功能时调用）
fun clearAllListeners() {
    listeners.clear()
  }
}
```

4、资源未释放

核心原因：Bitmap、文件输入输出流、数据库连接、WebView等重量级资源，若使用后未主动释放，会持有底层资源引用和Context引用，既造成内存泄漏，也浪费系统资源。

解决方案：

方案一：Bitmap资源释放：不再使用时调用recycle()并置空：

```kotlin
fun releaseBitmap(bitmap: Bitmap?) {
     if (bitmap != null && !bitmap.isRecycled) {
          bitmap.recycle() // 释放底层像素数据
     }
     // 置空引用，让GC可回收
     val emptyBitmap: Bitmap? = null
}
```

方案二：流资源释放：使用try-catch-finally确保文件流/数据库连接关闭：

```kotlin
fun readFile(filePath: String) {
    var inputStream: FileInputStream? = null
    try {
        inputStream = FileInputStream(File(filePath))
        // 读取文件逻辑
    } catch (e: Exception) {
        e.printStackTrace()
    } finally {
        // 最终确保关闭流
        inputStream?.close()
    }
}
```

方案三：WebView释放：销毁时调用destroy()并移除父布局：

```kotlin
fun releaseWebView(webView: WebView?) {
    webView?.let {
        // 移除父布局
        (it.parent as? ViewGroup)?.removeView(it)
        it.stopLoading()
        it.settings.javaScriptEnabled = false
        it.removeAllViews()
        it.destroy() // 彻底销毁
    }
}
```

5、静态集合持有对象

核心原因：全局静态Map/List等集合，若长期存储大量业务对象且未及时清理，这些对象会被静态引用持有，无法被GC回收，导致内存堆积泄漏。

解决方案：

方案一：限制集合大小：使用LruCache（最近最少使用缓存）替代普通集合，自动淘汰不常用对象

```kotlin
// LruCache示例：缓存Bitmap，最大占用10MB内存
val maxCacheSize = 10 * 1024 * 1024 // 10MB
val bitmapCache = object : LruCache<String, Bitmap>(maxCacheSize) {
// 计算每个Bitmap的大小
override fun sizeOf(key: String, value: Bitmap): Int {
    return value.byteCount
  }
}
```

方案二：主动清理：宿主退出SDK相关功能时，调用SDK提供的清空接口：

```kotlin
// 全局静态集合清理示例
object SdkDataCache {
private val orderMap = mutableMapOf<String, PayOrder>()
fun cacheOrder(orderId: String, order: PayOrder) {
    orderMap[orderId] = order
}
// 宿主退出支付功能时调用
fun clearOrderCache() {
    orderMap.clear()
}
}
```

方案三：弱引用集合：使用WeakHashMap存储临时对象，对象无其他引用时自动被GC回收：

// WeakHashMap示例：临时存储宿主传递的回调对象

val tempCallbackMap = WeakHashMap<String, PayCallback>()

6、内存泄漏场景总结

引用管控：避免长期持有短生命周期对象（如Activity），优先使用Application Context或WeakReference弱引用。

生命周期对齐：监听/资源的创建与销毁需和组件生命周期绑定，及时反注册、释放资源。

集合管控：静态集合需限制大小或使用弱引用容器，避免无限制存储导致内存堆积。

### 6.3、如何避免SDK导致宿主App内存占用过高？

核心优化思路是“按需加载、及时释放、合理缓存、减少冗余”，具体措施如下。

一、基础：杜绝内存泄漏

先解决所有泄漏问题，这是内存优化的前提，泄漏的对象会持续占用内存，优化其他项无意义。

二、资源懒加载+大对象复用

懒加载：SDK初始化时不加载所有资源，仅在使用时加载（如支付页面启动时才加载支付布局）。

Bitmap复用池：创建复用池避免重复创建大Bitmap，减少内存分配：

```kotlin
private val bitmapPool = LinkedBlockingQueue<Bitmap>(10) // 限制10个Bitmap

// 获取复用的Bitmap
fun getReusableBitmap(options: BitmapFactory.Options): Bitmap? {
   if (!bitmapPool.isEmpty()) {
       options.inBitmap = bitmapPool.poll()
       options.inMutable = true // 必须设为true
   }
   return BitmapFactory.decodeResource(res, resId, options)
  }

// 回收Bitmap到池
fun recycleBitmap(bitmap: Bitmap) {
    if (!bitmap.isRecycled && bitmapPool.size < 10) {
        bitmapPool.offer(bitmap)
    } else {
        bitmap.recycle()
    }
}
```

三、限制缓存大小+主动清理

使用LruCache管理内存缓存，限制最大大小（如宿主可用内存的1/8）：

```typescript
// 图片内存缓存（最大10MB）
private val memoryCache = LruCache<String, Bitmap>(10 * 1024 * 1024) { key, value ->
        value.recycle() // 缓存淘汰时回收Bitmap
}
```

提供缓存清理接口，监听系统内存不足时自动清理：

```kotlin
fun registerLowMemoryListener(context: Context) {
    (context.applicationContext as Application).registerComponentCallbacks(
            object : ComponentCallbacks {
            override fun onTrimMemory(level: Int) {
            if (level >= TRIM_MEMORY_MODERATE) {
                memoryCache.evictAll() // 内存紧张时清空缓存
            }
        }
        override fun onLowMemory() = memoryCache.evictAll()
    }
  )
}
```

四、减少冗余对象创建

1、避免循环中创建对象（如for循环中new String/List）。

2、字符串拼接用StringBuilder，而非+号。

3、分批加载大数据（如一次性加载10000条数据→分批加载50条/次）。

### 6.4、SDK如何做启动优化，不影响宿主冷启动？

核心优化思路是“异步化、延迟化、按需化”，避免SDK初始化阻塞宿主冷启动。

一、初始化分级策略

将SDK初始化分为三类，按需选择时机。

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/10-100001900.png)

二、具体实现

异步初始化核心功能：对外暴露的init方法异步执行，避免阻塞主线程：

```kotlin
object SdkManager {
      fun init(context: Context, callback: InitCallback) {
          // 子线程执行核心初始化
          SdkThreadManager.submitIoTask {
              initCore(context.applicationContext)
              // 主线程回调结果
              SdkMainThreadDispatcher.postToMainThread {
                  callback.onSuccess()
              }
          }
          // 延迟初始化非核心功能（主线程空闲时）
          Looper.myQueue().addIdleHandler {
              initNonCore(context)
              false // 只执行一次
          }
      }
      // 按需初始化支付模块
      fun initPayModule() {
          if (!isPayInitialized) initPayCore()
      }
  }
```

减少初始化耗时操作：避免初始化时做网络请求、加载大资源，禁止要求宿主在Application.onCreate同步初始化。

### 6.5、SDK如何避免ANR、卡顿等性能问题？

ANR是主线程阻塞超5秒，卡顿是主线程帧耗时超16ms，核心优化思路是“主线程零阻塞、耗时任务异步化”：

一、杜绝主线程阻塞（避免ANR）

1、所有耗时操作（网络、IO、计算）全部放到子线程执行。

2、禁止在主线程调用synchronized修饰的耗时方法，同步锁仅用于子线程临界区。

3、避免死锁：锁的获取顺序一致，给锁添加超时时间（Lock.tryLock(1, TimeUnit.SECONDS)）。

二、减少卡顿（优化主线程效率）

减少主线程GC：避免在onDraw等高频方法中创建对象，复用对象池。

优化UI绘制（带UI SDK）：

1、用ConstraintLayout减少布局嵌套。

2、避免过度绘制（移除无用背景）。

3、图片按需加载（列表中只加载可见区域）。

分批处理大数据：主线程处理数据时分批执行，每批后让出主线程：

```kotlin
fun processLargeData(dataList: List<Data>) {
    val batchSize = 50
    var index = 0
    fun processBatch() {
        if (index >= dataList.size) return
        // 处理当前批次
        val batch = dataList.subList(index, min(index + batchSize, dataList.size))
        batch.forEach { processData(it) }
        index += batchSize
        // 延迟处理下一批，让出主线程
        SdkMainThreadDispatcher.postDelayedToMainThread(::processBatch, 10)
    }
    processBatch()
}
```

三、监控与定位

1、集成BlockCanary/Matrix监控ANR/卡顿，捕获时记录线程栈。

2、使用Android Studio Profiler分析CPU占用、GC频率，定位性能瓶颈。

### 6.6、SDK中如何合理使用缓存，避免内存抖动？

内存抖动是短时间内频繁创建/销毁对象导致GC频繁触发，核心思路是“分级缓存、对象复用、大小限制”。

一、缓存分级设计

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/11-100001902.png)

二、内存缓存示例（LruCache）

```kotlin
class SdkImageCache {
    // 最大缓存大小=可用内存的1/8
    private val maxSize = (Runtime.getRuntime().maxMemory() / 8).toInt()
    private val cache = object : LruCache<String, Bitmap>(maxSize) {
        override fun sizeOf(key: String, value: Bitmap): Int {
            return value.allocationByteCount // 计算Bitmap大小
        }
        override fun entryRemoved(evicted: Boolean, key: String?, old: Bitmap?, new: Bitmap?) {
            if (evicted) old?.recycle() // 淘汰时回收Bitmap
        }
    }
    fun put(key: String, bitmap: Bitmap) = cache.put(key, bitmap)
    fun get(key: String): Bitmap? = cache.get(key)
}
```

三、对象池复用（避免内存抖动核心）

对频繁创建的对象（如网络请求参数），创建对象池复用：

```kotlin
object RequestParamsPool {
    private val pool = SynchronizedPool<RequestParams>(20) // 线程安全池
    fun obtain(): RequestParams {
        return pool.acquire() ?: RequestParams() // 复用或新建
    }
    fun recycle(params: RequestParams) {
        params.reset() // 重置参数
        pool.release(params) // 回收
    }
}
```

四、关键规则

1、避免缓存频繁失效，合理设置过期时间（如图片缓存7天）。

2、监控缓存命中率，命中率过低时调整缓存大小/过期策略。

3、分批加载缓存数据，避免一次性加载大量数据导致内存飙升。

### 6.7、线程、内存与性能总结

1、线程管理核心是“线程池统一调度、主线程仅做UI/回调、线程优雅关闭”，禁止主线程执行耗时操作。

2、内存泄漏需重点规避Context持有、回调未移除、资源未释放，通过弱引用、及时清理解决。

3、内存优化需“杜绝泄漏、懒加载、大对象复用、限制缓存大小”，避免占用过高。

4、启动优化核心是“异步初始化核心功能、延迟/按需初始化非核心功能”，不阻塞宿主冷启动。

5、避免ANR/卡顿需“主线程零耗时操作、耗时任务异步化、分批处理数据”，并监控性能瓶颈。

6、合理缓存需“分级缓存（内存+磁盘）、LruCache限制大小、对象池复用”，减少内存抖动。

## 七、权限与隐私合规篇

### 7.1、SDK如何申请与处理系统权限？

SDK不能直接主动申请权限（无独立UI、无用户交互权），必须委托宿主App申请，且需遵循“先告知、后申请、仅必要”的原则，具体流程和实现如下。

一、权限处理核心流程

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/12-100001907.png)

二、具体实现步骤

步骤一：权限检查工具类（SDK内置）

封装权限检查逻辑，区分普通权限（无需动态申请）和危险权限（需动态申请，如定位、存储、相机）。

```kotlin
object SdkPermissionManager {
    // 检查单个权限是否授权
    fun checkPermission(context: Context, permission: String): Boolean {
        return ContextCompat.checkSelfPermission(
            context, permission
        ) == PackageManager.PERMISSION_GRANTED
    }

        // 检查多个权限是否全部授权
    fun checkPermissions(context: Context, permissions: Array<String>): Boolean {
        return permissions.all { checkPermission(context, it) }
    }

        // 判断是否为危险权限（需动态申请）
    fun isDangerousPermission(permission: String): Boolean {
        return arrayOf(
            Manifest.permission.ACCESS_FINE_LOCATION,
            Manifest.permission.READ_EXTERNAL_STORAGE,
            Manifest.permission.CAMERA,
            Manifest.permission.READ_PHONE_STATE
        ).contains(permission)
    }
}
```

步骤二：委托宿主申请权限（SDK暴露接口）

SDK不直接调用requestPermissions，而是通过回调告知宿主需申请的权限及用途。

```kotlin
// SDK定义权限申请回调
interface SdkPermissionCallback {
    // 告知宿主需申请的权限及用途
    fun onPermissionRequired(permissions: Array<String>, reason: String)
    // 接收宿主返回的授权结果
    fun onPermissionResult(granted: Boolean)
}

// SDK对外功能接口（以定位为例）
object LocationSdk {
    private var permissionCallback: SdkPermissionCallback? = null
    fun setPermissionCallback(callback: SdkPermissionCallback) {
        this.permissionCallback = callback
    }
    fun getLocation() {
        val requiredPermission = Manifest.permission.ACCESS_FINE_LOCATION
        // 1. 检查权限
        if (SdkPermissionManager.checkPermission(SdkManager.getAppContext(), requiredPermission)) {
            // 权限已授权，执行定位
            getLocationInternal()
        } else {
            // 2. 未授权，告知宿主
            permissionCallback?.onPermissionRequired(
                arrayOf(requiredPermission),
                "为了提供精准的位置服务，需要获取您的定位权限，仅用于XXX场景，不会收集其他信息"
            )
        }
    }

        // 宿主授权成功后，调用此方法执行定位
    fun onPermissionGranted() {
        getLocationInternal()
    }

        // 内部定位逻辑
    private fun getLocationInternal() {
        // 执行定位...
    }
}
```

步骤三：宿主侧处理（示例）

```kotlin
// 宿主Activity中
LocationSdk.setPermissionCallback(object : SdkPermissionCallback {
    override fun onPermissionRequired(permissions: Array<String>, reason: String) {
        // 1. 向用户展示权限用途（弹窗/Toast）
        AlertDialog.Builder(this@MainActivity)
            .setMessage(reason)
            .setPositiveButton("允许") { _, _ ->
                // 2. 宿主申请权限
                ActivityCompat.requestPermissions(
                    this@MainActivity,
                    permissions,
                    REQUEST_CODE_LOCATION
                )
            }
            .setNegativeButton("拒绝") { _, _ ->
                // 3. 告知SDK授权失败
                LocationSdk.onPermissionResult(false)
            }
            .show()
    }
    override fun onPermissionResult(granted: Boolean) {
        // 接收授权结果（可选）
    }
})

// 宿主处理权限申请结果
override fun onRequestPermissionsResult(
    requestCode: Int,
    permissions: Array<out String>,
    grantResults: IntArray
) {
    super.onRequestPermissionsResult(requestCode, permissions, grantResults)
    if (requestCode == REQUEST_CODE_LOCATION) {
        val granted = grantResults.isNotEmpty() && grantResults[0] == PackageManager.PERMISSION_GRANTED
        if (granted) {
            LocationSdk.onPermissionGranted()
        } else {
            LocationSdk.onPermissionResult(false)
        }
    }
}
```

三、核心规则

1、仅申请SDK功能必需的权限，禁止“超额申请”（如支付SDK申请相机权限仅用于扫码，不申请定位权限）。

2、申请权限前必须明确告知用户“权限用途、数据采集范围、使用场景”，禁止静默申请。

3、普通权限（如INTERNET）仅需在SDK的AndroidManifest.xml中声明，无需动态申请。

### 7.2、无权限时SDK如何做功能降级与友好提示？

无权限时禁止强制弹窗、禁止崩溃，需做到“核心功能可用、非核心功能关闭、提示友好且由宿主展示”，具体方案如下。

一、功能分级（SDK设计阶段）

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/13-100001905.png)

二、降级实现示例（以定位SDK为例）

```kotlin
private fun getLocationInternal() {
    val hasFineLocation = SdkPermissionManager.checkPermission(
        SdkManager.getAppContext(),
        Manifest.permission.ACCESS_FINE_LOCATION
    )
    val hasCoarseLocation = SdkPermissionManager.checkPermission(
        SdkManager.getAppContext(),
        Manifest.permission.ACCESS_COARSE_LOCATION
    )
    when {
        hasFineLocation -> getGpsLocation() // 精准定位（增强功能）
        hasCoarseLocation -> getNetworkLocation() // 网络定位（基础功能）
        else -> {
            // 无权限，降级为IP定位（核心功能）
            getIPLocation()
            // 告知宿主需展示提示（由宿主决定是否展示）
            permissionCallback?.onPermissionResult(false)
        }
    }
}
```

三、友好提示规则

1、提示内容需“客观、简洁、无诱导”，如“未获取定位权限，将使用IP定位，位置精度可能降低”。

2、提示必须由宿主展示（SDK不直接弹Dialog/Toast），避免干扰宿主交互。

3、禁止因无权限阻断核心流程（如支付SDK不能因无定位权限禁止用户支付）。

### 7.3、隐私合规下SDK采集数据需要遵循哪些规则？

需严格遵循《个人信息保护法》《App违法违规收集使用个人信息行为认定方法》及应用商店规则，核心规则如下。

一、核心合规规则（强制）

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/14-100001908.png)

二、禁止采集的敏感数据（无特殊授权）

1、设备唯一标识：IMEI、MEID、IMSI、MAC地址（可替换为OAID/AAID）。

2、敏感个人信息：身份证号、银行卡号、人脸信息（需单独授权+备案）。

3、隐私数据：剪贴板内容、相册/通讯录（无明确用途禁止采集）。

4、系统数据：后台记录用户行为轨迹、监听屏幕内容。

### 7.4、SDK如何避免违规获取设备唯一标识？

工信部、应用商店已明确禁止SDK违规获取IMEI、MEID等设备唯一标识，核心解决方案是“弃用敏感标识，使用合规替代方案，无授权不采集”。

一、合规的设备标识替代方案

![图片](assets/41-lingjichutongguan-android-sdk-kaifa-tixihuashu/15-100001906.png)

二、合规获取示例（OAID）

```kotlin
// 1. 集成OAID SDK（build.gradle）
dependencies {
    implementation "com.bun:bunny:1.0.0"
}

// 2. 获取OAID
object SdkDeviceIdManager {
    fun getOaid(context: Context): String {
        return try {
            val oaidHelper = OaidHelper(context)
            if (oaidHelper.isSupported) {
                oaidHelper.getOaid() ?: generateUUID(context)
            } else {
                generateUUID(context)
            }
        } catch (e: Exception) {
            generateUUID(context)
        }
    }

    // 备用方案：生成自定义UUID
    private fun generateUUID(context: Context): String {
        val sp = context.getSharedPreferences("sdk_device_info", Context.MODE_PRIVATE)
        var uuid = sp.getString("sdk_custom_uuid", null)
        if (uuid.isNullOrEmpty()) {
            uuid = UUID.randomUUID().toString()
            sp.edit().putString("sdk_custom_uuid", uuid).apply()
        }
        return uuid
    }
}
```

三、禁止的违规行为

1、禁止通过反射/系统API获取IMEI、MEID（如TelephonyManager.getDeviceId()）。

2、禁止通过MAC地址、Android ID（Settings.Secure.ANDROID\_ID）作为唯一标识（Android ID可重置，MAC地址可伪造）。

3、禁止无授权采集OAID/AAID（需告知用户用途，提供关闭开关）。

4、禁止将自定义UUID与设备信息关联（如绑定机型、系统版本）。

### 7.5、宿主未授权时，SDK如何保证功能可用且合规？

核心思路是“权限与功能解耦、核心功能不依赖敏感权限、提供无权限模式”，具体实现如下。

一、核心功能去权限依赖

SDK设计阶段需确保核心功能不依赖任何敏感权限：

示例一：支付SDK核心支付功能仅依赖INTERNET权限（网络请求），定位/相机仅作为增强功能（风控、扫码）。

示例二：统计SDK核心统计功能仅采集应用包名、版本号（无需权限），设备标识、位置等作为可选采集项（需授权）。

二、提供“无权限模式”

```kotlin
// SDK全局配置类
object SdkConfig {
    // 是否允许无权限模式（默认开启）
    var allowNoPermissionMode = true
    // 可选数据采集开关（默认关闭）
    var enableOptionalDataCollection = false
}

// 统计SDK核心逻辑
object AnalyticsSdk {
    fun trackEvent(eventName: String, params: Map<String, String>) {
        val eventParams = mutableMapOf<String, String>()
        // 核心参数（无权限也可采集，合规）
        eventParams["app_version"] = BuildConfig.VERSION_NAME
        eventParams["event_name"] = eventName
        // 可选参数（需授权+开关开启）
        if (SdkConfig.enableOptionalDataCollection) {
            if (SdkPermissionManager.checkPermission(SdkManager.getAppContext(), Manifest.permission.ACCESS_FINE_LOCATION)) {
                eventParams["location"] = getLocation() // 可选定位参数
            }
            eventParams["device_id"] = SdkDeviceIdManager.getOaid(SdkManager.getAppContext()) // 可选设备标识
        }
        // 上传事件（核心功能不受影响）
        uploadEvent(eventParams)
    }
}
```

三、合规兜底措施

1、无权限时禁止采集任何敏感数据，即使是“匿名化数据”。

2、提供“权限豁免接口”，让宿主配置哪些功能可在无权限下运行。

3、禁止因无权限限制宿主使用核心功能（如统计SDK不能因无设备标识禁止上报事件）。

4、无权限模式下的日志需明确标注“无权限，数据已精简”，便于排查问题。

### 7.6、SDK如何声明自身权限与隐私采集清单？

需通过“清单文件+文档+接入配置”三重声明，确保宿主和监管机构可清晰查看SDK的权限和数据采集行为。

一、AndroidManifest.xml权限声明

在SDK的AndroidManifest.xml中声明所需权限，并标注“必要/可选”：

```xml
<!-- 必要权限（核心功能必需） -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<!-- 可选权限（增强功能，需动态申请） -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" android:maxSdkVersion="33" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
<!-- 权限用途说明（自定义meta-data，便于宿主查看） -->
<meta-data
    android:name="com.xxx.sdk.permission.description"
    android:value="INTERNET：用于网络请求；ACCESS_FINE_LOCATION：可选，用于精准定位增强功能；READ_EXTERNAL_STORAGE：可选，用于缓存日志" />
```

二、隐私采集清单（必选文档）

提供标准化的隐私采集清单，包含以下内容（示例）：

SDK名称：XXX支付SDK

版本：1.0.0

1、权限声明

```objectivec
必要权限：INTERNET（网络请求）、ACCESS_NETWORK_STATE（网络状态检测）
可选权限：CAMERA（扫码支付）、READ_EXTERNAL_STORAGE（缓存支付凭证）
```

2、数据采集清单

必要采集：

```
数据类型：应用包名、支付订单号
采集目的：完成支付流程
存储期限：支付完成后7天删除
传输方式：HTTPS加密传输
```

可选采集（需授权）：

```
数据类型：设备OAID、扫码图片
采集目的：风控验证、扫码支付
存储期限：扫码完成后即时删除
```

3、数据共享

```
不向任何第三方共享用户数据
```

4、权限/数据开关

```
提供可选数据采集开关：SdkConfig.enableOptionalDataCollection
提供数据删除接口：AnalyticsSdk.clearAllData()
```

三、接入文档声明

在SDK接入文档中明确：

```powershell
1、每个权限的用途、申请时机。
2、数据采集的触发条件、停止方式。
3、隐私政策链接（需单独提供，包含用户权利、数据保护措施）。
4、适配应用商店隐私审核的注意事项（如Google Play Data Safety、小米/华为隐私合规要求）。
```

四、适配应用商店审核

1、提供“隐私政策模板”，让宿主可快速集成到App隐私政策中。

2、提供“Data Safety表单填写指南”（适配Google Play）。

3、标注SDK的隐私合规备案号（如有）。

### 7.7、权限与隐私合规总结

1、SDK权限申请需“委托宿主、先告知后申请、仅必要权限”，禁止直接申请或静默授权。

2、无权限时需功能降级，核心功能必须可用，提示由宿主展示，禁止阻断流程。

3、数据采集需遵循“明示同意、最小必要、透明告知、数据安全”，禁止超范围采集。

4、设备标识需使用OAID/AAID/自定义UUID，禁止获取IMEI、MEID等敏感标识。

5、核心功能需解耦敏感权限，提供无权限模式，确保未授权时功能可用。

6、权限与采集行为需通过清单文件、文档双重声明，确保合规可追溯。

## 八、依赖管理篇

### 8.1、SDK依赖第三方库有哪几种方式？

SDK依赖第三方库的核心方式分为远程依赖和本地依赖两大类，不同方式适用于不同场景，具体如下。

一、远程Maven依赖（主流）

配置示例（build.gradle）

```javascript
dependencies {
    // 标准远程依赖（MavenCentral/JitPack等）
    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
    // 指定仓库的远程依赖
    implementation 'com.xxx:custom-lib:1.0.0'
}
```

适用场景：适用于集成公开/私有Maven仓库中的成熟库（如OkHttp、Retrofit这类行业通用库，或企业内部发布到私有Maven的自研库）。

优点：配置方式简单，Gradle会自动处理依赖传递（无需手动管理该库的依赖项），版本更新仅需修改版本号，维护成本低。

缺点：依赖宿主工程配置了对应的Maven仓库地址（如MavenCentral、私有Nexus仓库），容易出现与宿主工程中同库不同版本的依赖冲突问题。

二、本地AAR依赖

配置示例（build.gradle）

```java
// 方式1：直接引用AAR文件
implementation files('libs/xxx-sdk-1.0.0.aar')
// 方式2：引用本地模块
implementation project(':local-lib-module')
```

适用场景：适用于集成未发布到Maven仓库的内部定制化库、需要临时调试的自研SDK，或无法通过远程仓库获取的定制化第三方库。

优点：不依赖远程仓库网络环境，版本完全由集成方掌控，可随时替换本地AAR文件或修改本地模块代码。

缺点：需要将AAR文件随SDK/工程交付，集成方需手动管理文件存放路径，无法自动处理AAR内部的依赖传递，需手动在宿主工程中补充依赖项。

三、本地JAR依赖

配置示例（build.gradle）

```apache
implementation files('libs/okio-3.4.0.jar')
```

适用场景：仅适用于集成纯Java编写的轻量库，且该库无Android资源（如布局、图片、字符串）、无Android组件（如Activity、Service）的场景。

优点：文件体积小，集成步骤简单，仅需将JAR放入指定目录并配置依赖即可。

缺点：不支持Android资源和Android组件的集成，无法包含SO库等Native层文件，适用场景受限。

四、源码依赖（极少用）

配置示例：将第三方库的全部源码直接复制到SDK模块的源码目录（如src/main/java）中，与SDK自身代码一起编译。

适用场景：仅适用于需要深度修改第三方库源码（如定制化核心逻辑、修复官方未解决的Bug），且无法通过远程依赖/本地库依赖满足需求的场景。

优点：对第三方库的代码完全可控，可根据业务需求任意定制化修改。

缺点：会显著增加SDK的体积，第三方库发布新版本时，无法直接同步更新，需手动合并源码，维护成本极高。

五、总结与关键补充

1、远程Maven依赖是Android SDK集成的主流方式，优势是配置简单、依赖传递自动化，核心问题是依赖冲突。

2、本地AAR/JAR依赖适用于未发布到仓库的库，版本可控但需手动管理依赖传递。

3、源码依赖仅作为特殊场景的兜底方案，需权衡体积和维护成本后使用。

4、远程依赖需在SDK的build.gradle中声明仓库地址（如mavenCentral()），但宿主集成时会优先使用自身的仓库配置。

5、本地AAR/JAR依赖需将文件放在SDK模块的libs目录下，打包时需确保这些文件被包含进最终的SDK产物。

### 8.2、如何避免SDK依赖与宿主依赖冲突？

依赖冲突（如SDK依赖OkHttp 4.12.0，宿主依赖OkHttp 3.14.9）是最常见的问题，核心解决思路是“隔离、弱化依赖、版本兼容”，具体措施如下。

一、依赖隔离：Shade重打包（核心方案）

将SDK依赖的第三方库重命名包名，避免与宿主的同库不同版本冲突，以OkHttp为例，使用Gradle的shadow插件重打包：

```javascript
// 1. 引入shadow插件（build.gradle顶级）
plugins {
    id 'com.github.johnrengelman.shadow' version '8.1.1'
}

// 2. 配置shadow重打包（模块build.gradle）
shadow {
    // 重命名OkHttp的包名：okhttp3 → com.xxx.sdk.okhttp3
    relocate 'okhttp3', 'com.xxx.sdk.okhttp3'
    relocate 'okio', 'com.xxx.sdk.okio'
}

// 3. 依赖方式改为shadow（替代implementation）
dependencies {
    shadow 'com.squareup.okhttp3:okhttp:4.12.0'
}

// 4. 打包时包含重打包的依赖
tasks.withType(com.github.jengelman.gradle.plugins.shadow.tasks.ShadowJar) {
    archiveClassifier.set('') // 覆盖默认的shadow后缀
}
```

效果：SDK内部使用com.xxx.sdk.okhttp3包名的OkHttp，与宿主的okhttp3完全隔离，无冲突。

二、弱化依赖：使用compileOnly/runtimeOnly

compileOnly（仅编译时依赖）：SDK编译时需要该库，但运行时依赖宿主提供，适用于基础库（如AndroidX）：

```javascript
// SDK仅编译时依赖AndroidX，运行时使用宿主的版本
compileOnly 'androidx.core:core-ktx:1.12.0'
runtimeOnly（仅运行时依赖）：SDK运行时需要，但编译时不需要，适用于可选依赖。
```

三、版本兼容：避免强依赖高版本

1、SDK依赖的第三方库尽量选择“长期支持版”（LTS），且版本不要过高（如OkHttp选择4.x而非最新的5.x）。

2、对核心库（如Gson），兼容多个版本的API（避免使用高版本独有的方法）。

四、依赖瘦身：移除无用传递依赖

排除SDK不需要的传递依赖，减少冲突概率：

```cs
implementation ('com.squareup.retrofit2:retrofit:2.9.0') {
    // 排除Retrofit的默认依赖（如OkHttp），避免重复依赖
    exclude group: 'com.squareup.okhttp3', module: 'okhttp'
}
```

### 8.3、什么是依赖传递，SDK如何控制依赖传递？

一、依赖传递的概念

当SDK依赖库A（如Retrofit），而库A又依赖库B（如OkHttp），Gradle会自动将库B也加入SDK的依赖列表，这就是依赖传递，例如：

```javascript
// SDK依赖Retrofit（A）
implementation 'com.squareup.retrofit2:retrofit:2.9.0'
// 自动传递依赖OkHttp（B）、Okio（C）等
```

依赖传递的风险：SDK的传递依赖可能与宿主的依赖冲突，或增加宿主不必要的依赖。

二、SDK控制依赖传递的核心方式

2.1、排除指定传递依赖

配置示例：

```cs
implementation ('com.squareup.retrofit2:retrofit:2.9.0') {
    // 排除单个传递依赖
    exclude group: 'com.squareup.okhttp3', module: 'okhttp'
    // 排除整个组的传递依赖
    exclude group: 'org.jetbrains.kotlin'
}
```

适用场景：不需要某个传递依赖（如SDK已手动依赖更高版本）

2.2、关闭所有传递依赖

配置示例：

```nginx
implementation ('com.xxx:custom-lib:1.0.0') {
    transitive = false // 关闭该依赖的所有传递依赖
}
```

适用场景：第三方库的传递依赖无用/冲突风险高

2.3、控制依赖可见性（api/implementation）

配置示例：

```javascript
// api：依赖对宿主可见（会传递给宿主）
api 'com.squareup.okhttp3:okhttp:4.12.0'
// implementation：依赖仅SDK内部可见（不会传递给宿主）
implementation 'com.google.code.gson:gson:2.10.1'
```

适用场景：核心：仅让宿主必需的依赖用api，其余用implementation

2.4、限制依赖范围

配置示例：

```javascript
// 仅测试时依赖，不会传递
testImplementation 'junit:junit:4.13.2'
// 仅安卓测试时依赖
androidTestImplementation 'androidx.test.ext:junit:1.1.5'
```

适用场景：测试/调试依赖，避免传递给宿主

2.5、总结

1、排除指定传递依赖可精准移除冲突或冗余的依赖项，是解决SDK依赖冲突的核心手段。

2、关闭所有传递依赖需谨慎使用，仅适用于第三方库传递依赖无实际作用的场景，且需手动补全必要依赖。

3、依赖可见性控制是SDK开发的关键规范，优先使用implementation减少对宿主工程的依赖污染。

4、限制依赖范围可避免测试类库被传递到宿主工程，降低集成后的包体积和冲突概率。

### 8.4、如何将第三方依赖打包进SDK，或只做远程依赖？

需根据“依赖是否通用、体积大小、冲突风险”选择方案。

一、将第三方依赖打包进SDK（Fat AAR）

适用场景：依赖体积小、冲突风险高（如自研库、小众库）、希望宿主“一键集成”无需额外依赖。

实现方式：

方案一：使用shadow插件重打包（推荐，见问题2的Shade配置），将依赖打包进SDK的AAR，并重命名包名避免冲突。

方案二：使用fat-aar插件直接合并依赖（适用于无源码修改的场景）：

```java
// 引入fat-aar插件
plugins {
   id 'com.kezong.fat-aar' version '1.3.8'
}

// 配置需要打包的依赖
dependencies {
   // 本地模块：embed合并
   embed project(':local-lib')
   // 远程依赖：embed合并
   embed 'com.google.code.gson:gson:2.10.1'
   // 不需要打包的依赖：implementation
   implementation 'androidx.core:core-ktx:1.12.0'
}
```

二、只做远程依赖（不打包进SDK）

适用场景：依赖是通用库（如OkHttp、AndroidX）、体积大（如地图SDK）、希望宿主统一管理版本。

实现方式：

步骤一：SDK中用api/implementation声明远程依赖（控制传递性）：

```javascript
// 宿主必需的依赖：api（传递给宿主）
api 'com.squareup.okhttp3:okhttp:4.12.0'
// SDK内部依赖：implementation（不传递）
implementation 'com.google.code.gson:gson:2.10.1'
```

步骤二：在SDK接入文档中明确声明依赖要求：

依赖要求：

1、宿主需引入OkHttp 4.10.0+（SDK依赖4.12.0，兼容4.10.0+）。

2、宿主需配置MavenCentral仓库（依赖从该仓库拉取）。

3、冲突解决：若宿主使用OkHttp 3.x，需使用SDK提供的shade版本。

步骤三：宿主侧通过resolutionStrategy统一版本。

### 8.5、多SDK集成时，如何统一依赖版本与冲突解决？

当宿主集成多个SDK（如支付SDK、统计SDK、地图SDK），易出现依赖版本冲突，核心解决思路是“宿主侧集中管理、强制版本统一、提前检测冲突”：

一、统一版本管理（宿主侧）

方案一：使用ext变量定义统一版本：

```php
// 宿主build.gradle（顶级）
ext {
   okhttpVersion = '4.12.0'
   gsonVersion = '2.10.1'
   androidxCoreVersion = '1.12.0'
}

// 宿主模块build.gradle
dependencies {
   implementation "com.squareup.okhttp3:okhttp:$okhttpVersion"
   implementation "com.google.code.gson:gson:$gsonVersion"
}
```

方案二：使用Gradle版本目录（libs.versions.toml，Gradle 7.0+）：

```cs
[versions]
okhttp = "4.12.0"
gson = "2.10.1"
[libraries]
okhttp = { group = "com.squareup.okhttp3", name = "okhttp", version.ref = "okhttp" }
gson = { group = "com.google.code.gson", name = "gson", version.ref = "gson" }

// 宿主依赖引用
dependencies {
   implementation libs.okhttp
   implementation libs.gson
}
```

二、强制统一版本（resolutionStrategy）

宿主侧通过resolutionStrategy强制所有依赖使用指定版本，覆盖SDK的依赖版本：

```javascript
// 宿主模块build.gradle
configurations.all {
    resolutionStrategy {
        // 强制所有OkHttp依赖使用4.12.0
        force 'com.squareup.okhttp3:okhttp:4.12.0'
        force 'com.squareup.okhttp3:logging-interceptor:4.12.0'
        // 强制AndroidX核心库版本
        force 'androidx.core:core-ktx:1.12.0'

        // 冲突时选择最新版本（兜底）
        preferLatestVersion()
    }
}
```

三、使用BOM统一依赖版本

对Google官方库（如AndroidX、Jetpack），使用BOM（Bill of Materials）统一版本：

```java
dependencies {
    // 引入AndroidX BOM，统一所有AndroidX库版本
    implementation platform('androidx.compose:compose-bom:2024.02.02')
    // 依赖无需指定版本，由BOM统一管理
    implementation 'androidx.core:core-ktx'
    implementation 'androidx.appcompat:appcompat'
}
```

四、冲突检测与解决工具

使用gradle dependencies命令查看依赖树，定位冲突：

```ruby
./gradlew :app:dependencies --configuration releaseRuntimeClasspath
```

使用Android Studio的“Dependency Analyzer”（File → Project Structure → Dependencies）可视化查看冲突。

### 8.6、SDK如何兼容不同版本的基础库（AndroidX等）？

AndroidX已全面替代旧的Support库，SDK需兼容宿主不同版本的AndroidX，核心方案如下。

一、核心原则：SDK仅依赖AndroidX，放弃Support库

SDK的build.gradle中配置使用AndroidX：

```nginx
android {
    namespace "com.xxx.sdk"
    compileSdk 34
    defaultConfig {
        minSdk 21
        targetSdk 34
    }
    // 强制使用AndroidX，自动转换Support库引用
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    kotlinOptions {
        jvmTarget = '1.8'
    }
}

// gradle.properties中开启AndroidX
android.useAndroidX=true
android.enableJetifier=true // 自动将第三方库的Support引用转为AndroidX
```

二、兼容不同版本的AndroidX

依赖AndroidX时使用“版本区间”或“最低兼容版本”：

```javascript
// 兼容AndroidX Core 1.8.0+，不依赖高版本独有API
compileOnly 'androidx.core:core-ktx:1.8.0+'
```

避免使用AndroidX高版本独有的API，或做版本适配：

```kotlin
// 适配不同版本的AndroidX Core API
fun getScreenWidth(context: Context): Int {
    return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
        // Android 11+ API（依赖AndroidX Core 1.7.0+）
        context.display?.metrics?.widthPixels ?: 0
    } else {
        // 兼容低版本
        context.resources.displayMetrics.widthPixels
    }
}
```

三、使用Jetifier工具兼容宿主的Support库

若宿主仍使用Support库（极少数情况），SDK可通过jetifier工具自动将AndroidX引用转为Support库：

SDK打包时开启jetifier（gradle.properties）：

```ini
android.enableJetifier=true
```

提供“Support版SDK”和“AndroidX版SDK”两个版本，供宿主选择。

四、文档明确兼容范围

在SDK接入文档中明确标注：

AndroidX兼容说明

1、最低兼容AndroidX Core 1.8.0+。

2、推荐宿主使用AndroidX BOM统一版本。

3、若宿主使用Support库，请集成SDK的support版本（v1.0.0-support）。

### 8.7、依赖管理总结

1、SDK依赖第三方库的核心方式是远程Maven依赖（主流）和本地AAR/JAR依赖，源码依赖仅用于深度定制场景。

2、避免依赖冲突的核心是Shade重打包（隔离）、使用compileOnly弱化依赖、排除无用传递依赖。

3、依赖传递可通过exclude、transitive=false、api/implementation可见性控制，减少冲突风险。

4、依赖打包进SDK用shadow/fat-aar，远程依赖需文档明确版本要求，由宿主统一管理。

5、多SDK集成时，宿主侧通过ext变量/BOM/resolutionStrategy统一版本，强制解决冲突。

6、AndroidX兼容需SDK仅依赖AndroidX、使用版本区间、避免高版本独有API，必要时提供双版本SDK。
