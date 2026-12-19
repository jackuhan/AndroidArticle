# Android 专家级融合总册


## 相关文档

- [[17-大厂面试题实战]]
- [[25-Android技术专家成长能力模型与训练路线]]
- [[00-README总纲与阅读路线]]

---

> 这是一份单入口总册：把 00-精华提炼 的主题篇、二次补遗和根目录题库重新组织成“能力模型 -> 系统主线 -> 工程闭环 -> 训练与面试”的融合知识库。下半部分是可独立阅读的深度正文，不再依赖 01-25 才能理解关键结论。原始资料中的基础 API 只保留对机制、性能、兼容性和架构决策有影响的部分。

## 0. 先看结论：最需要继续提高什么

优先级不是继续收集更多零散八股，而是把已有知识转成四种能力：

| 能力 | 达标表现 | 对应章节 |
| --- | --- | --- |
| 跨层机制 | 能从业务 API 讲到 Framework/native/driver，并指出版本边界 | 04/05/06/07/08/19 |
| 性能与稳定性治理 | 有指标、采样、归因、上报、存储、告警、门禁的完整闭环 | 09/16/25 |
| 工程化落地 | 能设计模块边界、构建插件、插桩、迁移、灰度和回滚 | 11/22/23/24 |
| 技术影响力 | 能把一次问题复盘为平台、规范、自动化和团队训练 | 25 |

学习方式从“按标题背答案”升级为：

    机制模型 -> 最小实验 -> 真实指标 -> 方案权衡 -> 灰度验证 -> 平台沉淀

## 1. Android 全栈总图

    用户操作 / 业务请求
            |
            v
    View / Compose / WebView / Flutter
            |
            v
    Lifecycle + ViewModel + Repository + Cache
            |
            +------------------+------------------+
            v                  v                  v
    网络/序列化           SQLite/Room          音视频/图像
            |                  |                  |
            +------------------+------------------+
                               v
    Kotlin/Java 并发、协程、线程池、JMM
                               |
                               v
    ActivityThread / Handler / Looper / Binder
                               |
                               v
    AMS/WMS/PMS/SurfaceFlinger/MediaServer
                               |
                               v
    Linux process / cgroup / SELinux / driver / HAL
                               |
                               v
    CPU / GPU / ISP / display / network / storage

任何线上问题都沿这张图定位：现象在哪一层出现，跨了哪些边界，谁拥有生命周期，数据在哪里排队，哪个环节产生尾延迟。

## 2. 运行时主线：JVM/ART + Java/Kotlin + 并发

### 2.1 JVM/ART 的工程结论

- Java/Kotlin 最终经过 bytecode、DEX、ART interpreter/JIT/AOT；“Java 只是解释执行”是错误的简化。
- GC 的影响要看分配率、暂停时间、堆增长和帧时间，而不是只看是否发生 GC。
- 类加载、双亲委派、DexClassLoader、PathClassLoader 是插件化、热修复、R8 和动态代码的共同基础。
- String 不可变、泛型擦除、反射/动态代理、集合实现和异常栈都会影响性能、内存和 API 兼容性。
- Android 进程内存要拆成 Java heap、native、graphics、stack、mmap/PSS；单看 Java heap 会误判 OOM。

详见：[[01-JVM与Java核心]]。

### 2.2 并发的三个根因

| 根因 | 现象 | 解决路径 |
| --- | --- | --- |
| 可见性 | 读到旧值、循环不退出 | volatile、锁、线程隔离 |
| 原子性 | count 丢失、状态半更新 | CAS、锁、actor、单线程 confinement |
| 有序性 | DCL 半初始化、发布重排 | volatile、happens-before、不可变对象 |

工程上要继续追问：锁保护的到底是什么不变量？线程池队列是否有界？取消是否真的能停止 I/O 或 CPU 循环？ThreadLocal 是否随线程池复用造成数据和引用泄漏？

详见：[[02-Java并发与线程]]、[[03-Kotlin与协程]]。

### 2.3 Kotlin 的专家关注点

