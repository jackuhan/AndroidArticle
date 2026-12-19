# 设计模式与 Android 工程专家总纲 · 进阶融合版

> **本文档与前版的关系**：本版是《设计模式与 Android 工程专家总纲》的进阶融合版，**第一～十二章为原文档内容 100% 完整保留、零删减**；在此基础上新增第十三～十六章（技术演进方向、行业趋势与锐评、专家进阶路线、干货补充说明）。**只看本文即可**，无需回看任何原始素材（md/simp/xmind/UML 的全部干货已包含其中）。
>
> 阅读时始终追问四件事（沿用原版）：
> 1. 哪一类变化正在发生？创建、算法、状态、接口、协作、数据结构还是运行时边界？
> 2. 变化应该被隔离在调用方、抽象层、实现层还是组装层？
> 3. 新增的抽象是否真的降低了变更传播范围，还是只增加了跳转和调试成本？
> 4. 这套设计在主线程、Binder、生命周期、内存、异常、取消和长尾延迟上是否成立？

---

# 第一～十二章（原文档完整保留）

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

---

# 第十三章 技术演进方向：设计模式在语言与架构演化中的位置（新增）

> 本板块回答三个问题：①设计模式四十年来如何演进；②Kotlin/声明式 UI 到底"消灭"了哪些模式、保留了什么本质；③架构主线（MVC→MVI/UDF）背后的变化轴是什么。它把原版第二、三、四、五章从"类图视角"升级到"语言与运行时视角"。

## 13.1 设计模式的四个时代：不是淘汰，是沉淀

| 时代 | 时间 | 核心载体 | 模式解决的核心问题 | 标志性产物 |
|---|---|---|---|---|
| 一、面向对象时代 | 1990s | C++/Smalltalk 的类与继承 | 过程式代码复用难、变化无法隔离 | GOF 23 模式（1994） |
| 二、企业框架时代 | 2000s–2010s | Java EE / Spring | 框架级组装、横切关注点 | IoC/DI、AOP、模板方法下沉为框架；模式从"手写"变"框架能力" |
| 三、语言特性时代 | 2010s– | Kotlin/Swift/TS 的 lambda、泛型、代数数据类型 | 消灭"结构样板"，把模式缩回"决策与契约" | 函数类型、sealed class、委托、data class、协程 |
| 四、声明式/响应式时代 | 2015s– | React/Compose/SwiftUI + 状态管理 | 从"类协作"转向"数据流与状态变换" | 单向数据流 UDF、Reducer、Flow/协程并发原语 |

**锐评**：GOF 23 被反复"宣告过时"，但它从未消失——它沉淀成了三层东西：**①语言特性**（很多模式变成了语法糖，如单例→`object`）；**②框架机制**（很多模式被框架接管，如工厂→DI 容器）；**③决策词汇表**（模式名成为团队讨论架构时的高密度语言，如"这里应该上 Command 而不是裸回调"）。会背类图是八股，能说清"某模式在这套语言/框架里对应什么机制、遗留什么成本"才是演进视角。

## 13.2 Kotlin 对经典模式的替代映射（干货核心表）

| GOF 模式 | Kotlin/现代替代 | 替代后仍保留的本质（决策/契约/成本） |
|---|---|---|
| Singleton | `object`（字节码即静态初始化，天然线程安全）；DI 作用域（Hilt `@Singleton`/自定义 scope） | 唯一性的**边界**：进程级/会话级/设备级；生命周期与清理策略 |
| Builder | 命名参数 + 默认值 + `require`/`init` 校验；参数分组仍多时保留 Builder（如 OkHttp Request） | 非法状态前置拦截、不可变结果、跨字段校验 |
| Factory | 伴生对象 `operator fun invoke`、`lazy`、DI `Provider<T>` | 创建决策的隔离点；创建成本与缓存策略 |
| Strategy / Command | 函数类型 `(T)->R`、高阶函数、`invoke` 约定 | 算法可替换、请求可排队/重试/撤销的**治理语义** |
| Observer | `Flow`/`StateFlow`/`SharedFlow`、Compose snapshot state | 一对多通知、生命周期绑定、背压与合并语义 |
| Visitor | `sealed class/interface` + `when` **穷尽匹配**（编译器强制覆盖全部分支） | 类型稳定的穷尽分派——且比双分派更安全 |
| Template Method | 组合 + 高阶函数 + Compose `Modifier` 节点链 | 稳定流程骨架 + 可变步骤的边界 |
| Decorator | 函数组合、Flow 操作符（`map/catch/onEach`）、`Modifier` 链、OkHttp 拦截器 | 运行时叠加能力与**顺序契约** |
| Iterator | `Sequence`/`Flow` 惰性流、协程生成器（`sequence {}`/`flow {}`） | 惰性求值、资源关闭、并发修改防护 |
| Proxy | `by` 委托（类委托、属性委托 `lazy`/`observable`/`map`） | 访问控制边界（延迟加载、缓存、线程切换） |
| State | sealed class + 纯函数 reducer + `StateFlow`（状态机建模） | 状态驱动行为、非法迁移防护 |
| Prototype | `data class copy()` | 深浅复制语义——浅拷贝共享可变子对象仍是陷阱 |
| Interpreter | DSL：`infix`/`invoke`/lambda receiver + sealed class | 语法增长后必须转 AST，否则仍是条件树 |
| Adapter / Facade | 扩展函数（不改类、无持有成本，本质是"静态适配层"） | 接口转换的边界；错误与协议转换仍要显式做 |

