# Android Activity 与 Fragment 生命周期对照图 精读总结

## 一、书籍速览

| 项目 | 内容 |
| --- | --- |
| 文件身份 | `android-lifecycle-activity-to-fragments.pdf` |
| 真实来源 | 开源项目 **github.com/xxv/android-lifecycle** 中的同名文件（作者 Steve Pomeroy，网名 xxv） |
| 文件性质 | **单页矢量状态机图**，不是书籍。1441×1441 pt，图例标注 **Legend, v1.0.0** |
| 提交时间 | 该文件于 2016-07-13 提交，说明为 "Added diagram of Fragment into Activity integration via Fragment Manager" |
| 许可证 | Creative Commons BY-SA 4.0（署名-相同方式共享） |
| 坐标系 | `android.support.v4.app.FragmentActivity` / `Fragment` / `FragmentManager`——**AndroidX 之前的 support-v4 命名空间**，决定它必须配套第五节的新旧对照来读 |
| 定位 | 把 Activity、FragmentManager、Fragment 三条生命周期在**同一条时间轴上竖直对齐**，让人一眼看出"谁先谁后" |
| 适合谁 | 被 Fragment 生命周期顺序折磨过的开发者；准备面试"Activity 与 Fragment 生命周期调用顺序"的人 |
| 一句话价值 | 官方文档给你两条独立的流程图，这张图给你**两条流程之间的虚线**——而那正是所有 bug 的来源 |

**本总结的来源方式（重要）**：该 PDF 为**单页纯图片**（0 字符文本层，无法提取任何文字）。本总结内容来自**用 PyMuPDF 把该页以高 DPI 渲染为 PNG 后逐块识读**，图中的三列结构、每个回调名、状态迁移标注（如 `INITIALIZING -> CREATED: performCreate()`）、图例（Common / Uncommon / Conditional / Scope of Execution）均为**图上的真实内容**，非推测。作者与仓库信息已通过网络检索交叉验证。凡超出该图范围的现代内容，均在第五节以「扩展」明确标注。

## 二、知识地图

### 2.1 三列并列时序图（按原图重绘的纯文本版）

原图水平方向分三列，**竖直方向即时间轴**——同一高度的事件"几乎同时发生"，虚线表示调度关系（谁触发谁）。

```
  ACTIVITY                        FRAGMENT MANAGER                  FRAGMENT
  android.support.v4.app.         android.support.v4.app.           android.support.v4.app.
  FragmentActivity                FragmentManager                   Fragment
 ──────────────────────────    ────────────────────────────    ─────────────────────────────
  [Activity is launched]
        │
        ▼
   onCreate() ──────────────────► dispatchCreate() ─────────────► ┌ onAttach()
        │                                  │                       │  状态: INITIALIZING -> CREATED
        ▼                        ── CREATED ──                     │        : performCreate()
   onAttachFragment() ◄──「fragment reference sent」               │  onCreate() {retainInstance}
        │                                                          └  （虚线=仅 retainInstance 时）
        ▼                                                                     │
   onContentChanged()                                                         ▼
        │                                          ┌────────────── onCreateView()
        ▼                                          │  状态: CREATED -> ACTIVITY_CREATED
   onStart() ─────────────────► dispatchActivityCreated() ─────────►     : performActivityCreated()
        │  图注: "dispatchActivityCreated() called        │               │
        │    only one time in the lifecycle,              │               ▼
        │    on first loop"  ← 全图只有一条连线           │        onViewCreated()
        ▼                                                 │               │
   onRestoreInstanceState() [条件]                        │               ▼
        │                                                 │        onActivityCreated()
        ▼                                                 │               │
   onPostCreate()                                         │               ▼
        │                                                 │        onViewStateRestored()
        ▼                                                 │               │
   onResume() ──────────────────► dispatchResume() ───────►        onStart()
        │                        ── RESUMED ──            │  状态: ACTIVITY_CREATED | STOPPED -> STARTED
        ▼                                                 │        : performStarted()
   onPostResume()                                         │               │
        │                                                 │               ▼
        ▼                                                 │        onResume()
   onAttachedToWindow()                                   │  状态: STARTED -> RESUMED
        │                                                 │        : performResume()
        ▼                                                 │               │
   onPreparePanel()                                       │               ▼
     ┌──────────────────────────┐                        │        onCreateOptionsMenu()
     │ Scope of Execution:      │◄── dispatchCreateOptionsMenu()       │
     │  · onCreateOptionsMenu() │◄── dispatchPrepareOptionsMenu()      ▼
     │  · onPrepareOptionsMenu()│                        │        onPrepareOptionsMenu()
     └──────────────────────────┘                        │               │
        │                                                 │               ▼
        ▼                                                 │        [Fragment is active]
   onUserInteraction() [条件]                             │               │
        │  「Called when user interacts with activity」   │               ▼
        ▼                                                 │        onPause()
   onUserLeaveHint() [条件]                               │  状态: RESUMED -> STARTED : performPause()
        │  「Only called when onUserInteraction() is called」              │
        ▼                                                 │               ▼
  [Activity is running] ◄── 用户返回 App 时经 onRestart() 回环       onSaveInstanceState() [条件]
        │                                                 │               │
        ▼                                                 │               ▼
   onPause() ───────────────────► dispatchPause() ────────►        onStop()
        │                        ── STARTED ──            │  状态: STARTED -> STOPPED : performStop()
        ▼                                                 │               │
   onSaveInstanceState()                                  │               ▼
        │                                                 │        onDestroyView()
        ▼                                                 │  状态: STOPPED -> ACTIVITY_CREATED
   onStop() ────────────────────► dispatchStop() ─────────►        : performDestroyView()
        │                        ── STOPPED ──            │               │
        ▼                                                 │               ▼
   onDestroy() ─────────────────► dispatchDestroy() ──────►        onDestroy()
        │                        ── ACTIVITY_CREATED ──   │  状态: ACTIVITY_CREATED -> CREATED
        ▼                                                 │        : performDestroy()
   onRetainNonConfigurationInstance() [条件]              │               │
        │  （配置变更时，用于保留对象实例）               │               ▼
        ▼                                                 │        onDetach()
  [Activity is destroyed]                                 │  状态: CREATED -> *
        │                                                 │               │
        └────────────► dispatchReallyStop()               │               ▼
                              ── INITIALIZING ──          │        [Fragment is destroyed]
                                                          │
                                    另有分支: [App process killed]
```

