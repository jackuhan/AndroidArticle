# 设计模式与 Android 工程专家总纲

这份文档融合原目录中的 Markdown、`Project.simp`、`UI.simp`、`Ibinder.simp`、`线程.simp`、`ListView设计模式.simp`、XMind 和 UML 图片信息。它的目标不是背诵模式定义，而是训练一名资深开发者识别变化、设计边界、建立契约、控制运行时成本，并把抽象落到 Android Framework 和线上工程。

阅读时始终追问四件事：

1. 哪一类变化正在发生？创建、算法、状态、接口、协作、数据结构还是运行时边界？
2. 变化应该被隔离在调用方、抽象层、实现层还是组装层？
3. 新增的抽象是否真的降低了变更传播范围，还是只增加了跳转和调试成本？
4. 这套设计在主线程、Binder、生命周期、内存、异常、取消和长尾延迟上是否成立？

---

## 一、从“模式名称”升级到“变化模型”

### 1. 模式的真正作用

模式是稳定协作关系的经验抽象，不是类名模板。一个模式值得引入，必须能回答：

- 它隔离了什么变化？
- 变化发生时，哪些文件、模块、测试和发布面不需要修改？
- 调用链、对象数量、线程切换、序列化、内存和故障传播增加了什么成本？
- 如何观测它是否真的降低了风险？

```text
需求变化
   |
   v
识别变化轴
   |
   +--> 创建方式       Factory / Builder / Prototype / DI
   +--> 接口不兼容     Adapter / Facade
   +--> 两个独立维度   Bridge
   +--> 动态叠加职责   Decorator / Chain
   +--> 访问控制边界   Proxy
   +--> 算法替换       Strategy / Template Method
   +--> 状态迁移       State / FSM
   +--> 一对多通知     Observer / Pub-Sub
   +--> 请求生命周期   Command / Memento
   +--> 多方协作       Mediator
   +--> 稳定结构多操作 Visitor / Iterator
   +--> 对象规模       Flyweight / Pool
```

### 2. 模式、框架、架构的层级

```text
架构模式：模块、进程、数据流、部署和故障域
    ↓
设计模式：对象协作、职责分配、依赖方向
    ↓
语言机制：接口、泛型、委托、反射、注解、协程
    ↓
实现细节：线程、锁、队列、缓存、序列化、生命周期
```

`Proxy` 可以在一个方法调用中出现，也可以成为 Binder 的跨进程协议；`Observer` 可以是进程内回调，也可以扩展为带持久化和重试的事件系统。名称相同，不代表契约、故障模型和性能相同。

### 3. 设计评审的最小闭环

```text
需求/约束
  -> 变化轴与不变量
  -> 稳定接口和所有权
  -> 组装/执行时序
  -> 异常、取消、重试、恢复
  -> 性能与可观测性
  -> 替换实现和回滚测试
```

---

## 二、六大原则的工程化解释

### 1. SRP：按变化原因拆职责

单一职责不是“一个类只有一个方法”，而是“一个类只有一类主要变化原因”。变化原因可以来自业务规则、存储、网络协议、线程策略、UI 生命周期、监控策略或权限策略。

`ImageLoader` 同时处理缓存、下载、线程调度和 `ImageView` 更新时，缓存策略变化会触碰加载流程，View 生命周期变化会触碰网络代码，测试也必须创建全部依赖。合理边界通常是：

```text
UseCase/ImageLoader
  ├─ ImageCache       <- 内存、磁盘、双缓存变化
  ├─ ImageDownloader  <- 网络、解码、重试变化
  ├─ Dispatcher       <- 并发度、队列、取消变化
  └─ UiSink           <- View/Compose、生命周期变化
```

拆分前先测量：变更传播范围、独立测试价值、复用概率和错误隔离收益。为每个 getter、wrapper 都创建类会造成“形式上的 SRP”和更差的可读性。

### 2. OCP：把高概率变化留在扩展点

开闭原则不是禁止修改，而是让稳定抽象少改，让新增实现成为主要扩展路径。抽象层必须稳定、接口参数使用抽象类型、扩展实现不能偷偷扩大公共契约。

