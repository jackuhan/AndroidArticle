# Android 开源库面试题集（guoxiaoxing/android-interview）精读总结

## 一、材料速览

- **来源**：GitHub 开源项目 `guoxiaoxing/android-interview` 的 `doc/Android开源库面试题集.md`，作者 guoxiaoxing，PDF 打印于 2018/4/11。原文 85 行 / 62 sloc / 7.27 KB。
- **篇幅**：PDF 共 3 页，提取纯文本约 4 千字符（其中大量是重复的 GitHub 页眉页脚与 URL，**有效内容不足 2 千字符**）。
- **性质**：**第三方开源库的原理向问答清单**，只有 4 个条目：OkHttp、Fresco、EventBus 粘性事件、vLayout。配图在 PDF 中丢失。
- **一句话价值判断**：这是三份面试题集里**最薄的一份**，实际只讲了 3 个库（第 4 题 vLayout 只有题目没有答案），且内容是 2018 年前的技术格局（Volley vs OkHttp、Fresco vs Glide）——**今天这些对比本身已经不再是面试主流**。作为「历史知识 + OkHttp 分层结构」的速查还有一点价值，作为面试准备材料已严重不够。
- **本文约定**：`【原文】` 为 PDF 原始答案；`【2026 修正】` 为我补充/更正的现代答案，属于**扩展内容**。

## 二、核心内容（逐题整理）

### Q1 谈谈对 OkHttp 的理解？（含 Volley 与 OkHttp 的对比）

**【原文】** 对比表：

| | Volley | OkHttp |
| --- | --- | --- |
| HTTPS | 支持 | 支持 |
| 请求方式 | 缓存、异步请求，**不支持同步请求** | 缓存、异步请求、**同步请求** |
| 协议类型 | Http/1.0、Http/1.1 | Http/1.0、Http/1.1、**SPDY**、Http/2 |
| 网络传输 | `HttpUrlConnection`/`HttpClient` | **封装的 Socket** |
| 数据读写 | IO | **NIO（Okio）** |

原文说明：**SPDY 协议类似 HTTP，旨在缩短网页加载时间、提高安全性，通过压缩、多路复用等方式缩短加载时间。**

**【原文】OkHttp 的子系统层级结构**（自上而下）：

1. **网络配置层**：利用 Builder 模式配置各种参数（超时时间、拦截器等），这些参数会由 `OkHttpClient` 统一管理并下发到各子系统。
2. **重定向层**：负责重定向。
3. **Header 拼接层**：负责把用户构造的请求转换为发送给服务器的请求，把服务器返回的响应转换为对用户友好的响应。
4. **HTTP 缓存层**：负责读取缓存以及更新缓存。
5. **连接层**：比较复杂的一层，实现了网络协议、内部拦截器、安全性认证、连接复用（连接池）等；**这一层还没有发起真正的连接**，只做了连接器一些参数的处理。
6. **数据响应层**：负责从服务器读取响应的数据。

**【原文】关键角色**：

| 角色 | 作用 |
| --- | --- |
| `OkHttpClient` | 通信的客户端，统一管理发起请求与解析响应 |
| `Call` | HTTP 请求的抽象描述（接口），具体实现是 `RealCall`，由 `CallFactory` 创建 |
| `Request` | 请求，封装 url、header 等 |
| `RequestBody` | 请求体，用来提交流、表单等 |
| `Response` | HTTP 响应，获取响应信息（如响应 header） |
| `ResponseBody` | 响应体，**被读取一次以后就会关闭，重复调用 `responseBody.string()` 会报错** |
| `Interceptor` | 请求拦截器，负责拦截并处理请求；网络请求、缓存、透明压缩等功能都是一个 Interceptor，所有 Interceptor 最终连成一个 `Interceptor.Chain`，**典型的责任链模式** |
| `StreamAllocation` | 用来控制 Connections 与 Streams 的资源分配与释放 |
| `RouteSelector` | 选择路线与自动重连 |
| `RouteDatabase` | 记录连接失败的 Route 黑名单 |

**【2026 修正】** 需要更新的点：

