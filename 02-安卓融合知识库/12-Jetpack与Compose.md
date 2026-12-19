# Jetpack 组件与 Jetpack Compose 深度解析


## 相关文档

- [[10-三方框架源码解析]]
- [[11-架构-组件化-插件化-热修复]]
- [[23-构建打包与编译插桩体系]]
- [[24-三方框架与工程库补遗]]
- [[03-Kotlin与协程]]
- [[08-UI体系-绘制事件与刷新]]
- [[18-Fragment全链路专题]]

---

本文面向有 3 年以上 Android 开发经验的工程师，基于 `07-源码/Jetpack-*` 系列笔记、`jetpack/Lifecycle|LiveData|ViewModel 源码解析` 三篇源码分析，以及 `compose大合集，拥抱新技术.pdf` 全文精读整理而成。凡是源文档未覆盖、由笔者依据官方实现补充的内容，均以 `[补充]` 标注，便于你区分"文档结论"与"扩展结论"。

---

## 一、Jetpack 全景与官方架构指导

### 1.1 Jetpack 是什么

Android Jetpack（Google I/O 2018 发布）是一套**组件 + 工具 + 架构指导**的集合，把既有的 Support 库与 Architecture Components（AAC）统一到 `androidx.*` 命名空间下，分为四大类：Architecture（架构）、Foundation（基础）、Behavior（行为）、UI（界面）。

关键性质：**Jetpack 以"未捆绑"（unbundled）库的形式提供，不属于 Android 平台本身**。这带来两个直接推论：

- Jetpack 可以独立发版、独立升级，不必等系统 OTA；
- Jetpack 的代码需要在应用启动时加载，并可能被 JIT 解释执行——这正是后来 Compose 需要 **Baseline Profile**（见 16.7）做 AOT 预热补偿的根本原因。

四大类代表性组件：

| 分类 | 代表组件 | 解决的问题 |
| --- | --- | --- |
| Architecture | Lifecycle / LiveData / ViewModel / Room / WorkManager / Navigation / DataBinding / Paging / Hilt | 生命周期、数据持久化、后台任务、导航、依赖注入 |
| Foundation | AppCompat / Android KTX / Test / Multidex | 向后兼容、Kotlin 扩展、测试 |
| Behavior | Media / Notifications / Permissions / Share / Slices | 与系统行为集成 |
| UI | Compose / Fragment / Layout / Emoji / Palette / WebKit | 界面构建与呈现 |

### 1.2 通用架构原则：关注点分离 + Model 驱动 UI

源文档 `Jetpack-AAC-1.md` 给出的两条核心原则，是所有 Jetpack 组件设计动机之源，必须能用自己的话讲出来：

**原则一：不要在应用组件中存储数据或状态，组件之间不要相互依赖。**

理由是 Android 应用由多个可在 Manifest 中声明的组件（Activity / Service / BroadcastReceiver / ContentProvider）构成，它们可以被**单独且无序地启动**，并且**随时可能被系统或用户销毁**。开发者不拥有这些类的生命周期——它们只是"操作系统与你的应用之间的胶合类"。

**原则二：用持久化的 Model 驱动 UI。**

持久化 Model 独立于应用组件，不受系统控制，因此天然隔离了生命周期问题；同时当进程被杀（释放资源）或网络不可用时，用户数据仍然可用。

由此推导出第三条实践原则：**Repository 必须指定一个"单一数据源"（Single Source of Truth）**。多个后端接口返回同类数据时，若 Repository 直接把网络结果返回给 UI，两次请求的间隙里服务端数据可能已变更，导致界面显示冲突。正确做法是：网络数据只写入数据库，由数据库作为唯一数据源向 UI 发通知。

### 1.3 官方推荐架构（ASCII 结构图）

```
        +-------------------------------------------------------------+
        |                    Activity / Fragment                      |
        |   (只做 UI 与 OS 交互，不持有数据，不持有业务逻辑)              |
        +--------------------------+----------------------------------+
                                   | observe(LiveData / StateFlow)
                                   v
        +-------------------------------------------------------------+
        |                        ViewModel                            |
        |  - 持有 UI State，暴露可观察数据流                            |
        |  - 不持有 View / Activity Context                            |
        |  - 配置变更时存活（ViewModelStore）                           |
        +--------------------------+----------------------------------+
                                   | 调用（委托，不自己发网络请求）
                                   v
        +-------------------------------------------------------------+
        |                       Repository                            |
        |  - 对上层透明：ViewModel 不知道数据来自网络还是 DB            |
        |  - 指定 Single Source of Truth（通常是 Room）                |
        +-------------+---------------------------+-------------------+
                      |                           |
                      v                           v
        +----------------------+      +--------------------------+
        |   Remote DataSource  |      |   Local DataSource(Room) |
        |   Retrofit / OkHttp  |      |   Room / DataStore / File|
        +----------------------+      +--------------------------+
                      |                           ^
                      |  网络结果只写入 DB          |
                      +---------------------------+
                            DB 变更自动通知 UI
```

### 1.4 Resource 与 NetworkBoundResource（源文档核心代码）

`Jetpack-AAC-1.md` 中给出的 `Resource<T>` 与 `NetworkBoundResource` 是"数据库 + 网络"混合加载的经典范式，面试高频：

```java
public class Resource<T> {
    @NonNull public final Status status;   // SUCCESS / ERROR / LOADING
    @Nullable public final T data;
    @Nullable public final String message;

    public static <T> Resource<T> success(@NonNull T data) { return new Resource<>(SUCCESS, data, null); }
    public static <T> Resource<T> error(String msg, @Nullable T data) { return new Resource<>(ERROR, data, msg); }
    public static <T> Resource<T> loading(@Nullable T data) { return new Resource<>(LOADING, data, null); }
}
```

`NetworkBoundResource` 的决策树（纯文本）：

```
            [start]
               |
      result.setValue(Resource.loading(null))
               |
      addSource(loadFromDb())  -- 先读磁盘
               |
        shouldFetch(dbData)?
          /            \
        no              yes
         |                |
   setValue(success)  addSource(dbSource -> loading(dbData))   // 先展示缓存
         |                |
         |           addSource(createCall())
         |                |
         |        response.isSuccessful()?
         |          /              \
         |        yes               no
         |         |                 |
         |    saveCallResult()   setValue(error(...))
         |    (diskIO 线程)
         |         |
         |   addSource(loadFromDb())  // 重新从 DB 加载，保证单一数据源
         |         |
         |    setValue(success)
         v         v
        [end: UI 始终只绑定 DB]
```

要点：**网络结果绝不直接送给 UI**——`saveCallResult` 写库后，重新 `loadFromDb()` 再发 success。这样既保证单一数据源，又避免"DB 无变更时不触发通知"导致的 UI 卡死。

### 1.5 常见误区（源文档明确指出的坑）

- `LiveDataReactiveStreams.fromPublisher` **不处理 Publisher 的 onError**，异常会传播到主线程直接崩溃；必须先用 `onErrorReturn` 之类操作符把错误转成数据态。
- DataBinding 在复杂项目中编译构建问题多，源文档结论是"大项目入不敷出，不建议使用"（见第八章）。
- ViewModel 绝不能观察生命周期感知对象（如 LiveData）——它自己没有 LifecycleOwner。

---

## 二、Lifecycle：生命周期感知的基石

### 2.1 核心类关系

| 角色 | 类 | 职责 |
| --- | --- | --- |
| 生命周期拥有者 | `LifecycleOwner` | 只有 `getLifecycle()` 一个方法 |
| 生命周期抽象 | `Lifecycle`（抽象类） | 定义 `addObserver` / `removeObserver` / `getCurrentState` |
| 生命周期实现 | `LifecycleRegistry` | 真正的状态机与分发中心 |
| 观察者标记 | `LifecycleObserver`（空接口） | 用户实现 |
| 观察者适配 | `LifecycleEventObserver` / `FullLifecycleObserver` / `DefaultLifecycleObserver` | 真正的回调接口 |
| 观察者包装 | `ObserverWithState` | 持有 observer + 当前 State |

```java
public interface LifecycleOwner {
    Lifecycle getLifecycle();
}
```

`ComponentActivity` 中的实现：

```java
private final LifecycleRegistry mLifecycleRegistry = new LifecycleRegistry(this);

public Lifecycle getLifecycle() {
    return mLifecycleRegistry;
}
```

### 2.2 State / Event 状态机（ASCII）

`Lifecycle` 内部定义两个枚举。**Event 是"瞬间发生的事件"，State 是"持续的状态"**，二者通过 `getStateAfter(event)` / `upEvent(state)` / `downEvent(state)` 互相映射。

```
  Event:  ON_CREATE    ON_START    ON_RESUME
             |            |            |
             v            v            v
  State: INITIALIZED --> CREATED --> STARTED --> RESUMED
             ^            ^            ^            |
             |            |            |            |
  Event:     |        ON_STOP      ON_PAUSE         |
             |            ^            ^            |
             |            |            |            |
          ON_DESTROY <----+            +------------+
             |
             v
  State:  DESTROYED  （终态，不可逆）
```

记忆法：**Event 到达后，State 落在"该 Event 之后"的位置**。

- `ON_CREATE` 之后 → `CREATED`
- `ON_START` 之后 → `STARTED`
- `ON_RESUME` 之后 → `RESUMED`
- `ON_PAUSE` 之后 → `STARTED`（回退）
- `ON_STOP` 之后 → `CREATED`（回退）
- `ON_DESTROY` 之后 → `DESTROYED`

`State.isAtLeast(state)` 就是 `compareTo(state) >= 0`，因为枚举是按"生命周期推进顺序"声明的。这也是 `LiveData.shouldBeActive()` 的实现基础。

### 2.3 事件注入：ReportFragment 与 ActivityLifecycleCallbacks

`ComponentActivity.onCreate` 中注入：

```java
protected void onCreate(@Nullable Bundle savedInstanceState) {
    ....
    ReportFragment.injectIfNeededIn(this);
}
```

```java
public static void injectIfNeededIn(Activity activity) {
    if (Build.VERSION.SDK_INT >= 29) {
        // API 29+ 直接用 ActivityLifecycleCallbacks，无需 Fragment
        activity.registerActivityLifecycleCallbacks(new LifecycleCallbacks());
    }
    android.app.FragmentManager manager = activity.getFragmentManager();
    if (manager.findFragmentByTag(REPORT_FRAGMENT_TAG) == null) {
        // 向 Activity 增加一个无界面的 Fragment
        manager.beginTransaction().add(new ReportFragment(), REPORT_FRAGMENT_TAG).commit();
        manager.executePendingTransactions();
    }
}
```

**设计本质**：这与 Glide 监听生命周期的方案完全同构——**注入一个无 UI 的 Fragment，把 Activity 的生命周期回调"桥接"出来**，从而零侵入地解耦。API 29 之后系统提供了 `ActivityLifecycleCallbacks`，就不再需要 Fragment 中转。

`ReportFragment` 在各回调中分发：

```java
@Override
public void onActivityCreated(Bundle savedInstanceState) {
    super.onActivityCreated(savedInstanceState);
    dispatchCreate(mProcessListener);
    dispatch(Lifecycle.Event.ON_CREATE);
}
@Override
public void onStart() {
    super.onStart();
    dispatchStart(mProcessListener);
    dispatch(Lifecycle.Event.ON_START);
}
@Override
public void onResume() {
    super.onResume();
    dispatchResume(mProcessListener);
    dispatch(Lifecycle.Event.ON_RESUME);
}
// onPause -> ON_PAUSE, onStop -> ON_STOP, onDestroy -> ON_DESTROY
```

```java
static void dispatch(@NonNull Activity activity, @NonNull Lifecycle.Event event) {
    if (activity instanceof LifecycleOwner) {
        Lifecycle lifecycle = ((LifecycleOwner) activity).getLifecycle();
        if (lifecycle instanceof LifecycleRegistry) {
            ((LifecycleRegistry) lifecycle).handleLifecycleEvent(event);
        }
    }
}
```

### 2.4 事件分发时序图（ASCII）

```
Activity.onCreate()
   |
   +-- ReportFragment.injectIfNeededIn(this)
   |        +-- add(ReportFragment)            [API < 29]
   |        +-- registerActivityLifecycleCallbacks(LifecycleCallbacks)  [API >= 29]
   |
Activity.onStart()  --> ReportFragment.onStart()
   |                        |
   |                        +-- dispatch(ON_START)
   |                              +-- LifecycleRegistry.handleLifecycleEvent(ON_START)
   |                                    +-- State next = getStateAfter(ON_START) == STARTED
   |                                    +-- moveToState(STARTED)
   |                                          +-- mState = STARTED
   |                                          +-- sync()
   |                                                +-- isSynced()? -> false
   |                                                +-- forwardPass(): 从 mObserverMap 尾部向前
   |                                                      +-- ObserverWithState.dispatchEvent(ON_START)
   |                                                            +-- mState = min(mState, newState)
   |                                                            +-- LifecycleEventObserver.onStateChanged(owner, ON_START)
   |                                                            +-- mState = newState
   v
Activity.onResume() --> ... ON_RESUME ... 同上，推进到 RESUMED
```

### 2.5 addObserver 与"版本对齐"算法（重点源码）

`LifecycleRegistry.addObserver`：

```java
@Override
public void addObserver(@NonNull LifecycleObserver observer) {
    State initialState = mState == DESTROYED ? DESTROYED : INITIALIZED;
    ObserverWithState statefulObserver = new ObserverWithState(observer, initialState);
    ObserverWithState previous = mObserverMap.putIfAbsent(observer, statefulObserver);
    if (previous != null) {
        return;   // 重复添加直接忽略（幂等）
    }
    LifecycleOwner lifecycleOwner = mLifecycleOwner.get();
    if (lifecycleOwner == null) {
        return;   // owner 已被 GC
    }
    boolean isReentrance = mAddingObserverCounter != 0 || mHandlingEvent;
    State targetState = calculateTargetState(observer);
    mAddingObserverCounter++;
    // 关键：把新观察者的状态"追赶"到当前宿主状态
    while ((statefulObserver.mState.compareTo(targetState) < 0
            && mObserverMap.contains(observer))) {
        pushParentState(statefulObserver.mState);
        statefulObserver.dispatchEvent(lifecycleOwner, upEvent(statefulObserver.mState));
        popParentState();
        targetState = calculateTargetState(observer);
    }
    if (!isReentrance) {
        sync();
    }
    mAddingObserverCounter--;
}
```

这段 while 循环是整个 Lifecycle 最容易被追问的地方，它解决的是**"迟到注册"问题**：

举例：Activity 已经 `onResume`（`mState == RESUMED`），此时在 `onResume` 之后才 `addObserver`。新观察者的 `initialState == INITIALIZED`，如果不补偿，它就永远收不到 `ON_CREATE` / `ON_START` / `ON_RESUME`，状态与宿主不一致。于是循环用 `upEvent()` 逐级把事件**补发**给它：

```
INITIALIZED --upEvent--> ON_CREATE --> CREATED
CREATED     --upEvent--> ON_START  --> STARTED
STARTED     --upEvent--> ON_RESUME --> RESUMED  (等于 targetState，退出)
```

**这就是 LiveData 粘性事件在 Lifecycle 层的同源设计**：注册即补齐到当前状态。

`ObserverWithState` 的 dispatchEvent：

```java
static class ObserverWithState {
    State mState;
    LifecycleEventObserver mLifecycleObserver;

    ObserverWithState(LifecycleObserver observer, State initialState) {
        mLifecycleObserver = Lifecycling.lifecycleEventObserver(observer);
        mState = initialState;
    }

    void dispatchEvent(LifecycleOwner owner, Event event) {
        State newState = getStateAfter(event);
        mState = min(mState, newState);      // 先取小，防止"倒灌"期间状态跳变
        mLifecycleObserver.onStateChanged(owner, event);
        mState = newState;                   // 回调完成后再更新
    }
}
```

`mState = min(mState, newState)` 是**防重入保护**：回调中如果又 add/remove 了观察者或改变了状态，`mState` 不会被错误地抬升，从而保证 `sync()` 能正确处理。

### 2.6 Lifecycling：观察者适配器（装饰者模式）

```java
static LifecycleEventObserver lifecycleEventObserver(Object object) {
    boolean isLifecycleEventObserver = object instanceof LifecycleEventObserver;
    boolean isFullLifecycleObserver  = object instanceof FullLifecycleObserver;
    if (isLifecycleEventObserver && isFullLifecycleObserver) {
        return new FullLifecycleObserverAdapter((FullLifecycleObserver) object,
                (LifecycleEventObserver) object);
    }
    if (isFullLifecycleObserver) {
        return new FullLifecycleObserverAdapter((FullLifecycleObserver) object, null);
    }
    if (isLifecycleEventObserver) {
        return (LifecycleEventObserver) object;
    }
    final Class<?> klass = object.getClass();
    int type = getObserverConstructorType(klass);
    if (type == GENERATED_CALLBACK) {
        // APT 生成的 _LifecycleAdapter
        List<Constructor<? extends GeneratedAdapter>> constructors = sClassToAdapters.get(klass);
        if (constructors.size() == 1) {
            GeneratedAdapter generatedAdapter = createGeneratedAdapter(constructors.get(0), object);
            return new SingleGeneratedAdapterObserver(generatedAdapter);
        }
        GeneratedAdapter[] adapters = new GeneratedAdapter[constructors.size()];
        for (int i = 0; i < constructors.size(); i++) {
            adapters[i] = createGeneratedAdapter(constructors.get(i), object);
        }
        return new CompositeGeneratedAdaptersObserver(adapters);
    }
    // 兜底：反射
    return new ReflectiveGenericLifecycleObserver(object);
}
```

三条路线的代价对比：

| 方式 | 条件 | 性能 | 说明 |
| --- | --- | --- | --- |
| `DefaultLifecycleObserver`（Java 8 接口） | 实现接口 | 最好 | 无任何 APT / 反射，Google 推荐 |
| APT 生成 Adapter | 使用 `@OnLifecycleEvent` 且引入了 `lifecycle-compiler` | 中 | 编译期生成 `Xxx_LifecycleAdapter` |
| `ReflectiveGenericLifecycleObserver` | 只有 `@OnLifecycleEvent` 注解、无 APT | 最差 | 运行时反射扫描方法 + 缓存 |

注意：`@OnLifecycleEvent` **已被废弃**，官方推荐 `DefaultLifecycleObserver`。原因正是第三条路线的反射成本以及注解处理器的编译开销。

### 2.7 sync：forward / backward 双遍历与"事件倒灌"

```java
public void handleLifecycleEvent(@NonNull Lifecycle.Event event) {
    State next = getStateAfter(event);
    moveToState(next);
}

private void moveToState(State next) {
    if (mState == next) return;
    mState = next;
    if (mHandlingEvent || mAddingObserverCounter != 0) {
        // 正在分发中：只置标志位，由外层循环再跑一次 sync
        mNewEventOccurred = true;
        return;
    }
    mHandlingEvent = true;
    sync();
    mHandlingEvent = false;
}

private void sync() {
    LifecycleOwner lifecycleOwner = mLifecycleOwner.get();
    if (lifecycleOwner == null) {
        throw new IllegalStateException("LifecycleOwner of this LifecycleRegistry is already"
                + "garbage collected. It is too late to change lifecycle state.");
    }
    while (!isSynced()) {
        mNewEventOccurred = false;
        if (mState.compareTo(mObserverMap.eldest().getValue().mState) < 0) {
            backwardPass(lifecycleOwner);      // 回退：从队头 -> 队尾
        }
        Entry<LifecycleObserver, ObserverWithState> newest = mObserverMap.newest();
        if (!mNewEventOccurred && newest != null
                && mState.compareTo(newest.getValue().mState) > 0) {
            forwardPass(lifecycleOwner);       // 前进：从队尾 -> 队头
        }
    }
    mNewEventOccurred = false;
}
```

为什么两个方向？

`mObserverMap` 是 `FastSafeIterableMap`（一个支持安全遍历的 LinkedHashMap），**保持观察者添加顺序**。前进（生命周期变好）时后添加的观察者应该**最后**收到事件（先注册者先感知）；回退（生命周期变差）时应该**反过来**，后添加的先收到（栈式语义）。更重要的是：

- 前进从 newest 开始往回（因为 newest 通常状态最新/最高，先推进它才能让 eldest 落后从而被 forwardPass 的内部循环推进）；
- 遍历过程中如果有新事件到来（`mNewEventOccurred = true`），立刻中断本轮，`while (!isSynced())` 再跑一轮——这就是"边分发边变化"的正确性保证。

所谓的**"事件倒灌"**：严格说 Lifecycle 层是"状态补齐"，不是 bug；真正让用户困惑的倒灌发生在 LiveData（见 3.4），其根因与这里的"注册即补齐"一脉相承。

### 2.8 实践要点与坑