**一句话总结**：Kotlin 消灭的是**类数量与结构样板**，不消灭**决策、契约与运行时成本**——这正是原版反复强调的"模式=变化隔离"的现代形态。

## 13.3 声明式 UI 时代（Compose/SwiftUI）的模式转移

| 原 View 体系机制 | 对应模式 | Compose 中的新形态 | 深水区（面试/评审真正的考点） |
|---|---|---|---|
| View 树遍历 | Composite | 组合函数树 + slot table | **重组（recomposition）范围**：函数级跳过；`@Immutable`/`@Stable` 决定跳过稳定性 |
| `invalidate()`/`requestLayout()` | Observer | snapshot state + 重组 | 状态快照隔离、**并发写检测**（Snapshot 的全局版本号机制） |
| `View.draw()`/`onDraw()` 钩子 | Template Method | `Modifier` 节点链（`layout/draw/pointerInput`） | Modifier 顺序语义、自定义 Layout 的测量协商 |
| `OnClickListener` 回调 | Observer/回调 | 事件上抛为 Intent（UDF） | 事件与状态的分离 |
| `RecyclerView.Adapter` | Adapter + 复用 | `LazyColumn`/`items(key)` | `key` 稳定、跨重组项状态保持（`rememberSaveable`） |
| 命令式动画 | — | `animate*AsState`/`Animatable` | 动画是"状态驱动"而非命令序列 |

**锐评**：声明式 UI 没有消灭设计问题，只是把"类结构设计"转移成"**状态设计与重组成本设计**"。不会重组原理，写出的页面"能用但不卡"靠运气；会重组原理（跳过、稳定性、derivedStateOf 的使用边界），才能在页面复杂后仍然可控。面试问 Compose，别背 API，讲重组机制和状态分层。

## 13.4 函数式设计模式：Monad 家族与结构化错误处理

原版覆盖了 OO 系 23 模式，但现代语言绕不开函数式视角，补齐如下：

- **Monad 的定义**：一个类型构造器 `M[_]` + `unit/pure`（把值包进上下文）+ `bind/flatMap`（串联带上下文的计算）。它是"**函数式版本的 GOF**"——用**类型**而非类图表达变化隔离与组合。经典实例：`Option/Maybe`（可空）、`Result/Either`（可失败）、`Future/Promise`（异步）、`Sequence/Iterable`（多值）、`State`、`IO`。前端语境下 `Promise` 就是一个 Monad（`then` 即 `flatMap`），用它避开了"回调地狱"。
- **Kotlin 中的落点**：`Result<T>`、`runCatching`、`?.`+`let` 链、`Flow<T>`（本质上就是异步数据流的 Monad 实践：`map/flatMapConcat/catch` 与 `bind` 同构）。
- **结构性错误处理（错误即值）**：`Either/Result` 让错误成为"第一公民"，可组合、可穷尽处理；与**异常**（控制流跳转）是两种错误模型。它和原版 LSP 的"不能削弱后置条件"呼应：把错误放进返回类型，调用方就无法"悄悄吞掉"。
- **与 OO 模式的关系**：`flatMap` 链做的事，在 OO 里由"装饰器链 + 异常 + 回调"完成；函数式的优势是**类型强制**，劣势是**学习曲线与栈可读性**。专家不需要二选一，而要知道每条链的错误、并发与性能语义。

