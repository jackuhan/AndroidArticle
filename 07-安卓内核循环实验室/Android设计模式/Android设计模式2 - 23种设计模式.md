原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483896&idx=1&sn=acd52ccefd9cfc3fb9b352b051a90285&chksm=c3d6b4bdf4a13dab53de48a23d1a9a8a2443a7354dea64e32afe8088d71d898128d5a3e016ca

# Android设计模式2 - 23种设计模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-30 14:00

![封面图](Android设计模式2_-_23种设计模式_img_01.jpg)


如果说 SOLID 六大原则是写代码的“心法内功”，那么 GoF 总结的 **23 种经典设计模式** 就是大厂工程师在解决实际问题时总结出的“实战招式”。

在 Android 开发中，从系统的 `Activity` 生命周期到 `Binder` 跨进程通信，再到日常使用的三方库（如 OkHttp、Glide、Retrofit），设计模式无处不在。搞懂这 23 种设计模式，写代码不再踩坑，看系统源码就像看小说一样顺畅。

## 一、 创建型模式（Creational Patterns）

**核心关注点：** 搞定“对象怎么造”。不用每次都硬敲 `new`，用更聪明、更安全的方式把对象造出来，实现“造对象”与“用对象”的分离。

### 1. 单例模式（Singleton Pattern）

- **模式定义：** 独一无二。保证全系统运行期间某类只有一个独苗实例，大家都通过统一入口找到它。
- **实现方案：** 在《Android源码设计模式》书中剖析了饿汉式、懒汉式、DCL 双重检查锁（Double-Check Lock）、静态内部类、枚举以及容器集中管理等多种实现方式。
- **Android 源码/实战：** 各种 `SystemService` 管理类（如 `LayoutInflater.from(context)` 背后依赖的 `ContextImpl` 实例服务容器）。

### 2. 建造者模式（Builder Pattern）

- **模式定义：** 拼积木。把复杂对象的构建步骤拆开，参数太杂时一步步链式组装，最后一次性盖好。
- **核心优势：** 解决多参数构造函数混乱易错的问题，点哪配哪，阅读起来像自然语言。
- **Android 源码/实战：** 经典的 `AlertDialog.Builder`、`OkHttpClient.Builder` 以及图片加载库 `ImageLoader` 的配置对象构建。

### 3. 原型模式（Prototype Pattern）

- **模式定义：** 复制粘贴。重新造一个对象太费劲时，直接基于现成对象 `Ctrl+C / Ctrl+V` 克隆一个全新的出来。
- **核心考点：** 浅拷贝（只复制基本类型，引用对象大家共用）与深拷贝（递归复制所有引用对象，彻底隔离）的区别，以及防止外部篡改只读对象的“保护性拷贝”。
- **Android 源码/实战：**`Intent.clone()` 方法、`Bundle` 的深浅拷贝实现。

### 4. 工厂方法模式（Factory Method Pattern）

- **模式定义：** 权限下放。父类只管制定生产标准和接口，具体真正实例化哪一个产品，让子类自己说了算。
- **核心优势：** 遵循开闭原则（OCP），以后想加新产品，直接加新工厂子类就行，不用动旧代码。
- **Android 源码/实战：**`BitmapFactory` 解析各种来源的图片（如 `decodeFile`、`decodeResource`）。

### 5. 抽象工厂模式（Abstract Factory Pattern）

- **模式定义：** 套餐打包。不只造单品，而是提供一个统一接口，成套成套地生产一整组互相配套的相关产品。
- **与工厂方法对比：** 工厂方法关注“造单独一个产品”，抽象工厂关注“造一整套产品族”。
- **Android 源码/实战：** Android 中各种跨平台或主题换肤框架的对象族创建。

## 二、 结构型模式（Structural Patterns）

**核心关注点：** 搞定“组件怎么拼”。就像搭积木一样，把不同的类和对象组合起来，搭建出稳固又灵活的大结构。

### 1. 代理模式（Proxy Pattern）

- **模式定义：** 找个中介。不直接找目标对象干活，而是找个代理人/代购，由它在前面帮你把关或做额外处理。
- **分类：** 静态代理与动态代理（如 Java 反射 `InvocationHandler`）。
- **Android 源码/实战：****Binder 与 AIDL 通信机制**（客户端持有的 `Proxy` 对象代理远程 `Stub` 服务的具体执行）。