- `addObserver` 幂等（同一实例重复添加无效），但**匿名对象每次都是新实例**，会重复添加。
- `LifecycleRegistry` 持有 `LifecycleOwner` 是 `WeakReference`，但 `ObserverWithState` 持有 observer 是强引用——`observeForever` 不移除会泄漏（LiveData 场景）。
- 不要在 `ON_DESTROY` 里做耗时操作；`DESTROYED` 是终态，之后再 addObserver 会直接以 DESTROYED 初始化且不再分发。
- Lifecycle 事件分发**只在主线程**。`LifecycleRegistry` 有 `assertMainThread`。

---

## 三、LiveData：可观察的数据持有者

### 3.1 定位与优点

源文档 `Jetpack-AAC-2.md` 列出的优点，面试可以直接背，但要能解释机制：

- **确保 UI 符合数据状态**（数据驱动）；
- **无内存泄漏**：`LifecycleBoundObserver` 在 DESTROYED 时自动移除；
- **不会因停止的 Activity 崩溃**：非活跃观察者不回调，避免 `onSaveInstanceState` 后 commit Fragment 之类的崩溃；
- **不需要手动管理生命周期**；
- **始终保持最新数据**：非活跃 -> 活跃时会收到最新值（粘性）；
- **配置变更后立即可用**：ViewModel + LiveData 组合；
- **共享资源**：单例 LiveData 包装系统服务。

**活跃状态的定义**：Observer 的 Lifecycle 处于 `STARTED` 或 `RESUMED`。

### 3.2 观察者激活链路（ASCII 时序图）

```
liveData.observe(owner, observer)
   |
   +-- assertMainThread("observe")
   +-- owner.getLifecycle().getCurrentState() == DESTROYED ? return
   +-- wrapper = new LifecycleBoundObserver(owner, observer)
   +-- mObservers.putIfAbsent(observer, wrapper)
   +-- owner.getLifecycle().addObserver(wrapper)      <---- 接入 Lifecycle
                    |
    [生命周期变化]   v
   LifecycleRegistry.sync() -> ObserverWithState.dispatchEvent()
                    |
                    v
   LifecycleBoundObserver.onStateChanged(source, event)
                    |
                    +-- currentState == DESTROYED ? removeObserver(mObserver); return
                    +-- activeStateChanged(shouldBeActive())
                                |
                                +-- mActive = newActive
                                +-- mActiveCount += (mActive ? 1 : -1)
                                +-- 0 -> 1: onActive()        [钩子]
                                +-- 1 -> 0: onInactive()      [钩子]
                                +-- mActive == true: dispatchingValue(this)
                                            |
                                            v
                                      considerNotify(wrapper)
                                            |
                                            +-- !mActive              -> return
                                            +-- !shouldBeActive()     -> activeStateChanged(false)
                                            +-- mLastVersion >= mVersion -> return   <== 版本闸门
                                            +-- mLastVersion = mVersion
                                            +-- observer.onChanged(mData)
```

### 3.3 observe / LifecycleBoundObserver（源码）

```java
public void observe(@NonNull LifecycleOwner owner, @NonNull Observer<? super T> observer) {
    assertMainThread("observe");
    if (owner.getLifecycle().getCurrentState() == DESTROYED) {
        return;   // 已销毁，直接丢弃
    }
    LifecycleBoundObserver wrapper = new LifecycleBoundObserver(owner, observer);
    ObserverWrapper existing = mObservers.putIfAbsent(observer, wrapper);
    if (existing != null && !existing.isAttachedTo(owner)) {
        throw new IllegalArgumentException("Cannot add the same observer with different lifecycles");
    }
    if (existing != null) {
        return;
    }
    owner.getLifecycle().addObserver(wrapper);
}
```

注意这一行异常：**同一个 observer 实例不能在两个不同 LifecycleOwner 上 observe**。原因是 `LifecycleBoundObserver` 只持有一个 owner，若允许会成为隐蔽的生命周期 bug。

```java
@Override
boolean shouldBeActive() {
    return mOwner.getLifecycle().getCurrentState().isAtLeast(STARTED);
}

@Override
public void onStateChanged(@NonNull LifecycleOwner source, @NonNull Lifecycle.Event event) {
    if (mOwner.getLifecycle().getCurrentState() == DESTROYED) {
        removeObserver(mObserver);
        return;
    }
    activeStateChanged(shouldBeActive());
}

void activeStateChanged(boolean newActive) {
    if (newActive == mActive) return;
    mActive = newActive;
    boolean wasInactive = LiveData.this.mActiveCount == 0;
    LiveData.this.mActiveCount += mActive ? 1 : -1;
    if (wasInactive && mActive) {
        onActive();     // 0 -> 1：适合开始监听传感器 / 注册广播 / 开始定位
    }
    if (LiveData.this.mActiveCount == 0 && !mActive) {
        onInactive();   // 1 -> 0：适合取消注册（可结合 5s 延迟防抖）
    }
    if (mActive) {
        dispatchingValue(this);
    }
}
```

`dispatchingValue` 的中断-重入机制：

```java
void dispatchingValue(@Nullable ObserverWrapper initiator) {
    if (mDispatchingValue) {
        // 分发中又来了新数据：置脏标志，让当前分发结束后重跑
        mDispatchInvalidated = true;
        return;
    }
    mDispatchingValue = true;
    do {
        mDispatchInvalidated = false;
        if (initiator != null) {
            considerNotify(initiator);
            initiator = null;
        } else {
            for (Iterator<Map.Entry<Observer<? super T>, ObserverWrapper>> iterator =
                 mObservers.iteratorWithAdditions(); iterator.hasNext(); ) {
                considerNotify(iterator.next().getValue());
                if (mDispatchInvalidated) break;   // 有新值，中断本轮
            }
        }
    } while (mDispatchInvalidated);
    mDispatchingValue = false;
}

private void considerNotify(ObserverWrapper observer) {
    if (!observer.mActive) return;
    if (!observer.shouldBeActive()) {
        observer.activeStateChanged(false);
        return;
    }
    if (observer.mLastVersion >= mVersion) return;   // 关键闸门
    observer.mLastVersion = mVersion;
    observer.mObserver.onChanged((T) mData);
}
```

### 3.4 setValue 与版本管理：粘性事件的根因

```java
protected void setValue(T value) {
    assertMainThread("setValue");
    mVersion++;              // 版本 +1
    mData = value;
    dispatchingValue(null);  // null => 遍历所有观察者
}
```

**粘性事件（新注册的观察者立刻收到旧数据）的根因，三行代码讲清楚：**

1. `mVersion` 是 **LiveData 实例级**的，`mLastVersion` 是**观察者级**的，且新观察者的 `mLastVersion` 初始化为 `-1`（`START_VERSION`）；
2. 新观察者注册时，`Lifecycle` 的"状态补齐"机制（见 2.5）会把它的状态推进到 `STARTED`，触发 `activeStateChanged(true)` -> `dispatchingValue(this)`；
3. 此时 `mLastVersion(-1) < mVersion(比如 5)`，闸门放行，于是收到**上一次的旧值**。

所以：**LiveData 天生是"状态"（State）语义而非"事件"（Event）语义**。用 LiveData 发一次性事件（Toast / 导航 / 弹窗）必然踩坑，屏幕旋转后事件重放。

### 3.5 postValue：线程切换与"丢值"

```java
protected void postValue(T value) {
    boolean postTask;
    synchronized (mDataLock) {
        postTask = mPendingData == NOT_SET;   // 只有"水槽空着"才需要投任务
        mPendingData = value;                 // 无论如何都覆盖
    }
    if (!postTask) {
        return;   // 已有 pending 任务，直接返回
    }
    ArchTaskExecutor.getInstance().postToMainThread(mPostValueRunnable);
}

private final Runnable mPostValueRunnable = new Runnable() {
    @Override
    public void run() {
        Object newValue;
        synchronized (mDataLock) {
            newValue = mPendingData;
            mPendingData = NOT_SET;           // 取走后清空
        }
        setValue((T) newValue);
    }
};
```

**"多次 postValue 只保留最后一次"的完整因果链：**

```
线程 A: postValue(1) -> mPendingData == NOT_SET -> postTask = true
        mPendingData = 1 -> 投递 Runnable
线程 A: postValue(2) -> mPendingData = 1 != NOT_SET -> postTask = false
        mPendingData = 2 -> return（不再投递）
线程 A: postValue(3) -> 同上 -> mPendingData = 3
主线程: Runnable 执行 -> newValue = 3, mPendingData = NOT_SET -> setValue(3)
```

即：`mPendingData` 是**单槽变量**，不是队列；`postTask` 标志保证同一时刻最多只有一个 Runnable 在队。因此 1、2 被覆盖丢失。

这个设计是刻意的：**LiveData 表达"最新状态"，中间态无意义**。如果你真的需要每一个值，LiveData 本身就不是正确的工具（应该用 `Flow` / `Channel` / `SharedFlow`）。

补充两个推论：

- `postValue` 到主线程执行之间有延迟，期间 `getValue()` 返回的还是旧值；
- `postValue` 后立刻 `setValue`，可能最终值是 postValue 的值（Runnable 后执行）——**不要混用**。

**为什么 setValue 只能在主线程？** 三个理由：

1. `mObservers` 是 `SafeIterableMap`，不是线程安全容器，`dispatchingValue` 遍历期间若被并发修改需要 `iteratorWithAdditions` 的弱一致保证，仍然只在单线程下正确；
2. `mVersion++` / `mData =` 不是原子操作，多线程下会出现版本与数据错位；
3. 最根本的：LiveData 的回调最终要更新 UI，强制主线程可以省去所有线程切换成本，也让"UI 一定在主线程被更新"成为框架不变量。

`assertMainThread` 的实现：

```java
static void assertMainThread(String methodName) {
    if (!ArchTaskExecutor.getInstance().isMainThread()) {
        throw new IllegalStateException("Cannot invoke " + methodName + " on a background thread");
    }
}
```

### 3.6 observeForever

```java
@MainThread
public void observeForever(@NonNull Observer<? super T> observer) {
    assertMainThread("observeForever");
    AlwaysActiveObserver wrapper = new AlwaysActiveObserver(observer);
    ObserverWrapper existing = mObservers.putIfAbsent(observer, wrapper);
    if (existing instanceof LifecycleBoundObserver) {
        throw new IllegalArgumentException("Cannot add the same observer with different lifecycles");
    }
    if (existing != null) return;
    wrapper.activeStateChanged(true);   // 直接激活，永不解绑
}
```

`shouldBeActive()` 恒为 `true`，**没有 Lifecycle 感知，必须手动 `removeObserver`**，否则 Activity 泄漏。典型用途是 Application 级别的全局数据桥（如登录态），但要配合 `Application` 生命周期。

### 3.7 MediatorLiveData 与 Transformations

`MediatorLiveData` 是 LiveData 的子类，可 `addSource` 多个来源并在回调中合并。`Transformations` 的两个方法：

```java
// map：值的映射
LiveData<String> userName = Transformations.map(userLiveData, user -> user.name + " " + user.lastName);

// switchMap：值 -> 新的 LiveData（惰性、可切换数据源）
LiveData<User> user = Transformations.switchMap(userId, id -> getUser(id));
```

面试高频结论：**"每当你觉得 ViewModel 里需要一个 Lifecycle 对象时，switchMap 可能就是答案"**。因为 switchMap 的运算是惰性的——只有在存在活跃观察者时才会执行 `getUser(id)`，且会隐式携带观察者的生命周期信息。

`NetworkBoundResource` 就是 `MediatorLiveData` 的经典应用（见 1.4）。

### 3.8 事件型场景：SingleLiveEvent 与事件包装器

| 方案 | 原理 | 优点 | 缺点 |
| --- | --- | --- | --- |
| `SingleLiveEvent` | 用 `AtomicBoolean mPending` 标记，onChanged 后立刻置 false | 简单，能解决一次性消费 | 只支持单个观察者；第二个观察者收不到；本质是与框架对抗 |
| 事件包装器 `Event<T>`（Google 官方 Sample 的 `EventObserver`） | 数据类里放 `hasBeenHandled` 标志 | 支持多观察者各自消费 | 样板代码多；忘记判断就失效；旋转后仍会重放一次（状态保留则不会） |
| `Event` + `savedStateHandle` | 消费记录随 SavedState 保存 | 保证"只消费一次"进程级可靠 | 复杂度高 |
| **官方推荐：迁移到 `SharedFlow` / `Channel`** | 用 `Channel(Channel.BUFFERED)` 或 `MutableSharedFlow(replay = 0)` | 语义天然是事件；支持协程、背压 | 需要处理生命周期（`repeatOnLifecycle`） |

`SingleLiveEvent` 的核心实现（社区版本）：

```java
public class SingleLiveEvent<T> extends MutableLiveData<T> {
    private final AtomicBoolean mPending = new AtomicBoolean(false);

    @Override
    public void observe(LifecycleOwner owner, Observer<? super T> observer) {
        super.observe(owner, t -> {
            if (mPending.compareAndSet(true, false)) {
                observer.onChanged(t);
            }
        });
    }

    @Override
    public void setValue(T value) {
        mPending.set(true);
        super.setValue(value);
    }
}
```

**结论**：SingleLiveEvent 是"在状态容器上模拟事件语义"的权宜之计，Google 已明确不建议。新代码用 `SharedFlow(replay = 0, extraBufferCapacity = 1)`。

### 3.9 LiveData vs StateFlow vs Flow 对比（重点表格）

| 维度 | LiveData | StateFlow | SharedFlow | 冷 Flow |
| --- | --- | --- | --- | --- |
| 语义 | 状态（State） | 状态（State） | 事件（Event） | 数据流 |
| 初始值 | 可无值 | **必须有初始值** | 可无 | 可无 |
| 粘性 | 是（新观察者收最新） | 是（`replay=1`） | 可配置 `replay`（默认 0） | 每次订阅重新执行 |
| 去重 | 无（`setValue` 同值也发） | `Any.equals` 去重（同值不 emit） | 不去重 | 不去重 |
| 线程 | 强制主线程 setValue | 任意线程（`Dispatcher` 决定） | 任意线程 | 任意线程 |
| 生命周期感知 | 内建（LifecycleOwner） | 无（需 `repeatOnLifecycle` / `flowWithLifecycle`） | 同左 | 同左 |
| 背压 | 无（覆盖式） | 无（`conflated`） | 可配 `extraBufferCapacity` / `onBufferOverflow` | 有（挂起） |
| 协程/操作符 | 无 | 丰富（map / combine / debounce…） | 丰富 | 最丰富 |
| 丢值 | postValue 快速连续只留最后 | 快速 emit 中间值会被合并（`conflated`） | 可配置 | 不丢 |
| 平台依赖 | Android 专属 | Kotlin 跨平台 | Kotlin 跨平台 | Kotlin 跨平台 |
| 适用场景 | 传统 View 体系、简单 UI 状态 | 新项目的 UI 状态（首选） | 一次性事件（Toast/导航） | 流式数据、数据库/网络 |

### 3.10 迁移到 StateFlow 的实践

```kotlin
// ViewModel
class MyViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(UiState())
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    private val _events = MutableSharedFlow<UiEvent>(extraBufferCapacity = 1)
    val events: SharedFlow<UiEvent> = _events.asSharedFlow()
}

// Activity / Fragment
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        launch { viewModel.uiState.collect { render(it) } }
        launch { viewModel.events.collect { handleEvent(it) } }
    }
}

// Compose
val state by viewModel.uiState.collectAsStateWithLifecycle()
```

要点：

- `collectAsStateWithLifecycle()`（`lifecycle-runtime-compose`）会按 `STARTED` 停止收集，避免后台无谓重组；
- `repeatOnLifecycle` 在 `onStop` 时取消协程、`onStart` 时重启，**不要**用 `launchWhenStarted`（它只挂起不取消，上游仍在生产数据）。

---

## 四、ViewModel：配置变更中的数据宿主

### 4.1 定位与生命周期

ViewModel 用于**以生命周期感知的方式存储和管理 UI 相关数据**，并在配置变更（旋转、深色模式、语言、窗口尺寸变化）后继续保留。

"ViewModel 的范围"由创建它时传给 `ViewModelProvider` 的 `ViewModelStoreOwner` 决定：Activity 的 `finish()` 或 Fragment 的 `detached`（且不再重建）才表示范围永久消失。**`Activity.recreate()` 不会销毁 ViewModel。**

### 4.2 老方案：HolderFragment + setRetainInstance（源文档）

`ViewModel` 早期版本（`ViewModelProviders.of(activity)`）依赖 `HolderFragment`：

```java
public static ViewModelStore of(@NonNull FragmentActivity activity) {
    if (activity instanceof ViewModelStoreOwner) {
        return ((ViewModelStoreOwner) activity).getViewModelStore();
    }
    // 否则创建 HolderFragment 承载 ViewModelStore
    return holderFragmentFor(activity).getViewModelStore();
}

private static HolderFragment createHolderFragment(FragmentManager fragmentManager) {
    HolderFragment holder = new HolderFragment();
    fragmentManager.beginTransaction().add(holder, HOLDER_TAG).commitAllowingStateLoss();
    return holder;
}
```

`HolderFragment` 里：

```java
public HolderFragment() {
    setRetainInstance(true);   // 关键：配置变更时 Fragment 不重建
}

@Override
public void onDestroy() {
    super.onDestroy();
    mViewModelStore.clear();   // Activity 真正销毁时清理
}
```

`setRetainInstance(true)` 让 Fragment 在配置变更时**不被销毁重建**，而只是短暂脱离 Activity 后再附着，于是它持有的 `ViewModelStore` 及其中所有 ViewModel 都存活。注意：若是**系统因内存回收而杀进程/杀 Activity**，`retainInstance` 不生效，Fragment 随之销毁。

Provider 的创建与缓存：

```java
public <T extends ViewModel> T get(@NonNull String key, @NonNull Class<T> modelClass) {
    ViewModel viewModel = mViewModelStore.get(key);
    if (modelClass.isInstance(viewModel)) {
        return (T) viewModel;         // 命中缓存
    }
    viewModel = mFactory.create(modelClass);
    mViewModelStore.put(key, viewModel);
    return (T) viewModel;
}
```

Factory 的两条分支（`AndroidViewModelFactory`）：是 `AndroidViewModel` 子类 → 用 `getConstructor(Application.class)` 反射创建；否则调用无参构造。

### 4.3 新方案：ComponentActivity + NonConfigurationInstances（[补充]）

`HolderFragment` / `ViewModelProviders` 已全部废弃。现在 `ComponentActivity` 直接实现 `ViewModelStoreOwner` 与 `HasDefaultViewModelProviderFactory`：

```java
// ComponentActivity（简化）
public ViewModelStore getViewModelStore() {
    if (mViewModelStore == null) {
        NonConfigurationInstances nc =
                (NonConfigurationInstances) getLastNonConfigurationInstance();
        if (nc != null) {
            // 配置变更后：直接拿回上一个 Activity 实例的 ViewModelStore
            mViewModelStore = nc.viewModelStore;
        }
        if (mViewModelStore == null) {
            mViewModelStore = new ViewModelStore();
        }
    }
    return mViewModelStore;
}

static final class NonConfigurationInstances {
    ViewModelStore viewModelStore;
    Object custom;
}

@Override
public final Object onRetainNonConfigurationInstance() {
    Object custom = onRetainCustomNonConfigurationInstance();
    ViewModelStore viewModelStore = mViewModelStore;
    if (viewModelStore == null && nc != null) {
        viewModelStore = nc.viewModelStore;
    }
    if (viewModelStore == null && custom == null) return null;
    NonConfigurationInstances nci = new NonConfigurationInstances();
    nci.custom = custom;
    nci.viewModelStore = viewModelStore;   // 把 Store 交给 AMS 跨 Activity 实例保存
    return nci;
}
```

同时在构造中注册销毁监听：

```java
getLifecycle().addObserver(new LifecycleEventObserver() {
    @Override
    public void onStateChanged(LifecycleOwner source, Lifecycle.Event event) {
        if (event == Lifecycle.Event.ON_DESTROY) {
            mContextAwareHelper.clearAvailableContext();
            if (!isChangingConfigurations()) {
                getViewModelStore().clear();   // 只有"非配置变更"的销毁才 clear
            }
        }
    }
});
```

**关键判断：`isChangingConfigurations()`**。若为 true（旋转/主题切换），说明马上会有新 Activity 实例来认领这个 ViewModelStore，因此**不 clear**。

### 4.4 配置变更存活结构图（ASCII）

```
   [Activity 实例 A]                       [Activity 实例 B（旋转后重建）]
           |                                          ^
           | onRetainNonConfigurationInstance()       | getLastNonConfigurationInstance()
           v                                          |
  +---------------------------+                       |
  | NonConfigurationInstances |  ---- AMS 持有 ---->---+
  |   - viewModelStore        |     (跨实例传递，不经 Bundle)
  |   - custom                |
  +---------------------------+
           |
           v
  +---------------------------+
  |      ViewModelStore       |
  |  HashMap<String, VM>      |
  |   "pkg.MyViewModel" -> VM |
  +---------------------------+
           |
           v
  +---------------------------+
  |   MyViewModel             |
  |   - uiState: StateFlow    |
  |   - viewModelScope        |
  +---------------------------+

  Activity.isChangingConfigurations() == true  -> 不 clear
  Activity.isChangingConfigurations() == false -> ViewModelStore.clear() -> VM.onCleared()
```