```kotlin
interface ImageCache {
    fun get(key: String): Bitmap?
    fun put(key: String, value: Bitmap)
}

class ImageLoader(private val cache: ImageCache) {
    fun load(key: String): Bitmap? = cache.get(key)
}
```

扩展点的代价是注册、配置、版本兼容、初始化顺序和失败回退。不要为了假想需求把每个分支都插件化；只抽象真实、稳定、可能独立变化的轴。

### 3. LSP：替换的是契约，不是类名

子类型可替换的前提是调用者关于输入、输出和不变量的假设仍成立：

- 不能收紧前置条件，例如父接口接受任意非空 URL，子类只接受特定域名。
- 不能削弱后置条件，例如父接口保证失败返回明确错误，子类静默返回空对象。
- 不能悄悄改变线程、时序、幂等性、回调次数、异常类型和资源所有权。
- 无法实现父类语义时，应使用组合或窄接口；不要让“只读对象”继承带写操作的抽象。

Android 中很多替换问题不在方法签名，而在生命周期和线程契约：一个实现把回调从主线程切到后台线程，也可能破坏 LSP。

### 4. DIP：高层策略依赖稳定端口

高层业务和低层实现都依赖抽象，依赖方向指向业务边界：

```text
业务 UseCase -> Port(interface) <- Retrofit / Room / File / Binder Adapter
                         ^
                   Fake / Test Double
```

构造器注入使依赖完整且不可变；`set` 注入适合可选依赖但存在半初始化；Service Locator/依赖查找集中管理却隐藏依赖。依赖注入不等于依赖倒置，真正重要的是抽象的拥有者和依赖方向。

### 5. ISP：接口是对客户端的承诺

接口应按客户端角色和用例隔离，而不是做一个所有模块都要实现的万能接口。接口越大，增加方法时越容易造成无关模块编译、实现和发布风险。

```kotlin
interface BookQuery {
    fun byAuthor(author: String): List<Book>
    fun byTitle(title: String): List<Book>
}

interface AdminBookQuery {
    fun complexQuery(condition: Query): List<Book>
}
```

遗留大接口难以修改时，用 Adapter 对外暴露窄端口；接口拆得过细又会增加组装复杂度，因此应以客户端独立变化为依据。

### 6. LoD：减少知识耦合，不是减少所有调用

`a.getB().getC().doX()` 将对象图暴露给调用方，中间结构一变就会传播。把流程和不变量收回拥有这些知识的对象，只暴露业务语义命令：

```kotlin
interface InstallWizard { fun run() }

class DefaultInstallWizard : InstallWizard {
    override fun run() {
        checkEnvironment()
        copyFiles()
        register()
    }
    private fun checkEnvironment() {}
    private fun copyFiles() {}
    private fun register() {}
}
```

不要为了 LoD 制造只做转发的对象；如果新对象不拥有状态、不封装不变量、不形成稳定边界，它只增加间接层。

### 7. 合成复用：默认选择组合

继承同时共享实现、状态和扩展点，父类修改会向子类传播；组合把依赖变成可替换对象，更利于测试和运行时组装。继承适合稳定的 `is-a` 关系，并且子类完整满足父类契约的场景。

---

## 三、创建型模式：控制对象构造和生命周期

### 1. Simple Factory、Factory Method、Abstract Factory

```text
Simple Factory：Client -> Factory(type) -> Product
Factory Method：Client -> ConcreteFactory -> ConcreteProduct
Abstract Factory：Client -> ProductFamilyFactory -> {ProductA, ProductB, ...}
```

| 模式 | 解决的问题 | 扩展代价 | 适用边界 |
|---|---|---|---|
| Simple Factory | 集中少量类型分支 | 新产品修改工厂 | 产品少、变化低 |
| Factory Method | 把创建延迟给具体工厂 | 新增产品通常新增工厂 | 产品实现常扩展 |
| Abstract Factory | 保证一组相关产品匹配 | 工厂和产品层级较多 | 平台、主题、版本产品族 |

工厂隔离的是创建决策，不是所有业务分支。若只有一个稳定构造函数，直接构造或 DI Provider 更清楚。

### 2. Builder：把非法状态挡在 `build()` 之前

