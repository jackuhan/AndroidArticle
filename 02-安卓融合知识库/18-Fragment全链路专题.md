# 18 · Fragment 全链路专题


## 相关文档

- [[08-UI体系-绘制事件与刷新]]
- [[09-性能优化全栈]]
- [[07-四大组件与Context]]
- [[12-Jetpack与Compose]]

---

> 定位：本文是「Fragment 全链路」的深度专题，承接 [[07-四大组件与Context]] 第十节（Fragment 生命周期基础、状态机常量、requestCode 编码、Fragment 1.x 新状态管理器）。
> 本文不重复讲「Fragment 有哪些生命周期方法」，而是把源码里真正决定行为的东西讲透：
> **对象链 → 状态机 → 状态保存/恢复 → 事务提交链路 → 返回栈 → attach/detach 时序 → ViewPager/TabHost/DialogFragment → 转场动画 → 通信与 result 转发 → xml/嵌套/Menu/侧滑 → support 与 android.app 差异**。
>
> 阅读顺序建议：先读第一、二章建立坐标，再按面试频率读第三、四、六、八章，最后把「面试宝典」当自检清单。

---

## 一、Fragment 全景：从 API 到源码对象链

### 1.1 `getSupportFragmentManager()` 之后你手里到底是什么

一次最简单的调用，背后是一条四层对象链。**Activity 并不直接持有 FragmentManager**，而是经由 `FragmentController` 与 `FragmentHostCallback` 中转：

```
  Activity / FragmentActivity（宿主）
        |
        | 持有
        v
  FragmentController  mFragments   ==================================
        |                          FragmentController 只是个"遥控器"，
        | 持有                     真正的实现在 FragmentHostCallback。
        v
  FragmentHostCallback  HostCallbacks（FragmentActivity 的内部类）
        |                          |
        | 持有                      | extends
        v                          v
  FragmentManagerImpl            FragmentHostCallback（抽象类）
        |                              |
        | extends                      | 持有
        v                              v
  FragmentManager                 mFragmentManager = new FragmentManagerImpl()
        |
        | beginTransaction() 创建
        v
  BackStackRecord（implements FragmentTransaction）
        |
        | 内部维护 List<Op>
        v
  Op{ cmd = OP_ADD/OP_REPLACE/OP_REMOVE/OP_DETACH/OP_SHOW/... , fragment, enterAnim, exitAnim }
```

三个必须记住的结论：

1. **`FragmentManagerImpl` 由 `FragmentHostCallback` 构造时创建并持有**，Activity 通过 `mFragments.getSupportFragmentManager()` → `mHost.getFragmentManagerImpl()` 一路拿到它。所以**一个 Activity 只有一个 support FragmentManager**。
2. **`beginTransaction()` 只是 new 了一个 `BackStackRecord`**，它内部把 add/remove/replace 全部记成 `Op` 塞进 `mOps` 队列，此时 Fragment 的状态**一个都没变**。
3. **`Fragment` 通过 `mFragmentManager` 双向指回管理器**，`doAddOp()` 里第一行就是 `fragment.mFragmentManager = mManager;`。这也是为什么同一时刻一个 Fragment 只能属于一个 FragmentManager，重复 add 会直接崩。

### 1.2 四类实现横向对比

| 维度 | `android.app.FragmentManager`（系统） | `android.support.v4.app.FragmentManager`（旧 support） | `androidx.fragment.app.FragmentManager`（AndroidX） | `FragmentStateManager`（AndroidX 1.3+ 新状态管理器） |
| --- | --- | --- | --- | --- |
| 宿主 | `Activity` | `FragmentActivity` | `FragmentActivity`/`ComponentActivity` | 同上 |
| 事务实现 | `BackStackRecord` | `BackStackRecord` | `BackStackRecord` | 回归 `FragmentTransaction` + `FragmentStateManager` |
| 生命周期驱动 | `moveToState()` 巨型 switch fallthrough | 同左 | 1.3 起仍保留 `moveToState`，可用新状态管理器切换 | 每个 Fragment 一个 `FragmentStateManager.moveToExpectedState()` |
| 状态常量 | `INITIALIZING..RESUMED`（0~5） | 同左 | 同左 | `FragmentState`：ATTACHED / CREATED / VIEW_CREATED / ACTIVITY_CREATED / STARTED / RESUMED |
| View 与 Fragment 生命周期 | 强耦合（`onDestroyView` 即 `onDestroy`） | 强耦合 | 未开启新管理器时强耦合 | **解耦**：`onDestroyView` 后 Fragment 仍是 CREATED，只丢 View |
| 动画中间态 | `mAnimatingAway` + `setStateAfterAnimating` hack | 同左 | 同左 | `SpecialEffectsController` 统一编排 |
| `setMaxLifecycle` | 不支持 | 不支持 | 支持 | 支持（推荐用 `setMaxLifecycle(Lifecycle.State.RESUMED)` 代替 `show/hide`） |
| 推荐度 | 不推荐（已废弃 API） | 不推荐 | **主流** | **新项目首选** |

### 1.3 关键代码：事务内部是怎么记下"操作"的

```java
// BackStackRecord.java —— beginTransaction / add 的真实形态（节选，逻辑等价）
public FragmentTransaction add(int containerViewId, Fragment fragment, String tag) {
    return add(containerViewId, fragment, tag, OP_ADD);
}

FragmentTransaction add(int containerViewId, Fragment fragment, String tag, int opcmd) {
    // 注意：mManager 是一个 FragmentManagerImpl，doAddOp 里会写 fragment.mFragmentManager = mManager
    doAddOp(containerViewId, fragment, tag, opcmd);
    return this;                      // 返回 this，事务可链式调用
}

private void doAddOp(int containerViewId, Fragment fragment, String tag, int opcmd) {
    // ① 双向绑定：Fragment 记住自己的 Manager
    fragment.mFragmentManager = mManager;
    // ② 一堆合法性校验（重复添加、containerId 合法性…）
    // ...
    // ③ 只是把操作入队，不执行
    addOp(new Op(opcmd, fragment, containerViewId, tag));
}

void addOp(Op op) {
    mOps.add(op);                     // 核心：事务 = 一个 Op 队列
    op.enterAnim  = mEnterAnim;       // 紧接着 beginTransaction() 上设的动画资源
    op.exitAnim   = mExitAnim;
    op.popEnterAnim = mPopEnterAnim;
    op.popExitAnim  = mPopExitAnim;
}
```

**一句话总结**：`FragmentTransaction` 是一个**可记录的命令队列**，`commit()` 是把它投递到主线程 Handler 队列的入口。**在 `commit()` 返回之后、主线程执行那个 Runnable 之前，Fragment 的状态永远不会变**——这正是「commit 之后 `isAdded()` 仍为 false」这一系列诡异现象的根因。

### 1.4 Fragment 的类型划分

| 类型 | 典型用途 | 生命周期特征 | 常见坑 |
| --- | --- | --- | --- |
| 有 UI 的 Fragment | 页面、Tab、详情页 | 完整走 `onCreateView` → `onDestroyView` | 重建后 View 泄漏（binding 未置 null） |
| 无 UI 的 Fragment（Headless） | 承载 Presenter、定时任务、数据源 | `onCreateView` 返回 null，不进 View 树 | 别忘了 `setRetainInstance` 已废弃，改用无 UI 的 ViewModel |
| 嵌套 Fragment | 单 Activity 多页面栈 | 子 FragmentManager 挂在父 Fragment 的 `mChildFragmentManager` | 嵌套 + `show/hide` 状态错乱 |
| DialogFragment | 弹窗、BottomSheet | 额外有 `onCreateDialog` / `getLayoutInflater` 环节 | `getDialog().getWindow()` 在 `onCreateDialog` 之前是 null |

---

## 二、生命周期全景与 Activity 的交叉时序

### 2.1 `moveToState()` 的状态推进（贯穿式 switch）

```
 Fragment 状态常量（Fragment.java 内部）    对应回调                    进入条件
 ==============================================================================
 INITIALIZING  = 0                          （刚 new 出来）
        |  onAttach()  ->  mHost.onAttachFragment(f) / 父 Fragment.onAttachFragment(f)
        v
 CREATED       = 1                          onCreate(savedInstanceState)
        |  ensureInflatedFragmentView()（仅 mFromLayout，即 xml 里的 <fragment>）
        |  performCreateView() -> onCreateView()  -> onViewCreated()
        |  （代码 add 的场景：onCreateView 在 CREATED -> ACTIVITY_CREATED 这段做）
        v
 ACTIVITY_CREATED = 2                       onActivityCreated()  performActivityCreated()
        |
        v
 STOPPED       = 3                          （老状态机里没有单独回调，仅状态标记）
        |  performStart() -> onStart()
        v
 STARTED       = 4
        |  performResume() -> onResume()
        v
 RESUMED       = 5
```

反向（RESUMED → 0）：

```
 RESUMED(5) --performPause()--> onPause() --> STARTED(4)
 STARTED(4) --performStop()-->  onStop()  --> STOPPED(3)
 STOPPED(3) --saveFragmentViewState()-->  performDestroyView() --> onDestroyView()
                                          mContainer.removeView(mView)  mView=null mContainer=null
                                                                        --> CREATED(1)
 CREATED(1) --performDestroy()--> onDestroy() --> INITIALIZING(0)
           --performDetach()---> onDetach()
```

三条源码级的硬约束（面试高频）：

1. **未添加或已 detach 的 Fragment 最高只能到 `CREATED`**：`if ((!f.mAdded || f.mDetached) && newState > Fragment.CREATED) newState = Fragment.CREATED;`——所以 `onResume()` 在 attach 之后永远不会被调用。
2. **正在被移除（`mRemoving`）的 Fragment 不允许升到更高状态**；但如果它还在 `INITIALIZING` 且 `isInBackStack()`，则会被压到 `CREATED` 而不是直接干掉——这就是「回退栈里的 Fragment 虽然 mRemoving 却还活着」的原因。
3. **`mDeferStart`（源自 `show/hide` + `mReorderingAllowed` 组合）会把状态夹在 `STOPPED`**，后面讲 show/hide 与懒加载时还会碰到。

### 2.1.1 三列对齐模型：Activity / FragmentManager / Fragment（白板背诵图）

> 上节的 `moveToState()` 是「一个 Fragment 的纵向状态推进」，这张图是把 **Activity、FragmentManager、Fragment 三条生命周期在同一时间轴上竖直对齐**，虚线表示「谁代谁调用」——面试白板画这张三列图就是完整答案。

```
  ACTIVITY                     FRAGMENT MANAGER                FRAGMENT
 ─────────────────────        ────────────────────────       ─────────────────────────
  onCreate() ───────────────► dispatchCreate() ────────────► onAttach()
                                                                  (INITIALIZING→CREATED: performCreate())
                                                                   onCreate() {retainInstance 才走}
  onAttachFragment() ◄── fragment reference sent
  onContentChanged()
  onStart() ────────────────► dispatchActivityCreated() ───► onCreateView()
                                                                   (CREATED→ACTIVITY_CREATED: performActivityCreated())
                                                                   onViewCreated()
                                                                   onActivityCreated()
                                                                   onViewStateRestored()
  onRestoreInstanceState() [条件]
  onPostCreate()
  onResume() ───────────────► dispatchResume() ───────────► onStart()
                                                                   (ACTIVITY_CREATED|STOPPED→STARTED: performStarted())
  onPostResume()                                                 onResume()
  onAttachedToWindow()                                           (STARTED→RESUMED: performResume())
  onPreparePanel() ◄── dispatchCreateOptionsMenu() ────────► onCreateOptionsMenu()
                   ◄── dispatchPrepareOptionsMenu() ───────► onPrepareOptionsMenu()
  [running] ◄── 用户返回经 onRestart() 回环                        [active]
  onUserInteraction() [条件]                                       onPause()
  onUserLeaveHint() [条件]                                        (RESUMED→STARTED: performPause())
                                                                  onSaveInstanceState() [条件]
  onPause() ─────────────────► dispatchPause() ─────────────► onStop()
                                                                  (STARTED→STOPPED: performStop())
  onSaveInstanceState()                                           onDestroyView()
  onStop() ──────────────────► dispatchStop() ──────────────► (STOPPED→ACTIVITY_CREATED: performDestroyView())
  onDestroy() ───────────────► dispatchDestroy() ───────────► onDestroy()
                                                                  (ACTIVITY_CREATED→CREATED: performDestroy())
  onRetainNonConfigurationInstance() [条件]                        onDetach()
                                                                  (CREATED→*)
```

**dispatch ↔ perform 映射表（顺序钥匙）**：Fragment 自己的回调从不自我触发，全是 FragmentManager 在状态迁移时代它调用。

| 宿主 Activity 回调 | FragmentManager 分发 | FragmentManager 内部 | Fragment 落地回调 | 状态迁移 |
| --- | --- | --- | --- | --- |
| `onCreate` 中 | `dispatchCreate()` | `performCreate()` | `onAttach` → `onCreate` | `INITIALIZING→CREATED` |
| `onStart` 后 | `dispatchActivityCreated()` | `performActivityCreated()` | `onCreateView`→`onViewCreated`→`onActivityCreated`→`onViewStateRestored` | `CREATED→ACTIVITY_CREATED` |
| `onResume` 附近 | `dispatchResume()` | `performStarted()` / `performResume()` | `onStart` → `onResume` | `→STARTED →RESUMED` |
| `onPause` | `dispatchPause()` | `performPause()` | `onPause` | `RESUMED→STARTED` |
| `onStop` | `dispatchStop()` | `performStop()` / `performDestroyView()` | `onSaveInstanceState`→`onStop`→`onDestroyView` | `→STOPPED →ACTIVITY_CREATED` |
| `onDestroy` | `dispatchDestroy()` | `performDestroy()` / `performDetach()` | `onDestroy` → `onDetach` | `ACTIVITY_CREATED→CREATED→*` |

三条从图上读出来、且必须脱口而出的洞察：

1. **`dispatchActivityCreated()` 全图只有一条连线，图注写死 "called only one time in the lifecycle, on first loop"**——这就是 `onActivityCreated` 只在**首次**加载走一次、后续视图重建不再走的源码级根因，也是它被废弃（API 28）的原因：把「每次都要做的视图初始化」写在这里必然出错，正确位置是每次视图重建都会走的 `onViewCreated`。
2. **`onStart` 的触发条件写作 `ACTIVITY_CREATED | STOPPED → STARTED`**：从「视图已创建」或「从 STOPPED」都能进入 STARTED。这正是 `hide/show`、后台回前台、`detach/attach` 重回时**只走 `onStart` 而不重建 View** 的机制来源——`STOPPED` 是 FragmentManager 独有的中间态（Activity 没有），它就是 `onDestroyView` 与 `onDestroy` 能被拆成两个独立状态迁移的原因。
3. **图例里的「条件回调」（虚线框）是排查"代码有时跑有时不跑"的第一现场**：`onRestoreInstanceState`、`onSaveInstanceState`、`onUserLeaveHint`、`onRetainNonConfigurationInstance`、`onAttach` 里的 `onCreate`（仅 `retainInstance`）都不是必然发生的。其中 `onUserLeaveHint()` 只在 `onUserInteraction()` 之后才可能触发——这是区分「用户主动按 Home」与「被来电/通知打断」的唯一手段。

> 与 2.3 节「super 前/后」现象的关系：`dispatchCreate()` 发生在 `super.onCreate()` 内部，所以 super 跑完 Fragment 已 attach+create；而 `dispatchActivityCreated()` 落在 `onStart` 阶段，所以 `super.onCreate()` 返回时 Fragment 视图还没建——这就是「super 后 Fragment 已 ACTIVITY_CREATED」与「视图在 onStart 后才建」两个看似矛盾结论的统一解释。

### 2.1.2 为什么 `onCreateView()` 里不能做耗时操作（三层原因）

`onCreateView` 在图上位于「宿主 `onStart` 之后、首帧呈现之前」的主线程窗口里，三层原因决定了它必须极薄：

1. **它是主线程 `LayoutInflater.inflate` 的直接调用点**——任何 I/O、网络请求、大图解码都直接阻塞 UI 线程，必然掉帧甚至 ANR。
2. **此刻 View 尚未附着 Window、尚未测量**（`onMeasure`/`onLayout` 都还没跑）。在这里做重计算，会连带推迟整个首帧的 measure/layout/draw，把"页面打开慢"全算在它头上。
3. **它会被反复调用**。配置变更、Fragment `detach/attach`、`hide/show` 后重建、`ViewPager`/`ViewPager2` 预加载与回收，都会再次走 `onCreateView`；而视图随 `onDestroyView` 被销毁，把数据加载写在这里 = 每次重建都重复请求 + 状态丢失。

正确分层（与图上那条 `onAttach→onCreate→onCreateView→onViewCreated→onActivityCreated→onViewStateRestored` 链一一对应）：

| 层 | 职责 | 放哪 |
| --- | --- | --- |
| 数据准备 | 读 `arguments`、初始化 ViewModel、拉数据 | `onCreate()`（对象级，只走一次）或 ViewModel |
| 视图创建 | 只做 `inflater.inflate(...)` 返回根 View，禁止别的 | `onCreateView()` |
| 视图初始化 | `findViewById`/ViewBinding、设 Adapter、注册监听、`observe(viewLifecycleOwner)` | `onViewCreated()`（`onActivityCreated` 已废弃，等价逻辑全合并到这里） |
| 视图释放 | 切断一切 View 引用：binding 置空、Adapter 置 null、Glide 清空目标 | `onDestroyView()` |

> 本质：`onCreateView ↔ onDestroyView` 是一对（管视图），`onCreate ↔ onDestroy` 是另一对（管对象）。视图的生命周期**短于**对象的生命周期，所有"Fragment 泄漏了一整棵 View 树"都源于没在 `onDestroyView` 这条边界上把引用切断。

**嵌套 Fragment 的递归规律**：子 Fragment 的 FragmentManager 由父 Fragment 通过 `getChildFragmentManager()` 提供，因此子 Fragment 的生命周期受父 Fragment 约束——父 Fragment 创建自己视图时才去恢复/创建子 Fragment 的视图，父 `onDestroyView` 时子 Fragment 跟着销毁视图。本图只画了 Activity→FragmentManager→Fragment 一层，嵌套相当于把「FRAGMENT」这一列再展开成一套新的三列子系统，**"宿主先行、视图与对象分离、dispatch 代调用"的规律在每一层都递归成立**。这也是嵌套两层以上时生命周期排查极其困难的根因（此外 `setRetainInstance(true)` 不能用在嵌套 Fragment 上，见第七章）。