### 2. 组合模式（Composite Pattern）

- **模式定义：** 树状结构。把单个小零件和包含一堆零件的大容器一视同仁，像树枝和树叶一样一层层嵌套。
- **Android 源码/实战：**`View` 与 `ViewGroup` 视图树架构（`ViewGroup` 既继承自 `View` 自身也是一个容器）。

### 3. 适配器模式（Adapter Pattern）

- **模式定义：** 转接头。两个接口不兼容凑不到一起？加个“三脚转两脚”的转换器，让它们立马能协同工作。
- **形式：** 分为类适配器（继承）和对象适配器（组合）。
- **Android 源码/实战：**`RecyclerView.Adapter` 与 `ListView` 的 `ListAdapter`，把后台数据转化为前台 UI 界面。

### 4. 装饰模式（Decorator Pattern）

- **模式定义：** 套外套/穿装备。在不改动原本对象的情况下，动态地给它套上一层新功能，比直接继承写死更灵活。
- **Android 源码/实战：**`Context` 架构（`ContextWrapper` 内部持有 `ContextImpl` 实例并包装具体逻辑）。

### 5. 享元模式（Flyweight Pattern）

- **模式定义：** 共享复用。相同或相似的小对象重复利用，绝不浪费内存去频繁创建新对象。
- **Android 源码/实战：****Android 消息机制** 中的 `Message.obtain()` 消息复用池。

### 6. 外观模式（Facade Pattern）

- **模式定义：** 统一前台/接待处。内部子系统再复杂再混乱，对外只留一个简单好用的统一接口门面。
- **Android 源码/实战：** Android 系统资源加载（`Resources.getDrawable()` 整合底层 `AssetManager` 检索与解析）。

### 7. 桥接模式（Bridge Pattern）

- **模式定义：** 解绑分家。把“做什么（抽象）”和“怎么做（实现）”拆开，让两边各自自由变化，互不干扰。
- **Android 源码/实战：**`Window`（抽象部分）与 `WindowManagerService`（具体实现部分）的分离交互。

## 三、 行为型模式（Behavioral Patterns）

**核心关注点：** 搞定“干活怎么分工”。解决对象之间怎么打交道、怎么传消息、怎么分工合作。

### 1. 策略模式（Strategy Pattern）

- **模式定义：** 随时换方案。把不同的算法分别打包成独立的“锦囊”，业务想用哪个方案随时替换。
- **Android 源码/实战：** 属性动画中的 `TimeInterpolator`（时间插值器） 与 `TypeEvaluator`（估值器）。

### 2. 状态模式（State Pattern）

- **模式定义：** 状态变了，行为跟着变。对象内部状态发生变化时，自动切换对应的行为，不用写满屏臃肿的 `if-else`。
- **Android 源码/实战：** 系统 `StateMachine`（如 **Wi-Fi 状态管理** 和蓝牙连接状态流转）。

### 3. 责任链模式（Chain of Responsibility Pattern）

- **模式定义：** 接力棒/踢皮球。把处理请求的对象连成一条链，请求沿着链条往前传，谁能处理谁就接手。
- **Android 源码/实战：****Android 视图事件分发机制**（`dispatchTouchEvent` -> `onInterceptTouchEvent` -> `onTouchEvent`）以及 OkHttp 的拦截器链（`Interceptor`）。

### 4. 解释器模式（Interpreter Pattern）

- **模式定义：** 专属翻译官。给特定的规则或语法配一个专属解释器，专门用来解析和执行这些规则。
- **Android 源码/实战：**`PackageManagerService` 中对 `AndroidManifest.xml` 清单文件的解析流程（`PackageParser`）。

### 5. 命令模式（Command Pattern）

- **模式定义：** 发号施令。把每个操作请求封装成一个个独立的“命令对象”，方便排队执行、记录日志或随时撤销。
- **Android 源码/实战：****Android 事件输入系统**（`InputManagerService` 分发 KeyEvents）以及 `Handler.post(Runnable)` 任务排队。

### 6. 观察者模式（Observer Pattern）

- **模式定义：** 订阅号通知。当被关注的主题状态一变，所有关注它的“粉丝/观察者”都会自动收到更新通知。
- **Android 源码/实战：**`LiveData`、`RxJava`、`BroadcastReceiver` 广播机制及 `DataSetObserver`。