注意：这条链路**不经过 Bundle**，所以没有 Binder 事务 1MB 限制，也没有序列化开销——这是 ViewModel 能承载大列表而 `onSaveInstanceState` 不能的根本原因。同时它**不抗进程被杀**（`onSaveInstanceState` 才会写到磁盘）。

### 4.5 ViewModelStore / clear / onCleared / viewModelScope

```java
public class ViewModelStore {
    private final HashMap<String, ViewModel> mMap = new HashMap<>();

    final void put(String key, ViewModel viewModel) {
        ViewModel oldViewModel = mMap.put(key, viewModel);
        if (oldViewModel != null) oldViewModel.onCleared();
    }

    public final void clear() {
        for (ViewModel vm : mMap.values()) {
            vm.clear();          // -> onCleared() + 关闭 viewModelScope
        }
        mMap.clear();
    }
}
```

`viewModelScope` 的取消时机：

```kotlin
public val ViewModel.viewModelScope: CoroutineScope
    get() = ... CloseableCoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)

// ViewModel 内部
final void clear() {
    mCleared = true;
    // 关闭 Closeable 列表（viewModelScope 注册在其中）
    if (mBagOfTags != null) {
        for (Object value : mBagOfTags.values()) {
            closeWithRuntimeException(value);
        }
    }
    onCleared();
}
```

结论：**`viewModelScope` 在 `ViewModel.onCleared()` 之前被 `cancel()`**，也就是 Activity 真正 `finish()` 之后。因此 `viewModelScope` 里的请求不会因旋转而取消，但也不会泄漏到 Activity 之外。

一个易错点：`viewModelScope` 用的是 `SupervisorJob`，**子协程失败不会取消兄弟协程**，需要自己在 `launch` 里 try-catch 或配 `CoroutineExceptionHandler`。

### 4.6 SavedStateHandle（[补充]）

`SavedStateHandle` 解决 ViewModel "不抗进程死亡"的短板：它是一个 `Map<String, Any?>`，写入的数据会通过 `SavedStateRegistry` 进入 `onSaveInstanceState` 的 Bundle，进程被杀后重建时自动恢复。

```kotlin
class MyViewModel(private val savedStateHandle: SavedStateHandle) : ViewModel() {
    val query: StateFlow<String> = savedStateHandle.getStateFlow("query", "")
    fun onQueryChanged(q: String) { savedStateHandle["query"] = q }
}
```

要点：

- 只能放 `Bundle` 支持的类型（Parcelable / Serializable / 基础类型）；
- `getStateFlow` / `getLiveData` 提供了"可观察 + 可保存"的组合；
- 与 `ViewModel` 构造参数配合时需要 `AbstractSavedStateViewModelFactory` 或 Hilt 的 `@HiltViewModel`（Hilt 自动注入 SavedStateHandle）。

### 4.7 ViewModel 为什么不能持有 View / Context / Lifecycle

| 持有对象 | 后果 |
| --- | --- |
| `View` / `Activity` | Activity 重建时旧实例被 ViewModel 强引用 → 整个 Activity + View 树 + Bitmap 泄漏（LeakCanary 常见路径） |
| `Activity Context` | 同上，且可能拿到失效的 Configuration（主题/语言/密度） |
| `Lifecycle` / `LifecycleOwner` | ViewModel 生命周期长于它们，会引用到已销毁的 LifecycleOwner，触发 `IllegalStateException` |
| `Fragment` | Fragment 的 View 销毁但实例还在时，ViewModel 会指向错误的 Fragment |
| 回调 / 匿名内部类（持有 Activity） | 隐式泄漏，最隐蔽 |

**可以持有**：`Application`（用 `AndroidViewModel`）、Repository、UseCase、协程、数据对象。**必须清理**：监听器、BroadcastReceiver、LocationRequest——在 `onCleared()` 里做。

Hilt/Compose 场景下需要 Context 时，注入 `@ApplicationContext`。

### 4.8 Fragment 与 Activity 共享 ViewModel

```kotlin
// 作用域 = Activity：两个 Fragment 拿到同一实例
private val sharedVm: SharedViewModel by activityViewModels()

// 作用域 = Fragment 自身
private val vm: MyViewModel by viewModels()

// 作用域 = 父 Fragment（子 Fragment 之间共享）
private val parentVm: ParentViewModel by viewModels({ requireParentFragment() })

// 作用域 = Navigation 导航图（推荐，随 backstack 弹出自动清理）
private val graphVm: GraphViewModel by navGraphViewModels(R.id.nav_graph)
```

对应源文档中的写法（旧 API）：`ViewModelProviders.of(getActivity()).get(SharedViewModel::class.java)`——**关键就是传入 Activity 作为 owner**。

好处：Activity 不需要做任何事；Fragment 之间零耦合；一个 Fragment 消失另一个照常工作。

### 4.9 ViewModel vs onSaveInstanceState vs 持久化 对比（重点表格）

| 维度 | ViewModel | onSaveInstanceState / SavedStateHandle | 持久化（Room / DataStore / 文件） |
| --- | --- | --- | --- |
| 存活范围 | 配置变更 | 配置变更 + 进程被杀后重建 | 永久 |
| 存储媒介 | 内存（`NonConfigurationInstances`） | Binder 事务中的 Bundle（序列化到系统进程） | 磁盘 |
| 容量限制 | 无（受内存限制） | **Bundle 约 1MB（事务上限）**，超了 `TransactionTooLargeException` | 无 |
| 数据类型 | 任意对象 | Parcelable / Serializable / 基础类型 | 任意（需建模） |
| 读写成本 | 极低 | 中（序列化/反序列化，主线程） | 高（IO，需异步） |
| 典型内容 | 列表数据、加载状态、分页结果 | 输入内容、滚动位置、当前 Tab / 查询 key | 用户信息、离线缓存、草稿 |
| 生命周期钩子 | `onCleared()` | `onSaveInstanceState()` / `onCreate(savedInstanceState)` | 无 |

实践结论：**三者是互补而非互斥**。标准组合是——列表数据放 ViewModel，滚动位置与输入框内容放 SavedStateHandle，需要跨进程重启恢复的放持久化层。

---

## 五、Room：编译期生成的 SQLite 抽象层

### 5.1 三大组件与 APT 生成

| 组件 | 注解 | 作用 |
| --- | --- | --- |
| Database | `@Database(entities, version)` | 数据库持有者，必须继承 `RoomDatabase`，通常是抽象类 |
| Entity | `@Entity(tableName)` | 表映射，`@PrimaryKey` / `@ColumnInfo` / `@Ignore` |
| Dao | `@Dao` | 数据访问对象，接口或抽象类 |
| 类型转换 | `@TypeConverter` | 自定义类型 <-> 可存储类型 |
|  embedd | `@Embedded` | 嵌套对象展开列 |

Room 的本质是 **APT（注解处理器，Kotlin 下为 KAPT/KSP）+ 编译期 SQL 校验**：

```
  @Entity User           ---\
  @Dao UserDao           ---->  Room 注解处理器  --->  UserDao_Impl.java
  @Database AppDatabase  ---/        |                 AppDatabase_Impl.java
                                     |                 （含 SupportSQLiteOpenHelper）
                                     |
                                     +-- 编译期校验：SQL 语法、列名、返回类型、表名
                                         不匹配直接编译失败（不是运行时崩）
```

`_Impl` 类的核心内容（[补充]）：

- 每个 `@Query` 生成 `RoomSQLiteQuery`，预编译 `SQLiteStatement`；
- `@Insert` / `@Update` / `@Delete` 生成 `EntityInsertionAdapter` 等适配器，批量操作在**一个事务**内完成；
- 生成 `InvalidationTracker`，通过 SQLite `TRIGGER`（`room_table_modification_trigger`）监听表变更，从而驱动 `Flow`/`LiveData` 的自动刷新；
- 迁移校验：生成的 `AppDatabase_Impl` 里包含 `validateMigration()` 用的 schema 哈希。

### 5.2 Dao 与 suspend / 事务

```kotlin
@Dao
interface UserDao {
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(user: User)                  // suspend：Room 自动切到 IO 线程

    @Update
    suspend fun update(user: User)

    @Delete
    suspend fun delete(user: User)

    @Query("SELECT * FROM users WHERE id = :id")
    suspend fun getById(id: Long): User?

    @Query("SELECT * FROM users")
    fun observeAll(): Flow<List<User>>             // Flow：自动刷新，无需 suspend

    @Query("SELECT * FROM users")
    fun getAllLiveData(): LiveData<List<User>>     // LiveData：自动刷新

    @Transaction
    @Query("SELECT * FROM users")
    suspend fun getUsersWithOrders(): List<UserWithOrders>
}
```

要点：

- **`suspend` 函数不能被 `Transaction` 之外的调用嵌套**；Room 用 `withTransaction` 保证；
- Room 的 `suspend` 实现内部使用 `CoroutinesRoom.execute()`，把协程 `suspendCancellableCoroutine` 挂起后投递到 Room 的 `Executor`（默认是 `ArchTaskExecutor` 的 IO 池，可通过 `setQueryExecutor` 替换）；
- `Flow` 返回值**不需要 suspend**：Room 建立一个可观察查询，表变更时重新执行 SQL 并 emit；
- `@Transaction` 在 Dao 方法上会把整个方法包在一个事务里，`@Relation` 查询必须用 `@Transaction` 保证一致性。

### 5.3 与 LiveData / Flow / Paging 集成

- **LiveData**：`fun x(): LiveData<List<T>>`，首次订阅时执行查询，之后由 `InvalidationTracker` 触发刷新。
- **Flow**：`fun x(): Flow<List<T>>`，推荐；`Flow` 在收集结束时自动释放观察，比 LiveData 更可控。
- **Paging 2**：`fun x(): DataSource.Factory<Int, T>`，Room 自动生成 `PositionalDataSource`（用 LIMIT/OFFSET）。
- **Paging 3**：`fun x(): PagingSource<Int, T>`，Room 支持 `InvalidationTracker` 自动 `invalidate()`。

### 5.4 迁移 Migration 与 fallbackToDestructiveMigration

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE users ADD COLUMN avatar TEXT")
    }
}

Room.databaseBuilder(context, AppDatabase::class.java, "app.db")
    .addMigrations(MIGRATION_1_2, MIGRATION_2_3)
    // 缺迁移路径时的兜底：直接删库重建（生产环境慎用，会丢数据）
    .fallbackToDestructiveMigration()
    // 仅在特定版本区间允许破坏性迁移（更安全的做法）
    .fallbackToDestructiveMigrationOnDowngrade()
    .build()
```

配套工程要求：

```groovy
ksp { arg("room.schemaLocation", "$projectDir/schemas") }
```

并开启 `exportSchema = true`。导出的 JSON schema 是 Room 做**迁移正确性自动校验**的依据（`MigrationTestHelper`）。

| 迁移策略 | 适用 | 风险 |
| --- | --- | --- |
| `Migration(start, end)` 手动 SQL | 生产必备 | 手写 SQL 易错 |
| `AutoMigration`（`@AutoMigration(from=1, to=2)`） | 简单加列/改列名/加索引等 | 复杂变更不支持 |
| `fallbackToDestructiveMigration` | 仅 debug / 缓存型数据 | **用户数据全丢** |
| 降级 `fallbackToDestructiveMigrationOnDowngrade` | 回滚版本 | 同样丢数据 |

### 5.5 常见坑

- 主线程查询默认抛 `IllegalStateException`，可用 `allowMainThreadQueries()` 关闭（仅测试）；
- `Flow` 查询在同一事务中的写入可能不触发 emit（Room 的 transaction 语义）；
- 实体改动后忘记 `version++`，编译期报 "Migration didn't properly handle"；
- `@Query` 的返回字段与 Entity 字段不匹配会编译失败；
- 大量写入要显式用 `@Transaction` 或 `withTransaction {}`，否则每条一个事务（IO 放大百倍）；
- 用 `RoomDatabase.Callback` 做 `onCreate` 的初始化数据。

---

## 六、WorkManager：有约束的可靠后台任务

> [补充] 源文档中 WorkManager 仅在 `Jetpack-介绍.md` 中被提及定位，以下为完整扩展。

### 6.1 定位与选型（对比表）

| 场景 | 推荐方案 |
| --- | --- |
| 需要**保证执行**、可延迟、有约束（网络/充电/空闲） | **WorkManager** |
| 需要精确时间触发（闹钟、日历提醒） | `AlarmManager` |
| 前台任务（用户主动，需要即时） | 协程 / `Executor` |
| 与用户交互绑定的短任务 | 协程 + `viewModelScope` |
| 需要系统条件（网络恢复、充电）触发的一次性任务 | `JobScheduler` / WorkManager |
| 下载大文件 | `WorkManager` + 前台服务 / `DownloadManager` |
| 进程内即时后台任务 | `Executor` / 协程 |

WorkManager 的三个保证：

1. **可延迟但一定执行**：任务会写入内部 Room 数据库，进程杀掉、设备重启后仍能恢复执行；
2. **支持约束**：`NetworkType`、`RequiresCharging`、`RequiresBatteryNotLow`、`RequiresStorageNotLow`、`RequiresDeviceIdle`；
3. **向后兼容到 API 14**（无 Google Play 服务的设备也支持，退化到 AlarmManager + BroadcastReceiver）。

### 6.2 核心类与调度链路（ASCII）

```
   WorkRequest (OneTime / Periodic)
        |  enqueue
        v
   WorkManager  --->  WorkManagerImpl  --->  WorkContinuationImpl
        |
        v
   [Room DB] WorkSpec 表（持久化：id / state / constraints / input / output / run_attempt_count）
        |
        v
   Schedulers 集合（按 API 等级挑选，全部注册，各自判断 canRun()）
        |         |               |
        v         v               v
  SystemJobScheduler   GreedyScheduler    SystemAlarmScheduler / GcmScheduler
   (API 23+)           (无约束的即时任务)   (API 14-22 / 兼容)
        |
        v
   JobScheduler / AlarmManager
        |
        v
   Worker.doWork()  —— 在 WorkManager 的 TaskExecutor 后台线程执行
        |
        v
   Result.success() / failure() / retry()
        |
        v
   更新 WorkSpec.state -> 输出写入 DB -> 通过 LiveData/Flow 暴露给 UI
```

### 6.3 约束 Constraints 与加急工作

```kotlin
val constraints = Constraints.Builder()
    .setRequiredNetworkType(NetworkType.UNMETERED)
    .setRequiresCharging(true)
    .setRequiresBatteryNotLow(true)
    .setRequiresDeviceIdle(false)
    .setRequiresStorageNotLow(true)
    .build()

val request = OneTimeWorkRequestBuilder<UploadWorker>()
    .setConstraints(constraints)
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 10, TimeUnit.SECONDS)
    .setInputData(workDataOf("uri" to uriString))
    .build()

WorkManager.getInstance(context).enqueue(request)
```

**加急工作（Expedited Work）与 Android 12 限制**：

```kotlin
val request = OneTimeWorkRequestBuilder<UploadWorker>()
    .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)
    .build()
```

要点：

- Android 12（API 31）开始，**加急工作受"应用待机群组配额（App Standby Bucket quota）"限制**，配额耗尽时按 `OutOfQuotaPolicy` 退化（普通任务或直接丢弃）；
- 加急工作**不支持** `setRequiresDeviceIdle` / `setRequiresCharging` 这类会显著延迟的约束；
- 加急工作必须**显示通知**并以前台服务形式运行（否则会 `ForegroundServiceStartNotAllowedException`）；
- 加急工作**不能**是周期任务，也不能与周期任务链式串联。

### 6.4 底层调度器选择策略

| API / 环境 | 使用的调度器 | 说明 |
| --- | --- | --- |
| API 23+（且有 JobScheduler） | `SystemJobScheduler` | 首选，系统级批量调度、Doze 友好 |
| 无约束的即时任务（任何 API） | `GreedyScheduler` | 立即在当前进程执行，不依赖系统 |
| API 14–22 | `SystemAlarmScheduler` | `AlarmManager` + `BroadcastReceiver` 模拟 |
| 有 Google Play 服务且 API ≤ 22 | `GcmScheduler`（旧版 GCM Network Manager） | 新版 WorkManager 已逐步弱化 |

选择逻辑在 `Schedulers.createBestAvailableBackgroundScheduler()` 中，且 **所有 Scheduler 都会被注册**，由各自的 `hasLimitedSchedulingSlots()` 决定是否有槽位。这也是为什么同一任务在部分 ROM 上表现不一——部分国产 ROM 的 JobScheduler 实现被裁剪。

### 6.5 链式 / 唯一 / 周期任务

```kotlin
// 链式：串行
WorkManager.getInstance(ctx)
    .beginWith(listOf(filter1, filter2, filter3))  // 并行
    .then(compress)                                 // 之后串行
    .then(upload)
    .enqueue()

// 唯一工作：避免重复入队
WorkManager.getInstance(ctx).enqueueUniqueWork(
    "sync", ExistingWorkPolicy.KEEP, syncRequest     // KEEP / REPLACE / APPEND / APPEND_OR_REPLACE
)

// 周期任务：最小间隔 15 分钟
val periodic = PeriodicWorkRequestBuilder<SyncWorker>(15, TimeUnit.MINUTES)
    .setConstraints(constraints)
    .build()
```

### 6.6 常见坑

- 周期任务最小间隔 **15 分钟**（`MIN_PERIODIC_INTERVAL_MILLIS`），小于则自动上调；
- `doWork()` 有 **10 分钟**执行上限，超时会被系统停止（标记为 retry 或失败）；
- `Result.retry()` 配合 `BackoffPolicy`，默认最短退避 10 秒、最长 5 小时；
- `doWork()` 运行在后台线程，但**不能**假设是主线程；需要主线程时用 `CoroutineWorker` + `withContext(Dispatchers.Main)`；
- 观察结果用 `getWorkInfoByIdLiveData(id)` 或 `getWorkInfosForUniqueWorkLiveData(name)`；
- 进程被杀后 Worker 会重新执行，**`doWork()` 必须是幂等的**；
- 单元测试用 `WorkManagerTestInitHelper` + `TestDriver` 模拟约束满足。

---

## 七、Hilt 与 Dagger2：编译期依赖注入

### 7.1 DI 与 Dagger2 注解（源文档）

依赖注入的本质：**把对象的创建与注入交给容器**，让类之间松耦合。Dagger2 是"完全静态的编译期 DI 框架"，其指导原则是"生成的代码要模仿用户手写的代码"，从而解决反射型 DI（Guice/Dagger1）的性能问题。

| 注解 | 作用 |
| --- | --- |
| `@Inject` | ①标注字段：该字段由容器注入；②标注构造函数：该类可被容器创建 |
| `@Module` | 提供依赖的类 |
| `@Provides` | Module 中标注"提供依赖"的方法 |
| `@Binds` | Module 中标注"接口 -> 实现"的抽象方法（比 Provides 高效） |
| `@Component` | 注入器，把一组 Module 组装成完整的依赖图 |
| `@Subcomponent` | 子注入器，继承父 Component 的依赖 |
| `@Scope` | 自定义作用域元注解 |
| `@Singleton` | 预定义的 Scope，语义上表示"单例" |
| `@Named` / `@Qualifier` | 区分同类型的不同依赖 |
| `@Reusable` | 可能复用（不保证）的对象 |
| `Lazy<T>` / `Provider<T>` | 延迟加载 / 强制重新创建 |

### 7.2 APT 生成代码结构（ASCII）

```
  @Module AppModule  ---\
  @Component AppComponent -->  Dagger APT  -->  DaggerAppComponent.java
                                                   |
  @Inject 字段（Activity）                          v
                                        +-------------------------------+
                                        | DaggerAppComponent            |
                                        |  implements AppComponent      |
                                        |  - Provider<OkHttp> (DoubleCheck)|
                                        |  - void inject(BaseActivity a) |
                                        |      -> a.mExecutor = ...      |
                                        +-------------------------------+
