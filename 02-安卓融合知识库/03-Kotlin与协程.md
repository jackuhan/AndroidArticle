# Kotlin 与协程


## 相关文档

- [[01-JVM与Java核心]]
- [[02-Java并发与线程]]
- [[20-Kotlin语言本体与Java互操作]]
- [[12-Jetpack与Compose]]

---

> 面向资深 Android 工程师。本文以仓库中的 Kotlin、协程、RxJava、Retrofit 与 Android 面试材料为底稿；原材料里 `kotlin.coroutines.experimental`、`UI`、旧版 `launch(UI)` 等已过时写法不沿用。凡超出原材料或对旧内容进行现代化校正的部分，以 **[补充]** 或 **[纠正]** 标注。

## 一、协程的本质：CPS、Continuation 与状态机

### 1.1 先建立正确心智模型

协程不是线程，也不是“更轻量的线程”这一句话就能完整解释的对象。
协程是可挂起、可恢复的计算；线程是执行这段计算的载体。
一个协程先后可以在不同线程上运行，一个线程也可以交替执行大量协程。
`suspend` 只表示函数具备挂起能力，不承诺异步，不承诺切线程，更不承诺不会阻塞。
只有函数内部真正调用非阻塞挂起 API，才能在等待期间释放线程。
如果在 `suspend fun` 中直接调用 `Thread.sleep()`、阻塞 Socket 或同步磁盘 I/O，线程仍然会被阻塞。
原材料强调“异步代码用同步方式表达”，这是协程最直接的工程价值。
其底层不是把同步代码变魔法，而是编译器把控制流改写为 Continuation Passing Style（CPS）与状态机。

```text
源码视角                     编译器/运行时视角
suspend fun load()           load(Continuation) -> Any?
  val a = requestA()   --->  label=0: 调 requestA(cont)，可能返回挂起标记
  val b = requestB(a)        label=1: 取回 a，调 requestB(cont)
  return b                   label=2: 取回 b，完成 continuation

                线程 T1                       线程 T2/T3
                  |                              |
调用状态 0 -------+                              |
遇到挂起点，保存 label/局部变量                  |
返回 COROUTINE_SUSPENDED，T1 可做别的事           |
                                                 | 异步结果到达
                                                 | resumeWith(result)
                  +------ Dispatcher 调度 <------+
                  |
恢复状态 1，继续执行
```

| 概念 | 本质 | 不等于什么 | 面试关键点 |
| --- | --- | --- | --- |
| `suspend` | 编译器参与的函数类型标记 | 自动开线程 | 可调用挂起函数；会追加 `Continuation` 参数 |
| 挂起 | 当前计算返回特殊标记并保存现场 | 阻塞线程 | 等待期间执行线程可归还调度器 |
| 恢复 | 对 Continuation 调用 `resumeWith` | 回到原线程 | 恢复线程由拦截器/调度器决定 |
| 协程 | 可挂起、恢复的计算实例 | OS 调度实体 | 通常有 `Job`、context 和状态机 |
| 线程 | 执行指令的 OS/JVM 资源 | 协程 | 有栈、调度与上下文切换成本 |

```kotlin
suspend fun userSummary(api: UserApi, id: Long): String {
    val user = api.user(id)       // 挂起点 1
    val score = api.score(id)     // 挂起点 2
    return "${user.name}:$score"
}
```

### 1.2 `suspend` 函数的 CPS 转换

**[补充]** JVM 后端会把挂起函数的返回类型擦成 `Object` 风格，并在末尾追加 `Continuation<? super R>` 参数。
返回值存在两个通道：同步完成时直接返回真实结果；真正挂起时返回单例标记 `COROUTINE_SUSPENDED`。
异步完成后不再通过原 Java 调用栈返回，而是调用传入 Continuation 的 `resumeWith(Result)`。
因此，挂起函数调用方也必须能接收“现在完成”或“以后恢复”两条路径，这正是 suspend 的传染性来源。
Kotlin 源码中的返回类型仍然是 `R`；`Any?` 只是编译后协议，不应泄漏到业务 API。

```text
Kotlin 源码：
suspend fun fetch(id: Long): User

近似 JVM 签名：
Object fetch(long id, Continuation<? super User> completion)

执行结果分叉：
fetch(...) -> User                 // 未挂起，直接完成
fetch(...) -> COROUTINE_SUSPENDED  // 已保存现场，稍后 resumeWith
```

| 路径 | 函数当前返回 | 结果最终去哪 | 是否必须调度 |
| --- | --- | --- | --- |
| 同步快路径 | 真实值 | 当前调用者 | 不一定 |
| 异步挂起 | `COROUTINE_SUSPENDED` | `Continuation.resumeWith` | 取决于 dispatcher |
| 失败快路径 | 抛异常 | 当前调用栈 | 不一定 |
| 挂起后失败 | 特殊标记后恢复失败 | `Result.failure` | 取决于 dispatcher |

```java
// 仅用于理解的近似反编译结果，不代表稳定 ABI。
Object fetch(long id, Continuation<? super User> completion) {
    FetchContinuation c = completion instanceof FetchContinuation
        ? (FetchContinuation) completion
        : new FetchContinuation(completion);
    switch (c.label) {
        case 0:
            c.label = 1;
            Object r = client.enqueue(id, c);
            if (r == COROUTINE_SUSPENDED) return r;
            return r;
        case 1:
            return throwOnFailureAndGet(c.result);
        default:
            throw new IllegalStateException("call to resume before invoke");
    }
}
```

### 1.3 状态机保存什么

**[补充]** 状态机通常由继承 `ContinuationImpl` 或相关内部基类的生成类承载。
`label` 标识下一次恢复要进入的分支。
跨挂起点仍存活的局部变量会“溢出”成状态机对象字段。
`result` 保存最近一次恢复携带的成功值或失败信息。
`completion` 指向上一层 Continuation，从而形成调用链。
没有跨越挂起点的局部变量不必保存；编译器可优化字段数量。
状态机通常是一个 `invokeSuspend` 加 `switch(label)`，不是机械地把源码切成多个真实方法。
原材料把它解释成“多个函数/多个入口”适合入门，但资深回答应补充这个更准确的实现。

```text
ContinuationImpl 实例
+------------------------------+
| label = 1                    |  下一恢复位置
| result = Result<User>        |  恢复携带结果
| L$0 = repository             |  跨挂起点局部变量
| J$0 = userId                 |  跨挂起点 primitive
| completion ------------------+----> 上一层 Continuation
+------------------------------+
               |
               v
         invokeSuspend(result)
               |
         switch(label)
```

| 编译产物 | 作用 | 生命周期 | 性能关注 |
| --- | --- | --- | --- |
| 状态机对象 | 保存执行位置与现场 | 一次挂起调用链 | 分配与字段读写 |
| `label` | 跳转到恢复分支 | 随恢复推进 | 分支开销很小 |
| spilled locals | 保存跨挂起点变量 | 到协程完成 | 可能延长对象存活 |
| `completion` | 串联上层调用 | 到完成传播结束 | 形成对象链 |

```kotlin
suspend fun example(repo: Repo): String {
    val token = repo.token()  // token 跨越下一个挂起点，需要保存
    val body = repo.body(token)
    return body.trim()
}
```

### 1.4 挂起为什么不阻塞线程

挂起函数必须把等待交给真正的异步设施，例如 OkHttp callback、`Handler.postDelayed`、NIO 或定时器。
注册回调后，它把继续执行所需的 Continuation 保存到回调对象里，然后返回挂起标记。
原线程栈退出后可以执行其他任务。
外部事件到达时，回调恢复 Continuation，调度器再安排剩余代码。
线程没有“停在那里等结果”，所以称为非阻塞等待。
但 `runBlocking` 明确会阻塞调用线程，它用于测试、CLI `main` 或阻塞世界边界，不应放进 Android 主线程。

```text
错误：suspend + blocking I/O
Main ---- suspend fun ---> blockingRead() =====占住 Main=====>> 返回

正确：挂起 + async callback
Main ---- register callback ----> return COROUTINE_SUSPENDED
Main ---- 可处理输入/绘制 ----->
I/O  ---- callback result ------> resume continuation -> Main queue
Main ---- 执行挂起点之后代码 -->
```

| 写法 | 等待时占线程 | 取消能否传到底层 | Android 评价 |
| --- | --- | --- | --- |
| `Thread.sleep` | 是 | 通常靠 interrupt | 主线程禁用 |
| `delay` | 否 | 是 | 协程内延时首选 |
| `Call.execute()` | 是 | 可手工 `cancel` | 放 IO 或不用 |
| Retrofit `suspend` | 否，基于 enqueue | 是 | 网络请求首选 |
| `runBlocking` | 是 | 作用域内可取消 | 生产 UI 禁用 |

```kotlin
suspend fun awaitSignal(register: ((String) -> Unit) -> Cancellable): String =
    suspendCancellableCoroutine { continuation ->
        val handle = register { value ->
            continuation.resume(value)
        }
        continuation.invokeOnCancellation {
            handle.cancel()
        }
    }
```

### 1.5 Continuation 的恢复链

**[补充]** `Continuation<T>` 的核心只有 `context` 与 `resumeWith(Result<T>)`。
恢复结果必须只提交一次；重复 `resume`、成功后再失败等都属于协议错误。
`SafeContinuation` 解决“回调可能同步触发”与“先恢复后判断挂起”的竞态。
`BaseContinuationImpl.resumeWith` 会尽量循环推进父 Continuation，减少递归恢复造成的 JVM 栈增长。
若 Continuation 被 `ContinuationInterceptor` 拦截，恢复会先进入 `DispatchedContinuation`，再由 dispatcher 决定直接执行或入队。

```text
外部回调
   |
resumeWith(Result)
   v
DispatchedContinuation
   | isDispatchNeeded?
   +-- yes --> dispatcher.dispatch(Runnable) --> invokeSuspend
   |
   +-- no  -------------------------------> invokeSuspend
                                                  |
                                           完成上一层 continuation
```

| API | 适用场景 | 取消感知 | 常见错误 |
| --- | --- | --- | --- |
| `suspendCoroutine` | 不可取消回调桥接 | 否 | 页面销毁后回调仍持有对象 |
| `suspendCancellableCoroutine` | 可取消回调桥接 | 是 | 忘记注销 listener/cancel call |
| `resume` | 成功恢复 | 由调用方保证 | 重复恢复 |
| `resumeWithException` | 失败恢复 | 由调用方保证 | 终止后再次回调 |

```kotlin
suspend fun LocationSource.awaitOnce(): Location =
    suspendCancellableCoroutine { cont ->
        val listener = object : Listener {
            override fun onLocation(value: Location) {
                remove(this)
                if (cont.isActive) cont.resume(value)
            }
            override fun onError(error: Throwable) {
                remove(this)
                if (cont.isActive) cont.resumeWithException(error)
            }
        }
        add(listener)
        cont.invokeOnCancellation { remove(listener) }
    }
```

## 二、CoroutineContext、调度器与构建器

### 2.1 CoroutineContext 是带 Key 的不可变集合

`CoroutineContext` 不是 Android `Context`，而是协程执行环境的一组元素。
常见元素包括 `Job`、`CoroutineDispatcher`、`CoroutineName`、`CoroutineExceptionHandler`。
每类元素用唯一 `Key` 查询。
`contextA + contextB` 组合上下文；相同 Key 时右侧覆盖左侧。
`CoroutineDispatcher` 同时是 `ContinuationInterceptor`，因此可以拦截恢复并安排执行线程。
子协程通常继承父作用域 context，但协程构建器会创建自己的子 `Job`。

```text
CoroutineScope
└── coroutineContext
    ├── Job ---------------------- 生命周期/父子关系
    ├── CoroutineDispatcher ------ ContinuationInterceptor/调度
    ├── CoroutineName ------------ 调试标识
    └── CoroutineExceptionHandler  根协程未捕获异常末端处理

parentContext + Dispatchers.IO + CoroutineName("sync")
       同 Key 右侧覆盖；不同 Key 组合
```

| Context 元素 | Key 唯一性 | 主要职责 | 是否通常继承 |
| --- | --- | --- | --- |
| `Job` | 是 | 生命周期、取消、父子树 | 父子关联但创建新子 Job |
| `CoroutineDispatcher` | 是 | 分派 Continuation | 是，可覆盖 |
| `CoroutineName` | 是 | 日志与调试 | 是，可覆盖 |
| `CoroutineExceptionHandler` | 是 | 根协程最终兜底 | 是，但仅特定位置生效 |

```kotlin
val handler = CoroutineExceptionHandler { ctx, error ->
    logger.error("${ctx[CoroutineName]} failed", error)
}
val scope = CoroutineScope(
    SupervisorJob() + Dispatchers.Main.immediate + CoroutineName("Screen") + handler
)
```

### 2.2 Dispatcher 的选择与底层

`Dispatchers.Main` 在 Android 由主线程 `Looper`/`Handler` 实现，用于 UI 操作。
`Dispatchers.Main.immediate` 在已经位于主线程且允许立即执行时跳过一次派发，可减少消息队列跳转；它可能改变重入时序，不能机械替换。
`Dispatchers.Default` 面向 CPU 密集任务，基于共享调度器，默认并行度与 CPU 资源相关。
`Dispatchers.IO` 面向阻塞 I/O，具备弹性扩容语义，并与 Default 共享底层线程资源；它不是“每个任务一个线程”。
`Dispatchers.Unconfined` 在首次挂起前运行于调用线程，恢复线程取决于挂起函数，不适合普通 Android 业务。
**[补充]** `limitedParallelism(n)` 是限制并发槽位的 dispatcher view，适合数据库写入、硬件设备等需要受控并发的资源。
不要频繁创建 `newSingleThreadContext`；它拥有需关闭的线程资源。