### 2.2 图例语义（原图 Legend 区）

| 图例项 | 含义 |
| --- | --- |
| Common（实线框 + 实线箭头） | 常规流程，通常都会发生 |
| Uncommon（灰色框） | 不常见路径 |
| Conditional（虚线框 + 虚线箭头） | **条件执行**：视情况可能不发生，如 `onRestoreInstanceState`、`onRetainNonConfigurationInstance`、`onCreate`(retainInstance)、`onSaveInstanceState`、`onUserInteraction`、`onUserLeaveHint` |
| Scope of Execution（点线框） | 一段"执行范围"，框内多个回调在同一个调用点内依次执行（如 `onPreparePanel` 内的 `onCreateOptionsMenu` + `onPrepareOptionsMenu`） |
| STATE MACHINE STATE（红色斜体） | 状态迁移标注，格式 `旧状态 -> 新状态: 触发方法` |

**图中的核心洞察**：Fragment 的每个回调都不是独立触发的，而是 FragmentManager 在特定状态迁移时刻**代它调用**的。红色文字标出的正是 FragmentManager 的内部方法名（`performCreate`、`performActivityCreated`、`performStarted`、`performResume`、`performPause`、`performStop`、`performDestroyView`、`performDestroy`），它们是理解顺序的钥匙。

| FragmentManager 状态 | 含义 |
| --- | --- |
| `INITIALIZING` | Fragment 对象刚创建，尚未 attach |
| `CREATED` | `onAttach` + `onCreate` 已完成 |
| `ACTIVITY_CREATED` | `onCreateView` → `onActivityCreated` → `onViewStateRestored` 已完成，视图已创建 |
| `STOPPED` | `STARTED` 与 `ACTIVITY_CREATED` 之间的**独立中间态**（Activity 没有这个状态，它是 `onDestroyView` 与 `onDestroy` 能分开的原因） |
| `STARTED` | `onStart` 已完成，可见 |
| `RESUMED` | `onResume` 已完成，可交互 |

注意 `onStart` 的触发条件写作 **`ACTIVITY_CREATED | STOPPED -> STARTED`**，即"从视图已创建"或"从 STOPPED"都能进入 STARTED——这正是 Fragment 被 `hide/show` 或重回前台时只走 `onStart` 而不重建视图的机制来源。

## 三、核心干货

### 3.1 Activity 列完整回调顺序（原图左侧，自上而下）

| # | 回调 | 图注/条件 | 实操建议 |
| --- | --- | --- | --- |
| 1 | 构造 → `onCreate()` | 常规 | 一次性初始化：`setContentView`、绑定 ViewModel |
| 2 | `onAttachFragment()` | 常规，早于 `onStart` | 感知 Fragment 被挂载 |
| 3 | `onContentChanged()` | 常规 | 视图被 `setContentView` 填充后回调 |
| 4 | `onStart()` | 常规 | 开始可见 |
| 5 | `onRestoreInstanceState()` | **条件** | 只有存在待恢复状态时才调用（`onCreate` 也已收到同一个 Bundle） |
| 6 | `onPostCreate()` | 常规 | 状态已完全恢复，适合依赖恢复结果的初始化 |
| 7 | `onResume()` | 常规 | 进入前台、可交互 |
| 8 | `onPostResume()` | 常规 | Fragment 的 `dispatchResume` 就在此时点附近发生 |
| 9 | `onAttachedToWindow()` | 常规 | View 已挂到 Window，可做绘制相关初始化 |
| 10 | `onPreparePanel()` | **Scope of Execution** | 内部依次执行 `onCreateOptionsMenu()` 与 `onPrepareOptionsMenu()` |
| 11 | `onUserInteraction()` | **条件**：用户交互时 | 适合取消"无操作超时"计时器 |
| 12 | `onUserLeaveHint()` | **条件**：仅在 `onUserInteraction()` 被调用后 | 区分"用户主动离开"与"被来电打断" |
| 13 | `onPause()` | 常规 | **必须极快**；被半透明页面覆盖时 `onStop` 不会调用 |
| 14 | `onSaveInstanceState()` | 常规（Bundle） | 保存瞬时状态 |
| 15 | `onStop()` | 常规 | 已不可见，可释放重量级资源 |
| 16 | `onDestroy()` | 常规 | 最终清理 |
| 17 | `onRetainNonConfigurationInstance()` | **条件**：配置变更时 | `setRetainInstance(true)` 走的正是这条通道 |
| — | `onRestart()` | 回环 | 从 `onStop` 回到 `onStart` 的中间回调 |

### 3.2 Fragment 列完整回调顺序（原图右侧，自上而下）

