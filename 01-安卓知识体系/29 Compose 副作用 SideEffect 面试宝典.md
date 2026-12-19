# 29 Compose 副作用 SideEffect 面试宝典

> 整理时间：2026-10-31　面向：有经验的 Android 工程师（Kotlin / 协程 / Compose 熟练）
> 结构：关键知识点 → 关键代码 → 源码原理 → 反模式 → 面试 Q&A（全部附答案）→ 速记口诀
> 版本基线：Compose runtime / UI 1.6 ~ 1.8（1.8 起并行组合与强跳过模式默认开启）

## 一、核心概念与心智模型

### 1. 什么是副作用

**副作用（Side Effect）＝ 在可组合函数作用域之外发生的、对应用状态的可观察改变。**

具体包括但不限于：写全局变量 / 单例、读写数据库或 SP、发起网络请求、注册与反注册监听器、启动协程、修改非 Compose 管理的对象（如 View、Analytics SDK、LifecycleObserver）、弹 Toast / Snackbar / 导航跳转。

**判定口诀：凡是"逃出"了这个 @Composable 函数返回值（UI 描述）之外的动作，都是副作用。**

```kotlin
@Composable
fun BadScreen() {
    val vm: MyVm = viewModel()
    vm.loadData()          // 反例：写外部状态，每次重组都调用
    analytics.track("pv")  // 反例：每次重组都上报
    Text("hello")
}
```

### 2. 为什么 Compose 不能直接在 @Composable 里写副作用

Compose 的重组有四个特性，直接决定了"副作用必须被托管"：

| 特性 | 含义 | 对副作用的威胁 |
| --- | --- | --- |
| 可重复（repeatable） | 同一 Composable 可能被重组任意多次 | 副作用被重复执行（重复请求、重复埋点） |
| 可跳过（skippable） | 参数没变时整个函数体可能被跳过 | 依赖"每次重组都执行"的逻辑会漏掉 |
| 可并行（parallel） | 组合可在多线程并行执行（1.8 并行组合） | 非线程安全的副作用会数据竞争 |
| 乐观（optimistic） | 组合未提交前参数再变 → 当前组合被丢弃重来 | 副作用执行了但 UI 未采用 → 状态错乱 |
| 可乱序（out of order） | 不同 Composable 的执行顺序不保证 | 副作用之间存在顺序依赖时会出错 |

**核心结论：可组合函数应当是"纯函数"——只依赖输入参数与 State，输出 UI 描述。副作用必须交给 Effect API 托管，由框架保证"只在组合真正生效时执行、在离开组合时清理"。**

### 3. Compose 三阶段与副作用的挂靠位置

```text
  State 变化 / 首帧
         │
         ▼
┌─────────────────────────────────────────────┐
│ 阶段 1：Composition（组合）                  │
│   - 执行 @Composable 函数体                  │
│   - 生成/更新 SlotTable（Gap Buffer）         │
│   - 副作用在此「登记」而不是「执行」：         │
│     LaunchedEffect/DisposableEffect 记入       │
│     RememberManager；SideEffect 记入 changes   │
└─────────────────────────────────────────────┘
         │  applyChanges() 提交变更
         ├─────────── 提交成功 ───────────┐
         │                               ▼
         │           ┌───────────────────────────────┐
         │           │ 执行 SideEffect（同步，主线程）  │
         │           │ RememberObserver.onRemembered  │
         │           │ → LaunchedEffect 启动协程       │
         │           │ → DisposableEffect 执行 effect  │
         │           └───────────────────────────────┘
         │
         └─────────── 组合被丢弃（乐观重组取消）──┐
                                                 ▼
                        改动不落盘 → SideEffect 不执行；
                        onAbandoned 被调用 → 不启动协程
         │
         ▼
┌─────────────────────────────────────────────┐
│ 阶段 2：Layout（测量 + 布局）→ 阶段 3：Draw  │
└─────────────────────────────────────────────┘
         │
         ▼  离开组合（removeContent / 组合退出）
┌─────────────────────────────────────────────┐
│ onForgotten：LaunchedEffect 取消协程          │
│            DisposableEffect 执行 onDispose    │
└─────────────────────────────────────────────┘
```