```text
                   +---------------- Main Looper
Continuation ----->| Dispatchers.Main
                   +---------------- shared scheduler ----- CPU worker
                   | Dispatchers.Default
                   +---------------- shared scheduler ----- blocking worker
                   | Dispatchers.IO
                   +---------------- underlying dispatcher - limited slots
                     limitedParallelism(n)
```

| Dispatcher | 适合 | 不适合 | 关键坑 |
| --- | --- | --- | --- |
| `Main` | UI、轻量状态更新 | 阻塞 I/O、重计算 | 主线程卡顿/ANR |
| `Main.immediate` | 已在主线程的即时更新 | 依赖固定异步边界的代码 | 重入与事件顺序变化 |
| `Default` | 排序、解析、图像计算 | 长时间阻塞调用 | 挤占 CPU worker |
| `IO` | 文件、阻塞 SDK、JDBC | 无限制并发外部请求 | 仍需业务限流 |
| `Unconfined` | 特殊底层设施、测试理解 | UI 业务 | 恢复线程不可预测 |
| `limitedParallelism` | 限制某类资源并发 | 当作独立线程池 | 它是 view，不一定专属线程 |

```kotlin
class DispatchersProvider(
    val main: CoroutineDispatcher = Dispatchers.Main,
    val io: CoroutineDispatcher = Dispatchers.IO,
    val cpu: CoroutineDispatcher = Dispatchers.Default,
    val databaseWrite: CoroutineDispatcher = Dispatchers.IO.limitedParallelism(1),
)

suspend fun parseAndStore(raw: ByteArray, d: DispatchersProvider) {
    val model = withContext(d.cpu) { decode(raw) }
    withContext(d.databaseWrite) { dao.upsert(model) }
}
```

### 2.3 `launch`、`async`、`coroutineScope`、`runBlocking`

`launch` 返回 `Job`，表达“只关心完成/失败，不返回业务值”。
`async` 返回 `Deferred<T>`，表达“并发计算一个值”，通过 `await()` 获取结果。
`async` 不是普通挂起函数的默认包装；顺序切线程应优先 `withContext`。
`coroutineScope` 创建子作用域并挂起等待全部子任务，不阻塞线程。
`supervisorScope` 同样等待子任务，但普通子任务失败不自动取消兄弟。
`runBlocking` 建桥到阻塞调用方，会占住当前线程直到内部完成。
`GlobalScope` 脱离业务生命周期，除真正进程级任务外应避免。

```text
普通函数
  |
  +-- runBlocking -------- 阻塞调用线程直到作用域完成

已有协程作用域
  |
  +-- launch ------------ Job，无业务返回值
  +-- async ------------- Deferred<T>，await 取值
  +-- withContext ------- 同一顺序任务切上下文并返回值
  +-- coroutineScope ---- 建立结构化子树并挂起等待
```

| API | 返回 | 当前线程 | 异常观察方式 | 典型用途 |
| --- | --- | --- | --- | --- |
| `launch` | `Job` | 不阻塞 | 传播到父；根可由 handler 处理 | UI 事件、并发副作用 |
| `async` | `Deferred<T>` | 不阻塞 | 传播到父；`await` 重新抛出 | 真正并行求值 |
| `withContext` | `T` | 挂起而非阻塞 | 直接抛给调用者 | 顺序切线程 |
| `coroutineScope` | `T` | 挂起而非阻塞 | 子失败使作用域失败 | 并行分解 |
| `runBlocking` | `T` | 阻塞 | 直接抛给调用者 | 测试/阻塞入口 |

```kotlin
suspend fun loadDashboard(): Dashboard = coroutineScope {
    val user = async { userRepository.load() }
    val feed = async { feedRepository.load() }
    Dashboard(user.await(), feed.await())
}

suspend fun saveSequentially(data: Data) = withContext(Dispatchers.IO) {
    database.save(data) // 不要为顺序任务再 async(...).await()
}
```

### 2.4 CoroutineStart 与执行时序

`DEFAULT` 安排执行，在真正开始前仍可被取消。
`LAZY` 到 `start`、`join` 或 `await` 时才启动；若遗漏触发，可能使父作用域一直等待未启动子任务。
`ATOMIC` 保证启动前不可取消，但进入首个可取消点后仍可取消；它不是整个协程原子执行。
`UNDISPATCHED` 立即在当前调用栈执行到首个挂起点，之后按 dispatcher 恢复。
资深面试应强调 `UNDISPATCHED` 可能带来重入、栈深与异常时序变化。

```text
DEFAULT:      create -> dispatch -> start -> suspend -> resume
LAZY:         create ----------- start/await -> dispatch -> ...
ATOMIC:       create -> [不可在启动前取消] -> first cancellable point
UNDISPATCHED: create -> 当前栈直接执行 -> first suspend -> dispatcher
```

| 模式 | 何时运行首段 | 启动前取消 | 适用场景 |
| --- | --- | --- | --- |
| `DEFAULT` | 调度后 | 可取消 | 默认选择 |
| `LAZY` | 显式触发 | 未触发时不运行 | 条件计算，谨防遗忘 |
| `ATOMIC` | 调度后 | 首段不可取消 | 极少数必须进入的初始化 |
| `UNDISPATCHED` | 当前调用栈 | 首挂起点前直接运行 | 消除一次调度，谨慎使用 |

```kotlin
val deferred = scope.async(start = CoroutineStart.LAZY) {
    expensiveLoad()
}
if (needResult) {
    deferred.start()
    render(deferred.await())
} else {
    deferred.cancel() // 不需要时必须收口
}
```

## 三、结构化并发、取消与异常

### 3.1 Job 父子树是结构化并发的骨架

结构化并发要求任务存在明确父作用域，父在子任务全部完成前不会完成。
父取消会递归取消全部子 Job。
普通 `Job` 下，子任务抛出非 `CancellationException` 会使父失败，进而取消兄弟。
子任务主动以 `CancellationException` 结束，只表示正常取消，不会把父当失败取消。
不要通过 `CoroutineScope(Job())` 临时创建一个与调用方无关的作用域，这会切断父子关系。
如果 API 需要并行分解，应使用 `coroutineScope`，让调用者拥有取消权并等待完整结果。

```text
ScreenScope Job
├── child A: load profile
├── child B: load feed  ---- throws IOException
│                              |
│                              v
└── child C: load ads  <--- parent cancelling ---> cancelled

规则：子异常向上使普通父失败；父取消向下传播到所有子。
```

| 事件 | 普通 `Job` | `SupervisorJob` | 说明 |
| --- | --- | --- | --- |
| 父被取消 | 全部子取消 | 全部子取消 | 向下传播一致 |
| 子普通失败 | 父失败，兄弟取消 | 不自动影响父/兄弟 | 监督只隔离子失败 |
| 子正常完成 | 父等待其他子 | 父等待其他子 | 结构化等待 |
| 作用域 block 失败 | 全部子取消 | `supervisorScope` 也取消全部子 | block 自身失败不是子失败 |

```kotlin
suspend fun refreshAll() = coroutineScope {
    launch { refreshProfile() }
    launch { refreshFeed() }
    // 任一失败会取消另一项，调用者收到失败。
}
```

### 3.2 `Job` 与 `SupervisorJob` 的选择

任务必须“同生共死”时用普通 `Job`/`coroutineScope`，例如一份页面模型需要两个接口都成功。
兄弟任务允许独立失败时用 `SupervisorJob`/`supervisorScope`，例如页面多个独立卡片。
监督不是忽略异常；每个 `launch` 子任务仍需在自身边界处理异常或由根 handler 记录。
`async` 的异常保存在 `Deferred` 供 `await` 抛出，但它的失败仍会按父子规则立即影响普通父作用域。
因此“只要不 await，async 就不会传播异常”是错误说法。
在 `supervisorScope` 中，`async` 失败不会取消兄弟，但调用者必须 `await` 或显式处理，否则业务失败会悄悄丢失。

```text
coroutineScope                  supervisorScope
      Parent Job                  SupervisorJob
       /     \                      /       \
      A       B                    A         B
      X  -> cancel B               X       continues
      |                             |
fail whole scope               A 自己处理/await 观察
```

| 需求 | 推荐 | 原因 | 反例 |
| --- | --- | --- | --- |
| 聚合完整页面，缺一不可 | `coroutineScope` | fail-fast | 用 supervisor 得到半成品 |
| 多卡片互不依赖 | `supervisorScope` | 隔离局部失败 | 普通 Job 导致整页空白 |
| ViewModel 顶层任务 | `viewModelScope` | 已含监督语义与生命周期 | `GlobalScope` |
| 单个顺序任务 | 普通 suspend 调用 | 异常自然传播 | `async().await()` |

```kotlin
suspend fun loadCards(): List<CardState> = supervisorScope {
    val tasks = cardLoaders.map { loader ->
        async {
            try {
                CardState.Content(loader.load())
            } catch (ce: CancellationException) {
                throw ce
            } catch (error: Throwable) {
                CardState.Error(error)
            }
        }
    }
    tasks.awaitAll()
}
```

### 3.3 取消是协作式的

调用 `cancel()` 只是把 Job 状态改为 cancelling，并通知子任务/取消处理器。
`delay`、`yield`、`withContext`、Channel、Flow 等可取消挂起点会检查 Job 并抛 `CancellationException`。
纯 CPU 循环没有挂起点时，不会自动停止。
CPU 循环应周期性检查 `ensureActive()`，或在适当位置 `yield()`。
`isActive` 适合决定循环条件；`ensureActive` 能立即抛取消异常并进入 `finally`。
不要 `catch (Exception)` 后吞掉 `CancellationException`，否则任务可能在页面销毁后继续运行。
`finally` 中普通挂起调用会因 Job 已取消而立即失败；仅必要且短小的清理用 `withContext(NonCancellable)`。

```text
cancel()
   |
Job: Active -> Cancelling
   |
   +--> 可取消挂起点抛 CancellationException
   +--> invokeOnCompletion / finally
   +--> 子 Job 递归取消

CPU while(true) 若无检查 ----------------------> 继续占用 CPU
CPU while(isActive) / ensureActive() ----------> 响应取消
```

| 手段 | 是否让出线程 | 取消时行为 | 适用 |
| --- | --- | --- | --- |
| `isActive` | 否 | 返回 false | 循环条件 |
| `ensureActive()` | 否 | 抛 `CancellationException` | 计算分段检查 |
| `yield()` | 是，允许其他任务运行 | 抛取消异常 | 公平性与取消点 |
| `delay()` | 是 | 抛取消异常 | 定时等待 |
| `NonCancellable` | 视内部操作 | 暂时屏蔽取消 | 必须完成的短清理 |

```kotlin
suspend fun hashLargeFile(bytes: ByteArray): Hash {
    val digest = newDigest()
    for (offset in bytes.indices step CHUNK_SIZE) {
        currentCoroutineContext().ensureActive()
        digest.update(bytes, offset, minOf(CHUNK_SIZE, bytes.size - offset))
    }
    return digest.finish()
}

suspend fun cleanup(resource: Resource) {
    try {
        resource.useSuspend()
    } finally {
        withContext(NonCancellable) {
            withTimeout(1_000) { resource.flushAndClose() }
        }
    }
}
```

### 3.4 异常传播与 CoroutineExceptionHandler

`suspend` 函数应该像普通函数一样抛异常，由业务边界用 `try/catch` 处理。
`CoroutineExceptionHandler` 是“最后一道未捕获异常处理器”，不是恢复机制。
它通常只对根 `launch` 或监督作用域下直接子 `launch` 的未捕获异常生效。
普通子协程把异常委托给父处理，子 context 上单独安装 handler 往往不会按直觉执行。
`async` 把异常暴露给 `await()`；不要期待 handler 替代 `await`。
`CancellationException` 用于控制流，通常不记录为错误，也不应转换成业务失败。
多个子任务同时失败时，通常首个异常为主异常，后续异常作为 suppressed 异常附加。

```text
launch(root) -- uncaught --> CoroutineExceptionHandler --> 日志/崩溃策略
launch(child) -- failure --> parent Job --> 取消兄弟 --> 根处理
async -------- failure --> Deferred + parent propagation
await() -----------------> 在等待点重新抛出
CancellationException ---> 正常取消信号，默认忽略
```

| 场景 | 处理位置 | handler 是否兜底 | 推荐策略 |
| --- | --- | --- | --- |
| suspend 仓库调用失败 | 调用方 `try/catch` | 否 | 映射领域错误 |
| 根 `launch` 未捕获失败 | `CoroutineExceptionHandler` | 是 | 记录不可恢复错误 |
| 普通子 `launch` 失败 | 父作用域 | 最终根处理 | 根据结构化关系失败 |
| `async` 失败 | `await` | 通常否 | 必须消费结果 |
| 取消 | `finally` | 否 | 清理后继续抛出 |

```kotlin
viewModelScope.launch {
    try {
        repository.refresh()
    } catch (ce: CancellationException) {
        throw ce
    } catch (e: IOException) {
        _state.value = UiState.Error(retryable = true, cause = e)
    }
}
```

### 3.5 超时不是线程中断保证