## 13.5 架构演进主线：从 MVC 到 UDF/SSOT

| 架构 | 变化轴 | 解决 | 遗留问题 |
|---|---|---|---|
| MVC | 视图更新逻辑 | 模型与视图分离 | Controller 变 God Object、View 直接改 Model |
| MVP | 视图接口化 | View 被动、可 mock | Presenter 膨胀、回调地狱 |
| MVVM | 数据绑定/可观察 | View 依赖 VM 状态、自动更新 | 双向绑定隐式流、状态来源分散 |
| MVI/UDF | **单一事实来源（SSOT）+ 单向数据流** | 状态唯一、流向可预测、Reducer 纯函数可测 | 样板代码多、小页面过度工程 |

**UDF 三角（官方架构指南的核心）**：

```text
Intent（事件上抛：用户操作/系统事件）
   ↓
Reducer（纯函数：State + Intent -> 新 State，无副作用）
   ↓
State（不可变快照，单一事实来源）
   ↓
View/UI（只渲染 State，事件再上抛）
```

- 价值：状态不会"双向漂移"；纯函数 Reducer 无需 mock 即可单测；可做时间旅行调试（Redux 思路）；状态可序列化便于恢复与上报。
- Android 官方分层（Jetpack 架构指南）：UI Layer（Compose + ViewModel + StateFlow）→ Domain Layer（UseCase，可选）→ Data Layer（Repository + DataSource）；**依赖方向单向向内**，即 Clean Architecture 的"依赖规则"。
- **Repository 缓存策略干货**：`Cache-Aside`（先缓存后源，命中即返回）、`Refresh-Ahead`（预取刷新）、`Write-Through`（写即同步落缓存+源）、`Write-Behind`（延迟批量写，有丢数据风险）；一致性手段：TTL、版本号、事件失效、stale-while-revalidate；网络层配幂等键与失败降级。

**锐评**：MVVM 到 MVI 不是"更高级"，而是"**状态复杂度上升后对可预测性的需求升级**"。一个只有两三个 boolean 的页面硬上 MVI（Intent+Reducer+State 三件套），就是移动端版的 Patternitis（为模式而模式）。

## 13.6 演进留给专家的三个恒定内核

1. **变化轴识别**永远不变——变的只是承载变化的载体（类、函数、数据流、状态）。
2. **契约与所有权**永远不变——接口承诺、依赖方向、生命周期归属在任何范式下都要显式定义。
3. **运行时成本意识**永远不变——抽象新增一层，就要回答分配、线程、序列化、背压、失败恢复各付出什么。

---

# 第十四章 行业趋势与锐评（新增）

## 14.1 大前端融合：KMP/CMP 与跨端收敛

**事实**：Kotlin Multiplatform（KMP）已迈入成熟期——Kotlin 2.0 的 K2 编译器重写了编译器前端（分相位线性处理，编译更快更稳）；Compose Multiplatform for iOS 于 2025 年达到 Stable，官方调研显示约 70% 的 KMP 插件用户满意、约 80% 使用 Compose Multiplatform。CMP 在 iOS 上通过 Skia 渲染而非 UIKit，视觉像素级一致，但滚动物理、文本选择、阴影等原生行为存在差异；跨平台工程链复杂度高（双构建系统、iOS 需 Mac runner、特定能力仍需写原生包装）。

**判断**：
- **共享业务逻辑（KMP）比共享 UI（CMP）风险低**——业务层共享收益大、风险可控；UI 层多数团队仍倾向原生保体验。
- 跨平台的历史是"每五年一轮轮回"（WebView→RN/Flutter→KMP），每一轮都在"体验/成本/人才"上重新权衡，没有终局。
- 鸿蒙 ArkTS 是另一条独立线，对 Android 工程师构成生态迁移压力，但底层并发/渲染/稳定性原理完全可迁移。

**锐评**：客户端工程师的护城河**从来不是某个 UI 框架**（框架五年一换），而是**平台运行时认知**（进程、线程、渲染、内存、IPC、生命周期）——这部分知识在任何跨端方案下都成立。押注单一框架的人是"框架的租客"，掌握运行时的人是"平台的业主"。

## 14.2 AI 编程时代：模式知识是升值还是贬值

**事实**：Gartner 预测到 2028 年 90% 的企业软件工程师会使用 AI 代码助手，角色从"实现者"转向"编排者"；行业共识是"AI 不会取代程序员，但会取代只会写代码的程序员"。