**记忆点：注册在组合期，生效在提交后，清理在离开时。**

### 4. 副作用 API 全景对比表

| API | 用途 | 是否提供协程作用域 | 生命周期 / 清理 | key 变化行为 | 典型场景 |
| --- | --- | --- | --- | --- | --- |
| SideEffect | 同步把 Compose 状态发布给非 Compose 对象 | 否 | 无清理，每次成功重组都执行 | 无 key | 同步 Analytics 属性、更新外部 SDK |
| LaunchedEffect | 在组合内启动协程执行挂起操作 | 是 | 离开组合 / key 变化时 cancel | 取消旧的 → 启动新的 | 进页面加载数据、动画、Snackbar |
| rememberCoroutineScope | 在回调（onClick 等）中启动协程 | 是 | 与调用点绑定，离开组合 cancel | 无 key，不随重组重启 | 按钮点击、滚动监听 |
| DisposableEffect | 需要配对清理的订阅 / 注册 | 否（内部可自建协程） | onDispose 必须提供 | 先 dispose 旧的 → 重建 | Lifecycle 监听、广播、回调注册 |
| produceState | 把异步 / Flow / 外部数据源转成 State | 是 | 内部就是 LaunchedEffect，离开取消 | 重启生产器 | 网络图片加载、一次性异步结果 |
| rememberUpdatedState | 让长生命周期副作用读到最新值 | 否 | — | — | 避免副作用因 lambda 变化被重启 |
| derivedStateOf | 从高频 State 派生低频值，减少重组 | 否 | — | — | 滚动位置 → 是否显示置顶按钮 |
| snapshotFlow | 把 State 转成 Flow，用 Flow 算子处理 | 否 | 需配合 LaunchedEffect collect | — | 滚动埋点、去抖、distinctUntilChanged |
| currentRecomposeScope.invalidate() | 手动请求重组 | 否 | — | — | 极少使用，一般靠 State 驱动 |

### 5. 选择决策树

```text
需要副作用吗？
   │
   ├─ 要执行挂起函数 / 异步
   │     ├─ 进入组合就执行 ............ LaunchedEffect(key)
   │     ├─ 在事件回调里执行 .......... rememberCoroutineScope().launch
   │     ├─ 结果要变成 State 供 UI 用 .. produceState / collectAsStateWithLifecycle
   │     └─ 要读到最新 lambda 但不重启 .. rememberUpdatedState + LaunchedEffect(Unit)
   │
   ├─ 要注册 / 反注册（必须清理）
   │     └─ DisposableEffect(key) { ... ; onDispose { ... } }
   │
   ├─ 同步把 Compose 状态同步给外部系统（SDK/View/Analytics）
   │     └─ SideEffect { ... }
   │
   ├─ 高频 State 派生低频值（降重组）
   │     └─ remember { derivedStateOf { ... } }
   │
   └─ 需要 Flow 算子（去抖/去重/过滤）
         └─ snapshotFlow { ... }.distinctUntilChanged() 等
```

## 二、逐个 API 详解与关键代码

### 1. SideEffect：把状态发布给非 Compose 世界

```kotlin
@Composable
fun rememberFirebaseAnalytics(user: User): FirebaseAnalytics {
    val analytics: FirebaseAnalytics = remember { FirebaseAnalytics.getInstance() }
    // 每次成功重组后，把最新 userType 同步给外部 SDK
    SideEffect {
        analytics.setUserProperty("userType", user.userType)
    }
    return analytics
}
```

要点：

(1) **执行时机**：每次成功重组（composition 被 apply）之后执行，且在主线程（applier 所在线程）。被丢弃的组合不执行。
(2) **不提供协程**：block 不是 suspend，不能做异步。
(3) **无 key、无清理**：每次重组都跑一遍，因此必须写成"幂等的赋值"，不能是"计数 +1"这类累加逻辑。
(4) **禁止在 SideEffect 里写 Compose 的 State**：会导致再次重组 → 潜在死循环。要更新 Compose 状态请用 State 驱动或 LaunchedEffect。
(5) **底层实现**：`currentComposer.recordSideEffect(effect)`，把 effect 作为一条 `Change` 记录进 changes 列表，applyChanges 时统一执行。