适合可选参数多、参数组合有约束、构建过程复杂或需要不可变结果的对象。`build()` 应做跨字段校验，结果对象应复制可变集合，避免 Builder 后续修改影响 Product。

```kotlin
data class Request private constructor(
    val url: String,
    val timeoutMs: Long,
    val headers: Map<String, String>
) {
    class Builder(private val url: String) {
        private var timeoutMs = 5_000L
        private val headers = linkedMapOf<String, String>()
        fun timeoutMs(value: Long) = apply { require(value > 0); timeoutMs = value }
        fun header(k: String, v: String) = apply { headers[k] = v }
        fun build() = Request(url, timeoutMs, headers.toMap())
    }
}
```

### 3. Singleton：唯一性必须有边界

先问唯一性是进程内、用户会话、设备级还是跨进程。Android 多进程中每个进程都有自己的静态单例，进程重启也会丢失状态。

- Kotlin `object`、Java 静态内部类依赖类初始化的线程安全。
- DCL 必须使用 `volatile`，否则可能发布未完整构造的对象。
- Java 枚举单例具备序列化和反射抵抗能力，但不适合需要继承的类型。
- 不要把 Activity、View、短生命周期回调对象放入进程级单例。
- 单例如果包含缓存、线程池或订阅关系，必须有关闭、淘汰和观测策略。

“全局可访问”不等于“生命周期合理”，很多单例实际上是隐藏依赖和全局可变状态。

### 4. Prototype：复制语义比 `copy()` 更重要

浅拷贝会共享可变子对象，深拷贝成本高且可能复制不可复制资源。Kotlin `data class.copy()` 是浅拷贝；Context、线程、锁、文件句柄等资源不应通过对象复制传播。原型适合模板配置、AST 节点、批量构建数据，不适合随意复制带外部资源的运行时对象。

---

## 四、结构型模式：控制组合、访问和规模

### 1. Adapter：转换接口，不隐藏业务决策

类适配器依赖继承，适配范围受限；对象适配器通过组合持有 `Adaptee`，可适配多个实现，也更符合合成复用。Adapter 应完成字段、错误和协议转换，不应吞掉业务错误或承担完整用例编排。

Android 的 `RecyclerView.Adapter` 把数据源协议转换成 ViewHolder 展示协议；旧 API 到新 API 的兼容层也是 Adapter。

### 2. Facade：稳定的用例入口

Facade 收敛多个子系统的调用顺序，让上层不依赖内部结构。好的 Facade 明确线程、事务、错误和生命周期；坏的 Facade 会吞错并膨胀成万能 Manager。Facade 可以组合 Repository、缓存、远程服务和事务，但不应把所有底层能力原样转发。

### 3. Bridge：拆开两个独立变化轴

```text
RemoteControl(抽象) ----> Device(实现接口)
       |                        |
AdvancedRemote        Tv / Speaker / CarDevice
```

抽象种类和实现平台都可能独立扩展时使用 Bridge，可避免 `抽象数量 × 平台数量` 的子类乘积。只有一个维度变化时，Bridge 可能是过度设计。

### 4. Decorator：动态组合职责

装饰器与被装饰对象实现相同接口，持有下一个组件，运行时叠加能力。日志、缓存、重试、鉴权、压缩和指标采集都适合表达为装饰器或显式 Pipeline。

```text
Request
  -> RetryDecorator
  -> MetricsDecorator
  -> AuthDecorator
  -> RealRequest
```

必须规定顺序、异常传播、幂等性、超时预算、重入和重复安装检测。链过长会增加栈深、对象数和每次调用成本；强顺序依赖的能力应使用命名清晰的 Pipeline。

Java IO 的 `InputStream -> FilterInputStream -> BufferedInputStream/DataInputStream` 是经典案例：底层流提供基础能力，装饰器叠加缓冲和类型读取。

### 5. Proxy：控制访问边界

代理与真实对象提供相同接口，可实现延迟加载、权限、缓存、远程调用、线程切换、审计和隔离。静态代理语义清晰；动态代理适合横切拦截，但会引入反射/生成代码、栈信息不直观和签名限制。

```text
Client -> Subject
           |
         Proxy --权限/缓存/线程/远程协议--> RealSubject
```