- 可空性是边界契约；Java 平台类型、反射和 framework 回调需要主动收敛。
- 扩展函数静态分派；data class 的 hash 字段不能随意变更；sealed/value class 是建模工具。
- inline 需要以字节码、分配、编译时间和代码膨胀验证。
- 协程核心是 Job 所有权、取消传播、异常传播、dispatcher 和 Flow 的背压/重放/共享。
- Java API 需要 nullability、JvmStatic、Throws、JvmName 和 facade 设计。

详见：[[20-Kotlin语言本体与Java互操作]]。

## 3. Framework 主线：从启动到像素

### 3.1 进程与启动

    init
      -> zygote preloading + socket
      -> system_server
      -> Launcher/AMS startActivity
      -> Zygote fork app process
      -> ActivityThread.main / Binder attach
      -> Application / Activity
      -> Window / ViewRootImpl
      -> first frame

需要掌握：fork 后的共享页与 COW、进程重要性和 LMKD、Application/Provider 初始化、Activity launch transaction、冷/温/热启动边界，以及 splash、首帧、可交互时间的指标差异。

详见：[[04-Android系统启动与进程]]、[[07-四大组件与Context]]。

### 3.2 Binder 与 IPC

Binder 的关键价值是“对象引用语义 + 内核驱动路由 + 线程池 + 身份传递”。一次调用要能讲清：

    Proxy -> Parcel -> libbinder -> binder driver
          -> target process mmap buffer
          -> Binder thread -> Stub.onTransact

深水区包括：一次拷贝的边界、Parcel/事务大小、同步调用线程占用、oneway 异步语义、ServiceManager、死亡通知、RemoteCallbackList、权限校验和 Binder 线程池饥饿。

详见：[[05-Binder与IPC机制]]、[[19-Framework源码散点与冷门机制]]。

### 3.3 Looper、Handler、ANR

MessageQueue 用 native poll/epoll 等待事件；同步屏障让异步消息优先；IdleHandler 可做低优先级工作但不能当“空闲线程”。主线程死循环不等于卡死，真正危险是单个消息、Binder 回调、锁等待或 I/O 长时间占用处理窗口。

ANR 排查应同时看 traces、主线程栈、Binder 状态、锁、I/O、CPU 调度和消息队列，不要只看“主线程有耗时方法”。

详见：[[06-Handler与消息机制]]、[[09-性能优化全栈]]。

### 3.4 UI、窗口和显示

    InputReader/Dispatcher
      -> ViewRootImpl
      -> measure -> layout -> draw
      -> RenderThread / GPU
      -> Surface / BufferQueue
      -> SurfaceFlinger / HWC
      -> display VSync

需要区分 requestLayout、invalidate、postInvalidate 的工作量；掌握 MeasureSpec、事件分发、滑动冲突、NestedScrolling、RecyclerView 缓存、DiffUtil/payload、SurfaceView/TextureView、Choreographer、FrameTimeline、overdraw 和 Bitmap 解码。

详见：[[08-UI体系-绘制事件与刷新]]、[[18-Fragment全链路专题]]、[[19-Framework源码散点与冷门机制]]。

## 4. Jetpack、Compose 与状态架构

Lifecycle、ViewModel、SavedState、LiveData、Flow、Navigation、DataBinding 和 Compose 要放在同一条状态链上理解：

    外部输入 -> reducer/use case -> immutable UI state
             -> lifecycle-aware collector
             -> Compose recomposition / View binding
             -> side effect / event

审查状态所有权、事件重复消费、repeatOnLifecycle、进程死亡恢复、Compose 稳定性/key/derivedState/snapshot，以及 Fragment view 生命周期和 Navigation 返回栈。

详见：[[12-Jetpack与Compose]]、[[18-Fragment全链路专题]]。

## 5. 性能、稳定性与 APM 闭环

| 方向 | 核心指标 | 诊断切片 |
| --- | --- | --- |
| 启动 | cold/warm/hot、TTID、TTFD、首帧、可交互 | 设备、版本、进程、入口 |
| 流畅 | jank、长帧、连续卡顿、输入延迟 | 刷新率、页面、操作、线程 |
| 内存 | PSS、峰值、分配率、GC pause、OOM | heap 类型、进程、场景 |
| 稳定 | Crash、ANR、Native、启动失败 | exception、版本、ROM、链路 |
| 网络 | DNS/connect/TLS/TTFB/下载、失败率 | 网络类型、地域、接口、重试 |
| 电量 | wakelock、CPU、网络、定位、Job | 后台/前台、设备、时段 |
| 包体/构建 | APK/AAB、方法数、资源、构建 P95 | variant、模块、依赖 |

    端侧采集 -> 采样/脱敏 -> 内存队列 -> 本地 WAL
            -> 批量压缩/加密 -> 网络上报
            -> Kafka/流处理 -> ClickHouse/检索存储
            -> 看板/告警/版本门禁 -> 责任人和治理动作