```kotlin
// 简化源码（androidx.compose.runtime.Effects.kt）
@Composable @NonRestartableComposable
fun SideEffect(effect: () -> Unit) {
    currentComposer.recordSideEffect(effect)
}
```

### 2. LaunchedEffect：组合内启动协程

```kotlin
@Composable
fun MyScreen(state: UiState, snackbarHostState: SnackbarHostState) {
    // key = state.hasError：只有错误状态翻转时才重启协程
    LaunchedEffect(state.hasError) {
        if (state.hasError) {
            snackbarHostState.showSnackbar("加载失败")
        }
    }
}
```

要点：

(1) **key 语义**：`LaunchedEffect(Unit)` / `LaunchedEffect(true)` → 与所在组合同生命周期；`LaunchedEffect(key)` → key 变化时 cancel 旧协程并 launch 新协程。
(2) **不能省略 key**：无参版本不存在，最少传一个。
(3) **block 不是 @Composable**：不能在里面调用 Composable 函数。
(4) **调度器**：默认继承 `applyCoroutineContext`（Android 上是 `AndroidUiDispatcher.Main` + FrameClock），即默认在主线程；耗时操作需 `withContext(Dispatchers.IO)`。
(5) **离开组合自动取消**：滚出 LazyColumn、进入 else 分支、导航离开 → 协程被 cancel，不会泄漏。

```kotlin
// 简化源码
@Composable @NonRestartableComposable
fun LaunchedEffect(key1: Any?, block: suspend CoroutineScope.() -> Unit) {
    val applyContext = currentComposer.applyCoroutineContext
    remember(key1) { LaunchedEffectImpl(applyContext, block) }
}

internal class LaunchedEffectImpl(
    parentCoroutineContext: CoroutineContext,
    private val task: suspend CoroutineScope.() -> Unit
) : RememberObserver {
    private val scope = CoroutineScope(parentCoroutineContext)
    private var job: Job? = null
    override fun onRemembered() { job?.cancel(); job = scope.launch(block = task) }
    override fun onForgotten() { job?.cancel(LeftCompositionCancellationException()); job = null }
    override fun onAbandoned() { job?.cancel(LeftCompositionCancellationException()); job = null }
}
```

### 3. rememberCoroutineScope：回调里启动协程

```kotlin
@Composable
fun ScrollToTopButton(listState: LazyListState) {
    val scope = rememberCoroutineScope()
    Button(onClick = {
        // 事件驱动，不能写在组合体里直接 launch
        scope.launch { listState.animateScrollToItem(0) }
    }) { Text("回到顶部") }
}
```

要点：

(1) **作用域绑定调用点**：这个点离开组合，scope 被 cancel。
(2) **不随重组重启**：这是与 LaunchedEffect 的本质区别——它只是"拿到一个 scope"，不会自动执行任何代码。
(3) **反模式**：在 Composable 函数体里直接 `scope.launch {}`（每次重组都启动一个协程，且不受重组取消保护）。必须放进事件回调或 LaunchedEffect。

| 维度 | LaunchedEffect | rememberCoroutineScope |
| --- | --- | --- |
| 触发方式 | 进组合 / key 变化自动触发 | 手动 launch |
| 重组时行为 | key 变则重启 | 不受影响 |
| 适用场景 | "进入页面就做" | "用户点了才做" |
| 是否自动取消 | 是 | 是（离开组合时 scope.cancel） |

### 4. rememberUpdatedState：副作用里读最新值

问题场景：LaunchedEffect(Unit) 里 delay 3 秒后回调 onTimeout，如果期间 onTimeout 这个 lambda 变了，不重启协程就永远用的是旧 lambda。

```kotlin
@Composable
fun LandingScreen(onTimeout: () -> Unit) {
    // 用 State 包一层，值永远最新，且不触发副作用重启
    val currentOnTimeout by rememberUpdatedState(onTimeout)
    LaunchedEffect(Unit) {
        delay(SplashWaitTimeMillis)
        currentOnTimeout()   // 回调的是最新的 onTimeout
    }
}
```

```kotlin
// 源码一行看懂
@Composable
fun <T> rememberUpdatedState(newValue: T): State<T> =
    remember { mutableStateOf(newValue) }.apply { value = newValue }
```