| # | 回调 | 触发条件（原图红色标注） | 说明 |
| --- | --- | --- | --- |
| — | `onInflate()` | **条件**：Fragment 从布局（XML）inflate 时 | 只有写在布局里的 Fragment 才走，代码 `add()` 的不走 |
| — | `onAttach()` | `INITIALIZING -> CREATED: performCreate()` | **拿到 Activity 引用的唯一时机**，Context 可用但视图未创建 |
| 1 | `onCreate()` | 同上（**虚线框：仅 retainInstance 时**） | 初始化非视图数据；**不要做视图操作** |
| 2 | `onCreateView()` | `CREATED -> ACTIVITY_CREATED: performActivityCreated()` | 返回根 View；在主线程、参与布局测量前执行，**禁止耗时** |
| 3 | `onViewCreated()` | 同一状态内 | 视图已存在，可 `findViewById`、设 Adapter、加观察者 |
| 4 | `onActivityCreated()` | 同一状态内 | 与宿主 Activity 的 `onCreate` 联动；**已废弃，逻辑应合并进 `onViewCreated`** |
| 5 | `onViewStateRestored()` | 同一状态内 | 视图层级状态已恢复 |
| 6 | `onStart()` | `ACTIVITY_CREATED \| STOPPED -> STARTED: performStarted()` | 可见 |
| 7 | `onResume()` | `STARTED -> RESUMED: performResume()` | 可交互 |
| 8 | `onCreateOptionsMenu()` | 由 Activity 的 `onPreparePanel` 经 `dispatchCreateOptionsMenu()` 触发 | 菜单项集中注册点 |
| 9 | `onPrepareOptionsMenu()` | 由 `dispatchPrepareOptionsMenu()` 触发 | 每次菜单显示前都可刷新 |
| — | **[Fragment is active]** | — | 图中标记的"活跃态" |
| 10 | `onPause()` | `RESUMED -> STARTED: performPause()` | 失去焦点 |
| 11 | `onSaveInstanceState()` | **条件** | 保存 Fragment 自身状态 |
| 12 | `onStop()` | `STARTED -> STOPPED: performStop()` | 不可见 |
| 13 | `onDestroyView()` | `STOPPED -> ACTIVITY_CREATED: performDestroyView()` | **销毁视图但 Fragment 对象仍存活**；必须在此释放所有 View 引用 |
| 14 | `onDestroy()` | `ACTIVITY_CREATED -> CREATED: performDestroy()` | Fragment 对象即将销毁 |
| 15 | `onDetach()` | `CREATED -> *` | 与 Activity 解绑，此后不应再持有 Activity |
| — | **[Fragment is destroyed]** / **[App process killed]** | 后者为分支 | 进程被系统杀死时不做完整回调 |

### 3.3 交错关系：面试最常问的"谁先谁后"（本图最大价值）

| 场景 | 顺序结论（基于原图） | 记忆要点 |
| --- | --- | --- |
| 两者的 `onCreate` | **Activity.onCreate 先开始**，Fragment 的 `onAttach`/`onCreate` 由 `FragmentManager.dispatchCreate()` 在 Activity.onCreate 执行过程中触发 | Fragment 是被 Activity"带"出来的 |
| `onStart` | **Activity.onStart 先**，随后 `dispatchActivityCreated()` 触发 Fragment 的 `onCreateView`/`onViewCreated`/`onActivityCreated`/`onViewStateRestored`，再往下才是 Fragment 的 `onStart` | Fragment 的视图创建**发生在 Activity.onStart 之后** |
| `onResume` | **Activity.onResume 先**，`dispatchResume()` 触发 Fragment.onResume | 解释了为什么在 Fragment.onResume 里拿 Activity 状态是安全的 |
| `onPause` | **Activity.onPause 先**，`dispatchPause()` 触发 Fragment.onPause | 与 resume 方向一致，都是"宿主先行" |
| `onStop` | Activity.onStop 之后才有 `dispatchStop()` 触发 Fragment 的 `onSaveInstanceState` → `onStop` | 注意 `onSaveInstanceState` 夹在中间 |
| `onDestroy` | Activity.onDestroy → `dispatchDestroy()` → Fragment 的 `onDestroyView` → `onDestroy` → `onDetach` | **三个回调依次连续发生**，边界清晰 |
| 关键反直觉点 | `dispatchActivityCreated()` 在全图只有**一条**连线，图注明确写着 "called only one time in the lifecycle, on first loop" | 这是 `onActivityCreated` 只在**首次**加载时被调用的原因 |

**一句话总结**：Fragment 的所有生命周期回调都**滞后于**它宿主 Activity 的对应回调；而 Fragment 自己的 `onDestroyView` / `onDestroy` / `onDetach` 是三次独立的状态迁移，不可合并理解。

### 3.4 为什么 `onCreateView` 里不能做耗时操作

原图把 `onCreateView` 放在主线程时间轴上"Activity.onStart 之后、首帧呈现之前"的位置。三层原因：

- **它在主线程**，且是 `LayoutInflater.inflate` 的直接调用点。任何 I/O 都会阻塞 UI 线程，掉帧或 ANR。
- **它处于"视图尚未附着 Window"的窗口期**。此刻 View 还没被测量（`onMeasure` 未执行），耗时计算会连带推迟整个首帧的布局与绘制。
- **它会被多次调用**。配置变更、Fragment detach/attach、`ViewPager` 预加载与回收，都会再次走 `onCreateView`。把数据加载写在这里会造成重复请求与状态丢失（视图会随 `onDestroyView` 被销毁）。