Proxy 和 Decorator 都持有同接口对象，区别在意图：Decorator 叠加职责，Proxy 控制访问。实际实现可以同时具有两种性质，判断时看契约和边界。

### 6. Composite：透明处理树结构

View 树、文件目录、表达式树和组织结构适合 Composite：叶子和容器实现统一接口。代价是客户端容易忽略节点类型差异，递归深度、遍历次数和容器职责需要显式控制。组合模式用接口透明性换取部分 SRP，需要防止容器承载过多语义。

### 7. Flyweight：共享不可变内在状态

将可共享的内在状态与每次使用的外在状态分离，通过池或缓存减少大量细粒度对象。共享对象必须不可变或有严格同步，池必须设计上限、淘汰、弱引用、并发访问和泄漏检测。对象复用不一定带来收益，缓存命中率和对象创建成本必须用 trace/内存数据验证。

---

## 五、行为型模式：控制算法、状态和协作

### 1. Strategy 与 Template Method

两者都隔离算法变化，但扩展方向不同：

| 维度 | Strategy | Template Method |
|---|---|---|
| 变化位置 | 整体算法 | 算法中的局部步骤 |
| 组装方式 | 组合/注入 | 继承/覆写 |
| 运行时替换 | 方便 | 受继承结构限制 |
| 典型风险 | 策略对象和配置增多 | 脆弱基类、钩子误用 |

优先使用 Strategy；只有流程骨架稳定、子类天然属于同一抽象时使用 Template Method。`View.draw()` 固定绘制流程并调用 `onDraw()` 等钩子，是模板方法思想的 Framework 体现；不要把所有页面差异塞进一个 Adapter 或基类的条件分支。

### 2. State 与 FSM

Strategy 表示“选择算法”，策略之间通常互不持有上下文；State 表示“对象当前状态决定行为，并可能触发状态转移”，状态之间有协作关系。订单、播放器、连接、下载、页面和权限流程适合 FSM。

```text
当前状态  事件       守卫       动作              下一状态
Idle      Start      可用       创建任务          Running
Running   Success    -          发布结果          Succeeded
Running   Fail       可重试     记录退避          WaitingRetry
Running   Cancel     -          取消资源          Cancelled
```

生产 FSM 必须定义非法事件、重复事件、并发事件、超时、持久化恢复和状态迁移日志。状态数增长后拆分子状态机或采用表驱动。不要让外部直接修改 Context 状态。

### 3. Observer 与发布订阅

经典 Observer 是 Subject 持有 Observer 引用，注册、通知、撤销构成一对多依赖。推模型直接传递事件数据，简单但事件容易膨胀；拉模型传递 Subject 引用，灵活但扩大耦合并可能需要强转。

```text
状态更新 -> 不可变快照事件 -> Dispatcher -> observers
                                  |
                             main/io/default
```

关键契约：状态先更新再通知；观察者之间不能依赖通知顺序；观察者异常要隔离；订阅要可取消且绑定生命周期；异步通知要定义背压、丢弃、合并和重试。`LiveData`、`Flow`、Compose state 都是观察/订阅思想的实现，但粘性、背压、线程和生命周期语义不同。

发布订阅比经典 Observer 多了 Broker/Bus，双方可不直接持有引用，但也引入路由、交付、持久化和诊断成本。不要把所有事件流都统称为“观察者模式”。

### 4. Command：把请求变成可治理对象

Command 将调用者和接收者解耦，使请求可排队、重试、记录、撤销、审计或组合。必须定义幂等键、重试副作用、执行超时、持久化快照和失败恢复。普通同步方法调用不需要强行包装成 Command。

### 5. Chain of Responsibility：处理管线

责任链把处理者串联，适合拦截器、校验器、事件分发和请求处理。明确“继续、终止、异常”的语义，顺序必须可追踪，链条动态变化要防止循环引用。链条每增加一层，都要计算额外调用、分配和超时预算。

### 6. Mediator：把网状依赖变成中心协调

聊天室、表单联动、复杂 UI 状态协作可用 Mediator。它减少同事对象的直接引用，但可能变成新的 God Object；按业务用例拆分中介者，保持消息方向、事务边界和线程模型清晰。

### 7. Visitor：稳定元素结构上的多种操作