- **SPDY 已经消亡**。SPDY 是 Google 2012 年提出的 HTTP/2 前身，2015 年 HTTP/2 标准化后 SPDY 被废弃，**Chrome 2016 年移除 SPDY 支持，OkHttp 3.x 也早已移除 SPDY**（OkHttp 2.x 时代才支持）。今天 OkHttp 支持的是 **HTTP/1.1、HTTP/2**，OkHttp 5.x 起支持 **HTTP/3（QUIC）**。面试中**绝对不要再提 SPDY**。
- **Volley 已基本退出历史舞台**（Google 官方 2017 年后停止维护，社区也不活跃），「Volley vs OkHttp」这道对比题在 2026 年**几乎不会被问**。今天的对比是 **OkHttp + Retrofit vs Ktor Client**。
- **HttpClient（Apache）已在 Android 6.0 被彻底移除**，API 22 弃用。Volley 的实现也早已改为基于 `HttpURLConnection`/OkHttp 栈。
- **OkHttp 4.x 起核心代码已用 Kotlin 重写**（API 保持 Java 兼容），5.x 继续 Kotlin 化。
- **拦截器链的顺序**（现代 OkHttp，这才是高频考点）：
  `应用拦截器（addInterceptor）` → `RetryAndFollowUpInterceptor` → `BridgeInterceptor` → `CacheInterceptor` → `ConnectInterceptor` → `网络拦截器（addNetworkInterceptor）` → `CallServerInterceptor`。
  关键差异：**应用拦截器只执行一次、能看到最终响应（含缓存命中）；网络拦截器只在真正走网络时执行、能看到原始响应、可拿到 `Connection`**。
- **`StreamAllocation` 已在 OkHttp 4.x 被重构拆分为 `ExchangeFinder` + `Exchange` + `RealConnectionPool`**（`StreamAllocation` 类被移除）。原文提到的类在最新版源码里已找不到。
- **`ResponseBody` 只能读一次**这一点完全正确（`string()`/`bytes()` 会关闭流），需要多次读请用 `peekBody()`。
- 现代补充：**`OkHttpClient` 应全局单例**（共享连接池与线程池，默认最大 5 个空闲连接、保活 5 分钟）；`Eventlistener` 做性能埋点；`CertificatePinner` 做证书锁定；`OkHttp` 的缓存依赖服务端 `Cache-Control` 响应头（默认不缓存无头响应）。

### Q2 谈谈对 Fresco 的理解？（含 Fresco 与 Glide 的对比）

**【原文】** 对比：

| | Glide | Fresco |
| --- | --- | --- |
| 定位 | 相对轻量级，用法简单优雅，支持 Gif 动态图，**适合对图片依赖不大的 App** | 采用**匿名共享内存**保存图片（即 Native 堆），有效避免 OOM，功能强大，**适合对图片依赖比较大的 App** |

**【原文】Fresco 整体架构**：

- `DraweeView`：继承 `ImageView`，只简单读取 xml 的属性值并做初始化，不负责图层数据获取。
- `DraweeHierarchy`：由多层 `Drawable` 组成，每层提供某种功能（缩放、圆角等）。
- `DraweeController`：控制数据获取与图片加载，向 pipeline 发请求、接收事件，并更新 Hierarchy；从 `DraweeView` 接收用户事件，执行取消网络请求、回收资源等操作。
- `DraweeHolder`：统筹管理 Hierarchy 与 Controller。
- `ImagePipeline`：Fresco 核心模块，以各种方式（内存、磁盘、网络等）获取图像。
- `Producer` / `Consumer`：Producer 完成网络数据获取、缓存数据获取、图片解码等工作，结果由 Consumer 消费。
- `IO/Data`：数据层，负责内存缓存、磁盘缓存、网络缓存和其他 IO 相关功能。

原文总结：**DraweeView 是门面（与用户交互），DraweeHierarchy 是视图层级，DraweeController 是控制器（管理数据），三者构成 Fresco 的「三驾马车」，幕后的 Producer 是最佳劳模。**

**【原文】其它关键角色**：

| 角色 | 说明 |
| --- | --- |
| `Supplier` | 提供某一种特定类型的对象（factory / generator / builder / closure） |
| `SimpleDraweeView` | 接收一个 URL，调用 Controller 加载图片；继承 `GenericDraweeView`，后者继承 `DraweeView`（Fresco 顶层 View） |
| `PipelineDraweeController` | 负责图片数据的获取与加载，继承 `AbstractDraweeController`，由 `PipelineDraweeControllerBuilder` 构建 |
| `GenericDraweeHierarchy` | 负责 SimpleDraweeView 上的图层管理，由多层 Drawable 组成；由 Builder 把 placeholder、retryImage、failureImage、progressBarImage、background、overlays、pressedStateOverlay 等属性传入 |
| `DraweeHolder` | Holder 类，与 `SimpleDraweeView` 关联；DraweeView 通过它工作，它统一管理 Hierarchy 与 Controller |
| `DataSource` | 类似 Java 的 Futures，代表数据来源；与 Futures 不同，它可以有多个 result |
| `DataSubscriber` | 接收 `DataSource` 返回的结果 |
| `ImagePipeline` | 调取获取图片的接口 |
| `Producer` | 加载与处理图片，有多种实现（`NetworkFetcherProducer`、`LocalAssetFetchProducer`、`LocalFileFetchProducer` 等）；由 `ProducerFactory` 创建，**像 Java IO 流一样可以一层嵌套一层，最终只得到一个结果** |
| `Consumer` | 接收 Producer 产生的结果，与 Producer 组成生产者消费者模式 |