要点：**它解决的是"值要最新"与"副作用不要重启"这对矛盾**。等价手写：把 lambda 存进一个 `remember { mutableStateOf() }`，在组合期更新 value，副作用里读 value。

### 5. DisposableEffect：必须清理的副作用

```kotlin
@Composable
fun LifecycleLogger(
    lifecycleOwner: LifecycleOwner = LocalLifecycleOwner.current,
    onStart: () -> Unit,
    onStop: () -> Unit
) {
    val currentOnStart by rememberUpdatedState(onStart)
    val currentOnStop by rememberUpdatedState(onStop)

    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            when (event) {
                Lifecycle.Event.ON_START -> currentOnStart()
                Lifecycle.Event.ON_STOP  -> currentOnStop()
                else -> Unit
            }
        }
        lifecycleOwner.lifecycle.addObserver(observer)
        onDispose {                                  // 必须调用
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }
}
```

要点：

(1) **onDispose 是编译期强制的**：effect 参数类型是 `DisposableEffectScope.() -> DisposableEffectResult`，而 `DisposableEffectResult` 只能由 `onDispose {}` 产生，所以漏写会**编译报错**（不是运行时崩）。这是高频加分点。
(2) **key 变化**：先 `dispose` 旧的，再执行新的 effect。
(3) **内部不能 suspend**：要协程就在内部自建 scope 并在 onDispose 里 cancel，或者直接改用 LaunchedEffect。
(4) **onAbandoned**：组合被丢弃时只丢弃 dispose 回调，不执行清理（因为 effect 从未真正生效）。

```kotlin
// 简化源码
@Composable @NonRestartableComposable
fun DisposableEffect(key1: Any?, effect: DisposableEffectScope.() -> DisposableEffectResult) {
    remember(key1) { DisposableEffectImpl(effect) }
}

private class DisposableEffectImpl(
    private val effect: DisposableEffectScope.() -> DisposableEffectResult
) : RememberObserver {
    private var onDispose: DisposableEffectResult? = null
    override fun onRemembered() { onDispose = DisposableEffectScope().effect() }
    override fun onForgotten() { onDispose?.dispose(); onDispose = null }
    override fun onAbandoned() { onDispose = null }
}
```

### 6. produceState：把外部数据源转成 State

```kotlin
@Composable
fun loadImage(url: String, repo: ImageRepo): State<Result<Image>> {
    return produceState<Result<Image>>(initialValue = Result.Loading, url, repo) {
        val image = repo.load(url)                 // suspend
        value = if (image == null) Result.Error else Result.Success(image)
        awaitDispose { /* 取消下载 / 释放资源 */ }   // 可选
    }
}
```

```kotlin
// 简化源码：等价于 remember { mutableStateOf } + LaunchedEffect
@Composable
fun <T> produceState(
    initialValue: T, vararg keys: Any?,
    producer: suspend ProduceStateScope<T>.() -> Unit
): State<T> {
    val result = remember { mutableStateOf(initialValue) }
    LaunchedEffect(*keys) { ProduceStateScopeImpl(result, coroutineContext).producer() }
    return result
}
```

要点：`produceState` 内部就是 `remember { mutableStateOf } + LaunchedEffect` 的语法糖，多提供了 `value` setter 与 `awaitDispose`。**收集 Flow 的推荐写法是 `collectAsStateWithLifecycle`（内部也是 produceState + repeatOnLifecycle），它比 `collectAsState` 更安全（后台自动停止收集）。**

### 7. derivedStateOf：降频重组（常被误当成副作用）

```kotlin
@Composable
fun TodoList(highPriorityKeywords: List<String> = listOf("Review", "Unblock")) {
    val listState = rememberLazyListState()
    // 高频输入（滚动位置）→ 低频输出（是否显示按钮）
    val showButton by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 0 }
    }
    AnimatedVisibility(visible = showButton) { ScrollTopButton(listState) }
}
```

要点：