```kotlin
class DemoFragment : Fragment() {
    // —— 对象生命周期（约 onCreate -> onDestroy，只走一次）——
    override fun onAttach(context: Context) { super.onAttach(context) }        // INITIALIZING->CREATED: performCreate()
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // 非视图数据：读 arguments、初始化 ViewModel；此处 getView() 必为 null
    }

    // —— 视图生命周期（约 onCreateView -> onDestroyView，可多次走）——
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, s: Bundle?): View {
        // CREATED->ACTIVITY_CREATED: performActivityCreated()
        return inflater.inflate(R.layout.fragment_demo, container, false)        // 只 inflate，禁止耗时
    }
    override fun onViewCreated(view: View, s: Bundle?) {
        super.onViewCreated(view, s)
        // findViewById / ViewBinding / Adapter / observe(viewLifecycleOwner) 都放这里
    }
    override fun onStart()  { super.onStart()  }   // ACTIVITY_CREATED | STOPPED -> STARTED: performStarted()
    override fun onResume() { super.onResume() }   // STARTED -> RESUMED: performResume()
    override fun onPause()  { super.onPause()  }   // RESUMED -> STARTED: performPause()
    override fun onStop()   { super.onStop()   }   // STARTED -> STOPPED: performStop()

    override fun onDestroyView() {                 // STOPPED -> ACTIVITY_CREATED: performDestroyView()
        super.onDestroyView()
        binding = null; recyclerView.adapter = null    // 必须在此切断所有 View 引用
    }
    override fun onDestroy() { super.onDestroy() }  // ACTIVITY_CREATED -> CREATED: performDestroy()
    override fun onDetach() { super.onDetach() }    // CREATED -> *，此后不应再访问 Activity
}
```

### 2.2 时序图一：首次启动（Activity 用事务添加 Fragment）

```
 用户        Activity           FragmentController   FragmentManagerImpl      Fragment
  |           |                        |                     |                   |
  |  启动     |                        |                     |                   |
  |---------->| onCreate(before super) |                     |                   |
  |           | onCreate(after super)  |                     |                   |
  |           |  super 内部会走         |                     |                   |
  |           |  mFragments.dispatch   |---->dispatchCreate-->|                   |
  |           |  (此时无 pending 事务)  |                     |                   |
  |           | setContentView(<frame>) |                     |                   |
  |           | onCreate(业务代码)      |                     |                   |
  |           |  beginTransaction()    |                     |  new BackStackRecord
  |           |  .add(container, f)    |                     |  fragment.mFragmentManager = mManager
  |           |  .commit()             |                     |  enqueueAction -> mPendingActions
  |           |                        |                     |  Handler.post(mExecCommit)
  |           |                        |                     |       （下一帧才跑）  |
  |           |                        |                     |--post-------------->|
  |           |                        |                     | execPendingActions |
  |           |                        |                     | executeOps()       |
  |           |                        |                     |--addFragment(f)--->|
  |           |                        |                     |                    |-- onAttach()
  |           |                        |                     |                    |-- onCreate()
  |           |                        |                     |  performCreateView |-- onCreateView()
  |           |                        |                     |  container.addView |-- onViewCreated()
  |           |                        |                     | performActivityCr |-- onActivityCreated()
  |           |                        |                     | moveToState(RESUMED)|-- onStart()
  |           |                        |                     |                    |-- onResume()
  |           | onStart                |                     |                    |
  |           | onResume               |                     |                    |
  |<----------| 界面可见                                                          |
```

### 2.3 时序图二：**重建**（旋转 / 内存重启）——最容易答错的一段

关键点：**`super.onCreate()` 内部会触发 `FragmentController.dispatchCreate()`，从而先跑 Fragment 的 `onAttach`/`onCreate`**。所以你用 `before/after super` 打印，会得到这样的真实现象：

```
  Activity                FragmentManagerImpl          Fragment
  ---------------------------------------------------------------
  onCreate(before super)      （还没做任何事）
        |
        |  super.onCreate(savedInstanceState)   <-- 关键在这里
        |     mFragments.dispatchCreate()
        |
        |                      onAttach
        |                      onCreate        <-- Fragment 已经走到 onCreate 了
        |                      onViewCreated
        |                      onActivityCreated
        |                      onStart
        |
  onCreate(after super)     （业务代码才开始，此时 Fragment 已 ACTIVITY_CREATED）
        |
        |  （你在这里 new 一个 Fragment 并 commit，就会造成"重复添加/重叠"）
        |
  onStart(before super)
  onStart / onResume
        |
                              onStart -> onResume
```

销毁方向同样是「Fragment 先于 Activity」：

```
  onCreate(before super)
  onPause(before super)  ->  Fragment.onPause   -> Activity.onPause
  onStop(before super)   ->  Fragment.onStop    -> Activity.onStop
  onDestroy(before super)->  Fragment.onDestroyView -> onDestroy -> onDetach
                          ->  Activity.onDestroy
```

> **结论（可直接背）**：`super.xxx()` 之前，Fragment 完全没有动；`super.onCreate()` 之后、业务代码之前，Fragment 已经跑到 `onActivityCreated()`；`super.onDestroy()` 里，Fragment 已经全部走完 `onDestroyView/onDestroy/onDetach`。

### 2.4 生命周期方法能力对照表

| 回调 | 执行的源码动作 | 能否 `getActivity()` | 能否操作 View | 典型可做的事 |
| --- | --- | --- | --- | --- |
| `onInflate` | 仅 xml `<fragment>` 时由 inflation 调用 | 否 | 否 | 读自定义 attribute |
| `onAttach(context)` | `f.onAttach(mHost.getContext())`，随后 `onAttachFragment` | **能（但还没 View）** | 否 | 拿到宿主接口、注入依赖（Dagger 场景） |
| `onCreate` | `performCreate()` | 能 | 否（View 未创建） | 非 UI 初始化、原始数据类型恢复 |
| `onCreateView` | `performCreateView()`，返回 View 后 `container.addView` | 能 | **创建** View | inflate 布局 |
| `onViewCreated` | `onViewCreated(view, savedInstanceState)`，之后 `dispatchOnFragmentViewCreated` | 能 | **能** | 注册 View 监听、RecyclerView 初始化 |
| `onActivityCreated` | `performActivityCreated()`，之后 `restoreViewState` | 能 | 能 | 依赖 Activity 已就绪的逻辑、暴露给外部的 View 找引用 |
| `onStart` / `onResume` | 与 Activity 同步 | 能 | 能 | 开始动画 / 拉数据 |
| `onPause` / `onStop` | 与 Activity 同步 | 能 | 能 | 暂停动画 / 保存瞬时状态 |
| `onDestroyView` | `performDestroyView()` + `removeView`，`mView=null` | 能 | **否（View 已销毁）** | 必须在这里解绑 ViewBinding / Glide |
| `onDestroy` | `performDestroy()` | 能 | 否 | 释放非 View 资源 |
| `onDetach` | `performDetach()`，`mHost=null` | **否（已置空）** | 否 | 彻底解绑，**绝不能持有 Activity/Context** |

### 2.5 关键代码：把"super 前后"打出来，一眼看清顺序

```java
public abstract class BaseActivity extends AppCompatActivity {

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        // ① 先初始化容器/依赖（Dagger、Presenter），必须在 super 之前
        initialize(savedInstanceState);
        Log.d("Lifecycle", "Activity onCreate before super");
        // ② super 会触发 FragmentController.dispatchCreate()，把上次的 Fragment 恢复出来
        super.onCreate(savedInstanceState);
        Log.d("Lifecycle", "Activity onCreate after super");
        // ③ 业务：setContentView / ButterKnife / setupView
        setContentView(layoutId());
        ButterKnife.bind(this);
        setupView(savedInstanceState);
    }

    private void initialize(Bundle savedInstanceState) {
        // 在 super 之前初始化 Fragment 需要的 Activity 级依赖，
        // 否则重建时 super 里 Fragment 的 onAttach/onCreate 就已经跑过了，
        // 依赖还没注入 -> NPE
        InjectHelper.getActivityComponent(this, MainComponent.class)
                .userCenterComponent().inject(this);
    }
}
```

```java
public abstract class BaseFragment extends Fragment {

    private static final String TAG = "Lifecycle";

    @Override
    public void onAttach(@NonNull Context context) {
        Log.d(TAG, "onAttach before super");
        super.onAttach(context);
        Log.d(TAG, "onAttach after super");
    }

    @Override
    public void onCreate(@Nullable Bundle savedInstanceState) {
        Log.d(TAG, "onCreate before super, savedInstanceState=" + savedInstanceState);
        super.onCreate(savedInstanceState);
        Log.d(TAG, "onCreate after super");
    }

    @Override
    public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);
        // 从这里开始 getView()/findViewById 是安全的
    }

    @Override
    public void onDestroyView() {
        // 必须清理一切和 View 相关的引用
        binding = null;
        unbinder.unbind();
        super.onDestroyView();
    }
}
```

### 2.6 生命周期回调的"三套观察者"注意点

| 观察者 | 注册方式 | 触发点 | 递归行为 | 适用 |
| --- | --- | --- | --- | --- |
| `ActivityLifecycleCallbacks` | `Application.registerActivityLifecycleCallbacks` | Activity 各级回调 | 无 | 全局埋点、Dagger 自动注入 |
| `FragmentLifecycleCallbacks` | `supportFragmentManager.registerFragmentLifecycleCallbacks(cb, recursive)` | `dispatchOnFragmentXxx` | `recursive=true` 时会向上递归到父 FragmentManager | 全局注入、统一打点 |
| `onAttachFragment` | 覆写 Activity 的 `onAttachFragment(Fragment)` | `mHost.onAttachFragment(f)` 或 `父Fragment.onAttachFragment(f)` | 父 Fragment 优先 | 想统一拦截"某个 Fragment 被 attach"的场景 |

> 注意 "`super` 之前/之后" 的顺序对观察者也成立：`onFragmentAttached` 是在 Fragment 自己的 `onAttach()` **之后**才 dispatch 的，所以**不要在 Fragment 的 `onAttach()` 里使用被注入的对象**（比如 Dagger 注入的 ViewModel），要挪到 `onViewCreated` 或 `onActivityCreated`。

### 2.7 两个 LifecycleOwner 与 repeatOnLifecycle：对象生命周期 vs 视图生命周期

Fragment 是唯一拥有**两个** `LifecycleOwner` 的组件，这是 2.1 节那对 `onCreate~onDestroy`（对象）与 `onCreateView~onDestroyView`（视图）在 API 层的直接投射：

| Owner | 对应生命周期 | 何时 destroyed | 该观察什么 |
| --- | --- | --- | --- |
| `fragment.lifecycle` | 对象级：`onCreate` → `onDestroy` | `onDestroy()` 后 | 与 View 无关的数据、导航、非 UI 状态 |
| `fragment.viewLifecycleOwner` | 视图级：`onCreateView` → `onDestroyView` | **每次**视图销毁（`onDestroyView()`） | **一切**与 View 有关的：Adapter、UI 事件、把 State 渲染到列表 |

**用错必崩**：拿 `fragment.lifecycleScope` 收集数据流并 `render()` 到 View，`onDestroyView` 后视图已销毁、`binding` 已置 null，但收集仍在跑 → 回调触达已销毁视图，抛 `NullPointerException` / `IllegalStateException`。规则只有一条：**视图相关的观察一律绑 `viewLifecycleOwner`**。

现代 Flow 收集不要再手写 `onStart` 订阅 / `onStop` 取消，用 `repeatOnLifecycle`（语义等价于"进入 STARTED 才收、离开 STARTED 自动取消"，且与 View 生命周期对齐）：

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    viewLifecycleOwner.lifecycleScope.launch {
        viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            viewModel.uiState.collect { state -> render(state) }   // 后台/视图销毁时自动停
        }
    }
}
// 等价的 Flow 终端运算符写法：
//   viewModel.uiState.flowWithLifecycle(viewLifecycleOwner.lifecycle, Lifecycle.State.STARTED)
//                    .onEach { render(it) }.launchIn(viewLifecycleOwner.lifecycleScope)
```

- LiveData 时代的等价物就是 `viewModel.data.observe(viewLifecycleOwner) { ... }`——本文件其余章节所有 `observe(viewLifecycleOwner)` 都遵循同一原则。
- `Lifecycle.State` 与 FragmentManager 状态常量的对应：`INITIALIZED/CREATED/STARTED/RESUMED/DESTROYED` 对应 `CREATED/ACTIVITY_CREATED·STOPPED/STARTED/RESUMED`（少了中间态 `ACTIVITY_CREATED`、`STOPPED`，因为对外只需表达"可见/可交互"两档）。
- 可见性懒加载的现代替代：用 `setMaxLifecycle(fragment, Lifecycle.State.RESUMED)` 限定 Fragment 能到达的最高 Lifecycle 状态，配合 `lifecycle.currentState` 判断是否可见，取代手写 `onHiddenChanged`/`getUserVisibleHint`（见第八章懒加载）。

---

## 三、状态保存与恢复：根因、链路与"状态丢失"

### 3.1 三种"状态"，别混为一谈

| 状态类别 | 存哪里 | 谁负责 | 恢复时机 | 生命周期 |
| --- | --- | --- | --- | --- |
| `getArguments()` 的 Bundle | 存 Activity 的保存 Bundle（`FRAGMENTS_TAG` 下） | 由系统自动持久化 | Fragment 重建时原样返回 | **跨配置改变 + 跨进程死亡** |
| `savedInstanceState`（Fragment 自身） | FragmentManager 收集进 Activity 的 outState | `performSaveInstanceState` | `onCreate` / `onCreateView` / `onViewCreated` / `onActivityCreated` 的入参 | 同上 |
| View 的层级状态（EditText 文本等） | `saveFragmentViewState()` 存进 `mSavedViewState` | FragmentManager | `restoreViewState()` | 同上 |

**三条铁律**：

1. `getArguments()` 与 `savedInstanceState` **不是一回事**。前者是你主动塞的初始化参数，后者是系统帮你存的运行时状态。`onActivityCreated` 里拿到的 `savedInstanceState` **一般就是 null**，除非你真的存过。
2. 即使你什么都没存，**Fragment 重建时回调进来的 Bundle 也不是 null**（内部有默认状态包），所以永远用 `if (savedInstanceState != null)` 做保护。
3. Fragment 状态**依托于它所关联的 Activity**：Activity 通过 `onSaveInstanceState` 保存，如果 Activity 已经保存完状态，你再去 commit 一个事务，Fragment 的新状态就无处存放 → 系统直接抛 `IllegalStateException`。

### 3.2 状态保存链路（源码视角）

```
 Activity.onPause / onStop 前（ActivityLifecycleCallbacks.onActivitySaveInstanceState）
        |
        v
 Activity.onSaveInstanceState(outState)
        |
        v
 FragmentController / FragmentManagerImpl.saveAllState(outState)
        |
        +-- ① 遍历 mAdded：f.performSaveInstanceState(outState)
        |        -> Fragment.onSaveInstanceState(bundle)     <-- 你重写这个方法
        |        -> bundle 会被写进 outState
        |
        +-- ② mSavedViewState：saveFragmentViewState(f)
        |        -> 遍历 f.mView 的子 View，调用 View.onSaveInstanceState()
        |        -> 结果存 f.mSavedViewState
        |
        +-- ③ 回退栈：saveFragmentBackStackState(outState)  -> 每个 BackStackRecord 记入
        |
        +-- ④ Fragment 的 arguments 也一并落盘
        v
 系统持久化 outState（配置改变走新进程；进程死亡走 SavedState/磁盘）
        |
        v
 Activity 重建 -> onCreate(bundle) -> super 内部 dispatchCreate
        |
        v
 FragmentManagerImpl.restoreAllState(bundle, ...)
        -> mSavedFragmentState 被塞回每个 Fragment
        -> moveToState 时 performCreate / performActivityCreated / restoreViewState 依次还原
```

### 3.3 `commit` / `commitAllowingStateLoss` 的时间窗口（Honeycomb 前后）

Fragment 状态保存依赖 Activity 的 `onSaveInstanceState` 时机，而这个时机在 Honeycomb（3.0）前后不一样：

| 维度 | Honeycomb 之前（< 3.0） | Honeycomb 之后（>= 3.0） |
| --- | --- | --- |
| `onPause()` 后 Activity 能否被杀 | NO | NO |
| `onStop()` 后 Activity 能否被杀 | YES | NO |
| `onSaveInstanceState()` 保证在什么之前 | `onPause()` | `onStop()` |

于是 support/AndroidX 的行为矩阵：

| 提交时机 | Honeycomb 之前 | Honeycomb 之后 | 后果 |
| --- | --- | --- | --- |
| `onPause()` 之前 commit | OK | OK | 安全 |
| `onPause()` ~ `onStop()` 之间 commit | STATE LOSS | OK | 老系统静默丢状态 |
| `onStop()` 之后 commit | 抛 `IllegalStateException` | 抛 `IllegalStateException` | 直接崩 |

**完整堆栈**：

```
java.lang.IllegalStateException: Can not perform this action after onSaveInstanceState
    at android.support.v4.app.FragmentManagerImpl.checkStateLoss(FragmentManager.java:1341)
    at android.support.v4.app.FragmentManagerImpl.enqueueAction(FragmentManager.java:1352)
    at android.support.v4.app.BackStackRecord.commitInternal(BackStackRecord.java:595)
    at android.support.v4.app.BackStackRecord.commit(BackStackRecord.java:574)
```

**根因一句话**：`checkStateLoss()` 发现 `mStateSaved`（ Activity 已保存过状态）为 true，又发现这次 commit `allowStateLoss=false`，就抛异常。**这是"宁可崩也不要静默丢状态"的设计选择**——让你在开发期就暴露 bug。

### 3.4 关键代码：三种正确姿势 + 一个兜底

```java
public class MainActivity extends AppCompatActivity {

    private boolean mReturningWithResult = false;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        // ① 最安全：只在 onCreate 里 commit（此时还没保存过状态）
        if (savedInstanceState == null) {
            getSupportFragmentManager().beginTransaction()
                    .replace(R.id.container, MainFragment.newInstance())
                    .commit();
        }
    }

    // ② onPostResume / onResumeFragments 也安全（状态已保存完）
    @Override
    protected void onPostResume() {
        super.onPostResume();
        if (mReturningWithResult) {
            // ③ onActivityResult 之后 commit 的推荐写法：打标记 + 挪到 onPostResume
            getSupportFragmentManager().beginTransaction()
                    .add(R.id.container, ResultFragment.newInstance())
                    .commit();
            mReturningWithResult = false;
        }
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        mReturningWithResult = true;   // 在 onActivityResult 里只打标记，不直接 commit
    }
}
```

```java
public class MyFragment extends Fragment {

    public static MyFragment newInstance(String cityName) {
        Bundle args = new Bundle();
        args.putString("city_name", cityName);   // 参数跨进程保存，必须是 Parcelable/String 等
        MyFragment f = new MyFragment();
        f.setArguments(args);                    // 必须在 onAttach 之前（构造函数之后）设置
        return f;
    }