`withTimeout` 到期通过取消协程并抛 `TimeoutCancellationException` 实现。
`withTimeoutOrNull` 将自身超时转成 `null`，但嵌套超时需要注意哪一层触发。
超时依旧是协作式的；底层阻塞 API 若不响应 interrupt/cancel，线程可能继续被占用。
桥接 callback API 时必须在 `invokeOnCancellation` 里调用底层取消方法。
超时附近存在资源获取竞态：资源可能在 block 返回前取得，而调用方还未接住结果便超时。
需要在同一 `try/finally` 中管理资源所有权，或使用可取消 Continuation 的资源取消回调。

```text
withTimeout(1000)
   |
   +-- 正常完成 <1000ms --> value
   +-- 到时 --> Job.cancel(TimeoutCancellationException)
                     |
                     +-- 挂起 API 响应取消 --> 释放底层 Call
                     +-- 阻塞 API 不响应 ----> 线程仍卡住
```

| API | 超时时结果 | 适合 | 注意 |
| --- | --- | --- | --- |
| `withTimeout` | 抛异常 | 超时就是失败 | 属于取消异常 |
| `withTimeoutOrNull` | `null` | 缺省/可选结果 | 与真实 null 区分 |
| OkHttp timeout | I/O 异常 | 网络链路超时 | 与协程总预算组合 |
| `Future.cancel(true)` | 尝试 interrupt | 可中断阻塞任务 | 不保证任务停止 |

```kotlin
suspend fun fetchWithinBudget(): Result<Data> = runCatching {
    withTimeout(2_000) { repository.fetch() }
}.recoverCatching { error ->
    if (error is CancellationException) throw error
    throw DataLoadException(error)
}
```

## 四、Flow：冷流、热流、背压与生命周期

### 4.1 冷 Flow 的执行模型

`flow {}` 默认是冷流：创建 Flow 不执行上游，每个 collector 都独立执行一次上游。
`collect` 是挂起函数，数据通常以顺序调用方式从 `emit` 传到下游。
Flow 的 context preservation 要求普通 `flow` 在收集上下文中发射，不允许随意在内部 `launch` 后跨上下文 `emit`。
Flow 的 exception transparency 要求上游异常透明传给下游，不能在 `emit` 失败后继续发射。
冷流适合数据库查询、按需网络轮询和可重复计算。
热流独立于 collector 存在，订阅者只观察共享实例当前及未来的数据。

```text
collector A --collect--> [flow builder 独立实例] --> map --> filter --> A
collector B --collect--> [flow builder 独立实例] --> map --> filter --> B

冷流：collector 驱动上游，每次 collect 重跑。
热流：producer 独立存在，多个 collector 共享同一时间线。
```

| 类型 | 冷/热 | 是否有初值 | 是否重放 | 是否自然完成 |
| --- | --- | --- | --- | --- |
| `flow {}` | 冷 | 无 | 每次重跑 | 是 |
| `channelFlow` | 冷 | 无 | 每次重跑 | 是 |
| `StateFlow` | 热 | 必须有 | 最新 1 个 | 通常不完成 |
| `SharedFlow` | 热 | 可选语义 | `replay` 可配 | 通常不完成 |
| `LiveData` | 热式观察容器 | 可无 | 最新值 | 无完成语义 |

```kotlin
fun observeUser(id: Long): Flow<User> = flow {
    emit(cache.read(id))
    val remote = api.user(id)
    cache.write(remote)
    emit(remote)
}.distinctUntilChanged()
```

### 4.2 Flow 的背压是挂起传播

默认情况下，`emit` 与 `collect` 顺序协作：下游没处理完，上游不能继续发射，这就是自然背压。
`buffer(capacity)` 在上游和下游之间插入 Channel，使两段可并行推进，容量决定可领先数量。
`conflate()` 只保留最新值，适合 UI 进度/状态，不适合订单、日志等不可丢事件。
`collectLatest` 在新值到达时取消旧值的处理 block，适合搜索建议与最新页面渲染。
`sample`、`debounce` 是按时间策略减少值，不等同于通用背压。
**[补充]** 与 RxJava `Flowable.request(n)` 的显式需求协议不同，Kotlin Flow 主要靠挂起与有界 Channel 协调速度。

```text
无 buffer： producer --emit--> consumer work --return--> next emit
有 buffer： producer --> [bounded Channel] --> consumer
conflate：  producer --> [latest only] -----> consumer
latest：    value2 到达 --cancel work(value1)--> start work(value2)
```

| 操作 | 是否缓存 | 是否丢值 | 是否取消旧处理 | 典型场景 |
| --- | --- | --- | --- | --- |
| 默认 | 0 个跨边界缓冲 | 否 | 否 | 必须逐项处理 |
| `buffer(n)` | 最多约 n | 否，满时挂起 | 否 | 平衡生产消费 |
| `conflate()` | 最新值 | 是 | 否 | 状态/进度 |
| `collectLatest` | 非核心语义 | 中止旧处理 | 是 | 搜索、渲染 |
| `debounce` | 定时暂存 | 是 | 取消定时等待 | 文本输入 |

```kotlin
queryFlow
    .debounce(300)
    .map(String::trim)
    .filter(String::isNotEmpty)
    .distinctUntilChanged()
    .flatMapLatest(repository::search)
    .collectLatest { result -> render(result) }
```

### 4.3 `flowOn` 的线程切换本质

`flowOn(context)` 只影响它上游的执行 context，不改变下游 collector 的 context。
当 dispatcher 真正变化时，`flowOn` 通常把流拆成两个协程，中间通过 Channel 传递元素。
这与 RxJava 的 `subscribeOn`/`observeOn` 不能仅按名称一一对应。
连续可融合的 `flowOn`、`buffer`、`channelFlow` 可能合并通道，不能把每个操作想象成固定新线程。
不要在 `flow {}` 内部用 `withContext` 改 context 后 `emit`，这会违反 Flow invariant。
若生产者需要并发发送，使用 `channelFlow` 的 `send`。
取消发生在 `flowOn` 边界时，已经在通道中的元素可能不会送达下游，因此业务不能假设逐项 exactly-once。

```text
flow { emit(load()) } -- map -- flowOn(IO) -- filter -- collect
|<--------- 上游运行在 IO ---------->|           | Main |
                         Channel boundary

RxJava：subscribeOn 影响订阅上游；observeOn 影响后续下游。
Flow：flowOn 明确只把自己上方的 operator 搬到指定 context。
```

| 目标 | Flow 写法 | RxJava 类比 | 注意 |
| --- | --- | --- | --- |
| 上游 I/O | `.flowOn(IO)` | `subscribeOn(io)` 的部分效果 | 只影响上游 |
| 下游 UI | 在 Main scope `collect` | `observeOn(main)` | collector context 决定 |
| 并发上游 | `channelFlow` | 多源 merge/flatMap | 用 `send` 非 `emit` |
| 分离生产消费 | `buffer` | observeOn 内部队列 | 容量与丢弃策略 |

```kotlin
fun reports(): Flow<Report> = dao.observeRows()
    .map { rows -> heavyTransform(rows) }
    .flowOn(Dispatchers.Default)

lifecycleScope.launch {
    reports().collect { report ->
        binding.render(report) // collector 位于 Main
    }
}
```

### 4.4 `catch`、`retry`、`onCompletion` 的边界

`catch` 只捕获它上游的异常，不捕获下游 collector block 抛出的异常。
`catch` 不应吞掉 `CancellationException`；Flow 操作符遵循异常透明性，通常会自动让取消穿透。
`retryWhen` 只重启上游，需要加入次数、错误类型和退避，避免无限重试风暴。
`onCompletion` 同时观察正常、失败和取消完成，`cause == null` 才代表正常完成。
`emit` 一个 Loading 状态可用 `onStart`，但注意 `onStart` 在 SharedFlow 上游时可能错过订阅期间事件。
业务错误建模成值还是异常要统一：可恢复状态可用 sealed 类型，基础设施故障保持异常更利于取消传播。

```text
upstream -> retryWhen -> catch -> onCompletion -> collector
   X          重启         转值/再抛      观察          下游异常
                                                  X 不会被上游 catch 捕获
```

| 操作符 | 覆盖范围 | 能否发射替代值 | 主要风险 |
| --- | --- | --- | --- |
| `catch` | 仅上游 | 能 | 吞取消、吞编程错误 |
| `retryWhen` | 重启上游 | 可决定重试 | 无限重试/重复副作用 |
| `onCompletion` | 正常/异常/取消 | 正常结束可发射 | 把观察误当恢复 |
| `onStart` | 上游启动前 | 能 | 热流订阅窗口问题 |

```kotlin
fun resilientFeed(): Flow<UiState> = repository.feed()
    .map<List<Item>, UiState>(UiState::Content)
    .retryWhen { cause, attempt ->
        val retry = cause is IOException && attempt < 3
        if (retry) delay(200L shl attempt.toInt())
        retry
    }
    .catch { cause ->
        if (cause is CancellationException) throw cause
        emit(UiState.Error(cause))
    }
    .onStart { emit(UiState.Loading) }
```

### 4.5 StateFlow、SharedFlow 与 LiveData

`StateFlow` 始终有当前 `value`，新订阅者立即收到最新值，按 `Any.equals` 合并相等更新。
`MutableStateFlow.update` 用 CAS 风格原子更新，适合并发修改；直接 `_state.value = _state.value.copy(...)` 可能丢更新。
不要原地修改 StateFlow 中的可变对象再赋回同一引用，否则 equality conflation 可能不发射。
`SharedFlow` 是通用热广播；`replay` 控制新订阅者回放数量，`extraBufferCapacity` 控制慢订阅者缓冲。
无订阅者时，SharedFlow 只保留 replay，额外缓冲和溢出策略不会像“有慢订阅者”那样工作。
`StateFlow`/`SharedFlow` 不表达完成与失败，需要把终态显式编码进值。
LiveData 自动只通知 active LifecycleOwner；Flow 本身完全不知道 Android 生命周期。

```text
MutableStateFlow -- current value --> collector A
       |             replay latest -> collector B joins
       +-- equals(old,new) == true -> suppressed

MutableSharedFlow -- replay cache + buffer --> A/B/C
       producer 独立于任一 collector 生命周期
```

| 特性 | `StateFlow` | `SharedFlow` | `LiveData` |
| --- | --- | --- | --- |
| 初始值 | 必须 | 不必须 | 不必须 |
| 新订阅回放 | 最新 1 | `replay` 个 | 最新值 |
| 相等值抑制 | 是，基于 `equals` | 默认否 | 实现语义不同 |
| 生命周期感知 | 否 | 否 | 是 |
| 完成/失败信号 | 无 | 无 | 无 |
| 多平台/非 Android | 是 | 是 | 否 |
| 典型用途 | UI state | 广播事件/共享数据 | 传统 UI observable |

```kotlin
data class ScreenState(val loading: Boolean = false, val items: List<Item> = emptyList())

private val _state = MutableStateFlow(ScreenState())
val state: StateFlow<ScreenState> = _state.asStateFlow()

fun add(item: Item) {
    _state.update { old -> old.copy(items = old.items + item) }
}

private val _events = MutableSharedFlow<UiEvent>(extraBufferCapacity = 1)
val events: SharedFlow<UiEvent> = _events.asSharedFlow()
```

### 4.6 `shareIn` 与 `stateIn` 的启动策略

`shareIn` 把冷上游共享为 `SharedFlow`，避免多个 collector 重复请求。
`stateIn` 还提供当前值语义，适合持久 UI 状态。
`SharingStarted.Eagerly` 创建后立即启动，即使无订阅者也持续上游。
`Lazily` 首个订阅者到来才启动，启动后不会因订阅者归零自动停止。
`WhileSubscribed(stopTimeoutMillis, replayExpirationMillis)` 可在无人订阅后停止并按策略清理 replay。
Android 常用 `WhileSubscribed(5_000)` 吸收旋转等短暂重订阅，但超时时间是产品/资源权衡，不是固定答案。
共享作用域决定上游寿命；选错成进程级作用域可能造成长期网络、数据库观察或对象保留。

```text
cold upstream -- stateIn(viewModelScope, WhileSubscribed) --> StateFlow
                         |
subscriber count: 0 -- stop timeout --> upstream cancel
subscriber count: 1 -----------------> upstream start/resume
```

| 策略 | 首次启动 | 订阅归零 | 使用建议 |
| --- | --- | --- | --- |
| `Eagerly` | 立即 | 不停止 | 真正长期缓存 |
| `Lazily` | 首订阅时 | 不停止 | 启动可延迟但寿命跟 scope |
| `WhileSubscribed` | 有订阅时 | 延迟后停止 | UI 状态常用 |
| 手工 `MutableStateFlow` | 写入驱动 | 不适用 | ViewModel reducer |

```kotlin
val uiState: StateFlow<UiState> = repository.items()
    .map<Items, UiState>(UiState::Content)
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(stopTimeoutMillis = 5_000),
        initialValue = UiState.Loading,
    )
```

### 4.7 callbackFlow：把多次回调变成 Flow

单次回调转换为单值通常用 `suspendCancellableCoroutine`。
多次回调、监听器或推送源适合 `callbackFlow`。
`callbackFlow` 内部提供线程安全的 `ProducerScope`，回调可调用 `trySend`。
`awaitClose` 保持流存活并在 collector 取消或 channel 关闭时注销回调。
忘记 `awaitClose` 或忘记移除 listener 会造成泄漏。
`trySend` 失败可能意味着 channel 已关闭或缓冲满，必须按业务决定忽略、记录或降采样。
多个 callback 线程同时发送是允许的，但底层监听器自身仍需遵守其线程契约。

```text
SDK callback thread(s)
      | onValue
      v
 callbackFlow ProducerScope -- trySend --> Channel --> collector
      ^                                         |
      | unregister(listener) <--- awaitClose ---+ cancel
```