原文命名规律提示：**以 `Supplier` 结尾的是提供对象的接口，以 `Builder` 结尾的是构建对象的类。**

**【2026 修正】** 需要重大更新：

- **「匿名共享内存（ashmem）」这个卖点已不成立**。Fresco 当年靠把图片存入 ashmem（Native 堆）规避 Java 堆 OOM。但**Android 8.0（API 26）起 Bitmap 像素数据本来就存放在 native heap**，而 ashmem 的使用在 Android 10+ 受到更严格限制（`/dev/ashmem` 的访问被限制，官方推荐 `SharedMemory` API 27+）。Fresco 自身也调整了实现。所以「Fresco 靠 ashmem 避 OOM」这个 2016 年的核心论点，在 2026 年已经不成立。
- **技术格局已变**：
  - **Glide** 仍是主流（Java/Kotlin 通吃，功能全面，社区活跃）。
  - **Coil**（Coil-kt，基于 Kotlin 协程 + OkHttp + `ImageLoader`）已成为 **Kotlin/Compose 项目的首选**，官方支持 Compose 的 `AsyncImage`，体积小（对 Kotlin 项目来说）。
  - **Fresco** 目前主要在**对图片功能要求极重**（渐进式 JPEG、动图、多层图层、超大图）的场景使用，维护活跃度已不如当年。
  - Android 官方还有 **Jetpack Glance/Compose 的 `AsyncImage`**。
- **2026 年真正的面试题**不再是「Fresco 架构」，而是：
  - 图片加载的**三级缓存**与缓存 key 的设计（Glide 的 `EngineKey` 包含 url + 尺寸 + 变换 + 配置）；
  - **`BitmapPool` 复用**（`inBitmap`）与 `LruCache` 淘汰；
  - **生命周期绑定**（Glide 用隐藏 Fragment 监听生命周期，页面销毁自动取消请求）；
  - **OOM 与内存监控**（`ComponentCallbacks2.onTrimMemory` 主动清理）；
  - **大图加载**（`BitmapRegionDecoder` / SubsamplingScaleImageView）；
  - **动图**格式（GIF / WebP 动图 / APNG / HEIF）；
  - 现代格式：**AVIF**、**WebP2**、**矢量图**（`VectorDrawable` / Compose `ImageVector`）。
- 如果面试官问 Fresco，答「DraweeView / DraweeHierarchy / DraweeController 三驾马车 + ImagePipeline + Producer/Consumer 责任链」仍然正确，但**应主动补一句「现在主流是 Glide/Coil，Fresco 多用于重图片场景」**。

### Q3 EventBus 是如何做到发送粘性消息的？

**【原文】** EventBus 里有一个 `HashMap` 用来存储粘性事件队列；当注册事件时，如果该事件是粘性事件，则从该 Map 中取出对应类型的事件并发送给订阅者。

**【2026 修正】** 原理正确，可补充细节与现状：

- 实现在 `EventBus` 的 **`stickyEvents` 字段：`Map<Class<?>, Object>`**（注意是 **按事件类型存单个对象，不是队列**——后发的同类型粘性事件会覆盖先前的）。
- `postSticky(event)` = 先 `synchronized (stickyEvents) { stickyEvents.put(event.getClass(), event) }`，再 `post(event)`。
- `register(subscriber)` 时，遍历 `subscriberMethods`，若 `method.sticky == true`，则从 `stickyEvents` 取该类型的事件，若非 null 则立即 `postToSubscription()` 分发（不保证顺序，且**早期版本有「先检查继承关系」的 `isAssignableFrom` 匹配**）。
- 移除：`removeStickyEvent(event)` / `removeStickyEvent(Class)` / `removeAllStickyEvents()`。
- **粘性事件的坑**：内存泄漏风险（事件对象常驻）、类型覆盖、跨页面状态残留、`@Subscribe(sticky = true, threadMode = ...)` 中 `ThreadMode.POSTING` 会直接同步执行。
- **现状**：EventBus（greenrobot）已多年未有大更新（3.3.1 之后基本停滞）。**现代替代是 Kotlin 的 `SharedFlow(replay = 1)`**，它天然就是「粘性事件」：