    @Override
    public void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // arguments 与 savedInstanceState 的区别在这里一目了然
        String city = requireArguments().getString("city_name");
        Log.d("MyFragment", "city=" + city + ", savedInstanceState=" + savedInstanceState);
    }

    @Override
    public void onSaveInstanceState(@NonNull Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putInt("scroll_pos", mScrollPos);   // 保存自己的运行时状态
    }

    @Override
    public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);
        if (savedInstanceState != null) {            // 即使没存过，这里也可能非 null
            mScrollPos = savedInstanceState.getInt("scroll_pos");
        }
    }
}
```

> **`setArguments` 必须在 Fragment 被 attach 之前调用**（`onAttach` 之后设置会抛 `IllegalStateException: Fragment already active`）。因为 arguments 是随 Bundle 跨进程持久化的，重建时系统靠它把参数还原回来——这就是"Fragment 一定要有无参构造 + 参数走 Bundle"的原因。

---

## 四、事务提交链路：异步提交与那些"必崩"的场景

### 4.1 从 `commit()` 到 Fragment 真正跑起来的完整链路

```
 commit()  (BackStackRecord)
    |
    |  mCommitted 已在？ -> throw IllegalStateException("commit already called")
    v
 commitInternal(false)
    |
    |  addToBackStack() 过？ -> mIndex = allocBackStackIndex(this)   否则 mIndex = -1
    v
 FragmentManagerImpl.enqueueAction(this, allowStateLoss)
    |
    |  allowStateLoss == false -> checkStateLoss()   <-- 状态已保存就抛异常
    v
 synchronized (this) {
    mPendingActions.add(action);      // 只是入队
    scheduleCommit();
 }
    |
    v
 scheduleCommit():  mHost.getHandler().removeCallbacks(mExecCommit);
                    mHost.getHandler().post(mExecCommit);   // 主线程 Handler，下一帧才跑
    |
    v
 Runnable mExecCommit -> execPendingActions()
    |
    |  ensureExecReady(true)  (必须在主线程 / 检测是否 destroyed)
    |  while (generateOpsForPendingActions(mTmpRecords, mTmpIsPop)) { ... }
    v
 removeRedundantOperationsAndExecute(records, isRecordPop)
    |   ├─ executePostponedTransaction()
    |   ├─ 按 "是否允许 reorder" 与 "是否 pop" 把队列切段
    |   └─ executeOpsTogether(...) 每段批量处理
    |          ├─ record.expandOps(mTmpAddedFragments, oldPrimaryNav)   // 事务优化：replace 变 add/remove
    |          ├─ FragmentTransition.startTransitions(...)
    |          └─ executeOps(records, isRecordPop, startIndex, endIndex)
    |                 ├─ isPop ? bumpBackStackNesting(-1) + executePopOps()
    |                 │        : bumpBackStackNesting(+1) + executeOps()
    |                 └─ 每个 Op -> mManager.addFragment/removeFragment/detachFragment/...
    |          └─ moveToState(mCurState, true)   // 最后统一把生命周期和 Activity 对齐
    v
 doPendingDeferredStart() / burpActive()
```

**三个必记行为**：

1. **事务不是同步的**：`commit()` 只是把 `BackStackRecord` 放进 `mPendingActions` 并 post 一个 Runnable。所以 `commit()` 之后立刻 `isAdded()` 仍是 `false`，`getFragmentManager().findFragmentByTag()` 也还找不到（除非还没开始）。
2. **事务会被优化**：`expandOps()` 会在执行前把 `replace` "展开"成真正的 `remove + add`，比如 `A.replace(container, B)` 中如果容器里已经有一个 Fragment C，就会变成 `remove(C) + add(B)`。同一个 Fragment 已经 added 时，`replace` 会被直接删掉这个 Op。
3. **多个事务会分批执行**：`removeRedundantOperationsAndExecute` 按 `mReorderingAllowed` 与是否 pop 切段批跑，所以「先 pop 再 add」这种组合如果不用 `popBackStackImmediate`，顺序可能错乱出现重影。

### 4.2 五种提交方式对比

| 方法 | 是否异步 | 是否允许状态丢失 | 是否可加回退栈 | 适用 |
| --- | --- | --- | --- | --- |
| `commit()` | **是**（post 到主线程队列） | 否（可能抛 `IllegalStateException`） | 是 | 绝大多数场景，放在 `onCreate`/`onPostResume` |
| `commitAllowingStateLoss()` | 是 | **是** | 是 | 兜底，例如异步回调、BroadcastReceiver 里无法控制的时机 |
| `commitNow()` | **否**（立即执行 `execPendingActions` 直到本次） | 否 | **否**（无法加入回退栈） | 需要立刻同步生效、不需要返回栈的场景 |
| `commitNowAllowingStateLoss()` | 否 | 是 | 否 | 兜底 + 立即生效 |
| `popBackStack()` / `popBackStackImmediate()` | 前者异步 / 后者**立即** | 前者会 checkStateLoss | — | 出栈；需要"出栈后马上 add"必须用 Immediate 版 |

> **`commitNow()` 的限制（面试常问）**：`commitNow()` 不允许 `addToBackStack`，否则抛 `IllegalStateException`；而且它不保证其他 pending 事务的执行顺序，与已有 pending 事务混用容易出问题，源码里给的替代方案是把它改成 `commit()` + `executePendingTransactions()`。

### 4.3 关键代码：让"伪同步"变成真的同步

```java
public class FragmentOpener {

    /**
     * 方案一：commitNow() —— 立即执行，同步拿到 Fragment
     * 注意：不能 addToBackStack
     */
    public static void addNow(FragmentActivity activity, int containerId, Fragment f, String tag) {
        activity.getSupportFragmentManager().beginTransaction()
                .replace(containerId, f, tag)
                .commitNow();
        // 这里返回的 f 已经 onAttach/onCreate/onCreateView 跑完了（但 View 可能还没 measure）
        f.getView() != null;   // 已经能拿到 View
    }

    /**
     * 方案二：commit() + executePendingTransactions() —— 保持可回退栈
     */
    public static void addKeepBackStack(FragmentActivity activity, int containerId, Fragment f, String tag) {
        activity.getSupportFragmentManager().beginTransaction()
                .replace(containerId, f, tag)
                .addToBackStack(tag)
                .commit();
        activity.getSupportFragmentManager().executePendingTransactions();
        // 同步执行完了，但整个队列里前面的事务也一起跑了
    }

    /**
     * 方案三（Glide 的做法）：在 commit 前把 Fragment 放进缓存，commit 后 post 一个消息再移除，
     * 用来解决 "commit 之后立刻 remove，结果被 remove 的是还没 add 上的空壳" 这类竞态。
     */
    private final Set<Fragment> mPendingRemove = new HashSet<>();

    public void safeRemove(FragmentActivity activity, Fragment f) {
        mPendingRemove.add(f);
        activity.getSupportFragmentManager().beginTransaction()
                .remove(f)
                .commitAllowingStateLoss();   // 异步回调场景兜底
        new Handler(Looper.getMainLooper()).post(() -> mPendingRemove.remove(f));
    }

    public boolean isSafeRemove(Fragment f) {
        return mPendingRemove.contains(f);   // 用"自己记账"的方式绕开 isAdded 的时序陷阱
    }
}
```

```java
/**
 * 常规安全提交封装：本身就是同步调用点时不丢状态，异步回调时用 AllowingStateLoss。
 */
public final class FragmentTransactionGuard {

    public static void commitSafely(FragmentManager fm, FragmentTransaction tx) {
        try {
            tx.commit();
        } catch (IllegalStateException e) {
            // 通常是 Already saved state / already called
            tx.commitAllowingStateLoss();
        }
    }

    public static void commitNowSafely(FragmentManager fm, FragmentTransaction tx) {
        try {
            tx.commitNow();
        } catch (IllegalStateException e) {
            tx.commitNowAllowingStateLoss();
        }
    }
}
```

---

## 五、返回栈：`addToBackStack` 与 `popBackStack` 家族

### 5.1 回退栈的真实形态

`addToBackStack` 只是给这个 `BackStackRecord` 打了个标记（`mAddToBackStack = true`），commit 时走 `allocBackStackIndex` 分配一个 `mIndex`，并记录一份"可逆操作集"：

```
 Activity 的 FragmentManagerImpl
        |
        | 持有 ArrayList<BackStackRecord> mBackStack
        v
    ------------------------------------------------------------
    | index 3 | index 2 | index 1 | index 0 |           栈顶在右
    |  :D     |  :C     |  :B     |  :A     |
    ------------------------------------------------------------
       ^                                        ^
       popBackStack() 从这里出                    最早压入
```

**任何一次 `addToBackStack` 的 commit，其"所有 Op 的逆操作"都会作为一个整体入栈**。例如一个 `replace(A, B).addToBackStack()`，出栈时执行的是 `B` 的逆（把 B 还原/移除）+ `A` 的还原（重新创建视图），而不是简单地 pop 一个 Fragment。

### 5.2 popBackStack 家族对比

| 方法 | 语义 | 是否立即 | 典型坑 |
| --- | --- | --- | --- |
| `popBackStack()` | 弹出栈顶（一个事务） | 否，入 pending 队列 | 后面紧跟的 add 可能插队 |
| `popBackStack(String name, int flags)` | 弹出到名为 name 的事务之后 | 否 | `name` 是 `addToBackStack` 传的字符串 |
| `popBackStack(int id, int flags)` | 同上，用 `BackStackEntry.getId()` | 否 | **传 0 表示全部出栈**（不是"第 0 个"） |
| `popBackStackImmediate()` | 立即弹出栈顶 | **是** | 只能在主线程调用 |
| `popBackStackImmediate(String name, int flags)` | 立即弹出到指定位置 | **是** | 立即执行时后面再 add 就顺序正确 |
| `popBackStackImmediate(int id, int flags)` | 同上 | **是** | 同上 |
| `POP_BACK_STACK_INCLUSIVE` | flags：把 `name`/`id` **所指的那个事务也一起弹掉** | — | 传 0 表示全部出栈（含全部）或不带 flag 时 0 是"全部"的语义源 |

### 5.3 `getFragments()` 里为什么有 null

`FragmentManager.getFragments()` 返回的是 **被 manage 的 Fragment 列表（可能含 null 洞位）**，它和回退栈 `getBackStackEntryCount()` 是两套东西：

```
 mAdded / mFragments（FragmentManagerImpl）      mBackStack（回退栈）
   [ Opt1Fragment ]                                id=0  (replace A->B)
   [ Opt2Fragment ]                                id=1  (replace B->C)
   [    null      ]   <-- 出栈后留下的洞位          id=2
   [    null      ]                                id=3

 getFragments().size() = 4（其中 2 个 null）
 getBackStackEntryCount() = 2
```

**因此遍历 `getFragments()` 必须判空**，否则 `NullPointerException` 是必然的。

### 5.4 关键代码：出栈后立即接力 add（面试常考的"重影"修复）

```java
public class ContainerActivity extends AppCompatActivity {

    private static final String TAG_A = "A";
    private static final String TAG_B = "B";

    public void goB() {
        getSupportFragmentManager().beginTransaction()
                .replace(R.id.container, BAFragment.newInstance(), TAG_A)
                .addToBackStack(TAG_A)
                .commit();
    }

    public void goC() {
        FragmentManager fm = getSupportFragmentManager();
        // 关键：出栈 + 立即 add 同一个事务里做，或者用 Immediate 版把出栈立刻跑掉
        fm.popBackStackImmediate(TAG_A, 0);

        fm.beginTransaction()
                .replace(R.id.container, BCFragment.newInstance(), TAG_B)
                .addToBackStack(TAG_B)
                .commit();

        // 反例（会重影）：popBackStack() 只是入队，紧接着的 replace 可能与之"合并优化"，
        // 导致 A 与 C 同屏显示了一瞬间
        // fm.popBackStack(TAG_A, 0);
        // fm.beginTransaction().replace(R.id.container, BCFragment.newInstance(), TAG_B).commit();
    }

    /** 重建后恢复：用 tag 找回，而不是无脑 new */
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_container);
        if (savedInstanceState == null) {
            getSupportFragmentManager().beginTransaction()
                    .replace(R.id.container, AFragment.newInstance(), TAG_A)
                    .commit();
        }
    }

    /** 判断栈里还剩几个 */
    public int stackDepth() {
        return getSupportFragmentManager().getBackStackEntryCount();
    }

    public boolean stackHas(String name) {
        FragmentManager fm = getSupportFragmentManager();
        for (int i = 0; i < fm.getBackStackEntryCount(); i++) {
            if (name.equals(fm.getBackStackEntryAt(i).getName())) return true;
        }
        return false;
    }

    /** getFragments 里的 null 洞位处理 */
    public void dumpFragments() {
        List<Fragment> list = getSupportFragmentManager().getFragments();
        for (Fragment f : list) {
            if (f == null) continue;      // 必须判空
            Log.d("ContainerActivity", "fragment -> " + f);
        }
    }
}
```

> **`remove` 对回退栈里的 Fragment 无效**：`remove` 只销毁视图（`onPause/onStop/onDestroyView`），Fragment 仍在栈里；只有 `popBackStack` 才是真正的"出栈"。而被 `replace` 掉的、未入栈的 Fragment，在出栈后会自动**重建视图**。

### 5.5 回退栈的四个实战结论

| 场景 | 推荐做法 | 原因 |
| --- | --- | --- |
| Tab 切换要不要进回退栈 | 通常**不进**（用 show/hide 或 `setMaxLifecycle`） | 进栈后返回键会一层层退，体验割裂 |
| 页面栈（详情页 A→B→C） | 用 `replace` + `addToBackStack` | 返回键逐层返回符合直觉 |
| "出栈后立即 add 新的" | `popBackStackImmediate` | 顺序确定，不会重影 |
| 想保存 Fragment 的 View 不被重建 | 用 show/hide，别用 replace/detach | replace/detach 会走 `onDestroyView`，UI 重建代价高 |

---

## 六、Fragment 与 View 的 attach / detach 时序

### 6.1 七种操作各自的生命周期印迹

```
【A】add(f)   —— 视图与 Fragment 一起创建
    f.onAttach
    f.onCreate
    f.onCreateView
    f.onViewCreated
    f.onActivityCreated
    f.onStart
    f.onResume

【B】replace(container, f) —— 目标容器里旧的先走完，新的再起来
    旧 f.onPause -> onStop -> onDestroyView        （如果你用了 replace 到同一容器）
                                                   （旧 f.onDestroy -> onDetach（若未 addToBackStack））
    新 f.onAttach -> onCreate -> onCreateView
    f.onViewCreated -> onActivityCreated -> onStart -> onResume

【C】remove(f) —— 彻底移除
    f.onPause -> onStop -> onDestroyView -> onDestroy -> onDetach
    （若 f 在 backStack 中：只走到 onDestroyView，对象仍留着）

【D】detach(f) —— 只拆视图，不解绑 Activity
    f.onPause -> onStop -> onDestroyView
    *** detach 之后 f 的 onStart/onResume/onPause/onStop 不再与 Activity 同步 ***

【E】attach(f) —— detach 的逆操作，重建视图
    f.onCreateView
    f.onViewCreated -> onActivityCreated -> onStart -> onResume

【F】show(f) / hide(f) —— 完全不走生命周期
    （不改 mState，只是改 View 的 visibility / mHidden 标记）
    f.onHiddenChanged(false)   // show 时
    f.onHiddenChanged(true)    // hide 时

【G】replace + addToBackStack：被 replace 的旧 Fragment 出栈后自动重建视图
    出栈时：旧 f.onCreateView -> onViewCreated -> onActivityCreated -> onStart -> onResume
```

### 6.2 七种操作横向对比

| 操作 | 是否销毁 View | 是否销毁 Fragment 对象 | 是否回退栈可用 | 是否触发 `onHiddenChanged` | 是否走生命周期 | 内存占用 |
| --- | --- | --- | --- | --- | --- | --- |
| `add` | 创建 | 否 | 可 | 否 | 是 | 中 |
| `replace` | 销毁旧的 + 创建新的 | 旧的可能销毁 | 可 | 否 | 是 | 中高 |
| `remove` | 销毁 | 销毁（不在栈时） | 只能用 popBackStack 撤销 | 否 | 是 | 低 |
| `detach` | **销毁 View** | **保留对象** | 可 | 否 | 是（停在 onDestroyView） | 低（只留对象） |
| `attach` | 重建 View | — | — | 否 | 是（从 onCreateView 开始） | 中 |
| `hide` | 仅 setVisibility(GONE) | 保留 | 可 | **是** | **否** | 高（View 还在内存） |
| `show` | 恢复可见 | — | — | **是** | **否** | — |

### 6.3 `hide`/`show` 与 `onHiddenChanged` 的三个坑

1. `onHiddenChanged(boolean hidden)` **只在 show/hide 时回调**，`add`、`replace`、重建都不会回调它。所以别把"是否可见"的判断全押在它身上。
2. 内存重启后，**Fragment 的 hide 状态在旧版 support 里记不住**（Support 24 之后修好了，但老工程/嵌套 Fragment 仍可能复现），所有 Fragment 都以 show 状态被创建 → 界面重叠。
3. 多层级 Tab 场景的正确恢复姿势：重建后先 `findFragmentByTag` 找回，再根据自己 `saveInstanceState` 存的"当前选中下标"手动 `hide` 其余的、只显示最顶层那个。

### 6.4 关键代码：show/hide 版多 Tab 且能扛住内存重启

```java
public class MainTabActivity extends AppCompatActivity {

    private static final String KEY_CURRENT_TAB = "current_tab";
    private int mCurrentTab = 0;

    private final String[] TAGS = {"home", "discover", "mine"};

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main_tab);

        if (savedInstanceState == null) {
            for (int i = 0; i < TAGS.length; i++) {
                getSupportFragmentManager().beginTransaction()
                        .add(R.id.tab_container, TabFragment.newInstance(i), TAGS[i])
                        .commit();
            }
            // 第一次进来：只显示第一个
            getSupportFragmentManager().beginTransaction()
                    .hide(getSupportFragmentManager().findFragmentByTag(TAGS[1]))
                    .hide(getSupportFragmentManager().findFragmentByTag(TAGS[2]))
                    .show(getSupportFragmentManager().findFragmentByTag(TAGS[0]))
                    .commit();
        } else {
            // 内存重启：从保存的状态恢复（而不是假设都是 show）
            mCurrentTab = savedInstanceState.getInt(KEY_CURRENT_TAB, 0);
            FragmentManager fm = getSupportFragmentManager();
            for (int i = 0; i < TAGS.length; i++) {
                Fragment f = fm.findFragmentByTag(TAGS[i]);
                if (f == null) continue;                 // 洞位/未创建，别崩
                if (i == mCurrentTab) {
                    fm.beginTransaction().show(f).commit();
                } else {
                    fm.beginTransaction().hide(f).commit();
                }
            }
        }
    }

    @Override
    protected void onSaveInstanceState(@NonNull Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putInt(KEY_CURRENT_TAB, mCurrentTab);
    }

    public void switchTab(int index) {
        if (index == mCurrentTab) return;
        FragmentManager fm = getSupportFragmentManager();
        Fragment old = fm.findFragmentByTag(TAGS[mCurrentTab]);
        Fragment next = fm.findFragmentByTag(TAGS[index]);
        if (next == null) return;

        mCurrentTab = index;
        fm.beginTransaction()
                .hide(old)
                .show(next)
                .commitNow();       // Tab 切换要求立刻生效，用 commitNow
    }
}
```

```java
public class TabFragment extends Fragment {

    public static TabFragment newInstance(int index) {
        Bundle args = new Bundle();
        args.putInt("index", index);
        TabFragment f = new TabFragment();
        f.setArguments(args);
        return f;
    }