(1) **语义**：只有派生结果真正变化时才让读取它的作用域失效，从而避免"输入变了但输出没变"的无效重组。
(2) **必须包 remember**：否则每次重组新建 DerivedSnapshotState，缓存失效。
(3) **适用条件**：输入变化频率 ≥ 输出变化频率（滚动位置、文本长度、多 State 组合判断）。
(4) **与 remember(key){} 的区别**：`remember(key)` 只减少"计算次数"，不减少"重组次数"——key 一变结果就变，重组仍会发生；`derivedStateOf` 减少的是"重组次数"。

### 8. snapshotFlow：State 转 Flow

```kotlin
@Composable
fun ScrollTracker(listState: LazyListState) {
    LaunchedEffect(listState) {
        snapshotFlow { listState.firstVisibleItemIndex > 0 }
            .distinctUntilChanged()
            .filter { it }
            .collect { analytics.track("scrolled_away") }
    }
}
```

要点：`snapshotFlow` 会立即发出第一个值，之后每次 snapshot apply（State 变更提交）时重新求值并发射；必须用 LaunchedEffect 承载 collect，否则离开组合不会取消。

## 三、源码级原理串讲

### 1. 三条执行路径

```text
SideEffect         → composer.recordSideEffect(effect) → changes 列表 → applyChanges() 时执行
LaunchedEffect     → remember(key){ Impl } → RememberManager.onRemembered() → scope.launch
DisposableEffect   → remember(key){ Impl } → RememberManager.onRemembered() → effect()
```

**关键接口 `RememberObserver`**：`onRemembered` / `onForgotten` / `onAbandoned`。所有"有生命周期"的副作用都是 remember 一个 RememberObserver 实现的实例，由 SlotTable 的 enter/exit 驱动回调。这就是为什么"副作用天然跟随组合生命周期"。

### 2. 为什么 SideEffect 是"提交后才执行"

因为 `Change` 只有在 `Composition.applyChanges()` 时才被 apply。乐观重组被取消时，这组 changes 从未被 apply → 副作用从未发生。**这正好满足了"副作用必须与最终采用的 UI 保持一致"的语义。**

### 3. @NonRestartableComposable

`SideEffect` / `LaunchedEffect` / `DisposableEffect` 都标注了 `@NonRestartableComposable`：它们自身不是独立的重组重启点，只有外层可组合函数重启时才会随之一同重新执行；而此时 `remember` 保住了状态对象，所以不会重启副作用。**这保证了"父级重组 ≠ 副作用重启"。**

### 4. 线程模型

| 环节 | 线程 |
| --- | --- |
| Composition（含 1.8 并行组合的并发部分） | 主线程为主，1.8 起子组合可并发 |
| SideEffect / DisposableEffect effect | 主线程（applier 线程） |
| LaunchedEffect 协程体 | 默认主线程（`applyCoroutineContext` = AndroidUiDispatcher.Main + FrameClock） |
| rememberCoroutineScope 协程体 | 同上，内部需自行 withContext 切换 |

**加分点：1.8 并行组合只并行"组合计算"，applier 与副作用仍在主线程，因此副作用里不能假设"可以随便切线程"。**

## 四、工程实践：反模式与正确写法

| 反模式 | 后果 | 正确写法 |
| --- | --- | --- |
| 在 Composable 体里调 `vm.loadData()` | 每次重组重复请求 | `LaunchedEffect(Unit) { vm.loadData() }`，或 ViewModel init 里做 |
| `val scope = rememberCoroutineScope(); scope.launch {}` 写在体里 | 每次重组启动新协程 | 放进 onClick 回调，或改 LaunchedEffect |
| `LaunchedEffect` 里捕获 lambda 参数 | 用到过期回调 | `rememberUpdatedState` 包一层 |
| `SideEffect` 里改 Compose State | 触发新重组，可能死循环 | 用 State 驱动 / LaunchedEffect 内 setState |
| `DisposableEffect` 不写 onDispose | 编译不过 | 必须写 |
| 用 `collectAsState` 收集 Flow | 页面不可见仍收集，浪费资源 | `collectAsStateWithLifecycle` |
| `derivedStateOf` 不包 remember | 缓存失效 | `remember { derivedStateOf { } }` |
| key 传每次都新建的对象（如 `listOf(...)`） | 每次重组都重启副作用 | 传稳定值（String / Boolean / remember 过的对象） |
| 把"全局只执行一次"寄托在 LaunchedEffect(Unit) | 组合退出重进会再执行 | 真正的"一次性"放 ViewModel / 外部状态标记 |