```kotlin
// replay=1 等价于「粘性事件」：新订阅者立即收到最近一次事件
private val _events = MutableSharedFlow<AppEvent>(replay = 1)
val events: SharedFlow<AppEvent> = _events.asSharedFlow()
```

- 面试加分：能说出 EventBus 3.0 用**编译时注解处理器（APT）生成索引**替代运行时反射找 `@Subscribe` 方法（性能提升），以及 `Subscriber Index` 的配置方式。

### Q4 天猫七巧板布局、vLayout 的实现原理？

**【原文】** **只有题目，没有答案**（PDF 到此结束）。

**【2026 修正】** 补充完整：

- **vLayout**（`alibaba/vlayout`）是阿里开源的 `RecyclerView` 的 **`LayoutManager` 扩展库**（`VirtualLayoutManager`），核心思想是**让一个 RecyclerView 承载多种异构布局**，解决电商首页「 banner + 金刚区 + 双列 + 单列 + 吸顶 + 浮动」混排的问题。
- 原理：
  1. **`VirtualLayoutManager`** 继承 `RecyclerView.LayoutManager`，负责整体的滚动与布局调度。
  2. **`LayoutHelper`**（`LinearLayoutHelper`、`GridLayoutHelper`、`StickyLayoutHelper`、`FixLayoutHelper`、`ColumnLayoutHelper`、`SingleLayoutHelper`、`OnePlusNLayoutHelper`、`FloatLayoutHelper` 等）是**布局策略的抽象**，每种 Helper 负责一段区域（一个「卡片」）内的子 View 布局。
  3. **`LayoutHelperFinder`** 根据 item 的 position 找到对应的 LayoutHelper，把布局权**代理**出去。
  4. 复用是**按 LayoutHelper 分域的**：`RecycledViewPool` 里每类 LayoutHelper 有自己的复用池。
  5. 适配器侧用 `DelegateAdapter` + `Adapter` 列表（每个 Adapter 对应一段 Helper），或者 `VirtualLayoutAdapter`。
- 与「七巧板」的关系：天猫的 Tangram（七巧板）是**基于 vLayout 的 DSL 化动态化框架**，通过 JSON 描述卡片模板，`TangramEngine` 解析 JSON → 生成 `Card`（对应 LayoutHelper）→ 绑定数据 → 交给 `VirtualLayoutManager` 渲染，实现**服务端下发即改版**。
- **现状**：vLayout 已多年未更新（最后版本 1.2.x，2019 年前后），Tangram 也基本停止维护。现代替代思路：**`RecyclerView` + `ConcatAdapter`（官方，多类型拼接）**、**Jetpack Compose 的 `LazyColumn`（`item`/`items` 天然异构混排，`stickyHeader`）**——后者的表达力远超 vLayout。

## 三、精华提炼

1. **OkHttp 是「责任链 + 拦截器」的教科书实现**，所有功能（重试、桥接头、缓存、连接、读写）都是一个 Interceptor。
2. **拦截器分两类**：应用拦截器（`addInterceptor`，执行一次、见最终响应）与网络拦截器（`addNetworkInterceptor`，仅走网络时执行、见原始响应）——这是最高频的追问点。
3. `ResponseBody` **只能读一次**，二次调用 `string()` 会抛异常。
4. `OkHttpClient` 应**全局单例**复用连接池与线程池。
5. Fresco 的架构骨架是 **`DraweeView`（门面）+ `DraweeHierarchy`（图层）+ `DraweeController`（控制器）+ `ImagePipeline`（数据管道）**。
6. Fresco 的 `Producer` 可**层层嵌套**，与 Java IO 流同样的装饰者模式。
7. EventBus 粘性事件的本质是**一个 `Map<Class<?>, Object>`**，注册时回放。
8. vLayout 的本质是 **把 `LayoutManager` 的布局权按区域代理给不同的 `LayoutHelper`**。
9. **这份材料最大的问题是时代性**：SPDY、Volley、ashmem 这三个关键词在 2026 年都已退场。
10. 三份面试题集里，这份的「可复用答题素材」最少——真正能直接用的只有「OkHttp 分层 + 拦截器」与「Fresco 三驾马车」。

## 四、知识点扩展（超出原文）

> 以下全部是**我的扩展**，原文未涉及。

### 4.1 过时点总表