| 桥接 API | 值数量 | 取消清理 | 推荐原语 |
| --- | --- | --- | --- |
| 单次成功/失败 | 0/1 | cancel handle | `suspendCancellableCoroutine` |
| 持续 listener | 多次 | remove listener | `callbackFlow` |
| 已有 `ReceiveChannel` | 多次 | cancel channel | `receiveAsFlow` |
| 阻塞迭代器 | 多次 | close resource | `flow` + IO context |

```kotlin
fun ConnectivityManager.networks(): Flow<Boolean> = callbackFlow {
    val callback = object : NetworkCallback() {
        override fun onAvailable(network: Network) { trySend(true) }
        override fun onLost(network: Network) { trySend(false) }
    }
    registerDefaultNetworkCallback(callback)
    awaitClose { unregisterNetworkCallback(callback) }
}.distinctUntilChanged()
```

## 五、Channel、select 与共享可变状态

### 5.1 Channel 是协程间通信原语

Channel 类似支持挂起的队列：`send` 在不能立即写入时挂起，`receive` 在没有值时挂起。
`RENDEZVOUS` 容量为 0，每次发送必须与接收者会合。
`BUFFERED` 使用默认或指定容量，缓冲满时按溢出策略处理。
`CONFLATED` 只保留最新值，不能与需要完整事件历史的业务混用。
`UNLIMITED` 不让发送者因容量挂起，可能把流量问题转化为 OOM。
Channel 通常用于一对一或任务队列；广播状态优先 StateFlow/SharedFlow。

```text
Producer P1 ----send----+
                        v
Producer P2 ----send--> [ Channel capacity N ] ----receive----> Consumer
                        ^
Producer P3 ----send----+

RENDEZVOUS(N=0)：send 与 receive 直接握手
BUFFERED(N>0)：允许有限速差
```

| 容量 | 发送行为 | 数据完整性 | 风险 |
| --- | --- | --- | --- |
| `RENDEZVOUS` | 等接收者 | 不丢 | 强耦合吞吐 |
| `BUFFERED` | 满后挂起 | 默认不丢 | 容量需评估 |
| `CONFLATED` | 覆盖旧值 | 丢中间值 | 不适合事件 |
| `UNLIMITED` | 几乎不挂起 | 不主动丢 | 内存无界 |

```kotlin
suspend fun fanOut(ids: ReceiveChannel<Long>, workers: Int) = coroutineScope {
    repeat(workers) {
        launch(Dispatchers.IO) {
            for (id in ids) process(id)
        }
    }
}
```

### 5.2 close、cancel 与消费结束

`close()` 表示不再接受新发送，已缓冲元素仍可被消费。
`cancel()` 表示放弃通道并取消等待操作，通常丢弃剩余元素。
发送端负责 close 是常见所有权约定；接收端不应随意关闭自己不拥有的生产通道。
`for (value in channel)` 会消费到正常关闭；异常关闭会在接收方暴露原因。
`produce` 创建的 producer coroutine 完成时会关闭其 Channel，Channel 被取消也会取消 producer。
生产者和消费者必须位于受控 scope，避免通道仍存活但宿主已销毁。

```text
open channel -- close(cause=null) --> closed for send --> drain buffer --> receive closed
open channel -- close(error) -----> drain/receive error according API
open channel -- cancel -----------> discard/abort waiting operations
```

| 操作 | 新 send | 已缓冲值 | 等待者 | 语义 |
| --- | --- | --- | --- | --- |
| `close()` | 失败 | 可继续取 | 最终正常结束 | 生产完成 |
| `close(cause)` | 失败 | 依 API 消费后见错 | 收到错误 | 生产失败 |
| `cancel()` | 失败 | 放弃 | 取消 | 消费方不再需要 |
| `receiveCatching()` | 不适用 | 安全读取 | 返回 `ChannelResult` | 避免关闭异常控制流 |

```kotlin
suspend fun consume(channel: ReceiveChannel<Event>) {
    while (true) {
        val result = channel.receiveCatching()
        val event = result.getOrNull() ?: break
        handle(event)
    }
}
```

### 5.3 `select` 与竞争结果

`select` 可以等待多个挂起条件，选择首先可用的分支。
常见场景是多个镜像数据源竞争、Channel 多路复用、结果与超时竞争。
没有赢得的工作不会凭空取消；若它们是 `Deferred`，调用方仍要显式取消或放进结构化作用域统一管理。
选择逻辑存在公平性与偏向细节，不应拿它实现依赖严格轮询公平的协议。
如果只是给单个操作加超时，优先 `withTimeout`，表达更直接。

```text
Deferred cache ----onAwait----+
Deferred network --onAwait----+--> select first ready --> result
Channel command ---onReceive--+
                              losers: 明确 cancel/继续管理
```

| 需求 | 推荐 | 原因 | 注意 |
| --- | --- | --- | --- |
| 单任务超时 | `withTimeout` | 语义直接 | 底层须响应取消 |
| 多源取首个成功 | `select` + 结构化管理 | 多路等待 | 失败策略需明确 |
| 合并多个 Flow | `merge/combine/zip` | 高层抽象 | 语义不同 |
| Channel 多路复用 | `select` | 原生 clause | 公平性要求 |

```kotlin
suspend fun fastest(a: Deferred<Data>, b: Deferred<Data>): Data = try {
    select {
        a.onAwait { it }
        b.onAwait { it }
    }
} finally {
    a.cancel()
    b.cancel()
}
```

### 5.4 Mutex、线程限制与 actor 思维

协程运行在线程上，共享可变状态仍有数据竞争。
`Mutex.lock` 是挂起而不是阻塞线程，但 `Mutex` 默认不可重入；同一协程重复获取也会挂起。
`withLock` 应保护小而明确的状态修改，不要在锁内执行未知耗时网络调用。
原子计数优先 Atomic；必须维护多字段不变量时用 Mutex。
线程限制可把所有状态操作派发到 `limitedParallelism(1)`，但频繁细粒度切换成本高。
actor 思维是“状态只归一个消费者协程，其他方发消息”，它把共享内存转换为消息传递；不必依赖已标记 delicate/obsolete 的 actor builder，也可用 Channel 自行实现。

```text
共享内存方案：coroutine A --+
                            +--> Mutex --> mutable state
             coroutine B --+

消息方案：A/B/C --> Channel<Message> --> single owner coroutine --> state
```

| 方案 | 优点 | 缺点 | 适合 |
| --- | --- | --- | --- |
| Atomic | 极低开销 | 难维护复合不变量 | 计数/引用 |
| `Mutex` | 直接、挂起友好 | 不可重入、锁范围风险 | 小型复合状态 |
| 单线程限制 | 思维简单 | context 切换成本 | 数据库/设备串行 |
| Channel owner | 清晰所有权 | 消息与生命周期设计成本 | 状态机/队列 |

```kotlin
class CounterActor(scope: CoroutineScope) {
    private sealed interface Message {
        data object Inc : Message
        data class Get(val reply: CompletableDeferred<Int>) : Message
    }
    private val inbox = Channel<Message>(Channel.BUFFERED)
    init {
        scope.launch {
            var value = 0
            for (message in inbox) when (message) {
                Message.Inc -> value++
                is Message.Get -> message.reply.complete(value)
            }
        }
    }
    suspend fun increment() = inbox.send(Message.Inc)
    suspend fun get(): Int = CompletableDeferred<Int>().also {
        inbox.send(Message.Get(it))
    }.await()
}
```

## 六、Android 生命周期、ViewModel、Retrofit 与 Room

### 6.1 `viewModelScope` 与 `lifecycleScope`

`viewModelScope` 随 `ViewModel.onCleared()` 取消，适合跨配置变更保留的数据加载和 UI state。
`lifecycleScope` 随对应 `Lifecycle` 销毁取消。
Fragment 访问 View 时应使用 `viewLifecycleOwner.lifecycleScope`，而不是 Fragment 自身 scope，否则 `onDestroyView` 后任务仍可能访问旧 View。
Scope 绑定生命周期只解决“最终取消”，不自动解决“不可见时停止收集”。
页面不可见时停止/重启 Flow 收集，应使用 `repeatOnLifecycle` 或特定场景的 `flowWithLifecycle`。
业务仓库的 suspend API 应 main-safe：调用方在 Main 调用不会阻塞主线程，底层自己管理需要的 dispatcher。

```text
Activity lifecycleScope -------------------------- onDestroy cancel
Fragment lifecycleScope -------------------------- Fragment destroy cancel
Fragment viewLifecycleOwner.lifecycleScope ------- onDestroyView cancel
ViewModel viewModelScope -------------------------- onCleared cancel

配置变更：Fragment View 销毁/重建；ViewModel 通常保留。
```

| Scope | 取消时机 | 适合 | 常见坑 |
| --- | --- | --- | --- |
| `viewModelScope` | `onCleared` | 数据加载、状态归约 | 捕获 View/Activity |
| Activity `lifecycleScope` | `onDestroy` | Activity UI 工作 | STOP 后仍运行 |
| Fragment `lifecycleScope` | Fragment destroy | 非 View 级工作 | 旧 View 已销毁 |
| `viewLifecycleOwner.lifecycleScope` | `onDestroyView` | Fragment View 更新 | 在 view 创建前访问 |

```kotlin
class DetailViewModel(
    private val repository: DetailRepository,
) : ViewModel() {
    private val _state = MutableStateFlow<UiState>(UiState.Loading)
    val state = _state.asStateFlow()

    fun refresh() = viewModelScope.launch {
        _state.value = try {
            UiState.Content(repository.load())
        } catch (ce: CancellationException) {
            throw ce
        } catch (error: Throwable) {
            UiState.Error(error)
        }
    }
}
```

### 6.2 Flow 为什么不是生命周期安全的

Flow 是通用并发抽象，不依赖 Android，因此不会自动知道 STARTED/STOPPED。
在 `lifecycleScope.launch { flow.collect {} }` 中，协程通常一直到 DESTROY 才取消；页面 STOPPED 后仍可能持续更新数据和耗资源。
`repeatOnLifecycle(STARTED)` 在进入目标状态时启动 block，离开时取消 block，再进入时重新启动。
收集多个 Flow 时，应在 repeat block 中分别 `launch`，否则第一个无限 Flow 会阻止执行到第二个 collect。
`flowWithLifecycle` 适合单条链，但它产生的热行为和 operator 顺序可能影响资源；多流优先 `repeatOnLifecycle`。
旧式 `launchWhenStarted` 可能只是挂起下游而不取消上游，无法保证资源停止，现代代码优先 repeat。

```text
Lifecycle: CREATED -> STARTED -> STOPPED -> STARTED -> DESTROYED
repeat block:          launch ----X        launch --------X
upstream Flow:         collect ---cancel   collect -------cancel

普通 lifecycleScope.launch：launch ----------------------X
```

| 方式 | STOP 时 | 再 START | 多 Flow | 推荐度 |
| --- | --- | --- | --- | --- |
| 直接 `lifecycleScope.launch` | 继续 | 不重启 | 可手工 | 低 |
| `launchWhenStarted` | 可能挂起 | 恢复 | 容易误用 | 避免新代码 |
| `flowWithLifecycle` | 取消上游收集 | 重启 | 单流方便 | 中高 |
| `repeatOnLifecycle` | 取消 block | 重建 block | 最清晰 | 高 |

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        launch {
            viewModel.state.collectLatest(binding::render)
        }
        launch {
            viewModel.events.collect(::handleEvent)
        }
    }
}
```

### 6.3 Retrofit 的 suspend 适配

现代 Retrofit 原生支持 `suspend` service 方法，不再需要早期实验版协程 CallAdapter。
返回 body 类型时，非 2xx 通常抛 `HttpException`；返回 `Response<T>` 时由调用方检查 `isSuccessful` 和空 body。
Retrofit 的 suspend 适配通常使用 OkHttp 异步 `enqueue`，因此无需外层再套 `withContext(Dispatchers.IO)` 才“异步”。
协程取消会尝试取消底层 `Call`，前提是走官方/正确适配链。
网络成功不等于业务成功；统一响应壳应在 data 层解析成领域结果，不要把所有业务码塞进 OkHttp interceptor。
原材料中“扩展 CallAdapter 支持协程”属于旧版本历史方案，应辨别版本。

```text
UI coroutine(Main)
    |
Retrofit suspend service
    |
OkHttp enqueue ---- network dispatcher ---- server
    | callback
Continuation resume/cancel <---- Call.cancel on coroutine cancellation
    |
UI coroutine resumed according to context
```

| Service 返回类型 | 非 2xx | body 为空 | 适用 |
| --- | --- | --- | --- |
| `suspend fun x(): Body` | 抛 `HttpException` | 可能转换异常 | 只关心成功 body |
| `suspend fun x(): Response<Body>` | 不自动抛 | 调用方检查 | 需要 header/code/errorBody |
| `Call<Body>` | callback 处理 | callback 处理 | 特殊手工控制 |
| Rx `Single<Body>` | onError | adapter 语义 | 既有 Rx 链 |

```kotlin
interface UserService {
    @GET("users/{id}")
    suspend fun user(@Path("id") id: Long): Response<UserDto>
}