    @Override
    public void onHiddenChanged(boolean hidden) {
        super.onHiddenChanged(hidden);
        if (hidden) {
            // 切走了：暂停视频 / 停掉轮询 / 收起软键盘
        } else {
            // 切回来了：恢复
        }
    }
}
```

---

## 七、`setRetainInstance`：被废弃的"救命稻草"

### 7.1 原理与生命周期缺口

`setRetainInstance(true)` 让 Fragment 在 Activity 重建时**跳过 `onDestroy` / `onCreate`**：

```
 正常重建：   onAttach -> onCreate -> ... -> onDestroyView -> onDestroy -> onDetach
              （重建后 new 一个，onCreate 再跑一遍）

 setRetainInstance(true) 重建：
                        <-- 跳过 onDestroy/onDestroyView/onDetach 之后的部分 -->
              onAttach -> onCreate ...
              （跳过 onCreate 之前的部分，mRetaining 期间 Fragment 实例被 retainNonConfig() 收集）

 源码约束 1：if (retain && mParentFragment != null) throw new IllegalStateException("Can't retain fragements that are nested in other fragments");
 源码约束 2：setRetainInstance 与 addToBackStack 不能同时使用
 源码约束 3：必须在 onCreate 之前/之中调用才有效，setInitialSavedState 不能在 attach 后调
```

```
 时间轴
 ================================================================================
 Activity#1  |-----|                                    |---------|
              onCreate          (旋转)                   onCreate
                                                        （Fragment 实例复用）
 Fragment    |--onAttach--onCreate--...--onDestroyView--|
                                          X (onDestroy/onDetach 被跳过)
                                                        |--onAttach--onCreate--...--onResume--|
```

### 7.2 三种"保活"方案对比

| 方案 | 覆盖场景 | 是否泄漏 | 官方态度 | 推荐 |
| --- | --- | --- | --- | --- |
| `setRetainInstance(true)` | 仅配置改变（relaunch） | **极易泄漏**（Fragment 跨两个 Activity 实例，持有旧 Activity/View） | 已废弃 | 否 |
| `onRetainCustomNonConfigurationInstance()` | 仅配置改变 | 同左 | 已废弃 | 否 |
| `ViewModel`（+ `SavedStateHandle`） | 配置改变 **+** Activity 重建 **+** 进程死亡 | 由 `ViewModelStore` 生命周期把关 | 推荐 | **是** |
| 无 UI Fragment 持有 Presenter + `ViewModel` | 同上 | 可控 | 推荐 | **是** |

### 7.3 关键代码：现代的替代写法

```kotlin
class MainViewModel(private val repo: UserRepo) : ViewModel() {

    // 跨配置改变存活；进程死亡后能拿到 savedState 里的值
    private val _name = SavedStateHandle()
    val name: LiveData<String> = _name.getLiveData("name")

    fun postName(v: String) { _name["name"] = v }
}

// 无 UI 的 Fragment，只做"生命周期分发"，没有任何 View
class MainPresenterFragment : Fragment() {

    private val vm: MainViewModel by viewModels()   // Activity 作用域：activityViewModels()
    private lateinit var presenter: MainPresenter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        presenter = MainPresenter(vm)
    }

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? = null          // 典型 Headless Fragment：不产生视图

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
    }
}
```

> **泄漏自检**：如果 Fragment 里有个非 static 的匿名内部类 Handler、或者回调里直接持有 `getActivity()`，那 `setRetainInstance` 反而会让它跨 Activity 活着，泄漏就坐实了。统一用 `viewLifecycleOwner.lifecycleScope`、static Handler + `WeakReference`、以及 `onDestroyView` 里 `_binding = null` 三件套兜底。

---

## 八、Fragment 与 ViewPager / ViewPager2：预加载、懒加载与生命周期联动

### 8.1 ViewPager 的缓存窗口

```
 ViewPager 当前页 = position 1（offscreenPageLimit 默认 1）
 ---------------------------------------------------------------------------
 pos=-1   pos=0     pos=1     pos=2     pos=3     pos=4
          |         |         |         |         |
        detached   detached  ACTIVE    attached  detached
        (视图已销毁)         可见        (已创建)    (视图已销毁)

 滑动到 pos=2 时：
   pos=1 的 Fragment 被 setUserVisibleHint(false)
   pos=3 的 Fragment 被创建并 setUserVisibleHint(true)
 滑回 pos=1 时：
   pos=1 重建视图（onCreateView -> onViewCreated -> onActivityCreated，但不重跑 onStart/onResume）
   pos=3 走 onPause -> onStop -> onDestroyView
```

### 8.2 三种 Adapter 的销毁力度对比

| 维度 | `PagerAdapter`（基类） | `FragmentPagerAdapter` | `FragmentStatePagerAdapter` | `ViewPager2` + `FragmentStateAdapter` |
| --- | --- | --- | --- | --- |
| 超出缓存范围时 | remove View | **detach**（保留 Fragment 对象） | **remove**（销毁 Fragment 对象） | 复用 ViewHolder + `onViewRecycled`，销毁 View |
| 内存占用 | — | 高（每个页都留对象） | 低 | 低 |
| 状态保存 | 自己做 | 靠 Fragment 自身 | **靠 `onSaveInstanceState`** | 靠 `SavedStateHandle` + ViewModel |
| tag 规则 | 自己定 | `"android:switcher:" + viewId + ":" + id` | 无固定 tag，靠 `mWho` | 由 `FragmentStateAdapter` 内部管理 |
| 适配方向 | — | 仅水平 | 仅水平 | **支持 `ORIENTATION_HORIZONTAL/VERTICAL` 竖直滑动** |
| 数据刷新 | `notifyDataSetChanged()` 默认**无效** | 需重写 `getItemPosition` 返回 `POSITION_NONE`（代价高） | 同上 | 用 `submitData`/`DiffUtil` 或直接 `notifyDataSetChanged`（内部更稳） |
| 推荐 | — | 页面少（<= 5）用 | 页面多 | **首选** |

### 8.3 FragmentPagerAdapter 的完整生命周期印迹

```
【初始化，停在 pos=0】
  P1: onAttach -> onCreate -> setUserVisibleHint(true) -> onCreateView -> onViewCreated
      -> onActivityCreated -> onStart -> onResume
  P2: onAttach -> onCreate -> onCreateView -> onViewCreated -> onActivityCreated
      -> onStart -> onResume          （注意：P2 的 userVisibleHint 仍是默认 true）

【滑到 pos=1】
  P1: setUserVisibleHint(false)
  P2: setUserVisibleHint(true)
  P3: onAttach -> onCreate -> onCreateView -> ... -> onResume     （预加载！）

【滑到 pos=2】
  P2: setUserVisibleHint(false)
  P3: setUserVisibleHint(true)
  P1: onPause -> onStop -> onDestroyView          （detach，对象还在）
  P4: onAttach -> onCreate -> ... -> onResume     （又预加载一个）

【滑回 pos=1】
  P1: setUserVisibleHint(false)  -> 但实际上它会重新onCreateView...
  P3: setUserVisibleHint(false)
  P2: setUserVisibleHint(true)
  P1: onCreateView -> onViewCreated -> onActivityCreated -> onStart -> onResume
  P4: onPause -> onStop -> onDestroyView
```

> **重点结论**：`FragmentPagerAdapter` 的`onCreateView` 在"滑回来"时会**重新调用**，但 `onStart/onResume` **只在第一次走完整流程**——这正是「懒加载」必须自己实现（或依赖 `setMaxLifecycle`）的原因。另外 `setUserVisibleHint` 在 `onActivityCreated` **之后**才被 set 到 true，所以 `onActivityCreated` 里读 `getUserVisibleHint()` 拿到的是**旧值**（第一个页面除外）。

### 8.4 懒加载的三种实现对比

| 方案 | 原理 | 优点 | 缺点 |
| --- | --- | --- | --- |
| `setUserVisibleHint` + 标志位 | 在 `setUserVisibleHint` 里判断 `isVisible && isCreated && !hasLoaded` | 兼容性好，老工程常见 | `onActivityCreated` 里读到的是旧值；需要三个布尔量配合 |
| `onHiddenChanged` + ViewPager | 需自己配合 `ViewPager.OnPageChangeListener` | 语义清晰 | ViewPager 的预加载让 hidden 时机不对 |
| **`setMaxLifecycle(Lifecycle.State.RESUMED)`** | 把"可见"和"生命周期状态"绑定，`STARTED` 是预加载、`RESUMED` 才是可见 | 官方推荐、语义正确、不用手写标志位 | 需要 ViewPager2；与 `show/hide` 互斥 |
| `@tabselected` / `FragmentContainerView` + `ViewPager2` | 配合 `Lifecycle` | 最干净 | 需要重写 Adapter（继承 `FragmentStateAdapter` 而非 `FragmentPagerAdapter`） |

### 8.5 关键代码：三种懒加载写法

```kotlin
// 方案一：传统 setUserVisibleHint 懒加载（老项目兼容写法）
abstract class LazyFragment : Fragment() {

    private var isVisibleToUser = false
    private var hasLoaded = false
    private var isDataInitialized = false   // 防止 View 重建后重复加载

    override fun onActivityCreated(savedInstanceState: Bundle?) {
        super.onActivityCreated(savedInstanceState)
        isVisibleToUser = userVisibleHint
        if (isVisibleToUser) {
            lazyLoad()
        }
    }

    /** onActivityCreated 里读 getUserVisibleHint() 可能拿到 false，所以要自己维护 */
    override fun setUserVisibleHint(isVisibleToUser: Boolean) {
        super.setUserVisibleHint(isVisibleToUser)
        this.isVisibleToUser = isVisibleToUser
        if (isVisibleToUser && isCreated && !hasLoaded) {
            lazyLoad()
        }
    }

    override fun onHiddenChanged(hidden: Boolean) {
        super.onHiddenChanged(hidden)
        if (!hidden && isVisibleToUser) onFragmentVisible()
    }

    private fun lazyLoad() {
        if (hasLoaded) return
        hasLoaded = true
        if (view == null) return          // View 还没建就等下次
        doLoadData()
    }

    protected abstract fun doLoadData()
    protected open fun onFragmentVisible() {}
}
```

```kotlin
// 方案二（推荐）：ViewPager2 + setMaxLifecycle
class Pager2Activity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.act_pager2)

        val vp = findViewById<ViewPager2>(R.id.vp)
        vp.adapter = object : FragmentStateAdapter(this) {
            override fun getItemCount() = 5
            override fun createFragment(position: Int): Fragment = PageFragment.newInstance(position)
        }

        // 懒加载生效：只有真正可见的那一页才会 resume
        vp.offscreenPageLimit = 1
    }
}

class PageFragment : Fragment(R.layout.frag_page) {

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // 用 viewLifecycleOwner，View 重建后自动重新订阅
        viewModel.data.observe(viewLifecycleOwner) { render(it) }
    }

    override fun onResume() {
        super.onResume()
        // 在 FragmentStateAdapter 的 onMaxLifecycle 配合下，
        // 这里只在"真正可见 + 创建完成"时被调用（配合 setMaxLifecycle）
    }
}
```

```java
// 方案三：ViewPager 场景下手动控制"预加载"边界
public class PagerHostActivity extends AppCompatActivity {

    private ViewPager mViewPager;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.act_pager);
        mViewPager = findViewById(R.id.vp);
        mViewPager.setAdapter(new MyPagerAdapter(getSupportFragmentManager()));
        // 让预加载只保留 0 页（即完全不预加载），改成自己只在 onPageSelected 里加载
        mViewPager.setOffscreenPageLimit(0);   // 注意：ViewPager 内部会纠正为 >= 1

        mViewPager.addOnPageChangeListener(new ViewPager.OnPageChangeListener() {
            @Override
            public void onPageSelected(int position) {
                Fragment f = getSupportFragmentManager()
                        .findFragmentByTag("android:switcher:" + R.id.vp + ":" + position);
                if (f instanceof LazyFragment) {
                    ((LazyFragment) f).onForceLoad();   // 手动触发
                }
            }
            // onPageScrolled / onPageScrollStateChanged 空实现
        });
    }
}
```

> **`notifyDataSetChanged` 为什么对 PagerAdapter 无效**：`ViewPager` 在 `populate()` 时会调 `getItemPosition(object)`，基类默认返回 `POSITION_UNCHANGED`（还是老位置），所以不会重建。要生效必须重写成 `return PagerAdapter.POSITION_NONE`，但这会让 ViewPager 移除所有 View 重新 inflate，代价很高。**正解是换 `FragmentStateAdapter` + 稳定 Fragment 实例**，或者用 `ViewPager2` 的 `submitData`。

---

## 九、`FragmentTabHost`：用 attach/detach 搞定内存重启

### 9.1 TabHost 的实现机制

`FragmentTabHost` 内部不是 show/hide，而是 **`attach`/`detach`**：

```
 FragmentTabHost（继承 TabHost）
        |
        | setup(this, getSupportFragmentManager(), android.R.id.tabcontent)
        v
  内部切换 tab 时：
        oldFragment  -> FragmentTransaction.detach(old)     （销毁 View，保留对象）
        newFragment  -> FragmentTransaction.attach(new)     （重建 View）
        + 用 mCurrentTab / onTabChanged 记录状态
        v
  内存重启时：FragmentTabHost 自己把 mCurrentTab 存进了 HierarchyInstanceState，
              setup 时自动从 FragmentManager 里按 tag 找回 -> 天然不会重叠
```

### 9.2 show/hide / replace / attach 三种方案对比

| 方案 | 机制 | 内存重启表现 | View 重建代价 | 生命周期联动 | 结论 |
| --- | --- | --- | --- | --- | --- |
| `show` / `hide` | 只改 visibility，不销毁 View | 老 support 会丢 hide 状态 → 重叠（24+ 已修复） | **零重建**（最快） | 只回调 `onHiddenChanged` | 简单，但要注意恢复 |
| `replace` + `addToBackStack` | 每次销毁旧 View、创建新 View | 天然正确 | **高**（每次重建） | 完整走一遍 | 适合页面栈，不适合 Tab |
| `detach` / `attach`（`FragmentTabHost`） | 销毁/重建 View，保留 Fragment 对象 | **天然正确**（框架内部保存 tab 状态） | 中（重建 View，但 Fragment 对象与状态都在） | 走完整生命周期 | 老项目 Tab 首选 |
| `ViewPager2` + `setMaxLifecycle` | 生命周期与可见性绑定 | 天然正确 | 低 | 精确 | **新项目首选** |

### 9.3 关键代码：FragmentTabHost 标准用法

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.legacy.widget.FragmentTabHost
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@android:id/tabhost"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <!-- 决定 tab 在上还是下：这个 FrameLayout 承载 Fragment 容器 -->
        <FrameLayout
            android:id="@android:id/tabcontent"
            android:layout_width="match_parent"
            android:layout_height="0dip"
            android:layout_weight="1"/>

        <TabWidget
            android:id="@android:id/tabs"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal"/>
    </LinearLayout>
</androidx.legacy.widget.FragmentTabHost>
```

> **三个 id 必须用系统预定义的 `@android:id/tabhost`、`@android:id/tabcontent`、`@android:id/tabs`**，否则 `findViewById` 拿不到，`setup()` 会抛 `IllegalStateException`。

```java
public class TabHostActivity extends AppCompatActivity {

    private FragmentTabHost mTabHost;

    private final String[] TAB_NAMES = {"首页", "分类", "购物车", "我的"};
    private final Class<? extends Fragment>[] TAB_FRAGMENTS =
            new Class[]{HomeFragment.class, PlazaFragment.class, CartFragment.class, MineFragment.class};

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_tab_host);
        // 这里不需要判断 savedInstanceState —— FragmentTabHost 自己扛内存重启
        initTabs();
    }

    private void initTabs() {
        mTabHost = findViewById(android.R.id.tabhost);
        mTabHost.setup(this, getSupportFragmentManager(), android.R.id.tabcontent);

        for (int i = 0; i < TAB_NAMES.length; i++) {
            TabHost.TabSpec spec = mTabHost.newTabSpec(TAB_NAMES[i]);
            spec.setIndicator(createTabView(i));
            mTabHost.addTab(spec, TAB_FRAGMENTS[i], null);
        }

        mTabHost.getTabWidget().setDividerDrawable(null);    // 去分割线
        mTabHost.getTabWidget().setStripEnabled(false);

        mTabHost.setOnTabChangedListener(tabId -> Log.d("TabHost", "onTabChanged " + tabId));
    }

    private View createTabView(int index) {
        TextView tv = new TextView(this);
        tv.setGravity(Gravity.CENTER);
        tv.setText(TAB_NAMES[index]);
        tv.setTextColor(getResources().getColorStateList(R.color.tab_color));
        tv.setCompoundDrawablesWithIntrinsicBounds(null,
                ContextCompat.getDrawable(this, getIconRes(index)), null, null);
        return tv;
    }

    /** Fragment 里缓存 View，避免每次 attach 重新 new */
    public static class HomeFragment extends Fragment {

        private TextView mCachedView;

        @Nullable
        @Override
        public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
            if (mCachedView == null) {                 // TabHost 用 attach/detach，View 会反复重建
                mCachedView = new TextView(getContext());
                mCachedView.setText("HomeFragment");
            }
            return mCachedView;                        // 复用同一个 View 实例
        }
    }
}
```

### 9.4 TabHost 的生命周期印迹

```
【进入界面】
  Home: onAttach -> onCreate -> onCreateView -> onViewCreated -> onActivityCreated -> onStart -> onResume

【切到第二个 tab（detach Home / attach Plaza）】
  Plaza: onAttach -> onCreate -> onCreateView -> onViewCreated -> onActivityCreated -> onStart -> onResume
  Home : onPause -> onStop -> onDestroyView            （对象仍保留！）

【切回第一个 tab】
  Home : onCreateView -> onViewCreated -> onActivityCreated -> onStart -> onResume
  Plaza: onPause -> onStop -> onDestroyView

【Home 里跳到另一个 Activity 再回来】
  Home : onPause -> onStop
  Home : onStart -> onResume

【退出当前界面】
  Home : onPause -> onStop -> onDestroyView -> onDestroy -> onDetach
  Plaza: onDestroy -> onDetach
```

> 注意「切回第一个」时 Home **只从 `onCreateView` 开始**，不会重新 `onAttach/onCreate`——因为 Fragment 对象一直在。这个和 `ViewPager` 的 `FragmentStateAdapter`（对象也会被回收）不一样，写代码时别混。

---

## 十、`DialogFragment`：从 `onCreate` 到 Dialog 窗口的完整链路

### 10.1 多出来的那段"Dialog 装配"

普通 Fragment 的链是 `onAttach → onCreate → onCreateView → onViewCreated → onActivityCreated`；`DialogFragment` 在中间插进了一整套 Dialog 装配：

```
 onAttach
    |
    v
 onCreate           <- 在这里 setStyle(style, theme)（必须早于 Dialog 创建）
    |
    v
 getLayoutInflater(Bundle)          <-- DialogFragment 覆写了它！
    |
    +-- mShowsDialog == true 分支：
    |      mDialog = onCreateDialog(savedInstanceState)     <-- 你返回 Dialog 对象
    |      setupDialog(mDialog, mStyle)                     <-- 加 Flag / requestWindowFeature
    |      return (LayoutInflater) mDialog.getContext().getSystemService(LAYOUT_INFLATER_SERVICE)
    |                                                        ^^^ 注意：inflater 来自 Dialog 的 Context
    |                                                           （所以 window 属性要在 Dialog 建好之后设）
    +-- mShowsDialog == false 分支：走 super（普通 Fragment 的 inflater）
    |
    v
 onCreateView       <- 返回的是 Dialog 的 contentView（会被 setContentView 到 Dialog 上）
    |
    v
 onViewCreated
    |
    v
 onActivityCreated
    |
    +-- mDialog.setContentView(view)
    +-- mDialog.setOwnerActivity(getActivity())
    +-- mDialog.setCancelable(mCancelable)
    +-- mDialog.setOnCancelListener(this) / setOnDismissListener(this)
    +-- 从 savedInstanceState 取出 SAVED_DIALOG_STATE_TAG -> mDialog.onRestoreInstanceState()
```