Visitor 用双分派把操作移出元素类，适合 AST、注解处理、编译器 IR 等“元素类型稳定、操作经常增加”的结构。新增元素类型会迫使所有 Visitor 增加方法；访问者常需读取元素内部数据，封装性成本高。业务实体类型和字段频繁变化时，不要强行使用 Visitor。

### 8. Iterator、Memento、Interpreter

- Iterator 隐藏集合内部表示，提供统一遍历和多种遍历策略；现代集合与 Kotlin `Sequence` 已提供大部分能力，仍需关注惰性求值、资源关闭、并发修改和迭代器生命周期。
- Memento 保存可恢复快照，适合撤销、草稿和进程恢复；快照必须有版本、大小、敏感字段和恢复失败策略。
- Interpreter 用于小型 DSL；语法增长后应转 AST + parser，避免解释器变成不可维护的条件树。

---

## 六、AOP、IoC、SPI、泛型和 UML

### 1. AOP：横切关注点的边界纪律

AOP 适合日志、埋点、事务、权限、耗时统计等横切逻辑。它解决的是“功能横向散落且与业务耦合”，不是所有重复代码都需要切面。

工程风险：切点过宽、代理层级过深、反射成本、异常栈不直观、事务/线程上下文丢失、测试难以定位。切面必须有明确命名、开关、采样、耗时预算和故障回退。

### 2. IoC、DI、Service Locator

IoC 是控制权转移；DI 和依赖查找是两种实现。DI 依赖显式、易测试，Service Locator 组装集中但隐藏依赖。构造器注入最适合必需依赖；可选依赖应显式表达默认值和缺失行为。

### 3. SPI：稳定契约 + 运行时发现

SPI 由调用方定义扩展契约，实现方提供实现，运行时发现并装配。需要设计优先级、冲突处理、类加载器隔离、版本兼容、初始化失败、回退和 Android 启动/体积成本。内部只有一个实现时，普通 DI 比 SPI 更简单。

### 4. 泛型：编译期约束和 API 方向

Java 泛型不变，`List<Dog>` 不是 `List<Animal>`；PECS：Producer Extends，Consumer Super。

```java
void feedAll(List<? extends Animal> values) {
    Animal value = values.get(0);
}

void addDogs(List<? super Dog> values) {
    values.add(new Dog());
}
```

JVM 大多进行类型擦除：不能直接 `new T()`、`T.class`，不能可靠检查 `List<String>` 的运行时元素类型；原始类型和 unchecked cast 会把错误推迟到运行期。Kotlin `out`/`in` 表达声明点变型，`inline reified` 只在内联调用处恢复部分类型信息，并不改变 JVM 泛型整体的擦除事实。

泛型不代表线程安全、背压或生命周期；这些必须成为独立 API 契约。公共 API 的类型边界属于源码兼容契约，改变上界、下界和变型会影响调用方。

### 5. UML：画清所有权、替换和时序

| 关系 | 代码表现 | 评审重点 |
|---|---|---|
| 泛化 Generalization | 继承 | 子类型契约、父类脆弱性 |
| 实现 Realization | 实现接口 | 接口稳定性、客户端依赖 |
| 关联 Association | 成员引用 | 生命周期、双向引用、泄漏 |
| 聚合 Aggregation | 外部对象传入并持有 | 所有权相对独立 |
| 组合 Composition | 整体创建并管理部分 | 生命周期绑定 |
| 依赖 Dependency | 参数/局部变量/静态调用 | 短期使用、方向和全局状态 |

聚合与组合不能只看语法，需要看创建方、销毁方和所有权。时序图必须画线程、同步/异步、回调、异常和取消路径；用例图必须画清系统边界和角色。

---

## 七、Android Framework 映射：模式必须服从运行时

### 1. Binder：远程 Proxy/Stub 的完整链路

```text
Client process                         Server process
IInterface / Proxy                     Stub / Service implementation
      |                                      ^
      | Parcel + transact()                  | onTransact()
      +------------ Binder driver -----------+
                                             |
                                   Binder thread pool
```

`AIDL` 生成的 `Proxy` 和 `Stub` 把接口方法转换为 transaction code、`Parcel` 编解码和 `onTransact()` 分发。它同时体现 Proxy、Adapter 和模板式分发。