### 7. 备忘录模式（Memento Pattern）

- **模式定义：** 游戏存档。在不破坏封装性的前提下，把对象此时的状态存起来，万一出错能随时快照还原。
- **Android 源码/实战：** Activity 状态恢复机制 `onSaveInstanceState(Bundle)` 与 `onRestoreInstanceState`。

### 8. 迭代器模式（Iterator Pattern）

- **模式定义：** 顺序数数。不管内部数据是用数组还是链表存的，统一提供一个“下一个”的方法，让你顺次去遍历。
- **Android 源码/实战：** 数据库查询返回的 `Cursor`**（游标对象）**。

### 9. 模板方法模式（Template Method Pattern）

- **模式定义：** 固化流程骨架。在父类里先把大体步骤框架搭好，具体的个别细节步骤留给子类去补充实现。
- **Android 源码/实战：**`Activity`**生命周期回调**（`onCreate`、`onStart`、`onResume` 等定义了页面创建骨架，开发者重写具体步骤）。

### 10. 访问者模式（Visitor Pattern）

- **模式定义：** 顾客上门。在不改动内部数据结构的前提下，允许外部不同的“访问者”进来做不同的业务操作。
- **Android 源码/实战：** APT 注解处理器中的 `ElementVisitor`（在编译期解析语法树节点）。

### 11. 中介者模式（Mediator Pattern）

- **模式定义：** 拉群统一管。大家不要私下乱成一团互相引用，所有沟通和交互都通过“中介/群主”来转达协调。
- **Android 源码/实战：**`KeyguardMediator`（锁屏中介者，协调锁屏状态与电源管理、UI 状态等多个组件交互）。

## 四、 23种设计模式速查地图

| **分类** | **设计模式** | **核心设计诉求** | **Android 典型实现 / 源码范例** |
| --- | --- | --- | --- |
| **创建型** | **单例模式** | 保证全局唯一实例 | 系统服务管理、DCL/静态内部类单例 |
|  | **Builder 模式** | 链式配置与复杂对象构建分离 | `AlertDialog.Builder` |
|  | **原型模式** | 对象的快速复制与隔离 | `Intent.clone()`   、深浅拷贝 |
|  | **工厂方法** | 实例化解耦，符合 OCP | `BitmapFactory`    解析 |
|  | **抽象工厂** | 产品族对象的统一创建 | 主题/皮肤创建工厂 |
| **结构型** | **代理模式** | 控制目标访问或增强功能 | `Binder`    与 `AIDL`    通信机制 |
|  | **组合模式** | “部分-整体”树形结构 | `View`    与 `ViewGroup` |
|  | **适配器模式** | 不兼容接口转换 | `RecyclerView.Adapter` |
|  | **装饰模式** | 动态给对象增加功能 | `Context`    与 `ContextImpl` |
|  | **享元模式** | 细粒度对象共享复用 | `Message`    消息池复用机制 |
|  | **外观模式** | 为子系统提供统一入口 | `Resources`    资源加载 |
|  | **桥接模式** | 抽象与实现独立演化 | `WindowManagerService`    架构 |
| **行为型** | **策略模式** | 算法可互相替换 | 动画插值器 `TimeInterpolator` |
|  | **状态模式** | 内部状态变化引发行为变化 | Wi-Fi 状态管理机 |
|  | **责任链模式** | 沿链条传递处理请求 | Touch 事件分发、OkHttp 拦截器 |
|  | **解释器模式** | 语法/文法解释解析 | `PackageParser`    解析清单文件 |
|  | **命令模式** | 请求封装为对象解耦 | `InputManagerService`    输入系统 |
|  | **观察者模式** | 一对多发布/订阅通知 | `LiveData`    / `RxJava` |
|  | **备忘录模式** | 保存与恢复状态 | `onSaveInstanceState` |
|  | **迭代器模式** | 顺序遍历聚合元素 | `Cursor`    游标遍历 |
|  | **模板方法** | 固化算法骨架 | `Activity`    生命周期机制 |
|  | **访问者模式** | 不改变类定义的前提下新增操作 | APT 中的 `ElementVisitor` |
|  | **中介者模式** | 网状复杂交互转为星型控制 | `KeyguardMediator`    锁屏管理 |