```

生成代码的核心特征：

- 每个 `@Provides` 生成一个 `Provider<T>` 字段；
- 有 Scope 的 Provider 被 `DoubleCheck.provider()` 包装（双重检查锁单例）；
- `inject(XxxActivity activity)` 生成的是**直接字段赋值**：`activity.field = provider.get()`，没有任何反射；
- 依赖缺失在**编译期**报错："cannot be provided without an @Provides-annotated method"。

### 7.3 Scope 与 Component 层级

源文档的核心结论必须记住：

> **同一个 Component 实例中，标注了 Scope 的依赖只会被创建一次，其生命周期与 Component 实例一致；没有 Scope 的依赖每次注入都新建。`@Singleton` 与自定义 `@AppScope` 没有任何区别，只是语义上的命名。**

```java
@Scope
@Documented
@Retention(RetentionPolicy.RUNTIME)
public @interface AppScope {}
```

Scope 的三条铁律：

1. 一个 Component **只能有**一个 Scope 注解；
2. 子组件（Subcomponent）的 Scope **必须与父 Component 的 Scope 不同**；
3. 带 Scope 的绑定只能出现在带**相同 Scope** 的 Component 中。

"单例"的真相：**对象保存在 Component 实例中，而不是静态区**。Component 被 GC / 重建，单例就没了。用 Application 持有 Component 才能让"单例"稳定。

### 7.4 Subcomponent / dependencies / Lazy / Provider

| 机制 | 特点 |
| --- | --- |
| `@Component(dependencies = Parent.class)` | 父 Component 必须**显式暴露** getter 方法；两个 Component 是独立的对象图 |
| `@Subcomponent` | 隐式继承父图的所有绑定，父不需要暴露；父子有各自的 Scope；父声明返回子 Component 的工厂方法 |
| `dependencies` + `@Subcomponent.Builder` | 需要用 Builder 传参（如 `RequestModule`）时使用 |
| `Lazy<T>` | 首次 `get()` 时才创建，之后复用 |
| `Provider<T>` | 每次 `get()` 都创建新实例（无视 Scope） |

### 7.5 Hilt 的 Android 组件层级（[补充]）

```
  SingletonComponent (@Singleton, Application 级)
        |
        +-- ActivityRetainedComponent (@ActivityRetainedScoped)   // 跨配置变更
        |        |
        |        +-- ActivityComponent (@ActivityScoped)
        |                 |
        |                 +-- FragmentComponent (@FragmentScoped)
        |                          |
        |                          +-- ViewComponent (@ViewScoped)
        |                          +-- ViewWithFragmentComponent
        |
        +-- ServiceComponent (@ServiceScoped)
        +-- ViewModelComponent (@ViewModelScoped)
```

Hilt 相对 Dagger2 做了什么：

1. **预定义组件与作用域**，省去手写 Subcomponent；
2. **预定义 `@ApplicationContext` / `@ActivityContext` 限定符**；
3. **`@AndroidEntryPoint`** 通过 **ASM 字节码改写**（AGP Transform / AsmClassVisitorFactory）为 Activity/Fragment 生成注入代码，**不需要手写 `DaggerXxxComponent.create().inject(this)`**；
4. **`@HiltAndroidApp`** 生成 Application 级的 Component；
5. **`@HiltViewModel`** + `hiltViewModel()` 让 ViewModel 自动获得注入与 `SavedStateHandle`；
6. **`@EntryPoint`** 提供在非 Hilt 可注入类中访问依赖的逃生舱。

```kotlin
@HiltAndroidApp
class MyApp : Application()

@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
    @Inject lateinit var repo: UserRepository
}

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides
    @Singleton
    fun provideOkHttp(): OkHttpClient = OkHttpClient.Builder().build()

    @Binds
    abstract fun bindRepo(impl: UserRepositoryImpl): UserRepository
}

@HiltViewModel
class UserViewModel @Inject constructor(
    private val repo: UserRepository,
    savedStateHandle: SavedStateHandle
) : ViewModel()
```

### 7.6 Hilt vs Dagger2 vs Koin 对比（重点表格）

| 维度 | Dagger2 | Hilt | Koin |
| --- | --- | --- | --- |
| 注入时机 | 编译期（APT/KSP） | 编译期（APT + ASM 改写） | **运行期**（Kotlin DSL + 反射/无反射 ServiceLoader） |
| 生成代码 | 大量 `DaggerXxx` 类 | 同左 + 字节码注入 | 无 |
| 错误发现 | 编译期（依赖图不完整直接失败） | 编译期 | **运行时崩溃**（依赖未定义） |
| 编译速度 | 慢（APT + Stub 生成） | 慢（多一层 Transform），AGP 7.0 后优化 | **快**（无 APT） |
| 运行时性能 | 最好（纯方法调用，零反射） | 同 Dagger2 | 较差（`get()` 遍历定义表，2.x 后优化但仍有开销） |
| 学习成本 | 高（Component/Subcomponent/Scope 心智负担重） | 中（官方封装了大部分） | 低 |
| 与 Android 集成 | 手动 | **原生**（预定义组件层级） | 一般 |
| 多模块 | 需要精心设计 Component 依赖 | 支持（`@InstallIn` 可跨模块聚合） | 天然简单 |
| 动态化 / KMP | 弱 | 弱 | 强（纯 Kotlin） |
| 适用场景 | 极致性能、已有大型项目 | **Android 新项目首选** | 快速原型、KMM、小团队 |

### 7.7 常见坑

- `@AndroidEntryPoint` 注解 Activity 时，其依赖的 Fragment **也必须**加 `@AndroidEntryPoint`；
- `@AndroidEntryPoint` 不能同时用于基类与子类（会生成冲突）；
- `ViewModelComponent` 的 ViewModel 需要用 `@ViewModelScoped` 控制内部依赖的作用域；
- Hilt 与 Compose 集成需 `hilt-navigation-compose` 的 `hiltViewModel()`，才能拿到 NavGraph/Destination 作用域的 ViewModel（见 17.4）；
- 作用域用错（把 Activity 级依赖放 Singleton）会导致 Activity 泄漏；
- Hilt 与 Dagger 版本必须严格对应，AGP / Kotlin / Hilt 三者版本不匹配是编译失败高发区。

---

## 八、DataBinding 与 ViewBinding

### 8.1 DataBinding 原理

DataBinding 是编译期（APT）生成绑定类的库：

```
  layout/activity_main.xml (以 <layout> 为根)
        |
        +--> APT 生成 ActivityMainBinding.java（持有所有带 id 的 View 引用）
        +--> APT 生成 BR.java（类似 R.java，为 @Bindable 字段生成 id）
        +--> APT 生成 DataBinderMapperImpl（布局 -> Binding 类的映射表）
        +--> 解析 @{} 表达式，生成 setXxx / executeBindings()
```

核心机制：

- 布局变量通过 `binding.setVariable(BR.user, user)` 或直接 setter 注入；
- `BaseObservable` / `ObservableField` / `LiveData` 作为数据源，变化时通过 `BR.xxx` 通知 `invalidateAll()`；
- `executeBindings()` 在主线程执行脏字段检查，只更新变化的 View（比手写 `setText` 更"精准"但仍有开销）；
- `binding.executePendingBindings()` 强制同步执行（RecyclerView 中常用）。

**源文档明确结论**："在大项目中使用 Databinding 会带来很多问题，入不敷出，不建议使用。" 原因：APT 生成大量代码拖慢编译、XML 中的表达式无法调试与重构、编译错误信息晦涩、与 R8/增量编译配合差。Tivi 迁移到 Compose 后构建时间缩短 29%，主要贡献之一正是**移除了 DataBinding 与 Epoxy 的注解处理器**。

### 8.2 双向绑定 `@={}`

```xml
<EditText
    android:text="@={viewModel.name}" />
```

实现机制：

- `@=` 会生成 `InverseBindingListener`，监听 View 的变化（如 `TextWatcher`）回调写回数据；
- 数据类需要 `BaseObservable` + `@Bindable` + `notifyPropertyChanged(BR.name)`，或使用 `ObservableField`、`StateFlow`；
- 自定义双向绑定需 `@InverseBindingAdapter(attribute="android:text")` + `@BindingAdapter("android:textAttrChanged")`；
- **坑**：双向绑定容易造成"回环"（View 改数据 -> 数据改 View -> ...），DataBinding 内部通过 `AtomicBoolean` 防抖，但自定义时必须自己处理。

### 8.3 ViewBinding 原理与优势

ViewBinding 同样是编译期生成绑定类，但**不做表达式解析、不做数据绑定**，只生成 View 引用与 `inflate` / `bind` 方法。

| 维度 | findViewById | ViewBinding | DataBinding | Kotlin synthetics |
| --- | --- | --- | --- | --- |
| 类型安全 | 否（需强转） | 是 | 是 | 是 |
| 空安全 | 否 | 是 | 是 | 否（可能 NPE） |
| 编译期校验 | 否 | 是（id 错了编译失败） | 是 | 部分 |
| 性能 | 遍历 View 树 | 一次 inflate 缓存 | 生成大量代码 | 缓存 Map + findViewById |
| 编译速度影响 | 无 | 极小 | **大**（APT） | 已废弃 |
| 跨模块（如 include/merge） | 手动 | 支持（`bind()`） | 支持 | 不支持 |
| 支持表达式/数据绑定 | 否 | 否 | 是 | 否 |
| 官方状态 | 可用 | **推荐** | 维护中（不推荐新项目） | **已废弃（Kotlin 1.8 移除）** |

### 8.4 Kotlin synthetics 为何被弃用

1. **空不安全**：`textView.text = ""` 在当前布局没有该 id 时抛 NPE（它对所有布局的 id 都生成扩展属性）；
2. **只适用于 Kotlin**：Java 无法使用，导致同一项目两套写法；
3. **全局命名空间污染**：不同布局的同名 id 会冲突，编译器只给警告；
4. **无法区分 Fragment/Activity**：`onDestroyView` 后 View 引用仍被缓存，造成泄漏；
5. **与 View 的实际生命周期不匹配**：`RecyclerView.ViewHolder` 中尤其容易出错。

官方在 Kotlin 1.4.20 弃用 `kotlin-android-extensions` 插件，1.8 正式移除，推荐迁移到 ViewBinding 或 Compose。

### 8.5 选型建议

- 纯 View 项目：**ViewBinding**；
- 需要少量数据绑定：ViewBinding + 手写 `update` 方法，或 ViewBinding + `StateFlow.collect`；
- 已在用 DataBinding 的老项目：维持现状，新模块不再引入；
- 新项目：直接 Compose。

---

## 九、Navigation：单 Activity 导航框架

### 9.1 核心架构与类关系（源文档）

| 类 | 职责 |
| --- | --- |
| `NavGraph` | 所有 destination 与 action 的集合（XML 或代码构建） |
| `NavDestination` | 一个目的地（Fragment / Activity / Dialog / 自定义） |
| `NavController` | 导航控制器，管理回退栈、执行 navigate / popBackStack / navigateUp |
| `NavHost` | 承载导航的容器，`NavHostFragment` 是 Fragment 实现 |
| `Navigator` | **导航行为的真正执行者** |
| `NavigatorProvider` | Navigator 注册表 |
| `NavigationUI` | 把 NavController 绑定到 Menu / BottomNavigationView / Drawer |

`NavHostFragment` 自动注册 `FragmentNavigator`；默认还支持 `ActivityNavigator`、`DialogFragmentNavigator`。自定义 destination 类型：

```kotlin
val customNavigator = CustomNavigator()
navController.getNavigatorProvider().addNavigator(customNavigator)
```

### 9.2 回退栈与导航操作

```
  navigate(actionId, args)  --> push 到回退栈（Fragment replace，生命周期 attach/detach）
  popBackStack()            --> 弹出栈顶
  navigateUp()              --> 交给 NavController 处理"向上"语义
  popBackStack(destId, inclusive) --> 弹出到指定 destination
```

原则（源文档）：

- 应用有一个固定的 **start destination**；
- 导航状态用**栈**表示；
- "向上"按钮不应退出应用；
- 深链与直接导航到同一 destination 应产生**相同的栈**（`NavController` 用 `navOptions` 的 `popUpTo` 实现）。

`app:defaultNavHost="true"` 让 `NavHostFragment` 拦截系统返回键，需配合：

```kotlin
override fun onSupportNavigateUp() = findNavController(R.id.nav_host_fragment).navigateUp()
```

### 9.3 SafeArgs 类型安全传参

```groovy
plugins {
    id 'androidx.navigation.safeargs.kotlin'
}
```

```xml
<fragment android:id="@+id/confirmationFragment" ...>
    <argument android:name="amount" app:type="integer" android:defaultValue="1" />
</fragment>
```

生成 `SpecifyAmountFragmentDirections.confirmationAction()` 与 `ConfirmationFragmentArgs.fromBundle(bundle).amount`，编译期校验类型与必填性。

### 9.4 深链、嵌套图、全局 action

- **深链**：`<deepLink app:uri="example.com/user/{login}" />`，或 `navController.createDeepLink().setUri(...)`；
- **嵌套图**：`<navigation android:id="@+id/sendMoneyGraph" app:startDestination="...">`，用于组织登录流等子流程，可整体导航；
- **全局 action**：把 `<action>` 定义在 `<fragment>` 之外，供多个 destination 复用（如"取消 -> 首页"）。

### 9.5 常见坑（源文档总结）

- 使用 Navigation 操作 Fragment 进出栈时，其生命周期与 `attach/detach` 相同（**不是 replace 的 create/destroy**），View 会被销毁但 Fragment 实例保留——所以 Fragment 里必须把 View 引用放 `onDestroyView` 清理，数据放 ViewModel；
- **无法向导航图默认 Fragment 传参**（Navigator 没有提供 API），需要通过 Activity 或依赖注入；
- `NavigationUI.setupWithNavController` 与 `popUpTo` 配置不当时会出现"底部导航反复重建 Fragment"问题，通常用 `NavigationExtensions` 的多回退栈方案或 `navigation-fragment` 2.4+ 的多 back stack 支持；
- Compose Navigation 没有 Fragment 概念，destination 是 `@Composable`，回退栈保存的是 `NavBackStackEntry`（见 17.4）。

---

## 十、Compose 编程模型与编译器插件

### 10.1 声明式 vs 命令式（对比表）

| 维度 | 命令式（View 体系） | 声明式（Compose） |
| --- | --- | --- |
| UI 描述 | XML + `findViewById` + 手动 `setText` | `@Composable` 函数描述"当前状态应该长什么样" |
| 状态变更 | 手动找到 View 并修改（`textView.text = x`） | 修改 State，**框架自动重组**差异部分 |
| 唯一真相源 | 分散：View 自身、Adapter、全局变量 | 集中的 `UiState` |
| 复用 | 自定义 View / include | 函数（`if` / `for` 即可控制结构） |
| 动画 | `ObjectAnimator` / `ViewPropertyAnimator` | `animate*AsState` / `Animatable` |
| 异步 | 回调 / RxJava / LiveData | 协程 + `LaunchedEffect` / `produceState` |
| 布局层级影响 | 层级深 → 多次测量 → **指数级**耗时 | 单次测量 → **线性** |
| 状态与 UI 不同步风险 | 高（忘记刷新某处） | 低（UI 是状态的函数） |
| 调试 | Layout Inspector 看 View 树 | Layout Inspector 看重组计数 + Semantics |

### 10.2 为什么 `@Composable` 函数不是普通函数

三个层面的原因：

1. **调用位置受约束**：`@Composable` 函数只能在另一个 `@Composable` 函数中调用。这不是语言特性，而是编译器插件注入的 `$composer` 参数决定的——普通函数没有 Composer，无法调用。
2. **签名被改写**：编译器为每个 `@Composable` 函数**插入额外参数**（`$composer`、`$changed[n]`、`$default[n]`），并可能**改写返回类型**（inline 的 `Unit` 返回 Composable 会被改为返回 `Unit` 但插入 `startReplaceableGroup` 等调用）。
3. **执行语义不同**：可组合函数的执行是**幂等且可重放**的，可以被跳过、被重启（restartable group），也可能在每一帧被执行。

### 10.3 KCP：不是 KAPT（源文档核心）

> `@Composable` 的解析**不是**通过注解处理器实现的，因为"注解处理器只能生成代码，不能修改代码"。

`KCP`（Kotlin Compiler Plugin）可以理解为 `kapt + transform` 的合体：既能生成代码，也能**修改**已有代码的 IR/字节码。

| 对比 | KAPT | KSP | KCP |
| --- | --- | --- | --- |
| 能力 | 生成代码 | 生成代码 | **生成 + 修改**代码 |
| 输入 | Java Stub（Kotlin 先转 Stub） | Kotlin 符号 | Kotlin IR / 符号 |
| 速度 | 慢（Stub 生成常比代码生成还久） | 快（约 KAPT 的 2x） | 最快（无 Stub） |
| 开发成本 | 低 | 低 | **高**（Gradle Plugin + Compiler Plugin + IR API） |
| 使用者 | Room / Dagger（旧） | Room（新） | **Compose** / `@Parcelize` / kotlin-android-extensions |

KCP 的核心入口：

```
Gradle Plugin  --->  Subplugin (maven 坐标等配置)
                        |
                        v
              CommandLineProcessor (参数解析与校验)
                        |
                        v
              ComponentRegistrar   <-- 核心：注册各种 Extension
                        |
                        +-- IrGenerationExtension      // 增删改查 IR（Compose 用）
                        +-- DiagnosticSuppressor       // 抑制语法错误（Compose 有用）
                        +-- StorageComponentContainerContributor
                        +-- SyntheticResolveExtension
```

Compose 的入口是 `ComposePlugin` -> `ComposeComponentRegistrar`：

```kotlin
class ComposeComponentRegistrar : ComponentRegistrar {
    override fun registerProjectComponents(project: MockProject, configuration: CompilerConfiguration) {
        registerProjectExtensions(project as Project, configuration)
    }

    fun registerProjectExtensions(project: Project, configuration: CompilerConfiguration) {
        IrGenerationExtension.registerExtension(
            project,
            ComposeIrGenerationExtension(/* ... */)
        )
    }
}
```

### 10.4 编译器注入的三个参数（源文档核心源码）

**（1）`$composer`**——让 Composer 可用于任何子树，提供维护 Composable 树所需的全部信息：

```kotlin
private fun IrFunction.copyWithComposerParam(): IrSimpleFunction {
    return copy().also { fn ->
        // $composer
        val composerParam = fn.addValueParameter {
            name = KtxNameConventions.COMPOSER_PARAMETER
            type = composerType.makeNullable()
            origin = IrDeclarationOrigin.DEFINED
            isAssignable = true
        }
    }
}
```

**（2）`$changed[n]`**——提供"当前输入与上次相比是否相同"的信息，用于**智能重组跳过**：

```kotlin
val changed = KtxNameConventions.CHANGED_PARAMETER.identifier
for (i in 0 until changedParamCount(realParams, fn.thisParamCount)) {
    fn.addValueParameter(
        if (i == 0) changed else "$changed$i",
        context.irBuiltIns.intType
    )
}
```

**（3）`$default[n]`**——替代 Kotlin 默认参数机制（因为默认表达式必须在"生成的 group 作用域"内执行）：

```kotlin
if (oldFn.requiresDefaultParameter()) {
    val defaults = KtxNameConventions.DEFAULT_PARAMETER.identifier
    for (i in 0 until defaultParamCount(realParams)) {
        fn.addValueParameter(
            if (i == 0) defaults else "$defaults$i",
            context.irBuiltIns.intType,
            IrDeclarationOrigin.MASK_FOR_DEFAULT_FUNCTION
        )
    }
}
```

注入效果（伪代码）：

```kotlin
// 源码
@Composable
fun A(x: Int) { f(x) }

// 注入 $changed 后
@Composable
fun A(x: Int, $composer: Composer<*>, $changed: Int) {
    var $dirty = $changed
    if ($changed and 0b0110 === 0) {
        $dirty = $dirty or if ($composer.changed(x)) 0b0010 else 0b0100
    }
    if ($dirty and 0b1011 !== 0b1010 || !$composer.skipping) {
        f(x)
    } else {
        $composer.skipToGroupEnd()   // 跳过整个可组合项
    }
}

// 注入 $default 后
@Composable
fun A(x: Int, $default: Int) {
    val x = if ($default and 0b1 != 0) 0 else x
    f(x)
}
```

### 10.5 `$changed` 位运算与智能重组

每个参数的状态有 5 种，用 3 个 bit 表示：

```kotlin
enum class ParamState(val bits: Int) {
    Uncertain(0b000),
    Same(0b001),
    Different(0b010),
    Static(0b011),
    Unknown(0b100),
    Mask(0b111);
}
```

- `$changed` 是 `Int`，32 位；
- 一个参数占 3 位 → 一个 `$changed` 可表示 **10 个参数**（30 位 + 高位留给其他用途）；
- 参数超过 10 个就再加一个 `$changed1`、`$changed2`…

这就是为什么**参数多的 Composable 重组判定成本略高**，也是为什么官方建议把大对象拆成一个稳定的 `UiState` 类。

### 10.6 Compose 的分层结构（源文档）

```
   +---------------------------------------------------------------+
   |  Material / Material3         （material, material3）          |
   +---------------------------------------------------------------+
   |  Foundation                   （foundation：LazyColumn 等）    |
   +---------------------------------------------------------------+
   |  UI                           （ui：layout / measure / draw /  |
   |                                input，AndroidComposeView 在这）|
   +---------------------------------------------------------------+
   |  Runtime  <== 跨平台核心      （Slot Table / Snapshot /         |
   |                                Applier / Recomposer）          |
   +---------------------------------------------------------------+
   |  Compiler (KCP)               （@Composable 改写与优化）         |
   +---------------------------------------------------------------+
   |  Animation / UI-Tooling / UI-Util / UI-Text / UI-Graphics      |
   +---------------------------------------------------------------+