**对设计模式的具体影响**：
- **贬值**：一切"结构样板"——Builder 样板、工厂样板、DTO 转换、模板代码——AI 生成速度碾压人类，背 GOF 类图、背源码行号是贬值最快的资产。
- **升值**：AI 最难的恰是"**判断**"：边界该画在哪、这个模式在这个运行时下付出什么成本、哪个抽象**不该存在**、如何权衡与回滚。这些正是原版全文反复训练的东西（变化轴、契约、运行时成本、反模式）。

**锐评**：设计模式在 AI 时代的真实身份是"**决策词汇表 + 评审框架**"，不是代码生成器。AI 能替你写出 `Decorator` 的样板，但"为什么这里用 Decorator 而不是改接口""这层装饰让 P99 涨了多少"只有懂运行时的人能回答。八股文背得越好，越容易被 AI 替代；权衡判断做得越好，越不可替代。

## 14.3 客户端能力重心转移：从"写页面"到"体验工程"

| 过去（增量市场） | 现在/未来（存量市场） |
|---|---|
| 会写页面、会调 API | 启动冷启动秒级达标、卡顿长尾治理 |
| 功能堆叠 | 稳定性（崩溃/ANR/内存）作为第一优先级 |
| 平均 FPS | P50/P95/P99 + 版本/设备/场景分位治理 |
| 本地功能 | 端云协同、端侧智能（端侧模型、多模态） |
| 应用层开发 | 系统级认知（GPU、调度、功耗、SurfaceFlinger） |

**锐评**：增量时代"能跑就行"，存量时代"**质量即竞争力**"。企业要的不是"会写 App 的人"，而是"能定义体验质量、能治理线上问题、能把 App 做到 P99 稳定、能算清性能账"的人。这也是为什么本总纲第八、九章（可观测性、反模式、长尾）在专家成长中优先级最高。

## 14.4 对"模式文化"的锐评：Patternitis 与过度设计

**行业现实（有据可查的普遍现象）**：
- **Patternitis / Golden Hammer**：学会一个模式就往所有问题上套——"一个按钮要读 5 个文件才能理解"，"三五行代码硬封装出三层抽象、五个工具方法"。
- **过度设计的真实成本**：写代码的时间 + 未来删除/重构的时间；每一层抽象都在增加认知负担；未被使用的代码路径也在制造 bug 表面积；迭代速度被多层包裹拖慢。
- **"架构师自嗨"**：在简单业务上堆最豪华的模式组合、AOP、插件化，无视同事的可维护性——"用公司工资满足个人技术幻想"。

**锐评**：真正专家与"框架自嗨者"的分界线是：**专家知道什么时候不引入模式**。"If you can't explain why you need the abstraction in one sentence, you don't need it"（一句话讲不清这个抽象为什么存在，你就不需要它）。原版第九章的反模式表 + 本章的 Patternitis 是一体的：模式的价值在"隔离真实变化"，不在"证明你懂模式"。

## 14.5 趋势给个人的三条行动线

1. **向上打运行时**：Binder、渲染、内存、启动、ANR——这些在 View 时代、Compose 时代、KMP 时代都不变。
2. **向外打判断**：架构权衡、错误模型、可观测性、回滚策略——AI 时代最稀缺的"决策力"。
3. **横向打融合**：KMP 业务共享、端云协同、性能工程——把 Android 专家的能力半径扩到跨端与系统。

---

# 第十五章 进阶学习路线：从资深开发到技术专家（新增）

> 原版第十一章给了五阶段方向，本章把它落成**可执行的能力清单、机制清单、源码清单和方法论**。全部是"深水区干货"，不含低阶知识。

## 15.1 能力分层模型

| 层级 | 名称 | 核心能力 | 可验证标志 |
|---|---|---|---|
| L1 | 实现者 | 用框架/库完成功能 | 能交付、能修 bug |
| L2 | 设计者 | 识别变化轴、画边界、写契约 | 重构时改动文件数显著下降；评审能指出"抽象该不该存在" |
| L3 | 运行时治理者 | 线程/内存/渲染/启动/ANR 机制 + 线上治理 | 能定位线上 P99 问题的根因，不止于表象 |
| L4 | 边界设计者 | 模块 API、SPI/插件、版本兼容、数据契约 | 能定义并维护稳定公共边界；能解释删除模式的理由 |
| L5 | 技术影响力者 | 输出方法论文档、影响团队架构方向 | "别人遇到难题会来找你"成为事实 |