端侧 SDK 要有有界队列、丢弃优先级、退避、离线恢复和自身耗时监控；服务端要有 schema/version、去重、分区、TTL、冷热存储和查询索引。所有性能结论至少提供 P50/P95/P99、样本量、设备分层和负向指标。

详见：[[09-性能优化全栈]]、[[16-存储-WebView-安全与工程细节]]、[[25-Android技术专家成长能力模型与训练路线]]。

## 6. 架构、组件化、插件化、热修复

组件化的核心是依赖方向和可独立发布，而不是 module 数量。路由、Provider、事件总线和公共组件都要明确 ABI、生命周期、线程和失败策略。

插件化/热修复分别回答：代码如何加载、资源如何加载、组件如何绕过 manifest 限制、版本/签名/回滚如何处理、系统限制和厂商差异是什么。ClassLoader、DexElements、R8 keep、签名校验、补丁原子切换和灰度回滚是共同底座。

详见：[[11-架构-组件化-插件化-热修复]]、[[24-三方框架与工程库补遗]]。

## 7. 构建、打包与编译插桩

    Gradle Project/Task graph
     -> AAPT2 resources
     -> Kotlin/Java/AIDL
     -> D8/R8
     -> merge/package
     -> zipalign
     -> apksigner
     -> APK/AAB + mapping + symbols

当前 AGP 与旧资料中的 apkbuilder、dx、Transform 有版本差异。新工程应使用 androidComponents、Artifacts API、官方 instrumentation；插桩验证栈帧、幂等、白名单、增量、性能开销和回滚开关。APT/KSP 适合结构化 codegen，ASM/AspectJ 适合无法显式表达的横切逻辑。

详见：[[23-构建打包与编译插桩体系]]。

## 8. 网络、存储、安全与 WebView

网络回答要从 DNS、TCP/QUIC、TLS、HTTP/2、多路复用、连接池、缓存、重试和业务幂等串起来。OkHttp/Retrofit 的拦截器和 adapter 只是实现载体；真正的工程问题是超时分层、重试风暴、缓存一致性、弱网、证书锁定和可观测性。

SQLite 性能由 schema、索引、B-Tree、事务、WAL、锁和执行计划共同决定。Room/GreenDao/SqlDelight 不能替代 EXPLAIN QUERY PLAN。SharedPreferences 的全量 XML、apply/commit、跨进程不一致和崩溃恢复边界要和 DataStore/MMKV/数据库做选择。

安全重点是信任边界：TLS 校验、签名和密钥轮换、WebView bridge 白名单、URI grant、FileProvider、运行时权限、scoped storage、R8 keep 和服务端鉴权。

详见：[[15-计算机基础-网络OS算法设计模式]]、[[16-存储-WebView-安全与工程细节]]、[[22-SQLite与本地存储进阶]]。

## 9. 三方库源码学习主线

| 类别 | 必须回答的问题 |
| --- | --- |
| OkHttp/Retrofit | 请求如何创建、拦截器如何串联、连接和缓存如何复用、取消如何传播 |
| Glide/Picasso | 生命周期如何绑定、请求如何去重、缓存 key 如何生成、解码/复用/错图如何处理 |
| RxJava/EventBus | 调度、背压、订阅发现、解绑和异常如何传播 |
| ARouter/Dagger/GreenDao | codegen 如何生成注册表/依赖图/DAO，跨 module 如何聚合 |
| okio/Mars | buffer/segment、连接状态机、超时、重试和观测 |
| LeakCanary | watcher、heap dump、分析任务、报告和误报边界 |

详见：[[10-三方框架源码解析]]、[[24-三方框架与工程库补遗]]。

## 10. 音视频、NDK、图像与跨平台