class UserRepository(private val service: UserService) {
    suspend fun user(id: Long): User {
        val response = service.user(id)
        if (!response.isSuccessful) throw HttpException(response)
        return requireNotNull(response.body()).toDomain()
    }
}
```

### 6.4 Room、Flow 与事务边界

Room DAO 可返回冷 Flow，数据库表失效时重新查询并发射。
Flow 的重新收集通常会重新注册观察并执行查询；共享层应根据成本决定 `stateIn/shareIn`。
`suspend` DAO 已由 Room 管理查询执行器，不要机械包 `withContext(IO)`。
多个 DAO 写操作必须原子完成时使用 Room 的 transaction API，而不是靠单线程 dispatcher 假装事务。
`distinctUntilChanged` 是否必要取决于 Room 版本、查询与 DTO equality；昂贵映射可移到 Default。
数据库 Flow 只代表数据库变化，不负责网络刷新；常见单一事实源模式是网络写库，UI 只观察库。

```text
Network suspend --> DTO -> transaction write Room
                                  |
                                  v invalidation
UI collect <-- map domain <-- Room Flow query

Room = single source of truth；刷新副作用与观察数据流分离。
```

| 操作 | Room 已管理线程 | 仍需关注 | 建议 |
| --- | --- | --- | --- |
| `suspend` DAO query | 是 | 事务与取消 | 直接调用 |
| DAO `Flow<T>` | 是 | 多 collector 重查 | 必要时共享 |
| CPU-heavy mapping | 否 | 主线程计算 | `flowOn(Default)` |
| 多表一致写 | 不仅是线程问题 | 原子性 | `withTransaction` |

```kotlin
class FeedRepository(
    private val db: AppDatabase,
    private val api: FeedApi,
) {
    fun feed(): Flow<List<FeedItem>> = db.feedDao().observeAll()
        .map { rows -> rows.map(FeedRow::toDomain) }
        .flowOn(Dispatchers.Default)

    suspend fun refresh() {
        val remote = api.feed()
        db.withTransaction {
            db.feedDao().replaceAll(remote.map(FeedDto::toRow))
        }
    }
}
```

### 6.5 Android 协程泄漏排查

协程泄漏通常不是“协程对象永远不回收”单一问题，而是 Job 寿命过长、回调未解绑、阻塞任务不响应取消或 scope 错绑。
第一步画出 scope 所有者、Job 父子关系和预期取消点。
第二步在离开页面后检查 Job 是否仍 active、网络/数据库监听是否停止。
第三步检查 `callbackFlow awaitClose`、`suspendCancellableCoroutine.invokeOnCancellation` 是否释放底层引用。
第四步搜索 `GlobalScope`、临时 `CoroutineScope(...)`、静态 scope、Application scope 中捕获 Activity/View。
第五步检查 `catch(Throwable)`、`runCatching` 是否吞掉 CancellationException。
第六步检查阻塞调用、无限循环和不可取消 SDK。

```text
LeakCanary retained View
      |
GC root -> ApplicationScope -> Job -> lambda capture -> Fragment/View
      |
检查 scope owner / parent Job / callback unregister / blocking call
      |
取消后 Job complete? listener removed? Call cancelled? reference released?
```

| 症状 | 高概率原因 | 观察手段 | 修复 |
| --- | --- | --- | --- |
| Fragment View 泄漏 | 用 Fragment scope 捕获 binding | LeakCanary 引用链 | viewLifecycleOwner scope/清 binding |
| 退出仍请求 | GlobalScope/独立 Job | 网络日志、Job dump | 结构化 scope |
| cancel 后仍占线程 | 阻塞 API/CPU 死循环 | 线程 dump、profiler | cancel hook/ensureActive |
| Flow 多重收集 | 重复 launch 未取消 | 上游订阅计数 | repeatOnLifecycle |
| 页面失败无日志 | supervisor 子 launch 未处理 | handler/log | 子边界 catch |

```kotlin
fun <T> callbackAsFlow(source: Source<T>): Flow<T> = callbackFlow {
    val observer = Observer<T> { trySend(it) }
    source.addObserver(observer)
    awaitClose { source.removeObserver(observer) }
}

// 错误示例：脱离页面生命周期并捕获 binding。
// GlobalScope.launch { binding.title.text = repository.loadTitle() }
```

## 七、Kotlin 语言特性与底层权衡

### 7.1 扩展函数是静态分发

扩展不会真的给目标类增加虚方法，JVM 上通常编译为接收者作为首参数的静态方法。
选择哪个扩展由表达式的静态类型决定，不由运行时类型决定。
成员函数与同签名扩展冲突时，成员函数优先。
扩展受导入与声明作用域影响，滥用会让 API 来源难以追踪。
扩展属性没有幕后字段，因此不能凭空给每个对象增加状态。
可空接收者扩展可以在 `null` 上调用，但应让语义一眼可见。

```text
fun View.visible()  --compile--> static visible(View receiver)

val x: Base = Derived()
x.describe()
   |
   +--> 按 Base 静态类型选择扩展，不做 virtual dispatch
```

| 特性 | 扩展 | 成员 |
| --- | --- | --- |
| 分发 | 静态 | 虚调用可动态分发 |
| 可访问 private | 否 | 是 |
| 能新增状态 | 否 | 可有字段 |
| 冲突优先级 | 低 | 高 |
| Java 调用 | `FileKt.fn(receiver)` | 普通成员调用 |

```kotlin
open class Base
class Derived : Base()

fun Base.label() = "base"
fun Derived.label() = "derived"

val value: Base = Derived()
check(value.label() == "base")

fun String?.orDash(): String = this ?: "-"
```

### 7.2 inline、noinline、crossinline

高阶函数通常需要函数对象与捕获对象，`inline` 可把函数体和可内联 lambda 复制到调用点，消除部分分配和虚调用。
`inline` 不是“所有函数都更快”：大函数或大量调用点会膨胀 DEX，增加下载、校验、I-cache 压力。
可内联 lambda 可执行非局部 `return`，因为代码最终位于调用者函数体。
`noinline` 保留 lambda 对象，允许存储到字段、作为非内联值传递。
`crossinline` 仍允许内联，但禁止非局部 return，适合把 lambda 放进另一个执行上下文或 Runnable。
JIT/R8 也能做部分内联；语言级 inline 的主要价值是高阶函数语义与 `reified`。

```text
call inlineFun { body }
        |
编译时复制
        v
[inlineFun body + lambda body] at call site

noinline lambda ----> FunctionN object，可存储
crossinline lambda --> 可复制到 Runnable，但禁止 return 外层函数
```

| 修饰符 | 是否内联 lambda | 可存储 | 非局部 return | 主要用途 |
| --- | --- | --- | --- | --- |
| 无 | 否 | 是 | 否 | 常规高阶函数 |
| `inline` 参数 | 是 | 否 | 是 | 消除高阶函数开销 |
| `noinline` | 否 | 是 | 否 | 延迟保存/转发 |
| `crossinline` | 是 | 受实现方式约束 | 否 | 跨执行上下文 |

```kotlin
inline fun around(
    before: () -> Unit,
    noinline onError: (Throwable) -> Unit,
    crossinline block: () -> Unit,
): Runnable {
    before()
    return Runnable {
        runCatching { block() }.onFailure(onError)
    }
}
```

### 7.3 reified 的原理与边界

JVM 泛型通常擦除，普通 `<T>` 在运行时无法直接执行 `value is T` 或 `T::class`。
`reified` 只能用于 inline 类型参数。
内联到调用点后，编译器知道实际类型，可生成具体 `instanceof`、`checkcast` 或 class literal。
它不是让 JVM 泛型整体不擦除：`List<String>` 的嵌套参数仍不能靠 `is T` 完整验证。
大型 public inline API 会把实现复制到调用方，库演进需关注 binary compatibility 与 `@PublishedApi`。
Java 无法自然调用依赖 reified 的 API，公共混编接口宜提供 `Class<T>`/`Type` 重载。

```text
inline fun <reified T> parse(...)
调用 parse<User>()
          |
          v 编译到调用处
parse(..., User::class.java) / instanceof User

但 List<User> 的 User 仍受泛型擦除限制。
```

| 能力 | 普通 `<T>` | `inline reified T` | `Class<T>` 参数 |
| --- | --- | --- | --- |
| `value is T` | 不可 | 可，受嵌套擦除限制 | `clazz.isInstance` |
| `T::class` | 不可 | 可 | 已显式提供 |
| Java 易调用 | 是 | 否 | 是 |
| 代码膨胀 | 无语言级复制 | 可能 | 无 |

```kotlin
inline fun <reified T : Any> Bundle.requireArg(key: String): T {
    val value = get(key)
    require(value is T) { "$key expected ${T::class.java.name}" }
    return value
}

fun <T : Any> Bundle.requireArg(key: String, type: Class<T>): T =
    type.cast(requireNotNull(get(key)))
```

### 7.4 sealed class/interface 与状态建模

sealed 层次表达“子类型集合受控”，比用 nullable 字段和多个 Boolean 拼状态更安全。
`when` 覆盖全部直接子类型时可穷尽检查，无需 `else`，新增状态会推动编译错误到消费点。
枚举是实例集合有限；sealed 是子类型集合有限，每个子类型可携带不同数据。
**[纠正]** 现代 Kotlin 中 sealed 的直接子类不再必须同文件，但必须满足同 package、同 module 等规则；多平台还有 source set 约束。
UI state 适合持久、可重放；一次性 effect 不应偷偷混成永远驻留的 state。
异常层次也可 sealed，但不要把 `CancellationException` 转成业务 Error。

```text
UiState
├── Loading : data object
├── Content : data class(items)
└── Error   : data class(cause, retryable)

when(state) 全覆盖 -> 新增 Empty 时所有未覆盖消费点编译失败
```

| 建模 | 实例/子类 | 可携带差异数据 | 穷尽检查 | 适合 |
| --- | --- | --- | --- | --- |
| `enum class` | 固定实例 | 每项结构相同 | 是 | 常量模式 |
| `sealed class` | 固定层次 | 是 | 是 | 状态/结果 |
| 开放继承 | 不受控 | 是 | 否 | 扩展点 |
| 多 Boolean | 组合爆炸 | 零散 | 否 | 应避免 |

```kotlin
sealed interface UiState {
    data object Loading : UiState
    data class Content(val items: List<Item>) : UiState
    data class Error(val cause: Throwable, val retryable: Boolean) : UiState
}

fun render(state: UiState) = when (state) {
    UiState.Loading -> showLoading()
    is UiState.Content -> showItems(state.items)
    is UiState.Error -> showError(state.retryable)
}
```

### 7.5 泛型型变：in/out 与 Java 通配符

Kotlin 默认泛型不变，`MutableList<String>` 不是 `MutableList<Any>`，否则可写入非 String 破坏类型安全。
`out T` 表示生产者，只在输出位置使用，保留子类型关系；记忆为 Producer Extends。
`in T` 表示消费者，只在输入位置使用，反转子类型关系；记忆为 Consumer Super。
声明点型变写在类型定义，使用点投影写在某次使用。
Kotlin `Foo<out T>` 大致对应 Java `Foo<? extends T>`，`Foo<in T>` 对应 `Foo<? super T>`。
`Foo<*>` 表示未知但安全的类型，不等于 `Foo<Any?>`；通常可读上界、不可安全写入非 null 值。

```text
Cat <: Animal
Producer<Cat> <: Producer<Animal>       // out，保留方向
Consumer<Animal> <: Consumer<Cat>       // in，反转方向
MutableBox<Cat> !<: MutableBox<Animal>  // 不变
```

| Kotlin | Java 近似 | 能安全做什么 | 口诀 |
| --- | --- | --- | --- |
| `Source<out T>` | `Source<? extends T>` | 读 T | producer-out |
| `Sink<in T>` | `Sink<? super T>` | 写 T | consumer-in |
| `Box<T>` | `Box<T>` | 按精确 T 读写 | invariant |
| `Box<*>` | `Box<?>` | 读上界，限制写 | unknown |

```kotlin
interface Source<out T> { fun next(): T }
interface Sink<in T> { fun accept(value: T) }

fun <T> copy(source: Source<out T>, sink: Sink<in T>) {
    sink.accept(source.next())
}

val animals: Source<Animal> = object : Source<Cat> {
    override fun next() = Cat()
}
```

### 7.6 委托与 `by lazy` 三种模式

类委托 `class A(b: B) : B by b` 由编译器生成转发方法，减少装饰器样板，不是运行时动态代理。
属性委托按约定调用 `getValue`/`setValue`，编译器通常生成 `$delegate` 字段。
`lazy` 首次读取计算并缓存，之后返回缓存值；异常初始化不会缓存成功值，后续访问会再次尝试。
`SYNCHRONIZED` 只允许一个线程初始化，并安全发布同一结果，是默认模式。
`PUBLICATION` 允许多个线程同时执行 initializer，但最终只发布一个结果；initializer 必须能安全重复执行且无不可重复副作用。
`NONE` 无同步与安全发布保证，只适用于确定单线程访问的对象，例如严格主线程 UI 状态。

```text
val value by lazy(mode) { init() }
      |
getValue(this, property)
      +-- uninitialized --> initializer --> cached value
      +-- initialized ------------------> cached value

SYNCHRONIZED: one initializer
PUBLICATION: many may compute, one published
NONE: no synchronization
```

| 模式 | initializer 次数 | 跨线程可见性 | 开销 | 使用条件 |
| --- | --- | --- | --- | --- |
| `SYNCHRONIZED` | 一次 | 保证 | 锁/快路径 | 默认、安全 |
| `PUBLICATION` | 可能多次 | 发布值安全 | 原子竞争 | 初始化可重复 |
| `NONE` | 竞态下不保证 | 不保证 | 最低 | 严格单线程 |

```kotlin
val adapter by lazy(LazyThreadSafetyMode.NONE) {
    ScreenAdapter() // 仅主线程访问
}