**锐评**：技术专家不是职位名称，是**可验证的能力事实**。从 L1 到 L2 的分水岭是"开始为变化设计而非为功能编码"；从 L2 到 L3 的分水岭是"开始用运行时机制解释设计选择"；从 L3 到 L4 的分水岭是"开始设计边界而非实现内部"。

## 15.2 运行时深水区清单（必啃机制，按主题）

**并发与协程**
- JMM：happens-before、`volatile` 语义（可见性，不是原子性/锁）、CAS 与 AQS（`ReentrantLock` 公平/非公平、`Condition`）、`ThreadLocal` 与内存泄漏。
- 协程：`suspend` 编译为**状态机 + Continuation**（不是线程）；结构化并发——Job 树、**取消是协作式的**（`CancellationException`）、`SupervisorJob` 隔离失败、`withContext` 调度切换、`Dispatchers` 与线程池的关系。
- Flow：冷流（`flow {}` 收集才执行、每收集者独立执行）vs 热流（`SharedFlow/StateFlow` 独立于收集者）；背压原语 `buffer/conflate/collectLatest`；`StateFlow`（有当前值、去重、适合 UI 状态）vs `SharedFlow`（无当前值、多订阅、适合事件）vs `LiveData`（粘性、主线程、生命周期感知）——三者语义差异是面试高频深水区。

**线程与 Binder（机制级）**
- Binder 一次拷贝原理：Client 用户空间 → 内核 Binder 缓冲区 → Server 通过 `mmap` 映射直接读，全程**一次拷贝**（传统 socket IPC 是两次），这是 Binder 相对 Linux IPC 的核心优势。
- Binder 线程池：主线程 `binder_1`（`spawnPooledThread(true)`）不退出；普通线程由驱动按需创建（策略：`requested_threads + ready_threads == 0` 且未达上限时新建），默认上限 15（`g_maxThreads`）；理解"服务端被同步调用占满线程池 → 新事务排队 → 客户端阻塞"的连锁。
- `oneway`：改变返回语义与调度（不等返回、排队），不是隐藏耗时的开关；同步事务有超时与阻塞代价。

**渲染**
- `Choreographer` 回调链：input → animation → traversal → commit；vsync 与三重缓冲；**jank 的定义是错过 vsync 的帧**，不是"平均帧率低"。
- 卡顿与 ANR 同源：`doFrame` 消息无法在 vsync 间隔内完成 → 卡顿；关键系统消息/Input 事件超时 → ANR。
- RenderThread 与 GPU 提交、SurfaceFlinger 合成与 HWC、过度绘制、Compose 重组成本（呼应 13.3）。

**内存**
- Bitmap 三原则：**减少**（按目标尺寸解码，避免原图进内存）、**重用**（缓存/池避免冗余分配）、**回收**（不使用时释放）。`inBitmap` 复用有版本规则（API 19 前要求同尺寸同格式；之后要求复用块 ≥ 新需求）；`Bitmap.Config.HARDWARE`（API 26+）把像素放 GPU 内存，减少 Java 堆压力但不可读写像素（适合"只显示不处理"）。
- Glide 的四问（解多大/怎么复用/怎么命中/何时停止）是 Bitmap 工程化的范本；LeakCanary 原理 = `WeakReference + ReferenceQueue` 探测泄漏对象。

**启动**
- 冷启动定义：进程创建（Zygote fork）→ 首帧；`Application`/`ContentProvider` 初始化时序：**ContentProvider 的 `onCreate` 早于 `Application.onCreate`**——启动器（如 AndroidX Startup）正是利用该机制做并行初始化。
- ART 执行模式：Android 7 起 AOT/JIT/解释**混合**，可由 profile 引导（dex2oat 把 DEX 编译成 OAT 机器码）。
- **Baseline Profile**：把启动/核心路径方法预编译为 AOT，**从首次启动起提速约 30%**（避免解释与 JIT 步骤），是 PGO（profile-guided optimization）在客户端的落地，也是当前启动优化的标配手段。