### 10.2 DialogFragment 关键点对比

| 关注点 | 结论 |
| --- | --- |
| `onCreateDialog` 什么时候调 | 在 `getLayoutInflater()` 里，也就是 `onCreate` 之后、`onCreateView` 之前 |
| `onCreateView` 返回的 View 去哪了 | 被 `mDialog.setContentView(view)` 塞进 Dialog 窗口 |
| `getWindow()` 什么时候能拿到 | 在 `onCreateDialog` 返回的 Dialog 对象里；`onCreateView` 之后稳定 |
| `setStyle` 什么时候调 | **必须在 `onCreate` 里**（因为 `onCreateDialog` 紧接着就要用 mStyle） |
| `STYLE_NO_FRAME` / `STYLE_NO_INPUT` 的隐含动作 | 会把 theme 强制成 `Theme_Panel`（透明背景、无装饰、浮动） |
| `mShowsDialog == false` 时 | 表现得像普通 Fragment（可 `setContentView` 到容器） |
| 状态保持 | 屏幕旋转/Activity 重建时 Dialog 状态不会丢（因为走 Fragment 状态机） |
| 比普通 `Dialog` 好在哪 | 生命周期受管、能进回退栈、状态能恢复、能用 `setTargetFragment` 回传数据 |

### 10.3 关键代码：可控全屏 BottomSheet 的 `DialogFragment`

```java
public abstract class BottomSheetDialog extends AppCompatDialogFragment {

    @Override
    public void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // 必须在 onCreate：setStyle 会顺带处理 theme
        setStyle(DialogFragment.STYLE_NO_TITLE, R.style.CommonFragmentDialog);
        setCancelable(false);
    }

    @Nullable
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        return inflater.inflate(R.layout.dialog_bottom_sheet, container, false);
    }

    @NonNull
    @Override
    public Dialog onCreateDialog(Bundle savedInstanceState) {
        WindowManager wm = (WindowManager) requireContext().getSystemService(Context.WINDOW_SERVICE);
        DisplayMetrics metrics = new DisplayMetrics();
        wm.getDefaultDisplay().getMetrics(metrics);

        AppCompatDialog dialog = new AppCompatDialog(requireActivity(), getTheme());
        Window window = dialog.getWindow();
        if (window != null) {
            window.setWindowAnimations(R.style.bottom_in_style);
            window.setGravity(Gravity.BOTTOM);
            WindowManager.LayoutParams lp = window.getAttributes();
            lp.width = metrics.widthPixels;              // 全宽
            lp.height = (int) (metrics.heightPixels * 0.85f + 0.5f);
            configAttributes(lp);
            window.setAttributes(lp);
        }
        return dialog;
    }

    protected abstract void configAttributes(WindowManager.LayoutParams lp);

    /** 回传给目标 Fragment：用 setTargetFragment + 手动 onActivityResult */
    protected void sendResult(int resultCode, Intent data) {
        Fragment target = getTargetFragment();
        if (target == null) return;
        target.onActivityResult(getTargetRequestCode(), resultCode, data);
    }
}
```

```xml
<!-- styles.xml：不设 parent 或没设 windowNoTitle，dialog 不会真的全屏 -->
<style name="CommonFragmentDialog" parent="AlertDialog.AppCompat.Light">
    <item name="android:windowAnimationStyle">@style/bottom_in_style</item>
    <item name="android:windowContentOverlay">@null</item>       <!-- 去掉边缘阴影 -->
    <item name="android:backgroundDimEnabled">true</item>
    <item name="android:backgroundDimAmount">0.4f</item>
    <item name="android:windowNoTitle">true</item>
    <item name="android:windowCloseOnTouchOutside">true</item>
</style>

<style name="bottom_in_style">
    <item name="android:windowEnterAnimation">@anim/bottom_in</item>
    <item name="android:windowExitAnimation">@anim/bottom_out</item>
</style>
```

```java
// 调用方：用 setTargetFragment + show 把结果原路送回
public class ContentFragment extends Fragment {

    private static final int REQUEST_EVALUATE = 1001;

    private void showEvaluateDialog() {
        EvaluateDialog dialog = new EvaluateDialog();
        dialog.setTargetFragment(this, REQUEST_EVALUATE);       // 关键
        dialog.show(getParentFragmentManager(), "evaluate");    // 嵌套用 getParentFragmentManager
    }

    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == REQUEST_EVALUATE && resultCode == Activity.RESULT_OK && data != null) {
            String evaluate = data.getStringExtra("evaluate");
        }
    }
}
```

> **Window 属性设置顺序的坑**：`Gravity`/`width`/`height` 必须在 `onCreateDialog` 里拿到 `dialog.getWindow()` 后设置；而 `FLAG_NOT_FOCUSABLE` 之类通过 `setStyle(STYLE_NO_INPUT)` 在 `setupDialog` 里加。用 `supportRequestWindowFeature()` 而不是 Activity 的 `requestWindowFeature`。

---

## 十一、转场动画：`setCustomAnimations` / `setTransition` / `onCreateAnimation`

### 11.1 三条动画路线的执行位置

```
FragmentManager 执行 Op 时
        |
        +-- ① 事务上设了 setCustomAnimations(enter, exit, popEnter, popExit)
        |     -> 写进 Op 的 enterAnim/exitAnim/popEnterAnim/popExitAnim
        |     -> 由 FragmentManagerImpl.loadAnimation 从资源里 inflate 动画
        |     *** 这个动画是"静态资源"，Activity 内存重启后动画对象还在，
        |         但 loadAnimation 里被注释掉的 transitionStyle 分支导致
        |         Support 包下 setTransitionStyle 不生效 ***
        |
        +-- ② 事务上设了 setTransition(TRANSIT_FRAGMENT_OPEN/CLOSE)
        |     -> transitToStyleIndex(transit, enter) 拿到 animAttr
        |     -> 直接生成框架内置动画（makeOpenCloseAnimation / makeFadeAnimation）
        |     -> 也可以通过 Fragment.onCreateAnimation 拦截并替换
        |
        +-- ③ Fragment 覆写 onCreateAnimation(transit, enter, nextAnim)
              transit  = FragmentTransaction 设置的动作（TRANSIT_FRAGMENT_OPEN / CLOSE）
              enter    = 是进入还是退出
              nextAnim = 来自 setCustomAnimations 的资源 id（没设就是 0）
              返回 null 表示不接管
```

`setTransition` 的内置动画映射（`transitToStyleIndex`）：

| transit | enter | 生成的动画 |
| --- | --- | --- |
| `TRANSIT_FRAGMENT_OPEN` | true | `makeOpenCloseAnimation(ctx, 1.125f, 1.0f, 0, 1)` |
| `TRANSIT_FRAGMENT_OPEN` | false | `makeOpenCloseAnimation(ctx, 1.0f, .975f, 1, 0)` |
| `TRANSIT_FRAGMENT_CLOSE` | true | `makeOpenCloseAnimation(ctx, .975f, 1.0f, 0, 1)` |
| `TRANSIT_FRAGMENT_CLOSE` | false | `makeOpenCloseAnimation(ctx, 1.0f, 1.075f, 1, 0)` |
| `TRANSIT_FRAGMENT_FADE` | true / false | `makeFadeAnimation` (0,1) / (1,0) |

### 11.2 四种动画 API 对比

| API | 归属 | 是否受内存重启影响 | 控制粒度 | 备注 |
| --- | --- | --- | --- | --- |
| `setCustomAnimations(enter, exit)` | `FragmentTransaction` | **有 bug：内存重启后全部失效** | 事务级，4 参数版支持 pop | 直接 `remove` 一个 Fragment **不会执行 exit 动画** |
| `setCustomAnimations(enter, exit, popEnter, popExit)` | `FragmentTransaction` | 同上 | 事务级，含回退栈方向 | popEnter 是"出栈后重新回到栈顶的 Fragment"的动画 |
| `setTransition(TRANSIT_FRAGMENT_*)` | `FragmentTransaction` | 不受影响（动态生成） | 动作级 | 配 `onCreateAnimation` 才能自定义 |
| `setTransitionStyle` | `FragmentTransaction` | — | 窗口级 | **Support 包里被注释掉，实际不生效** |

### 11.3 关键代码：`setTransition` + `onCreateAnimation` 组合拳

```java
public class AnimatedFragment extends Fragment {

    @Override
    public Animation onCreateAnimation(int transit, boolean enter, int nextAnim) {
        if (transit == FragmentTransaction.TRANSIT_FRAGMENT_OPEN) {
            // 进入动作（add / show）
            return AnimationUtils.loadAnimation(requireContext(),
                    enter ? R.anim.anim_bottom_in : R.anim.anim_out);
        } else if (transit == FragmentTransaction.TRANSIT_FRAGMENT_CLOSE) {
            // 退出动作（hide / detach / 出栈）
            return AnimationUtils.loadAnimation(requireContext(),
                    enter ? R.anim.anim_in : R.anim.anim_bottom_out);
        }
        // transit 为 0（没 setTransition）时，nextAnim 才是 setCustomAnimations 里的资源
        return super.onCreateAnimation(transit, enter, nextAnim);
    }
}
```

```java
public void openAnimated(FragmentActivity activity) {
    activity.getSupportFragmentManager().beginTransaction()
            .setTransition(FragmentTransaction.TRANSIT_FRAGMENT_OPEN)   // 必须设，否则 transit=0
            .setCustomAnimations(R.anim.anim_in, R.anim.anim_out, R.anim.anim_in, R.anim.anim_out)
            .replace(R.id.container, AnimatedFragment.newInstance())
            .addToBackStack("animated")
            .commit();
}
```

### 11.4 Android 5.0+ 的 ShareElement（共享元素转场）

```
 GridFragment（列表）                          DetailFragment（详情）
   ImageView                                     ImageView
   android:transitionName="0_image"             android:transitionName="placekitten"
        |                                                ^
        |  .addSharedElement(iv, DetailFragment.TRANS_NAME)
        +------------------ FragmentTransaction ----------+
                           .replace(...)
                           .addToBackStack(...)
                                    |
        detailFragment.setSharedElementEnterTransition(DetailsTransition())
        detailFragment.setEnterTransition(new Slide())
        gridFragment .setExitTransition(new Slide())
        detailFragment.setSharedElementReturnTransition(DetailsTransition())
```

| Transition API | 含义 |
| --- | --- |
| `setEnterTransition` | View 的进场转换（首次进入） |
| `setExitTransition` | View 的退场转换（不是因为出栈） |
| `setReenterTransition` | 因栈顶 Fragment 出栈、原 Fragment 回到栈顶时的进场；缺省用 `setEnterTransition` |
| `setReturnTransition` | 出栈时的退场；缺省用 `setExitTransition` |
| `setSharedElementEnterTransition` | 共享元素从旧页飞到新页 |
| `setSharedElementReturnTransition` | 返回时共享元素飞回旧页 |
| `ChangeBounds` / `ChangeTransform` / `ChangeImageTransform` | 位置 / 缩放 / 图片形变 |
| `Slide` / `Fade` / `Explode` | 滑入滑出 / 渐变 / 爆炸 |

> **共享元素的坑**：两个界面都要给 View 设 `transitionName`，但**值可以不同**（靠 `addSharedElement(view, "目标transitionName")` 对应）；`setExitTransition` 要在**发起方** Fragment 上调，否则退出动画不播。另：这种方式只有 5.0+ 支持，需要 `Build.VERSION.SDK_INT >= LOLLIPOP` 判断。

---

## 十二、Fragment 间 / Fragment 与 Activity 的通信与 result 转发链路

### 12.1 `startActivityForResult` 的 requestCode 编解码

Fragment 自己没有 result 分发机制，它把「哪个 Fragment 发起的」编进 requestCode 的**高 16 位**：

```
 调用侧：Fragment.startActivityForResult(intent, requestCode)
        |
        |  mHost == null ? throw IllegalStateException("Fragment not attached to Activity")
        v
  FragmentHostCallback.onStartActivityFromFragment(fragment, intent, requestCode, options)
        |
        v
  FragmentActivity.startActivityFromFragment(fragment, intent, requestCode, options)
        |
        |  requestCode == -1 ?-> 当普通 startActivity 处理（不走分发）
        |  checkForValidRequestCode(requestCode)   (requestCode & 0xffff0000) != 0 -> IllegalArgumentException
        |  requestIndex = allocateRequestIndex(fragment)   // mPendingFragmentActivityResults.put(index, fragment.mWho)
        v
  ActivityCompat.startActivityForResult(this, intent, ((requestIndex + 1) << 16) + (requestCode & 0xffff), options)
                                                   ^^^^^^^^^^^^^^^^^^^^^^^^ 高 16 位 = index+1

 返回侧：FragmentActivity.onActivityResult(requestCode, resultCode, data)
        |
        |  requestIndex = requestCode >> 16
        |  requestIndex != 0 ?
        |      requestIndex--
        |      who = mPendingFragmentActivityResults.get(requestIndex)   // fragment.mWho
        |      targetFragment = mFragments.findFragmentByWho(who)
        |      targetFragment.onActivityResult(requestCode & 0xffff, resultCode, data)   // 还原低 16 位
        |  : (requestIndex == 0，说明是 Activity 自己发起的) -> super.onActivityResult(...)
```

### 12.2 四种通信方案对比

| 方案 | 耦合度 | 生命周期安全 | 适用场景 | 备注 |
| --- | --- | --- | --- | --- |
| 接口回调（Fragment 定义 interface，Activity 实现） | 中（只依赖接口） | 安全 | Fragment → Activity 单向 | **推荐**，避免 `getActivity()` 强转 |
| `setTargetFragment` + `onActivityResult` | 高（硬绑定目标 Fragment） | 安全（target 随状态恢复） | Fragment → 它的宿主 Fragment（如 Dialog 回传） | 多层嵌套时 v4-23.2 前会丢，现已修复 |
| 共享 `ViewModel`（Activity 作用域） | 低 | **最安全**（`viewLifecycleOwner` 自动解绑） | 双向、跨多层级 | **现代首选** |
| EventBus / 广播 | 低 | **不安全**（易漏事件、难调试） | 兜底 / 全局通知 | 大厂基本禁用 |
| `FragmentResultOwner`（`setFragmentResultListener` / `setFragmentResult`） | **最低**（无引用） | 安全 | 父子/兄弟 Fragment 通信 | AndroidX 1.3+，取代 `setTargetFragment` |

### 12.3 关键代码：三种通信范式

```java
// 范式一：Fragment 只依赖接口（最稳）
public class DetailFragment extends Fragment {

    public interface OnDetailListener {
        void onConfirm(String value);
    }

    private OnDetailListener mListener;

    @Override
    public void onAttach(@NonNull Context context) {
        super.onAttach(context);
        if (context instanceof OnDetailListener) {
            mListener = (OnDetailListener) context;
        } else {
            throw new IllegalStateException(context + " must implement OnDetailListener");
        }
    }

    @Override
    public void onDetach() {
        mListener = null;      // 必须解绑，防止 Fragment 持有 Activity 引用
        super.onDetach();
    }
}
```

```kotlin
// 范式二：Activity 作用域共享 ViewModel（现代首选）
class SharedViewModel : ViewModel() {
    val selected = MutableLiveData<String>()

    fun select(item: String) {
        selected.value = item
        // 可配合 SavedStateHandle 抗进程死亡
    }
}

class ListFragment : Fragment() {
    private val vm: SharedViewModel by activityViewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        vm.selected.observe(viewLifecycleOwner) {
            // 只有这个 Fragment 的 View 活着时才收到
        }
    }
}

class DetailFragment : Fragment() {
    private val vm: SharedViewModel by activityViewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        vm.postValue("xxx")
    }
}
```

```kotlin
// 范式三：FragmentResult API（父子/兄弟，无直接引用）
class ParentFragment : Fragment(R.layout.frag_parent) {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        childFragmentManager.setFragmentResultListener("detail") { _, bundle ->
            val text = bundle.getString("result")
        }
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        childFragmentManager.commit {
            setReorderingAllowed(true)
            replace(R.id.child_container, ChildFragment())
        }
    }
}

class ChildFragment : Fragment(R.layout.frag_child) {

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        view.findViewById<Button>(R.id.btn).setOnClickListener {
            parentFragmentManager.setFragmentResult("detail", bundleOf("result" to "hello"))
        }
    }
}
```

```java
// 范式四：DialogFragment 用 setTargetFragment 手动回传（老代码里常见）
public class EvaluateDialog extends AppCompatDialogFragment {
    public static final int REQUEST_EVALUATE = 1001;
    public static final String RESPONSE_EVALUATE = "evaluate";

    private void setResult(int which) {
        Fragment target = getTargetFragment();
        if (target == null) return;
        Intent intent = new Intent();
        intent.putExtra(RESPONSE_EVALUATE, mValues[which]);
        target.onActivityResult(getTargetRequestCode(), Activity.RESULT_OK, intent);
    }
}
```

---

## 十三、xml 中定义 Fragment、嵌套、Menu 与侧滑返回

### 13.1 xml `<fragment>` 与代码添加的差异

```
 <fragment android:name=".TwoFragment" android:tag="com.xxx.TwoFragment_1" ... />
        |
        |  setContentView 期间被 inflate，FragmentManager 直接按 name 反射创建
        v
 生命周期：onAttach -> onCreate -> onViewCreated -> onActivityCreated
 时间上 **早于** 代码里 commit 的 Fragment（因为 setContentView 更早执行）

 关键特性：
   - xml 里定义的 Fragment **不受后续事务操作影响**（事务 add/remove 不会管它）
   - 它走 mFromLayout == true 分支，由 ensureInflatedFragmentView() 触发 onCreateView
   - 可用 android:tag 作为 findFragmentByTag 的依据（也可以用 android:id）
```

### 13.2 四种"页面单元"承载方式对比

| 方式 | 生命周期起点 | 是否受事务影响 | 内存重启恢复 | 适用 |
| --- | --- | --- | --- | --- |
| xml `<fragment>` | `setContentView` 时（最早） | **否** | 自动（系统按 name 重建） | 固定不变的模块（如两侧边栏） |
| 代码 `add/replace` | `commit` 之后（下一帧） | 是 | 需 `if (savedInstanceState == null)` 保护 | 动态页面栈 |
| `FragmentContainerView` | 同 xml inflate | 否（但支持事务操作内部容器） | 自动 | **新项目推荐**（替代 `<fragment>`） |
| `include` + 代码添加 | 随布局 | 是 | 同上 | 兼容老布局 |

### 13.3 Fragment 的 Menu：`onCreateOptionsMenu` 的优先级链

```
 用户点击 menu 键
        |
        v
 Activity.dispatchKeyEvent / onKeyDown -> Activity.onPanelClosed/onPreparePanel
        |
        v
 Activity.onPrepareOptionsPanel -> 先问 Activity 的 onCreateOptionsMenu 结果
        |
        v
 FragmentManager.dispatchPrepareOptionsMenu(menu)
        |     <-- Fragment 的 onCreateOptionsMenu 被调用
        v
 Fragment.onOptionsItemSelected
        |
        v
 Activity.onOptionsItemSelected   <-- 优先级：Fragment 先，Activity 后
```