正确分层：**数据准备放 `onCreate`（或 ViewModel），视图创建放 `onCreateView`，视图初始化放 `onViewCreated`，释放视图引用放 `onDestroyView`**。原图那条 `onAttach → onCreate → onCreateView → onViewCreated → onActivityCreated → onViewStateRestored` 链，本身就是这个分层原则的可视化。

### 3.5 配置变更与对象保留

| 机制 | 对应图中的回路 | 现代替代（扩展） |
| --- | --- | --- |
| `onRetainNonConfigurationInstance()` | Activity 列的**条件**框，位于 `onDestroy` 之后 | 由 `ViewModel` 完全接管 |
| `Fragment.setRetainInstance(true)` | Fragment 列的 `onCreate` 与 `onDestroyView` 旁标注 "retainInstance" | **已废弃**，改用 `ViewModel` |
| retain 的实际效果 | Fragment 对象在配置变更中存活，`onCreate` 不重走，但 `onCreateView`/`onDestroyView` 照走 | 这正是 `setRetainInstance` 容易内存泄漏的根源 |
| 恢复入口 | Activity 的 `onRestoreInstanceState` / Fragment 的 `onViewStateRestored` | `SavedStateHandle` |

图里最值得注意的是 `retainInstance` 的两个标注位置：它同时挂在 `onCreate`（不重走）和 `onDestroyView`（仍要走）上。这就是 retained Fragment 的完整语义——**能保住数据，保不住视图**。再加上它容易把 Context 泄漏进被保留的对象，Android 团队最终用 ViewModel 取代了它。

## 四、精华提炼

1. 这张图的核心不是"列出回调"，而是**画出回调之间的虚线**——顺序本身就是知识点。
2. **宿主先行**：Fragment 的正向回调（create/start/resume）都在 Activity 对应回调之后发生，反向回调（pause/stop/destroy）遵循同样的先后关系。
3. Fragment 的生命周期不是自我驱动的，而是 `FragmentManager` 在状态迁移时**代它执行**的（`performCreate`、`performActivityCreated`、`performStarted`……）。看 Fragment 生命周期必须同时看 FragmentManager 这一列。
4. `STOPPED` 是 FragmentManager 独有的中间态，插在 `ACTIVITY_CREATED` 与 `STARTED` 之间。**这个多出来的状态，就是 `onDestroyView` 与 `onDestroy` 能分开的原因**。
5. `onCreateView` ↔ `onDestroyView` 是**一对**，`onCreate` ↔ `onDestroy` 是**另一对**。视图的生命周期短于对象的生命周期，所有 "Fragment 内存泄漏" 都源于没在这个边界上切断引用。
6. `onActivityCreated` 只在首次加载时被调用一次（图上有明确注记），**不能**当作"每次视图创建后都要执行"的钩子，这正是它被废弃的原因。
7. `onAttach` 是第一个能安全使用 Context 的回调，`onDetach` 是最后一个。中间任何时刻把 Activity/Context 存进长生命周期对象都会泄漏。
8. 条件回调（虚线框）是排查"为什么我的代码有时跑有时不跑"的第一现场：`onRestoreInstanceState`、`onSaveInstanceState`、`onUserLeaveHint`、`onRetainNonConfigurationInstance` 都不是必然发生的。
9. `onUserLeaveHint` 只有在 `onUserInteraction` 之后才可能被调用——这是区分"用户主动按 Home"与"被来电/通知打断"的唯一手段。
10. 配置变更（旋转屏幕）不是"重启"，而是"销毁重建 + 对象保留"。理解 `onRetainNonConfigurationInstance` 那条虚线，就理解了 ViewModel 存在的全部理由。
11. 有 `ViewPager`/`Navigation` 时 Fragment 的 `onCreateView`/`onDestroyView` 会被反复调用，而 `onCreate`/`onDestroy` 可能只走一次。为这个不对称做设计，是 Fragment 编程的基本功。
12. 把这张图与 `Lifecycle`/`LifecycleOwner` 一起看会发现：AndroidX 做的一切，就是给这套复杂顺序**加一层可观察的抽象**，让业务代码不必再关心具体回调名。

## 五、知识点扩展（超出原图，延伸到当下）

> 以下全部为**扩展**内容。本图 v1.0.0 基于 `android.support.v4.app.*`，核心顺序今天依然成立，但周边 API 已整体换代。

### 5.1 命名空间与 API 代际对照

| 图中内容（2016，support-v4） | 现代（AndroidX） | 说明 |
| --- | --- | --- |
| `android.support.v4.app.FragmentActivity` | `androidx.activity.ComponentActivity` / `AppCompatActivity` | ComponentActivity 内置 Lifecycle、ViewModelStore、OnBackPressedDispatcher |
| `android.support.v4.app.Fragment` | `androidx.fragment.app.Fragment` | 方法语义变化不大，但新增 `getViewLifecycleOwner()` |
| `android.support.v4.app.FragmentManager` | `androidx.fragment.app.FragmentManager` | 新增 `commitNow`、`setReorderingAllowed`、`FragmentResult` |
| `Fragment.onActivityCreated()` | **已废弃**（API 28 起） | 逻辑合并进 `onViewCreated()` |
| `Fragment.setRetainInstance(true)` | **已废弃** | 用 `ViewModel` |
| `Activity.onRetainNonConfigurationInstance()` | **已废弃** | 用 `ViewModel` |
| 布局里写 `<fragment>` | 仍可用但已 `@Deprecated` | 推荐 `FragmentContainerView` |
| 无 | `Lifecycle` / `LifecycleOwner` / `LifecycleObserver` | AndroidX 引入的生命周期抽象 |
| 无 | `ViewModel` / `SavedStateHandle` | 配置变更保留数据、进程被杀后恢复 |
| 无 | `LiveData` / `StateFlow` / `Flow` | 生命周期感知的数据流 |
| 无 | `repeatOnLifecycle` / `flowWithLifecycle` | 在正确的生命周期窗口内收集，防止后台泄漏 |
| 无 | `viewLifecycleOwner` | **Fragment 专用的生命周期所有者**，视图相关观察必须用它 |
| 无 | `FragmentResultListener` / `setFragmentResult` | 取代 `onActivityResult` 式的 Fragment 通信 |
| 无 | Compose 的 `DisposableEffect` / `LaunchedEffect` | 声明式生命周期 |