val config by lazy(LazyThreadSafetyMode.PUBLICATION) {
    loadIdempotentConfig() // 可以并发重复计算，不能做一次性副作用
}

class PreferenceDelegate<T>(private val key: String) {
    operator fun getValue(thisRef: Any?, property: KProperty<*>): T = read(key)
    operator fun setValue(thisRef: Any?, property: KProperty<*>, value: T) = write(key, value)
}
```

## 八、Java 互操作与 Android 性能陷阱

### 8.1 空安全的边界是平台类型

Java 未标注引用在 Kotlin 中表现为平台类型 `T!`，调用方可把它当 `T` 或 `T?`，风险由开发者承担。
Java API 应补充可信的 nullability annotation，减少运行时 NPE。
Kotlin 非空参数从 Java 传入 null 时，编译器生成的参数检查可能立即抛 NPE。
泛型元素也有空性，例如 Java `List<String>` 可能在运行时含 null。
不要用 `!!` 把边界风险推迟；在 Repository/adapter 边界用 `requireNotNull` 或显式领域映射。
Kotlin 的只读 `List` 不是深不可变，Java 仍可能持有同一实例并修改它。

```text
Java unannotated API --> Platform type T!
                           /       \
Kotlin chooses T ---------+         +---- chooses T?
运行时若为 null：前者可能 NPE             后者显式处理
```

| 边界 | 风险 | 对策 | 说明 |
| --- | --- | --- | --- |
| Java 未标注返回值 | 平台类型 NPE | 加注解/边界校验 | 不要扩散 `T!` |
| Java 修改只读 List | 数据竞态/不变量破坏 | 防御性复制 | 只读不等于 immutable |
| Java 向集合加 null | Kotlin 消费 NPE | 校验元素 | 泛型注解也要完整 |
| Kotlin 非空参数 | Java 可传 null | Java 侧注解/入口校验 | 编译器插入 check |

```kotlin
class LegacyUserAdapter(private val api: LegacyJavaApi) {
    fun userName(): String {
        val raw: String? = api.userName
        return requireNotNull(raw) { "LegacyJavaApi.userName returned null" }
    }

    fun tags(): List<String> = api.tags.orEmpty()
        .map { requireNotNull(it) }
        .toList()
}
```

### 8.2 JVM 注解与生成代码

顶层函数通常生成到 `FileNameKt` 静态类，可用 `@file:JvmName` 改善 Java API 名称。
`@JvmStatic` 为 object/companion 成员生成静态桥接，原对象成员仍可能存在。
`@JvmField` 暴露字段，跳过 getter/setter；不应为破坏封装而滥用。
`@JvmOverloads` 从最后一个默认参数向前生成重载，不会生成任意参数组合。
`@JvmName` 可解决 JVM 擦除后签名冲突。
`@Throws` 把异常写进 Java 方法签名，便于 Java 调用者处理 checked exception。
`@JvmSuppressWildcards` 可解决 Retrofit/Java 框架不接受生成通配符的场景，原材料给出了这一典型坑。

```text
Kotlin source
  top-level fun ---> UtilsKt.staticMethod
  default args ----> method$default + optional @JvmOverloads methods
  companion fun ---> Companion.method + optional static bridge
  variance --------> JVM wildcard signature（可 suppress/generate）
```

| 注解 | 生成效果 | 适用 | 风险 |
| --- | --- | --- | --- |
| `@JvmStatic` | 静态桥接 | Java 友好 API | 方法数量增加 |
| `@JvmField` | 公开字段 | 常量/框架约定 | 绕过访问器 |
| `@JvmOverloads` | 尾部默认参数重载 | Java 调用 | DEX 方法数增长 |
| `@JvmName` | 修改 JVM 名称 | 擦除冲突 | Kotlin/Java 名称不同 |
| `@Throws` | 声明 throws | Java checked exception | API 契约要稳定 |
| `@JvmSuppressWildcards` | 抑制通配符 | Retrofit/Java 泛型边界 | 放置层级要准确 |

```kotlin
@file:JvmName("NetworkUtils")

@JvmOverloads
@Throws(IOException::class)
fun request(url: String, timeoutMs: Long = 3_000): ByteArray = TODO()

interface UploadApi {
    @POST("upload")
    suspend fun upload(
        @Body body: Map<String, @JvmSuppressWildcards RequestBody>
    ): UploadResult
}
```

### 8.3 默认参数、SAM、Unit、Nothing 与 suspend 的 Java 视图

默认参数在 JVM 上通过 synthetic `$default` 方法和 bit mask 等机制实现，Java 不能直接使用 Kotlin 命名参数。
Kotlin lambda 通常实现 `FunctionN`；调用 Java SAM 接口时可做 SAM 转换。
无捕获 lambda 往往可复用实例；捕获 lambda 通常需要对象保存捕获变量，具体优化依编译器与后端。
`Unit` 是有唯一值的类型，Kotlin 函数返回 `Unit` 在常规 Java 方法视图中可映射为 `void`；函数类型返回 `Unit` 则是对象语义。
`Nothing` 没有实例，表达永不正常返回，利于类型推导。
Java 直接调用 suspend 函数需要手工传 Continuation 且处理 `Object`，非常不友好；公共 Java API 应提供 callback、`CompletableFuture` 或普通 facade。

```text
Java caller --> Kotlin normal facade --> coroutine scope --> suspend implementation
             callback/Future API          |
                                          +--> Continuation state machine

不要让 Java 业务方直接构造 Continuation。
```

| Kotlin 能力 | JVM/Java 视图 | 互操作建议 |
| --- | --- | --- |
| 默认参数 | `$default`/可选 overload | 公共 API 用 `@JvmOverloads` |
| lambda | `FunctionN` 或 SAM | Java 边界优先 `fun interface`/SAM |
| `Unit` | 值类型/常规方法可见为 void | 区分 `Function<Unit>` |
| `Nothing` | 永不返回 | 用于 throw/fail |
| suspend | 追加 Continuation，返回 Object | 提供 facade |

```kotlin
fun interface Cancellable { fun cancel() }

class UserFacade(private val scope: CoroutineScope, private val repo: UserRepository) {
    fun load(id: Long, callback: (Result<User>) -> Unit): Cancellable {
        val job = scope.launch {
            try {
                callback(Result.success(repo.load(id)))
            } catch (ce: CancellationException) {
                throw ce
            } catch (error: Throwable) {
                callback(Result.failure(error))
            }
        }
        return Cancellable { job.cancel() }
    }
}
```

### 8.4 Kotlin 在 Android 上的真实成本

Kotlin 基础类型在非空、非泛型等场景通常可编译为 JVM primitive；可空、泛型或接口边界可能装箱。
大量 `Int?`、`List<Int>`、通用 Pair/Triple 在热路径会制造装箱和对象分配。
高阶函数可能生成 lambda 对象；inline 可消除一部分，但捕获、noinline、跨边界会保留对象。
每个发生挂起的调用链可能生成状态机对象；Flow 每层 operator 也有对象与调用成本，但通常应先测量而非拒绝抽象。
Sequence 能减少中间集合，却有迭代器/间接调用成本；小集合或只做一步转换时，普通集合可能更快。
`data class.copy` 是浅拷贝，且频繁 state copy 会分配；Compose/不可变状态中这是正确性换成本，需要 profile。
value class 在许多静态场景可消除包装，但在泛型、nullable、接口、反射等边界仍可能装箱。

```text
Kotlin source
   |
   +-- primitive-friendly path --> int/long 等
   +-- nullable/generic path ----> Integer/Long boxing
   +-- high-order non-inline ----> Function object + captures
   +-- suspend path -------------> Continuation/state-machine allocation
   +-- Flow chain ---------------> operator objects + possible channels
```

| 写法 | 潜在成本 | 什么时候优化 | 首选手段 |
| --- | --- | --- | --- |
| `List<Int>` | 装箱 | 大数组热循环 | `IntArray` |
| 多段 collection map/filter | 中间集合 | 大集合/热点 | Sequence 或合并循环 |
| Sequence | iterator/间接调用 | 小集合可能不值 | Benchmark |
| 非 inline 高阶函数 | lambda/捕获对象 | 高频路径 | 合理 inline |
| suspend/Flow | 状态机/operator | 高频细粒度调用 | 批处理、减少边界 |
| `data.copy` | 新对象 | 高频 UI tick | 降频、稳定模型 |

```kotlin
fun sumPixels(boxed: List<Int>): Long = boxed.sumOf(Int::toLong)

fun sumPixelsFast(values: IntArray): Long {
    var sum = 0L
    for (value in values) sum += value
    return sum
}

@JvmInline
value class UserId(val raw: Long)
```

### 8.5 Android 常见性能与正确性坑

把每个小函数都 `withContext(IO)` 会增加调度边界；只在阻塞边界或明确线程约束处切换。
Retrofit suspend 与 Room suspend 已经 main-safe 时，不要重复切 IO。
在 `Dispatchers.IO` 无限制 `async` 发数百请求仍会压垮连接池、服务端或内存；使用 semaphore、批次或 `limitedParallelism`。
`Dispatchers.Main.immediate` 能减少调度，但要验证重入时序。
`lazy(NONE)` 若对象实际被后台线程访问会出现竞态。
大对象被跨挂起点局部变量引用，会被状态机保留到后续恢复；可缩小作用域或只保存必要字段。
`runBlocking` 放主线程会直接冻结 UI；放 OkHttp interceptor 中也可能耗尽线程并死锁式等待。

```text
过度切换：Main -> IO -> Main -> IO -> Main
               每次 dispatch/queue 都有成本
优化边界：Main -> IO [完整阻塞工作] -> Main

并发失控：1000 async -> socket/heap/server pressure
受控并发：Semaphore/limitedParallelism/batch
```

| 坑 | 后果 | 改法 |
| --- | --- | --- |
| `suspend` 内 `Thread.sleep` | 阻塞 worker/Main | `delay` 或隔离阻塞 API |
| Retrofit 外层无脑 IO | 多余 dispatch | 直接调用 suspend service |
| 无界 `async` | 资源尖峰 | 限制并发 |
| Main 上 `runBlocking` | ANR | 改成生命周期 scope |
| 捕获 Activity 的长 scope | 内存泄漏 | 注入数据依赖而非 UI 对象 |
| StateFlow 可变对象原地改 | 不发射/状态错乱 | 不可变 copy/update |

```kotlin
suspend fun <A, B> Iterable<A>.mapConcurrent(
    parallelism: Int,
    transform: suspend (A) -> B,
): List<B> = coroutineScope {
    val gate = Semaphore(parallelism)
    map { value ->
        async { gate.withPermit { transform(value) } }
    }.awaitAll()
}
```

## 九、Flow 与 RxJava 的迁移和选型

### 9.1 不要做操作符名称的机械翻译

原材料完整展示了 RxJava 的冷/热流、Subject、`subscribeOn`/`observeOn`、背压、`switchMap` 与生命周期解除订阅。
迁移时先辨认业务语义：单值、可选值、完成信号、连续冷流、共享热状态、广播事件。
`Single<T>` 常映射为 `suspend fun(): T`，`Completable` 常映射为 `suspend fun(): Unit`。
`Maybe<T>` 可映射为 nullable 返回值，但只有当 null 在领域中确实代表“无值”。
`Observable/Flowable` 才通常映射为 Flow；BehaviorSubject 更接近 StateFlow，PublishSubject 更接近 SharedFlow。
Rx 的 disposal 与协程 cancellation 都需要底层合作，不能因为换 API 就自动消除泄漏。

```text
Rx 单值链                         Coroutine
Single<T> ---------------------> suspend fun(): T
Completable -------------------> suspend fun(): Unit
Maybe<T> ----------------------> suspend fun(): T? / sealed result
Observable<T>/Flowable<T> -----> Flow<T>
BehaviorSubject<T> ------------> StateFlow<T>
PublishSubject<T> -------------> SharedFlow<T>
```

| 维度 | Flow/协程 | RxJava | LiveData |
| --- | --- | --- | --- |
| 核心模型 | 顺序挂起 + 流 | 响应式 operator graph | 生命周期观察值 |
| 单次异步 | `suspend` 直接 | `Single/Maybe/Completable` | 不擅长 |
| 连续数据 | `Flow` | `Observable/Flowable` | UI 状态 |
| 背压 | 挂起/Channel buffer | Flowable request(n)/策略 | 最新值式 |
| 线程切换 | context/`flowOn` | scheduler operators | 主线程约束 |
| 生命周期 | scope/repeat | Disposable/AutoDispose | 内建 active observer |
| 学习与调试 | 顺序代码较直观 | 复杂流组合成熟 | 简单但能力有限 |

```kotlin
// Rx: fun refresh(): Completable
// Coroutine:
suspend fun refresh() {
    val dto = api.fetch()
    database.withTransaction {
        dao.replace(dto.toRows())
    }
}

// Rx: fun observe(): Flowable<List<Row>>
fun observe(): Flow<List<Row>> = dao.observeRows()
```

### 9.2 线程语义对照

RxJava `subscribeOn` 主要影响向上游订阅发生的 scheduler，多个时通常最靠近源且真正生效的规则需按链分析。
`observeOn` 把其后的下游切换到目标 scheduler，可多次切换，内部通常需要队列。
Flow 的 collector 在调用协程 context 运行，`flowOn` 只改变其上游。
`suspend` 中的 `withContext` 是结构化的顺序切换，完成后回到原 context。
迁移时要画线程边界，不能把每个 `subscribeOn` 替成 `withContext`、每个 `observeOn` 替成 `flowOn`。
对于 Retrofit/Room，框架自身的 main-safety 也会让旧 Rx 链的一些 scheduler 变成冗余。

```text
Rx： source --subscribeOn(IO)--> map --observeOn(Main)--> observer
      订阅向上调度                 数据向下跨队列