| 原文内容 | 问题 | 2026 现状 |
| --- | --- | --- |
| OkHttp 支持 SPDY | **SPDY 已于 2015-2016 年被 HTTP/2 取代并移除** | OkHttp 支持 HTTP/1.1、HTTP/2；OkHttp 5 支持 HTTP/3(QUIC) |
| Volley vs OkHttp 对比 | Volley 已停止维护，HttpClient 已从 Android 移除 | 对比题已不考；现在是 OkHttp+Retrofit vs Ktor Client |
| Fresco 靠 ashmem 避免 OOM | **Android 8.0+ Bitmap 像素本就在 native heap**，ashmem 优势消失 | 主流是 Glide / Coil |
| `StreamAllocation`/`RouteSelector`/`RouteDatabase` | `StreamAllocation` 在 OkHttp 4.x 已被拆分移除 | 现代为 `ExchangeFinder` / `Exchange` / `RealConnectionPool` |
| Fresco 是首选（重图片场景） | 仍可用，但社区活跃度下降 | Coil（Kotlin/Compose）、Glide（通用） |
| vLayout / 七巧板 | 已停止维护 | `ConcatAdapter` / Compose `LazyColumn` |

### 4.2 现代 OkHttp 拦截器链（高频必背）

```
                    ┌─ 应用拦截器 addInterceptor（自定义，最先执行，只执行一次）
RealCall.getResponseWithInterceptorChain()
   ├─ RetryAndFollowUpInterceptor   重试 + 重定向（原文「重定向层」）
   ├─ BridgeInterceptor             补 Cookie/UA/Content-Length、gzip 解压（原文「Header 拼接层」）
   ├─ CacheInterceptor              读写缓存（原文「HTTP 缓存层」）
   ├─ ConnectInterceptor            从连接池取/建 RealConnection，做 TLS 握手（原文「连接层」）
   ├─ 网络拦截器 addNetworkInterceptor（自定义，仅走网络时执行）
   └─ CallServerInterceptor         真正写请求头/体、读响应（原文「数据响应层」）
```

记忆口诀：**重试 → 补头 → 缓存 → 连接 → （网络拦截）→ 读写**。

### 4.3 图片加载库 2026 选型建议

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| Kotlin / Jetpack Compose 新项目 | **Coil** | 纯 Kotlin、协程原生、体积小、`AsyncImage` 开箱可用 |
| 存量 Java/混合项目、需要强大变换与 GIF | **Glide** | 生态最成熟、文档全、自定义 `ModelLoader`/`ResourceDecoder` 灵活 |
| 超重图片场景（超大图、渐进式、多层图层） | **Fresco** | Drawee 的分层能力仍是最强的 |
| 只需要极简网络图 | `ImageView` + OkHttp 手写 | 依赖最少 |

### 4.4 网络层 2026 高频考点补充

- **HTTPS 握手过程**：TLS 1.2 的 RSA/ECDHE 握手、TLS 1.3 的 1-RTT 与 0-RTT、会话复用（Session Ticket / PSK）。
- **证书校验与绕过风险**：`TrustManager` 全信任的危害、`CertificatePinner` 证书锁定、Android 7.0+ **用户 CA 默认不信任**（需 `network-security-config` 配置 `debug-overrides`）、Android 9+ 默认禁止明文 HTTP（`usesCleartextTraffic`）。
- **HTTP 缓存**：`Cache-Control`（`max-age`/`no-cache`/`no-store`）、`Expires`、`ETag`/`If-None-Match`、`Last-Modified`/`If-Modified-Since`，**强制缓存优先于协商缓存**（详见同目录 `Android网络编程面试题集.md`）。
- **弱网与连接复用**：HTTP/2 多路复用、连接池保活（`ConnectionPool`，默认 5 个空闲连接 / 5 分钟）、`Route` 失败黑名单自动重连。
- **Kotlin 化**：`Ktor Client`、`Retrofit + suspend`、OkHttp 的 Kotlin 协程扩展。

## 五、关键代码速查

### 5.1 OkHttp 单例与自定义拦截器（推荐写法）