### 5.2 AndroidX Lifecycle：把这张图"变成 API"

| Lifecycle 概念 | 对应图中的什么 |
| --- | --- |
| `Lifecycle.State`：`INITIALIZED` / `CREATED` / `STARTED` / `RESUMED` / `DESTROYED` | 与图中 FragmentManager 的状态常量高度对应（少了 `ACTIVITY_CREATED`、`STOPPED`） |
| `Lifecycle.Event`：`ON_CREATE`/`ON_START`/`ON_RESUME`/`ON_PAUSE`/`ON_STOP`/`ON_DESTROY` | 图中的回调名一一对应 |
| `LifecycleOwner` | `ComponentActivity`、`Fragment`（以及 `Fragment.getViewLifecycleOwner()`） |
| `LifecycleObserver` / `DefaultLifecycleObserver` | 把"在 onResume 注册、onPause 注销"的成对代码收进一个类 |
| `repeatOnLifecycle(STARTED)` | 语义等价于"在 `onStart` 后开始收集、`onStop` 时自动取消" |

**`Fragment` 的两个 LifecycleOwner 是最大的坑**：`fragment.lifecycle` 对应 Fragment **对象**（约等于 `onCreate`→`onDestroy`），`fragment.viewLifecycleOwner` 对应 **视图**（约等于 `onCreateView`→`onDestroyView`）。所有与 View 相关的观察（Adapter、UI 事件、`collect` 到 RecyclerView）都必须绑定 `viewLifecycleOwner`，否则 `onDestroyView` 之后视图已销毁但观察者仍在，会崩溃或泄漏。这个"两个生命周期"的设计，恰恰是 3.2 节那对 `onCreateView`/`onDestroyView` 在 API 层面的直接投射。

### 5.3 现代推荐写法

| 老写法 | 现代写法 |
| --- | --- |
| 在 `onCreate` 里手动管理数据加载，旋转屏幕后重新请求 | `ViewModel` + `viewModelScope`，数据跨配置变更自动保留 |
| `onActivityCreated` 里做视图初始化 | `onViewCreated`（`onActivityCreated` 已废弃） |
| `setRetainInstance(true)` | `ViewModel` |
| 在 `onResume`/`onPause` 成对注册广播或监听数据流 | `repeatOnLifecycle(Lifecycle.State.STARTED) { flow.collect { } }` |
| `onSaveInstanceState` 里手写 Bundle | `SavedStateHandle`（进程被杀后也能恢复） |
| Fragment 之间用 `onActivityResult` 通信 | `FragmentResult` API（`setFragmentResult` / `setFragmentResultListener`） |
| `AppCompatActivity` + `Fragment` | 新项目可用 Compose + `ComponentActivity` |

### 5.4 为什么 Fragment 的生命周期比 Activity 复杂

四个结构性原因，全部可以在这张图上找到证据：

1. **多了一个宿主**。Activity 只与系统交互；Fragment 同时受 Activity、FragmentManager、父 Fragment 三者影响（图中间的 FragmentManager 列就是这层中介）。
2. **对象生命周期与视图生命周期分离**。Activity 只有一条生命周期，Fragment 有两条（`onCreate~onDestroy` 与 `onCreateView~onDestroyView`），图中 `STOPPED` 中间态就是为这个分离而存在的。
3. **回调会被重复触发**。`ViewPager` 滑动、`FragmentTransaction` 的 `hide/show`、`detach/attach` 都会反复走视图级回调。
4. **状态恢复链更长**。Activity 恢复自己，Fragment 还要额外恢复自己的 View 层级状态（`onViewStateRestored`），且恢复是条件性的（虚线框）。

## 六、关键代码/命令速查

### 6.1 Fragment 生命周期回调模板（按原图顺序，带注释）

```kotlin
class DemoFragment : Fragment() {
    // —— 对象生命周期开始 ——
    override fun onAttach(context: Context) {
        super.onAttach(context)
        // 原图: INITIALIZING -> CREATED: performCreate()
        // 第一个能安全使用 Context 的位置；此处拿到的 Activity 不可长期持有
    }
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // 初始化非视图数据：读 arguments、初始化 ViewModel；此处 getView() 一定为 null
        viewModel = ViewModelProvider(this)[DemoViewModel::class.java]
    }

    // —— 视图生命周期开始（可能被多次调用）——
    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?
    ): View {
        // 原图: CREATED -> ACTIVITY_CREATED: performActivityCreated()
        // 主线程 + 首帧之前，禁止任何 I/O 或耗时计算
        return inflater.inflate(R.layout.fragment_demo, container, false)
    }
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // 视图已存在：findViewById / ViewBinding、初始化 Adapter、注册监听
        // onActivityCreated() 已废弃，等价逻辑应放在这里
    }

    override fun onStart()  { super.onStart()  }   // ACTIVITY_CREATED | STOPPED -> STARTED
    override fun onResume() { super.onResume() }   // STARTED -> RESUMED: performResume()
    override fun onPause()  { super.onPause()  }   // RESUMED -> STARTED: performPause()
    override fun onStop()   { super.onStop()   }   // STARTED -> STOPPED: performStop()

    // —— 视图生命周期结束 ——
    override fun onDestroyView() {
        super.onDestroyView()
        // 原图: STOPPED -> ACTIVITY_CREATED: performDestroyView()
        // 必须在此切断所有 View 引用，否则 Fragment 对象存活期间会泄漏整棵视图树
        binding = null                     // ViewBinding 务必置空
        recyclerView.adapter = null
    }

    // —— 对象生命周期结束 ——
    override fun onDestroy() { super.onDestroy() }  // ACTIVITY_CREATED -> CREATED
    override fun onDetach() {                        // CREATED -> *
        super.onDetach()
        // 最后一个回调，此后不应再访问 Activity
    }
}
```