必须掌握：

- Binder transaction 有大小限制，大 Bitmap、长列表和大 JSON 应改用文件描述符、共享内存或内容 URI。
- 同步 Binder 调用阻塞调用线程，主线程调用慢服务会造成卡顿；服务端实现不能假设调用来自主线程。
- 服务端入口通常运行在 Binder 线程池；需要串行时显式切到 executor/Looper。
- `RemoteException`、进程死亡、权限校验、接口版本和异常映射都是协议的一部分。
- `oneway` 改变返回语义和调度，不是隐藏耗时和背压的万能开关。

### 2. Android 线程、进程和组件回调

```text
进程
  ├─ Main Looper/MessageQueue：组件生命周期、UI 事件、默认回调
  ├─ Binder thread pool：远程 Binder 入口
  ├─ 自建线程池/协程：后台任务
  └─ RenderThread：部分渲染工作
```

启动远程 `Service` 时，AMS 通过 Binder 调度目标进程主线程完成组件创建和生命周期回调；客户端对远程接口的同步调用通常在服务端 Binder 线程处理。不能把“远程 Service 的所有代码都在 Binder 线程”或“所有组件回调都永远在主线程”当成通用结论，必须结合调用路径、进程和 API 契约。

线程设计要显式定义：dispatcher、队列容量、拒绝策略、取消、超时、线程亲和性、锁顺序和资源释放。裸 `Thread` 缺少这些治理能力，线程池也必须有边界，避免无限队列导致内存和尾延迟失控。

### 3. View 绘制和 SurfaceView

```text
状态变化/子线程
       | post / invalidate
       v
ViewRootImpl.requestLayout / invalidate
       |
Choreographer vsync callback
       |
performTraversals
  -> measure -> layout -> draw
       |
RenderThread / GPU
       |
BufferQueue -> SurfaceFlinger 合成 -> Display
```

`ViewGroup`/`View` 是 Composite；`View.draw()` 固定流程并调用 `onDraw()` 等钩子，体现 Template Method；`invalidate()` 是请求下一帧重绘的通知。`WMS` 管理窗口和层级，`SurfaceFlinger` 负责合成，不能简单描述成 WMS 直接调用每个 View 的 `draw()`。

UI 卡顿要拆分为：主线程 CPU、锁等待、同步 Binder、磁盘/网络、GC、布局深度、过度绘制、RenderThread 和 SurfaceFlinger 合成。只用 `postInvalidate()` 解决跨线程绘制，会掩盖状态数据竞争和 View 生命周期泄漏。

`SurfaceView`/`TextureView` 不是“后台线程直接修改 View”：SurfaceView 提供独立 Surface，应用可在专用线程绘制到该 Surface，SurfaceFlinger 再参与合成。仍需处理 `surfaceCreated/surfaceChanged/surfaceDestroyed`、线程停止、Buffer 生命周期和 Activity 重建。

### 4. ListView/RecyclerView Adapter

```text
DataSource -> Adapter(Target protocol) -> View/ViewHolder
                              |
                     create / bind / recycle
```

`getCount()`、`getItem()`、`getItemId()`、`getView()` 构成 ListView 适配协议；`BaseAdapter` 提供通用骨架，具体 Adapter 只承担页面特殊绑定。`RecyclerView.Adapter` 明确区分创建与绑定，配合 ViewHolder、Diff、稳定 ID、payload 和预取降低重复工作。

绑定时必须覆盖全部可变 UI 状态，不能依赖上一个 holder 的残留状态。评估 Adapter 优化要看创建数、绑定耗时、布局次数、内存、帧时间和滚动长尾，而不是只看平均 FPS。

### 5. Android 中的模式映射

| 机制 | 模式组合 | 重点风险 |
|---|---|---|
| AIDL 生成代码 | Proxy + Adapter + Template | Parcel、线程池、死亡和版本 |
| View/ViewGroup 树 | Composite + Template | 遍历、布局和递归成本 |
| `View.draw()`/回调 | Template Method | 主线程预算、钩子契约 |
| `RecyclerView.Adapter` | Adapter + 复用 | 完整绑定、稳定 ID、Diff |
| `LiveData`/`Flow` | Observer | 生命周期、背压、线程、粘性 |
| OkHttp Interceptor | Chain + Decorator | 顺序、超时、异常、重复拦截 |
| Repository/DataSource | Facade + DIP | 缓存一致性、错误映射 |
| 路由/导航 | Command + Factory | 参数契约、回退栈、恢复 |