```

**`compose.runtime` + `compose.compiler` 是声明式 UI 的基础，与平台无关**。基于 `compose.runtime` 可以实现任意一套声明式 UI 框架（Compose for Desktop / iOS / Web 正是如此），`compose.ui` 负责 Android 平台相关的 layout / measure / drawing / input，**可以被替换**。

---

## 十一、Composition、Slot Table 与重组

### 11.1 三阶段：Composition → Layout → Drawing（ASCII）

```
   [状态变化 State<T>.value = x]
              |
              v
   +==========================================+
   |  1. Composition（组合）                   |
   |   - 执行 @Composable 函数                 |
   |   - 产出/更新 Slot Table 中的 UI 描述      |
   |   - 结果体现为 LayoutNode 树的变化         |
   |   - 可被智能跳过（参数未变 -> skip）       |
   +==========================================+
              |
              v
   +==========================================+
   |  2. Layout（布局）= 测量 + 放置            |
   |   - 每个 LayoutNode 按 Constraints 测量    |
   |   - **单次测量**，不允许重复测量            |
   |   - 父 -> 子传递约束，子 -> 父返回尺寸      |
   |   - placeRelative 确定 2D 坐标            |
   +==========================================+
              |
              v
   +==========================================+
   |  3. Drawing（绘制）                       |
   |   - 遍历 LayoutNode 树，绘制到 Canvas      |
   |   - AndroidComposeView.dispatchDraw 入口  |
   +==========================================+
              |
              v
          [一帧上屏]
```

对比 View 体系：View 是 measure / layout / draw 三阶段；Compose 在前面**多了一个"组合"阶段**。这一阶段是 Compose 性能的关键——如果状态只在 Layout/Draw 阶段被读取，就可以**跳过 Comosition**（见 14.1）。

### 11.2 NodeTree / Applier / Recomposer / Composition（源文档）

```
   Composition  --- 执行入口，持有 Applier 与 Recomposer
        |
        | setContent { ... }
        v
   [执行 @Composable] ---> 填充 Slot Table ---> 通过 Applier 创建/更新 NodeTree
        |
        v
   NodeTree（LayoutNode 树）
        |
        v
   渲染引擎基于 Compose Nodes 渲染 UI

   Recomposer：当重组发生时，Recomposer 驱动重组并调用 Applier 完成 NodeTree 变更
```

`Applier` 接口：

```kotlin
interface Applier<N> {
    val current: N                          // 当前处理的节点
    fun onBeginChanges() {}
    fun onEndChanges() {}
    fun down(node: N)
    fun up()
    fun insertTopDown(index: Int, instance: N)   // 添加节点（自顶向下）
    fun insertBottomUp(index: Int, instance: N)  // 添加节点（自底向上）
    fun remove(index: Int, count: Int)
    fun move(from: Int, to: Int, count: Int)
    fun clear()
}
```

Android 平台的实现是 `UiApplier`，其 `root` 就是 `AndroidComposeView.root`（一个 `LayoutNode`）:

```kotlin
internal class UiApplier(root: LayoutNode) : AbstractApplier<LayoutNode>(root) {
    override fun insertBottomUp(index: Int, instance: LayoutNode) {
        current.insertAt(index, instance)
    }
}
```

创建 Composition：

```kotlin
val composition = Composition(
    applier = UiApplier(owner.root),
    parent = Recomposer(Dispatchers.Main)
)
composition.setContent { /* Composable function calls */ }
```

### 11.3 Slot Table 与 Gap Buffer（[补充]）

Slot Table 是 Compose Runtime 存储"组合结果"的核心数据结构，本质是 **Gap Buffer（间隙缓冲区）**——与文本编辑器里的光标原理相同：

```
   已使用的槽位                  GAP（可移动的空槽）        已使用的槽位
  +----+----+----+----+        +----------------+       +----+----+----+
  | G0 | 12 | T0 | G1 | ...... |   空闲空间      | ..... | G2 | 7  | T1 |
  +----+----+----+----+        +----------------+       +----+----+----+
                          ^
                          |
                     current（读写指针）

  - G  = Group 标记（可组合项边界，带 key）
  - 数字 = 存储的常量数据（如 remember 的值、color 参数）
  - T  = 锚定的对象（如 Compose 的 State 实例、Lambda）

  插入/删除操作发生在 current 附近时，只需移动 GAP（数组拷贝）到该位置，
  因此是 O(1) 摊销成本，而不是 O(n) 的数组插入。
```

关键点：

- **Group** 是 Slot Table 的基本单位，每个可组合函数调用对应一个 group，group 有 `key`（编译器生成，基于源码位置）；
- `remember` 的值就存在 group 的槽位里——这就是"位置记忆化"；
- 重组时 Composer 从 composition 的 root 开始，按 group 顺序遍历；遇到参数没变的 group 就 `skipToGroupEnd()` 直接跳到 GAP 之后，**不执行函数体**；
- `startRestartGroup` 标记可重启的 group，它是"重组作用域"的边界——`mutableStateOf` 读取时记录的正是**当前重启组**，状态变更时只让这些组失效。

### 11.4 Positional Memoization：remember 的原理

`remember` 的本质就是：**按源码位置把值存进 Slot Table，下次执行到同一位置时取出来**。

```kotlin
@Composable
inline fun <T> remember(calculation: @DisallowComposableCalls () -> T): T =
    currentComposer.cache(false, calculation)
```

关键点：

- `remember` 无 key 时，只在**首次组合**计算一次；
- `remember(key1, key2) { ... }` 在 key 变化时重新计算并写回槽位；
- 重组时如果整个 group 被跳过，`remember` 的 lambda **不会**执行（因为函数体根本没跑）；
- 但**如果 Composable 从组合中移除再回来**（如 `if` 条件从 false 变 true），槽位被销毁，值会丢失——这是 `remember` 与 `rememberSaveable` 的核心区别。

### 11.5 重组范围最小化（[补充]）

```
   @Composable
   fun Screen(state: UiState) {        <== 重组作用域 A（restart group）
       Header()                        <== 重组作用域 B（不读 state -> 可跳过）
       Body(title = state.title)       <== 重组作用域 C（读 state.title -> 失效）
       Footer()                         <== 重组作用域 D（可跳过）
   }

   state.title 变化
        |
        +--> 只有 C 的 restart group 被标记为 invalid
        +--> Recomposer 下一帧只重新执行 C 的函数体
        +--> B / D 由于 $changed 判定为 Same，直接 skipToGroupEnd()
```

决定"能否跳过"的三要素：

1. **参数是否变化**（`$changed` / `$composer.changed(x)`）；
2. **参数类型是否稳定**（`@Stable` / `@Immutable`，见 16.4）——不稳定类型会被强制重组；
3. **是否在更低阶段读取状态**（布局/绘制阶段读取可跳过组合，见 14.1）。

### 11.6 key() 为什么重要

在循环/列表中，Compose 默认按**位置索引**匹配 slot。当列表元素发生移动/插入/删除时：

```
   重组前:  [A, B, C, D]
   重组后:  [B, A, C, D]   （A 与 B 交换）

   无 key：slot 0 的内容从 A 变成 B -> Compose 认为"第 0 项内容变了" -> 重组第 0、1 项
           且 item 内部的 remember 状态错位（A 的 remember 值被 B 复用）！

   有 key：Compose 按 key 匹配，发现 B 在旧列表中也存在（只是位置变了）
           -> 只做 move 操作，item 内部状态保留，不触发重组
```

`key` 的用法：

```kotlin
LazyColumn {
    items(items = notes, key = { note -> note.id }) { note ->   // 稳定且唯一的 key
        NoteRow(note)
    }
}

// 非 Lazy 场景
for (item in list) {
    key(item.id) { ItemRow(item) }
}
```

**必须用 `key` 的场景**：列表项有内部 `remember` 状态、有动画、有焦点、有滚动位置。**不要用 position / index 作为 key**，否则与不加 key 等价。

---

## 十二、状态管理

### 12.1 State<T> 与 mutableStateOf

```kotlin
var name by mutableStateOf("")     // 委托写法（需 import androidx.compose.runtime.getValue/setValue）
val state: State<String> = nameState   // 只读视图

// 三种写法
val s1: MutableState<Int> = mutableStateOf(0)
var s2 by mutableStateOf(0)
val (value, setValue) = mutableStateOf(0)
```

三种 `mutableStateOf` 的变体：

| API | 用途 | 说明 |
| --- | --- | --- |
| `mutableStateOf` | 任意类型 | 通用 |
| `mutableIntStateOf` / `mutableLongStateOf` / `mutableFloatStateOf` / `mutableDoubleStateOf` | 基础类型 | **[补充]** 避免自动装箱，重组判定更快 |
| `mutableStateListOf` / `mutableStateMapOf` | 集合 | 内部元素变化也能触发重组（基于 SnapshotStateList） |

**要点**：`mutableStateOf(listOf(...))` 只能感知"整个列表被替换"，**不能**感知列表内部元素增删——需要 `mutableStateListOf`。

### 12.2 Snapshot 系统（[补充]）

Compose 的状态建立在 **Snapshot**（快照）之上：

```
   Snapshot.takeSnapshot()  ->  只读快照（隔离并发读）
   Snapshot.takeMutableSnapshot() -> 可写快照（写入只在快照内可见）
   Snapshot.withMutableSnapshot { ... } -> 批量修改，一次性 apply

   apply 时：
     - 修改被记录为"写观察（write observer）"
     - 通知所有读取过该 State 的重组作用域失效
     - 冲突时（同一 State 被多个快照并发写）按策略合并或重试
```

这带来两个重要能力：

1. **状态读取的自动追踪**：State 的 `getValue` 会向当前 `Snapshot` 注册读观察，Compose 因此知道"哪个 Composable 读了哪个 State"，无需手动订阅/取消；
2. **事务性**：一次 `withMutableSnapshot` 内的多处修改只触发一次重组。

### 12.3 remember / rememberSaveable / derivedStateOf 对比（重点表格）

| API | 存储位置 | 存活范围 | 用途 |
| --- | --- | --- | --- |
| `remember` | Slot Table（内存） | 组合内；离开组合即丢失；**配置变更（旋转）丢失** | 缓存计算结果、创建对象、保存不需要持久化的 UI 状态 |
| `rememberSaveable` | Slot Table + `SaveableStateRegistry`（Bundle） | 组合内 + **配置变更与进程重建后恢复** | 滚动位置、输入内容、展开/收起状态 |
| `remember(key) {}` | Slot Table | key 变化时重算 | 依赖外部输入的缓存 |
| `derivedStateOf` | Slot Table（State 派生） | 组合内 | 把"高频变化的状态"降频为"低频变化的状态"，**避免无效重组** |
| `rememberUpdatedState` | Slot Table | 组合内 | 在长期副作用中拿到最新的 lambda/值，但**不因它变化而重启副作用** |
| `produceState` | Slot Table + 协程 | 组合内 | 把非 Compose 数据源（Flow / 回调）转成 State |

示例：

```kotlin
// rememberSaveable：自定义 Saver
val state = rememberSaveable(saver = MySaver) { MyState() }

// derivedStateOf：只有 firstVisibleItemIndex 变化时重组
val showButton by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}
AnimatedVisibility(visible = showButton) { ScrollToTopButton() }
```

### 12.4 状态提升（State Hoisting）

状态提升 = 把状态移到所有需要它的 Composable 的**最低公共父节点**，并向下传递"值"与"回调"。

```
                  +-------------------------------------+
                  |  TodoScreen()        【状态宿主】     |
                  |  var text by rememberSaveable { "" } |
                  |  val items = viewModel.todos        |
                  +------------------+------------------+
                                     |
              +----------------------+----------------------+
              | value + onValueChange                        | items + onChecked
              v                                              v
     +---------------------------+              +---------------------------+
     | TodoInput(text,           |              | TodoList(items,           |
     |           onTextChange)   |              |          onCheckedChange) |
     | 【无状态、可预览、可复用】 |              +-------------+-------------+
     +---------------------------+                            |
                                                              v
                                                  +-----------------------+
                                                  | TodoRow(...)          |
                                                  | 【无状态】            |
                                                  +-----------------------+
```

代码：

```kotlin
// 反例：状态散落在子组件，无法复用、无法测试、无法单一真相源
@Composable
fun BadInput() {
    var text by remember { mutableStateOf("") }   // 状态被埋住
    TextField(value = text, onValueChange = { text = it })
}

// 正例：状态提升
@Composable
fun TodoScreen(viewModel: TodoViewModel = viewModel()) {
    var text by rememberSaveable { mutableStateOf("") }
    val todos by viewModel.todos.collectAsStateWithLifecycle()

    Column {
        TodoInput(text = text, onTextChange = { text = it })
        TodoList(todos, onChecked = { id, checked -> viewModel.toggle(id, checked) })
    }
}

@Composable
fun TodoInput(text: String, onTextChange: (String) -> Unit, modifier: Modifier = Modifier) {
    OutlinedTextField(value = text, onValueChange = onTextChange, modifier = modifier)
}
```

规则：

- 向下传"当前值" + "事件回调"（`onXxxChange`），**不要**把 `MutableState` 对象直接传下去；
- 提升到"最低公共祖先"，不要一味提到根（否则重组范围变大）；
- 无状态 Composable 天然可预览、可单测、可复用。

### 12.5 单向数据流（UDF）

```
        ┌──────────────────────────────────────────────┐
        │                                              │
        v                                              │
   [UI / Composable] --(Event/Intent)--> [ViewModel] ---+---> [Repository] --> [Data]
        ^                                    |                                    |
        |                                    | update UiState                     |
        +-----------(UiState)----------------+<-----------------------------------+
                  collectAsStateWithLifecycle()

   规则：
   1. 事件只向上一处流动（Event -> ViewModel）
   2. 状态只向下一处流动（UiState -> UI）
   3. UI 绝不直接修改 UiState，只能发 Intent
   4. 唯一真相源是 UiState，UI 是它的纯函数
```

MVI 相对 MVVM 的差异（源文档）：

- MVVM 没有约束 View 与 ViewModel 的交互方式（View 可以随意调用 ViewModel 的任何方法）；MVI 要求统一发 `Intent`；
- MVVM 的 ViewModel 中分散定义多个 State；MVI 用一个 `ViewState` 集中管理所有状态，订阅一个即可拿到全页面状态；
- `ViewEvent` 单独表达一次性事件（Toast / 页面关闭），与 `ViewState` 分离。

```kotlin
data class LoginViewState(
    val account: String = "",
    val password: String = "",
    val isLogged: Boolean = false
)
sealed class LoginViewEvent {
    object PopBack : LoginViewEvent()
    data class ErrorMessage(val message: String) : LoginViewEvent()
}
sealed class LoginViewAction {
    object Login : LoginViewAction()
    data class UpdateAccount(val account: String) : LoginViewAction()
}
```

### 12.6 延迟读取状态：把状态读取下推到更低阶段

这是 Compose 性能优化中最"高级"也最容易被追问的一招（源文档 Google I/O 章节）。

**反例**：在组合阶段读取 scroll state

```kotlin
@Composable
fun SnackDetail() {
    Box(Modifier.fillMaxSize()) {          // 重组作用域起点
        val scroll = rememberScrollState(0)
        Title(snack, scroll.value)         // 组合阶段读取 -> Box 整体重组
    }
}
```

**改进一：lambda 化（仍只在组合阶段读，但作用域缩小到 Title）**

```kotlin
@Composable
private fun Title(snack: Snack, scrollProvider: () -> Int) {
    val offset = with(LocalDensity.current) { scrollProvider().toDp() }
    Column(modifier = Modifier.offset(y = offset)) { /* ... */ }
}
```

**改进二：用 Modifier 的 lambda 版本，把读取推到布局阶段**

```kotlin
@Composable
private fun Title(snack: Snack, scrollProvider: () -> Int) {
    Column(
        modifier = Modifier.offset { IntOffset(y = scrollProvider()) }  // 布局阶段读取
    ) { /* ... */ }
}
```

**改进三：用 `drawBehind`，把读取推到绘制阶段**

```kotlin
// 反例：每一帧都重组
val color by animateColorBetween(Color.Cyan, Color.Magenta)
Box(Modifier.fillMaxSize().background(color))

// 正例：只在绘制阶段读取，跳过组合与布局
Box(
    Modifier.fillMaxSize().drawBehind {
        drawRect(color)      // 绘制阶段读取
    }
)
```

结论：**频繁变化的状态，优先传给 Modifier 的 lambda 版本**（`offset {}` / `graphicsLayer {}` / `drawBehind {}` / `drawWithContent {}`）。

---

## 十三、副作用 Side Effects

### 13.1 为什么需要副作用 API

"副作用"= 函数执行过程中，除返回值外对外部环境产生的影响（改全局变量、发网络请求、注册监听）。

Composable 函数**可能非常频繁地执行**（动画时每帧一次）、**可能被跳过**、**可能被重启**、**可能并发执行**（旧版本），因此**任何有副作用的操作都必须放在受控的副作用 API 中**，否则会出现重复执行、泄漏、乱序。

### 13.2 Composable 的生命周期（源文档）

```
   onActive（enter）  --->  onCommit（update）* N  --->  onDispose（leave）
        |                         |                          |
   首次进入组合树            每次重组后提交              从组合树移除
        |                         |                          |
   LaunchedEffect 启动      SideEffect 执行          DisposableEffect.onDispose
   DisposableEffect 启动    LaunchedEffect 不重启（key 未变）
```

### 13.3 副作用 API 对比（重点表格）

| API | 进入组合时 | 重组（key 未变） | key 变化时 | 离开组合时 | 典型用途 |
| --- | --- | --- | --- | --- | --- |
| `LaunchedEffect(key)` | 启动协程 | 不重启 | **取消旧的，启动新的** | 取消协程 | 一次性动画、请求、`delay`、收集 Flow |
| `DisposableEffect(key)` | 执行 + 注册 `onDispose` | 不重启 | 先 `onDispose`，再重新执行 | `onDispose` | 注册/注销监听、LifecycleObserver、广播 |
| `SideEffect` | 每次成功重组后执行 | **每次都执行** | 每次都执行 | 不执行 | 把 Compose 状态同步给非 Compose 对象（如 `Analytics`、`immutable SDK`） |
| `rememberCoroutineScope()` | 返回 scope | 同一 scope | 同一 scope | 取消 | 在回调（onClick）中启动协程 |
| `rememberUpdatedState` | 存值 | 更新值 | 更新值 | — | 让长期副作用读到最新值但**不重启** |
| `produceState` | 启动协程生产 State | 不重启 | 取消重启 | 取消 | 把 Flow/回调/网络结果转成 State |
| `derivedStateOf` | 计算派生 State | 只在依赖变化时重算 | — | — | 状态降频，避免无效重组 |
| `snapshotFlow` | — | 把 State 转成 Flow | — | — | 用 Flow 操作符处理 Compose State 变化 |

### 13.4 LaunchedEffect 与 rememberCoroutineScope

```kotlin
// LaunchedEffect：进入组合时启动，key 变化重启，离开时自动取消
@Composable
fun Splash(onTimeout: () -> Unit) {
    LaunchedEffect(Unit) {          // Unit => 只在进入时执行一次
        delay(2000)
        onTimeout()
    }
}

// 下拉刷新的模拟
var refreshing by remember { mutableStateOf(false) }
LaunchedEffect(refreshing) {
    if (refreshing) {
        delay(2000)
        refreshing = false
    }
}

// FPS 监测（源文档）：withFrameMillis 是 Choreographer 的封装
@Composable
fun FpsMonitor(modifier: Modifier) {
    var fps by remember { mutableStateOf(0) }
    var fpsCount by remember { mutableStateOf(0) }
    var lastUpdate by remember { mutableStateOf(0L) }
    Text("Fps: $fps", modifier = modifier)
    LaunchedEffect(Unit) {
        while (true) {
            withFrameMillis { ms ->
                fpsCount++
                if (fpsCount == 5) {
                    fps = (5000 / (ms - lastUpdate)).toInt()
                    lastUpdate = ms
                    fpsCount = 0
                }
            }
        }
    }
}

// rememberCoroutineScope：在事件回调中启动协程
@Composable
fun ListScreen(state: ScaffoldState) {
    val scope = rememberCoroutineScope()
    Button(onClick = {
        scope.launch { state.snackbarHostState.showSnackbar("已提交") }
    }) { Text("提交") }
}
```

**关键区别**：`LaunchedEffect` 的协程**随组合生命周期**；`rememberCoroutineScope` 的 scope 也随组合生命周期，但它让你可以**在 lambda 回调里手动 launch**（回调不在 Composable 作用域内，无法直接调 suspend）。

### 13.5 DisposableEffect 与 rememberUpdatedState

```kotlin
// 在 Compose 中监听页面生命周期（源文档示例）
@Composable
fun LoginPage(viewModel: LoginViewModel = hiltViewModel()) {
    val lifecycleOwner = LocalLifecycleOwner.current
    DisposableEffect(Unit) {                       // Unit => 只在 enter/leave 执行
        val observer = object : LifecycleObserver {
            @OnLifecycleEvent(Lifecycle.Event.ON_RESUME)
            fun onResume() { viewModel.dispatch(Action.Resume) }
            @OnLifecycleEvent(Lifecycle.Event.ON_PAUSE)
            fun onPause() { viewModel.dispatch(Action.Pause) }
        }
        lifecycleOwner.lifecycle.addObserver(observer)
        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }
}
```

`rememberUpdatedState` 解决"回调变化导致副作用重启"的经典问题：

```kotlin
@Composable
fun LandingScreen(onTimeout: () -> Unit) {
    // 反例：LaunchedEffect(onTimeout) —— 父重组传了新 lambda（即使语义相同）就会重启倒计时
    // 正例：
    val currentOnTimeout by rememberUpdatedState(onTimeout)
    LaunchedEffect(Unit) {          // key 固定，永不重启
        delay(3000)
        currentOnTimeout()          // 但调用的是最新的 lambda
    }
}
```

### 13.6 SideEffect / produceState / snapshotFlow

```kotlin
// SideEffect：每次成功重组后执行，把状态同步给外部对象
@Composable
fun rememberAnalytics(user: User): Analytics {
    val analytics = remember { Analytics() }
    SideEffect {
        analytics.setUserProperty("userType", user.userType)  // 每次重组同步一次
    }
    return analytics
}