### 6.2 用 `LifecycleObserver` 把成对代码收拢（扩展）

```kotlin
// 目的：替代散落在 onResume 注册 / onPause 注销 的成对代码
class LocationTracker(private val ctx: Context) : DefaultLifecycleObserver {
    override fun onStart(owner: LifecycleOwner)  { startLocationUpdates() }   // 对应 dispatchStarted
    override fun onStop(owner: LifecycleOwner)   { stopLocationUpdates()  }   // 对应 STARTED -> STOPPED
    override fun onDestroy(owner: LifecycleOwner){ release() }
}

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        lifecycle.addObserver(LocationTracker(this))   // 此后的分发全部自动
    }
}
```

### 6.3 用 `repeatOnLifecycle` 安全收集数据流（扩展，等价于图中的 STARTED 窗口）

```kotlin
class DemoFragment : Fragment(R.layout.fragment_demo) {
    private val viewModel: DemoViewModel by viewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // 必须用 viewLifecycleOwner！
        //   fragment.viewLifecycleOwner ≈ onCreateView -> onDestroyView
        // 误用 fragment.lifecycle（对象级）时，onDestroyView 之后仍会继续收集 → 崩溃/泄漏
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                // 进入 STARTED 开始收集，离开 STARTED 自动取消
                // 语义等价于"onStart 订阅、onStop 取消"，但无需手写两个回调
                viewModel.uiState.collect { state -> render(state) }
            }
        }
    }
}
```

### 6.4 用 adb 验证这张图（观测真实回调顺序）

```bash
# 注入 LifecycleLog 之类的日志点后，抓取真实回调时序，逐条与图核对
adb logcat -c && adb logcat | grep -E \
  "onCreate|onAttachFragment|onStart|onResume|onPause|onStop|onDestroyView|onDetach"
# xxv/android-lifecycle 仓库自带 tools/LifecycleLog 工程，可直接用于此目的
```

## 七、面试宝典

**Q1：Activity 与 Fragment 的生命周期调用顺序是怎样的？**
A：整体规律是"**宿主先行，Fragment 滞后**"。创建方向：`Activity.onCreate` 先执行，在其过程中 `FragmentManager.dispatchCreate()` 触发 Fragment 的 `onAttach` → `onCreate`；随后 `Activity.onStart` 执行，接着 `dispatchActivityCreated()` 触发 Fragment 的 `onCreateView` → `onViewCreated` → `onActivityCreated` → `onViewStateRestored`，再是 Fragment 的 `onStart`；最后 `Activity.onResume` 执行完，`dispatchResume()` 才触发 Fragment 的 `onResume`。销毁方向同样：`Activity.onPause` → Fragment `onPause`；`Activity.onStop` → Fragment `onSaveInstanceState` → `onStop`；`Activity.onDestroy` → Fragment `onDestroyView` → `onDestroy` → `onDetach`。结论：**Fragment 的 onResume 在 Activity 的 onResume 之后调用，Fragment 的 onPause 在 Activity 的 onPause 之后调用**。这也解释了为什么在 `Fragment.onResume` 里访问 Activity 状态是安全的。

**Q2：为什么 Fragment 的生命周期比 Activity 复杂？**
A：四个结构性原因。① **多了一个宿主**：Activity 只与系统交互，Fragment 同时受 Activity、FragmentManager（和可能的父 Fragment）三方调度，本图中间列就是这层中介。② **对象生命周期与视图生命周期分离**：Activity 只有一条生命周期，Fragment 有两条（`onCreate`~`onDestroy` 管对象，`onCreateView`~`onDestroyView` 管视图），FragmentManager 为此专门引入了 Activity 没有的 `STOPPED` 中间状态。③ **回调会被重复触发**：`ViewPager` 滑动、`hide/show`、`detach/attach` 都会让视图级回调重走，而对象级回调可能只走一次。④ **状态恢复链更长**：Fragment 除了自己的状态，还要恢复整个 View 层级的状态（`onViewStateRestored`），且这些恢复是条件性的。

**Q3：`onCreateView` 和 `onViewCreated` 的区别？`onDestroyView` 之后 Fragment 还在吗？**
A：`onCreateView` 负责**创建并返回**根 View，职责只有 inflate；`onViewCreated` 在根 View 已创建并附加到 Fragment 之后被调用，此时可安全 `findViewById`、初始化 Adapter、注册监听、调用 `viewLifecycleOwner.lifecycleScope`。两者在同一状态（`ACTIVITY_CREATED`）内先后执行。
`onDestroyView` 之后 **Fragment 对象仍然存在**。原图明确把 `onDestroyView` 标为 `STOPPED -> ACTIVITY_CREATED: performDestroyView()`——它只把状态从 STOPPED 退回 ACTIVITY_CREATED，之后再独立走 `onDestroy`（`ACTIVITY_CREATED -> CREATED`）和 `onDetach`（`CREATED -> *`）。所以 `onDestroyView` 后 `getView()` 返回 null，但 Fragment 实例还在，`onCreateView` 可能被再次调用。