音视频核心是格式、内存布局、时间戳和 buffer 所有权。H.264 掌握 NAL/SPS/PPS/GOP、码率和关键帧；YUV 掌握 plane、stride、pixelStride、旋转和色彩转换；MediaCodec 掌握 queue/dequeue、Surface 和 flush/release。

Flutter 重点是 Widget/Element/RenderObject 三棵树、Dart event loop、Engine/Platform Channel、重组和 isolate；混合方案还要考虑引擎复用、内存、首屏、包体、Native 生命周期和通信协议。

详见：[[13-音视频与NDK-JNI]]、[[14-跨平台与Flutter]]、[[21-音视频与图像进阶]]。

## 11. 根目录面试题库已经吸收的内容

根目录 DOCX 的高频差集已合并为以下知识块：

- Java：equals/hashCode、String、泛型、反射、注解、代理、集合、异常、类加载。
- 并发：线程状态、中断、wait/notify、volatile、synchronized、Lock/AQS、线程池、Semaphore、死锁。
- Android：组件生命周期、启动模式、Fragment、Handler、Binder、SurfaceView、动画、进程和内存。
- 性能：启动白屏、布局/绘制、过度绘制、Bitmap、GC、OOM、Traceview、批处理与缓存。
- 工程：设计模式、网络缓存、数据库迁移、签名、权限、插件化、热修复、Gradle。
- 专项：Glide/OkHttp、音视频、算法、Flutter/Hybrid/React Native/Weex。

基础定义不再单独保留；源码、版本差异和工程边界回到本总册及 01-25 专题。

## 12. 90 天成长计划

| 阶段 | 任务 | 结果 |
| --- | --- | --- |
| 1-2 周 | 选主攻方向，盘点真实故障和指标 | 能力差距图、可复现问题、基线仪表盘 |
| 3-5 周 | 源码 + trace + 最小实验 | 跨层时序图、验证工程、版本差异 |
| 6-8 周 | 有量化指标的改进 | P50/P95/P99 实验报告和灰度结果 |
| 9-10 周 | 平台化/自动化 | lint/CI 门禁、诊断工具或复用库 |
| 11-12 周 | 分享和复盘 | ADR、技术分享、团队可复现流程 |

每两周复盘：哪条假设被证伪？哪项能力仍依赖个人记忆？如何把它变成自动化或团队资产？

## 13. 专家自测

1. 如何定义首屏、首帧和可交互，并证明低端机 P99 改善？
2. 一个 ANR 同时有 Binder 和磁盘 I/O，如何区分锁等待、线程池饥饿和主线程阻塞？
3. 组件化后构建变慢，如何拆分 configuration、compile、resource、R8、dex 和 package 成本？
4. 某 ROM 的 Surface 预览黑屏，怎样建立 HAL、BufferQueue、生命周期和版本证据链？
5. Crash 降低但 ANR 上升，如何识别错误降级或重试风暴？
6. 一个缓存命中仍卡顿，如何拆分 lookup/decode/transform/bind？
7. 如何证明平台建设减少重复劳动而不是增加维护负担？
8. 如何让团队成员解决当前事故后，下一次独立定位同类问题？

## 14. 单入口阅读顺序

1. 先读本总册 0-5，建立系统图和性能闭环。
2. Framework 读 04/05/06/08/19；性能读 09/16/22/25；工程读 11/23/24；语言读 01/02/03/20。
3. 用 17 的面试题做压力测试，用 18/21/22/23/24 做缺口补全。
4. 每章完成一次源码定位、一次实验和一次真实项目复述。
5. 删除原始资料前，确认 01-26 文件均可打开，并保留图片依赖目录。

---

# 第二部分：可独立阅读的专家正文

## A. 统一分析法：边界、所有权、排队、证据

Android 的复杂性并不来自 API 数量，而来自同一份数据在多个运行时和资源域之间流动。任何新问题先画出四条线：

```text
调用边界：同线程 -> 线程池 -> Binder -> JNI -> GPU/HAL -> 网络
状态边界：内存对象 -> 持久化 -> 远端状态 -> 恢复/回滚
资源边界：CPU / heap / native / graphics / fd / bandwidth
证据边界：日志 -> trace -> dump -> 线上统计 -> 实验对照
```

### A.1 用不变量代替 API 记忆

每个模块都要明确：