**ANR（机制 + 监控）**
- 类型与超时口径：Input 事件 5 秒；前台广播 10 秒（后台广播更长）；Service 前台/后台、ContentProvider 均有对应超时（系统按组件类别判定，口径随版本演进）。
- 监控方案：**WatchDog**（子线程向主线程发消息、延迟检查是否执行）；**Looper 消息分发日志**（`setMessageLogging`，Matrix 方案）；系统侧由 AMS 埋超时消息 + InputDispatcher 超时判定。
- 归因三分法：主线程方法耗时高、主线程被锁/Binder 阻塞、主线程消息堆积（队列拥堵）。

## 15.3 源码阅读方法论（可执行的五步）

1. **选点**：结合工作场景挑真实用到的机制（不要脱离项目盲啃）；"一个库再牛逼，牛逼属于作者，不读源码你只是在用别人的成果"。
2. **双视角**：自顶向下（用户态调用链：入口 → 主线）＋自底向上（机制层：驱动/内核/线程模型），在"总-分-总"间反复横跳。
3. **验证**：用断点/日志验证假设，对照 AOSP tag 与 commit/issue 历史理解设计原因（为什么这样设计 > 是什么）。
4. **记录**：读完画时序图/流程图，写费曼式总结（讲不清 = 没懂）。
5. **输出**：技术文章、内部分享、评审应用——把"读过的源码"变成"评审时的证据"。

## 15.4 必啃源码清单（Android 专家向）

| 主题 | 必读源码/机制 | 掌握后的能力 |
|---|---|---|
| 启动链路 | Zygote → SystemServer → AMS/ATMS → Activity 启动 | 回答"App 是怎么起来的"全链路，定位启动瓶颈 |
| 消息机制 | `Handler/Looper/MessageQueue`（epoll/eventfd 唤醒、同步屏障、IdleHandler） | 理解主线程调度、卡顿与 ANR 的第一性原理 |
| 绘制 | `ViewRootImpl.performTraversals`、`Choreographer`、measure/layout/draw | 定位布局/绘制耗时，做绘制优化 |
| 事件分发 | `InputDispatcher → ViewRootImpl → DecorView → ViewGroup` | 理解触摸链路与 ANR 的 Input 超时 |
| IPC | Binder 驱动、`mmap`、`Parcel`、AIDL 生成代码 | 理解一次拷贝、线程池、事务限制 |
| 生命周期 | Activity/Fragment 状态机、`ViewModel` 原理（非重建保留、Clearable） | 写出无泄漏、可恢复的组件 |
| 类加载 | `PathClassLoader/DexClassLoader`、双亲委派、热修复原理（Tinker 类加载方案） | 理解插件化/热修复与启动/体积权衡 |
| 官方库 | Retrofit（动态代理+适配器）、OkHttp（拦截器链）、Glide（生命周期感知+BitmapPool）、Room（APT）、Hilt（APT+泛型+注入图）、kotlinx.coroutines（Dispatchers/CoroutineScheduler） | 把"用库"升级为"懂库的设计"，评审有据 |

## 15.5 可观测性与线上治理能力（L3 的硬通货）

- 从"看日志"到"看分布"：P50/P95/P99 × 版本/设备/场景/进程/线程维度（延续原版第八章闭环）。
- 端侧采样、批量上报、磁盘与功耗控制；服务端索引、分位计算、trace 关联；治理侧回归测试 + 发布门禁。
- 工具：Perfetto/Systrace、Macrobenchmark、自有 APM（卡顿/ANR/崩溃/内存/网络五类信号）。
- **锐评**：只会"打点打印耗时"不是可观测性，是日志；可观测性 = 端到端闭环（采集→聚合→定位→回归→门禁）。这是专家与资深的分水岭之一。

## 15.6 影响力建设与专家标志

- **设计文档/ADR**：目标 → 约束 → 方案对比（≥2 个候选）→ 风险 → 回滚；记录"为什么选 A 不选 B"，让决策可追溯（呼应原版阶段四/五）。
- **技术写作与费曼输出**：讲不清 = 没懂；写清楚 = 真正掌握。
- **开源与社区**：贡献一个库/组件，参与 issue 讨论，让能力被"外部验证"。
- **跨团队协作**：向上讲清权衡（给决策者"为什么"），向下拆解任务（给执行者"怎么做"）。
- **锐评**：专家的标志不是 title，是"**别人遇到难题会来找你**"——影响力来自解决别人解决不了的问题，并把它变成方法论。

---

# 第十六章 本次干货补充说明（补了什么 + 为什么补充）（新增）