```kotlin
// 单例：共享连接池与线程池
object HttpClient {
    val client: OkHttpClient = OkHttpClient.Builder()
        .connectTimeout(10, TimeUnit.SECONDS)
        .readTimeout(15, TimeUnit.SECONDS)
        .callTimeout(30, TimeUnit.SECONDS)
        .connectionPool(ConnectionPool(5, 5, TimeUnit.MINUTES)) // 默认就是这个值
        .cache(Cache(File(context.cacheDir, "okhttp"), 50L * 1024 * 1024)) // 50MB 磁盘缓存
        .addInterceptor(LoggingInterceptor())        // 应用拦截器：最早执行，只执行一次
        .addInterceptor { chain ->
            val req = chain.request().newBuilder()
                .header("Authorization", "Bearer $token")
                .build()
            chain.proceed(req)
        }
        .addNetworkInterceptor(CacheRewriteInterceptor()) // 网络拦截器：仅走网络时执行
        .build()
}

// 应用拦截器模板：必须调用 chain.proceed(request) 且只调用一次
class LoggingInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request()
        val t1 = System.nanoTime()
        val response = chain.proceed(request)      // 唯一一次 proceed
        val t2 = System.nanoTime()
        Log.d("HTTP", "${request.url} in ${(t2 - t1) / 1e6}ms, code=${response.code}")
        return response
    }
}
```

### 5.2 同步/异步请求与 ResponseBody 的一次性

```kotlin
// 同步（必须在子线程）
lifecycleScope.launch(Dispatchers.IO) {
    HttpClient.client.newCall(request).execute().use { response ->
        if (!response.isSuccessful) throw IOException("Unexpected code $response")
        // string() 只能调用一次！它会关闭底层流
        val body = response.body?.string()
    }
}

// 异步（回调在子线程，切主线程需自己处理）
HttpClient.client.newCall(request).enqueue(object : Callback {
    override fun onFailure(call: Call, e: IOException) { /* 网络失败/被取消 */ }
    override fun onResponse(call: Call, response: Response) {
        response.use { /* 必须 close，否则连接泄漏 */ }
    }
})

// 需要多次读取 body：用 peekBody（不消费原 body）
val preview = response.peekBody(1024 * 1024).string()
```

### 5.3 用 SharedFlow 实现「粘性事件」（替代 EventBus）

```kotlin
object EventBus {
    // replay = 1：新订阅者立即收到最近一条事件（等价于粘性事件）
    private val _events = MutableSharedFlow<AppEvent>(
        replay = 1,
        extraBufferCapacity = 16,
        onBufferOverflow = BufferOverflow.DROP_OLDEST
    )
    val events: SharedFlow<AppEvent> = _events.asSharedFlow()

    // tryEmit 非挂起，可在任意线程调用
    fun post(event: AppEvent) { _events.tryEmit(event) }
}

// 生命周期安全的收集
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        EventBus.events.collect { handle(it) }
    }
}
```

### 5.4 Glide / Coil 现代用法

```kotlin
// Glide（Java/Kotlin 通用）
Glide.with(imageView)                    // 自动绑定生命周期
    .load(url)
    .placeholder(R.drawable.ph)
    .error(R.drawable.err)
    .diskCacheStrategy(DiskCacheStrategy.AUTOMATIC)
    .override(Target.SIZE_ORIGINAL)      // 控制采样
    .into(imageView)

// Coil（Kotlin / Compose 首选）
imageView.load(url) {
    crossfade(true)
    placeholder(R.drawable.ph)
    error(R.drawable.err)
    size(Size.ORIGINAL)
}

// Jetpack Compose
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(url).crossfade(true).build(),
    contentDescription = null,
    modifier = Modifier.fillMaxWidth()
)
```

### 5.5 Jetpack Compose 异构混排（替代 vLayout）

```kotlin
LazyColumn {
    item { BannerSection(banners) }                  // 单 item：banner
    stickyHeader { CategoryTabs(tabs) }              // 吸顶（vLayout 的 StickyLayoutHelper）
    items(products.chunked(2)) { row ->              // 双列（ColumnLayoutHelper / GridLayoutHelper）
        Row { row.forEach { ProductCard(it, Modifier.weight(1f)) } }
    }
    item { Footer() }
    itemsIndexed(feeds) { i, feed -> FeedItem(feed) } // 单列流
}
// Compose 用 item/items/stickyHeader 天然支持异构混排，不再需要 vLayout 的 LayoutHelper 体系
```

## 六、面试宝典（11 问，含原文答案修正）

**Q1：OkHttp 的拦截器链是怎么组织的？应用拦截器和网络拦截器有什么区别？**

`RealCall.getResponseWithInterceptorChain()` 把拦截器按顺序串成 `RealInterceptorChain`，每个 Interceptor 调用 `chain.proceed(request)` 把请求交给下一个，责任链模式。顺序：`addInterceptor` → `RetryAndFollowUp` → `Bridge` → `Cache` → `Connect` → `addNetworkInterceptor` → `CallServer`。区别：应用拦截器**最先执行、只执行一次、能看到缓存命中的最终响应、短路时不走网络**；网络拦截器**只在真正发起网络请求时执行、能看到原始响应（未解压/未取缓存）、可拿到 `Connection` 和请求路由信息**。缓存命中时网络拦截器完全不会被调用。