**结论：Activity 的菜单优先级高于 Fragment**（与生命周期不同，菜单是"Activity 兜底"）。

```java
public class MenuFragment extends Fragment implements LoaderManager.LoaderCallbacks<Dataloader> {

    @Override
    public void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setHasOptionsMenu(true);      // 必须！否则 onCreateOptionsMenu 不会调
    }

    @Override
    public void onCreateOptionsMenu(Menu menu, MenuInflater inflater) {
        inflater.inflate(R.menu.fragment_menu, menu);
        super.onCreateOptionsMenu(menu, inflater);
    }

    @Override
    public boolean onOptionsItemSelected(@NonNull MenuItem item) {
        // 处理自己的菜单项
        return super.onOptionsItemSelected(item);
    }
}
```

### 13.4 侧滑返回（SwipeBack）

侧滑返回本质是「**手势识别 + 把当前 Fragment 的 View 从容器里搬到一个可拖拽的 Decorator View 里做位移动画**」。主流实现（`SwipeBackFragment` / `Fragmentation` / `AndroidNavigation`）思路一致：

```
 用户左滑
   |
   v
 在 Activity 根布局之上加一个 SwipeBackLayout（DecorView 层）
   |
   v
 把当前 Fragment 的 View addView 到 SwipeBackLayout 里
   |
   v
跟随手指 translateX / 同时把下层（上一个入栈 Fragment）的 View 从右侧推入
   |
   v
 松手超过阈值 -> FragmentManager.popBackStack()（或 popBackStackImmediate）
   |              否则 -> 回弹（animate 回原位）
   v
 Fragment.onDestroyView -> onDestroy -> onDetach
```

```java
// 关键：手势与 popBackStack 的衔接（以 SwipeBackFragment 思路简化）
public abstract class SwipeBackFragment extends Fragment {

    protected abstract float getSwipeBackThreshold();

    protected void finishBySwipe() {
        // 直接交给回退栈，保证生命周期与状态一致，不要自己 finish()
        requireActivity().getSupportFragmentManager().popBackStackImmediate();
    }
}
```

> **为什么侧滑返回一定要走 `popBackStack` 而不是自己 `finish()`**：Fragment 的状态、回退栈、动画都挂在 FragmentManager 上，绕开它做动画会造成"Activity  Uma 还在、Fragment View 已消失"的状态不一致。

---

## 十四、`support Fragment` vs `android.app.Fragment` 与 AndroidX 演进

### 14.0 三代 API 的演进路径（ASCII）

```
   2013 ~ 2014                    2014 ~ 2018                      2018 ~ 至今
 android.app.Fragment        android.support.v4.*                androidx.fragment.*
 （系统内置，API 11+）          （安卓support包，兼容低版本）          （Jetpack，当前主流）
        |                              |                                  |
        |                              |  support 28 起并入 AndroidX        |
        |                              +----------------+                  |
        |                                               v                  v
        |                                     androidx.fragment.app.Fragment
        |                                               |
        |                          ┌────────────────────┼────────────────────┐
        |                          v                    v                    v
        |                   FragmentManager         FragmentManager    FragmentStateManager
        |                   （旧状态机）              （旧状态机）        （新状态机 1.3+）
        |                          |                    |                    |
        v                          v                    v                    v
  View 销毁 =                View 销毁 =           View 销毁 =        View 销毁 ≠ Fragment 销毁
  Fragment 销毁              Fragment 销毁          Fragment 销毁      onCreateView/onDestroyView
  mState: 0~5                mState: 0~5           mState: 0~5        ----------------------
  moveToState 巨型 switch     moveToState 巨型 switch  moveToState 巨型 switch   STATE: ATTACHED/CREATED/
                             （无 break fallthrough）  （Support 里 transitionStyle 分支   VIEW_CREATED/ACTIVITY_
                             动画中间态靠               被注释掉 → setTransitionStyle      CREATED/STARTED/RESUMED
                             animatingAway hack        不生效）                          SpecialEffects 统一编排
        |                          |                    |                    |
        +--------------------------+--------------------+--------------------+
                                   v
                    setUserVisibleHint 懒加载  →→→  setMaxLifecycle(Lifecycle.State.RESUMED)
                    setTargetFragment + onActivityResult  →→→  setFragmentResult / setFragmentResultListener
                    getActivity() 强转  →→→  activityViewModels() 共享 ViewModel
                    <fragment> 标签  →→→  FragmentContainerView
```

一句话：**演进方向就是把"隐式约定"变成"显式生命周期"**——可见性用 `Lifecycle.State` 表达、状态用 `FragmentStateManager` 表达、通信用 `FragmentResult` 表达、布局用 `FragmentContainerView` 表达。

### 14.1 两套 API 的核心差异

| 维度 | `android.app.Fragment`（系统，已废弃） | `android.support.v4.app.Fragment`（旧 support） | `androidx.fragment.app.Fragment`（AndroidX） |
| --- | --- | --- | --- |
| 宿主 | `Activity` | `FragmentActivity` | `FragmentActivity` / `ComponentActivity` |
| 包名前缀 | `android.` | `android.support.v4.` | `androidx.` |
| 回退栈记录 | `android.app.FragmentManager.BackStackEntry` | `FragmentManager.BackStackEntry` | 同名 |
| `parentFragmentManager` | 无（只有 `getFragmentManager`） | `getFragmentManager` / `getChildFragmentManager` | 同支持 + `getParentFragmentManager()` |
| 视图生命周期 | View 销毁 = Fragment 销毁 | 同 | 新状态管理器下**解耦** |
| `setMaxLifecycle` | 不支持 | 不支持 | 支持 |
| `FragmentContainerView` | 不支持 | 不支持 | 支持 |
| `FragmentResult API` | 不支持 | 不支持 | 支持 |
| `ViewBinding` 兼容 | — | 差 | 好（`onCreateView` 用 inflater + container, false） |
| 废弃状态 | API 28 起 deprecated | 已废弃（support 28 合并进 AndroidX） | 当前主流 |

### 14.2 AndroidX 的四个"新能力"对比

| 能力 | 旧实现 | 新实现 | 解决了什么 |
| --- | --- | --- | --- |
| 可见性 | `setUserVisibleHint` + 手写标志位 | `setMaxLifecycle(Lifecycle.State.STARTED/RESUMED)` | 可见性与生命周期状态强绑定，不用手写三件套 |
| 父子通信 | `setTargetFragment` + `onActivityResult` | `setFragmentResult` / `setFragmentResultListener` | 无直接引用，不怕 target Fragment 被回收 |
| 事务执行时机 | `commit` + `executePendingTransactions` | `commitNow` / `postponed` 事务 / `setReorderingAllowed` | 顺序可控，避免"重影" |
| 状态管理 | `moveToState` 巨型 switch | `FragmentStateManager` + `SpecialEffectsController` | `onDestroyView` 后 Fragment 仍存活，动画中间态统一 |

### 14.3 关键代码：新项目推荐写法

```kotlin
class MainFragment : Fragment(R.layout.frag_main) {

    private var _binding: FragmentMainBinding? = null
    private val binding get() = _binding!!

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        _binding = FragmentMainBinding.bind(view)

        // 事务：用 FragmentContainerView / childFragmentManager，允许 reordering 以获得更好的动画编排
        childFragmentManager.commit {
            setReorderingAllowed(true)
            setMaxLifecycle(Lifecycle.State.STARTED)   // 预加载
            replace(R.id.child_container, ChildFragment())
        }
    }

    override fun onDestroyView() {
        _binding = null        // 必须！否则 View 泄漏
        super.onDestroyView()
    }
}
```

```xml
<!-- 推荐：FragmentContainerView 替代 <fragment> -->
<androidx.fragment.app.FragmentContainerView
    android:id="@+id/nav_host"
    android:name="com.xxx.MainFragment"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

---

## 十五、生产避坑清单与封装范式

### 15.1 高频崩溃与对应修法

```
 ┌────────────────────────┬───────────────────────────────┬─────────────────────────────────┐
 │ 异常/现象              │ 根因                          │ 修法                            │
 ├────────────────────────┼───────────────────────────────┼─────────────────────────────────┤
 │ IllegalStateException  │ onSaveInstanceState 之后      │ 挪到 onCreate / onPostResume；  │
 │  : Can not perform     │ commit 事务                   │ 异步场景用 commitAllowingState  │
 │  this action after     │                               │ Loss；onActivityResult 里只打   │
 │  onSaveInstanceState   │                               │ 标记                            │
 ├────────────────────────┼───────────────────────────────┼─────────────────────────────────┤
 │ commit 之后 isAdded()  │ commit 只是把事务 post 到主   │ commitNow()；或 commit 后紧接   │
 │  仍为 false            │ 线程队列，还没执行            │ executePendingTransactions()；  │
 │                        │                               │ 或 runOnCommit 回调             │
 ├────────────────────────┼───────────────────────────────┼─────────────────────────────────┤
 │ No view found for id   │ containerId 对应的 ViewGroup  │ 检查布局 id 与 setContentView； │
 │  0x.. for fragment     │ 找不到（setContentView 时机） │ 用 FragmentContainerView；确认  │
 │                        │                               │ commit 时机                     │
 ├────────────────────────┼───────────────────────────────┼─────────────────────────────────┤
 │ IllegalStateException  │ 同一个 BackStackRecord 提交   │ 每次 beginTransaction()；事务   │
 │  : commit already      │ 两次                          │ 对象不能复用                    │
 │  called                │                               │                                 │
 ├────────────────────────┼───────────────────────────────┼─────────────────────────────────┤
 │ Fragment 重建后重叠/    │ 内存重启后 hide 状态丢失或   │ findFragmentByTag 找回 + 自己   │
 │ 错乱                   │ 无条件 add                    │ saveInstanceState 存当前 tab；  │
 │                        │                               │ if (savedInstanceState == null) │
 ├────────────────────────┼───────────────────────────────┼─────────────────────────────────┤
 │ getActivity() 返回     │ onDetach 时 mHost 已置 null  │ 用 requireContext()/            │
 │  null / NPE            │ 或在 detach 后回调里操作      │ viewLifecycleOwner；回调里判空  │
 ├────────────────────────┼───────────────────────────────┼─────────────────────────────────┤
 │ FragmentManager is     │ 在 onResume / 正在执行事务时 │ 延后到下一帧 post；用           │
 │ already executing      │ 同步提交                      │ commitAllowingStateLoss / lazy  │
 ├────────────────────────┼───────────────────────────────┼─────────────────────────────────┤
 │ 多层嵌套 Fragment 收   │ 嵌套 Fragment 的             │ v4-23.2 后已修复；用           │
 │ 不到 onActivityResult  │ onActivityResult 不向上传播   │ FragmentResult API /            │
 │                        │                               │ activityViewModels 共享          │
 ├────────────────────────┼───────────────────────────────┼─────────────────────────────────┤
 │ Fragment 里 Glide /    │ Fragment 的 View 被销毁但     │ onDestroyView 里 Glide.with(this)│
 │ 动画/监听泄漏          │ 引用还活着                    │ / 解绑 listener / _binding=null │
 └────────────────────────┴───────────────────────────────┴─────────────────────────────────┘
```

### 15.2 一个"能扛住重建"的 Fragment 封装范式

```kotlin
abstract class BaseFragment : Fragment() {

    protected abstract val layoutRes: Int

    // 记录"当前选中的子页面"，重建后据此恢复，而不是靠系统记 hide 状态
    protected var currentChild = 0
        private set

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        currentChild = savedInstanceState?.getInt(KEY_CHILD, 0) ?: 0
    }

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View = inflater.inflate(layoutRes, container, false)

    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        outState.putInt(KEY_CHILD, currentChild)
    }

    /** 统一的事务入口：统一 commitNow + 统一判断 attached */
    protected fun commitNow(tx: FragmentTransaction) {
        if (isAdded && !isStateSaved) {
            try {
                tx.commitNow()
            } catch (e: IllegalStateException) {
                tx.commitNowAllowingStateLoss()
            }
        }
    }

    protected val fragmentSafeViewLifecycle: LifecycleOwner
        get() = viewLifecycleOwner   // View 销毁后自动停止协程/订阅

    protected fun <T : View> bind(resId: Int): T = requireView().findViewById(resId)

    companion object {
        private const val KEY_CHILD = "key_child"
    }
}
```

### 15.3 双 Yeah 自检：这些写法一律不推荐

| 反模式 | 为什么 | 替代 |
| --- | --- | --- |
| Fragment 里 `(MainActivity) getActivity()` | 强耦合，换个宿主就崩 | 接口 / Activity 作用域 ViewModel |
| Fragment 里 `new 一个有参构造的 Fragment` | 重建时系统只能用无参构造，参数丢失 | `newInstance()` + `setArguments` |
| `onAttach` 里用注入的 ViewModel | `onFragmentAttached` 晚于 Fragment 的 `onAttach`，注入对象此刻还没好 | `onViewCreated` 之后 |
| Fragment 里持有 Activity Context | 泄漏 | `requireContext()` 只在生命周期内用；`viewLifecycleOwner` |
| `hide/show` 与 `addToBackStack` 混用 | 状态来源不一致，容易重影 | 统一一种机制；或改用 `setMaxLifecycle` |
| 在 `onResume` 里 commit 无保护的事务 | 最容易撞 `after onSaveInstanceState` | `onPostResume` / 标记位 / `commitAllowingStateLoss` |
| ViewPager 用 `FragmentPagerAdapter` 装 20 个页面 | 20 个 Fragment 对象常驻内存 | `FragmentStateAdapter` / `FragmentStatePagerAdapter` |

---

## 十六、三列状态机图精读补遗：图例、17 回调逐格注解与 AndroidX 对照

> 本节把「Activity / FragmentManager / Fragment」三列时序图逐格拆开：图例语义、每个 Activity 回调的触发条件与实操建议、为什么 Fragment 生命周期天生比 Activity 复杂，以及这张图到 AndroidX Lifecycle API 的一一映射。

### 16.1 图例语义（读懂任何一张生命周期状态机图的前提）

| 图例项 | 图形 | 含义 | 典型成员 |
| --- | --- | --- | --- |
| Common | 实线框 + 实线箭头 | 常规流程，每次都会发生 | `onCreate`/`onStart`/`onResume`/`onPause`/`onStop`/`onDestroy` |
| Uncommon | 灰色框 | 不常见路径，特定场景才走 | 进程被杀后的恢复分支 |
| Conditional | 虚线框 + 虚线箭头 | **条件执行**，视情况可能完全不发生 | `onRestoreInstanceState`、`onSaveInstanceState`、`onRetainNonConfigurationInstance`、`onCreate`(retainInstance)、`onUserInteraction`、`onUserLeaveHint` |
| Scope of Execution | 点线框 | 一段「执行范围」，框内多个回调在**同一个调用点**内依次跑完 | `onPreparePanel` 内连着跑 `onCreateOptionsMenu` + `onPrepareOptionsMenu` |
| STATE MACHINE STATE | 红色斜体 | 状态迁移标注，固定格式 `旧状态 -> 新状态: 触发方法` | `CREATED -> ACTIVITY_CREATED: performActivityCreated()` |

**核心洞察**：Fragment 的每个回调都不是自己触发的，而是 FragmentManager 在某个状态迁移时刻**代它调用**的。图上标注的正是 FragmentManager 内部方法名（`performCreate`、`performActivityCreated`、`performStarted`、`performResume`、`performPause`、`performStop`、`performDestroyView`、`performDestroy`）——它们是理解调用顺序的钥匙，看 Fragment 生命周期必须同时盯着 FragmentManager 这一列。

### 16.2 FragmentManager 的六个状态各自代表什么

| 状态 | 含义 | 已完成的回调 |
| --- | --- | --- |
| `INITIALIZING` | Fragment 对象刚 new 出来，尚未 attach | 无 |
| `CREATED` | `onAttach` + `onCreate` 已完成 | `onAttach`、`onCreate` |
| `ACTIVITY_CREATED` | `onCreateView` → `onActivityCreated` → `onViewStateRestored` 走完，视图已建好 | `onCreateView`、`onViewCreated`、`onActivityCreated`、`onViewStateRestored` |
| `STOPPED` | Activity 没有的**独立中间态**，夹在 `ACTIVITY_CREATED` 与 `STARTED` 之间 | 不可见；它就是 `onDestroyView` 与 `onDestroy` 能被拆开的原因 |
| `STARTED` | `onStart` 完成，可见但不可交互 | `onStart` |
| `RESUMED` | `onResume` 完成，可交互 | `onResume` |

> `onStart` 的触发条件写作 `ACTIVITY_CREATED | STOPPED -> STARTED`——从「视图已创建」或「从 STOPPED」都能进 STARTED。这正是 Fragment 被 `hide/show`、`detach/attach` 或重回前台时**只走 `onStart` 而不重建视图**的机制来源。

### 16.3 Activity 列 17 个回调逐格注解（自上而下）

| # | 回调 | 图注 / 条件 | 实操建议 |
| --- | --- | --- | --- |
| 1 | 构造 → `onCreate()` | 常规 | 一次性初始化：`setContentView`、绑定 ViewModel |
| 2 | `onAttachFragment()` | 常规，早于 `onStart` | 感知 Fragment 被挂载 |
| 3 | `onContentChanged()` | 常规 | 视图被 `setContentView` 填充后回调 |
| 4 | `onStart()` | 常规 | 开始可见 |
| 5 | `onRestoreInstanceState()` | **条件**：只有存在待恢复状态时才调用（`onCreate` 也收到同一个 Bundle） | 依赖恢复结果的初始化放这里或 `onCreate` |
| 6 | `onPostCreate()` | 常规 | 状态已完全恢复，适合依赖恢复结果的初始化 |
| 7 | `onResume()` | 常规 | 进入前台、可交互 |
| 8 | `onPostResume()` | 常规 | Fragment 的 `dispatchResume` 就在此时点附近发生 |
| 9 | `onAttachedToWindow()` | 常规 | View 已挂到 Window，可做绘制相关初始化 |
| 10 | `onPreparePanel()` | **Scope of Execution** | 内部依次跑 `onCreateOptionsMenu()` 与 `onPrepareOptionsMenu()` |
| 11 | `onUserInteraction()` | **条件**：用户与 Activity 发生任何交互时 | 适合取消「无操作超时」计时器 |
| 12 | `onUserLeaveHint()` | **条件**：仅在 `onUserInteraction()` 被调用后 | 区分「用户主动离开」与「被来电打断」；主动离开才切画中画 |
| 13 | `onPause()` | 常规 | **必须极快**；被半透明页面覆盖时 `onStop` 不会调用 |
| 14 | `onSaveInstanceState()` | 常规（Bundle） | 保存瞬时状态 |
| 15 | `onStop()` | 常规 | 已不可见，可释放重量级资源 |
| 16 | `onDestroy()` | 常规 | 最终清理 |
| 17 | `onRetainNonConfigurationInstance()` | **条件**：配置变更时 | `setRetainInstance(true)` 走的正是这条通道 |
| — | `onRestart()` | 回环 | 从 `onStop` 回到 `onStart` 的中间回调 |

### 16.4 Fragment 列独有的两个易漏回调

- **`onInflate()`**：**条件**——只有 Fragment 写在布局 XML 里（`<fragment>` 标签）由 inflation  inflate 时才走，代码里 `add()` 的 Fragment 不走。它早于 `onAttach`，适合读自定义 attribute。
- **`onAttach()`**：状态 `INITIALIZING -> CREATED: performCreate()`，是**第一个能安全使用 Context 的时机**（Context 可用但视图未创建）；**`onDetach()` 是最后一个**，中间任何时刻把 Activity/Context 存进长生命周期对象都会泄漏。

### 16.5 为什么 Fragment 的生命周期天生比 Activity 复杂（四个结构性原因）

1. **多了一个宿主**：Activity 只与系统交互；Fragment 同时受 Activity、FragmentManager、父 Fragment 三方调度（图中间那一列 FragmentManager 就是这层中介）。
2. **对象生命周期与视图生命周期分离**：Activity 只有一条生命周期；Fragment 有两条（`onCreate~onDestroy` 管对象，`onCreateView~onDestroyView` 管视图），FragmentManager 为此专门引入了 Activity 没有的 `STOPPED` 中间态。
3. **回调会被重复触发**：`ViewPager` 滑动、`FragmentTransaction` 的 `hide/show`、`detach/attach` 都会反复走视图级回调，而对象级回调可能只走一次。
4. **状态恢复链更长**：Activity 恢复自己即可；Fragment 还要额外恢复整棵 View 层级的状态（`onViewStateRestored`），且恢复是条件性的（虚线框）。

> 一句话：Fragment 的正向回调（create/start/resume）都滞后于宿主 Activity 的对应回调，反向回调（pause/stop/destroy）遵循同样的「宿主先行」关系。`onDestroyView` / `onDestroy` / `onDetach` 是三次独立的状态迁移，不可合并理解。

### 16.6 AndroidX Lifecycle：把这张图「变成 API」

| 图中的概念 | AndroidX 对应 API |
| --- | --- |
| FragmentManager 的状态常量 | `Lifecycle.State`：`INITIALIZED`/`CREATED`/`STARTED`/`RESUMED`/`DESTROYED`（对外只表达可见/可交互两档，少了 `ACTIVITY_CREATED`、`STOPPED`） |
| 图中的回调名 | `Lifecycle.Event`：`ON_CREATE`/`ON_START`/`ON_RESUME`/`ON_PAUSE`/`ON_STOP`/`ON_DESTROY` |
| 谁是生命周期所有者 | `LifecycleOwner`：`ComponentActivity`、`Fragment`、`Fragment.getViewLifecycleOwner()` |
| 「在 onResume 注册、onPause 注销」的成对代码 | `LifecycleObserver` / `DefaultLifecycleObserver`，收进一个类 |
| 「onStart 后开始收集、onStop 自动取消」 | `repeatOnLifecycle(STARTED)` / `flowWithLifecycle` |

**命名空间代际对照**（图基于 `android.support.v4.app.*`）：

| 图中（旧 support-v4） | 现代（AndroidX） |
| --- | --- |
| `android.support.v4.app.FragmentActivity` | `androidx.activity.ComponentActivity` / `AppCompatActivity`（内置 Lifecycle、ViewModelStore、OnBackPressedDispatcher） |
| `android.support.v4.app.Fragment` | `androidx.fragment.app.Fragment`（新增 `getViewLifecycleOwner()`） |
| `android.support.v4.app.FragmentManager` | `androidx.fragment.app.FragmentManager`（新增 `commitNow`、`setReorderingAllowed`、`FragmentResult`） |
| `Fragment.onActivityCreated()` | **已废弃**（API 28 起），逻辑合并进 `onViewCreated()` |
| `Fragment.setRetainInstance(true)` | **已废弃**，用 `ViewModel` |
| `Activity.onRetainNonConfigurationInstance()` | **已废弃**，用 `ViewModel` |
| 布局里写 `<fragment>` | 仍可用但已 `@Deprecated`，推荐 `FragmentContainerView` |

### 16.7 现代推荐写法对照

| 老写法 | 现代写法 |
| --- | --- |
| 在 `onCreate` 里手动管数据加载，旋转后重新请求 | `ViewModel` + `viewModelScope`，数据跨配置变更自动保留 |
| `onActivityCreated` 里做视图初始化 | `onViewCreated`（`onActivityCreated` 已废弃） |
| `setRetainInstance(true)` | `ViewModel` |
| `onResume`/`onPause` 成对注册广播或监听数据流 | `repeatOnLifecycle(Lifecycle.State.STARTED) { flow.collect { } }` |
| `onSaveInstanceState` 里手写 Bundle | `SavedStateHandle`（进程被杀后也能恢复） |
| Fragment 之间用 `onActivityResult` 通信 | `FragmentResult` API（`setFragmentResult` / `setFragmentResultListener`） |

### 16.8 关键代码补遗

**用 `DefaultLifecycleObserver` 把成对注册/注销收拢成一个类**（替代散落在 `onResume` 注册、`onPause` 注销的成对代码）：

```kotlin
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