---

## 八、性能、可观测性和故障治理

设计模式增加的不是只有类数量，还可能增加对象分配、调用深度、反射、线程切换、Binder 序列化、锁竞争和缓存持有。每层抽象都要回答“成本在哪里、如何观测、失败如何回退”。

### 1. 端侧指标

- 主线程：帧耗时、`Choreographer` missed frame、布局/绘制耗时、同步 Binder、GC、锁等待。
- Binder：调用次数、payload 大小、服务端排队、执行、返回和死亡重连。
- 线程池：活跃线程、队列长度、拒绝数、任务等待、取消和超时。
- 观察者/事件：订阅数、通知耗时、丢弃/合并数、单订阅者异常和生命周期泄漏。
- 缓存/享元：命中率、淘汰数、对象复用率、内存峰值和泄漏。

### 2. 长尾而非平均值

至少按版本、设备、场景、进程和线程记录 P50/P95/P99。平均值可能掩盖低端设备、冷启动、Binder 堵塞、GC 或队列堆积造成的长尾。模式引入前后应做同场景对比，记录 CPU、内存、功耗和尾延迟。

### 3. 上报和治理闭环

```text
端侧采集 -> 本地采样/批处理 -> 上报队列 -> 服务端解析/索引
      ^                                  |
      +---- 版本/设备/场景回归与发布门禁 <+
```

端侧要控制采样、批量、磁盘占用、失败重试和网络功耗；服务端要按版本、设备、场景建立索引，计算分位数并关联 trace；治理侧要把问题转成回归测试和发布门禁。只在端侧打印耗时，无法形成长期闭环。

---

## 九、常见反模式和替代策略

| 反模式 | 真实问题 | 替代策略 |
|---|---|---|
| 为模式而模式 | 间接层增加但变化未隔离 | 先写变化轴和删除标准 |
| God Manager/Facade | 所有规则集中、无法替换 | 按用例和所有权拆分 |
| 万能接口 | 无关客户端被迫依赖 | ISP + Adapter |
| 深层继承 | 父类改动广泛传播 | 组合 + Strategy/Decorator |
| 隐式全局单例 | 依赖、生命周期、测试不可控 | 构造器注入、作用域对象 |
| 无边界事件总线 | 发送方不知道接收方，调试和背压失控 | 类型化事件、窄订阅、生命周期取消 |
| 观察者同步广播 | 一个观察者阻塞全部调用方 | 快照、调度器、异常隔离、超时 |
| 装饰器无限套娃 | 栈深、顺序和错误难追踪 | 命名 Pipeline、链路 trace |
| 线程池无限队列 | 内存增长和尾延迟恶化 | 有界队列、拒绝/降级、取消 |
| Binder 传大对象 | 事务失败、主线程卡顿 | 文件描述符、共享内存、分页 |
| Adapter 状态不完整绑定 | 滚动时出现脏 UI | 绑定所有可变字段、Diff/payload |
| `while(true)` 游戏循环 | 生命周期退出后仍运行、功耗和泄漏 | `Surface` 生命周期 + 可取消循环 |

---

## 十、专家级面试与代码评审模板

### 1. 回答任一模式

按五步回答：

1. 先说它隔离的变化和原有耦合。
2. 说明参与者、依赖方向、所有权和调用时序。
3. 给出适用边界、相邻模式差异和不适用场景。
4. 解释线程、生命周期、异常、重试、取消和性能成本。
5. 映射一个真实 Android/JDK 案例，并指出框架实现与教科书模型的差异。

### 2. 高频辨析