// produceState：把 Flow / 网络结果转成 State
@Composable
fun loadNetworkImage(url: String): State<ImageResult?> {
    return produceState<ImageResult?>(initialValue = null, url) {
        val image = imageLoader.load(url)     // suspend
        value = image
    }
}

// snapshotFlow：把 Compose State 转成 Flow，用 Flow 操作符
val listState = rememberLazyListState()
LaunchedEffect(Unit) {
    snapshotFlow { listState.firstVisibleItemIndex }
        .distinctUntilChanged()
        .filter { it > 10 }
        .collect { /* 埋点 */ }
}
```

---

## 十四、布局模型与绘制

### 14.1 三阶段与阶段跳跃

Compose 会对**每个状态读取点**做"阶段追踪"：

```
   状态在【组合阶段】被读取  ->  需要重跑 Composition -> Layout -> Drawing
   状态在【布局阶段】被读取  ->  跳过 Composition，          -> Layout -> Drawing
   状态在【绘制阶段】被读取  ->  跳过 Composition + Layout，            -> Drawing
```

因此优化方向永远是：**把状态读取尽可能往后推**（Modifier 的 lambda 版本）。

### 14.2 Modifier 链与 LayoutNodeWrapper（源文档核心）

每个 `LayoutNode` 内部维护一条 `LayoutNodeWrapper` 链，Modifier 会作为节点插入其中：

```kotlin
internal val innerLayoutNodeWrapper: LayoutNodeWrapper = InnerPlaceable(this)
private val outerMeasurablePlaceable = OuterMeasurablePlaceable(this, innerLayoutNodeWrapper)

override fun measure(constraints: Constraints) = outerMeasurablePlaceable.measure(constraints)

override var modifier: Modifier = Modifier
    set(value) {
        field = value
        // foldOut 遍历 modifier，从 inner 往 outer 依次包装
        val outerWrapper = modifier.foldOut(innerLayoutNodeWrapper) { mod, toWrap ->
            var wrapper = toWrap
            if (mod is OnGloballyPositionedModifier) onPositionedCallbacks += mod
            if (mod is RemeasurementModifier) mod.onRemeasurementAvailable(this)
            val delegate = reuseLayoutNodeWrapper(mod, toWrap)
            if (delegate != null) {
                wrapper = delegate
            } else {
                if (mod is LayoutModifier) {
                    wrapper = ModifiedLayoutNode(wrapper, mod).assignChained(toWrap)
                }
                if (mod is ParentDataModifier) {
                    wrapper = ModifiedParentDataNode(wrapper, mod).assignChained(toWrap)
                }
                // PointerInputModifier / NestedScrollModifier / KeyInputModifier ...
            }
            wrapper
        }
        outerWrapper.wrappedBy = parent?.innerLayoutNodeWrapper
        outerMeasurablePlaceable.outerWrapper = outerWrapper
    }
```

对于 `Modifier.size(100.dp).padding(10.dp).background(Color.Blue)`：

```
   LayoutNode
      |
      v
   OuterMeasurablePlaceable
      |
      v
   [ModifiedLayoutNode: background]      <-- 最外层（后声明的先执行？注意顺序）
      |
      v
   [ModifiedLayoutNode: padding]
      |
      v
   [ModifiedLayoutNode: size]
      |
      v
   InnerPlaceable  ----> 调用自定义 Layout 的 MeasurePolicy.measure()
      |
      v
   （递归到 children 的 LayoutNode）
```

测量调用链：

```
   ParentPolicy（父的 MeasurePolicy.measure）
      |
      v
   child LayoutNode.measure()
      |
      v
   OuterMeasurablePlaceable.measure()
      |
      v
   [各 ModifiedLayoutNode 依次 measure]
      |
      v
   InnerPlaceable.measure()
      |
      v
   ChildPolicy（子自己的 MeasurePolicy.measure）  <-- 我们写自定义 Layout 的地方
```

**要点**：`Modifier` 的顺序是敏感的——`padding().background()` 与 `background().padding()` 视觉效果不同，因为它们在链上的位置不同。

### 14.3 自定义 Layout 与 MeasurePolicy

```kotlin
@Composable inline fun Layout(
    content: @Composable () -> Unit,
    modifier: Modifier = Modifier,
    measurePolicy: MeasurePolicy
)
```

`MeasurePolicy` 的五个接口：

```kotlin
fun interface MeasurePolicy {
    fun MeasureScope.measure(measurables: List<Measurable>, constraints: Constraints): MeasureResult
    fun IntrinsicMeasureScope.minIntrinsicWidth(measurables: List<IntrinsicMeasurable>, height: Int): Int
    fun IntrinsicMeasureScope.minIntrinsicHeight(measurables: List<IntrinsicMeasurable>, width: Int): Int
    fun IntrinsicMeasureScope.maxIntrinsicWidth(measurables: List<IntrinsicMeasurable>, height: Int): Int
    fun IntrinsicMeasureScope.maxIntrinsicHeight(measurables: List<IntrinsicMeasurable>, width: Int): Int
}
```

自定义 Layout 的三步（与 View 体系同构）：

```kotlin
@Composable
fun MyBasicColumn(modifier: Modifier = Modifier, content: @Composable () -> Unit) {
    Layout(modifier = modifier, content = content) { measurables, constraints ->
        // 1. 测量子项（每个子项只能测量一次）
        val placeables = measurables.map { it.measure(constraints) }
        // 2. 根据测量结果确定父布局尺寸
        layout(constraints.maxWidth, constraints.maxHeight) {
            var yPosition = 0
            // 3. 定位子项
            placeables.forEach { placeable ->
                placeable.placeRelative(x = 0, y = yPosition)
                yPosition += placeable.height
            }
        }
    }
}
```

### 14.4 固有特性测量（Intrinsic Measurement）

**为什么需要它**：`match_parent` 与 `wrap_content` 的组合会导致二次测量；Compose **禁止**二次测量（单次测量约束），因此用"固有尺寸预查询"替代。

```kotlin
@Composable
fun TwoTexts(text1: String, text2: String, modifier: Modifier = Modifier) {
    Row(modifier = modifier.height(IntrinsicSize.Min)) {
        Text(
            modifier = Modifier.weight(1f).padding(start = 4.dp).wrapContentWidth(Alignment.Start),
            text = text1
        )
        Divider(
            color = Color.Black,
            modifier = Modifier.fillMaxHeight().width(1.dp)
        )
        Text(
            modifier = Modifier.weight(1f).padding(end = 4.dp).wrapContentWidth(Alignment.End),
            text = text2
        )
    }
}
```

`IntrinsicSize.Min` 会递归查询子项的最小高度：两个 Text 的最小高度是文本高度，Divider 是 0，于是 Row 高度 = 最高文本高度，Divider 的 `fillMaxHeight()` 就正好与之等高。

实现机制（源文档）：**固有特性测量本质上也是往 LayoutNodeWrapper 链里插入了一个 Modifier**：

```kotlin
@Stable
fun Modifier.height(intrinsicSize: IntrinsicSize) = when (intrinsicSize) {
    IntrinsicSize.Min -> this.then(MinIntrinsicHeightModifier)
    IntrinsicSize.Max -> this.then(MaxIntrinsicHeightModifier)
}

private object MinIntrinsicHeightModifier : IntrinsicSizeModifier {
    override fun MeasureScope.measure(measurable: Measurable, constraints: Constraints): MeasureResult {
        // 正式测量前，先根据固有特性测量获得一个约束
        val contentConstraints = calculateContentConstraints(measurable, constraints)
        // 正式测量
        val placeable = measurable.measure(
            if (enforceIncoming) constraints.constrain(contentConstraints) else contentConstraints
        )
        return layout(placeable.width, placeable.height) {
            placeable.placeRelative(IntOffset.Zero)
        }
    }

    override fun MeasureScope.calculateContentConstraints(
        measurable: Measurable, constraints: Constraints
    ): Constraints {
        val height = measurable.minIntrinsicHeight(constraints.maxWidth)
        return Constraints.fixedHeight(height)
    }

    override fun IntrinsicMeasureScope.maxIntrinsicHeight(
        measurable: IntrinsicMeasurable, width: Int
    ) = measurable.minIntrinsicHeight(width)
}
```

### 14.5 为什么 Compose 没有布局嵌套问题（源文档核心）

**View 体系的问题**：`LinearLayout(width=wrap_content)` 中有子 View `width=match_parent` 时，会产生循环依赖：

```
   LinearLayout 宽 = 子 View 最大宽
   子 View(match_parent) 宽 = LinearLayout 宽     <== 死循环
   解法：先以 0 为强制宽度测量一次 match_parent 的子 View，再用其他子 View 的最大宽二次测量它
```

代价是**指数级**：

```
   2 层：叶子被测量 2 次
   3 层：叶子被测量 2 x 2 = 4 次
   4 层：叶子被测量 2 x 2 x 2 = 8 次
   n 层：O(2^n)
   使用 weight 的 LinearLayout 甚至会测量 3 次以上
```

**Compose 的解法**：

- 硬性约束：**每个子组件只测量一次**（多次调用 `measure()` 会抛 `IllegalStateException`）；
- 需要"父依赖子、子又依赖父"的场景，用**固有特性测量**预先查询，它是一次独立的平行测量过程，**不随层级加深而倍增**；
- 时间复杂度从 `O(2^n)` 降为 `O(n)`。

> **一句话结论**：在 Compose 里疯狂嵌套地写界面，和把所有组件塞进同一层，性能是一样的。

### 14.6 自定义 FlowLayout 实战（源文档）

```kotlin
@Composable
fun ComposeFlowLayout(
    modifier: Modifier = Modifier,
    itemSpacing: Dp = 0.dp,
    lineSpacing: Dp = 0.dp,
    gravity: Int = Gravity.TOP,
    content: @Composable () -> Unit
) {
    Layout(modifier = modifier, content = content) { measurables, constraints ->
        val mAllPlaceables = mutableListOf<MutableList<Placeable>>()  // 每行子项
        val mLineHeight = mutableListOf<Int>()                        // 每行最高高度
        var lineViews = mutableListOf<Placeable>()
        var lineWidth = 0
        var lineHeight = 0
        var totalHeight = 0
        val parentWidthSize = constraints.maxWidth

        // 1. 遍历测量，确定宽高
        measurables.mapIndexed { i, measurable ->
            val placeable = measurable.measure(constraints)   // 注意：只测量一次
            val childWidth = placeable.width
            val childHeight = placeable.height
            if (lineWidth + childWidth > parentWidthSize) {   // 超出则换行
                mLineHeight.add(lineHeight)
                mAllPlaceables.add(lineViews)
                totalHeight += lineHeight + lineSpacing.toPx().toInt()
                lineViews = mutableListOf()
                lineWidth = childWidth
                lineHeight = childHeight
            } else {
                lineWidth += childWidth + if (i == 0) 0 else itemSpacing.toPx().toInt()
                lineHeight = maxOf(lineHeight, childHeight)
                lineViews.add(placeable)
            }
            if (i == measurables.size - 1) {    // 最后一行特殊处理
                mLineHeight.add(lineHeight)
                mAllPlaceables.add(lineViews)
                totalHeight += lineHeight
            }
        }

        // 2. 设置自身尺寸
        layout(parentWidthSize, totalHeight) {
            var topOffset = 0
            var leftOffset = 0
            // 3. 遍历定位
            for (i in mAllPlaceables.indices) {
                val views = mAllPlaceables[i]
                val height = mLineHeight[i]
                for (placeable in views) {
                    // 根据 gravity 计算 y 坐标，实现居上/居中/居下
                    val childTop = getItemTop(gravity, height, topOffset, placeable.height)
                    placeable.placeRelative(leftOffset, childTop)
                    leftOffset += placeable.width + itemSpacing.toPx().toInt()
                }
                topOffset += height + lineSpacing.toPx().toInt()
                leftOffset = 0
            }
        }
    }
}
```

### 14.7 绘制与 Canvas

Compose 的 `Canvas` / `drawBehind` / `DrawScope` 是对 `android.graphics.Canvas` 的封装：

```kotlin
Canvas(modifier = Modifier.fillMaxSize()) {
    drawCircle(Color.Black, radius = 20f, center = Offset(x, y), alpha = 0.5f)
    drawImage(bitmap.asImageBitmap(), Offset.Zero)
}

// 需要原生 Paint 时（如绘制竖排文字）：
val textPaint = Paint().asFrameworkPaint().apply { textSize = 48f }
Canvas(modifier = Modifier.wrapContentSize()) {
    drawIntoCanvas {
        it.nativeCanvas.drawText(text, x, y, textPaint)
    }
}

// 混合模式（源文档月相动画）：
drawIntoCanvas {
    it.withSaveLayer(Rect(0f, 0f, size.width, size.height), paint = Paint()) {
        paint.blendMode = BlendMode.DstOver
        canvas.drawArc(rect, 90f, sweepAngle, false, paint)
        paint.blendMode = BlendMode.DstOut
        canvas.drawOval(rect, paint = paint)
    }
}
```

嵌套滚动（下拉刷新的基础）：

```kotlin
interface NestedScrollConnection {
    fun onPreScroll(available: Offset, source: NestedScrollSource): Offset = Offset.Zero
    fun onPostScroll(consumed: Offset, available: Offset, source: NestedScrollSource): Offset = Offset.Zero
    suspend fun onPreFling(available: Velocity): Velocity = Velocity.Zero
    suspend fun onPostFling(consumed: Velocity, available: Velocity) = Velocity.Zero
}
```

语义：`onPreScroll` 先拦截消费再交给子布局；`onPostScroll` 子布局消费后处理剩余；`onPreFling` 手指抬起瞬间回调；`onPostFling` 惯性滑动停止后回调。

---

## 十五、Compose 与 View 体系的关系与互操作

### 15.1 setContent 的层级结构（源文档实测）

`ComponentActivity.setContent`：

```kotlin
public fun ComponentActivity.setContent(
    parent: CompositionContext? = null,
    content: @Composable () -> Unit
) {
    if (existingComposeView != null) with(existingComposeView) {
        setContent(content)
    } else ComposeView(this).apply {
        setContent(content)                                    // Compose 内容挂到 ComposeView
        setContentView(this, DefaultActivityContentLayoutParams) // ComposeView 加到 DecorView
    }
}
```

调用链：`ComposeView#setContent` -> `AbstractComposeView#createComposition` -> `ensureCompositionCreated` -> `ViewGroup#setContent` -> `doSetContent`：

```kotlin
private fun doSetContent(
    owner: AndroidComposeView,
    parent: CompositionContext,
    content: @Composable () -> Unit
): Composition {
    val original = Composition(UiApplier(owner.root), parent)   // root 是 LayoutNode
    val wrapped = owner.view.getTag(R.id.wrapped_composition_tag)
        as? WrappedComposition
        ?: WrappedComposition(owner, original).also {
            owner.view.setTag(R.id.wrapped_composition_tag, it)
        }
    wrapped.setContent(content)
    return wrapped
}
```

实测打印出的 View 层级（打开"显示布局边界"后）：

```
   DecorView
     └── LinearLayout
          ├── ViewStub (action_mode_bar_stub)
          └── FrameLayout (android:id/content)
               └── androidx.compose.ui.platform.ComposeView
                    └── androidx.compose.ui.platform.AndroidComposeView
                         （Column / Row / Text 都不在这里！）
```

**结论**：Compose 声明的组件**不会**变成 View。整个页面只有 `ComposeView` + `AndroidComposeView` 两个 View，其余都是 `LayoutNode` 树节点。

### 15.2 布局与绘制入口

```kotlin
// AndroidComposeView
override fun dispatchDraw(canvas: android.graphics.Canvas) {
    measureAndLayout()                          // Compose 测量与布局入口
    canvasHolder.drawInto(canvas) { root.draw(this) }  // Compose 绘制入口
}

override fun measureAndLayout() {
    val rootNodeResized = measureAndLayoutDelegate.measureAndLayout()
    measureAndLayoutDelegate.dispatchOnPositionedCallbacks()
}

override val root = LayoutNode().also {
    it.measurePolicy = RootMeasurePolicy
}
```

要点：**Compose 的布局与绘制被"挂载"在 Android View 的 `dispatchDraw` 上**——这保证了它与系统 Choreographer/VSync 的节奏一致，也是它能与 View 混排的根本原因。

### 15.3 Button 的特例：RippleHostView

加入 `Button` 后层级多出两层：

```
   AndroidComposeView
     └── androidx.compose.material.ripple.RippleContainer
          └── androidx.compose.material.ripple.RippleHostView
```

原因（官方注释）：

> Empty View that hosts a RippleDrawable as its background. This is needed as RippleDrawables cannot currently be drawn directly to a android.graphics.RenderNode (b/184760109), so instead we rely on View's internal implementation to draw to the background android.graphics.RenderNode.

即：**Compose 目前无法直接绘制水波纹**（无法直接渲染到 `RenderNode`），所以借用 View 的 background 机制中转。同理，使用 `AndroidView` 时也会在 `AndroidComposeView` 下挂真实 View。

### 15.4 互操作 API

| 场景 | API |
| --- | --- |
| 在 XML/View 中使用 Compose | `ComposeView`（XML 里声明或代码 `ComposeView(context).apply { setContent { } }`） |
| 在 Fragment 中使用 Compose | `onCreateView` 返回 `ComposeView(requireContext())` |
| 在 Compose 中嵌入 View | `AndroidView(factory = { context -> MyCustomView(context) }, update = { ... })` |
| 在 Compose 中嵌入 Fragment | `AndroidViewFragment`（fragment-compose） |
| Compose 中加载 XML 布局 | `AndroidViewBinding(FragmentMainBinding::inflate)` |
| 在 Compose 中使用 WebView/MapView/AdView | `AndroidView` + 在 `update`/`onRelease` 管理生命周期 |
| 主题桥接 | `ComposeView` 内 `MaterialTheme`；View 侧用 `MdcTheme` / `AppCompatTheme` |

**性能提示（实测）**：`RecyclerView` 的每个 item 里放一个 `ComposeView` 是最慢的方案——`ComposeView` 有创建成本，**页面中使用的 ComposeView 越少越好**。推荐要么整页 Compose，要么整页 XML。

### 15.5 迁移策略

1. **自下而上**：先迁移叶子组件（Button / Card / ListItem），用 `ComposeView` 嵌到 XML；
2. **整页迁移**：把某个 Fragment/Activity 整体换成 Compose（比零散嵌入性能更好）；
3. **Navigation 过渡**：`Fragment + ComposeView` 中间态 -> 移除 Fragment，纯 Compose Navigation；
4. **主题统一**：Material3 + `MdcTheme` 桥接，或 Compose 侧提供 `CompositionLocalProvider`；
5. **移除旧依赖**：DataBinding / Epoxy / 自定义 View Helper 移除后，包体积与构建速度才会真正改善（迁移中途反而会变大）。

### 15.6 Compose 与 XML View 体系对比（重点表格）

| 维度 | XML + View | Compose |
| --- | --- | --- |
| UI 描述 | XML 布局文件（IO 解析 + 反射创建 View） | `@Composable` 函数（编译期生成，无 IO、无反射） |
| 布局层级 | 深层级 -> 多次测量 -> O(2^n) | 单次测量 -> O(n)，**无嵌套问题** |
| 状态驱动 | 手动 `setText` / `notifyDataSetChanged` | State 变化自动重组 |
| 复用 | 自定义 View / `<include>` / `<merge>` | 函数组合 |
| 动画 | `ViewPropertyAnimator` / `TransitionManager` | `animate*AsState` / `Animatable` / `Transition` |
| 列表 | `RecyclerView` + Adapter + ViewHolder + DiffUtil | `LazyColumn` + `items(key)` |
| 主题 | `styles.xml` + 属性 | `MaterialTheme` + `CompositionLocal` |
| 预览 | 布局编辑器（有限） | `@Preview`（多设备、多主题、交互预览） |
| 包体积 | 依赖 AppCompat/RecyclerView 等 | 迁移完成后 Tivi **-46%**（4.49MB -> 2.39MB），方法数 -17% |
| 代码量 | XML 多 | Tivi XML 行 **-76%**，Kotlin 行也减少 |
| 构建速度 | APT（DataBinding/Epoxy）拖慢 | Tivi 108.71s -> **76.96s（-29%）** |
| 首帧渲染 | 更快 | **慢约 33%**（1.0 时代实测，Baseline Profile 后可缩小） |
| 调试 | Layout Inspector 看 View 树 | Layout Inspector 看重组次数 + Compiler Metrics |
| 跨端 | 无 | 基于 runtime 可跨 Desktop/iOS/Web |