**用 adb 抓取真实回调时序，逐条与三列图核对**：

```bash
# 在各回调里打日志后，抓取真实顺序
adb logcat -c && adb logcat | grep -E \
  "onCreate|onAttachFragment|onContentChanged|onStart|onResume|onPostResume|onAttachedToWindow|onPause|onStop|onSaveInstanceState|onDestroyView|onDestroy|onDetach"
```

### 16.9 两道补充面试题

**Q：`onUserInteraction()` 和 `onUserLeaveHint()` 是什么？为什么放一起考？**
A：两者都是**条件回调**。`onUserInteraction()` 在用户与 Activity 发生任何交互（触摸、按键）时被调用，常用于重置「空闲超时」计时器；`onUserLeaveHint()` 表示用户即将离开 Activity，但它**只在 `onUserInteraction()` 被调用之后**才可能触发——也就是说，只有用户自己操作过（而不是被来电、通知、其他 App 拉起打断）时才会触发。这一对回调的实用价值就是区分「用户主动离开」与「被系统/其他应用打断」：前者可以自动切画中画（PiP），后者不该做。

**Q：一个 Fragment 里的数据在旋转屏幕后丢了，怎么定位和修复？**
A：先判断数据存在哪一层：
1. 数据存在 **View** 里（写在 `onViewCreated` 的局部变量、或 Adapter 数据源）——旋转后视图重建、数据必丢，应把数据上移到 Fragment 字段，并在 `onCreate`（不是 `onCreateView`）里准备好。
2. 数据存在 **Fragment 字段**里——默认 Fragment 随 Activity 重建、字段重置，需要 `ViewModel`（推荐）或 `setRetainInstance(true)`（已废弃）来跨配置变更保留。
3. **瞬时 UI 状态**（输入框内容、滚动位置）——系统会通过 `onSaveInstanceState`/`onViewStateRestored` 自动恢复带 id 的 View 状态；自定义 View 需重写 `onSaveInstanceState`，Fragment 自身状态写在 `onSaveInstanceState`。
4. **进程被杀**后恢复——前三者都无效，必须用 `SavedStateHandle`。
推荐组合：长生命周期数据放 `ViewModel`（+`SavedStateHandle` 兜底进程被杀），瞬时 UI 状态交给系统自动保存，视图相关的一切绑定 `viewLifecycleOwner`。

---

## 面试宝典

> 以下 20 题全部给完整答案，难度对标 3~5 年经验、大厂 Android 高级岗。凡是涉及源码的，都精确到「哪个类、哪段逻辑」，不背结论。

### Q1：为什么 `FragmentTransaction.commit()` 之后立刻调 `isAdded()` 仍然是 false？有哪些办法能"同步"执行？

**答**：因为 `commit()` 是**异步**的。`commitInternal()` 里只做了三件事：校验本次事务没提交过（`mCommitted`）、如果需要入栈则分配 `mIndex`、然后调用 `FragmentManagerImpl.enqueueAction(this, allowStateLoss)`。`enqueueAction` 把 `BackStackRecord` 塞进 `mPendingActions`，再 `scheduleCommit()` —— 里面是 `mHost.getHandler().removeCallbacks(mExecCommit); mHost.getHandler().post(mExecCommit);`。

`getHandler()` 拿的是 Activity 的主线程 Handler，所以真正执行 `execPendingActions()`（进而 `executeOps` → `mManager.addFragment(f, false)` → `moveToState`）是在**下一个消息循环**才发生。因此 `commit()` 返回后立刻 `isAdded()` 还是 `false`。

三种同步化手段：

1. `commitNow()`：内部直接走 `execPendingActions` 的同步路径，立刻执行完；代价是**不能 `addToBackStack`**（会抛 `IllegalStateException`），且它与已有 pending 事务混用时顺序不可靠。
2. `commit()` + `getSupportFragmentManager().executePendingTransactions()`：把队列立刻跑掉，能保留回退栈能力，但会连带执行前面所有 pending 事务。
3. 自己记账（Glide 的做法）：commit 前把 Fragment 放进一个 Set，commit 后 post 一个 Runnable 再移除，用这个 Set 判断"这个 Fragment 是否处于待 add 状态"，绕开 `isAdded` 的时序陷阱。

顺带一提：这个异步特性还会导致 `commit()` 后立刻 `remove(f)`，被 remove 的可能还是空壳，所以才需要第 3 种方案。

---

### Q2：`IllegalStateException: Can not perform this action after onSaveInstanceState` 的根因和系统性修法？

**答**：根因是**Fragment 状态依赖 Activity 的状态袋**，而 Activity 的状态袋由 `onSaveInstanceState` 落盘。一旦 Activity 已经保存过状态，此时再 commit 一个事务，新 Fragment 的状态无处可存。`FragmentManagerImpl.enqueueAction()` 里第一行就 `if (!allowStateLoss) checkStateLoss();`，发现 `mStateSaved` 为 true 且这次不允许丢状态，就抛异常。设计意图是**宁可崩也不静默丢状态**，让你在开发期发现。

触发窗口要看 Honycomb 分界：Honeycomb 前 `onSaveInstanceState` 保证在 `onPause()` 之前；Honeycomb 起改到 `onStop()` 之前。所以：

| 提交时机 | 老系统 | 新系统 |
| --- | --- | --- |
| `onPause()` 之前 | OK | OK |
| `onPause()` ~ `onStop()` | 静默丢状态 | OK |
| `onStop()` 之后 | 抛异常 | 抛异常 |

系统性修法：
- **首选**：只在 `Activity.onCreate`（且 `savedInstanceState == null`）中提交。
- **次选**：`onPostResume()` / `FragmentActivity.onResumeFragments()` 中提交，此时状态已保存完。
- **`onActivityResult` 里提交**：不要直接 commit，先打一个 `mReturningWithResult = true` 标记，再挪到 `onPostResume()` 里执行——因为 `onActivityResult` 在 `onResume` 之前、而状态保存边界在它之后，直接 commit 极易撞墙。
- **兜底**：异步回调（网络回调、BroadcastReceiver、Handler.post）里用 `commitAllowingStateLoss()`，并自己接受"可能丢状态"的语义。
- **封装**：写一个 `commitSafely()`，try 到 `IllegalStateException` 就降级成 `commitAllowingStateLoss()`，避免线上崩。

---

### Q3：`commit()`、`commitAllowingStateLoss()`、`commitNow()`、`commitNowAllowingStateLoss()` 四者区别？

见第四章 4.2 表，归纳成四点：

1. **是否异步**：`commit` 系列异步（post 到主线程队列），`commitNow` 系列同步（立刻 `execPendingActions`）。
2. **是否允许状态丢失**：只有 `AllowingStateLoss` 后缀的会跳过 `checkStateLoss()`；其余三种在 `onSaveInstanceState` 后会抛异常。
3. **是否能入回退栈**：只有 `commit` / `commitAllowingStateLoss` 能配 `addToBackStack`；`commitNow` 系列配了会抛 `IllegalStateException`。
4. **是否保证顺序**：`commitNow` 只执行自己这一批，与队列里其他 pending 事务的相对顺序不保证；`commit` 会按 `mReorderingAllowed` 与是否 pop 分段批量执行，语义更整体。

一句话记忆：**要立刻生效且不进回退栈 → `commitNow`；要进回退栈且能接受下一帧生效 → `commit`；时机不受控又不想崩 → `commitAllowingStateLoss`。**

---

### Q4：`popBackStack()` 与 `popBackStackImmediate()` 什么时候必须用后者？

**答**：当"出栈"和"紧接着的 add/replace"必须在**同一个同步时序内**完成时必须用 Immediate 版。因为 `popBackStack()` 同样只是把出栈动作 `enqueueAction` 进 `mPendingActions`，紧接着 `beginTransaction().replace(...).commit()` 也会入队，两次的**相对执行顺序**取决于 `mReorderingAllowed` 与分段策略，可能出现"新 add 的先执行、旧的 pop 后执行"，视觉上就是两个 Fragment 同框一帧——**重影**。

典型场景：详情页栈 [A, B, C]，在 B 里点"去 D"，希望变成 [A, B, D] 而不是 [A, B, C, D]：

```java
fm.popBackStackImmediate(TAG_C, 0);          // 立刻把 C 弹掉
fm.beginTransaction()
 .replace(R.id.container, DFragment.newInstance(), TAG_D)
 .addToBackStack(TAG_D)
 .commit();
```

另外，`popBackStackImmediate` 必须在主线程调用（内部 `ensureExecReady` 会检查），在子线程调会抛 `IllegalStateException`。还有两个容易记错的细节：`popBackStack(int id, int flags)` 里 **id 传 0 表示全部出栈**；`POP_BACK_STACK_INCLUSIVE` 表示连 `name`/`id` 所指那个事务本身也一起弹掉。

---

### Q5：为什么 `FragmentManager.getFragments()` 返回的 List 里会有 null？和 `getBackStackEntryCount()` 是什么关系？

**答**：两者是**两套完全不同的数据结构**。`getFragments()` 返回的是 FragmentManager 主动 manage 的 Fragment 列表（底层 `mAdded` / Fragment 数组），Fragment 被 remove/detach 后，数组里的**引用位会留下 null 洞**，长度不会立即缩减——因为 FragmentManager 还持有这个数组位置用来做状态保存的索引对齐。而 `getBackStackEntryCount()` 是回退栈 `mBackStack` 的长度，只统计 `addToBackStack` 过的 `BackStackRecord`。

举例：把 4 个 Fragment 依次 add 到 backStack，再把其中两个 pop 出去，此时 `getFragments()` 是 size=4 的列表且含两个 null，`getBackStackEntryCount()` 是 2。所以遍历必须判空，否则 NPE 是必然的。

```java
List<Fragment> fs = fm.getFragments();
for (Fragment f : fs) { if (f == null) continue; /* ... */ }
```

---

### Q6：`hide/show`、`detach/attach`、`replace` 三者的内存与生命周期差异？

**答**：一张表说清（第六章 6.2）：

- `hide/show`：**完全不触发生命周期**，只改 View 的可见性/`mHidden` 标记，并回调 `onHiddenChanged`。内存占用最高（View 全在内存），切换最省 CPU，但**重建后 hide 状态可能丢失导致重叠**（旧 support 版本，24+ 已修）。
- `detach/attach`：`detach` 只走到 `onDestroyView`（销毁 View、保留 Fragment 对象与状态），Fragment 仍与 Activity 关联，但**此后 `onStart/onResume/onPause/onStop` 都不再与 Activity 同步**；`attach` 从 `onCreateView` 开始重建视图。强度中等。
- `replace`：会先销毁容器里旧 Fragment 的 View，再创建新 Fragment；若没 `addToBackStack`，旧 Fragment 直接 `onDestroy/onDetach`；若 `addToBackStack`，出栈后旧 Fragment 会**自动重建视图**。

选型：Tab 永久页 → hide/show 或 ViewPager2 + `setMaxLifecycle`；页面栈 → replace + addToBackStack；想保留对象又想少占内存 → detach/attach。

---

### Q7：Activity 重建时，Fragment 的 `onAttach/onCreate` 为什么在 `super.onCreate()` **之后**才跑，而业务代码里 `super` 之前调依赖注入就会 NPE？

**答**：因为 `FragmentActivity.onCreate()` 里调了 `mFragments.dispatchCreate()`（经由 `FragmentController` → `FragmentHostCallback` → `FragmentManagerImpl`），这一步会执行 pending 的恢复逻辑，把上次的 Fragment 一个个 `restoreAllState()` 出来并推进到 `ACTIVITY_CREATED`。所以：

- 你用 `Log.d("before super") / Log.d("after super")` 包住 `super.onCreate()`，会看到 `before super` → Fragment 的 `onAttach/onCreate/onViewCreated/onActivityCreated` → `after super`。
- 但业务习惯是**先 `super.onCreate()` 再注入/初始化容器**，一旦这样写，重建时 Fragment 的 `onAttach`/`onCreate` 已经跑过了，而 Activity 级的 Dagger Component 还没注入 → Fragment 里用到注入对象就 NPE。
- 修复：把"Activity 级依赖的初始化"挪到 `super.onCreate()` **之前**（`initialize()` 里），`super`、`setContentView`、ButterKnife、`setupView` 顺序不变。
- 另一个更稳的做法是**不在 Fragment 的 `onAttach` 里使用注入对象**，改到 `onViewCreated`；因为观察者 `onFragmentAttached` 是在 Fragment 自己的 `onAttach()` **之后**才 dispatch 的，注入那时才完成。

---

### Q8：Fragment 的状态到底存在哪？`getArguments()` 和 `savedInstanceState` 的区别？

**答**：三处：

1. **`getArguments()`**：你主动 `setArguments(Bundle)` 塞进去的初始化参数。它**随 Activity 的保存 Bundle 跨进程持久化**（存在 `FRAGMENTS_TAG` 下面），所以配置改变、Activity 重建、进程被杀再恢复都还在。要求参数类型可跨进程（基本类型、String、Parcelable、Serializable）。
2. **`onSaveInstanceState(Bundle outState)`**：你自己存到 Fragment 的 Bundle 里，由 FragmentManager 在 `saveAllState` 时统一收集进 Activity 的 `outState`。系统会在 `performCreate` / `performActivityCreated` / `restoreViewState` 时还原。
3. **View 层级状态（EditText 文本、ListView 位置等）**：`saveFragmentViewState(f)` 收集，存到 `f.mSavedViewState`。要求 View 有 `id`，且 `mView.setSaveFromParentEnabled(false)` 之后由 Fragment 单独托管（否则会被父容器回收）。

三个易错点：① `onActivityCreated` 里拿到的 `savedInstanceState` **大多数时候是 null**（除非你真存过），而 `getArguments()` **永远非 null**（重建时系统还原）。② 即使什么都没存，重建回调进来的 Bundle 也可能非 null，必须判空。③ `setArguments` 必须在 attach 之前调（构造之后、`onAttach` 之前），否则 `IllegalStateException: Fragment already active`。

---

### Q9：`setRetainInstance(true)` 为什么被废弃？现在的替代方案是什么？

**答**：它让 Fragment 在 Activity 重建时跳过 `onDestroy`/`onCreate`，实例被 `retainNonConfig()` 收进 `NonConfigurationInstances`。问题有三：