Flow：source --map--flowOn(IO)--map--collect(Main)
      |<-- upstream IO -->|      |<-- downstream Main -->|
```

| RxJava | 协程/Flow 候选 | 是否等价 | 核心差异 |
| --- | --- | --- | --- |
| `subscribeOn(IO)` | `flowOn(IO)` | 部分 | Flow context preservation |
| `observeOn(Main)` | Main scope `collect` | 部分 | collector 决定下游 |
| `flatMapSingle` | `flatMapMerge`/并发 async | 看语义 | 并发度与顺序 |
| `concatMap` | `flatMapConcat` | 接近 | 取消/错误规则仍需核对 |
| `switchMap` | `flatMapLatest` | 接近 | 新值取消旧流 |
| `dispose` | `Job.cancel` | 接近 | 都是协作式终止 |

```kotlin
fun searchResults(queries: Flow<String>): Flow<List<ResultItem>> = queries
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { query -> repository.search(query) }
    .flowOn(Dispatchers.IO) // 仅当 repository 上游确有需隔离工作
```

### 9.3 背压策略对照

RxJava `Flowable` 实现 Reactive Streams 的显式 demand，Subscriber 通过 `request(n)` 告诉上游处理能力。
Flow 默认每次 `emit` 等待下游，属于挂起式背压，不暴露 `request(n)` 协议。
Rx `onBackpressureBuffer` 对应 Flow `buffer` 只是概念近似，容量、默认值、融合与错误行为不可假设完全相同。
Rx `onBackpressureDrop` 可按场景映射为 `buffer(..., DROP_*)`，但必须明确丢新还是丢旧。
Rx `LATEST` 更接近 conflation/StateFlow，但 StateFlow 还有状态与 equality conflation 语义。
迁移时以“数据能否丢、允许积压多少、旧处理是否取消”三问重新设计。

```text
fast producer ---> policy ---> slow consumer
                    |
                    +-- suspend producer
                    +-- bounded buffer
                    +-- drop latest
                    +-- drop oldest
                    +-- cancel old computation
```

| 业务数据 | 能否丢 | Flow 策略 | RxJava 策略 |
| --- | --- | --- | --- |
| 订单/支付事件 | 否 | 默认挂起/有界可靠队列 | Flowable + demand/buffer |
| UI 当前状态 | 可丢中间值 | StateFlow/conflate | BehaviorSubject/LATEST |
| 搜索请求 | 旧请求可取消 | flatMapLatest | switchMap |
| 日志 | 按等级决策 | 有界 buffer + 明确 overflow | onBackpressureBuffer/drop |
| 进度百分比 | 可只留最新 | conflate | LATEST/sample |

```kotlin
val events = MutableSharedFlow<Event>(
    replay = 0,
    extraBufferCapacity = 64,
    onBufferOverflow = BufferOverflow.DROP_OLDEST,
)

suspend fun publishCritical(event: Event) {
    // 关键事件不要 tryEmit 后无视 false；用 emit 让背压可见。
    events.emit(event)
}
```

### 9.4 渐进迁移策略

先迁移边缘的 Single/Completable 到 suspend，收益最大且风险可控。
利用 `kotlinx-coroutines-rx2/rx3` 的 `await`、`asFlow`、`asObservable` 在边界桥接，不要长期在每层来回转换。
调度器应注入，迁移期可把 Rx Scheduler 转成 CoroutineDispatcher，以复用受控线程资源；原材料也给出了这一方案。
每迁移一条链，都核对取消、错误、重试、线程、顺序、背压与热/冷属性。
不要在同一数据源上同时维护 Rx 缓存和 StateFlow 缓存而没有单一所有者。
完成迁移后删除桥接层与重复依赖，避免两套生命周期体系长期共存。

```text
阶段 1：Rx UI -> bridge -> suspend Repository -> existing Rx internals
阶段 2：Flow UI <- Flow Repository <- bridge <- remaining Rx source
阶段 3：Flow/UI + suspend/data，桥接只留第三方边界
阶段 4：删除重复 scheduler/disposable/cache
```

| 阶段 | 改动 | 验证重点 | 回滚面 |
| --- | --- | --- | --- |
| 单值 API | Single -> suspend | 错误与取消 | 小 |
| DAO/连续流 | Flowable -> Flow | 热冷与重订阅 | 中 |
| UI lifecycle | Disposable -> repeat | STOP/START 行为 | 中 |
| 共享状态 | Subject -> State/SharedFlow | replay/丢事件 | 高 |
| 清理依赖 | 删除 Rx 链 | 包体、行为回归 | 中 |

```kotlin
// 迁移期边界示意
suspend fun legacyUser(): User = legacyApi.userSingle().await()

fun modernEventsAsLegacy(): Observable<Event> = modernEvents.asObservable()

// 新代码不要无意义往返：flow.asObservable().toFlowable(...).asFlow()
```

## 十、测试、调试与线上排障

### 10.1 可测试性来自 dispatcher 与 scope 的边界

业务类不要硬编码 `Dispatchers.IO/Main`，可注入 dispatcher 或调度器提供者。
ViewModel 使用自己的 `viewModelScope` 可以接受，但仓库 API 应暴露 main-safe suspend/Flow，而非要求 UI 猜线程。
`runTest` 提供虚拟时间测试，`delay` 可快速推进。
`StandardTestDispatcher` 默认排队执行，需要 `runCurrent`、`advanceUntilIdle` 或挂起点推进。
`UnconfinedTestDispatcher` 更即时但调度语义不同，不能为了让测试“自然通过”而掩盖时序 bug。
Android Main dispatcher 测试中用规则配合 `Dispatchers.setMain/resetMain`，并保证恢复全局状态。

```text
Production: ViewModel -> injected Dispatcher -> real scheduler
Test:       ViewModel -> TestDispatcher -----> TestCoroutineScheduler
                                      |
                           runCurrent / advanceTimeBy / advanceUntilIdle
```

| 测试工具 | 作用 | 常见坑 | 建议 |
| --- | --- | --- | --- |
| `runTest` | 测试 scope/虚拟时间 | 子任务未完成 | 保持结构化 |
| `StandardTestDispatcher` | 可控队列 | 断言前未推进 | 显式推进 |
| `UnconfinedTestDispatcher` | 快速进入任务 | 与生产时序不同 | 仅明确场景 |
| `TestCoroutineScheduler` | 共享虚拟时钟 | 多 scheduler 未共享 | 统一 scheduler |
| Main dispatcher rule | 替换 Android Main | 忘记 reset | JUnit rule/extension |

```kotlin
@Test
fun `refresh publishes content`() = runTest {
    val dispatcher = StandardTestDispatcher(testScheduler)
    val vm = FeedViewModel(FakeRepository(), dispatcher)

    vm.refresh()
    advanceUntilIdle()

    assertEquals(UiState.Content(expected), vm.state.value)
}
```

### 10.2 Flow 测试要覆盖时间与取消

对有限冷流可直接 `toList()` 或 `first()`。
对永不完成的 StateFlow/SharedFlow 必须用受控 collector，并在断言后取消。
测试 `debounce` 使用虚拟时间，不要真实 sleep。
测试 `flatMapLatest` 要证明旧任务确实被取消，而不只验证最终值。
测试 `stateIn(WhileSubscribed)` 时必须建立订阅，否则上游可能根本未启动。
SharedFlow 无 replay 时先启动 collector 再 emit，否则事件可能没有接收者。

```text
Test scope
├── collector Job: take(N).toList(result)
├── producer Job: emit values / advance virtual time
└── assertion -> cancel collector -> scope complete
```

| 被测流 | 收集方式 | 必测行为 | 易错点 |
| --- | --- | --- | --- |
| 有限 Flow | `toList` | 顺序、异常 | 无 |
| StateFlow | `value` + collector | conflation | 初值占一个事件 |
| SharedFlow | 先订阅再 emit | replay/buffer | 无订阅时事件丢失 |
| debounce | 虚拟时间 | 时间窗口 | 不用 `Thread.sleep` |
| latest | 可取消 fake | 旧工作取消 | 只看最终值不够 |

```kotlin
@Test
fun `new query cancels old search`() = runTest {
    val queries = MutableSharedFlow<String>()
    val results = mutableListOf<String>()
    val job = launch {
        queries.flatMapLatest(fakeRepo::search).take(1).toList(results)
    }
    runCurrent()
    queries.emit("old")
    queries.emit("new")
    advanceUntilIdle()
    assertEquals(listOf("new-result"), results)
    job.cancel()
}
```

### 10.3 调试工具与观测字段

开发环境可给协程加 `CoroutineName`，日志同时记录业务 requestId、Job 状态与线程名。
JVM 的 `-Dkotlinx.coroutines.debug` 可把协程信息附加到线程名；IDE Coroutine Debugger 可观察协程栈与状态。
Debug Probes 有运行时成本，应按环境启用，不要默认进入生产热路径。
协程栈追踪经过恢复边界可能与普通同步栈不同，需结合 suppressed/stacktrace recovery 和业务链路日志。
对 Flow 记录订阅开始、结束、取消、上游重启次数，不要逐项打印敏感或海量数据。
StrictMode、Perfetto/CPU profiler、线程 dump、LeakCanary 分别用于阻塞 I/O、调度/CPU、线程占用和引用泄漏。

```text
症状 -> 证据链
ANR --------> main thread trace -> blocking call/runBlocking
高 CPU -----> profiler -> CPU loop -> missing ensureActive
重复请求 ---> Flow subscription counter -> repeat/share policy
内存泄漏 ---> LeakCanary path -> long-lived scope capture
任务消失 ---> Job tree/log -> supervisor child exception swallowed
```

| 工具 | 看什么 | 能回答的问题 | 局限 |
| --- | --- | --- | --- |
| Coroutine Debugger | Job/协程栈 | 谁挂起在哪里 | 调试环境 |
| coroutine debug flag | 名称/线程 | 恢复在哪个线程 | 有额外信息成本 |
| Perfetto/Profiler | CPU/调度 | 是否频繁切换或忙循环 | 需场景复现 |
| StrictMode | 主线程 I/O | suspend 内是否阻塞 | 仅部分问题 |
| LeakCanary | GC 引用链 | scope 捕获了谁 | 泄漏出现后 |
| 网络事件监听 | Call 生命周期 | cancel 是否传到底层 | 只覆盖网络 |

```kotlin
suspend fun <T> traced(name: String, block: suspend () -> T): T =
    withContext(CoroutineName(name)) {
        logger.debug("start name=$name thread=${Thread.currentThread().name}")
        try {
            block()
        } finally {
            logger.debug("finish name=$name active=${currentCoroutineContext().isActive}")
        }
    }
```

### 10.4 系统化排障清单

先确定问题属于“阻塞、未取消、错误传播、丢值、重复执行、顺序错误、共享状态竞态”哪一类。
再画 Job 树、dispatcher 边界、Flow 冷热边界和 Channel buffer。
检查所有长寿命 scope 的 owner 与 cancel 点。
检查所有 callback 桥接的注册/注销和只恢复一次。
检查所有 `catch`、`runCatching` 是否破坏取消。
检查所有 `shareIn/stateIn` 的 scope 与 `SharingStarted`。
检查所有 `buffer/conflate/SharedFlow` 的容量与丢弃策略。
最后用可重复测试或 trace 验证，不凭日志片段猜结论。

```text
现象
  |
  +-> Job tree：谁创建、谁取消、谁等待？
  +-> Context：在哪运行、哪里切换？
  +-> Flow：冷/热、谁订阅、重启几次？
  +-> Buffer：容量、overflow、能否丢？
  +-> Boundary：callback/Retrofit/Room 是否响应取消？
  +-> Evidence：test/trace/dump/leak path