### 综合 Demo：一个页面的完整副作用编排

```kotlin
@Composable
fun ArticleScreen(
    articleId: String,
    viewModel: ArticleViewModel = viewModel(),
    onBack: () -> Unit
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    val listState = rememberLazyListState()
    val scope = rememberCoroutineScope()
    val currentOnBack by rememberUpdatedState(onBack)

    // ① 进入页面 / articleId 变化时加载（key 驱动重启）
    LaunchedEffect(articleId) { viewModel.load(articleId) }

    // ② 错误态弹 Snackbar（只在错误翻转时触发一次）
    LaunchedEffect(uiState is UiState.Error) {
        if (uiState is UiState.Error) viewModel.consumeError()
    }

    // ③ 生命周期埋点（必须清理）
    DisposableEffect(articleId) {
        tracker.onPageStart(articleId)
        onDispose { tracker.onPageEnd(articleId) }
    }

    // ④ 同步用户属性给第三方 SDK（非 Compose 管理的对象）
    SideEffect { analytics.setUserProperty("articleId", articleId) }

    // ⑤ 滚动超过一屏才显示置顶按钮（降频重组）
    val showTop by remember { derivedStateOf { listState.firstVisibleItemIndex > 3 } }

    // ⑥ 滚动埋点（Flow 算子去重）
    LaunchedEffect(listState) {
        snapshotFlow { listState.firstVisibleItemIndex }
            .distinctUntilChanged()
            .collect { index -> tracker.onScroll(index) }
    }

    Box {
        ArticleList(uiState, listState)
        if (showTop) {
            FloatingActionButton(onClick = {           // ⑦ 事件驱动
                scope.launch { listState.animateScrollToItem(0) }
            }) { Icon(Icons.Default.ArrowUp, null) }
        }
        BackHandler { currentOnBack() }                 // ⑧ 读到最新的 onBack
    }
}
```

## 五、面试 Q&A（全部附答案）

**问：什么是 Compose 的副作用？为什么不能直接写在 @Composable 里？**
答：副作用是发生在可组合函数作用域之外、对应用状态的可观察改变（网络请求、写全局状态、注册监听、弹 Snackbar 等）。不能直接写的原因有五：重组可重复执行（重复触发）、可跳过（漏触发）、可并行（线程不安全）、乐观可取消（执行了但 UI 未采用，状态错乱）、可乱序（顺序依赖失效）。Compose 要求可组合函数是"纯函数"，副作用必须由 Effect API 托管，保证"只在组合生效后执行、离开组合时清理"。

**问：SideEffect 和 LaunchedEffect 的区别？**
答：三点。① 执行时机：SideEffect 每次成功重组都执行；LaunchedEffect 只在进入组合或 key 变化时启动。② 能力：SideEffect 的 block 非 suspend，只能做同步；LaunchedEffect 提供协程作用域，可做异步。③ 语义：SideEffect 用于"把 Compose 状态发布给非 Compose 管理的对象"；LaunchedEffect 用于"在组合内执行挂起任务"。两者都在组合提交后生效，都不会在被丢弃的组合中执行。

**问：SideEffect 里修改 Compose 的 State 会怎样？**
答：会触发新一轮重组，若该 State 又驱动了包含该 SideEffect 的组合，就会形成"重组 → 写 State → 重组"的循环，最坏情况是死循环 / 帧率打满。官方明确要求 SideEffect 只用于向外部系统发布状态，修改 Compose 状态应当由事件或 LaunchedEffect 完成。

**问：组合被丢弃（乐观重组取消）时，副作用会执行吗？**
答：分两类。SideEffect 不会执行——它作为 Change 记录，只有 applyChanges 才 apply，被丢弃的组合从未 apply。LaunchedEffect / DisposableEffect 的 RememberObserver 会走 `onAbandoned`，LaunchedEffect 取消尚未有意义的 job，DisposableEffect 直接丢弃 dispose 回调（因为 effect 从未真正生效）。这正是"乐观重组"语义得以成立的关键。