---

## 十六、Compose 性能

### 16.1 构建期性能数据（Tivi 实测，源文档）

| 指标 | Pre-Compose | Fragments + Compose | Entirely Compose |
| --- | --- | --- | --- |
| APK 大小 | 4.49MB | （迁移中反而变大） | **2.39MB（-46%）** |
| 方法数 | — | — | **-17%** |
| XML 行数 | 基准 | — | **-76%** |
| Kotlin 行数 | 基准 | — | 减少（移除模板代码与 View Helper） |
| 平均 debug 构建时间 | 108.71s | — | **76.96s（-29%）** |

注意事项：

- **迁移中途 APK 可能变大**——旧依赖没移除、新依赖已引入；
- 构建提速的主要贡献其实是**移除了 DataBinding 与 Epoxy 的注解处理器**，以及 Hilt 在 AGP 7.0 上的提速，不完全是 Compose 的功劳。

### 16.2 运行时渲染性能数据（源文档）

测试配置（均开启 R8、关闭 debug，除非特别说明）：①纯 Compose；②XML 中只有一个 `ComposeView`；③XML 中 `RecyclerView`，每项一个 `ComposeView`；④纯 XML。

结论：

1. **R8 与 debuggable 对渲染时间影响巨大**：禁用 R8 + 启用 debug 的构建耗时是开启它们的**两倍以上**；在最慢设备上，R8 加快超过 0.5s，关闭 debug 再加快 0.5s；
2. **XML 中只含一个 ComposeView** 与纯 Compose 耗时**差不多**；
3. **RecyclerView 里放多个 ComposeView 最慢**——ComposeView 有创建成本，越少越好；
4. **XML 在渲染上比 Compose 快**：每种情况下 Compose 的渲染时间比 XML 长**约 33%**；
5. **首次启动总是慢于后续**——首帧几乎是后续的两倍（JIT 未预热）；
6. Leland Richardson 指出：从 Google Play 安装时由于**捆绑的 AOT 编译**，Compose 启动渲染会更快，可进一步缩小差距。

### 16.3 FPS 实测：列表与粒子动画（源文档）

**复杂列表（Banner + 图文 + 三图复杂 item + 大图视频封面，快速滑动）**：

| 设备档位 | LazyColumn | RecyclerView |
| --- | --- | --- |
| 旗舰机 | 基本流畅 | 流畅 |
| 中端机 | 有掉帧 | 流畅 |
| 低端机 | **掉帧明显，快速滑动卡顿** | 流畅 |

**粒子动画（100 -> 10000 个粒子）**：

| 粒子数 | Compose FPS | View FPS |
| --- | --- | --- |
| 100 -> 10000 | 逐渐下降（低端机尤其明显） | 与 Compose **几乎一致** |

**结论**：Compose 本身的渲染能力已基本追平 View（粒子实验可证），差距主要出在 **LazyColumn 组件本身**（早期版本的组合/复用/子组合开销）。优化手段见 16.5。

### 16.4 稳定类型 @Stable / @Immutable

编译器会为每个参数判断是否"稳定"，**不稳定类型的参数变化会强制重组整个可组合项**。

| 注解 | 含义 | 用法 |
| --- | --- | --- |
| `@Stable` | 类型可变，但**公开属性变化时会通知 Compose**（如 `MutableState`）；且 `equals` 稳定 | 标记自定义类；也用于标记函数"相同输入必产生相同输出" |
| `@Immutable` | 类型**完全不可变**，所有公开属性都是 `val` 且类型也不可变 | 标记 data class（所有属性 val + 不可变类型） |

编译器判定"稳定"的规则：

1. 所有 public 属性都是 `val` 且类型稳定 -> 稳定；
2. 有 `var` 但由 `MutableState` 支撑 -> 稳定；
3. **接口 / 抽象类默认不稳定**（如 `List<T>`、`State<T>` 之外的集合接口）；
4. 有 `var` 且不是 State -> **不稳定**。

**最常见的坑**：`List<T>` 参数。编译器把 `List` 视为不稳定接口，导致列表参数每次都判定为变化 -> 重组整个 Composable。解决办法：

```kotlin
// 方案 1：用 @Immutable 标注不可变集合包装
@Immutable
data class ContactList(val items: List<Contact>)   // 需要保证 items 真的不可变

// 方案 2：使用 kotlinx.collections.immutable
val items: ImmutableList<Contact>          // [补充] 编译器已知其稳定

// 方案 3：开启强跳过模式（strong skipping，Compose 1.5.4+ 默认开启）[补充]
// 它把不稳定参数也用 equals 比较来跳过，大幅缓解该问题
```

如何验证：开启 Compose Compiler Metrics：

```groovy
kotlinOptions {
    freeCompilerArgs += [
        "-P", "plugin:androidx.compose.compiler.plugins.kotlin:reportsDestination=" +
              project.buildDir.absolutePath + "/compose_metrics"
    ]
}
```

生成的 `<module>-composables.txt` 中每行的 `stable` / `unstable` 标记、`restartable` / `skippable` 标记直接告诉你哪些 Composable 可以跳过。

### 16.5 LazyColumn 优化：key / contentType / remember

```kotlin
LazyColumn(modifier = modifier) {
    items(
        items = notes,
        key = { note -> note.id },              // 1. 稳定唯一 key
        contentType = { note -> note.type }     // 2. 复用同类型组合槽
    ) { note ->
        NoteRow(note)
    }
}

// 3. 把耗时计算移出 LazyColumn，用 remember 缓存
@Composable
fun ContactList(contacts: List<Contact>, comparator: Comparator<Contact>, modifier: Modifier = Modifier) {
    val sortedContacts = remember(contacts, comparator) {
        contacts.sortedWith(comparator)
    }
    LazyColumn(modifier) {
        items(sortedContacts) { contact -> /* ... */ }
    }
}
```

**为什么 key 能救命**（源文档示例）：按修改时间排序的笔记列表，底部一条被修改后排到顶部。没有 key 时，Compose 认为"第 2 项被删除、新建了一个"，于是**逐项重组整个列表**；有 key 时，Compose 能识别出"这只是移动"，数据没变的不必重组。

其他实践：

- 固定尺寸用 `Modifier.fillMaxWidth().height(64.dp)` 让子项测量更快；
- 避免在 item 里做大量计算或创建大对象；
- 使用 `LazyListState` 时配合 `derivedStateOf` 降频（见 12.3）；
- 分页用 Paging3 + `collectAsLazyPagingItems()`，注意 17.3 的坑。

### 16.6 减少计算：remember / derivedStateOf

```kotlin
// 反例：每次重组都重新排序（用户滚动时每次出新行都重组）
LazyColumn(modifier) {
    items(contacts.sortedWith(comparator)) { contact -> /* ... */ }   // DON'T DO THIS
}

// 正例
val sortedContacts = remember(contacts, comparator) { contacts.sortedWith(comparator) }
// 最好：完全移到 ViewModel 里算
```

### 16.7 Baseline Profile 与 Macrobenchmark

**问题根源**：Compose 作为库分发（不是平台代码），需要在应用启动时加载，首次用到的功能会被 **JIT 解释执行**，拖慢启动与首次使用。

**解法**：Baseline Profile 定义"关键用户路径所需的类与方法"，随 APK 分发；应用安装时 ART 提前 **AOT 编译**这些代码。

- Compose **默认自带**一个 baseline profile，通常无需额外工作；
- 自定义 profile 需谨慎：可能生成"实际上没有提升"的 profile，必须用 Macrobenchmark 验证；
- Google I/O 数据：自定义 baseline profile 可获得 **20% ~ 30% 的启动性能提升**。

```kotlin
// Macrobenchmark 示例
@Test
fun startup() = benchmarkRule.measureRepeated(
    packageName = "com.example",
    metrics = listOf(StartupTimingMetric()),
    iterations = 10,
    startupMode = StartupMode.COLD
) {
    pressHome()
    startActivityAndWait()
}
```

### 16.8 避免反向写入（Backwards Write）

Compose 的核心假设：**不要在读取状态之后再写入同一状态**。违反会导致每帧无限重组。

```kotlin
@Composable
fun BadComposable() {
    var count by remember { mutableStateOf(0) }
    Button(onClick = { count++ }, Modifier.wrapContentSize()) { Text("Recompose") }
    Text("$count")
    count++     // 反向写入：读取（Text）之后又写，导致无限重组循环
}
```

正确做法：**始终在事件响应中更新状态**（lambda 里写），绝不在组合过程中写状态。

### 16.9 LazyColumn vs RecyclerView 对比（重点表格）

| 维度 | LazyColumn | RecyclerView |
| --- | --- | --- |
| 实现层次 | Compose 组合层（子组合 + Slot Table） | View 层（ViewHolder 复用池 + LayoutManager） |
| 复用机制 | 组合槽复用，按 `contentType` 分池 | `RecycledViewPool`，按 `viewType` 分池 |
| 差异更新 | 智能重组（参数不变则跳过） | `DiffUtil` / `ListAdapter` 手动 |
| item 内状态 | `remember` / `rememberSaveable`，需 `key` 保证正确 | ViewHolder 字段 |
| 嵌套滚动 | `NestedScrollConnection` | `NestedScrollingParent/Child` |
| 滚动位置保存 | `rememberLazyListState` | `LayoutManager.onSaveInstanceState` |
| 首帧/快速滑动性能 | 低端机快速滑动**可能掉帧** | **更稳**，优化多年 |
| 开发效率 | 高（几十行） | 低（Adapter + VH + DiffUtil + XML） |
| 动画 | `animateItemPlacement`（需配合 key） | `ItemAnimator` |
| 适用场景 | 新项目、中低复杂度列表 | 超长列表、低端机极致性能要求 |

---

## 十七、Compose 常见坑与工程实践

### 17.1 动画

| API | 用途 | 特点 |
| --- | --- | --- |
| `animate*AsState`（`animateDpAsState` / `animateColorAsState` / `animateFloatAsState`） | 单个值向目标值过渡 | 声明式；重组驱动；状态变化时自动开始动画 |
| `Animatable` | 需要手动控制/协程驱动/可中途打断 | `animatable.animateTo(target)` 是 suspend；支持 `snapTo` |
| `updateTransition` | 多个动画值随同一状态切换 | 用 `transition.animateDp {}` 定义子动画 |
| `rememberInfiniteTransition` | 无限循环动画 | 源文档中星星闪烁用它 |
| `AnimatedVisibility` | 进出场动画 | `EnterTransition` / `ExitTransition` |
| `AnimatedContent` | 内容切换动画 | `SizeTransform` |
| `Crossfade` | 淡入淡出切换 | 简单场景 |

```kotlin
// 单值
val size by animateDpAsState(if (expanded) 200.dp else 48.dp)

// Animatable + 协程
val alpha = remember { Animatable(0f) }
LaunchedEffect(Unit) { alpha.animateTo(1f, tween(300)) }

// InfiniteTransition（源文档星星闪烁）
val infiniteTransition = rememberInfiniteTransition()
val progress by infiniteTransition.animateFloat(
    initialValue = 0f, targetValue = 1f,
    animationSpec = infiniteRepeatable(tween(1000), RepeatMode.Reverse)
)

// item 位移动画（必须配 key）
LazyColumn {
    items(items = list, key = { it.id }) {
        Row(Modifier.animateItemPlacement()) { /* ... */ }
    }
}
```

**坑**：动画在重组中读取高频变化的状态会导致每帧重组。应把动画值放到绘制阶段读取（`graphicsLayer { alpha = anim.value }`）或使用 `Animatable`（它内部在协程驱动，不触发重组）。

### 17.2 重组与副作用乱序

1. **Composable 可能并发/乱序执行**（历史版本），**不要依赖执行顺序**；副作用必须放副作用 API；
2. 不要再 Composable 体内修改全局变量或 `MutableState` 之外的数据；
3. `LaunchedEffect` 的 key 用错（如用了每次都变的对象/列表）会导致协程反复重启；
4. `DisposableEffect` 忘记 `onDispose` -> 监听器泄漏；
5. 在 `LaunchedEffect` 中启动的协程若捕获了旧的 lambda，需用 `rememberUpdatedState` 修正。

### 17.3 LazyListState 与 Paging Header 的坑（源文档）

**现象**：Paging3 + `LazyColumn`（带 Header/Footer），下滑后 navigate 到 B 页再返回 A，列表回到顶部。

**根因**：

```
   rememberLazyListState 在"列表中至少有一项时"恢复滚动位置
        |
   Paging 通过 Flow 提供数据，返回页面重组时第一帧 itemCount == 0
        |
   但 LazyColumn 中已有一个 Header（恒不为 0 项）
        |
   -> LazyListState 在第一帧就被"恢复"，而此时 Paging 数据为空
   -> 无法滚到正确位置，于是滚到顶部
```

**解法**：把 `LazyListState` 放到 ViewModel 中，并**等 Paging 有数据后再还原**：

```kotlin
@HiltViewModel
class SquareViewModel @Inject constructor(private val service: HttpService) : ViewModel() {
    private val pager by lazy { simplePager { service.getSquareData(it) }.cachedIn(viewModelScope) }
    val listState: LazyListState = LazyListState()      // 由 ViewModel 持有
}

@Composable
fun SquarePage(viewModel: SquareViewModel = hiltViewModel()) {
    val squareData = viewStates.pagingData.collectAsLazyPagingItems()
    val listState = if (squareData.itemCount > 0) viewStates.listState else LazyListState()
    RefreshList(squareData, listState = listState) {
        itemsIndexed(squareData) { _, item -> /* ... */ }
    }
}
```

结论：普通页面 `rememberLazyListState` 足够；**带 Header/Footer 的 Paging 页面需要特殊处理**。

### 17.4 单 Activity 架构：ViewModel 与生命周期（源文档）

**问题一：ViewModel 何时销毁？**

```kotlin
// 方式 1：与 ViewModelStoreOwner（Activity）绑定，单 Activity 下永不释放
@Composable
fun LoginPage(loginViewModel: LoginViewModel = viewModel()) { }

// 方式 2：Hilt + Navigation，可获取 NavGraph / Destination 作用域的 ViewModel
@Composable
fun LoginPage(loginViewModel: LoginViewModel = hiltViewModel()) { }
```

`hiltViewModel()` 配合 Navigation 是更好的选择：**Destination 作用域的 ViewModel 会随 BackStack 弹出自动 clear，避免泄漏**。

**问题二：Compose 如何获取生命周期？**

用 `DisposableEffect` + `LocalLifecycleOwner`（代码见 13.5）。用 `DisposableEffect(Unit)` 或 `DisposableEffect(true)` 可保证只在 enter/dispose 执行。

**为什么单 Activity？** 因为 Activity 与 Compose 通过 `AndroidComposeView` 中转，**Activity 越多就要创建越多的 AndroidComposeView，对性能有影响**。Google 官方示例均为单 Activity + Navigation + 多 Compose。

### 17.5 版本兼容

- **Compose Compiler 版本与 Kotlin 版本严格一一对应**（因为 Compose 是 KCP）。不匹配会报 "This version (x.y.z) of the Compose Compiler requires Kotlin version a.b.c"；
- Compose BOM（`androidx.compose:compose-bom`）用于统一各 Compose 库版本；
- `runtime` / `ui` / `foundation` / `material` 版本必须一致；
- Material2 与 Material3 可以共存但主题不能混用；
- AGP / Kotlin / Hilt / KSP 的版本矩阵是编译失败的常发区；
- **Compose Compiler 1.5.4+ 默认开启 strong skipping**[补充]，会改变不稳定参数的跳过行为，升级后需重新核对性能。

### 17.6 架构选择

源文档结论：MVI 与 MVVM 都能很好地配合 Compose，MVI 更强调单向数据流与唯一数据源，与 Compose 声明式思想同源；但 MVI 只是 MVVM 的改良，按团队情况选择即可。

```
   MVI 数据流：
   [View] --Intent/ViewAction--> [ViewModel] --(处理)--> 更新 ViewState
     ^                                                        |
     +------------------------ ViewState ----------------------+
                                    |
                          ViewEvent（一次性事件，用 SharedFlow/Channel）
```

要点：`ViewState` 集中管理所有状态（订阅一个即可）；`ViewEvent` 表达一次性事件（Toast / 导航 / 弹窗），用 `SharedFlow(replay = 0)` 而非 LiveData。

---

## 面试宝典

**Q1：Lifecycle 是如何感知 Activity 生命周期的？为什么用 Fragment 而不是直接在 Activity 里回调？**

A：`ComponentActivity.onCreate` 中调用 `ReportFragment.injectIfNeededIn(activity)`，向 Activity 添加一个**无 UI 的 ReportFragment**。Fragment 的生命周期回调（`onActivityCreated`/`onStart`/`onResume`/`onPause`/`onStop`/`onDestroy`）中调用 `dispatch(Event.ON_XXX)`，最终走到 `LifecycleRegistry.handleLifecycleEvent(event)`。API 29+ 不再需要 Fragment，直接 `registerActivityLifecycleCallbacks(new LifecycleCallbacks())`。

用 Fragment 的原因：**零侵入、解耦**。Activity 只需一行 `ReportFragment.injectIfNeededIn`，不需要在自己的每个回调里写分发代码；同理 Glide 也用这个方案监听生命周期。缺点是 Fragment 事务有成本，所以新版本用 `ActivityLifecycleCallbacks` 替代。

**Q2：Lifecycle 的 State 和 Event 有什么区别？getStateAfter / upEvent / downEvent 的作用？**

A：`Event` 是**瞬间事件**（`ON_CREATE`/`ON_START`/`ON_RESUME`/`ON_PAUSE`/`ON_STOP`/`ON_DESTROY`/`ON_ANY`），`State` 是**持续状态**（`INITIALIZED`/`CREATED`/`STARTED`/`RESUMED`/`DESTROYED`，按推进顺序声明，因此 `compareTo` 有意义）。

`getStateAfter(event)` 返回该事件之后应处于的状态（`ON_START -> STARTED`，`ON_PAUSE -> STARTED`）；`upEvent(state)` 返回把状态推进一级所需的事件；`downEvent(state)` 反之。`addObserver` 的 while 循环正是用 `upEvent` 逐级补发事件，把"迟到注册"的观察者追赶到宿主当前状态。

**Q3：LiveData 的粘性事件是怎么产生的？如何解决？**

A：根因三要素：①`mVersion` 是 LiveData 实例级，每次 `setValue` 都 `++`；②观察者的 `mLastVersion` 初始为 `-1`；③新观察者注册后，Lifecycle 会把它的状态补齐到 `STARTED`，触发 `activeStateChanged(true)` -> `dispatchingValue(this)` -> `considerNotify`，此时 `-1 < mVersion` 放行，于是收到旧值。

它**不是 bug**——LiveData 天生是 State（状态）语义。解决方案：①一次性事件改用 `SharedFlow(replay = 0, extraBufferCapacity = 1)` 或 `Channel`；②老项目可用 `SingleLiveEvent`（`AtomicBoolean` 标记）或 `Event<T>` 包装器，但前者只支持单观察者、后者样板多；③源头上把"状态"与"事件"分开建模。

**Q4：为什么连续 postValue 只有最后一次生效？**

A：`postValue` 中 `postTask = mPendingData == NOT_SET`，只有"槽位空着"才投递 Runnable，随后 `mPendingData = value` **无条件覆盖**。第二次 `postValue` 时 `postTask == false` 直接 return，值被覆盖。主线程执行 `mPostValueRunnable` 时取出 `mPendingData` 并置回 `NOT_SET`，再 `setValue`。所以 1、2、3 连续 post，最终只 setValue(3)。

设计意图：LiveData 表达"最新状态"，中间态无意义。需要每个值就用 Flow/Channel。另外 `postValue` 与 `setValue` **不要混用**（时序不可控）。

**Q5：LiveData 为什么 setValue 只能在主线程？**

A：①`mObservers` 是 `SafeIterableMap`，非线程安全，`dispatchingValue` 的遍历与 `mVersion++`/`mData=` 都不是原子操作，并发会导致版本与数据错位；②LiveData 的回调最终要更新 UI，强制主线程让"UI 一定在主线程更新"成为框架不变量，省去所有切换成本；③`assertMainThread` 直接抛 `IllegalStateException: Cannot invoke setValue on a background thread`。子线程用 `postValue`，它通过 `ArchTaskExecutor.postToMainThread` 切换。

**Q6：ViewModel 为什么能在屏幕旋转后存活？**

A：新版（`ComponentActivity`）：Activity 因配置变更销毁前，系统调用 `onRetainNonConfigurationInstance()`，`ComponentActivity` 把 `ViewModelStore` 装进 `NonConfigurationInstances` 交给 AMS；新 Activity 实例在 `getViewModelStore()` 中通过 `getLastNonConfigurationInstance()` 取回**同一个 ViewModelStore**，于是其中的 ViewModel 全部存活。