> 按你的要求：**只补干货、不补低阶知识、宁缺毋滥**。下表逐条说明补充内容与补充理由。所有补充均与原文融合（不删减原文任何内容），来源全部可追溯。

| # | 补充了什么（干货要点） | 为什么补充（理由） | 主要来源 |
|---|---|---|---|
| 1 | Kotlin/现代语言对 23 种 GOF 的替代映射表（13.2）：`object` 替代 Singleton、命名参数替代 Builder、函数类型替代 Strategy/Command、sealed class+when 替代 Visitor、`by` 委托替代 Proxy 等 | 原版只讲"模式定义 + Android Framework 映射"，缺**语言演进视角**；2020s 工程（K2/KMP/Compose 时代）的实际代码形态已经是语言特性形态，面试和评审都在这个语境里 | juejin.cn/post/7082414253407207437；juejin.cn/post/7470151885912621106 |
| 2 | 声明式 UI（Compose）的模式转移表 + 重组原理深水区（13.3）：重组范围、`@Stable`、derivedStateOf、Modifier 链、LazyColumn key | 原版停留在 View 体系（invalidate/onDraw）；现状是 Compose 已是主流新项目 UI 方案，模式问题变成了"状态设计与重组成本设计" | developer.android.com/topic/architecture?hl=zh-cn；developer.android.com/jetpack?hl=zh-cn |
| 3 | 函数式设计模式：Monad 家族（Option/Result/Flow）、结构化错误处理"错误即值"（13.4） | 原版只有 OO 视角；现代语言（Kotlin `Result`/`runCatching`、Flow、Promise）绕不开函数式，这是知识体系的结构性缺口 | kotlinlang.org/docs/coroutines-flow.html |
| 4 | 架构主线 MVC→MVP→MVVM→MVI/UDF + SSOT + 单向数据流 + Repository 缓存策略（13.5） | 原版无"架构演进主线"；这是"技术演进方向"的核心内容，也是官方架构指南的现行标准 | developer.android.com/topic/architecture?hl=zh-cn；developer.aliyun.com/article/1689265 |
| 5 | 并发/协程深水区（15.2）：结构化并发、协作式取消、Flow 冷热流与背压、StateFlow/SharedFlow/LiveData 语义差异 | 原版线程章节有 Looper/Binder 但**无协程**；协程是当前 Android 并发的事实标准，缺这块面试和工程都站不住 | developer.android.com/kotlin/flow/stateflow-and-sharedflow?hl=zh-cn；juejin.cn/post/7272690326401204259 |
| 6 | Binder 机制级干货（15.2）：一次拷贝原理（mmap）、线程池策略与上限 15、oneway 语义、同步事务排队连锁 | 原版有 Binder 完整链路但缺**驱动级机制与数字**；"一次拷贝为什么快、线程池怎么生长、满了会怎样"是专家级追问点 | cloud.tencent.com/developer/article/1154077；juejin.cn/post/7632228821950087177 |
| 7 | 渲染/内存/启动/ANR 机制级干货（15.2）：Choreographer 回调链、jank 定义、卡顿与 ANR 同源；Bitmap 三原则 + inBitmap/Hardware；ContentProvider 早于 Application 的初始化时序；ART AOT/JIT 混合与 Baseline Profile（首启提速约 30%）；ANR 类型/超时口径与 WatchDog/Matrix 监控方案 | 原版性能章节有框架无**机制与数字**；这些是"资深 vs 专家"的分水岭知识，且全部可被面试追问到第三层 | developer.android.com/topic/performance/baselineprofiles/overview?hl=zh-cn；source.android.google.cn/docs/core/runtime/configure?hl=zh-cn；juejin.cn/post/7477529979532050443；juejin.cn/post/7177194449322606647；juejin.cn/post/7136008620658917407；juejin.cn/post/7355307547480440873；developer.android.com/topic/performance/vitals/bitmap-memory-usage |
| 8 | 行业趋势：KMP/CMP 现状（CMP iOS 2025 Stable、Skia 渲染差异、双工具链成本）；AI 编程时代（Gartner 2028 预测、角色从实现者到编排者、模式知识"决策词汇表"定位）；客户端重心转向体验工程 | 你明确要求"技术演进方向 + 行业趋势 + 锐评"；这些判断性内容帮助把技术学习对准未来 3–5 年 | kotlinlang.org/docs/multiplatform/kmp-for-ios.html；blog.jetbrains.com/kotlin/2025/08/kmp-roadmap-aug-2025/；developer.cloud.tencent.com/article/2716830；juejin.cn/post/7626020812118507520；juejin.cn/post/7651338917442961417 |
| 9 | 锐评体系：模式四时代、Patternitis/过度设计的真实成本、"框架租客 vs 平台业主"、专家标志是"可验证的能力事实" | 你明确要求锐评；判断性内容帮你建立"不为模式而模式、不为八股而背书"的专家心智 | stackinterface.com/what-are-some-anti-patterns-to-avoid-when-using-design-patterns-in-coding/；developer.unity.cn/projects/69e57ff4edbc2a001f11372a |
| 10 | 专家进阶路线落地版（15 章）：能力五层模型、运行时深水区清单、源码阅读五步法、必啃源码清单、可观测性闭环、影响力建设 | 你明确要求"我需要学习提高什么"；原版第十一章是方向，本章是可执行清单，直接对着学 | juejin.cn/post/7016930974789287972；juejin.cn/post/6844903751308804104；juejin.cn/post/7625914010228228138 |