**问：LaunchedEffect 传 Unit 和传变量有什么区别？**
答：传 Unit / true / 任意常量，表示副作用与所在组合同生命周期，重组不会重启它；传变量则每次变量变化都会 cancel 旧协程、launch 新协程。高频坑：key 传每次重组都新建的对象（如 `listOf(a, b)`、未 remember 的 data class），会导致每次重组都重启副作用，表现为请求反复发出或动画不断重置。

**问：LaunchedEffect 里的协程为什么会用到过期的 lambda？**
答：协程体捕获的是启动那一刻的值，key 不变就不会重启，所以外部传入的 lambda / 参数更新后协程里拿到的仍是旧值。解决：用 `rememberUpdatedState(newValue)` 包一层，它在组合期把最新值写入一个 State，协程里读这个 State 即可拿到最新值，同时不触发副作用重启。典型场景：启动页 delay 后回调 onTimeout。

**问：rememberCoroutineScope 和 LaunchedEffect 怎么选？**
答：看触发源。"进入组合 / key 变化就执行"用 LaunchedEffect；"用户点击等事件回调才执行"用 rememberCoroutineScope。前者的协程随 key 变化重启，后者只在离开组合时统一 cancel。绝不能把 `scope.launch{}` 直接写在可组合函数体里——那等于每次重组都启动一个协程。

**问：DisposableEffect 忘了写 onDispose 会怎样？**
答：编译期就报错。因为 effect 参数类型是 `DisposableEffectScope.() -> DisposableEffectResult`，lambda 必须返回 `DisposableEffectResult`，而这个类型只能由 `onDispose {}` 产生，漏写无法通过类型检查。这是设计上的强制清理机制。

**问：produceState 的原理是什么？和 LaunchedEffect + mutableStateOf 有什么关系？**
答：`produceState` 就是二者的语法糖：内部 `remember { mutableStateOf(initialValue) }` 创建 State，再用 `LaunchedEffect(*keys)` 启动生产者协程，协程里通过 `value =` 写入结果，最后返回该 State。额外提供 `awaitDispose {}` 便于在离开组合时释放资源。收集 Flow 场景推荐 `collectAsStateWithLifecycle`，它在 produceState 之上叠加了 `repeatOnLifecycle`，页面不可见时停止收集。

**问：derivedStateOf 和 remember(key) { ... } 有什么本质区别？**
答：`remember(key)` 减少的是"计算次数"——key 不变就复用缓存，但 key 一旦变化，结果必然变化，读取它的 Composable 照样重组。`derivedStateOf` 减少的是"重组次数"——它自己是一个 State，只有派生结果真正变化时才会让读取方失效。典型例子：`listState.firstVisibleItemIndex > 0`，滚动时 index 每帧都变但布尔值很少变，用 derivedStateOf 可以避免绝大多数无效重组。注意必须 `remember { derivedStateOf { } }`，否则每次重组都新建，缓存失效。

**问：snapshotFlow 适合什么场景？**
答：需要把 Compose State 转成 Flow、借助 `distinctUntilChanged` / `debounce` / `map` / `filter` 等算子处理时。它会在收集开始时立即发射第一个值，之后每次 snapshot apply 重新求值发射。必须在 LaunchedEffect 中 collect，否则无法随组合退出取消。典型场景：滚动位置埋点、搜索框去抖（不过搜索框去抖更推荐在 ViewModel 里做）。

**问：副作用在 LazyColumn 的 item 里会怎样？**
答：item 组合随滚动进出屏幕。滚出屏幕时该 item 的组合退出 → LaunchedEffect 协程被 cancel、DisposableEffect 执行 onDispose。这意味着 item 里的异步任务会随滚动被反复取消重启，因此重任务应提升到 ViewModel 或用 `LazyListState` 在列表层统一处理，别放在 item 里。

**问：如何实现"页面进入时只加载一次"？**
答：`LaunchedEffect(Unit) { vm.load() }` 只能保证"该组合生存期内一次"，组合退出重进（如导航返回、if 分支切换、横竖屏重建）仍会重新执行，且 ViewModel 存活但组合重建时也会再执行。真正的一次性应下沉到 ViewModel（init 或一个 loaded 标记位），Compose 侧只负责触发与展示。