**Q4：为什么不能在 `onCreateView` 里做耗时操作？**
A：三个理由。① 它在**主线程**，且是 `LayoutInflater.inflate` 的调用点，任何 I/O 都直接阻塞 UI 线程导致掉帧或 ANR。② 它处于"**视图尚未附着 Window、尚未测量**"的窗口期，此时耗时会连带推迟整个首帧的 measure/layout/draw。③ 它**会被多次调用**（配置变更、Fragment 重建、`ViewPager` 预加载），把数据加载写在这里会导致重复请求与状态丢失——因为视图会随 `onDestroyView` 被销毁，下次重建又得重新加载。正确分层：数据准备放 `onCreate`/ViewModel，视图创建放 `onCreateView`，视图初始化放 `onViewCreated`，释放视图引用放 `onDestroyView`。

**Q5：`setRetainInstance(true)` 做了什么？为什么现在不推荐？**
A：它让 Fragment 实例在 Activity 因配置变更（如旋转屏幕）销毁重建时**被保留**：Fragment 对象本身不销毁、`onCreate` 不再回调，只走 `onDestroyView` → `onCreateView`，数据因此保留。原图上这个机制的痕迹很清楚——`retainInstance` 标注同时挂在 `onCreate`（不重走）和 `onDestroyView`（仍要走）上，正好对应 Activity 侧的 `onRetainNonConfigurationInstance()` 那条虚线。
不推荐的原因：① 被保留的 Fragment 极易持有 Activity/Context/View 引用，导致内存泄漏（它活得比 Activity 长）；② 语义隐晦，`onCreate` 只走一次意味着初始化代码的执行次数与直觉不符；③ AndroidX 时代 `setRetainInstance` 与 `onRetainNonConfigurationInstance` 都已废弃，`ViewModel` 用更清晰的方式解决了同一问题（数据存在 `ViewModelStore` 而不是 Fragment 里，作用域明确随宿主销毁而清理）。

**Q6：旋转屏幕时 Activity 与 Fragment 分别经历了什么？**
A：Activity 被销毁重建：`onPause` → `onSaveInstanceState` → `onStop` → `onDestroy` → `onRetainNonConfigurationInstance`（条件，保留对象），然后系统用保存的 Bundle 创建新实例，走 `onCreate` → `onRestoreInstanceState` → `onResume`。Fragment 视配置而定：默认跟着宿主重建（走完整 destroy → create 链）；若设置 `setRetainInstance(true)`，Fragment 对象保留、`onCreate` 不重走，但 `onDestroyView` 与 `onCreateView` 仍各走一次——**这就是"视图重建、数据保留"的机制**。现代对应写法是把数据放 `ViewModel`（`ViewModelStore` 由 `ComponentActivity` 持有，跨配置变更存活），瞬时 UI 状态交给 `SavedStateHandle`。

**Q7：Fragment 在 `onDestroyView` 之后还能再次 `onCreateView` 吗？什么情况下发生？**
A：能，而且很常见。原图上 `onStart` 的触发条件是 `ACTIVITY_CREATED | STOPPED -> STARTED`，其中 `STOPPED` 是独立状态，且指向 Fragment 各回调的连线是双向可见的——这正是"视图被销毁后还能重建"的图形证据。触发场景包括：`ViewPager`/`ViewPager2` 滑动导致 Fragment 被回收后重建视图、`FragmentTransaction` 的 `detach` + `attach`、宿主 Activity 从后台回到前台（若曾 `onDestroyView`）。因此 Fragment 中所有视图相关的初始化都必须放在 `onCreateView`/`onViewCreated`，不能放在 `onCreate`（后者可能只执行一次，视图还没建好）。

**Q8：`onActivityCreated` 为什么被废弃？它和 `onViewCreated` 有什么区别？**
A：`onActivityCreated` 在 support-v4 时代表示"宿主 Activity 的 `onCreate` 已完成、Fragment 的视图也已创建"，用以连接两侧的初始化时机。原图上有一个关键注记：`dispatchActivityCreated()` **只有一条连线，注明 "called only one time in the lifecycle, on first loop"**。这意味着它只在 Fragment 首次加载时被调用一次，后续视图重建不会重走——把"每次都要执行的视图初始化"写在这里就是错的。而 `onViewCreated` 与视图一一对应、每次重建都会走，语义更准确。AndroidX 因此在 API 28 将其废弃，官方建议全部合并进 `onViewCreated`。

**Q9：Fragment 之间的生命周期是独立的吗？父 Fragment 与子 Fragment 的顺序如何？**
A：不完全独立。Fragment 可以嵌套（`getChildFragmentManager()`），子 Fragment 的 FragmentManager 由父 Fragment 提供，因此子 Fragment 的生命周期受父 Fragment 约束：父 Fragment 在创建自己的视图时才会去恢复/创建子 Fragment 的视图；父 Fragment `onDestroyView` 时子 Fragment 也会跟着销毁视图。原图只画了 Activity→FragmentManager→Fragment 一层，嵌套场景相当于把"FRAGMENT"这一列再次展开成一个新的三列子系统，**顺序规律（宿主先行、视图与对象分离）在每一层都递归成立**。这也是嵌套两层以上时生命周期排查极其困难的原因。