**本次明确不补的内容**（宁缺毋滥原则）：模式的基本定义与类图（原文已有且属于基础）、XML/旧式 View 的入门用法、第三方库 API 使用教程、纯理论且无工程落点的模式变体。

---

## 附：本文档使用的引用来源（按补充模块）

- Kotlin 模式实现：https://juejin.cn/post/7082414253407207437 ；Kotlin 委托机制：https://juejin.cn/post/7470151885912621106
- Android 官方架构指南（SSOT/UDF/分层）：https://developer.android.com/topic/architecture?hl=zh-cn ；Jetpack 资源：https://developer.android.com/jetpack?hl=zh-cn
- MVI 演进解读：https://developer.aliyun.com/article/1689265
- Kotlin Flow 官方文档：https://kotlinlang.org/docs/coroutines-flow.html ；StateFlow/SharedFlow 官方：https://developer.android.com/kotlin/flow/stateflow-and-sharedflow?hl=zh-cn ；SharedFlow/StateFlow 图解：https://juejin.cn/post/7272690326401204259
- Binder 线程池策略：https://cloud.tencent.com/developer/article/1154077 ；Binder 一次拷贝与面试要点：https://juejin.cn/post/7632228821950087177
- ANR 类型与超时：https://juejin.cn/post/7477529979532050443 ；卡顿与 ANR 同源分析：https://juejin.cn/post/7136008620658917407 ；卡顿/ANR 监控方案：https://juejin.cn/post/7177194449322606647
- Baseline Profile 官方概览（首启提速约 30%）：https://developer.android.com/topic/performance/baselineprofiles/overview?hl=zh-cn ；ART 执行模式配置：https://source.android.google.cn/docs/core/runtime/configure?hl=zh-cn
- Bitmap 优化（Hardware Bitmap 等）：https://juejin.cn/post/7355307547480440873 ；位图内存三原则（官方）：https://developer.android.com/topic/performance/vitals/bitmap-memory-usage
- KMP for iOS 官方（CMP 2025 Stable、调研数据）：https://kotlinlang.org/docs/multiplatform/kmp-for-ios.html ；KMP 路线图：https://blog.jetbrains.com/kotlin/2025/08/kmp-roadmap-aug-2025/ ；KMP 现状讨论：https://juejin.cn/post/7507206037432614924
- AI 与程序员（Gartner 2028 预测/角色转变）：https://developer.cloud.tencent.com/article/2716830 ；AI 对 IT 的真实冲击：https://juejin.cn/post/7626020812118507520 ；AI 时代不可替代的核心价值：https://juejin.cn/post/7651338917442961417
- 设计模式反模式/过度设计成本：https://stackinterface.com/what-are-some-anti-patterns-to-avoid-when-using-design-patterns-in-coding/ ；过度工程化陷阱：https://developer.unity.cn/projects/69e57ff4edbc2a001f11372a
- 源码阅读方法论：https://juejin.cn/post/7016930974789287972 ；为什么要读源码：https://juejin.cn/post/6844903751308804104 ；技术专家成长案例：https://juejin.cn/post/7625914010228228138


## 上下文问答增补（2026-10-09）

总纲追问：模式、架构和工程治理的关系？
答：模式解决局部协作，架构管理边界与演进，治理保证指标和一致性；三者必须通过发布、监控、回滚闭环落地。