- **所有权**：谁创建对象，谁释放；谁可以修改，谁只读。
- **顺序性**：哪些事件必须先后发生，哪些可以并行，乱序如何处理。
- **容量**：队列、缓存、Binder transaction、线程、文件和数据库的上限。
- **失败语义**：超时、取消、进程死亡、版本不兼容时，调用方得到什么结果。
- **观测性**：如何记录 requestId、版本、设备、阶段耗时、丢弃和重试。

“能运行”只证明 happy path；专家方案还要证明重入、取消、进程被杀、低内存、弱网、升级迁移和回滚。

### A.2 源码阅读的最短路径

```text
API/现象
  -> 静态入口（grep symbol / stack）
  -> Binder/Handler/Executor 边界
  -> 状态字段与关键数据结构
  -> native/driver/HAL
  -> Perfetto/dumpsys/最小实验验证
```

读源码时优先找状态机和资源所有权，不要从头通读文件。每次阅读输出三项：一张调用图、一个关键不变量、一个能够证伪假设的实验。线上堆栈只代表发生位置，Perfetto 才能补足时间关系；源码只代表可能路径，设备实验才能确认当前版本是否走到该路径。

## B. 运行时深水区：ART、内存、JMM、协程

### B.1 ART 的性能边界

ART 的 interpreter/JIT/AOT 组合使同一个方法在不同时间点有不同成本。冷启动时，类验证、dex mapping、静态初始化和资源解析占主导；热路径稳定后，JIT profile 和 AOT 代码决定吞吐。安装后的 profile、后台编译、`dex2oat` 编译过滤器和 ABI 都会改变结果。

性能实验必须固定：设备温度、充电状态、进程状态、安装方式、迭代次数和编译状态。启动优化不要把“预热后快”误报成“冷启动快”，也不要只报告平均值。

### B.2 内存泄漏与瞬时峰值的分流

```text
PSS 上升
  ├─ Java retained graph 增长 -> 引用链/生命周期泄漏
  ├─ native/graphics 增长 -> Bitmap/codec/EGL/JNI/Buffer
  ├─ mmap 增长 -> dex/文件映射/ashmem
  └─ 峰值后回落 -> 并发、解码、批处理或事务窗口过大
```

LeakCanary 只能覆盖可观测的 Java 引用链；Bitmap、`MediaCodec`、GPU buffer 和 native 全局引用需要 native/graphics 账本。缓存的正确设计是 `capacity + eviction + hit/miss + owner + clear policy`，而不是把对象放进 `Map` 后希望 GC 自己处理。

### B.3 并发的工程化审查

线程池应按资源隔离：CPU 池、阻塞 I/O 池、串行状态池和高优先级交互池分开。`Executors` 的无界队列或隐式线程数会掩盖过载；自建 `ThreadPoolExecutor` 时要同时写出 `corePoolSize`、`maximumPoolSize`、`keepAliveTime`、有界队列和拒绝策略。拒绝不是异常处理细节，而是系统过载时的产品策略：丢弃、降级、调用方重试或阻塞等待必须有明确选择。

锁审查先画锁图：节点是锁，边是获取顺序；存在环就有死锁风险。不要用“全部改成 `synchronized`”解决并发，它可能把吞吐和尾延迟转移到主线程。`ReentrantLock` 适合可中断、可超时、多个 Condition 的场景；公平锁减少饥饿但会降低吞吐；`ReadWriteLock` 在写多、读短或读写竞争激烈时可能比单锁更差。

### B.4 协程与老异步模型的融合

协程迁移不是把 `Observable` 替换成 `Flow` 名称。先建立取消和背压协议，再选择算子：

| 问题 | 协程/Flow 设计 |
| --- | --- |
| 一次性请求 | `suspend` + 明确超时和取消 |
| 最新状态 | `StateFlow`，定义初值和恢复策略 |
| 一次性事件 | `SharedFlow` 或显式事件队列，定义重复消费语义 |
| 多生产者 | `Channel`/actor，限定写入方 |
| 回调 API | `callbackFlow` + `awaitClose` |
| 事务 | 将 DB transaction 包在单一 owner scope，避免跨 dispatcher 修改状态 |

`CoroutineExceptionHandler` 只处理未捕获的根协程异常，不能替代业务错误返回；`SupervisorJob` 隔离兄弟失败，但必须由 owner 观察失败。测试要覆盖取消竞态、重复订阅、重放、超时和进程重建。