**Q10：`viewLifecycleOwner` 和 `lifecycle` 有什么区别？为什么用错会崩？**
A：`Fragment` 有两个 LifecycleOwner：`fragment.lifecycle` 对应**对象**生命周期（约等于 `onCreate` → `onDestroy`），`fragment.viewLifecycleOwner` 对应**视图**生命周期（约等于 `onCreateView` → `onDestroyView`）。原图里 `onCreateView`/`onViewCreated`/`onDestroyView` 与 `onCreate`/`onDestroy` 是两条不同的链，这正是两个 Owner 的图形依据。用错会崩：如果拿 `fragment.lifecycleScope` 收集数据流并更新视图，`onDestroyView` 之后视图已销毁、Adapter/ViewBinding 已置空，但收集仍在继续，回调触达已销毁的视图就会 `NullPointerException` 或 `IllegalStateException`。所以**所有与视图相关的观察都必须绑定 `viewLifecycleOwner`**，或使用 `viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED)`。

**Q11：`onUserInteraction` 和 `onUserLeaveHint` 是什么？为什么放在一起？**
A：两者都是原图上的**条件回调**（虚线框）。`onUserInteraction()` 在用户与 Activity 发生任何交互时被调用，常用于重置"空闲超时"计时器；`onUserLeaveHint()` 表示用户即将离开 Activity，但原图注记明确写着 "Only called when onUserInteraction() is called"——**只有用户自己操作过（而不是被来电、通知、其他 App 拉起打断）时才会触发**。因此这一对回调的实用价值是区分"用户主动离开"与"被系统/其他应用打断"：前者可以做画中画（PiP）切换，后者不该做。这类条件回调是排查"为什么这段代码有时不执行"的第一现场。

**Q12：如果一个 Fragment 里的数据在旋转屏幕后丢了，你怎么定位和修复？**
A：先定位数据存在哪一层。① 数据存在 **View** 里（写在 `onViewCreated` 的局部变量、或 Adapter 的数据源）——旋转后视图重建、数据必丢，应把数据上移到 Fragment 字段并在 `onCreate`（不是 `onCreateView`）里准备好。② 数据存在 **Fragment 字段**里——默认 Fragment 会随 Activity 重建，字段重置，需要 `ViewModel`（推荐）或 `setRetainInstance(true)`（已废弃）来跨配置变更保留。③ **瞬时 UI 状态**（输入框内容、滚动位置）——系统会通过 `onSaveInstanceState`/`onViewStateRestored` 自动恢复带 id 的 View 状态；自定义 View 需重写 `onSaveInstanceState`，Fragment 自身状态写在 `onSaveInstanceState`。④ **进程被杀**后恢复——前两者都无效，必须用 `SavedStateHandle`。推荐组合：长生命周期数据放 `ViewModel`（+`SavedStateHandle` 兜底进程被杀），瞬时 UI 状态交给系统自动保存，视图相关的一切绑定 `viewLifecycleOwner`。

## 八、篇幅评估与去留建议

| 维度 | 评估 |
| --- | --- |
| 原文件 | **1 页** PDF，802 KB，1441×1441 pt 矢量图，无文本层 |
| 内容密度 | **极高**。单页承载 Activity 17 个回调 + FragmentManager 10 个 dispatch + Fragment 15 个回调的完整状态机及全部状态迁移标注 |
| 重复性 | 无。目录内没有其他文件覆盖同一主题（《Android从入门到精通》第 6 章只讲 Activity 生命周期，不含 Fragment） |
| 时效性 | **中高**。核心顺序今天依然成立；但命名空间是 `android.support.v4.app.*`，且 `onActivityCreated`、`setRetainInstance` 等条目已废弃 |
| 版权 | CC BY-SA 4.0，允许自由复制与再分发（需署名并以相同方式共享） |

**明确判断：建议保留，且是这三份中最值得保留的一份。** 理由：① **它是三份中唯一"内容仍然有效"的**——Activity/Fragment 的调用顺序是 Android 框架的稳定契约，十年来没有变过（变的只是 API 命名与周边抽象）；② **单页、体积小（802 KB）、信息密度极高**，作为速查图的价值远超它占用的磁盘空间；③ **它是面试白板题的标准答案图**，被问"说说 Activity 与 Fragment 生命周期的调用顺序"时，脑子里的这张三列图就是完整答案；④ 它是**矢量 PDF**，可放大打印而不失真，贴工位或用平板查看都合适；⑤ 采用 CC BY-SA 4.0，合规无风险。

**建议的配套动作**（不是删除，而是升级）：
- 保留原图的同时**补一份自己的"AndroidX 对照版"笔记**：把图中的 `android.support.v4.app.*` 映射到 `androidx.*`，把 `onActivityCreated`/`setRetainInstance`/`onRetainNonConfigurationInstance` 划掉并标注废弃原因与替代方案（本 md 第 3.5 与 5.1 节已提供对照表，可直接用）。
- 若需在团队内分享，注意该图的署名要求：标注 "Diagram by Steve Pomeroy (github.com/xxv/android-lifecycle), CC BY-SA 4.0"。
- 唯一可考虑的"精简"是：该文件本身只有 1 页、802 KB，没有拆分必要——**它不是需要瘦身的对象，而是需要配套注解的对象**。

---

## 面试追问补充：Activity 到 Fragment 生命周期

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：Activity 到 Fragment 生命周期 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：状态分发、保存恢复、View 生命周期与事务。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