1. **泄漏**：Fragment 实例跨越了**两个 Activity 实例**，如果它持有旧 Activity 的引用（常见：非 static 内部类 Handler、回调里的 `getActivity()`、View binding），旧 Activity 就永远回收不掉。
2. **只覆盖一种场景**：只管"配置改变（relaunch）"，对"Activity 被杀后重建"和"进程死亡"无效，很容易被误用以为万能。
3. **功能重叠且语义不清**：与 `ViewModel` 完全重叠，而 ViewModel 有清晰的 `ViewModelStore` 生命周期语义；同时它破坏了"生命周期 = 状态机推进"的可预测性。

替代方案：
- **UI 状态**：`onSaveInstanceState` + `SavedStateHandle`。
- **业务/数据状态**：`ViewModel` / `activityViewModels()` / `fragmentViewModels()`。
- **Headless（无 UI）Fragment 分发生命周期**：用无 View 的 Fragment + ViewModel，或干脆用 `LifecycleOwner` + `LifecycleRegistry`。
- 另外两条源码硬约束也要记得：`setRetainInstance(true)` **不能在嵌套 Fragment 里用**（`if (retain && mParentFragment != null) throw new IllegalStateException("Can't retain fragements that are nested in other fragments")`），且与 `addToBackStack` 不能同时用。

---

### Q10：`FragmentPagerAdapter` 与 `FragmentStatePagerAdapter`（及 `ViewPager2` 的 `FragmentStateAdapter`）的生命周期差异？

**答**：核心差别在"超出缓存范围后怎么处理"：

- `FragmentPagerAdapter`：走 **`detach`**——`onPause → onStop → onDestroyView`，**Fragment 对象保留在内存里**。代价是 20 个页面就常驻 20 个对象，内存吃紧；好处是滑回来几乎无感（只重建 View）。它还会给 Fragment 自动打 tag：`"android:switcher:" + viewId + ":" + id`，所以你能 `findFragmentByTag` 找回。
- `FragmentStatePagerAdapter`：走 **remove**——`onPause → onStop → onDestroyView → onDestroy → onDetach`，**Fragment 对象销毁**，状态靠 `onSaveInstanceState` 保存，滑回来时重新 `onAttach/onCreate/onCreateView`。内存低，但重建成本高。
- `ViewPager2` + `FragmentStateAdapter`：基于 RecyclerView，**复用 ViewHolder、销毁 View、保留状态到 `SavedStateHandle` + ViewModel**，是三者里最省的。

还有两个附带差异：
- 初始化顺序：adapter 设完再 `setCurrentItem(x)`，会**先初始化指定位置**的 Fragment。
- `notifyDataSetChanged()` 对 PagerAdapter **默认无效**，因为 `getItemPosition()` 基类返回 `POSITION_UNCHANGED`；改成 `POSITION_NONE` 才生效，但那会让 ViewPager 移除所有 View 重新 inflate，代价高。**正解：换 `FragmentStateAdapter` 并保持 Fragment 实例稳定，或直接用 `ViewPager2.submitData`。**

---

### Q11：ViewPager 的懒加载为什么不能只靠 `onResume`？传统写法和三现代写法是什么？

**答**：因为 ViewPager 有**预加载**（`offscreenPageLimit` 默认 1，即左右各多建一个）。`onResume` 由 FragmentManager 照 Activity 状态驱动，**所有被创建的 Fragment（包括预加载的那些）都会 `onResume`**，所以靠 `onResume` 你会把三页数据全拉了。

另外 `FragmentPagerAdapter` 的时序还特别坑：预加载的那一页 `setUserVisibleHint(true)` 是在 `onActivityCreated` **之前/期间**就被设的，第一个页面在 `onActivityCreated` 里读 `getUserVisibleHint()` 拿到的是旧值。

三种写法对比：

1. **传统三件套**（老项目）：`isVisibleToUser && isCreated && !hasLoaded` 三个布尔量，在 `setUserVisibleHint` 和 `onActivityCreated` 里互相设值触发 `lazyLoad()`，并在 `lazyLoad` 里判 `view == null` 就等下次。
2. **`setMaxLifecycle(Lifecycle.State.RESUMED)`**（推荐）：预加载停在 `STARTED`，真正可见才 `RESUMED`。语义正确、不用手写布尔量，配合 `ViewPager2` + 继承 `FragmentStateAdapter` 使用。
3. **手动触发**：`setOffscreenPageLimit(0)` + `OnPageChangeListener.onPageSelected` 里 `findFragmentByTag("android:switcher:" + viewId + ":" + pos)` 手动 load。适合必须留在老 ViewPager 上的场景。

---

### Q12：`DialogFragment` 相比普通 `Dialog` 好在哪？`onCreateDialog` 和 `onCreateView` 各自产出什么？

**答**：好在三件事：① 生命周期由 FragmentManager 托管，**旋转/重建时 Dialog 状态不丢**（普通 Dialog 会丢）；② 可以进回退栈（`show` 本身就会加一个 back stack entry，按返回键会 dismiss）；③ 能用 `setTargetFragment` / Fragment Result 回传数据，也能被 `dismiss` 回调监听。

装配顺序（源码链路）：`onCreate`（这里必须 `setStyle`）→ 覆写的 **`getLayoutInflater()`** → 里面调 `onCreateDialog()` 拿到 Dialog 对象 → `setupDialog(mDialog, mStyle)` 加 Flag / `requestWindowFeature` → 用 **Dialog 自己的 Context** 生成 inflater → `onCreateView()` 返回 contentView → `onViewCreated` → `onActivityCreated()` 里 `mDialog.setContentView(view)`、`setOwnerActivity`、`setCancelable`、挂 cancel/dismiss listener，并从 `SAVED_DIALOG_STATE_TAG` 还原 Dialog 状态。

所以：**`onCreateDialog` 产出 Dialog（配置窗口属性），`onCreateView` 产出 Dialog 的 contentView**。一个容易踩的坑：如果 `mShowsDialog == false`，`getLayoutInflater()` 走 `super`，此时它是普通 Fragment，View 会被塞进容器——不是 Dialog。

`STYLE_NO_FRAME` / `STYLE_NO_INPUT` 还会把 theme 强制成 `Theme_Panel`（透明背景、浮动窗口、无装饰）；想要带阴影的全屏效果，推荐 `setStyle(STYLE_NO_TITLE, R.style.Xxx)` 并自己给 style 加 `windowContentOverlay=@null`、`windowCloseOnTouchOutside=true`。

---

### Q13：Fragment 中调 `startActivityForResult`，requestCode 为什么只能用低 16 位？分发链路是什么？

**答**：链路见第十二章。简单说：Fragment 没有 result 分发机制，它把「哪个 Fragment 发起」编进 requestCode 的**高 16 位**。

发：`Fragment.startActivityForResult` → 校验 `mHost != null` → `mHost.onStartActivityFromFragment(...)` → `FragmentActivity.startActivityFromFragment` → `checkForValidRequestCode(requestCode)` 检查 `(requestCode & 0xffff0000) != 0` 就抛 `IllegalArgumentException: Can only use lower 16 bits for requestCode` → `allocateRequestIndex(fragment)` 把 `fragment.mWho` 存进 `mPendingFragmentActivityResults` → 最终发 `((requestIndex + 1) << 16) + (requestCode & 0xffff)`。

收：`FragmentActivity.onActivityResult` → `requestIndex = requestCode >> 16`，非 0 说明是 Fragment 发起 → `requestIndex--` → 取 `who` → `findFragmentByWho(who)` → `targetFragment.onActivityResult(requestCode & 0xffff, resultCode, data)` 还原低 16 位；`requestIndex == 0`（Activity 自己发起）才 `super.onActivityResult()`。

推论：Fragment 的 requestCode **只能用 0 ~ 0xffff**；`requestCode == -1` 时走普通 `startActivity` 不参与分发。另外**多层嵌套**在旧 support（< 23.2）里收不到，现在已修复，但更推荐用 `setFragmentResultListener` 彻底绕开。

---

### Q14：Fragment 里拿到 Activity 的方式有哪些？`onDetach` 之后为什么不能用 `getActivity()`？

**答**：`getActivity()` 内部是 `mHost == null ? null : mHost.getActivity()`，而 `onDetach` 对应源码的 `performDetach()`，之后 `FragmentManagerImpl` 会把 `f.mHost = null`（`keepActive` 为 false 且非 retaining 时调 `makeInactive(f)`）。所以 **`onDetach` 之后 `getActivity()` 必然是 null**。

方式的对比：

| 方式 | 返回 null 时 | 适用场景 |
| --- | --- | --- |
| `getActivity()` | 返回 null | 老代码，需在生命周期内判空 |
| `requireActivity()` | 抛 `IllegalStateException` | 明确需要 Activity 存在时，快速失败 |
| `requireContext()` | 抛 `IllegalStateException` | 只需要 Context |
| `onAttach(Context)` 里存下来 | 不会 | **危险**：易泄漏，别用 Activity 的引用当字段长期持有 |
| `viewLifecycleOwner` + `viewLifecycleOwner.lifecycleScope` | 自动随 View 销毁 | **推荐**：协程/订阅随 View 解绑，不会泄漏 |

`onDetach` 里要做的事只有一件：**解绑一切对 Activity / Context / View 的持有**（listener = null、unbinder.unbind()），否则泄漏。

---

### Q15：为什么 `super.onCreate()` 之前/之后 打印顺序，和"Fragment 先于 Activity"这个直觉不一样？

**答**：因为"Fragment 先于 Activity"这个结论只对 **`super` 内部**成立。真实顺序是：

- `super.onCreate()` **之前**（before super）：FragmentManager 完全没有动作。
- `super.onCreate()` **内部**：`FragmentActivity.onCreate` 触发 `mFragments.dispatchCreate()`，恢复上次的 Fragment，一路推到 `onActivityCreated`（甚至 `onStart`，取决于 `mCurState`）。
- `super.onCreate()` **之后**（after super）：业务代码才继续执行，此时 Fragment 已经在 `ACTIVITY_CREATED`。

所以你如果"习惯性在 `super.onCreate()` 之后才初始化容器/依赖"，重建时容器还是空的、依赖也没注入，Fragment 的 `onCreate` 已经跑过 → NPE。正确顺序：`initialize(依赖) → super.onCreate() → setContentView → bind → setupView`。

同理，销毁方向：`super.onDestroy()` 里 Fragment 已经走完 `onDestroyView/onDestroy/onDetach`，所以 `Activity.onDestroy` 里再去碰 Fragment 的 View 一定是空。

---

### Q16：Fragment 转场动画为什么"内存重启后失效"？怎么解决？

**答**：`setCustomAnimations(enter, exit, popEnter, popExit)` 的四个资源 id 被写进 `Op`，执行时由 `FragmentManagerImpl.loadAnimation` 从资源 inflate 出 `Animation` 对象。问题出在 Support 包 `loadAnimation` 的尾部：`transitionStyle` 相关分支（读 `android.R.styleable.FragmentAnimation` 再 `AnimatorInflater.loadAnimator`）在 support FragmentManager 里被**整段注释掉了**，直接 `return null`。这和 `setTransitionStyle` 在 support 下不生效是同一个根因。

两条路：

1. **用 `setTransition(TRANSIT_FRAGMENT_OPEN/CLOSE/FADE)` 而不是 `setCustomAnimations`**：`transitToStyleIndex(transit, enter)` 拿到 `animAttr` 后由框架动态生成内置动画（`makeOpenCloseAnimation` / `makeFadeAnimation`），不依赖那个被注释掉的分支，**内存重启后照样有效**。
2. **在 Fragment 里覆写 `onCreateAnimation(int transit, boolean enter, int nextAnim)` 动态返回动画**，并把 `transit` 在 `FragmentTransaction.setTransition()` 里设上。不设 `setTransition` 的话 `transit` 永远是 0，`nextAnim` 才是 `setCustomAnimations` 的资源。

另外两个坑：① 直接 `remove` 一个 Fragment **不会执行 exit 动画**（只有 replace/出栈才会）；② 多事务叠加（pop 的同时 add）会让动画打架，务必配合 `setReorderingAllowed(true)` 或把动画做成可延时启动的属性动画。

---

### Q17：Fragment 的"可见性"到底该用什么判断？`onHiddenChanged`、`getUserVisibleHint`、`isVisible`、`isMenuVisible` 的区别？

**答**：四个东西来源不同：

| API | 谁设置 | 触发时机 | 语义 |
| --- | --- | --- | --- |
| `onHiddenChanged(boolean)` | `show/hide` 事务 | 只在 show/hide 时 | `mHidden` 标记，**add/replace/重建都不回调** |
| `getUserVisibleHint()` | ViewPager（预加载逻辑） | `setUserVisibleHint` 调用时 | 只看"用户可见提示"，和生命周期状态无关 |
| `isVisible()` | FragmentManager（随 `mAdded` + `mHidden` 状态） | 生命周期变化时 | = `isAdded() && !isHidden()`，偏"生命周期可见" |
| `isResumed()` / `isAdding()` / `isRemoving()` / `isInLayout()` | 状态位 | — | 生命周期/添加态判断 |
| `isMenuVisible()` | `setHasOptionsMenu` 联动 | — | 只用于菜单分发，别拿来判可见性 |

结论：**不要用 `onHiddenChanged` 做懒加载**（ViewPager 场景它根本不回调）。ViewPager2 场景用 `setMaxLifecycle`；老 ViewPager 场景用 `setUserVisibleHint` + 标志位；Tabs 场景用 `onHiddenChanged` 处理"暂停/恢复视频"这类附加语义。切 Tab 时用 `isVisible()` 做兜底判断也行，但记得它在重建后的初值可能不符合预期。

---

### Q18：Fragment 与 Activity 通信的几种方案，各自的生命周期安全性？

**答**：四档（第十二章表）：

1. **接口回调**（Fragment 里定义 `interface`，Activity 实现，`onAttach` 里强转校验）：耦合只到接口，安全；但**必须在 `onDetach` 里把 listener 置 null**，否则 Fragment 持有 Activity。
2. **`setTargetFragment` + 手动调 `target.onActivityResult`**：耦合最紧（硬绑一个 Fragment 实例），但可以跨配置改变（target 随 Fragment 状态恢复）；多层嵌套在 support < 23.2 有 bug，已修复。**缺点**：男指一个 Fragment，不能广播。
3. **Activity 作用域共享 ViewModel**（`activityViewModels()`）：双向通信、**生命周期天然安全**（`viewLifecycleOwner` 自动解绑、View 销毁即停止订阅）、不产生直接引用。**现代首选**。
4. **`setFragmentResult` / `setFragmentResultListener`**（AndroidX 1.3+）：走 `FragmentResultOwner`，**零引用**，发布方不需要知道订阅方是谁，父子/兄弟都行。比方案 2 干净得多。

不推荐的：EventBus / 全局单例回调——事件可能来晚（订阅方还没创建）或来晚已销毁，且难追踪。

---

### Q19：xml 里定义的 `<fragment>` 与代码 add 的 Fragment，生命周期和事务行为有什么不同？

**答**：三点：

1. **时间不同**：xml 的 Fragment 在 `setContentView()` 期间由 LayoutInflater 创建，所以它的 `onAttach/onCreate` **早于**代码里 `commit` 的 Fragment（后者要等下一个消息循环）。
2. **View 创建路径不同**：xml Fragment 的 `mFromLayout == true`，View 由 `ensureInflatedFragmentView()` 在 `CREATED` 状态就提前 `performCreateView` 出来（在 `onActivityCreated` 之前）；代码 add 的 Fragment 则是在 `CREATED → ACTIVITY_CREATED` 这段里、`mContainer` 校验通过后才 `performCreateView` + `container.addView`。
3. **事务影响不同**：**xml 里定义的 Fragment 不受后续事务操作影响**——`add/remove/replace` 都不会动它。所以它是"钉死在布局里"的模块。它可以用 `android:tag` 作为 `findFragmentByTag` 的依据，也可以靠 `android:id`。

新项目换 `FragmentContainerView`（`android:name` 声明式）能拿到同样的"声明即创建"语义，同时还能接受事务操作内部容器（嵌套导航），比裸 `<fragment>` 更推荐。

---

### Q20：一个 Fragment 页面栈（A → B → C）在 Activity 重建后，怎么做到"完全无损恢复"？给一套完整编码清单。

**答**：按五步走：

**Step 1：Activity 里只在首次创建时投放 Fragment**

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.act_container);
    if (savedInstanceState == null) {           // 关键判空
        getSupportFragmentManager().beginTransaction()
                .replace(R.id.container, AFragment.newInstance(), TAG_A)
                .commit();
    }
    // 重建时：super 内部已经帮我们把 A/B/C 从 FRAGMENTS_TAG 里恢复了
}
```

**Step 2：每个页面的"当前子状态"自己存 Bundle**

```java
@Override
public void onSaveInstanceState(@NonNull Bundle outState) {
    super.onSaveInstanceState(outState);
    outState.putInt(KEY_TAB, currentTab);       // 滚动位置、当前 tab、表单草稿也存进来
}
```

**Step 3：重建后按 tag 找回，不要 new**

```java
Fragment a = fm.findFragmentByTag(TAG_A);
if (a == null) { /* 才 new */ }
```

**Step 4：避免"commit after onSaveInstanceState"**

```java
@Override
protected void onPostResume() {
    super.onPostResume();
    if (mPendingCommit) {   // 在 onActivityResult 里打的标记
        doCommit();
        mPendingCommit = false;
    }
}
```

**Step 5：消灭 View 泄漏**

```kotlin
override fun onDestroyView() {
    _binding = null
    unbinder?.unbind()
    super.onDestroyView()
}
```

再配上：Fragment 用 `newInstance()` + `setArguments` 传参（保证无参构造存在）、`onDetach` 里 `listener = null`、协程用 `viewLifecycleOwner.lifecycleScope`、异步回调 commit 用 `commitAllowingStateLoss`。这样在旋转 + 内存回收 + 进程重建三条路径下都能无损恢复。

---

### 补充速答（15 秒版）

| 问 | 答 |
| --- | --- |
| Fragment 能不能脱离 Activity 存在？ | 不能，`mHost` 为空就什么都干不了，`startActivityForResult` 直接抛 `IllegalStateException` |
| 为什么 Fragment 要有无参构造？ | 系统重建时只能反射调默认构造，参数必须走 `setArguments` 的 Bundle |
| `commit` 和 `commitNow` 能互相替代吗？ | 不能：`commitNow` 不能入回退栈，且顺序不保证 |
| `replace` 和 `remove`+`add` 一样吗？ | 逻辑等价但事务优化不同：`expandOps` 会把 `replace` 展开成 remove+add |
| `popBackStack(0, 0)` 是什么意思？ | id=0 表示**全部出栈** |
| `getFragments()` 和 `getBackStackEntryAt()` 是一回事？ | 不是，前者可能含 null 洞，后者是回退栈条目 |
| Fragment 的 View 销毁后，Fragment 对象还在吗？ | 旧状态机下还在（只是 View=null）；AndroidX 新状态管理器下明确"Fragment 状态与 View 状态分离" |
| `isAdded()` 什么时候为 true？ | 事务真正执行完、`addFragment` 之后；commit 后立刻调仍是 false |
| 嵌套 Fragment 用哪个 Manager？ | `getChildFragmentManager()`（子） / `getParentFragmentManager()`（外） |
| 返回键顺序？ | 先弹 Fragment 回退栈，栈空了才 finish Activity |

---

## 面试追问补充：18-Fragment全链路专题

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：18-Fragment全链路专题 的核心抽象是什么，边界在哪里？**  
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