## C. Framework 主线：启动、组件、消息、Binder、窗口

### C.1 启动指标的严格定义

```text
process start -> bindApplication -> first Activity callback
              -> first draw submitted -> frame presented -> interactive
```

`StartingWindow`/Android 12 SplashScreen 只是系统展示层，不能代表真实首帧；TTID、TTFD、首个可交互事件和页面业务 ready 应分别埋点。启动优化先画依赖图，将 Provider、静态初始化、ContentObserver、网络预取和日志采集分类为关键/可延迟/可取消，并给每类设置预算。

### C.2 Activity、Fragment、Window 的状态机

Activity 的 token、ActivityRecord、Window token、ViewRoot token 在不同进程和层次使用。Fragment 事务默认异步：`commit()` 只把操作加入队列，`commitNow()` 改变执行时序但限制与 back stack 的组合；`commitAllowingStateLoss()` 只允许在状态保存后提交，不保证恢复。页面状态要拆成：

1. 瞬时 UI 状态：View/Compose state。
2. 配置重建可恢复状态：ViewModel + SavedState。
3. 进程死亡仍需保留的业务状态：数据库/文件/服务端。

`hide/show`、`detach/attach`、`replace`、ViewPager2 的销毁策略分别影响 View 内存、生命周期回调和返回栈；多 Tab 方案必须以页面数量、恢复成本和状态所有权为依据。

### C.3 Handler、同步屏障和 ANR 的统一解释

主线程 `Looper` 的“死循环”是事件泵；它空闲时通过 native poll 休眠。同步消息会被 barrier 跳过，异步消息可继续执行，所以 Choreographer 能把帧回调插入队列。但 barrier 不会终止已执行的长消息，也不会降低消息处理的 CPU 成本。

ANR 是一个时间窗口被持续占用的结果，常见占用者：

- 主线程同步 Binder 等待服务端锁或 I/O。
- 主线程执行磁盘、解码、JSON、布局或大批量 bind。
- 锁顺序反转、线程池饥饿、优先级反转。
- 广播/Service/Provider 生命周期回调超时。

证据要沿时间轴拼接：traces 的栈、Binder calls、线程状态、调度延迟、GC pause、磁盘 latency 和 CPU frequency。只看当前主线程栈容易把“等待者”误认成“持锁者”。

### C.4 Binder 的三个容易答错的边界

1. **一次拷贝不是零拷贝**：发送方数据仍要复制到目标的映射区域；FD/共享内存适合大数据，但需要额外生命周期和安全协议。
2. **`oneway` 不是无限异步**：调用方返回后，服务端仍受 Binder 线程池、事务队列和下游依赖限制。
3. **同进程调用会短路**：`Stub.asInterface()` 在本进程返回本地对象，很多跨进程成本和调用身份语义不会出现，测试必须覆盖真正 remote process。

服务接口要有 schema/version、最大 payload、超时、取消、幂等、错误码和死亡重连协议。服务端权限校验不应只放在 `onBind`，敏感方法还要在每次事务核验 UID/权限/AppOps。

### C.5 Window、Surface、VSync 的生产故障

```text
ViewRootImpl
  -> SurfaceControl/Surface
  -> BufferQueue producer/consumer
  -> SurfaceFlinger layer
  -> HWC composition
```

黑屏可能是“没有提交 buffer”，花屏可能是 stride/format/色彩矩阵错误，掉帧可能是 producer 未按 VSync 供给，合成慢可能是 GPU/HWC 压力。Surface 对象可通过 Parcel 传递其连接和句柄，但 Buffer 生命周期仍由 producer/consumer 协议管理。每次排查都记录 surface 创建、连接、尺寸、格式、buffer dequeue/queue、销毁时间。

## D. UI、渲染和状态架构

### D.1 View 性能不能只看层级数

一次卡顿要拆为：input dispatch、主线程消息、measure、layout、draw、RenderThread、GPU、SurfaceFlinger 和合成等待。布局扁平化只对 measure/layout 有效；过度绘制只解释部分 GPU 成本；RecyclerView 复用不能消除图片 decode、文本 layout 和业务 bind。