```

| 问题 | 首查 | 次查 | 验证 |
| --- | --- | --- | --- |
| ANR | Main 上阻塞 | runBlocking/锁 | StrictMode + trace |
| 请求重复 | 多 collector | 冷流未共享 | 订阅计数 |
| 数据丢失 | conflate/tryEmit | lifecycle 窗口 | 序列化事件测试 |
| 页面泄漏 | scope owner | callback 未解绑 | LeakCanary |
| 异常消失 | supervisor/async | catch 吞错 | 失败注入测试 |
| 取消无效 | CPU loop/阻塞 SDK | catch Cancellation | cancel latency 测试 |

```kotlin
suspend fun diagnose(job: Job): String = buildString {
    append("active=${job.isActive}, ")
    append("cancelled=${job.isCancelled}, ")
    append("completed=${job.isCompleted}, ")
    append("children=${job.children.count()}")
}
```

## 面试宝典

### 11.1 问题地图

以下问题应按“定义—底层—边界—工程权衡”四层回答，避免只背 API。

```text
语言编译层：suspend -> CPS -> Continuation -> state machine
运行时层：Context -> Dispatcher -> Job tree -> cancellation/exception
数据流层：Flow -> hot/cold -> buffer/backpressure -> lifecycle
平台层：ViewModel/Fragment -> Retrofit/Room -> test/debug/performance
语言层：inline/reified -> variance -> delegation -> Java interop
```

| 类别 | 高频问题 | 追问方向 | 合格信号 |
| --- | --- | --- | --- |
| 原理 | suspend 如何实现 | 状态机/CPS/标记 | 能讲恢复链 |
| 并发 | Job 与 SupervisorJob | 传播方向 | 能画父子树 |
| Flow | flowOn/背压/热流 | Channel 边界 | 能讲丢值 |
| Android | lifecycle 收集 | STOP/START | 会用 repeat |
| 性能 | 协程是否零成本 | 分配/调度/装箱 | 先测量再优化 |
| 互操作 | 平台类型/通配符 | JVM 签名 | 能给边界方案 |

```kotlin
// 面试代码题：指出至少四个问题。
fun Fragment.bind(vm: Vm) {
    lifecycleScope.launch {
        vm.states.collect { binding.render(it) }
    }
    GlobalScope.launch {
        val value = runCatching { vm.blockingLoad() }.getOrNull()
        binding.title.text = value
    }
}
// 要点：错误 scope、未按可见生命周期收集、GlobalScope、捕获旧 View、
// blockingLoad 可能阻塞、runCatching 可能吞 CancellationException、跨线程更新 UI。
```

### 11.2 Q1：`suspend` 到底改变了什么？为什么它不等于切线程？

**答：** `suspend` 让编译器把函数转换为 CPS 形式：追加 `Continuation` 参数、把返回协议变为真实值或 `COROUTINE_SUSPENDED`，并围绕挂起点生成状态机。
它只赋予“可以挂起”的能力。
函数是否切线程由调用的挂起实现和 `CoroutineDispatcher` 决定。
一个完全不挂起的 suspend 函数可以从头到尾同步运行。
一个内部调用 `Thread.sleep` 的 suspend 函数仍会阻塞当前线程。
真正非阻塞的关键是底层异步 API 注册回调后返回挂起标记，结果到达再恢复 Continuation。

### 11.3 Q2：协程挂起时局部变量放在哪里？

**答：** 跨挂起点仍需使用的局部变量会被编译器提升为状态机对象字段，执行位置保存在 `label`，恢复结果保存在 `result` 等字段。
Continuation 对象因此相当于“可搬运的栈帧”。
没有跨挂起点存活的值可不保存。
这也解释了为什么大对象跨挂起点可能被延长生命周期：只要状态机还活着，它的字段就可能继续持有对象。

### 11.4 Q3：`COROUTINE_SUSPENDED` 有什么作用？

**答：** 它区分“函数同步返回了一个值”和“函数已挂起、结果以后由 Continuation 恢复”。
调用方状态机看到该标记就立即向上返回，释放当前调用栈。
恢复时不再走原始 Java 栈返回，而是 `resumeWith` 驱动状态机进入下一个 label。
实现自定义底层挂起原语时不能把这个标记当普通业务值泄漏。

### 11.5 Q4：CoroutineContext 的 `+` 如何工作？

**答：** CoroutineContext 是按 Key 索引的不可变元素集合。
组合不同 Key 时保留全部元素，相同 Key 时右侧覆盖左侧。
Dispatcher 的 Key 来自 ContinuationInterceptor；因此同一 context 最终只有一个该类元素。
新协程继承 scope context，同时构建器通常建立一个新的子 Job，而不是简单复用父 Job 本体。
排查问题时应分别看 Job、dispatcher、name、handler，而不是把 context 当线程池别名。

### 11.6 Q5：`withContext(IO)` 与 `async(IO).await()` 有什么差别？

**答：** 前者表达同一顺序控制流临时切 context，并直接返回结果；后者创建一个新的子协程与 Deferred，再等待它。
如果没有并行需求，`async().await()` 增加 Job、Deferred、状态和异常时序复杂度。
真正需要与另一个任务并行时才用 async。
此外，Retrofit/Room 的现代 suspend API 已管理后台执行时，外包 IO 可能只是多一次调度。

### 11.7 Q6：普通 Job 的异常与取消如何传播？

**答：** 父取消向下递归取消所有子任务。
普通子任务抛非 CancellationException 会让父失败，父再取消其他子任务，因此形成 fail-fast。
子任务因 CancellationException 正常取消，不会把父标记为失败。
父作用域要等所有子任务终结才真正完成，这保证资源和异常不逃逸出结构边界。

### 11.8 Q7：SupervisorJob 是否会吞异常？

**答：** 不会。
它只改变“一个子任务失败是否自动取消父和兄弟”的传播规则。
失败子任务本身依然失败。
`launch` 子任务需要在自身处理或由有效的根 CoroutineExceptionHandler 记录；`async` 仍需 await 消费失败。
`supervisorScope` 自己的 block 若抛异常，仍会取消其所有子任务。

### 11.9 Q8：CoroutineExceptionHandler 为什么经常不生效？

**答：** 它只处理未捕获的终端异常，通常位于根 `launch` 或监督后成为根的子 `launch`。
普通子协程异常先委托父 Job，子上安装的 handler 不会像 try/catch 那样恢复。
`async` 的异常由 Deferred 暴露，应该在 await 处处理。
因此 handler 是日志/崩溃兜底，不是业务错误处理器；业务恢复仍放在 suspend 调用边界的 try/catch。

### 11.10 Q9：为什么协程取消是协作式的？CPU 循环怎么停？

**答：** JVM 无法安全地任意终止正在执行的业务指令，协程取消通过 Job 状态和 CancellationException 协作实现。
标准挂起函数会检查取消。
CPU 循环没有挂起点时必须周期调用 `ensureActive()`、检查 `isActive` 或适当 `yield()`。
还要避免 `catch(Exception)` 吞掉 CancellationException；若捕获用于清理，应重新抛出。

### 11.11 Q10：Flow 的背压与 RxJava Flowable 有何根本差别？

**答：** Flow 默认通过挂起 `emit` 形成顺序背压：下游未返回，上游不能继续。
跨协程边界时通过 Channel 容量和 overflow 策略调节。
Flowable 遵循 Reactive Streams demand，Subscriber 用 `request(n)` 显式拉取许可。
二者都解决快生产慢消费，但协议不同，迁移时不能仅把 operator 名称替换；必须重新确认可否丢值、缓冲上限与取消语义。

### 11.12 Q11：`flowOn` 为什么只影响上游？

**答：** Flow 保证 context preservation：collector 的 context 由调用方控制，上游不能泄漏自己的 context 到下游。
`flowOn` 在 dispatcher 变化时通常创建上游协程和通道边界，把上游 operator 放到指定 context，再把元素交回下游。
所以它只影响它上面的链。
这也带来 buffer、融合和取消边界；取消时通道里未交付元素可能丢失。

### 11.13 Q12：StateFlow 与 SharedFlow 怎么选？

**答：** 有“当前值”且新观察者必须立刻得到最新状态时选 StateFlow；它要求初值并按 equals 合并。
需要可配置 replay 的广播时选 SharedFlow。
一次性事件是否用 SharedFlow 要结合订阅窗口和丢失容忍度；关键业务事件不应依赖没有持久化的瞬时热流。
二者都不感知 Android 生命周期，也不表示完成/失败，生命周期收集与终态建模需另做。

### 11.14 Q13：为什么直接在 lifecycleScope 里 collect Flow 仍可能浪费资源？

**答：** lifecycleScope 默认到 DESTROY 才取消，Activity/Fragment 在 STOPPED 时协程仍存在。
如果上游持续定位、网络轮询或传感器监听，页面不可见时仍会工作。
`repeatOnLifecycle(STARTED)` 会在 STOP 时取消内部收集，在再次 START 时重建。
Fragment 更新 View 还应使用 `viewLifecycleOwner`，否则 onDestroyView 后仍可能引用旧 binding。

### 11.15 Q14：callbackFlow 最容易写错什么？

**答：** 第一，忘记 `awaitClose` 注销 callback，造成泄漏。
第二，无视 `trySend` 失败，导致静默丢事件。
第三，回调完成/失败后仍继续发送或重复关闭。
第四，错误地用 callbackFlow 包单次回调，增加不必要复杂度；单值优先 `suspendCancellableCoroutine`。
第五，取消没有传到底层 SDK，导致外部工作继续占资源。

### 11.16 Q15：`inline` 一定提升性能吗？

**答：** 不一定。
它最有价值的场景是带 lambda 参数的短高阶函数，可消除函数对象与调用间接层，并支持非局部返回/reified。
大函数在许多调用点内联会膨胀字节码与 DEX，影响包体、校验和指令缓存。
JIT/R8 也可能自行优化普通调用。
所以应限制在小函数与明确热点，并用基准或 profiler 验证。

### 11.17 Q16：`noinline` 和 `crossinline` 的区别是什么？

**答：** `noinline` 表示这个 lambda 不复制到调用点，仍作为对象存在，因此可保存、返回或传给普通函数，也不允许非局部 return。
`crossinline` 仍可内联，但因为实现会在另一个执行上下文调用它，所以禁止从 lambda 非局部返回外层函数。
典型例子是把 lambda 包进 Runnable：执行时原调用栈已经不存在，非局部 return 没有合法目标。

### 11.18 Q17：reified 是否解决了 JVM 类型擦除？

**答：** 它只在 inline 调用点把已知实际类型替入代码，因此可生成具体 `instanceof`、cast 或 class literal。
它没有改变 JVM 泛型容器整体的擦除规则，无法可靠验证 `List<String>` 中的 String 参数。
Java 也不能自然调用只靠 reified 的函数。
混编公共 API 常同时提供 `Class<T>` 或 `Type` 参数版本。

### 11.19 Q18：`out`/`in` 如何用一句话和一个反例解释？

**答：** `out` 是只生产 T，保留子类型关系；`in` 是只消费 T，反转子类型关系。
若允许把 `MutableList<String>` 当 `MutableList<Any>`，调用者就能写入 Int，之后按 String 读取会失败，所以可读可写容器必须不变。
Kotlin 的声明点型变减少重复通配符，Java 的 `? extends`/`? super` 则主要是使用点表达。

### 11.20 Q19：`lazy` 三种线程安全模式如何选？

**答：** 不确定就用默认 `SYNCHRONIZED`，只初始化一次且安全发布。
`PUBLICATION` 允许 initializer 并发执行多次，但只发布一个结果，适合幂等、无不可重复副作用的初始化。
`NONE` 没有同步和可见性保证，只能在确定单线程访问时使用。
选择依据不是“哪个快”，而是对象真实访问线程和 initializer 是否允许重复执行。

### 11.21 Q20：Kotlin 扩展能否实现多态？

**答：** 不能实现虚方法式动态分发。
扩展通常编译成静态方法，按接收者表达式的静态类型选择。
若变量声明为 Base、运行时对象是 Derived，调用同名扩展仍选 Base 版本。
真正需要多态应声明成员接口/抽象方法；扩展适合在不改类型定义的情况下增加静态工具语义。

### 11.22 Q21：Retrofit suspend 请求需要 `withContext(IO)` 吗？

**答：** 对现代 Retrofit 原生 suspend 方法通常不需要。
它基于 OkHttp 的异步 enqueue，在等待网络时不会阻塞调用线程，完成后按 Continuation context 恢复。
若响应后有重 CPU 解析应切 Default；若调用的是同步 `Call.execute()` 或其他阻塞 SDK，才需要隔离到 IO。
重复套 IO 不是安全保障，反而可能增加调度成本并掩盖 API 是否 main-safe。

### 11.23 Q22：如何设计 ViewModel 的 UI state 和 event？

**答：** 持久、可恢复、旋转后应立即看到的内容建模为不可变 `StateFlow<UiState>`。
使用 `update` 原子归约，避免可变集合原地修改。
一次性导航/Toast 若允许订阅窗口丢失可用 SharedFlow；不能丢的业务动作应进入持久状态或可靠队列并带消费确认。
UI 用 `repeatOnLifecycle` 收集，多 Flow 各自 launch。
ViewModel 不持有 View、Activity 或旧 binding。

### 11.24 Q23：如何定位协程泄漏？

**答：** 先找 GC root 和长寿命 scope，再画 Job 父子树与预期取消点。
检查 GlobalScope、自建未 cancel scope、Application scope 捕获 UI、Fragment scope 越过 onDestroyView。
检查 callback 桥接是否注销、底层 Call 是否 cancel、CPU 循环是否检查取消、catch 是否吞 CancellationException。
结合 LeakCanary、Job 状态日志、网络事件监听、线程 dump 与可重复取消测试形成证据链。

### 11.25 Q24：协程比 RxJava 性能更好吗？

**答：** 不能脱离场景下结论。
协程的顺序单值调用通常对象和认知负担较低；RxJava 对复杂响应式图、成熟 operator 和跨实现 Reactive Streams 仍有优势。
双方都有对象分配、队列、调度和取消成本。
真正决定性能的是任务粒度、线程边界、buffer、并发度、装箱、热流共享和业务 I/O。
迁移优先考虑可维护性、一致生命周期与团队能力，再用宏基准、CPU/内存 profile 验证热点。

### 11.26 Q25：资深工程师如何审查一段协程代码？

**答：** 依次问：scope 谁拥有、Job 是否结构化、dispatcher 是否匹配任务、底层是否真非阻塞、取消能否传到底、异常由谁消费、并发是否有界、共享状态是否安全、Flow 是冷是热、buffer 是否允许丢、生命周期何时停止、测试是否覆盖取消与时序。
若这些问题无法回答，代码即使“能运行”也还没有达到可上线标准。
最后再看性能，避免用 GlobalScope、无限 buffer、无界 async 或 runBlocking 作为绕过设计问题的捷径。

---

## 面试追问补充：03-Kotlin与协程

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：03-Kotlin与协程 的核心抽象是什么，边界在哪里？**  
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