**问：LaunchedEffect 的协程跑在哪个线程？**
答：默认继承 `applyCoroutineContext`，Android 上是 `AndroidUiDispatcher.Main` 加上 FrameClock，即默认主线程。所以耗时 IO 必须 `withContext(Dispatchers.IO)`，CPU 密集用 `Dispatchers.Default`。注意 Compose 1.8 起组合可并行，但 applier 与副作用仍在主线程。

**问：为什么 SideEffect / LaunchedEffect / DisposableEffect 都标注 @NonRestartableComposable？**
答：表示它们不作为独立的重组重启点（不生成重启组）。父级可组合函数重组时它们会被重新执行，但内部 `remember` 保住了状态对象，因此不会因为父级重组就重启副作用——只有 key 变化或真正离开组合才有生命周期变化。这层设计把"重组频率"与"副作用生命周期"解耦。

**问：SideEffect 可以用来做埋点吗？**
答：可以做"状态同步型"埋点（如把当前用户属性同步给 Analytics SDK，官方 Firebase 示例即如此），因为它每次重组都执行、天然保证与外部系统一致。但"事件型"埋点（点击、页面曝光）不应放这里——每次重组都会重复上报，应该用事件回调、DisposableEffect（进入/离开）或 LaunchedEffect(key)。

**问：副作用与状态提升（State Hoisting）的关系？**
答：状态提升的核心是把 State 与事件上移，让下层 Composable 变成无状态纯函数。副作用同理：应尽可能把副作用上移到调用方或 ViewModel，下层只暴露 `onEvent` 回调。这样可组合函数保持纯粹，可预览、可单测、可复用。判断标准：一个 Composable 如果既持有 State 又执行副作用，就是"智能组件"，测试与预览成本都会显著上升。

**问：Compose 1.8 并行组合对副作用有什么影响？**
答：1.8 起子组合可以并发执行以提高重组吞吐，但 applier 与所有副作用（SideEffect、effect 回调、LaunchedEffect 协程体默认调度器）仍在主线程。影响在于：组合体内不再能保证单线程串行，因此不能在组合期依赖共享可变状态，副作用必须仍然通过 Effect API 托管并经 apply 提交；强跳过（strong skipping）模式默认开启后，更多组合被跳过，依赖"每次重组都执行"的隐式逻辑会失效，这也是必须用 SideEffect 而非组合体裸写的原因之一。

**问：如何手动触发一次重组？**
答：`currentRecomposeScope.invalidate()`。它让当前作用域失效并安排重组。日常几乎不需要——重组应由 State 变化驱动，手动 invalidate 通常意味着状态建模有问题（比如用了非 State 的可变容器）。

**问：DisposableEffect 里想用协程怎么办？**
答：两种写法。① 直接用 LaunchedEffect 并在 finally 里清理（适合纯异步 + 收尾）。② 在 DisposableEffect 内部自建 scope：`val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)`，`onDispose { scope.cancel() }`。官方更推荐前者，因为 LaunchedEffect 天然绑定取消语义，手写 scope 容易漏 cancel。

**问：说说 remember 与 SideEffect 的分工。**
答：`remember` 是"组合内的记忆"，用于在重组之间保住一个对象，在组合内计算、随组合退出而丢失（跨配置变更要 `rememberSaveable`）；`SideEffect` 是"把结果推到组合外"，在每次成功重组后执行。二者正交：需要"记住"就用 remember，需要"对外生效"就用 SideEffect。

## 六、速记口诀

```text
1. 可组合函数要纯：参数进、UI 出，副作用一律托管。
2. 注册在组合期，生效在提交后，清理在离开时。
3. 异步进组合 → LaunchedEffect；异步在回调 → rememberCoroutineScope。
4. 有注册必有清理 → DisposableEffect（onDispose 编译期强制）。
5. 同步给外部 SDK → SideEffect（幂等、不改 State）。
6. 值要新、副作用别重启 → rememberUpdatedState。
7. 异步结果变 State → produceState / collectAsStateWithLifecycle。
8. 高频输入变低频输出 → remember { derivedStateOf }。
9. State 变 Flow 做算子 → snapshotFlow。
10. key 要稳定：常量跟随生命周期，变量驱动重启，别传新建对象。
```