RecyclerView 调优顺序：稳定 key/复用类型 -> payload 局部更新 -> 预取和缓存 -> 异步 diff -> 图片尺寸与解码 -> 避免 bind 中同步 I/O。用 FrameTimeline 和 trace 判断真正超预算的阶段。

### D.2 Compose 审查清单

- 状态是否由唯一 owner 持有，UI 是否只发 intent。
- 参数是否稳定，集合是否使用稳定 key，是否因新对象导致无意义重组。
- `remember` 是否跨越了正确的生命周期，是否缓存了过大的对象。
- `derivedStateOf` 是否减少了真正的读取传播，而不是增加计算。
- 副作用是否使用 `LaunchedEffect`/`DisposableEffect` 的正确 key，并在销毁时取消。
- Compose 与 View 互嵌时是否出现双重状态、重复监听或生命周期不一致。

## E. 性能工程和 APM 的闭环细节

### E.1 事件模型

建议事件结构至少包含：

```text
eventName, schemaVersion, eventTime, monotonicTime
appVersion, buildId, apiLevel, deviceModel, rom
process, thread, page, traceId, sampleReason
duration, status, errorCode, queueDepth, dropCount
privacyClass, experimentId
```

墙上时间用于关联用户日志，单调时钟用于耗时；跨进程/跨设备要保留时间源和校准误差。采样应按事件价值、故障严重度和尾延迟分层，关键错误可以全量、正常性能按概率、长尾按自适应采样。

### E.2 本地队列和上报

```text
producer -> bounded ring/queue -> WAL segment -> batch
                                      |
                                  checksum/version
                                      v
                           gzip/encrypt -> upload
```

队列必须有容量和优先级：Crash/ANR/安全事件高于普通埋点；满时丢弃策略要可统计。WAL 采用段文件、校验、原子 rename 和启动恢复；上报采用批量、指数退避、网络/电量约束、幂等 id。SDK 自身要暴露 dropped、flush latency、disk usage 和 upload error，避免监控组件成为被监控对象。

### E.3 后端存储与治理

ClickHouse 适合高吞吐聚合，ES 适合检索；按日期、版本、设备和事件分区，使用 TTL 做冷热分层，查询避免高基数字段无约束扫描。告警要绑定 Owner、版本、阈值、样本量和回滚动作；只展示曲线而没有治理任务，不能称为性能平台。

## F. 网络、缓存、数据库和安全的统一边界

### F.1 网络失败模型

网络请求至少拆成：DNS、连接建立、TLS、协议协商、服务端排队、首字节、下载、解码、渲染。每段都有不同 timeout 和重试策略。重试只对幂等操作开放，必须带指数退避、抖动、总预算和熔断；连接池复用不代表服务端没有排队，HTTP/2 多路复用也可能出现单连接拥塞。

缓存策略要区分 HTTP cache、内存对象缓存、磁盘资源缓存、业务结果缓存；每层的 key、TTL、失效、版本和一致性不应混用。缓存命中后仍需测量 lookup、解压、decode、transform、bind 的 P95/P99。

### F.2 SQLite 的锁和索引证据

```text
SQL -> parser -> query planner -> B-Tree/pager -> WAL/journal -> fsync
```

WAL 允许读写并行，但 checkpoint 会把 WAL 合并回主库；长读事务会阻塞 checkpoint，导致 WAL 持续增长。写事务应短、批量、可重试；禁止在事务中执行网络和用户回调。索引要用真实数据和 `EXPLAIN QUERY PLAN` 验证，覆盖索引减少回表，但增加写放大和存储。

迁移要覆盖空库、每个历史版本、异常中断和降级恢复；生产发布前做迁移耗时、锁等待、磁盘峰值和回滚演练。

### F.3 WebView、权限和 URI 安全

WebView bridge 的真正边界是“网页 origin 能调用哪些 native 能力”，不是 API 名字。桥接协议要有 origin 白名单、方法白名单、参数校验、生命周期和超时；销毁 WebView 时解绑回调、停止加载、清理 JS interface 和线程引用。`content://` URI 的访问依赖 grant 权限和 provider 规则，FileProvider 路径不能过宽。

TLS、证书锁定、应用签名、R8 混淆和运行时权限都不能替代服务端鉴权。密钥轮换、失效、设备时间错误、代理和 ROM 证书库差异必须有降级/诊断路径。