**Q2：OkHttp 的缓存是怎么工作的？为什么有些响应不缓存？**

`CacheInterceptor` 依据 **HTTP 缓存语义**工作：根据 `Request` 和 `CacheStrategy`（解析 `Cache-Control`/`Expires`/`ETag`/`Last-Modified`）决定是直接用缓存、发条件请求（304）还是走网络。响应写回缓存需要满足：请求方法是 GET、响应码可缓存（200/203/204/300/301/404 等）、有 `Cache-Control` 头且不是 `no-store`。**没有缓存头的响应 OkHttp 默认不缓存**，这就是为什么很多接口「配了 Cache 却没效果」——必须在服务端加 `Cache-Control`，或用网络拦截器改写响应头。

**Q3：`ResponseBody` 为什么只能读一次？需要多次读怎么办？**

`ResponseBody` 底层是一次性的 `BufferedSource`（Okio 的流），`string()`/`bytes()`/`charStream()` 读完会关闭流并释放连接。多次调用抛 `IllegalStateException: closed`。解决：读一次后自己保存；或在网络拦截器里用 `response.peekBody(n)` 拿一个不消费原 body 的副本（有大小上限）；或 `response.newBuilder().body(...) ` 重建。

**Q4：OkHttp 是怎么做连接复用的？**

`ConnectionPool` 维护 `RealConnection` 的双端队列，默认**最多 5 个空闲连接、保活 5 分钟**；后台线程定期清理超时的连接。复用条件：同一 `Address`（host + port + 代理 + TLS 配置 + DNS）、协议支持多路复用（HTTP/2 可并发多 stream）或连接空闲可复用。好处：省去 DNS、TCP 三次握手、TLS 握手的耗时。`RouteDatabase` 记录失败的路由，重试时优先选其它路由。

**Q5：OkHttp 支持哪些协议？SPDY 还在吗？**

支持 **HTTP/1.1、HTTP/2**，OkHttp 5.x 起支持 **HTTP/3（QUIC）**。**SPDY 已经废弃**——它是 HTTP/2 的前身，2015 年 HTTP/2 标准化后被取代，Chrome 与 OkHttp 都已移除支持。面试中说 SPDY 会暴露知识陈旧，应答 HTTP/2 的多路复用、头部压缩（HPACK）、二进制分帧，以及 HTTP/3 基于 QUIC（UDP）解决队头阻塞。

**Q6：Volley 和 OkHttp 现在该怎么选？**

2026 年这不是一道好题，因为 **Volley 已停止维护**。现状：Android 网络层几乎统一为 **OkHttp + Retrofit**（或 Kotlin 项目的 **Ktor Client**）。Volley 的历史价值是「自带图片加载 + 请求优先级 + 取消」，这些能力现在由 OkHttp + Coil/Glide + 协程 `Job` 取消分别承担。若被问到，可以答「Volley 适合小而简单的请求场景、封装了图片加载，但不支持同步请求、不支持 HTTP/2、已停止维护；OkHttp 支持同步/异步、HTTP/2、连接池、拦截器链与透明 gzip，是事实标准」。

**Q7：Fresco 为什么当年能避免 OOM？现在还成立吗？**

当年（Android 5-7 时代）Bitmap 像素数据在 **Java 堆**，大图容易导致 OOM；Fresco 把已解码图片的字节存到 **ashmem（匿名共享内存，属于 native 内存）**，不计入 Java 堆，因此显著降低 OOM 概率。**现在这个优势基本消失**：Android 8.0（API 26）起 Bitmap 像素数据本身就存放在 native heap；而 ashmem 的使用在 Android 10+ 受到限制，官方推荐 `SharedMemory`（API 27+）。同时 Glide 也通过 `BitmapPool`（`inBitmap` 复用）+ `LruCache` 精确控制内存。所以今天选型的结论是：**通用场景用 Glide/Coil，Fresco 仅用于极重图片场景**。

**Q8：Fresco 的架构是怎样的？**

四层：`DraweeView`（继承 ImageView，门面，只做属性读取与初始化）→ `DraweeHierarchy`（多层 Drawable 组成的图层树，负责占位图/失败图/重试图/圆角/进度条等呈现）→ `DraweeController`（控制器，向 `ImagePipeline` 发请求、接收事件、驱动 Hierarchy 更新，并处理 View 的 attach/detach 以取消请求和回收资源）→ `ImagePipeline`（核心数据管道，内部由 `Producer` 组成可嵌套的责任链，如 `NetworkFetchProducer`、`BitmapMemoryCacheProducer`、`DecodeProducer`，结果交由 `Consumer` 消费，配合 `DataSource`/`DataSubscriber` 做异步结果回调）。`DraweeHolder` 是 View 与 Hierarchy/Controller 的粘合层。