销毁判断：`getLifecycle().addObserver` 在 `ON_DESTROY` 时检查 `isChangingConfigurations()`——**true 则不 clear**（旋转/主题切换），false 才 `ViewModelStore.clear()` -> `ViewModel.onCleared()`。

老版本用 `HolderFragment` + `setRetainInstance(true)` 达到同样效果。

关键：这条链路**不走 Bundle**，无 1MB 事务限制、无序列化开销，但也**不抗进程被杀**——那是 `SavedStateHandle` / 持久化的职责。

**Q7：ViewModel 为什么不能持有 View / Activity / Lifecycle？viewModelScope 什么时候取消？**

A：ViewModel 的生命周期**长于** Activity/Fragment 的单个实例。持有 View/Activity 会让重建时旧实例无法回收（整个 View 树 + Bitmap 泄漏）；持有 `Lifecycle`/`LifecycleOwner` 会引用到已销毁的对象。可以持有 `Application`（`AndroidViewModel`）、Repository、协程。需要 Context 时注入 `@ApplicationContext`。

`viewModelScope` 是 `SupervisorJob() + Dispatchers.Main.immediate`，注册在 `ViewModel.mBagOfTags` 中。`ViewModel.clear()` 里先关闭 `mBagOfTags` 中的所有 `Closeable`（即 `job.cancel()`），再调用 `onCleared()`。因此取消时机是 **Activity 真正 finish 之后**，旋转不会取消。注意 `SupervisorJob` 意味着子协程异常不会取消兄弟协程，需要自己 try-catch。

**Q8：LiveData、StateFlow、SharedFlow、普通 Flow 怎么选？**

A：见 3.9 表格。速记：

- **UI 状态** -> `StateFlow`（必须有初始值、equals 去重、天然 conflated）；
- **一次性事件** -> `SharedFlow(replay = 0)` 或 `Channel`；
- **流式/按需数据**（数据库、网络流）-> 冷 `Flow`；
- LiveData 只建议留在老 View 项目。

迁移要点：`StateFlow` 需 `repeatOnLifecycle(STARTED)` 或 `collectAsStateWithLifecycle()` 补上生命周期感知；**不要用 `launchWhenStarted`**（只挂起不取消，上游仍在生产）。

**Q9：Room 为什么能在编译期发现 SQL 错误？它怎么实现 Flow 自动刷新？**

A：Room 是 APT/KSP 注解处理器，`@Query` 的 SQL 字符串在编译期被解析，与 Entity 的列名、返回类型、表结构逐一比对，不匹配直接编译失败（而不是运行时崩）。同时生成 `XxxDao_Impl` 与 `XxxDatabase_Impl`，导出 JSON schema 供 `MigrationTestHelper` 做迁移校验。

Flow 自动刷新靠 `InvalidationTracker`：Room 为每个被观察的表创建 SQLite `TRIGGER`（`room_table_modification_trigger_*`），任何 INSERT/UPDATE/DELETE 都会写入"表已变更"标记，`InvalidationTracker` 轮询/回调后重新执行查询并 emit 新值。

**Q10：WorkManager 底层到底用了什么？加急工作有什么限制？**

A：按 API 等级选择：API 23+ 用 `SystemJobScheduler`（JobScheduler）；无约束的即时任务用 `GreedyScheduler` 直接在当前进程跑；API 14–22 用 `SystemAlarmScheduler`（AlarmManager + BroadcastReceiver）；旧版在有 GMS 的设备上可用 GCM Network Manager。所有 Scheduler 都注册，各自判断 `canRun()`。

任务先持久化到内部 Room 的 `WorkSpec` 表，因此**进程被杀、设备重启后仍能恢复执行**——这是 WorkManager 与协程/Executor 的本质区别。

加急工作（Android 12+）：①受 **App Standby Bucket 配额**限制，超配额按 `OutOfQuotaPolicy` 退化；②不支持 `setRequiresCharging` / `setRequiresDeviceIdle` 这类延迟性约束；③必须显示通知、以前台服务运行；④不能是周期任务，也不能与周期任务串联。

**Q11：Hilt 相比 Dagger2 做了什么？与 Koin 的本质区别？**

A：Hilt 在 Dagger2 之上：①预定义 Android 组件层级（`SingletonComponent` -> `ActivityRetainedComponent` -> `ActivityComponent` -> `FragmentComponent` -> `ViewComponent`，以及 `ViewModelComponent`）；②预定义 `@Singleton`/`@ActivityScoped`/`@ViewModelScoped` 等作用域；③预置 `@ApplicationContext`/`@ActivityContext`；④`@AndroidEntryPoint` 通过 **ASM 字节码改写**生成注入代码，省去手写 `DaggerXxxComponent.create().inject(this)`；⑤`@HiltViewModel` + `hiltViewModel()` 自动注入 ViewModel 与 SavedStateHandle。

与 Koin 的本质区别：**编译期 vs 运行期**。Hilt/Dagger 在编译期生成代码 + 校验依赖图，运行时是纯方法调用、零反射，缺依赖直接编译失败；Koin 用 Kotlin DSL 在运行期解析依赖图，编译快、上手快，但缺依赖会**运行时崩溃**，且 `get()` 有查找开销。新 Android 项目首选 Hilt。

**Q12：`@Composable` 到底做了什么？为什么不能当普通函数调用？**

A：`@Composable` 不是靠注解处理器，而是靠 **KCP（Kotlin Compiler Plugin）**——因为注解处理器只能生成代码、不能修改代码，而 Compose 需要改写函数签名与 IR。注册链：`ComposePlugin` -> `ComposeComponentRegistrar` -> `IrGenerationExtension` -> `ComposerParamTransformer`。

编译器注入三个参数：

- `$composer: Composer<*>`——提供维护 Composable 树所需的全部信息；
- `$changed[n]: Int`——每个参数 3 bit（`ParamState`：Uncertain/Same/Different/Static/Unknown），一个 Int 表示 10 个参数，用于判断是否 `skipToGroupEnd()`；
- `$default[n]: Int`——替代 Kotlin 默认参数机制（默认表达式必须在生成的 group 作用域内执行）。

因为普通函数没有 `$composer` 参数，所以无法调用 `@Composable` 函数——这就是"只能在 Composable 中调用"的编译期来源。

**Q13：Compose 的重组范围是怎么做到"最小化"的？**

A：三层机制：

1. **重启组（restart group）**：编译器为每个可重启的 Composable 插入 `startRestartGroup`。读取 `State` 时，Snapshot 系统记录"当前重启组读了这个 State"；State 变化时只让这些组失效。
2. **参数比较跳过**：`$changed` + `$composer.changed(x)` 判断参数是否变化，未变则 `skipToGroupEnd()` 跳过整个函数体。
3. **稳定性判定**：参数类型不稳定（如 `List` 接口、含 `var` 的类）会被强制重组；用 `@Stable`/`@Immutable` 或 `ImmutableList` 修正（Compose 1.5.4+ 的 strong skipping 大幅缓解此问题）。

进一步优化是**阶段下推**：把状态读取从组合阶段移到布局阶段（`Modifier.offset {}`）或绘制阶段（`drawBehind {}`），从而跳过整个组合阶段。

**Q14：Slot Table 是什么？为什么它用 Gap Buffer？**

A：Slot Table 是 Compose Runtime 存储"组合结果"的线性数据结构，以 Group 为基本单位（每个可组合函数调用对应一个 group，带编译器生成的 key），槽位中存放参数常量、`remember` 的值、State 实例、lambda 等。

用 Gap Buffer（与文本编辑器的光标同理）的原因是：**组合的插入/删除几乎总是发生在"当前写入位置附近"**。维护一段可移动的空闲 GAP，插入时只需把 GAP 移动到该位置（数组拷贝），摊销 O(1)；若用普通数组插入则是 O(n)，用链表则失去缓存局部性。

重组时 Composer 从 root 按 group 顺序遍历，遇到可跳过的 group 就直接把指针移到 GAP 之后——这就是"智能重组"在数据结构层的落地。

**Q15：`remember` 和 `rememberSaveable` 的区别？`derivedStateOf` 解决什么问题？**

A：`remember` 把值存在 Slot Table（内存）里，离开组合即丢失，**旋转屏幕也会丢**。`rememberSaveable` 额外通过 `SaveableStateRegistry` 写入 Bundle，能扛**配置变更与进程重建**，但只能存 Bundle 支持的类型（复杂类型需自定义 `Saver`/`MapSaver`）。

`derivedStateOf` 用于**状态降频**：当源状态高频变化但你只关心其派生结果时，只有派生值真正变化才触发重组。典型场景：

```kotlin
val showButton by remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }
```

滚动时 `listState` 每帧变化，但 `firstVisibleItemIndex > 0` 大部分时间不变——不用 `derivedStateOf` 就会每帧重组。注意：如果状态都在 ViewModel 里算好了，就不需要它。

**Q16：LaunchedEffect / DisposableEffect / SideEffect / rememberCoroutineScope 的区别与选型？**

A：见 13.3 表格。一句话记忆：

- 需要**协程**且随 key 重启 -> `LaunchedEffect`；
- 需要**注册/注销**（监听器、LifecycleObserver）-> `DisposableEffect`；
- 需要**每次成功重组后同步给外部** -> `SideEffect`；
- 需要在**点击回调里启动协程** -> `rememberCoroutineScope()`；
- 需要**把外部数据源转成 State** -> `produceState`；
- 长期副作用要读最新 lambda 但**不想重启** -> `rememberUpdatedState`；
- 需要**状态降频** -> `derivedStateOf`。

**Q17：Compose 为什么没有布局嵌套问题？**

A：View 体系里，`wrap_content` 的父 + `match_parent` 的子构成循环依赖，`LinearLayout` 必须对子 View 二次测量（用 `weight` 甚至 3 次以上）。层级每加深一层，底层 View 的测量次数翻倍，`n` 层就是 `O(2^n)`——所以官方才建议减少布局层级。

Compose 用两条规则解决：①**硬性单次测量**（每个子项只能 `measure()` 一次，多次调用直接抛异常）；②需要"父子互相依赖"时改用**固有特性测量**（`IntrinsicSize.Min/Max`），它是**一次独立平行的预查询过程**，不随层级倍增。于是复杂度降为 `O(n)`。

结论：**在 Compose 里疯狂嵌套和全部写在同一层，性能是一样的。**

**Q18：固有特性测量是怎么实现的？**

A：`Modifier.height(IntrinsicSize.Min)` 本质上是往 `LayoutNodeWrapper` 链里插入了一个 `MinIntrinsicHeightModifier`。它的 `measure()` 先调用 `calculateContentConstraints()`：

```kotlin
val height = measurable.minIntrinsicHeight(constraints.maxWidth)
return Constraints.fixedHeight(height)
```

该方法**递归调用子项的 `minIntrinsicHeight`** 并取最大值，从而在不做完整测量的情况下确定父项高度；随后才用这个约束做真正的 `measurable.measure()`。因为固有特性测量每个节点也只走一次，所以它不会像 View 的二次测量那样指数放大。

**Q19：Modifier 链是怎么组织的？为什么 Modifier 顺序会影响效果？**

A：每个 `LayoutNode` 内部有一条 `LayoutNodeWrapper` 链：`OuterMeasurablePlaceable` -> [按 modifier 顺序生成的 `ModifiedLayoutNode` 等] -> `InnerPlaceable`。`modifier` 的 setter 中用 `foldOut(innerLayoutNodeWrapper)` 遍历每个 Modifier 元素并包装成 wrapper，`LayoutModifier` -> `ModifiedLayoutNode`，`ParentDataModifier` -> `ModifiedParentDataNode`，`PointerInputModifier` -> `PointerInputDelegatingWrapper` 等。

测量时从 `OuterMeasurablePlaceable.measure()` 开始，沿链依次 measure，最后到 `InnerPlaceable` 才调用用户自定义的 `MeasurePolicy.measure()`。

顺序敏感的原因正是"链上的位置不同"：`Modifier.padding(16.dp).background(Red)` 是先留出 padding 再在剩余空间画背景（背景不含 padding 区）；`Modifier.background(Red).padding(16.dp)` 是先画满背景再套 padding（背景含 padding 区）。

**Q20：Compose 完全脱离 View 系统了吗？**

A：没有完全脱离，但**布局与渲染基本脱离**。实测打开"显示布局边界"后，纯 Compose 页面的 View 层级只有：

```
DecorView -> LinearLayout -> FrameLayout(android:id/content)
   -> ComposeView -> AndroidComposeView
```

`Column`/`Row`/`Text` 都不会变成 View，它们只是 `LayoutNode` 树上的节点。`AndroidComposeView.dispatchDraw()` 是布局与绘制的入口：先 `measureAndLayout()`，再 `canvasHolder.drawInto(canvas) { root.draw(this) }`。

仍依赖 View 的地方：①需要一个 View 入口（`AndroidComposeView`）挂载到 DecorView 并复用系统的 Choreographer/VSync；②绘制依赖 `android.graphics.Canvas`；③`Button` 的水波纹无法直接渲染到 `RenderNode`，因此借 `RippleHostView`（View 的 background）中转；④`AndroidView` 互操作时同样会挂真实 View。

跨平台靠的是分层：`compose.runtime`（Slot Table / Snapshot / Applier / Recomposer）+ `compose.compiler` 与平台无关，`compose.ui`（layout/measure/draw/input）可替换。

**Q21：Compose 相比 XML 的性能到底如何？**

A：分三块看（Tivi 与官方实测数据）：

- **构建期（Compose 完胜）**：APK -46%（4.49 -> 2.39MB），方法数 -17%，XML 行数 -76%，debug 构建时间 108.71s -> 76.96s（-29%）。注意迁移中途 APK 会先变大；构建提速主要来自移除 DataBinding/Epoxy 的 APT。
- **首帧渲染（XML 更快）**：Compose 比 XML 慢**约 33%**；R8 与 debuggable 影响巨大（禁用 R8 + 开 debug 耗时翻倍）；首次启动约为后续的两倍；Play 安装的 AOT 可缩小差距。
- **FPS**：粒子动画场景下 Compose 与 View **几乎一致**（说明渲染能力已追平）；但复杂列表快速滑动时，LazyColumn 在低端机掉帧明显，RecyclerView 流畅——差距主要出在 LazyColumn 组件本身。

工程对策：Release + R8、Baseline Profile（自定义可再提 20%~30% 启动）、LazyColumn 配 `key`/`contentType`、减少 `ComposeView` 数量（RecyclerView item 里放 ComposeView 最慢）。

**Q22：LazyColumn 里为什么要传 key？不传会怎样？**

A：不传 key 时 Compose 按**位置索引**匹配 Slot Table 中的组合槽。列表发生移动/插入/删除（例如按修改时间排序，底部一条变到顶部）时，Compose 会认为"第 2 项被删除、新建了一个"，于是**逐项重组整个列表**；更糟的是 item 内部的 `remember` 状态会**错位复用**（A 的状态被 B 拿到）。

传了稳定唯一的 key（`note.id`）后，Compose 能识别出"这只是 move"，数据未变的 item 无需重组，内部状态也保留。**绝不能用 index 作为 key**（等价于没传）。`animateItemPlacement()` 也依赖 key 才能正确做位移动画。

**Q23：什么是"反向写入"？举例说明。**

A：Compose 的核心假设是"不会在读取状态之后再写入同一状态"。违反它会让重组无限循环：

```kotlin
@Composable
fun BadComposable() {
    var count by remember { mutableStateOf(0) }
    Button(onClick = { count++ }) { Text("Recompose") }
    Text("$count")   // 读取
    count++          // 反向写入：读到旧值 -> 安排新重组 -> 再写 -> 无限循环
}
```

正确做法：**只在事件 lambda 中写状态**（`onClick`），绝不在组合过程中写。

**Q24：ViewModel、onSaveInstanceState、持久化三者的边界？**

A：见 4.9 表格。要点：ViewModel 存内存、扛配置变更、容量大、不抗进程死；`onSaveInstanceState`/`SavedStateHandle` 走 Bundle、扛进程死、有 ~1MB 事务上限、只能放 Parcelable；持久化（Room/DataStore）永久但慢。

实践组合：列表数据 -> ViewModel；滚动位置/输入内容/查询 key -> SavedStateHandle；需要跨重启恢复的业务数据 -> 持久化。

**Q25：单 Activity + Compose 架构下，ViewModel 会不会泄漏？怎么监听页面生命周期？**

A：用 `viewModel()` 获取的 ViewModel 绑定在 Activity 的 `ViewModelStoreOwner` 上，**单 Activity 下永不释放**——页面销毁后 ViewModel 仍在内存。解法是用 `hiltViewModel()`：它配合 Navigation 可以拿到 **NavGraph / Destination 作用域**的 ViewModel，随 BackStack 弹出自动 clear。

页面生命周期用 `DisposableEffect` + `LocalLifecycleOwner` 获取：

```kotlin
DisposableEffect(Unit) {                 // Unit -> 只在 enter/leave 执行
    val observer = object : LifecycleObserver { /* ON_RESUME / ON_PAUSE */ }
    lifecycleOwner.lifecycle.addObserver(observer)
    onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
}
```

**Q26：Navigation 用 Fragment 时，Fragment 的生命周期是 create/destroy 还是 attach/detach？**

A：`FragmentNavigator` 默认使用 `replace()`，但 Navigation 保存了回退栈并会把 Fragment 重新 attach——源文档结论是"**其生命周期与 attach/detach 操作相同**"。这意味着 View 会被销毁（走 `onDestroyView`）但 Fragment **实例保留**。因此：View 引用必须在 `onDestroyView` 置空（或直接用 ViewBinding 的 `_binding = null`），数据必须放 ViewModel，观察者用 `viewLifecycleOwner` 而不是 `this`。

另外源文档指出：**无法向导航图的默认（start）Fragment 传参**，Navigator 没提供该 API，需通过 Activity Intent 或依赖注入传递。

**Q27：DataBinding、ViewBinding、Kotlin synthetics 该如何选型？**

A：新项目用 **ViewBinding**（类型安全、空安全、编译期校验、几乎无编译开销）。DataBinding 因 APT 生成大量代码、表达式不可调试、编译错误晦涩，源文档明确结论是"大项目入不敷出，不建议使用"；老项目维持现状即可。Kotlin synthetics 已废弃（Kotlin 1.4.20 弃用、1.8 移除），原因：空不安全（布局没有该 id 时 NPE）、仅 Kotlin 可用、同名 id 命名冲突、在 Fragment `onDestroyView` 后仍持有 View 引用导致泄漏。

**Q28：Compose 三阶段是什么？如何利用它优化性能？**

A：**Composition（组合）-> Layout（布局：测量 + 放置）-> Drawing（绘制）**。Compose 对每个状态读取点做阶段追踪：状态在组合阶段读 -> 三个阶段都要重跑；在布局阶段读 -> 跳过组合；在绘制阶段读 -> 跳过组合与布局。

优化手段是把状态读取"下推"：用 Modifier 的 **lambda 版本**——`Modifier.offset { IntOffset(y = scrollProvider()) }` 在布局阶段读取；`Modifier.drawBehind { drawRect(color) }` 在绘制阶段读取。典型收益：Jetsnack 的标题折叠，从"整个 Box 重组"降到"只走布局阶段"。

**Q29：Compose 中的副作用乱序 / 重复执行问题如何规避？**

A：Composable 可能频繁执行（动画时每帧）、可能被跳过、可能被重启，**执行顺序不可依赖**。规避原则：①任何有副作用的操作（网络、数据库、注册监听、改全局变量）必须放进 `LaunchedEffect`/`DisposableEffect`/`SideEffect`；②不在 Composable 体内写状态（避免反向写入）；③`LaunchedEffect` 的 key 必须是稳定的（不要传每次重组都新建的列表/对象），否则协程反复重启；④`DisposableEffect` 必须写 `onDispose`；⑤长期副作用要读最新 lambda 时用 `rememberUpdatedState` 而不是把 lambda 当 key。

**Q30：Room 迁移做错了会怎样？如何安全地做数据库迁移？**

A：若 `version` 提升但缺少 `Migration`，Room 默认抛 `IllegalStateException`（破坏性迁移被禁用）。若配置了 `fallbackToDestructiveMigration()`，Room 会**直接删库重建**——用户数据全丢，生产环境绝不能对业务数据这么做。

安全做法：①`exportSchema = true` + `room.schemaLocation` 导出 JSON；②为每个版本区间写 `Migration(start, end)`，简单变更可用 `@AutoMigration`；③用 `MigrationTestHelper` 做自动化测试；④大表 ALTER 注意 SQLite 限制（改列名 / 加非空列需建新表 + 数据拷贝 + 重命名）；⑤降级用 `fallbackToDestructiveMigrationOnDowngrade`。

---

## 面试追问补充：12-Jetpack与Compose

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：12-Jetpack与Compose 的核心抽象是什么，边界在哪里？**  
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