## G. 构建、三方框架和跨平台的深度决策

### G.1 构建问题的分层定位

```text
configuration -> dependency resolution -> Kotlin/Java/KSP
              -> resource merge/AAPT2 -> D8/R8 -> dex/package/sign
```

构建变慢先做阶段 profile，再判断是模块数量、ABI 泄漏、KSP 聚合、资源合并、R8、缓存失效还是 CI 排队。`api` 扩散依赖会扩大编译影响面；组件化的收益来自稳定 ABI 和并行构建，而非目录切分。

### G.2 三方库源码的统一实验

对 OkHttp、Glide、RxJava、ARouter、GreenDao、LeakCanary、Mars 等库，建议用同一张实验表：

| 维度 | 实验问题 |
| --- | --- |
| 线程 | 回调在哪个线程？切换发生前还是后？ |
| 生命周期 | owner 销毁后对象何时释放？ |
| 缓存 | key 如何生成？失效和淘汰是什么？ |
| 失败 | 超时、取消、异常、重试如何传播？ |
| 资源 | buffer、fd、线程、磁盘和内存上限在哪里？ |
| 观测 | 能否拿到阶段耗时、队列、命中和丢弃指标？ |

### G.3 跨平台的成本模型

跨平台方案不能只比较开发人力，还要比较运行时常驻内存、首屏、包体、线程通信、调试工具、系统能力覆盖和版本迁移。Flutter Engine 复用减少初始化但增加常驻内存；RN/JS bridge 的批量通信和 JSI 取舍影响交互尾延迟；WebView 适合内容和运营，但安全、渲染一致性和系统能力边界最复杂。

## H. 专家排障与决策模板

### H.1 故障排查五段式

```text
现象
  -> 可观测定义（时间、样本、版本、设备、P99）
根因假设
  -> 每个假设对应一条证据和一个反例实验
临时规避
  -> 降级/限流/开关，保留回滚
长期根治
  -> 修复边界、所有权、队列或协议
校验
  -> 自动化回归 + 灰度对照 + 版本门禁
```

### H.2 方案对比必须包含的字段

| 字段 | 要回答的问题 |
| --- | --- |
| 收益 | 哪个指标会改善，改善机制是什么？ |
| 代价 | 代码、包体、构建、内存、功耗、团队维护成本？ |
| 风险边界 | 哪些 API/ROM/ABI/权限/数据规模下会失效？ |
| 迁移 | 是否能分阶段、双写、灰度、回滚？ |
| 适用 | 哪种流量、生命周期、可靠性要求适合？ |
| 证据 | 用什么实验和线上指标证明？ |

### H.3 项目表达

用“背景 -> 约束 -> 关键判断 -> 方案 -> 证据 -> 结果 -> 复盘”讲项目。技术专家不只说做了什么，还要说为什么没有选其他方案、失败边界在哪里、如何让结果被团队复用。结果至少带基线、对照组、P50/P95/P99、负向指标和回滚阈值。

## I. 训练路线和验收

| 阶段 | 训练内容 | 验收 |
| --- | --- | --- |
| 1-2 周 | 建立真实故障地图和指标字典 | 10 个问题的现象/证据/Owner |
| 3-5 周 | 选 Binder/Looper/启动/UI 一条链源码+实验 | 时序图、最小复现、版本差异 |
| 6-8 周 | 完成一次性能/APM/稳定性改造 | 灰度报告和回滚方案 |
| 9-10 周 | 做一个 Gradle/Lint/插桩/诊断工具 | CI 门禁或可复用组件 |
| 11-12 周 | 复盘和分享 | ADR、Runbook、训练题 |
| 3-6 个月 | 深入专项并建立跨版本矩阵 | 平台化指标和治理闭环 |
| 6-12 个月 | 推动跨团队标准和培养梯队 | 问题前置率、独立解决率、复用率 |

验收标准不是“读完”，而是能在无资料时完成：定位入口、画出调用链、指出所有权、给出两个方案、设计实验、解释 P99、写回滚和把结论沉淀成自动化。

---

## 面试追问补充：26-Android专家级融合总册

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：26-Android专家级融合总册 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：原理、边界条件、工程实践与可验证性。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