- **Strategy vs State**：前者由外部选择可替换算法，后者由对象状态驱动行为并发生迁移。
- **Decorator vs Proxy**：前者叠加能力，后者控制访问；两者结构相似，意图和契约不同。
- **Adapter vs Facade**：前者转换一个不兼容接口，后者收敛多个子系统入口。
- **Factory vs DI**：前者决定创建哪一种产品，后者决定依赖由谁组装和提供。
- **Observer vs Pub-Sub**：前者通常直接持有订阅者，后者通过 Broker 解耦并承担交付语义。
- **Bridge vs Adapter**：Bridge 在设计之初拆开两个变化轴；Adapter 兼容已经存在的不匹配接口。

### 3. 代码评审清单

- 是否指出了真实变化点和不变量？
- 抽象是否由稳定边界的拥有者定义？
- 子类型是否保持输入、输出、线程、时序、异常和资源契约？
- 是否存在深层对象链、跨层回调、万能 Manager 或隐藏全局状态？
- 装饰器/代理/责任链是否定义顺序、重入、异常、超时和重复安装？
- 观察者是否先更新状态，能否取消订阅，是否有背压和异常隔离？
- 工厂、池、单例是否有上限、释放路径、多进程语义和泄漏监控？
- Binder、锁、IO 和线程池是否可能阻塞主线程？
- 测试是否覆盖替换实现、非法状态、重复事件、进程死亡、取消和恢复？
- 是否用 trace、内存统计和 P50/P95/P99 验证收益？

---

## 十一、从资深开发走向技术专家的学习重点

### 阶段一：从背模式到识别变化

练习把一个需求写成“变化轴 + 不变量 + 依赖方向”：例如缓存实现可变、缓存键语义稳定；远程传输可变、业务用例稳定。每次重构都记录修改文件数、测试范围和新增间接层。

### 阶段二：从对象设计到运行时设计

深入 JVM/Android 的类初始化、JMM、线程池、Looper、Binder、BufferQueue、RenderThread、SurfaceFlinger、进程死亡和组件生命周期。模式只有映射到运行时，才不容易停留在面试八股层面。

### 阶段三：从局部优雅到系统治理

为模式层补充错误模型、取消、超时、重试、幂等、降级、采样、trace 和发布回滚。把“可替换”扩展为“可观测、可恢复、可演进”。

### 阶段四：从实现者到边界设计者

练习定义模块 API、版本兼容、SPI/插件、数据契约和所有权；能解释为什么某个抽象不该存在，什么时候应该删掉模式。技术专家的标志不是使用更多模式，而是能用更少、更稳定的边界承载更多变化。

### 阶段五：形成个人设计资产

为真实项目沉淀：

- 变化轴和模块依赖图；
- 关键时序图、线程/进程图和生命周期图；
- 设计决策记录与替代方案；
- 性能基线、P50/P95/P99 和回归门禁；
- 失败案例、反模式和删除理由。

---

## 十二、原始资料覆盖和清理结论

### 已融合的内容

- 设计模式概述、六大原则、合成复用原则和 23 种模式分类。
- SRP/OCP/LSP/DIP/ISP/LoD、继承与组合、UML 关系和时序图。
- Factory、Singleton、Builder、Prototype、Adapter、Facade、Bridge、Decorator、Proxy、Flyweight、Composite。
- Strategy、Template Method、State/FSM、Observer、Command、Chain、Mediator、Visitor、Iterator、Memento、Interpreter。
- AOP、IoC、DI、Service Locator、SPI、泛型、通配符、类型擦除和 Kotlin 变型。
- Binder `Proxy/Stub/transact/onTransact/Parcel`、ListView/RecyclerView Adapter、View 绘制、SurfaceView、线程和 Android 进程边界。
- 原始思维图中关于 `OnClickListener` 观察者、`View.draw/onDraw` 模板、Factory Method、Adapter 通用骨架、游戏循环和 Surface 生命周期的节点。

### 清理后的保留策略

本目录最终保留这一份主文档即可。原始 `md`、`simp`、`xmind`、备份文件、UML 图片及 `.DS_Store` 均已被本篇吸收或不再承担独立知识，可以删除。原目录没有 `doc/docx/pdf` 文件。


## 上下文问答增补（2026-10-09）

总纲追问：如何用一个项目贯通知识？
答：从需求变化建模开始，选择最小抽象，补充测试与观测，再通过线上指标复盘；任何模式都应能解释其退出条件。