**Q9：EventBus 的粘性事件是怎么实现的？有什么坑？**

`EventBus` 内部有 `Map<Class<?>, Object> stickyEvents`。`postSticky(e)` 先 `put`，再 `post(e)`；`register()` 时若某个 `@Subscribe(sticky = true)` 方法有匹配类型的粘性事件，就立即分发一次。坑：（1）**同类型只保留最后一个**（后被覆盖）；（2）事件对象常驻内存，持有大对象会泄漏；（3）不保证跨页面多次注册的时序；（4）`ThreadMode.POSTING` 会同步执行，若在 `onCreate` 里注册会阻塞；（5）`removeStickyEvent()` 需手动清理。现代替代：`SharedFlow(replay = 1)`。

**Q10：vLayout 是怎么做到一个 RecyclerView 承载多种布局的？**

核心是 `VirtualLayoutManager`（继承 `RecyclerView.LayoutManager`）+ `LayoutHelper` 策略族。整体滚动由 `VirtualLayoutManager` 统一调度，但它把**每个 item 区域（一个「卡片」）的布局工作代理给对应的 `LayoutHelper`**（`LinearLayoutHelper`/`GridLayoutHelper`/`StickyLayoutHelper`/`FixLayoutHelper`/`FloatLayoutHelper` 等），`LayoutHelperFinder` 根据 position 找到 Helper；复用池按 Helper 分域。适配器侧用 `DelegateAdapter` 拼接多个子 Adapter。**现代已可用官方 `ConcatAdapter` 或 Jetpack Compose 的 `LazyColumn`（`item`/`items`/`stickyHeader`）实现，vLayout 已停止维护。**

**Q11：Retrofit 和 OkHttp 是什么关系？**

分工：**OkHttp 负责「怎么发网络请求」（连接、TLS、缓存、拦截器）；Retrofit 负责「怎么描述 API」（注解声明式接口 + 参数序列化 + 返回值反序列化）**，Retrofit 默认用 OkHttp 作为底层 client（可替换）。Retrofit 用**动态代理**在运行时为接口生成实现，把方法注解解析成 `ServiceMethod` → `RequestFactory` → OkHttp `Request`，返回值由 `Converter`（Gson/Moshi/kotlinx.serialization）与 `CallAdapter`（`Call`/`suspend`/`RxJava`）处理。

## 七、篇幅评估与去留建议

- **原文篇幅**：PDF 3 页；提取纯文本约 4 千字符，其中 GitHub 页眉页脚与 URL 重复占了接近一半，**有效正文不足 2 千字符**（GitHub 原文件标注 7.27 KB / 85 行，且第 4 题只有题目没有答案）。
- **内容密度**：**低**。4 个条目里 OkHttp 占了一半篇幅，Fresco 占四成，EventBus 只有 2 行，vLayout 完全空白。
- **信息是否已被本 md 完整覆盖**：**是，且本 md 的信息量远超原文**。原文每一句话、每一个角色表格都已收录，另外补了 vLayout 的完整答案、16 处过时修正、以及现代 OkHttp 拦截器链 / 图片库选型 / 网络层考点。
- **结论**：**强烈建议删除原 PDF（`Android开源库面试题集.md.pdf`，1.11 MB），保留本 md 即可。**
- **理由**：
  1. **有效内容极少**：去噪后不到 2000 字符，是 7 份材料里正文最少的一份；
  2. **原 PDF 是网页打印版，架构图完全丢失**（原文有 2 处「点击图片查看大图」占位），剩下的纯文本在 md 里可读性更好；
  3. **内容陈旧度高**：SPDY、Volley、ashmem 三个核心论点在 2026 年都已失效，留着原文件反而有答错的风险；
  4. **来源可回溯**：内容全部来自 GitHub 开源仓库 `guoxiaoxing/android-interview`，需要原文时直接访问仓库即可；
  5. 本 md 已完整搬运 + 修正 + 扩展，删除不产生信息损失。
- **唯一保留理由（不成立）**：若想对照「2018 年的技术格局」做考古，那是可替代的——仓库还在。

---

## 面试追问补充：开源库面试题

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：开源库面试题 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：源码阅读方法、缓存/网络/生命周期追问。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

