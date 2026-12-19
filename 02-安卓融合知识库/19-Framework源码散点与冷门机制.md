# Framework 源码散点与冷门机制


## 相关文档

- [[04-Android系统启动与进程]]
- [[05-Binder与IPC机制]]
- [[06-Handler与消息机制]]
- [[07-四大组件与Context]]
- [[16-存储-WebView-安全与工程细节]]
- [[09-性能优化全栈]]

---

> 定位：本文件是 [[04-Android系统启动与进程]]、[[05-Binder与IPC机制]]、[[06-Handler与消息机制]] 的**补集**。
> 04/05/06 已经把主线讲透（init → Zygote → SystemServer → AMS、Binder 驱动与 AIDL、Handler/Looper/MessageQueue/同步屏障），
> 这里只补**同一批源码目录里散落的、主线之外的机制**：Context 体系、ThreadLocal 的真实用例、SparseArray、广播、运行时权限、
> FileProvider、I18N、Sensor、Log/trace/adb、aapt 与 inflate、Window/DecorView、Surface 跨进程、vsync、
> Binder 进阶（多服务/认证/重连/BinderPool）、ServiceManager 实现细节、ContentProvider、Messenger、Loader、ActivityRecord 与重启 Retain。
>
> 所有配图（外链或相对路径图片）承载的关键结论，都在正文中用文字重新描述了一遍，源目录即使被删除知识也不丢。

**目录**

- 一、Context 体系：一个 App 里到底有几个 Context
- 二、ThreadLocal：Looper 之外的三个真实用例
- 三、SparseArray / ArrayMap / HashMap：Android 的数据结构选型
- 四、广播：从 sendBroadcast 到 onReceive 的完整链路
- 五、运行时权限：一次 grant 的完整链路
- 六、FileProvider 与 content:// URI 暴露
- 七、I18N 与资源限定符：资源到底怎么被选中
- 八、Sensor：Framework 里的一条实时数据通路
- 九、Log / trace / adb：三条调试管道
- 十、aapt / 资源编译与 inflate 的 XML 解析链路
- 十一、Window / PhoneWindow / DecorView 与窗口添加
- 十二、Surface 与 SurfaceFlinger 的跨进程传递
- 十三、vsync 与 Choreographer 时序
- 十四、Binder 进阶：多服务、认证、死亡重连、连接池
- 十五、ServiceManager：启动与 addService/getService 的实现细节
- 十六、ContentProvider：发布与查询链路
- 十七、Messenger：AIDL 的轻量替身
- 十八、Loader：配置变更不丢数据的异步框架
- 十九、ActivityRecord、重启与 Retain
- 二十、应用启动与进程创建：主线之外的四个补充点
- 二十一、Native 智能指针 sp / wp / RefBase 三板斧
- 二十二、输入事件管道：InputReader / InputDispatcher 与 InputChannel
- 二十三、WakeLock / PowerManagerService 与 BatteryStats 耗电统计
- 面试宝典

---

## 一、Context 体系：一个 App 里到底有几个 Context

### 1.1 分层结构与"装饰者模式"

Context 类本身是 `abstract class`，真正干活的只有两个实现：**ContextImpl**（真正的功能实现体）与 **ContextWrapper**（空壳代理）。
Activity / Service / Application 都间接继承 Context，但继承的"壳"不一样：

- `Activity extends ContextThemeWrapper`（有 UI、有主题）
- `Service extends ContextWrapper`（无 UI）
- `Application extends ContextWrapper`（无 UI）

```
                    java.lang.Object
                          |
                    android.content.Context  (abstract class)
                          |
        +-----------------+-----------------+
        |                 |                 |
 ContextWrapper          |            (直接抽象成员)
        |                 |
 +------+------+          |
 |             |          |
ContextTheme  .          |
Wrapper       |          |
 |            |          |
Activity      |        Service / Application
              |
     (内部持有 Context mBase，真正的功能体)
              |
        ContextImpl  <--- 真正实现 getResources() / startActivity() / bindService() ...
              |
        +-----+-----+
        |           |
 ActivityContext  AppContext/SplitContext
 (带 activityToken)(无 token，跟 Activity 解耦)

 创建数量：Application(1) + 已创建的 Activity(每个1) + 已创建的 Service(每个1)
           + ContextThemeWrapper(Dialog/ContextMenu 等辅助)  =>  不是只有 1 个
```

### 1.2 三种组件的 Context 创建时机（三处不同代码）

| 组件 | 创建入口 | 创建方法 | 传入的 token | 备注 |
| --- | --- | --- | --- | --- |
| Application | `ActivityThread.handleBindApplication` → `LoadedApk.makeApplication` | `ContextImpl.createAppContext` | `null` | 一个进程一个 Application，全局单例 |
| Activity | `ActivityThread.performLaunchActivity` → `createBaseContextForActivity` | `ContextImpl.createActivityContext` | `r.token`（ActivityRecord 的 Binder） | 带 `activityToken`，资源绑定 displayId/overrideConfig |
| Service | `ActivityThread.handleCreateService` | `ContextImpl.createAppContext` | `null` | 内部再触发 `makeApplication`，保证 Application 已存在 |
| BroadcastReceiver | `handleReceiver` | 复用 `app.getBaseContext()` | — | **Receiver 自己不创建 Context** |

```java
// frameworks/base/core/java/android/app/LoadedApk.java
public Application makeApplication(boolean forceDefaultAppClass,
        Instrumentation instrumentation) {
    if (mApplication != null) {
        return mApplication; // 单例，第二次直接返回
    }
    Application app = null;
    String appClass = mApplicationInfo.className;
    if (forceDefaultAppClass || (appClass == null)) {
        appClass = "android.app.Application";
    }
    try {
        java.lang.ClassLoader cl = getClassLoader();
        // 1) 创建 Application 对应的 ContextImpl
        ContextImpl appContext = ContextImpl.createAppContext(mActivityThread, this);
        // 2) 通过 Instrumentation 反射创建 Application，并 attach(context)
        app = mActivityThread.mInstrumentation.newApplication(cl, appClass, appContext);
        // 3) 反向持有，方便 ContextImpl 访问 Application
        appContext.setOuterContext(app);
    } catch (Exception e) { /* Instrumentation.onException ... */ }
    mActivityThread.mAllApplications.add(app);
    mApplication = app;
    if (instrumentation != null) {
        try {
            instrumentation.callApplicationOnCreate(app);   // 直接调 app.onCreate()
        } catch (Exception e) { /* ... */ }
    }
    return app;
}
```

### 1.3 三种 Context 的能力差异（面试高频）

| 功能 | Application | Service | Activity |
| --- | --- | --- | --- |
| Start an Activity | 需要 `FLAG_ACTIVITY_NEW_TASK`，否则抛 `AndroidRuntimeException` | 同 Application | 直接 OK |
| Show a Dialog / Toast(with custom view) | 不行（无窗口 token） | 不行 | **必须** |
| Layout Inflation | 可行 | 可行 | 可行 |
| Start / Bind Service | 可行 | 可行 | 可行 |
| Send / Register broadcast | 可行 | 可行 | 可行 |
| Get resources / assets | 可行 | 可行 | 可行 |

抛出错误的原文：

```
java.lang.RuntimeException: Unable to create application
com.xxx.MyApplication: android.util.AndroidRuntimeException:
Calling startActivity() from outside of an Activity context
requires the FLAG_ACTIVITY_NEW_TASK flag. Is this really what you want?
```

```java
// ContextWrapper：所有方法都是委托给 mBase
protected void attachBaseContext(Context base) {
    if (mBase != null) {
        throw new IllegalStateException("Base context already set");
    }
    mBase = base;  // 只能赋值一次
}
```

### 1.4 关键结论

- Context 是**装饰者模式**：Activity/Service/Application 是壳，ContextImpl 是核。
- 组件生命周期固定顺序：**构造函数 → attachBaseContext() → onCreate()**。
- 所以在 `Application.attachBaseContext()` 里 `getApplicationContext()` 是可以的，但在 `Application` 构造函数里不行（mBase 还没赋值）。
- Context 内存泄漏的根源：长生命周期对象（单例、static）持有 Activity 引用 → 建议在 `onDestroy` 中置空 / 用 `applicationContext`。
- `getBaseContext()` 返回的是壳里面的 `mBase`（即 ContextImpl）；`this` 返回的是壳自己。

---

## 二、ThreadLocal：Looper 之外的三个真实用例

### 2.1 数据结构全景

```
Thread  (java.lang.Thread)
  |
  +-- ThreadLocal.ThreadLocalMap  threadLocals   (懒创建)
          |
          +-- Entry[] table    长度为 2 的 N 次方，初始 16
                 |
                 +-- Entry extends WeakReference<ThreadLocal<?>>
                 |        ThreadLocal<?> key  (弱引用)
                 |        Object       value  (强引用)   <-- 泄漏点在这里
                 |
        索引 = key.threadLocalHashCode & (len - 1)
        冲突 = 向后环形 nextIndex() 找空位 (开放寻址)
```

### 2.2 ThreadLocal 源码节选（set / get / 哈希）

```java
// java.lang.ThreadLocal
private final int threadLocalHashCode = nextHashCode();
private static final AtomicInteger nextHashCode = new AtomicInteger();
private static final int HASH_INCREMENT = 0x61c88647;   // 魔数 = 2^32 * 黄金分割比
private static int nextHashCode() {
    return nextHashCode.getAndAdd(HASH_INCREMENT);
}

public void set(T value) {
    Thread t = Thread.currentThread();
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        map.set(this, value);
    } else {
        createMap(t, value);
    }
}

public T get() {
    Thread t = Thread.currentThread();
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        ThreadLocalMap.Entry e = map.getEntry(this);
        if (e != null) {
            @SuppressWarnings("unchecked")
            T result = (T) e.value;
            return result;
        }
    }
    return setInitialValue();
}

// ThreadLocalMap.set：命中 key 覆盖；key==null(脏) 走 replaceStaleEntry；否则插入后判扩容
private void set(ThreadLocal<?> key, Object value) {
    Entry[] tab = table;
    int len = tab.length;
    int i = key.threadLocalHashCode & (len - 1);
    for (Entry e = tab[i]; e != null; e = tab[i = nextIndex(i, len)]) {
        ThreadLocal<?> k = e.get();
        if (k == key) { e.value = value; return; }
        if (k == null) { replaceStaleEntry(key, value, i); return; }
    }
    tab[i] = new Entry(key, value);
    int sz = ++size;
    if (!cleanSomeSlots(i, sz) && sz >= threshold) {
        rehash();
    }
}
```

### 2.3 扩容与脏数据清理（和 HashMap 不一样的地方）

| 维度 | HashMap | ThreadLocalMap |
| --- | --- | --- |
| 数据结构 | 数组 + 链表/红黑树 | 数组（开放寻址） |
| 扩容时机 | size > threshold 才扩容 | `rehash()` 先清脏数据，若 `size >= threshold - threshold/4` 就扩容（提前扩容，避免迟滞） |
| 阈值 | `capacity * 0.75` | `len * 2 / 3`（初始 16 → 可用 10） |
| 脏数据 | 无 | `expungeStaleEntry()` / `cleanSomeSlots()` |
| key | 强引用 | 弱引用（Entry extends WeakReference） |

```java
// 脏数据清理 + rehash（注意 key==null 时把 value 置 null 帮助 GC）
private void expungeStaleEntry(int staleSlot) {
    tab[staleSlot].value = null;
    tab[staleSlot] = null;
    size--;
    Entry e;
    int i;
    for (i = nextIndex(staleSlot, len); (e = tab[i]) != null; i = nextIndex(i, len)) {
        ThreadLocal<?> k = e.get();
        if (k == null) {
            e.value = null;
            tab[i] = null;
            size--;
        } else {
            int h = k.threadLocalHashCode & (len - 1);   // 理想位置
            if (h != i) {                                 // 当初被挤到后面了，现在搬回去
                tab[i] = null;
                while (tab[h] != null) { h = nextIndex(h, len); }
                tab[h] = e;
            }
        }
    }
    return i;
}
```

### 2.4 ThreadLocal vs 其它"线程本地"方案

| 方案 | 实现 | 典型开销 | 典型场景 |
| --- | --- | --- | --- |
| `ThreadLocal<T>` | Thread.threadLocals 里的 ThreadLocalMap | 中等（哈希 + 寻址） | Looper、非ensus 状态、SDK 内部上下文 |
| `synchronized` | 共享变量加锁 | 高（加锁/阻塞） | 多线程共享可变状态 |
| `volatile` | 共享变量 + 内存可见 | 低（无锁但读 volatile） | 只要求可见性、一次写多读 |
| `ThreadLocalRandom` | 基于 ThreadLocal 特化的哈希 | 低 | 并发随机数，避免全局 Random 锁竞争 |
| `InheritableThreadLocal` | 父线程建 Thread 时复制 | 中（建线程时全量复制） | 子线程继承父线程上下文（**有坑：线程池复用时不生效**） |

### 2.5 与 HandlerThread / Loader 的关系

ThreadLocal 是"线程私有一份"的通用能力，Framework 里三个经典用法：

1. **Looper**：`ThreadLocal<Looper>` 保证每个线程自己的 Looper，`Looper.prepare()` 里 `sThreadLocal.set(this)`。
2. **HandlerThread**：本质是 `Thread + Looper + Handler`，`AsyncTask`/`IntentService` 的格式化执行者。
3. **主线程调用栈/非entric 状态**：`Trace`、`Choreographer`（主线程）、`Framework` 的 `StrictMode` 检测器。

```java
// HandlerThread：自带 Looper 的线程，start() 之后才能拿到 looper
public class HandlerThread extends Thread {
    Looper looper;
    private @Nullable Handler handler;

    protected void onLooperPrepared() { }   // 子类可覆写做初始化（如 SQLiteOpenHelper）

    @Override
    public void run() {
        Looper.prepare();                    // 把自己的 Looper 塞进 ThreadLocal
        synchronized (this) {
            looper = Looper.myLooper();
            notifyAll();                     // 唤醒 getLooper() 的等待
        }
        onLooperPrepared();
        Looper.loop();
    }

    public Looper getLooper() {
        synchronized (this) {
            while (looper == null && !isAlive()) { wait(); }
        }
        return looper;
    }
}
```

### 2.6 内存泄漏的正确写法

```java
static class MyManagerHolder {
    // 静态 + WeakReference：避免 Activity 泄漏
    static WeakReference<MyManager> sRef;
}
// 正确姿势：在不需要的时候 remove()
private void onDestroy() {
    sThreadLocal.remove();   // 断掉 Thread -> ThreadLocalMap -> Entry -> value 的引用链
}
```

### 2.7 结论

泄漏链路是 `Thread → ThreadLocalMap → Entry → value`，key 是弱引用能被 GC，**value 不能被回收**，而线程池里的 Thread 永不销毁所以泄漏永久存在。ThreadLocal 自身已有 `replaceStaleEntry` / `cleanSomeSlots` 兜底，但**不能保证及时**，所以业务自行 `remove()`。

---

## 三、SparseArray / ArrayMap / HashMap：Android 的数据结构选型

### 3.1 SparseArray 的内部形态

```
SparseArray<E>
  +-- int[]   mKeys      （递增有序，二分查找）
  +-- Object[] mValues   （与 mKeys 下标一一对应）
  +-- int      mSize
  +-- boolean  mGarbage  （"延迟 GC"标志位）
  +-- Object   DELETED   （删除标记，不立刻搬移数组）

put(5, v)  ==>  binarySearch(mKeys, mSize, 5) 返回 ~insertPos
                 GrowingArrayUtils.insert() 搬移 + 扩容
remove(5)  ==>  mValues[i] = DELETED; mGarbage = true;   // 不搬移！
get(5)     ==>  binarySearch；i<0 或 mValues[i]==DELETED 返回默认值
```

### 3.2 三种 Map 的选型对比

| 维度 | SparseArray | ArrayMap | HashMap |
| --- | --- | --- | --- |
| key 类型 | 必须 int | 任意 Object | 任意 Object |
| 存储结构 | 两个平行数组（keys/values） | 两个平行数组 + 二分/哈希混合 | 数组 + 链表/红黑树 |
| 查找 | 二分 O(log n) | 哈希 + 二分，小 map 更快 | 哈希 O(1) |
| 插入 | O(n) 搬移 | O(n) 搬移 | O(1) |
| 装箱 | **无**（int 直接存） | 无（key/value 都是 Object 数组，但有 Entry 对象开销取决于实现） | K/V 都是对象，有装箱 |
| 默认容量 / 扩容 | 10，不够双份 | 4（未设置 key 时 0）→ 双份 | 16 → 2.5 倍（0.75*16+1=25） |
| GC 压力 | 最小（无包装对象） | 小 | 大（每个 Entry 一个对象） |
| 适合规模 | < 1000 | < 1000 | 大 map |

### 3.3 SparseArray 源码节选（put / remove / gc）

```java
public void put(int key, E value) {
    int i = ContainerHelpers.binarySearch(mKeys, mSize, key);
    if (i >= 0) {                 // key 已存在，直接覆盖
        mValues[i] = value;
        return;
    }
    i = ~i;                       // 取反：既是"插入位"，又是"没找到"的负数标志
    if (i < mSize && mValues[i] == DELETED) {
        mKeys[i] = key;           // 复用刚被删除的坑位，省一次搬移
        mValues[i] = value;
        return;
    }
    if (mGarbage && mSize >= mKeys.length) {
        gc();                     // 延迟整理：只在"放不下"时才真的搬
        i = ~ContainerHelpers.binarySearch(mKeys, mSize, key);
    }
    mKeys = GrowingArrayUtils.insert(mKeys, mSize, i, key);
    mValues = GrowingArrayUtils.insert(mValues, mSize, i, value);
    mSize++;
}

public void delete(int key) {
    int i = ContainerHelpers.binarySearch(mKeys, mSize, key);
    if (i >= 0) {
        if (mValues[i] != DELETED) {
            mValues[i] = DELETED;   // 只打标记，不搬移
            mGarbage = true;
        }
    }
}

private void gc() {
    int n = mSize, o = 0;
    int[] keys = mKeys;
    Object[] values = mValues;
    for (int i = 0; i < n; i++) {
        Object val = values[i];
        if (val != DELETED) {
            if (i != o) { keys[o] = keys[i]; values[o] = val; values[i] = null; }
            o++;
        }
    }
    mGarbage = false;
    mSize = o;
}
```

### 3.4 什么时候用谁（一句话决策）

- key 是 int 且 map 较小（< 1000 项）→ `SparseArray`。
- key 是 String/对象且 map 较小 → `ArrayMap`。
- 大 map（> 1000 项）或插入删除远多于查找 → `HashMap`。
- 有没有 `SparseBooleanArray`（key/value 都是 boolean）/`SparseLongArray`（int→long）/`LongSparseArray`（long→Object），压紧字段避免对象化。

---

## 四、广播：从 sendBroadcast 到 onReceive 的完整链路

### 4.1 四种广播与两条队列

```
                    Android 8.0+ 静态广播受限
                    Android 3.1+ 冷启动 Intent 过滤
                            |
   sendBroadcast / sendOrderedBroadcast / sendStickyBroadcast
                            |
                    ContextImpl.sendBroadcast
                            |  Binder
                            v
        ==================== system_server (AMS) ====================
                            |
               enqueueParallelBroadcastsLocked()   -> mParallelBroadcasts (ArrayList)
               enqueueOrderedBroadcastLocked()     -> mOrderedBroadcasts   (ArrayList)
                            |
               BroadcastQueue.scheduleBroadcastsLocked()
                            |  mHandler.sendMessage(BROADCAST_INTENT_MSG)
                            v
               BroadcastQueue.processNextBroadcast()
                            |
        +-------------------+--------------------+
        |                                        |
   并行分发 deliverToRegisteredReceiverLocked   串行分发（有序/静态）
        |                                        |
        v                                        v
  app.thread.scheduleRegisteredReceiver    app.thread.scheduleReceiver
   (动态 Receiver 的 InnerReceiver)         (静态 Receiver)
        |  Binder                                |  Binder
        v                                        v
  LoadedApk.ReceiverDispatcher           ActivityThread.handleReceiver
    .InnerReceiver.performReceive          (复用 Application 的 Context)
        |  mActivityThread.post(args)
        v
  BroadcastReceiver.onReceive()  ----finish()--> am.finishReceiver()
        |                                        |
        +---------> AMS.finishReceiver(...)  -> finishReceiverLocked()
                                            -> processNextBroadcastLocked()   (串行下一条)
```

### 4.2 广播类型对比

| 类型 | 队列 | 分发方式 | 能否 `abortBroadcast` | 能否拿结果 API | 典型场景 |
| --- | --- | --- | --- | --- | --- |
| `sendBroadcast` 普通 | `mParallelBroadcasts` | 并行（**所有动态注册的 Receiver 同帧全部收到**） | 否 | 否 | 通知刷新、状态广播 |
| `sendOrderedBroadcast` | `mOrderedBroadcasts` | 串行（按优先级 `priority` / `IntentFilter` 顺序） | **能** | 能（`setResultData` 等） | 需要优先级、需要裁剪 |
| 静态注册（Manifest） | `mOrderedBroadcasts` | **永远串行** | 能 | 能 | 开机、解锁、网络变化 |
| `sendStickyBroadcast` | 普通（粘性） | 并行，且 Intent 会被缓存在 AMS | 否 | 否 | 已基本被系统 API 限制，业务少用 |
| 本地广播 `LocalBroadcastManager`（现已 deprecated，推荐 `Handler`/`MutableBroadcastReceiver`） | 进程内 | 并行 | 否 | 否 | 只想在 App 内部通信 + 防泄漏 |

### 4.3 核心源码：串行 / 并行的分水岭

```java
// frameworks/base/services/core/java/com/android/server/am/BroadcastQueue.java

// 1) 入队后只发一个消息，避免重复调度
public void scheduleBroadcastsLocked() {
    if (mBroadcastsScheduled) { return; }   // 正在分发就跳过
    mHandler.sendMessage(mHandler.obtainMessage(BROADCAST_INTENT_MSG, this));
    mBroadcastsScheduled = true;
}

// 2) 并行分发：直接 for 循环 deliver，不等任何回调
while (mParallelBroadcasts.size() > 0) {
    final BroadcastRecord r = mParallelBroadcasts.remove(0);
    final int N = r.receivers.size();
    for (int i = 0; i < N; i++) {
        Object target = r.receivers.get(i);
        deliverToRegisteredReceiverLocked(r, (BroadcastFilter) target, false, i);
    }
}

// 3) 串行分发中的静态 Receiver：进程没起就挂起，标记为 pending
if ((r.curApp = mService.startProcessLocked(...)) != null) {
    mPendingBroadcast = r;                 // 存起来
    mPendingBroadcastRecvIndex = recIdx;
    return;                                // 等 attachApplication 时再送
}
```

### 4.4 超时、ANR 与 "Receiver 没有 Context"

```java
// 广播超时：now > r.dispatchTime + 2 * TIMEOUT * receiver 个数
if ((numReceivers > 0) && (now > r.dispatchTime + (2 * mConstants.TIMEOUT * numReceivers))) {
    broadcastTimeoutLocked(false);   // 强制 finish 这个广播
    forceReceive = true;
    r.state = BroadcastRecord.IDLE;
}
// 静态 Receiver 走的是 app.thread.scheduleReceiver -> ActivityThread.handleReceiver
private void handleReceiver(ReceiverData data) {
    Application app = packageInfo.makeApplication(false, mInstrumentation);
    ContextImpl context = (ContextImpl) app.getBaseContext();   // 复用 Application 的 Context
    receiver = packageInfo.getAppFactory().instantiateReceiver(cl, data.info.name, data.intent);
    receiver.onReceive(context.getReceiverRestrictedContext(), data.intent);
    if (receiver.getPendingResult() != null) { data.finish(); }
}
```

### 4.5 必须记住的四条结论

1. **静态广播在 PMS 扫描安装时完成注册**（`PackageParser.parsePackage` 阶段就写了 `Activity` 的 `receiver` 标签），所以 App 没启动时也能收开机广播。
2. **广播没有自己的 Context**：`onReceive` 里用的 Context 就是 Application 的 Context（受限的 `getReceiverRestrictedContext()`），所以**不能在 `onReceive` 里弹 Dialog**、不能 `startActivity` 不带 flag。
3. **静态广播 / 有序广播一定串行**，动态并行 Receiver 之间不保证顺序。
4. **静态广播会拉起进程**：进程没启动时，广播被挂到 `mPendingBroadcast`，进程起来后 `attachApplicationLocked → sendPendingBroadcastsLocked → processCurBroadcastLocked` 补发。这也是"广播拉活"的原理，也是 Android 8.0 后台限制的重点打击对象。

### 4.6 动态注册的正确姿势

```java
// AndroidManifest 声明.permission.SYSTEM_ALERT_WINDOW 之类的保护性广播别动态注册
private final BroadcastReceiver mReceiver = new BroadcastReceiver() {
    @Override public void onReceive(Context c, Intent intent) { /* 要短！ANR 10s(前台)/60s(后台) */ }
};
@Override protected void onStart() {
    super.onStart();
    registerReceiver(mReceiver, new IntentFilter(Intent.ACTION_BATTERY_CHANGED));
}
@Override protected void onStop() {
    unregisterReceiver(mReceiver);   // 成对注册/反注册，否则内存泄漏
    super.onStop();
}
```

---

## 五、运行时权限：一次 grant 的完整链路

### 5.1 权限的三种等级

| 等级 | 举例 | 安装时 | 运行时 | 能否再次申请 |
| --- | --- | --- | --- | --- |
| Normal | `INTERNET`、`READ_SYSDOCS` | 自动授予 | 不需要 | — |
| Dangerous | `CAMERA`、`ACCESS_FINE_LOCATION`、`READ_PHONE_STATE` | **不授予** | 弹系统对话框，用户同意后 `granted` | 可以，可被"仅此一次" |
| Signature / SignatureOrSystem | `INSTALL_PACKAGES`、`BLUETOOTH` | 按签名自动授予 | — | — |
| Special（Android 11+ 细分） | `MANAGE_EXTERNAL_STORAGE`、`SYSTEM_ALERT_WINDOW`、`ACTION_MANAGE_OVERLAY_PERMISSION`、`ACCESS_MANAGE_EXTERNAL_STORAGE` | 不授予 | 跳**设置页**授权（无对话框） | — |

### 5.2 请求链路（App → AMS → Instrumentation → Activity）

```
Activity.requestPermissions(permissions, requestCode)
   |
   v  Instrumentation.requestPermissions
ContextImpl.requestPermissions
   |
   v  ActivityManager.getService().requestPermissions(...)   Binder 到 system_server
AMS.requestPermissions
   |  1) checkPermission / 检查 targetSdk >= M 且 AutoRevoke 状态
   |  2) 有已授予的 -> 直接 takePersistableUriPermission 之类处理并 return
   v
AMS.grantRuntimePermissions(...)  ->  PackageManagerService / PermissionManagerService
   |  generatePermissionRequest  生成 PermissionRequest
   v
PermissionDialog（系统 UI，由 system_server 里的 PermissionController 显示）
   |
   v  用户点击 Allow / Deny（或"仅此一次" one-shot）
PackageManagerService.grantRuntimePermission
   |  PackageManager.setPermission / updatePermissions
   |  AppOpsService 同步记录 mode（AppOps 与 permission 是两套记录！）
   v
Callback（ICallbacks.permissionModeChanged）-> AMS 回调
   |
   v
Activity.requestPermissions 的回调 onRequestPermissionsResult(grantResults)
```

### 5.3 关键代码：检查与请求

```java
// 1) 检查（必须判空，因为被拒后数组长度不变但元素为 null）
if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
        != PackageManager.PERMISSION_GRANTED) {
    // 2) 需要解释（仅第一次或用户点了"不再询问"后才适合弹自研弹窗）
    if (ActivityCompat.shouldShowRequestPermissionRationale(this, Manifest.permission.CAMERA)) {
        show rationaleDialog();
    } else {
        ActivityCompat.requestPermissions(this, new String[]{Manifest.permission.CAMERA}, 1001);
    }
}

// 3) 结果处理：grantResults 里是 PackageManager.PERMISSION_GRANTED(-1) / DENIED(-2)，按 permissions 下标一一对应
@Override public void onRequestPermissionsResult(int requestCode, String[] permissions, int[] grantResults) {
    super.onRequestPermissionsResult(requestCode, permissions, grantResults);
    boolean allGranted = grantResults.length > 0;
    for (int r : grantResults) { allGranted &= (r == PackageManager.PERMISSION_GRANTED); }
    if (allGranted) { doCameraWork(); }
}
```

### 5.4 深水区：AppOps、token 与 `checkUriPermission`

- **权限和 AppOps 是两套东西**：`chmod` 级别的 `checkCallingPermission` 只管 uid；`AppOpsService` 管"这一次是否允许"（比如"仅此一次"的位置权限、后台访问剪贴板、读取运行中的其他 App 活动）记录在 `AppOpsService` 的 `AppOpsEntry.opMode`，`mode = MODE_ALLOWED(0) / MODE_IGNORED(1) / MODE_ERRORED(2) / MODE_DEFAULT(-1)`。
- **`grantUriPermission`**：`content://` 的授权不走 runtime permission，而是走"URI 授权"。`Intent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)` 只加一个 flag 是不够的，**必须让接收方拿着 `ContentResolver.grantUriPermission` 或由系统发起的 Intent 传递**；系统服务（如 Camera、ContentPicker）在 `startActivity` 时由 `ActivityManagerService.grantUriPermissionFromIntent` 自动把权限授予目标包。
- **`checkUriPermission`**：`ActivityManagerService` 通过 `mContext.checkUriPermission(uri, uid, pid, modeFlags)` 检查，最终落到 `ActivityManager.checkPermission` + `AppGlobals.getPackageManager().checkUriPermission`。

```java
// Android 11+ 存储权限正确姿势
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
    if (!Environment.isExternalStorageManager()) {
        Intent intent = new Intent(Settings.ACTION_MANAGE_APP_ALL_FILES_ACCESS_PERMISSION);
        intent.setData(Uri.parse("package:" + getPackageName()));
        startActivity(intent);
    }
} else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
    // requestLegacyExternalStorage / MANAGE_EXTERNAL_STORAGE
}
```

### 5.5 坑清单

1. `minSdkVersion >= 23` 才需要在运行时申请；`targetSdk < 23` 的 App 在 Android 23+ 上**默认全部授予**（但 Android 12+ 对 targetSdk<23 有额外限制）。
2. 申请时弹系统对话框，**无法自定义 UI**；只能自定义"为什么需要"的说明弹窗，在 `shouldShowRequestPermissionRationale` 为 true 时展示。
3. 拒绝后 `shouldShowRequestPermissionRationale` 变 false 表示"不再询问"，此时再 request 什么都不会弹，只能跳 `Settings.ACTION_APPLICATION_DETAILS_SETTINGS`。
4. 权限是**按组**的（`PERMISSION_GROUP`），但用户只能单独 Grant 单个权限（Android 13 起可以按组弹"仅此一次"）。
5. `onRequestPermissionsResult` 在 **Android 10+ 已能正确回调**到 `registerForActivityResult`；但 `requestPermissions()` 仍然只能在 **Resume 状态的 Activity** 里调用。

---

## 六、FileProvider 与 content:// URI 暴露

### 6.1 为什么必须有 FileProvider

Android 7.0（API 24）开始，系统强制启用 "StrictMode API 策略"：**不允许在 App 之间用 `file://` 传递 File**，否则直接抛 `FileUriExposedException: file:///... exposed beyond app through Intent.getXxx()`，是 Crash 不是警告。

```
App A                                   system_server/WMS/AMS
  | File file                                    |
  | Uri.fromFile(file) ---- file:// ---->         |  (被拒绝)
  |
  | FileProvider.getUriForFile(context, AUTH, file)
  |   -> content://pkg-authority/app_internal/xxx.jpg
  |   -> Intent.setFlags(FLAG_GRANT_READ_URI_PERMISSION)
  |   -> ActivityManager.grantUriPermissionFromIntent()
  |        把这条"读权限"记录进 ActivityManagerService.mGrantedUriPermissions
  +----------------------------------------------> 接收方 ContentResolver.openInputStream(uri)
                                                  可以正常读
```

### 6.2 三种方案对比

| 方案 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 降 `targetSdkVersion` 到 23 | 绕过限制 | 一行 | 不可取，O  TA 会拒绝上架 |
| 官方 `FileProvider`（`androidx.core:core`） | Manifest 声明 + `@xml/file_paths` + `getUriForFile` | 官方、自动处理授权 | 只能暴露白名单目录 |
| 自写 `ContentProvider` + `openFile` | 自己控制 | 完全可控（可跨目录、可按 token 鉴权） | 要自己写权限校验 |

### 6.3 FileProvider 的完整配置代码

```xml
<!-- AndroidManifest.xml -->
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths"/>
</provider>
```

```xml
<!-- res/xml/file_paths.xml -->
<paths xmlns:android="http://schemas.android.com/apk/res/android">
    <files-path        name="app_internal"        path="/" />
    <cache-path        name="app_internal_cache"  path="/" />
    <external-path     name="sd_external"         path="com.mondial.fashiontech" />
    <external-files-path name="app_external"      path="/" />
    <external-cache-path name="app_external_cache" path="/" />
    <!-- root-path name="root" path="/" />  不推荐：等于把整个文件系统目录暴露出去 -->
</paths>
```

```java
// 1) 7.0 之前：file://
Uri fileUri = Uri.fromFile(targetFile);
// 2) 7.0 之后：content://
Uri contentUri = FileProvider.getUriForFile(context, authority, targetFile);
intent.putExtra(MediaStore.EXTRA_OUTPUT, contentUri);
intent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);   // 授权给"接收方"
// 3) 拍照这类需要"回写"的场景，必须再带 NEW_TASK
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
    intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK | Intent.FLAG_GRANT_READ_URI_PERMISSION);
}
```

### 6.4 FileProvider 的三个实现细节

1. **`authority` 必须全局唯一**：`${applicationId}.fileprovider`，否则多进程/多 flavor 安装会 `INSTALL_FAILED_CONFLICTING_PROVIDER`。
2. **`name` 是 URI 的第一段路径**：`content://com.xxx.fileprovider/app_internal/name.jpg`，`name` 必须唯一（不同 path 可以重名会互相覆盖）。
3. **`generateUriId` / 随机化**：Android 7+ 的 FileProvider 会给 path 段附加随机数字后缀（`<name>_<random>`）防止被猜；`queryUriPermission` 返回的属性里 `FLAG_GRANT_READ_URI_PERMISSION` 才是能不能读的关键。

### 6.5 Uri 家族速查

| Uri 形态 | 含义 | 获取方式 |
| --- | --- | --- |
| `file:///android_asset/index.html` | assets 下的文件（WebView 要允许 `fileAccessFromFileURLs`） | 直接拼字符串 |
| `content://media/external/images/media/123` | 媒体库 | `MediaStore.Images.Media.EXTERNAL_CONTENT_URI` |
| `android.resource://pkg/123` / `android.resource://pkg/name` | 应用内资源 | `Uri.parse("android.resource://" + pkg + "/" + R.raw.xxx)` |
| `content://pkg.authority/app_internal/a.png` | FileProvider 产出 | `FileProvider.getUriForFile` |
| `package:` / `package:com.xxx` | 包相关 | `Uri.parse("package:" + pkg)` |

`java.net.URI`（JDK）与 `android.net.Uri`（Android）是两回事：Android 的 `Uri` 是不可变（immutable）的 URI 引用，对无效输入不抛异常而是返回垃圾值，遵循 RFC 2396 且专门为 Android 做了轻量优化（字符串常量池 + `findFormattinglevation` 之类的手写解析）。

---

## 七、I18N 与资源限定符：资源到底怎么被选中

### 7.1 限定符匹配的编译期 / 运行期模型

```
res/
 ├── values/strings.xml                      默认（无任何限定符）
 ├── values-zh-rCN/strings.xml               中国简体
 ├── values-zh-rTW/strings.xml               台湾繁体
 ├── values-en-rGB/strings.xml
 ├── values-es-r419/strings.xml
 ├── drawable-mdpi/  drawable-hdpi/  drawable-xhdpi/  (旧方案，已废弃)
 ├── drawable-xxhdpi/ drawable-xxxhdpi/
 ├── layout-land/                            横屏
 ├── layout-sw600dp/                         最小宽度 ≥ 600dp（Fragment 双栏）
 ├── layout-w820dp/
 ├── mipmap-anydpi-v26/ic_launcher.xml       自定图标
 ├── values-v21/ styles.xml                  API 21+
 ├── values-night/colors.xml                 深色模式（Android 10 起 -night）
 ├── values-round/                           ！圆屏（Android Wear）
 └── values-notround/

 编译（aapt2）：每个限定符目录 -> 一棵资源表（ResTable / resources.arsc）
 运行（AssetManager）：Configuration 计算  ->  ResTable::findResource  ->  ResId +  espec
```

### 7.2 匹配规则（按优先级从高到低）

Resource Manager 匹配资源时按"限定符优先级"依次比较，LCU（language）、LD（layout direction）、SC（screen）、MCC/MNC、N/W（navigation）等，**每匹配上一个限定符就淘汰一批目录**，直到只剩一个。

| 限定符 | 关键字 | 含义 | 示例 |
| --- | --- | --- | --- |
| MCC / MNC | `mcc310`, `mcc310-mnc100` | 运营商国家码 / 网络码 | 少数定制 ROM 用 |
| Language + Region | `values-zh-rCN`, `values-rCH` | 语言 - 地区（r 是固定前缀） | 最常用 |
| Layout Direction | `ldrtl`, `ldltr` | 布局方向（阿拉伯语 RTL） | Android 4.4+ |
| smallestWidth | `sw600dp`, `sw720dp` | 最小宽（**最可靠的平板/大屏判定**） | 推荐 |
| availableWidth / Height | `w600dp`, `h600dp` | 可用宽/高（带单位 dp） | 折叠屏 |
| screenSize | `large`, `small`, `xlarge` | 已过时 | 不推荐 |
| screenLayout | `long`, `notlong`, `round`, `noround` | 屏幕长/圆（手表） | Wear |
| screenOrientation | `port`, `land`, `square` | 竖屏/横屏 | |
| UI Mode | `undescribed`, `normal`, `night`, `round`, `keyboard`, `nokeyboard`, `touch`, `notouch`, `dock`, `nodock` | 深色 `night` 就在这里 | Android 8+ |
| dock mode | `dock`, `car`, `desk`, ` television`, `watch` | 硬件类型 | |
| density | `ldpi/mdpi/hdpi/xhdpi/xxhdpi/xxxhdpi/tvdpi/anydpi/nodpi` | 屏幕密度 | |
| touchscreen | `notouch`, `finger` | | |
| keyboard | `keysexposed`, `keyboardhidden`, `keyssoft` | 输入法是否弹出 | |
| navigation | `navexposed`, `navhidden`, `dpad`, `trackball`, `wheel` | | |
| screen setup | `small`, `medium`, `large` | 已过时 | |
| API level | `v21`, `v26` | 版本限定 | |

### 7.3 应用内切换语言：7.0 是分水岭

```java
// ===== Android 7.0 之前的做法（已废弃，Android N 起可能失效）=====
Resources resources = context.getResources();
DisplayMetrics dm = resources.getDisplayMetrics();
Configuration config = resources.getConfiguration();
config.locale = Locale.SIMPLIFIED_CHINESE;
resources.updateConfiguration(config, dm);      // 全局生效，但被废弃

// ===== Android 7.0+ 正确做法：语言要"种进 Context"，每个 Context 都要种 =====
@Override
protected void attachBaseContext(Context base) {
    super.attachBaseContext(configLanguage(base));   // 关键！在 attachBaseContext 里替换
}

private Context configLanguage(Context context) {
    Locale locale = getLocale();                      // 自己从 SP 读
    if (locale == null) { return context; }
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
        Configuration configuration = context.getResources().getConfiguration();
        configuration.setLocale(locale);
        return context.createConfigurationContext(configuration);   // 返回"带语言的新 Context"
    }
    // <= N 且 >= JELLY_BEAN
    Resources resources = context.getResources();
    Configuration config = resources.getConfiguration();
    config.setLocale(locale);                         // API 17+
    // config.locale = locale;                        // API 16-
    resources.updateConfiguration(config, resources.getDisplayMetrics());
    return context;
}
```

```java
// ===== Android 13 (TIRAMISU) / AppCompat 1.10+ 官方推荐 =====
AppCompatDelegate.setApplicationLocales(LocaleList.forLanguageTags("zh-Hans"));
// 持久生效，不用 recreate，也不会因为配置变化丢状态
AppCompatDelegate.getApplicationLocales();   // 读回来
```

### 7.4 切换语言后要不要重启 Activity

- Android 7.0 之前：`updateConfiguration()` 会改变 Configuration，导致 Activity 重建，所以只要 `recreate()` 当前 Activity 即可。
- 某些机型只 `recreate()` 会出现 Button/TextView 文字没更新的脏数据 → 用"重启 App"的粗暴做法：

```java
// 重启 App：先起一个带全屏黑底 + logo 的过度 Activity，再 kill 自己
Intent intent = new Intent(activity, BlackActivity.class);
intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK | Intent.FLAG_ACTIVITY_CLEAR_TASK);
activity.startActivity(intent);
activity.overridePendingTransition(0, 0);
android.os.Process.killProcess(android.os.Process.myPid());
```

```xml
<!-- BlackActivity 的 theme：用 layer-list 做一个"黑底 + 居中 logo"的窗口背景，消灭白屏 -->
<style name="AppTheme.Black" parent="AppTheme.FullScreen">
    <item name="android:windowFullscreen">true</item>
    <item name="windowActionBar">false</item>
    <item name="android:windowNoTitle">true</item>
    <item name="android:windowBackground">@drawable/bg_black_activity</item>
</style>

<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:drawable="@color/black"/>
    <item android:drawable="@drawable/ic_logo" android:gravity="center"/>
</layer-list>
```

### 7.5 国际化的坑

1. **dp / dpi / ppi**：ppi = 对角线像素数 / 屏幕寸数；dp 是"与密度无关像素"，160dpi = 1dp = 1px，`sp` 是字体缩放像素（只跟随系统字体大小）。
2. `values` 里的**占位符** `%1$s` `%d` 不能写死顺序，多语言语序不同要用位置参数；`getQuantityString()` 的 plural 必须每种语言都配 `one/other`。
3. **字符串太长**导致布局在英文/德文下溢出 → 用 `ellipsize`、`maxLines`。
4. **图标 / 图片**也走限定符（`drawable-zh-rCN/`），但更常见的是把文字画进图里——不要这么做。
5. 深色模式 + 多语言同时存在时，`values-night` 与 `values-zh-rCN` 是两个正交维度，不是二选一。

---

## 八、Sensor：Framework 里的一条实时数据通路

### 8.1 从硬件到 App 的七跳

```
[物理sensor]  --->  HAL (hardware/libhardware 的 sensors HAL, sensors_poll.c)
      |
      v  /dev/iio_... 或 /dev/sensors  (字符设备)
[Kernel 驱动]  (加速度计/陀螺/光感/陀螺, 通常带 FIFO / 批处理)
      |
      v  sensors_poll()  -> 唤醒
[SensorService  (system_sensor, native, 独立进程)]
      |
      |  每条线程:
      |   - "sensor a data thread"  -> 分发给注册了该 sensor 的 connection
      |   - "hothandle" / "background" thread
      v  SensorEventQueue (每进程一个, binder: ISensorServer.createSensorEventQueue)
[SensorService.cpp] ---- Binder (ISensorEventConnection) ----> [SensorManager 在 App 进程]
      |                                                            |
      v                                                            v
[SensorEventQueue]   <======  socketpair (recv/send)  =====  [EventQueueConnection]
      |                                                            |
      v  JNI                                                       v  Looper
[android_hardware_SensorManager.cpp]                        SensorEventListener 回调
      |  dispatchSensorEvents() -> jobjectArray                     (必须指定 looper 才会回调)
      v
[SensorManager.java] -> 分发到注册的 SensorEventListener
```

### 8.2 核心 API 与参数对照

| 概念 | 类 / 方法 | 说明 |
| --- | --- | --- |
| 获取管理器 | `Context.getSystemService(Context.SENSOR_SERVICE)` | 单例 `SensorManager` |
| 列表 | `getSensorList(SENSOR_TYPE_ALL)` / `getDefaultSensor(type)` | |
| 注册 | `registerListener(listener, sensor, samplePeriodUs, maxReportLatencyUs)` | `Us` 微秒 |
| 解绑 | `unregisterListener` | **一定要在 onPause 里做**，否则 Activity 泄漏 |
| 延迟模式 | `SENSOR_DELAY_NORMAL(20ms) / UI(60ms) / GAME(20ms) / FASTEST(0)` | |
| 批处理 | `maxReportLatency` 大值 → 攒一批再上报，省电 | Android 4.4+ |
| 事件 | `SensorEvent.values`（float[]）、`accuracy`、`timestamp`（纳秒，单调时钟） | |

### 8.3 坐标系统与常用算法

```
                    +Z (屏幕朝外/朝向用户)
                     |
                     |
                     |      +Y (屏幕顶部方向, 上)
                     |     /
                     |    /
                     +---------- +X (屏幕右边, 右)
Android 坐标系（右手系）:
  横屏(landscape) 时 X/Y 互换，Z 不变 —— 所以指南针必须考虑 rotation
典型值:
  加速度 (TYPE_ACCELEROMETER) 静止时 z ≈ +9.81 (m/s^2), 单位不是 g
  陀螺 (TYPE_GYROSCOMETER)  单位 rad/s
  磁场 (TYPE_MAGNETIC_FIELD) 单位 μT
  方向 (TYPE_ORIENTATION, 已废弃) azimuth/pitch/roll，现在用 getRotationMatrix
gravity  vs  linear_acceleration:
  gravity = accelerometer - linear_acceleration
  步骤:  lowPass(accelerometer) -> gravity
        linear = accelerometer - gravity
```

```java
// 旋转矩阵 + 方位角（比 TYPE_ORIENTATION 更靠谱）
float[] R = new float[9], values = new float[3];
SensorManager.getRotationMatrix(R, null, accValues, magValues);
// 注意横屏要做 axis 交换
SensorManager.getOrientation(R, values);
float azimuthDeg = Math.toDegrees(values[0]);   // 绕 Z 轴，0~360
float pitchDeg   = Math.toDegrees(values[1]);
float rollDeg    = Math.toDegrees(values[2]);

// 低通滤波拿 gravity
public float[] lowPass(float[] input, float[] output, float alpha) {
    if (output == null) return input.clone();
    for (int i = 0; i < input.length; i++) {
        output[i] = output[i] + alpha * (input[i] - output[i]);
    }
    return output;
}
```

```java
// 注册时指定 Handler/Looper：不指定会用当前线程的 Looper，主线程注册 = 主线程回调
sensorManager.registerListener(listener, sensor, SensorManager.SENSOR_DELAY_GAME,
        sensorManager.new HandlerPoster( Looper.getMainLooper() ));
```

### 8.4 必踩的坑

1. **回调在哪个线程 = 你注册时传的 Looper 所在的线程**；在主线程注册而做重活会卡帧。
2. `SensorEventListener` 是匿名内部类时 Activity 泄漏（它持有 Activity），务必 `unregisterListener` 并置 null。
3. **传感器不是连续工作的**：进入DOZE 会停；屏幕关闭默认不再上报（除非 `flush()` + `maxReportLatency`）。
4. `SensorEvent.timestamp` 是**纳秒**且基于 `elapsedRealtimeNanos`（含深度睡眠），不要用 `System.currentTimeMillis()` 算 delta。
5. Android 12+ 对**运动传感器（加速度/陀螺/重力/旋转向量）有 2s 限制**：后台没有可见 Activity 时 2 秒后停止上报，需要 `FOREGROUND_SERVICE` 或 `android:requiredForAllUsers` 之类的例外。
6. 高通滤波拿不到精确 gravity，真要精确用 `TYPE_GRAVITY` 或 `TYPE_LINEAR_ACCELERATION`（系统已滤波）。

---

## 九、Log / trace / adb：三条调试管道

### 9.1 logcat 的四种 buffer

```
Android 日志分 4 路（logd daemon 统一管理 /dev/log_* 设备节点）：

  buffer          节点              内容                               抓取命令
  main            /dev/log/main     应用层 + Framework 日志            adb logcat -b main
  system          /dev/log/system   Framework/Native 部分系统日志       adb logcat -b system
  radio           /dev/log/radio    RIL / 电话 / 短信 / 数据卡          adb logcat -b radio
  events          /dev/log/events   event log（binary），标签在
                                    /system/etc/event-log-tags          adb logcat -b events -v time
  kernel          /proc/kmsg        Linux 内核日志（需 root）           adb shell cat /proc/kmsg > kernel.log
                                                                        adb shell dmesg
```

`logd` 是一个常驻的 native daemon（`system/log/liblog`），上层 `Log.v/d/i/w/e/wtf` 都是通过 `android_util_Log.cpp` → `logger_write` → `/dev/log_<buffer>` 写进去；logcat 是 reader，通过 socket 读。

### 9.2 常用 logcat 参数

| 参数 | 作用 |
| --- | --- |
| `-c` | 清空 |
| `-b <buffer>` | 指定 buffer |
| `-v <format>` | 输出格式：`brief` `long` `process` `tag` `thread` `time` `datetime` `raw` `threadtime` `brief` |
| `-s <tag>:<priority>` | 按 tag 过滤，如 `-s TAG:V` |
| `--pid=<pid>` | 只看某个进程 |
| `-S` | 统计输出（size） |
| `grep`/`-e` | 文本过滤 |
| `<tag> <priority>` | `adb logcat ActivityManager:D *:S` |

### 9.3 Trace / systrace / perfetto

```java
// Java 层插桩：只在 debug 构建里开，release 会被 lint 提示 Avoid using Log.println?
Trace.beginSection("MainActivity.onCreate");
try {
    parseBigJson();
} finally {
    Trace.endSection();     // 必须配对，否则 systrace 上 section 串台
}
```

```bash
# 老 systrace（API 18+，已标记废弃）
python3 systrace.py -t 10 -o trace.html -a com.example g view sched freq

# 新 perfetto（API 23+，推荐）
adb shell perfetto -t 10s -o /data/local/tmp/trace.pb \
    -c - --query  <<'EOF'
profile_data { buffer_config { } }
sched { }
sched_waking { }
freq { }
dumpstart
EOF
adb pull /data/local/tmp/trace.pb .
```

### 9.4 adb 的架构与主端口

```
                 PC (adb client + adb server)
                       |  TCP 5037 (server 监听，所有 client 都走这)
                       v
              adb server (host process)
                 |                    |
       scan 5555-5585 奇数端口        |
                 |                    |
        emulator/device adbd (daemon, 设备端 /system/bin/adbd)
                 |
        +--------+--------+
        |                 |
   偶数端口 = console    奇数端口 = adb 连接
   (qemu console)       (tcp:5555 <-> adbd)
```

| 目标 | 命令 |
| --- | --- |
| 指定设备 | `-d`（唯一 USB）/ `-e`（唯一模拟器）/ `-s <serial>` |
| 重启 adb | `adb kill-server` / `adb start-server` / `adb -P <port> start-server` |
| 无线调试 | `adb tcpip 5555` → 拔 USB → `adb connect <ip>:5555` |
| 端口转发 | `adb forward tcp:6100 tcp:7100`；`adb forward tcp:6100 local:logd` |
| 安装/卸载/清数据 | `adb install [-r -t -s -d] x.apk` / `adb uninstall [-k] pkg` / `adb pm clear pkg` |
| 系统服务信息 | `adb shell dumpsys`（全部）/ `dumpsys activity services [pkg]` / `dumpsys meminfo [pkg\|pid]` / `dumpsys display \| grep DisplayDeviceInfo` |
| am / wm / pm | `am start [-a ACTION] [-d DATA] [-n COMP]`、`am broadcast`、`am force-stop pkg`、`wm size/density`、`pm list packages [-f -s -3]`、`pm grant/deny`、`pm reset-permissions` |
| 输入模拟 | `input keyevent KEYCODE_BACK` / `input tap x y` / `input swipe x1 y1 x2 y2` |
| 文件/属性 | `adb pull/push`、`adb shell cat /system/build.prop`、`adb shell cat /proc/cpuinfo` |

```bash
# 实用排查组合拳
adb logcat -v time -s ActivityManager:D *:S
adb shell dumpsys activity activities | grep mFocusedActivity      # 当前前台 Activity
adb shell dumpsys meminfo com.example                              # 内存分类（PSS/Dirty）
adb shell am start -n com.example/.MainActivity -a android.intent.action.VIEW
adb shell wm size                                                  # 分辨率，可 wm size 1080x1920 模拟
adb shell wm density                                               # 密度
adb install -r -t app-debug.apk                                    # 装 testOnly 包
```

```bash
# Windows 下没有 grep，用 findstr
adb shell dumpsys display | findstr DisplayDeviceInfo
```

### 9.5 高性能日志（xlog / Logan 的思路）

`Log.println` 每次都要跨 JNI + 写 `/dev/log_main`，高频日志会拖慢主线程。微信 mars-xlog / 美团 Logan 的做法：

1. 用 **mmap 环形缓冲**把日志先写文件（NIO/MappedByteBuffer），异步 flush；
2. 加密压缩（AES + ZSTD）后按天/按大小切文件；
3. 只在"上传/ bury"时才把文件给服务端，避免 logcat 体积爆炸与敏感信息外泄。

---

## 十、aapt / 资源编译与 inflate 的 XML 解析链路

### 10.1 一次构建里资源是怎么被变成二进制的

```
  res/*.xml, *.9.png, values/*.xml
        |
        |  aapt2 compile (链接期)
        v
  compiled_resource_entries (.flat)      +  res/mipmap-*/*.png (binary)
        |
        |  aapt2 link
        v
  resources.arsc  (资源索引表: ResTable + ResStringPool + ResId)
  R.java / R.txt  (每个 ResId -> 0x0x7f0x0000)
  compiled res     (布局已变成 AXML:二进制 XML, 标签是 ResXMLTree 节点)
        |
        |  PackageManager 安装时 extract / 或 ART 的 odex 阶段
        v
  /data/app/**/split_config.xxx.apk   +  /data/app/**/ oat
        |
        |  AssetManager.addAssetPath
        v
  App 进程: AssetManager -> ApkAssets -> ResTable -> XmlBlock -> XmlResourceParser
```

### 10.2 图片 / 目录 与 aapt 的产物对照

| 产物 | 位置 | 内容 |
| --- | --- | --- |
| `resources.arsc` | Apk 根 | 全局资源表（type/string pool、config 列表、resId→路径映射） |
| `R.java` | `build/generated` | `int` 常量，编译期内联进 dex |
| `*.flat`（aapt2） | 中间产物 | 单文件编译结果 |
| `classes.dex` | Apk 根 | 代码 |
| `AndroidManifest.xml` | Apk 根 | **已二进制化**（AXML），不能直接文本读，要 `aapt dump xmlbinary` |

### 10.3 inflate 的 XML 解析源码（完整链路）

```java
// ====== 第一层：Resources 拿到一个 XmlResourceParser ======
public View inflate(@LayoutRes int resource, @Nullable ViewGroup root, boolean attachToRoot) {
    final Resources res = getContext().getResources();
    View view = tryInflatePrecompiled(resource, res, root, attachToRoot);  // 9.0+ 的"预编译布局"快路径
    if (view != null) { return view; }
    // 关键：拿到解析器（它包含解析后的 xml 布局信息，可以简化看成"包含 xml 格式字符串的缓存对象"）
    XmlResourceParser parser = res.getLayout(resource);
    try {
        return inflate(parser, root, attachToRoot);   // 第二层
    } finally {
        parser.close();
    }
}

// ====== 第二层：AssetsManager 的取值 + 缓存 + XmlBlock ======
public XmlResourceParser getLayout(@LayoutRes int id) throws NotFoundException {
    return loadXmlResourceParser(id, "layout");
}

XmlResourceParser loadXmlResourceParser(@AnyRes int id, @NonNull String type) {
    final TypedValue value = obtainTempTypedValue();       // 对象池
    try {
        final ResourcesImpl impl = mResourcesImpl;
        impl.getValue(id, value, true);                    // nativeGetResourceValue -> 拿到 cookie + data
        if (value.type == TypedValue.TYPE_STRING) {
            return impl.loadXmlResourceParser(value.string.toString(), id, value.assetCookie, type);
        }
        throw new NotFoundException("Resource ID #0x" + Integer.toHexString(id));
    } finally {
        releaseTempTypedValue(value);
    }
}

XmlResourceParser loadXmlResourceParser(@NonNull String file, @AnyRes int id,
        int assetCookie, @NonNull String type) throws NotFoundException {
    if (id != 0) {
        synchronized (mCachedXmlBlocks) {
            // 1) 先查缓存（mCachedXmlBlocks 是个环形数组，最多 4 个）
            for (int i = 0; i < cachedXmlBlockFiles.length; i++) {
                if (cachedXmlBlockCookies[i] == assetCookie && cachedXmlBlockFiles[i] != null
                        && cachedXmlBlockFiles[i].equals(file)) {
                    return cachedXmlBlocks[i].newParser(id);   // 复用 XmlBlock -> 零反序列化
                }
            }
            // 2) 缓存 miss：openXmlBlockAsset（native）解析 AXML 生成 XmlBlock
            final XmlBlock block = mAssets.openXmlBlockAsset(assetCookie, file);
            // 3) LRU 淘汰最老的 block，存入环形缓存
            final int pos = (mLastCachedXmlBlockIndex + 1) % cachedXmlBlocks.length;
            mLastCachedXmlBlockIndex = pos;
            final XmlBlock oldBlock = cachedXmlBlocks[pos];
            if (oldBlock != null) { oldBlock.close(); }
            cachedXmlBlocks[pos] = block;
            return block.newParser(id);
        }
    }
    throw new NotFoundException("File " + file + " from xml type " + type);
}

// ====== 第三层：真正把 xml 变成 View 树 ======
public View inflate(XmlPullParser parser, @Nullable ViewGroup root, boolean attachToRoot) {
    synchronized (mConstructorArgs) {
        final Context inflaterContext = mContext;
        final AttributeSet attrs = Xml.asAttributeSet(parser);
        Context lastContext = (Context) mConstructorArgs[0];
        mConstructorArgs[0] = inflaterContext;
        View result = root;
        try {
            advanceToRootNode(parser);                      // 跳过 <xml/> 探路，定位到根标签
            final String name = parser.getName();
            if (TAG_MERGE.equals(name)) {
                if (root == null || !attachToRoot) {
                    throw new InflateException("<merge /> can be used only with a valid "
                            + "ViewGroup root and attachToRoot=true");
                }
                rInflate(parser, root, inflaterContext, attrs, false);
            } else {
                final View temp = createViewFromTag(root, name, inflaterContext, attrs);
                ViewGroup.LayoutParams params = null;
                if (root != null) {
                    params = root.generateLayoutParams(attrs);
                    if (!attachToRoot) { temp.setLayoutParams(params); }
                }
                rInflate(parser, temp, inflaterContext, attrs, true, true, root);
                if (root != null && attachToRoot) { root.addView(temp, params); }
                if (root == null || attachToRoot) { result = temp; }
            }
        } catch (XmlPullParserException e) { /* InflateException ... */ }
        finally { mConstructorArgs[0] = lastContext; }
        return result;
    }
}
```

### 10.4 aapt 相关命令

```bash
aapt dump resources app.apk | head                 # 列出 resources.arsc 内容
aapt dump xmltree app.apk AndroidManifest.xml      # 读二进制 AndroidManifest
aapt dump badging app.apk                          # 看 package/label/icon/permissions/used-features
aapt dump configurations app.apk                   # 看这个 apk 提供了哪些配置限定符
aapt dump strings app.apk                          # 字符串池
aapt singleCrunch -i in.png -o out.png             # 9-patch 压缩
```

### 10.5 inflate 的性能坑

1. **`<include>` / `<merge>`**：`<merge>` 只能做 `attachToRoot=true` 的 root，否则 `InflateException`。
2. **`LayoutInflater` 的 `Factory2`**：`AppCompatDelegate.setLayoutInflaterFactory` 会接管所有 View 创建（这也是 AppCompat 把 `TextView` 换成 `AppCompatTextView` 的地方）；自定义 View  constructors 里的 `Context` 是被 factory 处理过的那个。
3. **`createViewFromTag` → `onCreateView(name)` → `createView(cls, attrs)`**：反射创建 View，慢；Android 9+ 的 `AppCompatInflateDelegate` + 预编译 (`tryInflatePrecompiled`) 会跳过反射，直接 `new`。
4. **不要在 `onCreate` 里读 View 宽高**：inflate 只是建树，`measure/layout/draw` 发生在 `handleResumeActivity → makeVisible → wm.addView → requestLayout` 之后（详见第十一节）。

---

## 十一、Window / PhoneWindow / DecorView 与窗口添加

### 11.1 三类窗口 + Token 体系

```
Android 的窗口有三大类（WindowManager.LayoutParams.type）：

  1) 应用窗口 TYPE_APPLICATION (=TYPE_BASE_APPLICATION, 1)
     必须对应一个 Activity，在 Activity 里才能创建

  2) 子窗口 FIRST_SUB_WINDOW(1000) ~ LAST_SUB_WINDOW(1999)
     必须有父窗口；type 在 1000 段。PopupWindow 就是子窗口

  3) 系统窗口 FIRST_SYSTEM_WINDOW(2000) ~ LAST_SYSTEM_WINDOW(2999)
     不需要 Activity，但需要权限。App 只能申请其中三种：
        TYPE_TOAST / TYPE_INPUT_METHOD / TYPE_WALLPAPER
     其余（TYPE_PHONE/TYPE_PRIORITY_PHONE/TYPE_SYSTEM_ALERT/
           TYPE_SYSTEM_ERROR/TYPE_SYSTEM_OVERLAY）需要 SYSTEM_ALERT_WINDOW
     再往上（INTERNAL_SYSTEM_WINDOW 等）只有系统签名进程能用

                    token 的四层含义
  Activity.mToken          -> ActivityRecord 的 Binder (AMS 侧的状态锚)
  Window.mAppToken         -> 与 Activity.mToken 是同一个对象（Dialog 时为 null）
  WindowManager.LayoutParams.token
                          -> 应用窗口：先是 mAppToken，addView 时被 ViewRoot 的 W 覆盖
                             子窗口：父窗口的 W
                             系统窗口：null
  View.AttachInfo 三个 token
                          -> mWindowToken (指向 W)
                             mPanelParentWindowToken (子窗口才非空，互斥)
                             mWindow = mWindowToken
```

### 11.2 从 `setContentView` 到屏幕出现

```
Activity.handleLaunchActivity
   -> performLaunchActivity
        -> createBaseContextForActivity        (ContextImpl.createActivityContext)
        -> Instrumentation.newActivity         (反射 new Activity)
        -> Activity.attach(appContext, ...)    (new PhoneWindow, setCallback(this), setWindowManager)
        -> Instrumentation.callActivityOnCreate -> Activity.onCreate
              -> setContentView(resId)
                   -> PhoneWindow.setContentView
                        -> installDecor()
                             -> generateDecor()  -> new DecorView
                             -> generateLayout(mDecor)
                                  getWindowStyle() 读主题
                                  按 features 选 layoutResource
                                  (R.layout.screen_custom_title / screen_action_bar ...)
                                  mDecor.onResourcesLoaded(inflater, layoutResource)
                                  mContentParent = findViewById(ID_ANDROID_CONTENT /*R.id.content*/)
                        -> mLayoutInflater.inflate(layoutResID, mContentParent)   // 业务布局挂上去
                        -> cb.onContentChanged()
   -> handleResumeActivity
        -> performResumeActivity -> Activity.performResume -> onResume
        -> WindowManager wm = a.getWindowManager()
        -> wm.addView(decor, l)      // l.type = TYPE_BASE_APPLICATION
             LocalWindowManager.addView      (补 token：子窗口补 decor.getWindowToken，其余补 mAppToken)
               -> WindowManagerImpl.addView  (全局单例，内部维护 mViews/mRoots/mParams 三个数组)
                    -> new ViewRootImpl(context, display)
                    -> root.setView(view, wparams, panelParentView)
                         -> requestLayout()            // 触发 measure/layout/draw
                         -> sWindowSession.addToDisplay(mWindow, ...)   // Binder -> WMS.addWindow
```

### 11.3 窗口添加流程的关键代码

```java
// ====== ActivityThread.handleResumeActivity：把 DecorView 挂到 WMS ======
if (r.window == null && !a.mFinished && willBeVisible) {
    r.window = r.activity.getWindow();
    View decor = r.window.getDecorView();
    decor.setVisibility(View.INVISIBLE);          // 先隐藏，加完窗口才可见
    ViewManager wm = a.getWindowManager();
    WindowManager.LayoutParams l = r.window.getAttributes();
    a.mDecor = decor;
    l.type = WindowManager.LayoutParams.TYPE_BASE_APPLICATION;
    if (!a.mWindowAdded) {
        a.mWindowAdded = true;
        wm.addView(decor, l);                     // 真正的"窗口添加"
    } else {
        a.onWindowAttributesChanged(l);
    }
}

// ====== LocalWindowManager：补 token 的壳 ======
public final void addView(View view, ViewGroup.LayoutParams params) {
    WindowManager.LayoutParams wp = (WindowManager.LayoutParams) params;
    if (wp.type >= WindowManager.LayoutParams.FIRST_SUB_WINDOW &&
        wp.type <= WindowManager.LayoutParams.LAST_SUB_WINDOW) {
        if (wp.token == null) {                    // 子窗口：token 必须是父窗口的 W
            View decor = peekDecorView();
            if (decor != null) { wp.token = decor.getWindowToken(); }
        }
    } else {
        if (wp.token == null) {
            wp.token = mContainer == null ? mAppToken : mContainer.mAppToken;
        }
    }
    mWindowManager.addView(view, wp);              // -> WindowManagerImpl
}

// ====== ViewRootImpl.setView：把 View 树和窗口绑定 ======
public void setView(View view, WindowManager.LayoutParams attrs, View panelParentView) {
    mView = view;
    mWindowAttributes.copyFrom(attrs);
    if (panelParentView != null) {
        mAttachInfo.mPanelParentWindowToken = panelParentView.getApplicationWindowToken();
    }
    mAdded = true;
    requestLayout();                                    // 第一次绘制，早于 addToDisplay
    mInputChannel = new InputChannel();
    try {
        res = mWindowSession.addToDisplay(mWindow, mSeq, mWindowAttributes,
                getHostVisibility(), mDisplay.getDisplayId(), mTmpFrame,
                mAttachInfo.mContentInsets, mAttachInfo.mStableInsets,
                mAttachInfo.mOutsets, mAttachInfo.mDisplayCutout, mInputChannel,
                mTempInsets);
    } catch (RemoteException e) {
        mAdded = false; mView = null; mAttachInfo.mRootView = null; mInputChannel = null;
        unscheduleTraversals();
        throw new RuntimeException("Adding window failed", e);
    }
    setFrame(mTmpFrame);
}
```

### 11.4 Dialog / PopupWindow / Toast 的差别

| 组件 | 窗口类型 | 是否子窗口 | token | Context 要求 |
| --- | --- | --- | --- | --- |
| Activity 主窗口 | `TYPE_BASE_APPLICATION` | 否 | `mAppToken` | 任意 |
| Dialog | `TYPE_APPLICATION` | 默认否，子类可改 | 构造时 `null`，靠 WMS 查找 `AppWindowToken` | **必须 Activity** |
| PopupWindow | `TYPE_APPLICATION_PANEL`（1000 段） | **是** | anchor 的 `getWindowToken()` | 必须 Activity（要拿 window token） |
| Toast | `TYPE_TOAST` (2000+ 段，系统窗口) | 否 | `null` | **任意 Context** |

```java
// Dialog：WMS 里没有对应 Activity 的 AppWindowToken 就 add 失败 -> BadTokenException
public void show() {
    if (!mCreated) { dispatchOnCreate(null); }
    onStart();
    mDecor = mWindow.getDecorView();
    WindowManager.LayoutParams l = mWindow.getAttributes();
    try {
        mWindowManager.addView(mDecor, l);
        mShowing = true;
        sendShowMessage();
    } finally { }
}
// 所以：Dialog 用 Application Context 会崩 —— "Unable to add window -- token null is not valid"

// PopupWindow：子窗口，token = anchor.getWindowToken()
private WindowManager.LayoutParams createPopupLayoutParams(IBinder token) {
    final WindowManager.LayoutParams p = new WindowManager.LayoutParams();
    p.type = mWindowLayoutType;      // = 1000, FIRST_SUB_WINDOW
    p.token = token;                 // anchor.getWindowToken()
    return p;
}
```

### 11.5 为什么 Dialog 不能用 Application Context

`Dialog` 的 `mWindowManager` 取自 `context.getSystemService(WINDOW_SERVICE)`，但它最终调用的是 `LocalWindowManager.addView`。Dialog 自己 `setWindowManager(mWindowManager, null, null)` 时传的 **appToken 是 null**，走到 WMS 的 `addWindow` 时，`WindowState` 需要从 token 找到对应的 `AppWindowToken`（每个启动的 Activity 在 WMS 侧有一个 `AppWindowToken`）。找不到就返回 `WindowManagerGlobal.ADD_BAD_APP_TOKEN`，`ViewRootImpl.setView` 收到后抛出 `WindowManager$BadTokenException`，即 "Unable to add window -- token null is not valid; is your activity running?"。

---

## 十二、Surface 与 SurfaceFlinger 的跨进程传递

### 12.1 三个关键认知

```
Q1: Surface 是一块 buffer 吗？      A: 不是。Surface 是 Parcelable 的"壳"。
                                    里面真正干活的是 GraphicBufferProducer (GBP)，
                                    Surface 跨进程传的是 GBP 的引用，几 KB 的任务。
Q2: 那 buffer 从哪来？              A: 由 BufferQueue 供给。GBP 是 producer，
                                    SurfaceFlinger 的 consumer 是另一头。
Q3: 那 Surface 怎么跨进程？         A: relayout 时 WMS 在 system_server 里
                                    构造 SurfaceControl（内含 GBP），
                                    再把 SurfaceControl 里的内容拷到 App 的 Surface。
```

```
  App 进程                     system_server                     surfaceflinger 进程
  -------------------------    -------------------------         ----------------------
  ViewRootImpl
    mSurface (Surface)
      |
      | relayoutWindow()
      v
  mWindowSession.relayout(..., mSurfaceControl /* out 参数 */)
      | Binder (IWindowSession)
      v
  Session.relayout -> WMS.relayoutWindow
      |
      v
  WMS.createSurfaceControl(outSurfaceControl,...)
      -> WindowSurfaceController.createSurfaceLocked(...)
         -> new SurfaceControl.Builder(win.makeSurface())
              .setParent(win.getSurfaceControl()).setName().setBufferSize(w,h)
              .build()
         -> nativeCreate(session, name, w, h, format, flags, parentNativeObject, metaParcel)
              -> SurfaceComposerClient::createSurfaceChecked()
                   -> sf->createConnection() -> new Client(this)
                        (每个 App 一个 Client，每个 Client 可管多个 Layer)
      |
      v  surfaceController.getSurfaceControl(outSurfaceControl)
  mSurface.copyFrom(mSurfaceControl)      // out 参数回传
      |
      v
  lockCanvas -> Surface::lock -> mGraphicBufferProducer->dequeueBuffer(&buf,&fence)
             -> backBuffer->lockAsync(GRALLOC_USAGE_SW_READ_OFTEN|... , bounds, &vaddr)
             -> SkBitmap.setPixels(outBuffer.bits) -> nativeCanvas->setBitmap(bitmap)
  mView.draw(canvas)                       // 业务绘制
  unlockCanvasAndPost -> Surface::unlockAndPost
             -> mLockedBuffer->unlockAsync(&fd)
             -> queueBuffer(mLockedBuffer.get(), fd)   // 提交给 BufferQueue
             -> mPostedBuffer = mLockedBuffer; mLockedBuffer = nullptr
```

### 12.2 Surface 类的 parcel 化（为什么能跨进程）

```java
// frameworks/base/core/java/android/view/Surface.java
public class Surface implements Parcelable {
    @Override
    public void writeToParcel(Parcel dest, int flags) {
        synchronized (mLock) {
            dest.writeString(mName);                      // 名字字符串
            dest.writeInt(mIsSingleBuffered ? 1 : 0);     // 是否单缓冲
            nativeWriteToParcel(mNativeObject, dest);     // 关键：把 native Surface 的 GBP 写进去
        }
        if ((flags & Parcelable.PARCELABLE_WRITE_RETURN_VALUE) != 0) { release(); }
    }

    public void readFromParcel(Parcel source) {
        synchronized (mLock) {
            mName = source.readString();
            mIsSingleBuffered = source.readInt() != 0;
            setNativeObjectLocked(nativeReadFromParcel(mNativeObject, source));
        }
    }
}
```

### 12.3 类职责表

| 类 | 层 | 职责 |
| --- | --- | --- |
| `Surface` | Java | 应用侧对图形缓冲的句柄（Parcelable），内含 `mNativeObject` |
| `SurfaceControl` | Java + Native | 系统侧（system_server）创建/管理一个显示层的句柄，内含 GBP |
| `SurfaceSession` | Java | 一个进程到 SurfaceFlinger 的连接载体，`new SurfaceSession()` → `nativeCreate()` → `new SurfaceComposerClient()` |
| `SurfaceComposerClient` | C++ | App → SurfaceFlinger 的 Binder 客户端，`getComposerService()` 拿 `ISurfaceComposer`，`createConnection()` 拿 `ISurfaceComposerClient` |
| `Client` (SF) | C++ | 每个 App 一个，管理它名下的所有 Layer |
| `IGraphicBufferProducer` (GBP) | Binder 接口 | 申请/提交 buffer 的接口（`dequeueBuffer`/`queueBuffer`/`requestBuffer`） |
| `BufferQueue` | C++ | producer/consumer 之间的环形 buffer 池 |

### 12.4 Buffer 的四个动作（BufferQueue 协议）

```
producer 侧 (App):   dequeueBuffer()  ---- 申请一块空闲 buffer
                     [App 用 CPU/GPU 往这块内存里画]
                     queueBuffer()     ---- 把画完的 buffer 还给队列，附带 fence
consumer 侧 (SF):    acquireBuffer()   ---- 从队列取一块来合成/送 HWComposer
                     releaseBuffer()   ---- 用完了还回去
```
buffer 分 **backBuffer（后台绘制用）** 和 **frontBuffer（用于显示）** 两种角色，`Surface::lock` 拿到的是 backBuffer，`unlockAndPost` 之后才升级为前台。

### 12.5 结论三连

1. `Surface` 不是 buffer，是 GBP 的壳；跨进程传的就是 `GraphicBufferProducer`（一个 Binder 对象），所以**非常快，不带任何像素数据**。
2. Activity 的 Surface 是**系统先创建** `SurfaceControl`，再通过 `relayout` 的 **out 参数**回传给 App 的 `mSurface` 的。
3. 绘制的 buffer 通过 GBP 向 BufferQueue 申请（`dequeueBuffer`），画完通过 GBP 交回（`queueBuffer`），**GBP 是 Surface 的灵魂**。

### 12.6 SurfaceFlinger 的 Transaction：双状态 + 批量提交

App 调 `SurfaceControl.setPosition/setLayer/setAlpha/show/hide` **并不立即生效**，而是把属性记在对应 Layer 的 `currentState` 里；等下一次 VSync 到来，SF 线程在 `handleTransaction()` 里统一把 `currentState` 提交到 `drawingState`，再 `handlePageFlip` + `handleRepaint` + `postFramebuffer`。

```
App 线程： setPosition(x,y)  → 写 layer.currentState
          setLayer(z)       → 写 layer.currentState   （都还没上屏）
VSync 到： SF.handleTransaction()  currentState → drawingState  （一帧内的多次修改合并成一次提交）
          SF.handlePageFlip()  取最新 buffer
          SF.handleRepaint()   合成
          SF.postFramebuffer() 送显示
```

为什么要这么设计：把一帧内对同一个 Layer 的多次属性修改**合并成一次提交**，保证所有 Layer 的变化在同一帧生效，避免逐次改属性导致画面撕裂与中间态闪烁。这和 UI 渲染里"主线程录 DisplayList、RenderThread 一次性上屏"是同一种思想——**命令记录 + 批量提交**。

### 12.7 延伸：高频数据为什么不走 Binder（audio_track_cblk_t 样板）

Surface 用共享内存传 GraphicBuffer、Binder 只传 GBP 句柄，这套"**控制走 Binder、数据走共享内存**"的模式在音频上是另一个经典样板。`AudioTrack.write()` 不经过 Binder 搬音频数据：`AudioFlinger` 创建 Track 时分配一块 ashmem，头部放一个无锁环形控制块 `audio_track_cblk_t`（`user` 是生产者写指针、`server` 是消费者读指针）；`AudioTrack`（生产者）直接往共享内存写 PCM，`MixerThread`（消费者）从里读。整条播放链路上 Binder 只传了"创建 Track"和"拿共享内存句柄"两个控制命令，音频字节一次都没走过 Binder。记住这条原则：**Binder 缓冲区只有约 1MB 且是全进程共享的，凡是高频、大块的数据流（音频、视频帧、图形 buffer），都不该堆在 Binder 上。**

---

## 十三、vsync 与 Choreographer 时序

### 13.1 信号是怎么产生和分发的

```
  [HWComposer]  ---- 硬件产生 Vsync 信号 (真实硬件，通常 60Hz)
        |
        | (若硬件没加载成功 -> 退化为软件)
        v
  [VSyncThread] ---- 软件模拟生成 Vsync (HWComposer::VSyncThread)
        |
        v
  [DispSyncThread] ---- 分发 Vsync，故意"错峰"成两路
        |                        (防止 App 绘制 与 SF 合成抢同一时刻的 CPU)
        +-------------------------+-------------------------+
        | 偏移 0                                            | 偏移 ~6.5ms
        v                                                   v
  [app-EventThread]  <------------------------------>  [sf-EventThread]
        |                                                   |
        v                                                   v
  给 App 的 Choreographer                            给 SurfaceFlinger 合成
        |                                                   |
        v                                                   v
  framePending -> mFrameCallback                    Layer 合成 -> HWComposer 送屏
        |
        v
  Choreographer.getFrameCallback() -> postCallback(doFrame)
        -> FrameDisplayEventReceiver.onVsync -> MessageQueue (异步消息, 同步屏障放行)
        -> doFrame() : mTransactionCallback / mInputCallback / mTraversalCallback
        -> ViewRootImpl.performTraversals()  (measure/layout/draw)
        -> draw() -> Surface.lockCanvas -> View.draw -> unlockCanvasAndPost
```

### 13.2 Choreographer 的关键时序（一帧 16.67ms 内发生了什么）

```
 t=0     vsync(app) 到达
 t=0~2ms   Input 先处理（mInputCallback 排在 traversals 之前）
 t=2~15ms  Traversal: performTraversals -> relayoutWindow (WMS) -> draw (GBP dequeue/queue)
 t=16.6    vsync(sf) 到达 -> SF 合成 -> 屏幕在下一个 vsync 刷新

 若 t=2~15ms 超了 16.6ms，就会错过这次 sf-vsync：
   这一帧的数据要等到下一个 vsync 才显示 => "掉帧"/Jank（不是丢帧，是延迟一帧）
```

| 概念 | 含义 |
| --- | --- |
| 刷新率 60Hz | 屏幕 **1 秒 60 次刷新**，但**不一定每次都有新画面** |
| Vsync 60Hz | 信号 16.67ms 一次 |
| 掉帧 / Jank | vsync 到达时 App 还没画完 → 这一帧被跳过，下一帧数据才上屏 |
| 双缓冲 / 三缓冲 | 双缓冲（front+back）容易 Jank；三缓冲多一块给 SF 用，能缓解 |
| `Choreographer.FrameCallback` | 在 doFrame 之前回调，用于"对齐 vsync 发起绘制" |
| 同步屏障 | `postFrameCallback` 发的消息被设为异步，能在 Looper 中插队，优先于普通消息 |

### 13.3 关于刷新的几个经典问题（Framework 面试原文）

| 问题 | 答案 |
| --- | --- |
| 丢帧一般是什么原因？ | 主线程有耗时操作，耽误了 View 的绘制 |
| 60 帧/秒，是不是每隔 16ms 调一次 `onDraw`？ | 错。16ms 是 **Vsync 信号的频率**，不是 `onDraw` 的频率。必须 App 先主动发起重绘、向 SF 请求 Vsync，下个 Vsync 来才真正绘制 |
| `onDraw` 完屏幕上立刻刷新吗？ | 不。要等下一个 Vsync 信号 |
| 界面没重绘时还 16ms 刷屏吗？ | 屏幕仍以 60Hz 刷新，但画面数据一直是旧的，看起来没变化 |
| 快到刷新时才 `onDraw` 会丢帧吗？ | 不会。代码发起的重绘不会立刻执行，都是等下次 Vsync，所以"什么时候发起"关系不大；**关系大的是这一帧的计算量** |

```java
// 正确对齐 vsync 发起动画/刷新
Choreographer.getInstance().postFrameCallback(new Choreographer.FrameCallback() {
    @Override public void doFrame(long frameTimeNanos) {
        view.invalidate();                      // 下一帧 vsync 才真正 draw
        Choreographer.getInstance().postFrameCallback(this);   // 持续对齐
    }
});
```

---

## 十四、Binder 进阶：多服务、认证、死亡重连、连接池

> 05 篇已经讲过 Binder 驱动、AIDL 生成代码、mmap 一次拷贝、线程池。这里补的是 **05 没有展开的四块**：一进程多服务、权限验证的两个落点、死亡通知的重连姿势、BinderPool 的价值与坑。

### 14.1 一个进程注册多个 Binder 服务

```
                        ServiceManager
        (handle=0，服务名 -> binder 实体 的映射表)
                            |
  +-------------------------+-------------------------+
  |                         |                         |
"media.camera"       "my.service.book"        "my.service.user"
  |                         |                         |
同一个 .so / 同一个进程                    同一个 Service 的多个 Binder 实体
  |                         |                         |
  +-- CameraService (BBinder)                        |
  +-- Camera2Client                                  |
                            |
                 BookManager.Stub  (onBind 返回它)
                 userService = new IUserService.Stub(){}
                     |
                     v
             Binder 实体 A  --- 服务名 "my.service.book"
             通过 queryLocalInterface(descriptor) 区分
```

```java
// 一个 Service 同时暴露两个 AIDL 接口：靠 descriptor 分流
public class DualService extends Service {
    private final IBinder bookBinder = new IBookManager.Stub() {
        @Override public List<Book> getBookList() throws RemoteException { return db.list(); }
        @Override public IBinder queryLocalInterface(String descriptor) {
            if (IBookManager.descriptor.equals(descriptor)) { return this; }   // 关键
            return super.queryLocalInterface(descriptor);
        }
    };
    private final IBinder userBinder = new IUserService.Stub() {
        @Override public User getUser(int id) throws RemoteException { return db.get(id); }
    };

    @Override public IBinder onBind(Intent intent) {
        String action = intent.getAction();
        if (IBookManager.class.getName().equals(action)) { return bookBinder; }
        return userBinder;
    }
}
```

### 14.2 权限验证的两个落点（高频）

| 落点 | 方法 | 拦截时机 | 适合做什么 |
| --- | --- | --- | --- |
| `Service.onBind` | `checkCallingOrSelfPermission` | 只绑一次 | 粗粒度：这个 App 能不能连上我 |
| `Binder.onTransact` | `checkCallingOrSelfPermission` + `getPackageManager().getPackagesForUid(getCallingUid())` | **每次 transact 都走** | 细粒度：每个方法都要鉴权/包名白名单 |
| SELinux | `ServiceManager` 里的 `svc_can_register` / `svc_can_find` | 注册 & 查询时 | 系统服务级隔离 |
| `Signature` permissions | 在Manifest 里 `<permission android:protectionLevel="signature"/>` | `PackageManager` 层 | 只认签名相同的 App |

```java
@Override
public boolean onTransact(int code, Parcel data, Parcel reply, int flags) throws RemoteException {
    int check = checkCallingOrSelfPermission("com.ztiany.androidipc.IBookManager");
    if (check == PackageManager.PERMISSION_DENIED) { return false; }   // 返回 false -> 客户端收到 RemoteException
    String[] packages = getPackageManager().getPackagesForUid(getCallingUid());
    if (packages != null && packages.length > 0 && !packages[0].startsWith("com.ztiany")) {
        return false;
    }
    return super.onTransact(code, data, reply, flags);
}
```

```java
// Binder 服务注册（native 服务 / Java 系统服务两套写法）
// ====== native C++：向 ServiceManager addService ======
int main(int, char**) {
    sp<IServiceManager> sm(defaultServiceManager());           // == new BpServiceManager(new BpBinder(0))
    sm->addService(String16("surfaceflinger"), flinger, false,
                   IServiceManager::DUMP_FLAG_PRIORITY_CRITICAL | IServiceManager::DUMP_FLAG_PROTO);
    // addService 内部：
    //   data.writeInterfaceToken(IServiceManager::getInterfaceDescriptor());
    //   data.writeString16(name); data.writeStrongBinder(service);
    //   remote()->transact(ADD_SERVICE_TRANSACTION, data, &reply);
}

// ====== Java：publishBinderService ======
void publishBinderService(String name, IBinder service) {
    ServiceManager.addService(name, service, false /* allowIsolated */);
}
```

### 14.3 死亡通知与重连（两种重连方式的区别）

```java
private final IBinder.DeathRecipient mDeathRecipient = new IBinder.DeathRecipient() {
    @Override public void binderDied() {
        Log.d(TAG, Thread.currentThread().getName());
        if (mIBookManager == null) { return; }
        mIBookManager.asBinder().unlinkToDeath(mDeathRecipient, 0);
        mIBookManager = null;
        bindService(null);          // 重连
    }
};

@Override public void onServiceConnected(ComponentName name, IBinder service) {
    if (service != null) {
        mIBookManager = IBookManager.Stub.asInterface(service);
        mIBookManager.registerListener(mListener);
        service.linkToDeath(mDeathRecipient, 0);      // 注册死亡监听
    }
}
```

| 方式 | API | 时机 | 优点 | 坑 |
| --- | --- | --- | --- | --- |
| **重连**（推荐） | `linkToDeath` → binderDied → 重新 `bindService` | 服务端进程死了之后 | 客户端主动、可控 | 要在 `binderDied` 里 `unlinkToDeath` 解绑旧的再置 null |
| **重新查询** | `ServiceManager.getService` / `Context.getSystemService` | 每次调用前检查 | 简单 | 有竞态；`getSystemService` 缓存了代理，缓存失效要 `ServiceManager.removeService` 或直接拿新句柄 |

### 14.4 RemoteCallbackList：跨进程回调列表的正确容器

```java
// 为什么不能用 ArrayList<IOnNewBookArrivedListener>？
//   Binder 跨进程传递会序列化/反序列化，服务端存的已经是"另一个对象"，remove 不掉；
//   而且客户端进程死了服务端还留着引用 -> 泄漏。
public class RemoteCallbackList<E extends IInterface> {
    /*package*/ ArrayMap<IBinder, Callback> mCallbacks = new ArrayMap<IBinder, Callback>();
    private Object[] mActiveBroadcast;
}

private final RemoteCallbackList<IOnNewBookArrivedListener> mListeners = new RemoteCallbackList<>();

// 遍历必须 beginBroadcast / finishBroadcast 配对
private void onNewBookAdd(Book book) throws RemoteException {
    final int N = mListeners.beginBroadcast();
    try {
        for (int i = 0; i < N; i++) {
            IOnNewBookArrivedListener listener = mListeners.getBroadcastItem(i);
            if (listener != null) { listener.onNewBookArrived(book); }
        }
    } finally {
        mListeners.finishBroadcast();
    }
}
// key 是 IBinder（跨进程同一个对象），客户端进程死了会自动移除
```

### 14.5 BinderPool：为什么需要它

```
 没有 BinderPool：10 个模块要 AIDL -> 需要 10 个 .aidl + 10 个 Service（重量级组件）
 有 BinderPool ：10 个模块各写各的 AIDL，只开 1 个 Service

        Client                    BinderPool Service           业务模块
          |  queryBinder(CODE_BOOK)  |                            |
          |------------------------->|                            |
          |                          | new BookManagerImpl()     |
          |<-------------------------|  返回它的 IBookManager     |
          |  bookMgr.getBookList()   |                            |
          |------------------------->|---> BookManagerImpl 实体  |
          |                          |    (Binder 对象，匿名 Binder)|
```

```java
// 服务端：一个 Service 提供 queryBinder，按 code 返回不同 Binder
public class PoolService extends Service {
    private final IBinder mBinderPool = new BinderPoolImpl();

    class BinderPoolImpl extends IBinderPool.Stub {
        @Override public IBinder queryBinder(int code) {
            switch (code) {
                case BinderPoolConstants.BOOK:     return new BookManagerImpl();
                case BinderPoolConstants.USER:     return new UserManagerImpl();
                default: return null;
            }
        }
    }
    @Override public IBinder onBind(Intent intent) { return mBinderPool; }
}
```

| 对比 | 多 Service | BinderPool |
| --- | --- | --- |
| 进程占用 | 每个 Service 都要 `onBind`，进程只算一个 | 一个 |
| 线程 | 各自 `IBinder` 线程池 | 共享同一个 Binder 线程池（默认 16） |
| 可维护性 | 一个接口改了要动多处 | 模块化清晰 |
| 风险 | Service 存活成本低 | **所有服务共用一个 Binder 线程，某个服务阻塞会拖垮其它服务**；要做超时/线程隔离 |

---

## 十五、ServiceManager：启动与 addService/getService 的实现细节

### 15.1 rc 文件与"critical"语义

```
servicemanager.rc:
service servicemanager /system/bin/servicemanager
    class core animation
    user system
    group system readproc
    critical                  <- 关键服务，它退出了系统就要重启
    onrestart restart healthd
    onrestart restart zygote
    onrestart restart audioserver
    onrestart restart media
    onrestart restart surfaceflinger
    onrestart restart inputflinger
    onrestart restart drm
    onrestart restart cameraserver
    onrestart restart keystore
    ...
```

`critical` + 一串 `onrestart` 的意思是：**servicemanager 死了，init 会立刻重启它，同时把上面这一串关键服务全部重启**。所以它必须是第一个起来的 native 服务。

纯文本视角下的启动顺序与"死亡传染"关系：

```
  init (rc 解析)
     |
     | service servicemanager  (critical)
     v
  +-------------------------------------------------------------+
  |              servicemanager (handle 0, svclist)             |
  |   binder_open -> BINDER_SET_CONTEXT_MGR -> binder_loop       |
  +-------------------------------------------------------------+
     ^  | addService / getService / checkService                 |
     |  v                                                       v
  system_server   |  surfaceflinger  |  media  |  audio  |  ...
  (Java, 几百个   |   (native, 显示) | (native)| (native)|
   Binder 服务)   |                  |         |         |
     |            +------------------+---------+---------+
     |                       ^          |
     +--- onrestart 连坐 ----+          | 服务进程死亡
     |                                  v
  init 重启 servicemanager  +---> binder_link_to_death(svcinfo_death)
                                  -> 从 svclist 摘除该服务，getService 返回 null

  结论：kill servicemanager = 整个系统软重启（它一挂，它上面的
        所有关键 native 服务全被 init 拉起来）
```

| 进程 / 服务 | 类型 | 与 servicemanager 的关系 | 死亡后果 |
| --- | --- | --- | --- |
| `servicemanager` | native，C++ | Binder 的 context manager，handle 恒为 0 | `critical`，init 立即重启，并连带重启下表中所有进程 |
| `surfaceflinger` | native | 显示合成器，向 SM 注册 `surfaceflinger` | SM 挂掉时一起重启 |
| `media` / `audioserver` | native | 音视频，注册 `media.camera` / `media.audio_flinger` 等 | 同上 |
| `zygote` | native | 注册 `zygote` 服务，Java 进程的出生入口 | 同上（SM 挂了 zygote 也被拉起） |
| `inputflinger` | native | 输入事件分发 | 同上 |
| `system_server` | Java | 几百个 Binder 服务（activity / window / package / power ...）的注册者 | 由 init 的 `onrestart restart system_server` 重启，**不依赖 SM 的 critical 链** |
| 普通 App 进程 | Java | 通过 `defaultServiceManager()` 拿代理 | 进程独立，SM 挂了它会卡在 `sleep(1)` 重试 |

### 15.2 main() 的三步

```c++
// frameworks/native/cmds/servicemanager/service_manager.cpp
int main(int argc, char** argv) {
    struct binder_state *bs;
    // 1) 打开 binder 驱动 + mmap 128KB（默认 128*1024）
    bs = binder_open(driver, 128 * 1024);
    // 2) 把自己注册为 Binder 的 context manager（ioctl BINDER_SET_CONTEXT_MGR）
    if (binder_become_context_manager(bs)) {
        ALOGE("cannot become context manager (%s)\n", strerror(errno));
        return -1;
    }
    // 3) 进入循环，处理 client 请求
    binder_loop(bs, svcmgr_handler);
    return 0;
}

int binder_become_context_manager(struct binder_state *bs) {
    return ioctl(bs->fd, BINDER_SET_CONTEXT_MGR, 0);
}
```

```c++
// binder_open：open + BINDER_VERSION 校验 + mmap
struct binder_state *binder_open(const char* driver, size_t mapsize) {
    struct binder_state *bs = malloc(sizeof(*bs));
    bs->fd = open(driver, O_RDWR | O_CLOEXEC);
    struct binder_version vers;
    if ((ioctl(bs->fd, BINDER_VERSION, &vers) == -1) ||
        (vers.protocol_version != BINDER_CURRENT_PROTOCOL_VERSION)) { goto fail_open; }
    bs->mapsize = mapsize;
    bs->mapped = mmap(NULL, mapsize, PROT_READ, MAP_PRIVATE, bs->fd, 0);   // 只映射！读写仍靠 ioctl
    return bs;
}
```

### 15.3 binder_loop：先把自己注册成 Binder 线程

```c++
void binder_loop(struct binder_state *bs, binder_handler func) {
    int res;
    struct binder_write_read bwr;
    uint32_t readbuf[32];
    readbuf[0] = BC_ENTER_LOOPER;                     // 把自己注册为 Binder 线程
    binder_write(bs, readbuf, sizeof(uint32_t));
    for (;;) {
        bwr.read_size = sizeof(readbuf);
        bwr.read_consumed = 0;
        bwr.read_buffer = (uintptr_t) readbuf;
        res = ioctl(bs->fd, BINDER_WRITE_READ, &bwr); // 有请求就返回，没有就阻塞在驱动里
        res = binder_parse(bs, 0, (uintptr_t) readbuf, bwr.read_consumed, func);
    }
}
// binder_write: read_size=0 时，这个 ioctl 就是"写"

// binder_parse 收到 BR_TRANSACTION 时调用 func(bs, txn, &msg, &reply)，
// 返回后再 binder_send_reply(bs, &reply, txn->data.ptr.buffer, res)
```

### 15.4 addService 的服务端处理

```c++
int svcmgr_handler(struct binder_state *bs, struct binder_transaction_data_secctx *txn_secctx,
                   struct binder_io *msg, struct binder_io *reply) {
    switch (txn->code) {
        case SVC_MGR_ADD_SERVICE:
            do_add_service(bs, s, len, handle, txn->sender_euid, allow_isolated,
                           dumpsys_priority, txn->sender_pid, txn_secctx->secctx);
            break;
        case SVC_MGR_GET_SERVICE:
        case SVC_MGR_CHECK_SERVICE:
            handle = do_find_service(s, len, txn->sender_euid, txn->sender_pid, secctx);
            if (!handle) { break; }
            bio_put_ref(reply, handle);       // 写入 flat_binder_object { type=BINDER_TYPE_HANDLE, handle }
            return 0;
    }
}

int do_add_service(...) {
    if (!handle || (len == 0) || (len > 127)) { return -1; }        // 服务名 <= 127 字符
    if (!svc_can_register(s, len, spid, sid, uid)) { return -1; }   // SELinux 检查
    struct svcinfo *si = find_svc(s, len);
    if (si) {
        if (si->handle) { svcinfo_death(bs, si); }                  // 重复注册 -> 干掉旧的
        si->handle = handle;                                        // 更新 handle（覆盖）
    } else {
        si = malloc(sizeof(*si) + (len + 1) * sizeof(uint16_t));    // 链表头插
        si->handle = handle; si->len = len; si->name[len] = '\0';
        si->death.func = svcinfo_death; si->death.ptr = si;
        si->allow_isolated = allow_isolated; si->dumpsys_priority = dumpsys_priority;
        si->next = svclist; svclist = si;
    }
    binder_acquire(bs, handle);                                     // 加引用
    binder_link_to_death(bs, handle, &si->death);                   // 死亡通知：服务死了自动摘除
    return 0;
}
```

### 15.5 客户端拿 ServiceManager 代理

```c++
sp<IServiceManager> defaultServiceManager() {
    if (gDefaultServiceManager != nullptr) { return gDefaultServiceManager; }
    {
        AutoMutex _l(gDefaultServiceManagerLock);
        while (gDefaultServiceManager == nullptr) {
            gDefaultServiceManager = interface_cast<IServiceManager>(
                ProcessState::self()->getContextObject(nullptr));   // handle = 0
            if (gDefaultServiceManager == nullptr) { sleep(1); }    // 启动竞态：等它起来
        }
    }
    return gDefaultServiceManager;
}

sp<IBinder> ProcessState::getContextObject(const sp<IBinder>&) {
    return getStrongProxyForHandle(0);      // 0 就是 servicemanager 的 handle
}
// interface_cast 展开：obj->queryLocalInterface(descriptor) 为 null -> new BpServiceManager(obj)
// 等价于：new BpServiceManager(new BpBinder(0))
```

### 15.6 addService / getService / checkService 三件套对比

| 维度 | `ADD_SERVICE` | `GET_SERVICE` | `CHECK_SERVICE` |
| --- | --- | --- | --- |
| 客户端调用 | `ServiceManager.addService(name, binder)` | `ServiceManager.getService(name)` | `ServiceManager.checkService(name)` |
| 服务端函数 | `do_add_service` | `do_find_service` | `do_find_service` |
| 成功回包 | `bio_put_uint32(reply, 0)`（`svcmgr_handler` 返回 0 时） | `bio_put_ref(reply, handle)`，写 `flat_binder_object{type=BINDER_TYPE_HANDLE}` | 同上，返回 handle |
| 失败行为 | 返回 -1，不写 reply，客户端 transact 抛 `RemoteException` / 拿到 0 | 不写 reply（`if (!handle) break;`） | 同上 |
| 关键前置 | 名字 ≤127 字符、`svc_can_register`（SELinux / isolated 检查） | 遍历 `svclist` 单向链表比较字符串 | 同 GET |
| 副作用 | `binder_acquire` 加引用 + `binder_link_to_death` 挂死亡回调；同名重复注册会 `svcinfo_death` 干掉旧的再覆盖 | 无 | 无 |
| 典型坑 | `IllegalArgumentException` / 服务被覆盖导致"我加的怎么没了" | 服务还没注册 → 返回 null，App 要自己重试 | 与 GET 几乎一样，历史遗留 |

三个命令都会走同一个 `binder_loop → binder_parse → svcmgr_handler` 入口，区别只在 `txn->code`。

### 15.7 五个易错点

1. **handle 恒为 0**：`ProcessState::getContextObject` 传的 handle 是 0，`BpBinder(0)` 就是 ServiceManager，所以不需要查表也知道它死不了（它也确实不会因为找不到而 `DEAD_OBJECT`）。
2. **`sleep(1)` 循环**：系统服务和 servicemanager 是"同时启动"的，没有先后顺序保证，所以 `defaultServiceManager` 会重试。
3. **服务链表是 `svclist` 单向链表**（不是哈希表），查找是 O(n)，服务数量几十个可接受；进程死亡靠 `svcinfo_death` 回调摘除。
4. **`allow_isolated`**：isolated 进程（`AID_ISOLATED_START ~ AID_ISOLATED_END`）默认查不到不允许 isolated 访问的服务。
5. **`onrestart` 列表** 决定了一旦 SM 挂了会连带重启哪些进程，这也是"为什么不能随便 kill servicemanager"的原因。

---

## 十六、ContentProvider：发布与查询链路

### 16.1 完整链路图

```
  Provider 进程                                    system_server                         Client 进程
  ----------------                                --------------                        -----------
  Manifest 声明 provider
        |
  ActivityThread.handleBindApplication
        -> installContentProviders(app, providers)
             -> localProvider = packageInfo.getAppFactory().instantiateProvider(cl, info.name)
             -> localProvider.attachInfo(c, info)     <-- 这里才调 onCreate()
             -> publishContentProviders(...) ---> AMS.publishContentProviders
                                                        |
                  ContentProviderHolder  <--------------+
                        |
  Client: ContentResolver.insert(url, values)
        -> acquireProvider(url)
             -> acquireExistingProvider (mProviderMap, key=(auth,userId))
             -> AMS.getContentProvider(getApplicationThread(), pkg, auth, userId, stable)
             -> installProvider(c, holder, info, ...)
                  -> createPackageContext(ai.packageName, CONTEXT_INCLUDE_CODE)
                  -> instantiateProvider -> getIContentProvider()   (Binder 代理)
        -> provider.insert(mPackageName, url, values)
```

### 16.2 两种运行模式：`canRunHere`

```java
// frameworks/base/services/core/java/com/android/server/am/ContentProviderRecord.java
public boolean canRunHere(ProcessRecord app) {
    return (info.multiprocess || info.processName.equals(app.processName))
            && uid == app.info.uid;
}
```

| 模式 | 条件 | 表现 | 例子 |
| --- | --- | --- | --- |
| 远端模式 | 默认（多进程 or 进程名不同） | Provider 在自己的进程，客户端拿到 `IContentProvider` Binder 代理，**跨进程** | 独立的 `:remote` Provider |
| 同进程模式 | `android:multiprocess="true"` 或进程名相同 | `holder.provider = null` 直接返回，客户端**在自己进程 create 一个 Provider 实例** | 主进程内的 Provider |

```java
// 关键：同进程模式下不返回 Binder 代理，客户端自己初始化
if (r != null && cpr.canRunHere(r)) {
    ContentProviderHolder holder = cpr.newHolder(null);
    holder.provider = null;          // 空 -> 客户端自己 new
    return holder;
}
```

### 16.3 installProvider 源码

```java
private ContentProviderHolder installProvider(Context context, ContentProviderHolder holder,
        ProviderInfo info, boolean noisy, boolean noReleaseNeeded, boolean stable) {
    ContentProvider localProvider = null;
    IContentProvider provider;
    if (holder == null || holder.provider == null) {
        Context c = context.createPackageContext(ai.packageName, Context.CONTEXT_INCLUDE_CODE);
        final java.lang.ClassLoader cl = c.getClassLoader();
        localProvider = packageInfo.getAppFactory().instantiateProvider(cl, info.name);
        provider = localProvider.getIContentProvider();
        localProvider.attachInfo(c, info);            // <== onCreate() 在这里被调用
    } else {
        provider = holder.provider;                    // 远端模式：直接用 AMS 返回的代理
    }
    ContentProviderHolder retHolder;
    synchronized (mProviderMap) {
        IBinder jBinder = provider.asBinder();
        if (localProvider != null) {
            ComponentName cname = new ComponentName(info.packageName, info.name);
            ProviderClientRecord pr = mLocalProvidersByName.get(cname);
            if (pr != null) {
                provider = pr.mProvider;              // 竞态：别人已经装过，直接复用
            } else {
                holder = new ContentProviderHolder(info);
                holder.provider = provider;
                holder.noReleaseNeeded = true;
                pr = installProviderAuthoritiesLocked(provider, localProvider, holder);
                mLocalProviders.put(jBinder, pr);
                mLocalProvidersByName.put(cname, pr);
            }
            retHolder = pr.mHolder;
        } else {
            ProviderRefCount prc = mProviderRefCountMap.get(jBinder);
            if (prc != null) {
                if (!noReleaseNeeded) { incProviderRefLocked(prc, stable); }
            } else {
                ProviderClientRecord client = installProviderAuthoritiesLocked(provider, localProvider, holder);
                if (noReleaseNeeded) { prc = new ProviderRefCount(holder, client, 1000, 1000); }
                else { prc = stable ? new ProviderRefCount(holder, client, 1, 0)
                                   : new ProviderRefCount(holder, client, 0, 1); }
                mProviderRefCountMap.put(jBinder, prc);
            }
            retHolder = prc.holder;
        }
    }
    return retHolder;
}
```

### 16.4 ContentProvider 的坑

1. **`onCreate` 在主线程跑，但 `query/insert/update/delete` 默认也在主线程！** 必须在 `ContentProvider` 里自己开线程或用 `CursorLoader`/`Executor`，否则 ANR。
2. **Provider 启动时机**：`handleBindApplication` 阶段就 `installContentProviders`，**早于 Application.onCreate 之后、Activity 创建之前**。所以在 `Application.onCreate` 里 `query` 自己的 Provider 能成功（Provider 已装好），但要注意 `attachInfo` 里的 Context 可能还没完全就绪。
3. **多进程 Provider 会有多个实例**（每个进程一份静态变量），跨进程共享数据要落到真正的存储（SQLite/文件），不能靠 static。
4. **`openFile` / `openInputStream` 的 URI 授权**要和 FileProvider 一样处理：`grantFileUriPermission` 或直接 `FLAG_GRANT_READ_URI_PERMISSION`。
5. **引用计数**：`mProviderRefCountMap` 用 `ProviderRefCount(stable, unstable)` 计数，Client 全部断开后 Provider 才被 AMS 卸载。

---

## 十七、Messenger：AIDL 的轻量替身

### 17.1 双向通信的最小模型

```
  Client                                          Server
  ---------------------------                     ---------------------------
  new Messenger(handler)  ---- 构造 ---->         new Messenger(handler)
        |                                                |
        |  obj.replyTo = clientMessenger                 |  msg.replyTo 就是 client 的 Binder
        |  serviceMessenger.send(msg)  ---- Binder ----> |
        |                                                |  MessengerHandler.handleMessage
        |                                                |    -> initClientMessenger(msg.replyTo)
        |<--------- mClientMessenger.send(msg) --------- |
  client 的 handler.handleMessage
```

```java
// Server
public class MessengerService extends Service {
    private final Messenger mMessenger = new Messenger(new MessengerHandler(this));
    private Messenger mClientMessenger;

    static class MessengerHandler extends Handler {
        WeakReference<MessengerService> mServiceWeakReference;
        MessengerHandler(MessengerService s) { mServiceWeakReference = new WeakReference<>(s); }
        @Override public void handleMessage(Message msg) {
            switch (msg.what) {
                case 12312:                                   // 客户端注册的"反向通道"
                    MessengerService s = mServiceWeakReference.get();
                    if (s != null) { s.initClientMessenger(msg.replyTo); }
                    break;
            }
        }
    }
    @Override public IBinder onBind(Intent intent) { return mMessenger.getBinder(); }
}
```

```java
// Client
private final Messenger mClientMessenger = new Messenger(new MessengerClientHandler());
@Override public void onServiceConnected(ComponentName name, IBinder service) {
    mServiceMessenger = new Messenger(service);
    Message obtain = Message.obtain();
    obtain.what = 12312;
    obtain.setData(bundleWith("key", "this is client"));
    obtain.replyTo = mClientMessenger;                 // 关键：把"回程通道"交给服务端
    try { mServiceMessenger.send(obtain); } catch (RemoteException e) { e.printStackTrace(); }
}
static class MessengerClientHandler extends Handler {
    @Override public void handleMessage(Message msg) { /* 服务端回的消息 */ }
}
```

### 17.2 Messenger vs AIDL vs Handler

| 维度 | Messenger | AIDL | Handler（同进程） |
| --- | --- | --- | --- |
| 底层 | AIDL 生成 `IMessenger` | Binder | 无 IPC |
| 通信方向 | **双向**（`replyTo` 反通道） | 双向 | 双向 |
| 数据类型 | `Message`（what/arg1/arg2/obj/data Bundle/replyTo） | 任意 AIDL 类型 | 任意 |
| 并发 | **全部串行**，排队进 `Handler` 的队列 | 并发，走 Binder 线程池 | 串行 |
| 跨线程 | 是（非线程安全，靠 Handler 队列） | 是 | 否 |
| 复杂度 | 低 | 高 | 最低 |
| 适合 | 简单消息、日志上报、Service 回调 | 复杂 RPC、批量接口 | 进程内 |
| 坑 | `Message.obj` 必须是系统 `Parcelable`；`obj` 用 `Bundle` 装；`Message` 复用（`obtain`） | — | — |

### 17.3 Messenger 的三个坑

1. **`Message.obj` 只能是 Android 系统定义的 `Parcelable`**：自定义对象必须塞进 `Bundle`（`bundle.putParcelable`），否则 `BadParcelableException`。
2. **`replyTo` 必须在发送时带上，且只能有一个**：`Message.replyTo` 只能赋值一次（第二次抛异常），所以只能做"点对点"回调，不能做广播式多客户端。
3. **服务端回调用主线程 Handler 时主线程卡了就不回调**：`Messenger` 的回调是走对端 `Handler` 的 `MessageQueue`，若主线程阻塞则消息堆积。

---

## 十八、Loader：配置变更不丢数据的异步框架

### 18.1 为什么有了 AsyncTask 还要 Loader

`AsyncTask` 的致命伤：Activity/Fragment 因**屏幕旋转**等原因被销毁重建时，`AsyncTask` 持有的是旧 Activity，要么任务丢失要么数据丢失要重新跑一遍。
`Loader`（Android 3.0 引入）由**系统持有生命周期**，只有在宿主 Activity/Fragment **永久销毁**时才被清除，配置变更（旋转）时 **Loader 与其持有的 data 都保留**。

```
  Activity/Fragment 生命周期                    Loader 的生命周期
  -----------------------------                --------------------------
  onCreate        -> initLoader(1, null, cb)
                     -> LoaderManagerImpl.getLoader(1)  (mLoaders: SparseArray<LoaderInfo>)
                         命中 -> 直接把 mData 回调 onLoadFinished
                         未命中 -> LoaderInfo.start() -> Loader.startLoading()
                                     -> AsyncTaskLoader.onStartLoading()
                                        -> mCursor != null ? deliverResult(mCursor)
                                        -> takeContentChanged() || mCursor == null -> forceLoad()
                                     -> onForceLoad() -> new LoadTask() -> 线程池执行
                                        -> onLoadInBackground() -> CursorLoader.loadInBackground()
                                     -> dispatchOnLoadComplete -> deliverResult -> onLoadFinished
  onStart         -> LoaderManagerImpl.doStart() -> 每个 LoaderInfo.start()
  onStop          -> Loader 停（AsyncTaskLoader 会 cancelLoad）
  onDestroy(配置变更) -> **Loader 不销毁**，mRetaining = true，数据存活
  onDestroy(真退出)   -> LoaderManagerImpl.doRetain/doDestroy -> onReset()
```

### 18.2 四种异步方案对比

| 方案 | 生命周期绑定 | 配置变更是否丢数据 | 取消能力 | 系统托管 | 现状 |
| --- | --- | --- | --- | --- | --- |
| `AsyncTask` | 无（要自己管） | **丢** | `cancel()` | 否 | 已废弃 |
| `Loader`/`CursorLoader` | **系统（LoaderManager）** | **不丢** | `cancelLoad()` | 是 | 已废弃（被 ViewModel 取代） |
| `ViewModel + LiveData` | 系统（Activity/Fragment） | 不丢（ViewModel 独立配置变更） | 不需要 | 是 | **推荐** |
| `Coroutine`（`viewModelScope` / `lifecycleScope`） | 系统 | 不丢 | 结构化并发自动取消 | 是 | **推荐** |
| `IntentService` | Service（系统） | 不丢 | `stopSelf` | 是 | 已废弃（用 `WorkManager`/`Coroutine`） |

### 18.3 使用代码（联系人列表）

```java
// 1) 初始化
getLoaderManager().initLoader(1, null, this);      // 唯一 id

// 2) 创建 Loader
@Override public Loader<Cursor> onCreateLoader(int id, Bundle args) {
    Uri baseUri = ContactsContract.Contacts.CONTENT_URI;
    String select = "(((" + ContactsContract.Contacts.DISPLAY_NAME + " NOTNULL) AND ("
            + ContactsContract.Contacts.HAS_PHONE_NUMBER + "=1) AND ("
            + ContactsContract.Contacts.DISPLAY_NAME + " != '' )))";
    return new CursorLoader(this, baseUri, CONTACTS_SUMMARY_PROJECTION,
            select, null, ContactsContract.Contacts.DISPLAY_NAME + " COLLATE LOCALIZED ASC");
}

// 3) 数据就绪
@Override public void onLoadFinished(Loader<Cursor> loader, Cursor data) {
    mAdapter.swapCursor(data);
}

// 4) Loader 被重置（Activity 完全销毁 / restartLoader）
@Override public void onLoaderReset(Loader<Cursor> loader) {
    mAdapter.swapCursor(null);
}
```

**旋转屏幕的日志证据**（源文档实测）：

```
第一次进入：
  D/LoaderContactActivity: onCreateLoader() called with: id = [1], args = [null]
  D/LoaderContactActivity: getLoaderManager():LoaderManager{b33365 in HostCallbacks{b13d83a}}
  D/LoaderContactActivity: onLoadFinished() called with: loader = [CursorLoader{8573e06 id=1}] ...

旋转屏幕后：
  D/LoaderContactActivity: getLoaderManager():LoaderManager{b33365 in HostCallbacks{a0715b7}}   <- HostCallbacks 换了
  D/LoaderContactActivity: onLoadFinished() called with: loader = [CursorLoader{8573e06 id=1}], ...  <- Loader 没换！
```
`LoaderManager{b33365 ...}` 后面的 hash 没变，说明 **Loader 实例没重建**；`HostCallbacks{a0715b7}` 变了说明 Activity 重建了。只有真正退出 Activity，`onLoaderReset()` 才会被调用。

### 18.4 自定义 Loader 必须实现的六个方法

```java
public class AppLoader extends AsyncTaskLoader<List<AppEntity>> {
    private List<AppEntity> mApps;

    @Override protected List<AppEntity> loadInBackground() { return loadAppList(); }

    @Override protected void onStartLoading() {
        if (!Checker.isEmpty(mApps)) { deliverResult(mApps); }        // 有缓存先给
        if (mPackageReceiver == null) { mPackageReceiver = new PackageIntentReceiver(this); }
        if (takeContentChanged() || Checker.isEmpty(mApps)) { forceLoad(); }
    }

    @Override public void deliverResult(List<AppEntity> data) {
        if (isReset()) {
            if (!Checker.isEmpty(mApps)) { onReleaseResources(data); }
        }
        List<AppEntity> oldData = mApps;
        mApps = data;
        if (isStarted()) { super.deliverResult(mApps); }
        if (!Checker.isEmpty(oldData)) { onReleaseResources(oldData); }   // 释放旧数据（Cursor 要 close）
    }

    @Override protected void onStopLoading() { cancelLoad(); }

    @Override public void onCanceled(List<AppEntity> apps) { super.onCanceled(apps); onReleaseResources(apps); }

    @Override protected void onReset() {
        stopLoading();
        if (mPackageReceiver != null) { getContext().unregisterReceiver(mPackageReceiver); mPackageReceiver = null; }
        if (!Checker.isEmpty(mApps)) { onReleaseResources(mApps); mApps = null; }
    }
}
// 数据变化：BroadcastReceiver 里调 mLoader.onContentChanged() 触发重新加载
```

### 18.5 与 ThreadLocal 的关联

`LoaderManagerImpl` 用 `SparseArray<LoaderInfo> mLoaders` 存 Loader（**这就是第三节点到的 SparseArray 在 Framework 里的真实用例**）；`LoaderInfo` 里用 `mRetaining` / `mRetainingStarted` / `mDeliveredData` / `mHaveData` 一组布尔位记录状态。而 `AsyncTaskLoader` 用的是 `ModernAsyncTask`（Android 对 `AsyncTask` 的行为做兼容封装，因为 `AsyncTask` 在不同版本表现不一致）。

---

## 十九、ActivityRecord、重启与 Retain

### 19.1 Token 与 ActivityRecord 的关系

```
  AMS / ATMS 侧                                     App 进程
  --------------------                              --------
  ActivityRecord (token : IBinder)
     +-- intent,ActivityInfo,ProcessRecord,state ...
     |        |
     |  Binder 引用
     v
  Activity.mToken ----> Activity.attach(appContext, ..., r.token, ...)
                          |
                          v
                     Window.setWindowManager(wm, mToken, ...)   -> mAppToken
                          |
                          v
              ViewRootImpl 里的 W (extends IWindow.Stub)  <---- Binder 实体
                          |
              LayoutParams.token 最终指向 W
                          |
                          v
              WMS 用 WindowState 管理它，AppWindowToken 对应一个 Activity
```

Token 的四层（呼应第十一节）：`ActivityRecord.token` → `Activity.mToken` → `Window.mAppToken` / `LayoutParams.token` → `View.AttachInfo.mWindowToken`（指向 `W`）。

### 19.2 配置变更 vs 内存不足被杀：Retain 的差别

```
  Configuration Change (旋转/语言/分辨率)
     Activity 被销毁 -> onPause/onStop/onDestroy 全部调用
     -> 保留 NonConfigurationInstances (lastNonConfigurationInstances)
        { activity, childFragments, loaderNonConfigs }
     -> 新 Activity 的 onCreate 里 getLastNonConfigurationInstance() 拿回来
        （或直接靠 Loader / ViewModel 保存）

  Memory Killer / Configuration Change 带 SAVE_ONLY
     -> onSaveInstanceState(Bundle outState)   （系统要求保存 UI 状态）
        + 也有 onRetainNonConfigurationInstance()（用于跨配置变更保留重型对象，已废弃）

  Activity 被真正 finish  / 用户返回
     -> 什么都不保留，onDestroy 是终点
```

三种"销毁"场景对状态保留的差异，这张表几乎是这一节的考点全集：

| 场景 | 是否调 `onPause/onStop/onDestroy` | `onSaveInstanceState` | `NonConfigurationInstances` | Loader 是否重建 | `onCreate` 拿到的 `savedInstanceState` |
| --- | --- | --- | --- | --- | --- |
| 配置变更（旋转 / 语言 / 分辨率） | 是，全部调 | 是（且内部会保留 View 树状态） | **保留**：`activity` / `childFragments` / `loaderNonConfigs` 一起传回来 | 否，`LoaderManager` 复用旧 Loader 并 `deliverResult` → 直接 `onLoadFinished` | 非 null（有内容） |
| 内存不足被杀（进程级） | 是，全部调 | 是 | **丢失**（随进程一起死） | 重建，重新 `loadInBackground` | 非 null（`outState` 被写入 Bundle） |
| 用户主动 `finish()` / 返回键 | 是，全部调 | **不调**（`!isFinishing()` 时 `onSaveInstanceState` 才走） | 丢失 | 重建 | null（除 `isRestarting` 的重启场景） |
| `ConfigurationChange` 带 `SAVE_ONLY`（屏幕关闭等只存不重建） | 不调 `onDestroy` | 是 | 保留在 `ActivityClientRecord.state` | 不重建 | — |
| ReLaunch（黑屏 Activity + killProcess） | 是 | — | 丢失（整个进程被杀） | 重建 | null |

一句话记忆：**配置变更靠 `NonConfigurationInstances` 保 Loader，被杀靠 `Bundle` 保 UI，主动退出什么都不保。**

### 19.3 ReLaunch（App 重启）的标准做法与黑屏治理

```kotlin
private fun reLaunch() {
    val intent = Intent(activity, BlackActivity::class.java)
    intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
    activity.startActivity(intent)
    activity.overridePendingTransition(0, 0)
    android.os.Process.killProcess(android.os.Process.myPid())     // 直接杀自己
}

// 过渡 Activity：立刻把 MainActivity 起起来并 finish 自己，靠 theme 的 windowBackground 消灭白屏
class BlackActivity : Activity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        startActivity(intentFor<MainActivity>())
        finish()
    }
}
```

```xml
<style name="AppTheme.Black" parent="AppTheme.FullScreen">
    <item name="android:windowFullscreen">true</item>
    <item name="windowActionBar">false</item>
    <item name="android:windowNoTitle">true</item>
    <item name="android:windowBackground">@drawable/bg_black_activity</item>
</style>

<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:drawable="@color/black"/>
    <item android:drawable="@drawable/ic_logo" android:gravity="center"/>
</layer-list>
```

### 19.4 Framework 面试：怎么用一个 App 没有源码就能看清它的调用栈

`Debug` 进程（Android Studio 的 Debugger）可以用"挂上调试器看线程栈"的方式反查入口：

1. 在 `ActivityThread.handleBindApplication` 或任意入口打断点；
2. Debugger 里切到 `main` 线程，看 thread 列表，能看到 `Zygote` / `ActivityThread` 帧；
3. 逐层展开 main 线程栈就能还原 `ActivityThread.main → Looper.loop` 乃至 `handleLaunchActivity` 的入口。

这也是**插件化必须"交给框架层调用"**的原因：Activity/Service/BroadcastReceiver/Provider 都是"反射 new 出来 + 由框架调生命周期"的普通 Java 对象，反射加载本身不会赋予它们组件能力，必须让 `Instrumentation`/`ActivityThread` 来驱动。

---

## 二十、应用启动与进程创建：主线之外的四个补充点

> 04 篇已覆盖 init → Zygote → SystemServer → AMS → fork → `ActivityThread.main`。这里只补 04 没细说的四个细节。

### 20.1 socket 参数的格式与解析

```
ZygoteProcess.startViaZygote 构造的参数列表（ArrayList<String>）：
  "--runtime-args"
  "--setuid=" + uid
  "--setgid=" + gid
  "--mount-external-" + (default|read|write|full|installer|legacy)
  "--target-sdk-version=" + targetSdkVersion
  "--seinfo=" + seInfo
  "--nice-name=" + niceName
  ...
  processClass            <-- 最后一个，固定 "android.app.ActivityThread"
  zygoteArgs（如 PROC_START_SEQ_IDENT + startSeq）

序列化成的字符串：  "N\n" + args.join("\n") + "\n"      (行与行以 \r \n \r\n 分隔)
ZygoteConnection.processOneCommand：
  Zygote.readArgumentList(mSocketReader) -> String[]
  new ZygoteArguments(args)  -> 解析成 parsedArgs
  Zygote.forkAndSpecialize(parsedArgs.mUid, ...)  // nativeForkAndSpecialize
```

### 20.2 USAP 池与 ABI 双 Zygote

```
openZygoteSocketIfNeeded(abi):
    attemptConnectionToPrimaryZygote()      // 64 位主 zygote
    if (!primaryZygoteState.matches(abi)) {
        attemptConnectionToSecondaryZygote()  // 32 位辅助 zygote
    }
// 一个"primary + secondary"双 zygote 是为了兼容 32/64 位 ABI

ZygoteProcess.start(... /*useUsapPool=*/ true)
  -> zygoteSendArgsAndGetResult -> attemptZygoteSendArgsAndGetResult
     -> zygoteWriter.write(msgStr); zygoteWriter.flush();
     -> result.pid = zygoteInputStream.readInt();      // 阻塞等 zygote 回 pid
     -> result.pid < 0  -> throw new ZygoteStartFailedEx("fork() failed")
```

### 20.3 `fork()` 一次返回两次

```
Zygote.forkAndSpecialize -> nativeForkAndSpecialize (com_android_internal_os_Zygote.cpp)
   pid = fork();
   if (pid == 0) { /* 子进程 */ return handleChildProc(parsedArgs, ...); }
   /* 父进程（Zygote）继续 runSelectLoop */
```
- `pid == 0`：子进程
- `pid > 0`：Zygote（返回子进程 pid）
- `pid < 0`：**fork 失败**

子进程 `handleChildProc → closeSocket() → ZygoteInit.childZygoteInit → RuntimeInit.findStaticMain(startClass, startArgs, classLoader)`
`findStaticMain` 返回的是 `MethodAndArgsCaller`（一个把 `Method` + `String[]` 装起来的 Runnable），在 `ZygoteInit.main` 里 `caller.run()` 才反射调用 `ActivityThread.main(args)`。这样设计是为了让**子进程的堆栈上出现 `ZygoteInit.main`**（可调试、可追溯）。

### 20.4 系统服务跑在哪个线程

| 线程 | 用途 | 谁创建 |
| --- | --- | --- |
| **主线程**（`UIThread`） | `system_server` 的 main 线程，跑 `ScheduledExecutorService` 部分 + 部分回调 | `SystemServer.run()` |
| `binder` 线程池（默认最多 16） | 所有 Binder 请求入口 | `BinderInternal` |
| `DisplayThread` | 短事务，窗口/显示相关（优先级最高） | `SystemServer` 的 `createEngines` |
| `FgThread` | 前台服务（`ActivityManagerService` 大部分） | `SystemServer` |
| `IoThread` | IO 相关（PMS、DRM、assets） | `SystemServer` |
| 各自私有线程 | `CameraService`、`SensorService`、`SurfaceFlinger` 等 native | native |

> 课堂作业答案要点：系统服务不跑在 binder 线程，是因为 binder 线程数量有限（16）且被所有客户端共享，一个慢调用会堵死 others；但也不能全跑私有工作线程，因为需要"响应优先级"和"跨服务同步调用"，所以 Framework 用 `DisplayThread`（UI 相关、最高优先）/ `FgThread`（前台事务）/ `IoThread`（IO）三档共享线程。

---

## 二十一、Native 智能指针 sp / wp / RefBase 三板斧

Java 层靠 GC 回收对象，Native（C++）层没有 GC，Android 在 `libutils` 里自己造了一套**侵入式引用计数**智能指针：`sp<T>`（强指针）、`wp<T>`（弱指针）、`RefBase`（被计数的基类）。整个 Binder 对象生命周期（`BBinder`/`BpBinder`）、Surface、GUI 对象都建立在这套机制上。

### 21.1 影子对象 weakref_impl

`RefBase` 内部并不直接存计数，而是藏一个 `weakref_impl* mRefs`（影子对象）。真正的强计数 `mStrong`、弱计数 `mWeak`、生命周期标志 `mFlags` 都挂在这个影子对象上；`sp<T>` 里只存目标对象指针 `m_ptr`，所有计数操作都经由 `m_ptr->mRefs` 完成。

为什么要多一层"影子对象"？为了支持**"对象已经析构、但影子对象还得活着"**的场景——弱引用观察一个对象时，对象本身可以先被 delete，但弱引用的计数与标志还得留着，`wp::promote()` 才能安全地判断"它是不是真的没了"。

### 21.2 incStrong / decStrong（强引用如何管生死）

```cpp
void RefBase::incStrong(const void* id) const {
    weakref_impl* const refs = mRefs;
    refs->incWeak(id);                       // 强引用必然先搭一个弱引用（保证影子对象存活）
    const int32_t c = android_atomic_inc(&refs->mStrong);
    if (c != INITIAL_STRONG_VALUE) return;   // 正常自增就结束
    // 第一次被强引用：把 INITIAL_STRONG_VALUE 这个初始值换算掉
    android_atomic_add(-INITIAL_STRONG_VALUE, &refs->mStrong);
    refs->mBase->onFirstRef();               // 关键回调：把"首次被引用"当作延迟初始化的时机
}

void RefBase::decStrong(const void* id) const {
    weakref_impl* const refs = mRefs;
    const int32_t c = android_atomic_dec(&refs->mStrong);
    if (c == 1) {                            // 强计数归零
        refs->mBase->onLastStrongRef(id);   // 回调：释放重资源
        if ((refs->mFlags & OBJECT_LIFETIME_MASK) == OBJECT_LIFETIME_STRONG) {
            delete this;                     // 这里才真正析构目标对象
        }
    }
    refs->decWeak(id);                       // 影子对象上的弱引用减一
}
```

要点：
- `incStrong` 第一次被调用时会回调 `onFirstRef()`——Native 代码常把"真正干活的初始化"放在这里（惰性创建），而不是构造函数；
- `decStrong` 强计数归零时回调 `onLastStrongRef(id)` 做收尾，**是否 delete 对象由 `mFlags` 决定**；
- 计数用 `android_atomic_inc/dec`（CAS），线程安全。

### 21.3 wp::promote()：由弱生强

```cpp
template<typename T> sp<T> wp<T>::promote() const {
    sp<T> result;
    if (m_ptr && m_refs->attemptIncStrong(&result)) {  // 尝试把弱引用升级成强引用
        result.set_pointer(m_ptr);                    // 成功才回填指针
    }
    return result;                                    // 失败返回空 sp
}
```

`attemptIncStrong` 的核心判断：
- `mStrong > 0` → 直接 CAS +1，成功；
- `mStrong == 0` 且生命周期为 `WEAK`/`FOREVER` → 视情况允许"复活"；
- `mStrong == 0` 且生命周期为 `STRONG` → 返回 false（对象已在析构/即将析构）。

**`promote()` 失败 ≠ 对象不可用**：在 `OBJECT_LIFETIME_WEAK` 下对象可能还活着、只是没有强引用了。对 `IBinder` 的正确姿势是 `sp<IBinder> b = mWeak.promote(); if (b == nullptr) return;`。`wp` 不延长对象寿命，只提供**一次性的升级机会**，是打破循环引用的标准手段（A↔B 互相 `sp` 会泄漏，改成一方 `wp` 即可）。

### 21.4 mFlags 三种生命周期

| Flag | 含义 | 典型用途 |
|---|---|---|
| `OBJECT_LIFETIME_STRONG`（默认） | 强计数归 0 就 delete 目标对象；弱引用只能 promote 失败 | 绝大多数普通 Native 对象 |
| `OBJECT_LIFETIME_WEAK` | 由**弱计数**决定对象生死，强计数归 0 不删除 | Binder 实体（`BBinder`）场景：允许"对象还活着但没有强引用" |
| `OBJECT_LIFETIME_FOREVER` | 永不自动 delete，完全手工管理 | 单例、进程级常驻对象 |

> 切换生命周期靠 `extendObjectLifetime(int mode)`：构造后调一次即可改 `mFlags`。最典型的是 Binder 实体 `BBinder`——它默认把自己 extend 成 `OBJECT_LIFETIME_WEAK`，因为"一个 Binder 对象是否还存在"是由**驱动侧的 binder_ref 强弱引用**决定的，而不是由哪个进程手里握着 `sp<BBinder>` 决定。这就是为什么客户端 `BpBinder` 销毁后，服务端的 `BBinder` 实体不一定立刻析构。

### 21.5 LightRefBase 与选型

- `LightRefBase<T>`：**只有强计数**、`mCount` 直接内联在对象里，没有影子对象，更轻；`sp<LightRefBase子类>` **不支持 `wp`**。开销敏感的纯引用计数场景用它。
- 对比 `std::shared_ptr`：Android 的 `wp` 是**一等公民**（与 `sp` 同层设计，不像 `weak_ptr` 要 `enable_shared_from_this`）；生命周期策略可切换强/弱/永久三种；是**侵入式**的（对象自己带计数，可 `getStrongCount()` 调试）；不依赖 STL（当年 bionic 的 STL 很弱）。新代码（`libbinder_ndk`、HAL C++）在逐步迁回 `std::shared_ptr`/`std::unique_ptr`，但 `sp<IBinder>`/`wp<IBinder>`/`sp<Surface>` 在 libbinder/libgui/SurfaceFlinger 里仍是主力。

---

## 二十二、输入事件管道：InputReader / InputDispatcher 与 InputChannel

### 22.1 为什么从 KeyQ 重构成 InputReader

早期（Android 2.2 及以前）输入事件的读取与派发全在 Java 层：`KeyQ` 线程读设备节点 → 加工成 `QueueEvent` → `InputDispatcherThread` 经 **Binder** 调 `ViewRoot.W`。2.3 起做了一次重大重构，把整条链路下沉到 C++：

| | 2.2 及以前 | 2.3 及以后 |
|---|---|---|
| 读消息 | `KeyQ`（Java 线程）读设备 → `QueueEvent` | `InputReader`（C++ 线程）读 `/dev/input/*` |
| 派发 | `InputDispatcherThread` 经 **Binder** 调 `ViewRoot.W` | `InputDispatcher` 经 **Pipe（InputChannel）** 直投客户窗口 |
| 消息加工 | Java 侧完成，延迟大 | 全部 C++，延迟小 |

`InputReader` 与 `InputDispatcher` 都运行在 **system_server**，由 WMS 构造 `InputManager` 时经 `nativeInit()` → `NativeInputManager` → native `InputManager` 创建出 `InputReaderThread` + `InputDispatcherThread` 两个线程。

### 22.2 InputWindow vs WindowState：信息类 vs 功能类

- `WindowState` 是 WMS 视角的窗口（管布局、叠放、显隐、动画）；
- `InputWindow` 是给 InputDispatcher 的**纯信息类**：只带大小/位置/层值/可见性/焦点等派发所需信息，不含窗口管理逻辑。

`InputMonitor.updateInputWindowLw()` 是 WMS → InputDispatcher 同步窗口信息的唯一入口，调用点包括 `addWindow`/`removeWindowInnerLocked`/`relayoutWindow`/`removeWindowToken`/`setTokenVisibilityLocked`/`setInputFocusLw`/`pauseDispatchingLw`/`resumeDispatchingLw`/`performLayoutLockedInner`。即：**WMS 每动一次窗口的几何或可见性，就把最新 InputWindow 快照推给 InputDispatcher**，后者据此决定"这个按键/触摸该投给哪个窗口"。

### 22.3 InputChannel：一对 Pipe fd

`openInputChannelPair()` 一次创建 `InputChannel` 的两端：服务端 `serverChannel`（InputDispatcher 持有）与客户端 `clientChannel`（ViewRootImpl 持有）。它封装的是 Linux `pipe()` 的 fd；因为管道**单向**，实际是**两条管道**：一条由 InputDispatcher 往客户端派消息（按键/触摸），一条由客户端回报执行结果（finished 信号）。

客户端 `ViewRootImpl` 创建输入通道后，通过 native `Looper::addFd` 把 `clientChannel` 的 fd 注册到**主线程同一个 epoll** 上，配合 `InputHandler`（`handleKey`/`handleMotion`）：事件到来时作为 `POLL_CALLBACK` 回调直接进 `InputEventReceiver`，再派给 `View.dispatchInputEvent`。这就是"触摸事件不走 `Message` 队列、却和 Handler 消息在同一个线程里被统一调度"的实现——它们都挂在主线程 Looper 的 epoll 上。

### 22.4 按键的两级处理

按键先到 InputDispatcher：若是**系统按键**（Home、电话键、Power），InputDispatcher 先回调 WMS（→ `PhoneWindowManager.interceptKeyBeforeQueueing`/`interceptKeyBeforeDispatching`），WMS 处理了就**不再投给客户窗口**（所以 App 拦不到 Home）；触摸消息与非系统按键直接投给目标客户窗口的 InputChannel。Power 键则由 InputManager 拦截后回调 PowerManagerService → `goToSleep`（写 `/sys/power/state` 为 `mem`）/`wakeUp`。

### 22.5 投到窗口之后：View 的按键 / 触摸派发链

事件过了 InputDispatcher、经 InputChannel 进了主线程，最终走 `ViewRootImpl` → `DecorView` → 各级 View：

```
ViewRootImpl.dispatchInputEvent
  -> DecorView (ViewRootImpl.Callback)
     -> DecorView.dispatchKeyEvent / dispatchTouchEvent
        -> Activity.dispatchKeyEvent / dispatchTouchEvent   // 先给 Activity 一次拦截机会
           -> PhoneWindow.superDispatchKeyEvent
              -> DecorView.superDispatchKeyEvent
                 -> ViewGroup.dispatchKeyEvent (递归分发给 child)
                    -> View.dispatchKeyEvent -> onKeyDown/onKeyUp
```

**触摸**走的是同一棵树，但多了"查找目标 child"一步：`ViewGroup.dispatchTouchEvent` 先遍历 child 做**命中测试（hit test）**，按下事件（ACTION_DOWN）时记录"谁来消费这次手势序列"，后续 MOVE/UP 直接发给那个 child，不再重新命中——这就是触摸事件**序列制**的由来。

**几个按键的特殊行为**：
| 按键 | 谁处理 | App 能否拦截 |
|---|---|---|
| Back | App 窗口自己消费（默认 `onBackPressed` → finish）；WMS 不拦 | 能，`onKeyDown`/`onBackPressed`/`OnBackInvokedCallback` |
| Home | WMS 在 `interceptKeyBeforeDispatching` 直接拦，跳 Launcher | **不能**（App 注册 `HOME` Intent-filter 只能"成为另一个 Launcher"，不能拦截别人按 Home） |
| 长按 Home | WMS 拦截，进最近任务/Google Assistant | 不能 |
| Menu（老机型） | App 消费，弹选项菜单 | 能 |

> 注意：**"声明了 `CATEGORY_HOME` 的 Activity 也能当桌面"**——它只是在 Home 按键事件被 WMS 解析成 `Intent.ACTION_MAIN + CATEGORY_HOME` 时，成为一个可选的 Launcher，而不是它能截获 Home 键本身。

### 22.6 View 的三大流程：measure / layout / draw

事件之外，View 树的"摆位置与画出来"由 `ViewRootImpl.performTraversals()` 驱动，它内部固定依次做三件事：

```java
performTraversals()
  -> performMeasure(childWidthMeasureSpec, childHeightMeasureSpec)  // 测尺寸
  -> performLayout(desiredWindowWidth, desiredWindowHeight)          // 摆位置
  -> performDraw()                                                    // 画
```

**measure 是"三方民主"协商**，不是父 View 说多大就多大：

```java
// View.getChildMeasureSpec：把父 View 的 MeasureSpec + child 的 LayoutParams 折成 child 自己的 MeasureSpec
public static int getChildMeasureSpec(int spec, int padding, int childDimension) {
    int specMode = MeasureSpec.getMode(spec);
    int specSize = MeasureSpec.getSize(spec);
    int size = Math.max(0, specSize - padding);
    int resultSize = 0, resultMode = 0;
    switch (specMode) {
    case EXACTLY:                       // 父确定了大小
        if (childDimension >= 0) { resultSize = childDimension; resultMode = EXACTLY; } // child 写死 dp，用它
        else if (childDimension == MATCH_PARENT) { resultSize = size; resultMode = EXACTLY; } // 填满父
        else if (childDimension == WRAP_CONTENT) { resultSize = size; resultMode = AT_MOST; }  // 最多这么大
        break;
    case AT_MOST:                       // 父最多这么大
        if (childDimension >= 0) { resultSize = childDimension; resultMode = EXACTLY; }
        else if (childDimension == MATCH_PARENT) { resultSize = size; resultMode = AT_MOST; }
        else if (childDimension == WRAP_CONTENT) { resultSize = size; resultMode = AT_MOST; }
        break;
    case UNSPECIFIED:                   // 父不约束（滚动列表里）
        // 用 child 的建议大小 / 0，mode 为 UNSPECIFIED
        break;
    }
    return MeasureSpec.makeMeasureSpec(resultSize, resultMode);
}
```

记住这张映射表就够了：**父 `EXACTLY` + child `WRAP_CONTENT` → child 变成 `AT_MOST`**（这就是为什么 `wrap_content` 在 `match_parent` 的父布局里经常表现得像填满——它被夹成了"最多父那么大"，但子 View 自己 `onMeasure` 不处理 AT_MOST 时就会画满）。

**`gravity` vs `layout_gravity`（高频混淆）**：
- `android:gravity` = **View 内部的内容**（文字、子 View）往哪边靠；
- `android:layout_gravity` = **这个 View 自己在父容器**里往哪边靠。
一个管"我里面的东西怎么排"，一个管"我在别人家里怎么站"。LinearLayout 才认 `layout_gravity`，RelativeLayout 不认（它用 `toRightOf` 等规则）。

**`invalidate()` vs `requestLayout()`**：
| 方法 | 触发 | 会不会 measure/layout |
|---|---|---|
| `invalidate()` | 重画（内容变了，尺寸位置不变） | 只 draw |
| `requestLayout()` | 尺寸/位置变了 | measure + layout（常紧接着自动 invalidate） |
| `setVisibility()` | `VISIBLE/GONE/INVISIBLE` | 自动同时触发 measure/layout/draw |

---

## 二十三、WakeLock / PowerManagerService 与 BatteryStats 耗电统计

### 23.1 WakeLock 的引用计数

客户端 `PowerManager.newWakeLock(level, tag)` → `WakeLock.acquire()` → 经 Binder 到 `PMS.acquireWakeLock(flags, token, tag, ws)`。`WakeLock` 内部**带引用计数**（不是可重入锁）：`mCount` 控制"首次 acquire 才真正下发、最后一次 release 才真正释放"，可用 `setReferenceCounted(false)` 关掉计数；`acquire(timeout)` 带超时自动释放，防止忘了 release 把设备永久唤醒。

服务端 `PMS.acquireWakeLock` 会先校验 `WAKE_LOCK` 权限与调用方 uid，再生成 `PowerManagerService.WakeLock` 放进 `mLocks`，按 flags 决定行为：

| flag | 作用 |
|---|---|
| `PARTIAL_WAKE_LOCK`（CPU 锁） | 屏幕可以灭、CPU 保持唤醒；写 `/sys/power/wake_lock` 节点 |
| `SCREEN_DIM_WAKE_LOCK` / `SCREEN_BRIGHT_WAKE_LOCK` / `FULL_WAKE_LOCK` | 屏幕锁（影响 `userActivity` 与屏幕状态机；现代已不推荐直接控制屏幕亮度） |
| `ACQUIRE_CAUSES_WAKEUP` | acquire 时立刻点亮屏幕 |
| `ON_AFTER_RELEASE` | 释放后延长一小段亮屏时间 |

native 侧 `Power`（`android_os_Power.cpp`）直接写 `/sys/power/wake_lock` / `/sys/power/wake_unlock` 节点；`LightService` 通过 lights HAL 管背光、按键灯、通知灯。

### 23.2 userActivity / 亮屏熄灭状态机

任何用户交互（触摸/按键）都会调 `userActivity()`，重置屏幕自动关闭计时器、推进 `mUserState` 状态机（亮屏 → dim → off）。屏幕超时由 Settings 的屏幕超时配置决定。Power 键路径见 22.4：InputManager 拦截 → PMS → `goToSleep`/`wakeUp`，长按走关机/重启菜单。

### 23.3 BatteryService 与 BatteryStatsService

- **`BatteryService`**：监听 `uevent`（`/sys/class/power_supply`）与 native `BatteryPropertiesRegistrar`，把电量变化以 `ACTION_BATTERY_CHANGED`（**sticky** 广播，含 level/scale/plugged/health/status/voltage/temperature）形式发出去。App 用 `registerReceiver(null, filter)` 拿 sticky 结果即可读到当前电量，不必等下次变化。
- **`BatteryStatsService`（耗电统计核心）**：记录**每个 uid** 的 wakelock 持有时间、CPU 时间（`/proc/uid_stat/<uid>/utime`）、网络收发流量、sensor/GPS/WiFi 用量、前台/后台时长；持久化到 `/data/system/batterystats.bin`，供"设置-电池"排行榜与 `dumpsys batterystats <pkg>` 使用。它是判断"哪个 App 后台耗电"的数据底座——`adb shell dumpsys batterystats` 能看到某个包持有了多久 PARTIAL_WAKE_LOCK、被唤醒几次。
- **`LightsService`**：PMS 的 `init` 阶段通过 native 初始化与 **lights HAL**（`hardware/libhardware/include/hardware/lights.h`）打交道，专门管四块灯：背光（`LIGHT_ID_BACKLIGHT`）、键盘灯、按钮灯、通知灯（`LIGHT_ID_NOTIFICATIONS`）。改亮度就是写对应 light 的 `brightness`/`brightnessMode`；通知灯闪烁是通过 `flashMode`（onMs/offMs）让 HAL 定时翻转。PMS 自己不直接碰硬件，灯光的具体色温/呼吸节奏都在 HAL 层由厂商实现。

---

## 二十四、ContentProvider 进阶：CursorWindow 分页与跨进程 fd 传递

> 接第十六章。十六章讲了 Provider 的"发布与查询链路"，这一节补两个常被忽略的硬细节：查询结果怎么跨进程搬、文件描述符怎么跨进程传。

### 24.1 CursorWindow：查询结果是一块 ashmem，按页填充

`ContentResolver.query` 返回的 `Cursor` **不是一次性把所有行读出来**，而是把结果填进一块 `CursorWindow`（一块 ashmem 共享内存，默认 2MB），按需分页：

```java
// SQLiteCursor.fillWindow(requiredPos)
private void fillWindow(int requiredPos) {
    clearOrCreateLocalWindow(mWindowSizeBytes);      // CursorWindow 是一块 ashmem
    mCount = mQuery.fillWindow(mWindow, mPos, requiredPos, false);  // native: sqlite3_step 逐行填
}
```

跨进程时它怎么传？靠 `BulkCursorDescriptor`：
- 服务端用 `CursorToBulkCursorAdaptor` 包住真实的 `SQLiteCursor`；
- 客户端拿到的是 `BulkCursorToCursorAdaptor` 代理，`onMove()` 越界时通过 `IBulkCursor.getWindow(n)` 向服务端要新的 `CursorWindow`；
- 因为这块 ashmem 是**同一块物理页**，客户端拿到即零拷贝读到数据，不用逐行序列化。

**为什么必须 close Cursor**：`CursorWindow` 占 ashmem，服务端还持有 `SQLiteStatement`/`SQLiteQuery`；不 close 会同时泄漏共享内存与 sqlite 资源。`Cursor` 有 `finalize` 兜底，但靠 GC 不可靠，AOSP 用 `CloseGuard` 在泄漏时打 `A SQLite object was leaked`。

### 24.2 openAssetFileDescriptor：Binder 能传文件描述符

传文件不要传字节，要传 fd：

```java
ParcelFileDescriptor pfd = provider.openFile(uri, "r");   // 返回 fd
// 客户端拿到 pfd 后 getFileDescriptor() 直接读
```

Binder 驱动对 `BINDER_TYPE_FD` 有**特判**：Parcel 里写 fd 时，驱动在跨进程时用 `dup()` 把这个 fd 复制到目标进程的文件描述符表里。于是两个进程拿到的是**指向同一文件的两个不同 fd**，但底层是同一个文件描述/同一个 ashmem/同一块管道——数据零拷贝。这也是 FileProvider 能把一个私有文件"送"给另一个进程读的底层原理（配合 `FLAG_GRANT_READ_URI_PERMISSION` 临时授权）。

---

## 二十五、ContentService / AccountManagerService / SyncManager：跨进程观察者与账户同步

### 25.1 ContentService：全局观察者中枢（ObserverNode 树）

数据变化要通知"别的进程"里监听了这个 uri 的 Observer，光靠 Provider 自己不行（Provider 进程可能死）。于是有了 `ContentService`（跑在 system_server）：

```
ContentResolver.registerContentObserver(uri, notifyForDescendents, observer)
  -> ContentService.registerContentObserver   // observer 是一个 IContentObserver Binder
       -> ObserverNode 树：按 URI 的 path 段建多叉树，注册者挂在节点上
ContentResolver.notifyChange(uri, observer, syncToNetwork)
  -> ContentService.notifyChange
       -> ObserverNode.dispatchChange：沿树匹配
            notifyForDescendents=true  → 前缀子树匹配（监听了 "content://a/" 的也收到 "content://a/b" 的通知）
            notifyForDescendents=false → 精确匹配
       -> 逐个 IContentObserver.onChange 跨进程回调
       -> syncToNetwork=true 时再通知 SyncManager
```

**为什么放 system_server 而不是各 Provider 自己管**：Provider 进程死了通知表还在；统一做权限与多用户隔离。坑：注册了不 `unregisterContentObserver` 就一直被回调，且 observer 是 Binder，会导致客户端对象泄漏。

### 25.2 AccountManagerService：只管注册表，不管认证

AMS 自己**不认识任何具体账号类型**（Google/微信/Exchange 各不相同），它只做两件事：把 `Account` + `authToken` 存进 `/data/system/accounts.db`；通过 uid 与权限（`GET_ACCOUNTS`/`MANAGE_ACCOUNTS`/`USE_CREDENTIALS`）防止任意 App 拿到别人的 token。真正的认证 UI 由各 App 提供：App 声明一个 `android.accounts.AccountAuthenticator` 的 intent-filter Service，PMS 扫描时把它登记为 `AuthenticatorDescription`；`addAccount` 时 AMS 按 `accountType` 找到这个 App、bind 它的 Authenticator Service、调 `IAccountAuthenticator.addAccount` 让它弹自己的登录界面，完成后回写数据库。

### 25.3 SyncManager：后台数据同步的老祖宗

`ContentResolver.requestSync(account, authority, extras)` → `SyncManager.scheduleSyncOperation` → 检查网络状态、是否手动、是否被省电限制 → bind 目标 App 提供的 `SyncService`（声明 `android.content.SyncAdapter` intent-filter，继承 `AbstractThreadedSyncAdapter`）→ `ISyncAdapter.startSync`。同步状态持久化在 `/data/system/sync/`。这就是"联系人/日历/邮件"后台同步的统一调度框架，也是后来 `JobScheduler`（5.0+）→ Jetpack `WorkManager` 的思想前身——现代通用后台任务都该用 WorkManager，`SyncAdapter` 只保留给账户类同步场景。

---

## 面试宝典

### Q1：Context 到底是什么？为什么 `Application` 里 `startActivity` 要加 `FLAG_ACTIVITY_NEW_TASK`？

**答**：Context 是"应用程序全局信息的接口 + 运行环境"，描述一个 App 的运行环境，提供访问资源/类、启动 Activity、发广播、访问数据库等能力。它是一个 `abstract class`，真正实现只有 `ContextImpl`，`ContextWrapper` 只是把所有调用委托给内部字段 `mBase` 的装饰壳；`Activity/Service/Application` 都继承壳（`Activity` 还多了 `ContextThemeWrapper` 的主题能力）。

`startActivity` 不加 flag 会抛：

```
android.util.AndroidRuntimeException:
Calling startActivity() from outside of an Activity context requires
the FLAG_ACTIVITY_NEW_TASK flag. Is this really what you want?
```

原因在窗口体系：`Activity` 的 Context 带着 `activityToken`，AMS 能找到对应的 `ActivityRecord`/`AppWindowToken`；而 `Application`/`Service` 的 Context 的 token 是 `null`，WMS 无法把一个"没有归属的窗口"挂到已有任务栈上。加 `FLAG_ACTIVITY_NEW_TASK` 后 AMS 会走 `ActivityStarter` 的"新任务"分支，新建一个 Task 来承载它——所以你看到的现象是"从 Application 跳 Activity 会新开一个任务"。另外 `Dialog` 必须用 Activity 的 Context，也是同理（Dialog 的 `appToken` 为 null，WMS 找不到 `AppWindowToken` 会抛 `BadTokenException`）。

### Q2：`getApplicationContext()` 和 `getApplication()` 有什么区别？为什么在 `attachBaseContext` 里 `getApplicationContext()` 可能拿到 null？

**答**：两者返回的都是同一个 `Application` 单例对象。`getApplicationContext()` 是 `Context` 的抽象方法，**实现在 `ContextImpl`** 里（返回 `mPackageInfo.mApplication`，即那个 LoadedApk 持有的 Application）；`getApplication()` 是 **Activity 和 Service 特有的方法**，直接返回各自持有的 `mApplication` 字段。`ContextWrapper` 的 `getApplicationContext()` 只是转发给 `mBase.getApplicationContext()`。

在 `Application` 的**构造函数**里调用 `getApplicationContext()` 得到 null，因为此时 `LoadedApk.makeApplication` 还没走完 `appContext.setOuterContext(app)` / `mApplication = app` 的赋值；但在 `attachBaseContext()` 里（也就是基类 `super.attachBaseContext(context)` 之后）就能拿到，因为 `Application.attach(context)` 里已经先 `attachBaseContext(context)` 再 `mLoadedApk = ContextImpl.getImpl(context).mPackageInfo`——**所以 AppCompat 里要求在 `attachBaseContext` 的 super 之后才能用 Context**。

组件生命周期顺序固定为：**构造函数 → attachBaseContext() → onCreate()**。

### Q3：ThreadLocal 内存泄漏的根因是什么？ThreadLocalMap 自己做了哪些兜底？

**答**：泄漏链路是 `Thread → ThreadLocalMap → Entry → value`。`Entry extends WeakReference<ThreadLocal<?>>`，所以 key（ThreadLocal 实例）在外部强引用消失后能被 GC 掉，Entry 的 `key` 变 null；但 **value 是强引用**，而 `Thread → threadLocals → table → Entry → value` 这条引用链还在（尤其是线程池里的 Thread 永不销毁），value 既回收不掉也永远访问不到，就成了泄漏。

ThreadLocalMap 自己的三处兜底：

1. `set()` 时向后环形查找若发现 `k == null`（脏 Entry），调 `replaceStaleEntry(key, value, i)`，直接复用这个坑位并顺带清理同段其它脏数据；
2. 插入后调 `cleanSomeSlots(i, sz)`，从 i 向后扫 `log2(n)` 次，遇到脏数据就把 n 重置为数组长度继续扫（因为脏数据附近可能有更多脏数据）；
3. `rehash()` 先 `expungeStaleEntries()` 再判断 `size >= threshold - threshold/4` 才 `resize()`；`resize()` 遍历旧数组时对 `k == null` 的 Entry 直接 `e.value = null` 帮助 GC；
4. `expungeStaleEntry()` 不只清自己，还向后扫描把因哈希冲突被"挤到后面"的 Entry 搬回理想位置（`h != i` 时搬）。

但这些都依赖"恰好在下一次 set/get 时命中"，所以业务必须自己 `remove()`。

### Q4：SparseArray 的 `mGarbage` / `DELETED` 机制是为了解决什么问题？和 JVM GC 有什么关系？

**答**：**完全没关系**。`SparseArray` 的 "GC" 不是垃圾回收，而是"数组整理（compaction）"。`remove(key)` 并不真的搬移数组，只是把 `mValues[i]` 置成 `DELETED` 占位符并 `mGarbage = true`。这么做的好处：

- 删除是 **O(log n)**（二分查找 + O(1) 标记），而不是 O(n) 搬移；
- 多个连续删除只打一次标记，真正的整理只在"下一次 `put` 发现装不下"时（`mGarbage && mSize >= mKeys.length`）才做一次 `gc()`，把非 DELETED 的元素前移、`mSize` 更新、`mGarbage = false`；
- 整理后所有下标重新连续，`valueAt(index)` / `indexOfValue(value)` 这类"按位置"访问的 API 才能正确工作——所以 `valueAt` 和 `indexOfValue` 在前会先 `if (mGarbage) gc();`，而 `get(key)` 不需要（语义上按 key 查，DELETED 本来就等价于不存在，直接返回 `valueIfKeyNotFound`）。

这跟 `ThreadLocalMap` 的"脏数据 + 延迟清理"是同构设计（源文档自己都提到了这一点）。

### Q5：广播为什么静态注册的一定是串行分发？普通广播为什么可以并行？

**答**：因为静态注册的 Receiver 在 **App 进程可能还没启动**的状态下就要被通知，AMS 必须先把进程拉起来，而"拉进程 + 装 ContentProvider + 跑 Application.onCreate"这件事是昂贵且有副作用的，所以 AMS 不能一帧内把所有静态 Receiver 都同时触发，只能一条一条来——这就是串行。

代码上分水岭在 `BroadcastQueue.processNextBroadcast()`：

- **并行**分支遍历 `mParallelBroadcasts`，里面有 `BroadcastFilter`（动态注册），直接 `deliverToRegisteredReceiverLocked(r, filter, false, i)`，用 `app.thread.scheduleRegisteredReceiver(...)` 一次性投给所有目标进程，不等任何回调，所以顺序不保证；
- **串行**分支处理 `mOrderedBroadcasts`，有 `nextReceiver` 游标，每处理完一个就 `return`，靠 `BroadcastReceiver.finish() → AMS.finishReceiver → finishReceiverLocked`（返回 `state == CALL_DONE_RECEIVE`）再触发下一轮 `processNextBroadcastLocked`。

超时判断：`now > r.dispatchTime + 2 * TIMEOUT * receiver个数` 就 `broadcastTimeoutLocked(true)`，置 `forceReceive = true` 并强制 `retireBroadcastLocked`，保护后面 receiver 不被饿死。

还有第三个细节：静态 Receiver 所在进程没起来时，广播被挂到 `mPendingBroadcast` / `mPendingBroadcastRecvIndex`，进程起来后 `attachApplicationLocked → sendPendingBroadcastsLocked → processCurBroadcastLocked` 补发——这就是"广播拉活"的实现。

### Q6：Android 8.0 为什么禁止了大部分静态广播？мые 怎么绕？

**答**：Android 8.0（API 26）起，AMS 在 `ActivityManagerService` 的 `IntentResolver` 层面加了后台限制：目标 `targetSdk >= O` 的 App，其**Manifest 里声明的广播接收器在"隐式广播"（没有明确包名/Component 的 Intent）场景下不会被投递**，除非该 App 有一个"可见的" Activity（`ProcessRecord.topShownActivity` 存在）。原因是静态广播天然具备"拉起进程"能力，多个 App 互相唤醒会造成电量和性能灾难（著名的"广播风暴"）。

现状与应对：

- 系统定义的" exemptions"（豁免列表）仍可静态收，如 `ACTION_BOOT_COMPLETED`、`LOCKED_BOOT_COMPLETED`、`ACTION_MY_PACKAGE_REPLACED`、`DATA_SMS_RECEIVED`、`LOGIN_ACCOUNTS_CHANGED`、蓝牙/Audio 的关键状态、`REQUEST_COMPLETE` 等；
- 业务侧改成**动态注册**（在 Activity/Service 里 `registerReceiver`），或者 `Intent.setPackage(pkgName)` 把隐式变显式（显式广播不受限制，但 Android 8+ 对 `startActivity` 的后台限制更严）；
- 需要"后台持续任务"的改用 `WorkManager`（基于 JobScheduler/GCM/自恢复，支持延迟+约束+Expedited）或 `JobScheduler`；
- `ACTION_BOOT_COMPLETED` 要静态 + `android:directBootAware="true"`（Direct Boot 模式，`TREBLE` 之后加 `ContextDependent` 需要 `StorageManager. locked` 判断）。

### Q7：运行时权限申请链路里，"仅此一次"（one-shot）权限到底落在哪套机制上？

**答**：落在 **AppOpsService** 而不是 PackageManager。

- `PackageManagerService` 存的是"永久性授权"（`mPermissions` 里的 granting 状态），一旦 Grant 就长期有效；
- `AppOpsService` 存的是"每次运行时的 mode"，`AppOpsEntry.opMode` 有 `MODE_ALLOWED(0) / MODE_IGNORED(1) / MODE_ERRORED(2) / MODE_DEFAULT(-1)`，"仅此一次"授权实际上是把该 uid+pkg+op 的 mode 设成"下次恢复 MODE_DEFAULT"，凭据记录在 `/data/system/appops.xml`（重启后重置）。

链路：`Activity.requestPermissions` → `Instrumentation` → `ContextImpl` → `AMS.requestPermissions` → 生成 `PermissionRequest` → `PermissionController`（系统 UI 的 ICamera permission dialog）显示） → 回调 `PackageManagerService.grantRuntimePermission` → 同时 `AppOpsService.setMode(...)` → `ICallbacks.permissionModeChanged` 通知 AMS → `onRequestPermissionsResult(grantResults)`。

几个必知细节：

- `grantResults` 是 `int[]`，与 `permissions` 一一对应，取 `PackageManager.PERMISSION_GRANTED(-1) / PERMISSION_DENIED(-2)`，**被拒时不要只看长度**；
- `shouldShowRequestPermissionRationale()` 返回 true 表示"用户还没点过拒绝/没勾不再询问"，false 表示"用户已拒绝且不再询问"或"还没申请过"；
- `MANAGE_EXTERNAL_STORAGE`、`SYSTEM_ALERT_WINDOW`、`ACTION_MANAGE_OVERLAY_PERMISSION` 这类**特殊权限没有对话框**，只能 `Settings.ACTION_APPLICATION_DETAILS_SETTINGS` 跳设置页；
- Android 12 起 targetSdk >= S 且有运动传感器时在后台会被 2s 后掐断（权限之外的行为限制）。

### Q8：FileProvider 的 `content://` URI 凭什么能让接收方读到文件？权限是怎么"送"过去的？

**答**：`content://` 的授权**不走 runtime permission**，而是走 `ActivityManagerService` 的 URI 授权表（`mGrantedUriPermissions`）。

1. 调用方用 `FileProvider.getUriForFile(context, authority, file)` 生成 `content://` URI；
2. 调用方在 Intent 上加 `FLAG_GRANT_READ_URI_PERMISSION`（或 `FLAG_GRANT_WRITE_URI_PERMISSION`）；
3. 系统（AMS）在处理这个 Intent 时调 `grantUriPermissionFromIntent(caller, sourcePkg, targetPkg, modeFlags, uriGrants, intent)`，把"目标包对该 URI 有读权限"写成一条记录（临时授权，进程死后失效；若是 `startActivity` 则与该 Activity 的窗口生命周期绑定）；
4. 接收方用 `ContentResolver.openInputStream(uri)`，`openInputStream` 内部会先 `acquireProvider(uri)` → 找到对应的 `ContentProvider`（这里是 `FileProvider`）→ `openFile` → 因为 provider 是 `exported=false` + `grantUriPermissions=true`，系统允许这次访问。

如果**不加 flag**：接收方 `openInputStream` 会抛 `SecurityException: Permission Denial: opening provider ... requires that the caller ... hold the following: android.permission.READ_EXTERNAL_STORAGE`（或 `java.lang.SecurityException: Permission Denial: reading Uri content://...`）。
如果**不用 FileProvider** 直接 `Uri.fromFile()`：Android 7.0+ 抛 `FileUriExposedException`（这是 `StrictMode` 的 `detectFileUriExposure()` 抛的 RuntimeException，会直接 Crash）。

另外：FileProvider 的 `@xml/file_paths` 白名单是**编译期硬编码**在 APK 里的，`<root-path path="/"/>` 等于把整个设备存储暴露给所有拿到 URI 的接收方，是被安全评审点名的高危写法。

### Q9：Android 7.0 之后应用内切换语言，为什么 `updateConfiguration` 不行了？

**答**：Android 7.0（N）起 `Resources.updateConfiguration()` 被废弃，原因是 **Resources 变成 per-context 的、语言从"全局 Configuration"变成了"Context 的 Configuration"**：

- N 之前：`resources.setLocale(locale)` 改的是**进程的全局 Configuration**，改一次所有地方（包括已经创建好的 Activity、Notification、Toast）都生效，代价是会引起配置变更 → 所有 Activity 重建；
- N 之后：`Resources` 内部持有的是 `ResourcelImpl`，且 `Context.createConfigurationContext(config)` 返回一个**新的、带着指定 locale 的 Context**（这个 Context 有自己的 `Resources`），它是**局部生效**的。系统服务（如 `NotificationManager`、系统 UI）用的是另一套 Configuration，不会跟着变，所以会出现"某些界面还是系统语言"的诡异现象。

正确姿势：在 `Activity.attachBaseContext(Context base)` 里把替换后的 Context 传下去：

```java
@Override protected void attachBaseContext(Context base) {
    super.attachBaseContext(createConfigurationContext(base));
}
private Context createConfigurationContext(Context base) {
    Configuration configuration = base.getResources().getConfiguration();
    configuration.setLocale(getLocale());        // 或 setLocales(new LocaleList(locale)) 支持多语言回退
    return base.createConfigurationContext(configuration);
}
```

Android 13（AppCompat 1.10+/Framework `AppCompatDelegate#setApplicationLocales`）之后有官方 API，持久化到 `LocaleManager`，不需要 recreate，也不受"must call before super.onCreate"的限制。

### Q10：`Sensor` 的数据是怎么从 HAL 一路到 `SensorEventListener.onSensorChanged` 的？

**答**：

1. Kernel 驱动把原始数据写进 `/dev/iio_*` 或 `/dev/sensors`，HAL（`hardware/libhardware` 的 `hardware/libhardware/include/hardware/sensor.h` + 厂商 `.so`）通过 `sensors_poll()` 读出来；
2. **SensorService**（native 进程，通常叫 `system_sensor`）持有一个 `SensorDevice`（HAL 层封装），内部为每种 sensor 起一条线程（如"加速度线程"、"陀螺线程"），把事件通过 `SensorEventConnection` 投递到每个注册了该 sensor 的客户端；
3. App 进程由 `SensorManager` 通过 `ISensorServer.createSensorEventQueue()`（Binder）向 SensorService 申请一个 **SensorEventQueue**，队列内部用 **socketpair** 与 SensorService 通信（数据量大所以用 socket 而不是 Binder 传大块数据）；
4. 队列里有一个 `EventQueueConnection` 挂在某个 `Looper` 上（这是为什么 `registerListener(listener, sensor, rate, handler)` 里传 Handler 决定回调线程）；`Looper` 就绪 → `SensorManager` 的 `dispatchSensorEvents()` 在 JNI 层（`android_hardware_SensorManager.cpp`）把 `SensorEvent` 转成 Java 对象（`SensorEvent.values / accuracy / timestamp`）；
5. 回调到 `SensorEventListener.onSensorChanged(SensorEvent event)`。

关键参数：`registerListener(listener, sensor, samplePeriodUs, maxReportLatencyUs)`。
- `samplePeriodUs`：采样周期（us），`SENSOR_DELAY_NORMAL=20ms?` 实际对应 `20000us` 之类（NORMAL 约 20ms、UI 约 60ms、GAME 约 20ms、FASTEST=0）；
- `maxReportLatencyUs`：延迟上报的上限，**调大就进入批处理模式（sensor FIFO）**，传感器可以攒一批再一次性唤醒 App，省电，代价是事件不实时。

### Q11：为什么 `logcat` 有四种 buffer？`logcat -b events` 看到的是什么？

**答**：Android 的日志由 `logd` 守护进程统一管理，日志被写进不同的 ring buffer（对应不同的 `/dev/log_*` 设备节点），这样不同严重级别/不同来源的日志可以独立读取、独立缓冲、独立清：

| buffer | 节点 | 内容 |
| --- | --- | --- |
| main | `/dev/log/main` | 应用层 + 大部分 Framework 日志（DDMS/Studio 默认看到的） |
| system | `/dev/log/system` | Framework native / system 相关 |
| radio | `/dev/log/radio` | RIL、电话、短信、数据连接 |
| events | `/dev/log/events` | **二进制** event log，标签定义在 `/system/etc/event-log-tags` |
| kernel | `/proc/kmsg` | Linux kernel 日志（需 root，`adb shell cat /proc/kmsg` 或 `dmesg`） |

`events` buffer 是给系统/性能分析用的结构化日志（如 `am_安`然 的 `am_activity_launch_time`、`am_broadcast_dispatch` 等 tag），是二进制的，所以要用 `adb logcat -b events -v time` 配合 `event-log-tags` 才能读懂数值；很多 ANR/BroadcastQueue 的内部耗时统计就走这条路，看 `dmesg` 只能看内核。

高性能日志库（mars-xlog / Logan）不用 `Log.println` 是因为它每次要跨 JNI + 写 `/dev/log_main`，高频调用会卡主线程；它们改成 mmap 写文件 + 异步 flush + AES 加密 + 压缩。

### Q12：`adb` 的 5037 端口和 5555/5585 端口分别是什么？无线调试怎么搭？

**答**：adb 是 C/S 三段式：

- **client**：开发机上的 `adb` 命令（也可以被 DDMS/Studio 调用）；
- **server**：开发机上的后台进程，绑定 `TCP 5037`，**所有 client 都用 5037 与 server 通信**；
- **daemon（adbd）**：设备/模拟器上的 `/system/bin/adbd`，由 `init` 以 `user root`（userdebug/eng）或 `shell`（user 版）身份启动。

server 启动后扫描 **5555~5585 之间的奇数端口**找设备：每个设备占**一对有序端口——偶数号给 console（qemu Monitor），奇数号给 adb**。所以模拟器默认 `tcp:5555`（奇数 = adb）。

无线调试（Android 11+ 有纯无线配对 `adb pair`，Android 经典方案更早）：

```bash
# 先用 USB 连上设置
adb tcpip 5555            # 让设备监听 tcp:5555
adb connect <device-ip>:5555
adb disconnect <device-ip>:5555
```

不借助 USB 的更老方案需要 root + 终端模拟器。排查多设备用 `adb devices -l` 看 serial，再用 `-s <serial>` 指定；`adb kill-server` 能解决 "adb server version doesn't match" 之类问题。

### Q13：inflate 一个布局到底发生了几件事？为什么 `onCreate` 里取不到 View 宽高？

**答**：分成两个**完全不同阶段**的事情：

**阶段 A（`onCreate` 里 `setContentView`）**：
`Activity.setContentView → PhoneWindow.setContentView → installDecor() → generateDecor() new DecorView → generateLayout(mDecor)`（读主题、按 features 挑 `R.layout.screen_action_bar`/`screen_custom_title` 等基础布局、inflate 进 DecorView、取出 `R.id.content` 作为 `mContentParent`）→ `mLayoutInflater.inflate(layoutResID, mContentParent)` 把业务布局挂上去 → `cb.onContentChanged()`。此时只有一棵 View 树，没有任何 measure/layout/draw。

**阶段 B（`onResume` 之后）**：
`handleResumeActivity → performResumeActivity → onResume` → `makeVisible() → wm.addView(mDecor, attrs) → LocalWindowManager 补 token → WindowManagerImpl.addView(new ViewRootImpl) → root.setView() → requestLayout()` 触发 `performTraversals()`（measure/layout/draw），随后 `sWindowSession.addToDisplay(...)` 通知 WMS 真正"有窗口了"。

所以 **`onCreate` 里 `view.getMeasuredWidth()/getWidth()/getHeight()` 都是 0**，因为 measure 还没发生。要看尺寸只能用：

```java
view.post(() -> { int w = view.getMeasuredWidth(); });       // post 到消息队列尾部，traversal 之后执行
ViewTreeObserver vto = view.getViewTreeObserver();
vto.addOnPreDrawListener(...) / addOnGlobalLayoutListener(...);
```

inflate 内部细节：`Resources.getLayout → loadXmlResourceParser → mCachedXmlBlocks 环形缓存(默认4个) 命中直接 newParser，miss 则 mAssets.openXmlBlockAsset() 解析 AXML 生成 XmlBlock → block.newParser(id) 得到 XmlResourceParser`；真正建树在 `LayoutInflater.inflate(parser, root, attachToRoot)`，里面 `advanceToRootNode` → `createViewFromTag`（`Factory2` 的 `onCreateView` → 反射 new）→ `rInflate` 递归子标签。

### Q14：Dialog 为什么必须用 Activity 的 Context？PopupWindow 为什么可以不是？

**答**：Dialog 自己 `new Dialog(context, theme)` 时执行：

```java
mContext = new ContextThemeWrapper(context, theme);
mWindowManager = (WindowManager) context.getSystemService(Context.WINDOW_SERVICE);
Window w = PolicyManager.makeNewWindow(mContext);
mWindow = w; w.setCallback(this);
w.setWindowManager(mWindowManager, null, null);   // <== appToken 传 null！
```

注意 `setWindowManager` 第二个参数是 **appToken，Dialog 传的是 null**。Dialog 显示时走 `mWindowManager.addView(mDecor, l)`，但 `WindowManager` 是 Activity 的（LocalWindowManager），`mAppToken` 为 null，最终到 WMS 的 `addWindow` 时无法把窗口挂到某个 `AppWindowToken`（每个启动的 Activity 在 WMS 侧都有一个 `AppWindowToken`），`WindowManagerGlobal.addView` 返回 `ADD_BAD_APP_TOKEN`，`ViewRootImpl.setView` 就抛出 `WindowManager$BadTokenException: Unable to add window -- token null is not valid; is your activity running?`。

所以 Dialog 必须传 Activity（或者至少是"能拿到合法 window token 的 Context"）。

**PopupWindow 反而是子窗口**：它 `p.type = mWindowLayoutType`（默认 1000 = `FIRST_SUB_WINDOW`），`p.token = anchor.getWindowToken()`（实际是 `mAttachInfo.mWindowToken`），由 anchor 所在的窗口当父窗口，所以只要 anchor 是个已经 attach 的 View 即可，Context 来源不受限。但它依然需要 `Activity`（或任何有 `WINDOW_SERVICE` 且能拿到 token 的 Context），否则 `addView` 时 token 为 null 一样 BadToken。

**Toast 是例外**：Toast 用的是系统窗口 `TYPE_TOAST`（属 system window 段），`sWindowSession.addToDisplay` 时不需要 token，所以 `Toast.makeText(getApplicationContext(), ...)` 完全没问题——但它内部其实把 `TN` 对象通过 `INotificationManager.enqueueToast(pkg, tn, duration)` 交给 `NotificationManagerService`，再由 SF/WMS 侧显示，所以**不能自定义 Toast 的 View 布局（有 ` swallowing` 限制），且自定义 View 的 Toast 在 Android 11+ 系统会限制后台调用**。

### Q15：Surface 跨进程传的到底是什么？为什么不是传 buffer？

**答**：传的是 **`IGraphicBufferProducer`（GBP）这个 Binder 对象的引用**，不是像素。

- `Surface implements Parcelable`，`writeToParcel` 只写三样：`mName`（字符串）、`mIsSingleBuffered`（int）、然后 `nativeWriteToParcel(mNativeObject, dest)` 把 native 层的 `sp<Surface>` 里的 GBP 引用写进 Parcel。因为 GBP 本身是 Binder 接口，Parcel 里只是一个 `FlatBinderObject`（`BINDER_TYPE_HANDLE`），所以传得飞快（几微秒，几 KB 数据），跟屏幕分辨率完全无关。
- 真正的 buffer 在 **BufferQueue** 里。`Surface::lock()` → `dequeueBuffer(&out, &fence)`（通过 GBP 向 BufferQueue 要一块空闲 buffer）→ `backBuffer->lockAsync(GRALLOC_USAGE_SW_READ_OFTEN|SW_WRITE_OFTEN, bounds, &vaddr)` 拿到这段内存的虚拟地址 → `SkBitmap.setPixels(outBuffer.bits)` → `nativeCanvas->setBitmap(bitmap)` → 业务在 Canvas 上画 → `unlockCanvasAndPost → Surface::unlockAndPost → queueBuffer(mLockedBuffer, fd)` 把这块 buffer 交回 BufferQueue，SurfaceFlinger 那一侧（`acquireBuffer`）拿到后合成送屏。
- Surface 在系统侧被创建为 **`SurfaceControl`**（不是 Surface）。流程：`ViewRootImpl.relayoutWindow → mWindowSession.relayout(..., mSurfaceControl /*out 参数*/) → Session.relayout → WMS.relayoutWindow → createSurfaceControl → WindowSurfaceController.createSurfaceLocked → new SurfaceControl.Builder(win.makeSurface())...build() → nativeCreate → SurfaceComposerClient::createSurfaceChecked`，最后 `surfaceController.getSurfaceControl(outSurfaceControl)` 把内容拷回 App 的 `mSurface.copyFrom(mSurfaceControl)`。

一句话：**GBP 是 Surface 的灵魂，Surface 只是它的壳，SurfaceControl 是系统侧的另一半壳**。

### Q16：为什么 60Hz 下"掉帧"和"丢帧"是两回事？Choreographer 在其中扮演什么角色？

**答**：

- 屏幕刷新率 60Hz 意味着 **每 16.67ms 硬件发一次 Vsync**，SF 收到 sf-vsync 就合成上屏。但**不是每次都有新画面**——App 必须主动请求（发起重绘、向 SF 注册下一帧 vsync），下个 vsync 到了才真正绘制。
- **Jank（常误称"丢帧"）**：App 在 vsync 到来时还没把这一帧画完，SF 这次就没东西可合成，画面只能沿用上一帧内容，直到 App 在下一个 vsync 完成绘制。用户感知是"卡了一下"。
- 严格意义的"丢帧"是指 vsync 被完全错过、中间有整帧没渲染。

Choreographer 的作用是把 `View` 的渲染对齐到 Vsync：

1. `Choreographer` 内部有 `FrameDisplayEventReceiver`（继承 `DisplayEventReceiver`，native 侧注册了 vsync 回调），它收到 vsync 后 `onVsync` 发一个**异步消息**到主线程的 `MessageQueue`（用同步屏障放行，保证 UI 刷新消息能插队到普通消息前面）；
2. `doFrame()` 里按固定顺序执行三类 callback：`mInputCallback`（输入）→ `mBeforeTraversalCallback` → `mAnimationCallback`（动画）→ `mViewTraversalCallback`（`ViewRootImpl.traversals`，即 `performTraversals`）→ `mAfterTraversalCallback` → `mPostFrameCallback`；
3. `ViewRootImpl.performTraversals()` 里调用 `relayoutWindow`（和 WMS 交互拿 frame/inset）→ `performMeasure/layout/draw` → `draw()` 里 `mSurface.lockCanvas` / `mView.draw(canvas)` / `unlockCanvasAndPost`。

所以 `onDraw` 之后屏幕不会立刻刷新，要等下一个 vsync；同理"在快到刷新时才调 `invalidate()`"也不一定会丢帧，因为 invalidate 本身只是打个脏标记 + 请求下一次 traversal，**真正决定会不会 Jank 的是这一帧 traversal 的执行时长**。

### Q17：Binder 服务端怎么给自己的服务做权限校验？`onBind` 和 `onTransact` 两个落点该怎么选？

**答**：两个落点，粒度不同：

**`Service.onBind` 落点**——只在绑定成功时校验一次：

```java
@Override public IBinder onBind(Intent intent) {
    if (checkCallingOrSelfPermission("com.ztiany.permission.BOOK") == PackageManager.PERMISSION_DENIED) {
        Log.d(TAG, "PERMISSION_DENIED");
        return null;                  // 返回 null，bindService 的 onServiceConnected 收不到IBinder
    }
    return new BookManager();
}
```
优点：简单、不 impacting 性能；缺点：只挡住"连上"，之后任意客户端（若 service 是 exported 的）一旦拿到这个 Binder 就能调用全部方法——所以这个落点只适合"整条服务都不许别人用"的场景。

**`Binder.onTransact` 落点**——每次 transact 都校验：

```java
@Override public boolean onTransact(int code, Parcel data, Parcel reply, int flags) throws RemoteException {
    if (checkCallingOrSelfPermission("com.ztiany.permission.BOOK") == PackageManager.PERMISSION_DENIED) { return false; }
    String[] packages = getPackageManager().getPackagesForUid(getCallingUid());
    if (packages != null && packages.length > 0 && !packages[0].startsWith("com.ztiany")) { return false; }
    return super.onTransact(code, data, reply, flags);   // 返回 false -> 客户端抛 RemoteException
}
```
注意 `getCallingUid()` 在这里是**调用方进程**的 uid，`getPackagesForUid` 可能返回多个包（share uid），所以要全量检查而不是只看 `packages[0]`。返回 `false` 会让客户端收到 `RemoteException`。

第三种是 **SELinux**：native 服务在 `svc_can_register` / `svc_can_find` 里做 `selinux_check_access`，Java 系统服务在 ` SELinux` policy 里声明 `allow <domain> servicemanager:service_manager { add find };`。

还有第四种组合技：`clearCallingIdentity()` / `restoreCallingIdentity()`——**先在 onTransact 里校验完，再清掉调用方身份去调用系统 API**，避免"校验绕过"或"用调用方身份触发不该触发的副作用"（典型如 `ActivityManager` 内部把权限检查与业务操作分离）。

### Q18：客户端怎么知道 Binder 服务端死了？两种重连方案怎么选？

**答**：靠 `IBinder.DeathRecipient` + `linkToDeath`：

```java
service.linkToDeath(mDeathRecipient, 0);      // flags 恒为 0

private final IBinder.DeathRecipient mDeathRecipient = new IBinder.DeathRecipient() {
    @Override public void binderDied() {
        // 注意：binderDied 运行在 Binder 线程池线程，不是主线程
        if (mIBookManager == null) { return; }
        mIBookManager.asBinder().unlinkToDeath(mDeathRecipient, 0);
        mIBookManager = null;
        bindService(null);                      // 重连
    }
};
```
注意三点：`binderDied()` **运行在 Binder 线程池**，不能做 UI 操作；必须 `unlinkToDeath` 解绑旧的再置 null，否则循环中反复注册；`unregisterListener` 也要在重连后重做。

两种重连方式：
1. **死亡通知重连（推荐）**：`linkToDeath` → `binderDied()` → 重新 `bindService`。可控、不 polling、能精确知道"哪次连接死的"。
2. **死亡后重新 getService**：对系统服务，`ServiceManager.getService(name)` 或 `Context.getSystemService` 拿新代理；但 Java 层的 `SystemServiceRegistry` 有静态缓存 `sCache`，服务"被杀"后缓存里的代理可能还指向旧 handle，需要 `ServiceManager.removeService(name)` 或依赖 `getService` 内部的重新 query（SF 的 `ComposerService::connectLocked` 里 `getService` 失败就 `usleep(250000)` 重试的经典做法就是这个思路）。

另外补充：**`RemoteCallbackList` 会自动清理死掉的客户端**（以 `IBinder` 为 key，客户端进程死亡时 `binderDied` 回调触发 `mCallbacks.remove(binder)`），所以它比 `ArrayList<IListener>` 安全得多——后者会永久持有客户端引用造成泄漏，而且跨进程传过来的 Listener 已经是反序列化出的"另一个对象"，`remove` 根本删不掉。

### Q19：ServiceManager 的 `svclist` 为什么用链表？`critical` + 一长串 `onrestart` 意味着什么？

**答**：`svclist` 是 `struct svcinfo *` 的单向链表（每个 `svcinfo` 有 `next` 指针，用 `malloc(sizeof(*si) + (len+1)*sizeof(uint16_t))` 一次性分配"头 + 名字字符数组"压成一个内存块）。选链表而不是哈希表的原因：

- 服务总数很有限（几十个），线性查找完全够；
- 每个服务的名字长度不同，链表节点按需 `malloc`，不需要像数组那样预估容量；
- `find_svc` 是 O(n)，但 `do_add_service` / `do_find_service` 都在这上面加 SELinux 检查，n 小到可以忽略。

`critical` + 长长一串 `onrestart` 的含义：**servicemanager 是"关键服务（key service）"**。`service` 声明里写 `critical` 后，一旦它退出（无论什么原因），init 会立刻重启它；而 `onrestart restart xxx` 列出来的那批进程（zygote、surfaceflinger、audioserver、media、cameraserver、inputflinger、drm、keystore、gatekeeperd、thermalservice、healthd...）会**被连带重启**。

这带来两个面试常问的推论：
1. **不能随便 `kill` servicemanager 进程**——会拖垮整台设备的图形/相机/音频栈，看起来像"软砖"；
2. **这也解释了为什么 servicemanager 必须是第一个启动的 native 服务**，并且 `ProcessState::getContextObject` 拿不到就 `sleep(1)` 重试（`defaultServiceManager` 的 while 循环）——系统服务和 SM 是"同时启动"的，没有顺序保证。

### Q20：ContentProvider 在什么时候被创建？`query` 为什么会在主线程跑？

**答**：Provider 的创建挂在 **`ActivityThread.handleBindApplication`** 阶段——在 `makeApplication`（调 `Application.onCreate`）之后、创建第一个 Activity 之前，通过 `installContentProviders(app, providers)` 完成：

```java
// ActivityThread.installProvider 里
localProvider = packageInfo.getAppFactory().instantiateProvider(cl, info.name);
provider = localProvider.getIContentProvider();
localProvider.attachInfo(c, info);        // <== ContentProvider.onCreate() 在这一行被调用
```

`query/insert/update/delete` 默认**也跑在主线程**，因为它们是 `IContentProvider` 的 Binder 调用，Binder 线程池默认只有 16 个线程且 Binder 调用默认同步阻塞回主线程结果；`ContentResolver.query` 内部有 ` Wants` 判断但没有自动切换线程。所以**自己写的 ContentProvider 里做耗时查询必须自己开线程**（`androidx.room` 的 `ContentProvider` 实现会走后台执行器；自己写的话要在 `query` 里 `CursorLoader`/`Executor`/`Coroutine`）。

另外三个必须知道的：

1. **同一进程的 Provider 与调用方是同进程调用**（`mProviderMap` 命中，走 `mLocalProviders`，没有 Binder 开销），但 `query` 仍然在主线程线程身份回调——所以本进程 Provider 的慢查询一样 ANR。
2. **多进程会造出多份静态变量实例**：`android:process=":remote"` 的 Provider 在另一个进程里，进程内 static 状态互不可见，跨进程共享只能靠真正的存储（SQLite/文件/`Bundle`）。
3. **`android:multiprocess="true"` 或进程名相同 → 同进程模式**：AMS 的 `ContentProviderRecord.canRunHere(app)` 返回 true 时 `holder.provider = null` 直接返回，客户端**在自己进程 new 一份 Provider 实例**，省掉一次 Binder；这也意味着同一份 Provider 代码在两个进程里各有一份。

### Q21：Messenger 的 `replyTo` 为什么能实现双向通信？有什么限制？

**答**：`Messenger` 底层就是 AIDL——`IMessenger.aidl` 只定义了一个方法 `void send(Message msg)`。两端各自持有一个 `Messenger`：

- `new Messenger(Handler target)` → `mTarget = target.getIMessenger()`，这会从 Handler 里拿到 `mMessenger`（`IMessenger.Stub` 的Binder 实体）；
- `new Messenger(IBinder target)` → `mTarget = IMessenger.Stub.asInterface(target)`，包装的是对端的 Binder 代理。

Server 的 `onBind` 返回 `mMessenger.getBinder()`（Binder 实体）；Client 在 `onServiceConnected` 里 `new Messenger(service)` 得到代理并发消息。若 Client 在 Message 上设了 `msg.replyTo = mClientMessenger`（Client 自己的 Binder 实体），Server 侧 `msg.replyTo` 就拿到了 Client 的 `IMessenger.Stub` 代理，于是 Server 可以 `msg.replyTo.send(...)` 回写给 Client 的 Handler。这就是双向通信的全部秘密——**本质就是"把对端的 Binder 实体塞进 Message 里带回对端"**。

限制：

1. `Message.replyTo` **只能赋值一次**，第二次赋值抛 `IllegalStateException`，所以只支持点对点，不支持"一个服务端广播给多个客户端"；
2. `Message.obj` 只能是 **Android 系统定义的 `Parcelable`**，自定义对象要塞 `Bundle`（`bundle.putParcelable`），自定义 `Parcelable` 也可以但要保证两端的 `CREATOR` 一致；
3. 所有消息在 Server 侧 **串行排队**（因为最终走到 Handler 的 MessageQueue），所以 `Messenger` 天然串行安全，但吞吐量低——高并发/大批量请求要上 AIDL；
4. `Messenger` 传的数据量大（Message 有大小限制，Binder 事务 1MB 的限制照样生效），不适合传大 Bitmap/大文件。

### Q22：Loader 为什么在屏幕旋转后不会重新查询？`LoaderManager` 和 `HostCallbacks` 是什么关系？

**答**：`LoaderManagerImpl` 由 `FragmentHostCallback`（更准确说 `FragmentController` → `HostCallbacks extends FragmentHostCallback`）持有，`Activity.getLoaderManager()` → `mFragments.getLoaderManager()`。

`FragmentHostCallback` 里有两个字段：

```java
private ArrayMap<String, LoaderManager> mAllLoaderManagers;   // key：Activity 是 "(root)"，Fragment 是 Fragment 的 who
private LoaderManagerImpl mLoaderManager;
```

旋转时 Activity 被销毁，但 **`LoaderManagerImpl`（含它内部的 `SparseArray<LoaderInfo> mLoaders`）和 `mLoaders` 里保存的 `LoaderInfo`（`mLoader`、`mData`、`mHaveData`、`mDeliveredData`）是由 `NonConfigurationInstances`（`onRetainNonConfigurationInstance`）跨配置变更保留下来的**。所以新 Activity 的 `getLoaderManager()` 拿到的是"同一个 Loader 身份"（`LoaderManager{b33365 ...}` 后面的 hash 不变），`initLoader(1, ...)` 在 `LoaderInfo.mHaveData == true` 时**直接 `deliverResult(mData)` 走到 `onLoadFinished`，完全不会再调 `onCreateLoader`**——也就不会重新查数据库。

只有这两种情况才会 `onLoaderReset()` + 重新加载：
1. 主动调 `restartLoader(id, args, cb)`（显式要求重查）；
2. 宿主 Activity/Fragment **真正销毁**（`LoaderManagerImpl.doDestroy()`）或者内部数据被 `onContentChanged()` 标记过期（`CursorLoader` 靠 `ContentObserver` 观察到数据变化时调 `onContentChanged`，下一次 `onStartLoading` 因 `takeContentChanged()` 返回 true 而 `forceLoad()`）。

`CursorLoader` 的特殊之处：它内部持有 `ContentObserver`（ observer 观察数据源 URI 的 `notifyForDescendants`），数据变化自动重查；而 `AsyncTaskLoader` 的子类**必须自己实现内容监听**（比如源文档里 `AppLoader` 自己挂 `ACTION_PACKAGE_ADDED/REMOVED/CHANGED` 广播，收到后调 `mLoader.onContentChanged()`）。

现实建议：`Loader` / `CursorLoader` 官方已废弃（API 28），今天用 **`ViewModel`（存 state，配置变更存活）+ `LiveData`/`StateFlow` + 协程** 能达到同样甚至更好的效果；但面试问到"为什么旋转不丢数据"时，说清 `LoaderManagerImpl + SparseArray + NonConfigurationInstances + mRetaining` 这套机制仍然加分。

### Q23：Activity 的 `mToken`、Window 的 `mAppToken`、`LayoutParams.token`、`View.AttachInfo` 的三个 token 分别是什么？

**答**：这套 token 体系是 Framework 里最容易绕晕的地方，四个"token"指向的东西不完全一样：

| 位置 | 字段 | 指向 | 用途 |
| --- | --- | --- | --- |
| Activity | `mToken` | `ActivityRecord` 的 Binder（AMS 侧状态锚） | `Activity.attach(appContext, ..., r.token, ...)` 传进来 |
| Window | `mAppToken` | **与 Activity.mToken 同一个对象**（Dialog 时为 null） | `setWindowManager(wm, mToken, appName, ...)` 存进 Window |
| `LayoutParams.token` | 应用层填 | 应用窗口：初始为 `mAppToken`，`addView` 时被 ViewRoot 的 `W` 覆盖；子窗口：父窗口的 `W`；系统窗口：`null` | 告诉 WMS 这个窗口挂在哪 |
| `View.AttachInfo.mWindowToken` | 客户端 View 树 | `W`（`mWindow.asBinder()`） | 客户端内部标识 |
| `View.AttachInfo.mPanelParentWindowToken` | 客户端 View 树 | 子窗口时为父窗口的 `mWindowToken`（与 `mWindowToken` 互斥） | WMS 理解的父子关系 |
| `View.AttachInfo.mWindow` | 客户端 | `mWindow.asBinder()` | 事件/绘制回传 |

赋值过程：`ViewRootImpl.setView` 里 `mAttachInfo = new View.AttachInfo(sWindowSession, mWindow, this, this)`；子窗口在 `WindowManagerImpl.addView` 里先遍历 `mViews`/`mRoots` 找到 `mRoots[i].mWindow.asBinder() == wparams.token` 的那个 view 作为 `panelParentView`，再在 `setView` 里 `mAttachInfo.mPanelParentWindowToken = panelParentView.getApplicationWindowToken()`。

WMS 侧对客户端一视同仁（不在乎你是 Activity 还是 Dialog），它只保存父子关系并据此调整 layer 顺序、分发输入事件；输入事件通过 `W`（Binder）回到客户端，再由 `ViewRootImpl` 的 `dispatchInputEvent` 派发给 View 树。

### Q24：一次 `fork()` 为什么返回两次？Zygote 怎么区分父子进程？

**答**：`fork()` 调用一次、返回两次是 Linux 的经典语义——内核在复制进程表项后，把 0 返回给子进程、把子进程的 pid 返回给父进程（子进程从 `fork()` 返回处接着往下跑）。

Zygote 的应对是立刻用 pid 分流：

```java
// ZygoteConnection.processOneCommand
pid = Zygote.forkAndSpecialize(parsedArgs.mUid, parsedArgs.mGid, ...);
try {
    if (pid == 0) {
        // 子进程
        zygoteServer.setForkChild();
        zygoteServer.closeServerSocket();     // 子进程不能继续监听 socket，否则两个进程抢连接
        IoUtils.closeQuietly(serverPipeFd); serverPipeFd = null;
        return handleChildProc(parsedArgs, descriptors, childPipeFd, parsedArgs.mStartChildZygote);
    } else {
        // 父进程（Zygote）：记录 pid -> 发回去、把 pid 写回 socket、notify 等待方
        handleParentProc(pid, descriptors, serverPipeFd);
        return null;
    }
} finally {
    // 父进程要关掉 childPipeFd，避免 fd 泄漏
}
```

区分依据就是 `pid == 0` / `pid > 0` / `pid < 0`（`<0` 表示 fork 失败）。

子进程继续走 `handleChildProc → ZygoteInit.childZygoteInit → RuntimeInit.findStaticMain(args.startClass, args.startArgs, classLoader)`，它把反射出来的 `Method`（`ActivityThread.main`）和参数包进 `MethodAndArgsCaller` 这个 Runnable 返回；最后在 `ZygoteInit.main` 里 `caller = zygoteServer.runSelectLoop(abiList); ... caller.run();` 才真正执行 `ActivityThread.main(args)`。

不直接反射调用 `main()` 而要绕一圈包成 Runnable 再"抛回 `ZygoteInit.main`"再执行，目的是让**子进程的 Java 调用栈上出现 `ZygoteInit.main`**，方便调试和日志追溯（这也是为什么 Debugger 里能看到 Zygote 帧）。

另外两个必须做的收尾：子进程 `closeServerSocket()`（不然父子两个进程都监听同一个 socket）、`fork` 要小心**锁的复制**（`fork` 会复制内存但不会复制锁状态，所以 Zygote 用 `setForkChild()` 之类的同步避免死锁）。

### Q25：SystemServer 里那么多系统服务，它们跑在哪些线程？为什么不全跑在 Binder 线程？

**答**：`SystemServer.run()` 启动的是 `system_server` 这个进程，它里面至少有四类线程：

| 线程 | 来源 | 用途 |
| --- | --- | --- |
| **主线程**（`main`，也叫 `UIThread`） | `SystemServer.main → run()` | 执行启动序列、`systemReady()`、部分回调 |
| **Binder 线程池** | 默认最多 16（`BinderInternal.setMaxThreads`） | 所有 Binder 请求的入口 |
| `DisplayThread` | `SystemServer` 创建，优先级最高 | 短事务，窗口/显示相关（把 WMS/IMS 的调用排 here） |
| `FgThread` | `SystemServer` 创建 | 前台优先级的事务（`ActivityManagerService` 大量逻辑） |
| `IoThread` | `SystemServer` 创建 | IO（PMS、assets、DRM） |
| 各自独立 | native 服务 | `surfaceflinger`、`sensorservice`、`cameraserver`、`mediaserver` 各自是独立进程/线程 |

为什么不全跑 Binder 线程：
1. **Binder 线程是共享稀缺资源**：默认 16 个，被所有客户端的同步请求瓜分。一个服务在 binder 线程里做 1s 的阻塞（比如等锁、IO），16 个并发客户端就能把整个 system_server 的 Binder 吞吐打满，其它系统服务全部被拖死；
2. **Binder 调用是同步阻塞的**，客户端要等服务端返回，服务端堵住 = 客户端堵住 = 用户感知 ANR；
3. 但也不能全跑私有工作线程：**跨服务调用需要"同步等待"且需要优先级语义**，Framework 用 `DisplayThread`（UI 相关，最高优先）/ `FgThread`（前台事务）/ `IoThread`（IO）三档共享线程，既能隔离慢任务，又保留了可控的优先级与"可同步 await"能力。

取舍原则：
- 需要 UI/窗口/输入的短事务 → `DisplayThread.join()`；
- 前台、需要跟用户交互对齐的 → `FgThread`；
- 明显 IO 密集、可延后的 → `IoThread`；
- 长时间、可中断的后台任务 → 自己起线程或 `ThreadPoolExecutor`，且要考虑 ` android.os.Process.setThreadPriority()`。

### Q26：一个 App 里到底有多少个 Context？怎么排查 Context 泄漏？

**答**：数量公式是：**Application(1) + 每个已创建的 Activity(1) + 每个已创建的 Service(1)**，再加上一些"辅助 Context"：

- `Activity` → `ContextThemeWrapper`（壳）+ `ContextImpl`（核）
- `Service` / `Application` → `ContextWrapper`（壳）+ `ContextImpl`（核）
- Dialog / ContextMenu → 额外包一层 `ContextThemeWrapper`
- `Context.createPackageContext(pkg, CONTEXT_INCLUDE_CODE)` 会再产出一份独立的 `ContextImpl`
- `createConfigurationContext` / `createDeviceProtectedStorageContext` 也会产出新的 ContextImpl
- `Context.createContextForSplit(splitName)`（split APK）会产出 split ContextImpl

所以"一个 App 有几个 Context"没有固定答案，取决于同进程内创建过多少组件；但常驻的只有 `Application` 那一个。

排查泄漏的办法：

1. **Matrix / LeakCanary** 的 `AndroidExcludedRefs` 里专门定义了 Context 相关的可疑引用链（`ContextWrapper → mBase`、Activity 泄漏）；
2. ` adb shell dumpsys meminfo <pkg>` 看 `Activities` / `Views` / `Contexts` 数量，`dumpsys activity activities | grep mFocusedActivity` 看前台 Activity；如果多次进出页面后 `Activities` 不归零 = 泄漏；
3. **`StrictMode.setVmPolicy` 打开 `detectActivityLeaks()`**，泄漏的 Activity 被 GC 时会在 logcat 里打印 `StrictMode: exiting main thread got an uncaught exception ... activity leak`；
4. 静态代码扫描：找出 `static` 字段/单例/监听器注册里持有 `Activity`/`View` 的地方，尤其是 `Handler` 延迟消息、`Thread`、`BroadcastReceiver`、`SensorEventListener`、`ContentObserver` 这五类"注册了不反注册"的重灾区。

修复原则：长生命周期的地方一律用 `context.getApplicationContext()`；`Handler` 用静态内部类 + `WeakReference`；回调注册在 `onDestroy`/`onStop` 成对反注册。

### Q27：open 一个 AIDL 接口的 Binder 只注册在 ServiceManager 里，为什么 `bindService` 能拿到它？两条路有什么区别？

**答**：这是两条完全独立的发现路径：

**路径 A：系统服务（system_server / native）**——**必须**先 `ServiceManager.addService(name, binder)`，其它进程拿 `ServiceManager.getService(name)`（或 `defaultServiceManager()`）拿到 `handle=0` 的那条 Binder 之后 `getService` 查表返回目标 handle 的代理。这条路径经过 SM 的 `svc_can_find` SELinux 检查，且 SM 在 SM 进程里注册了死亡通知（`linkToDeath`），服务死了 SM 会摘除条目。

**路径 B：应用服务（App 自己的 Service）**——**压根不经过 ServiceManager**。`bindService` 走的是 `ActivityManagerService.bindService → generateServiceDependenciesLocked → realStartServiceLocked → ApplicationThread.scheduleCreateService / scheduleBindService`，由 App 进程的 `ActivityThread` 回调 `Service.onBind()`，客户端在 `ServiceConnection.onServiceConnected(ComponentName, IBinder)` 里拿到的是**这个 `IBinder` 实体的代理**——AMS 只是个"搬运工"，它不需要知道这个 Binder 叫什么名字、注册在哪里。

区别表：

| 维度 | 系统服务（SM 注册） | 应用 Service（bindService） |
| --- | --- | --- |
| 注册方式 | `ServiceManager.addService(name, binder)` | `onBind()` 返回 Binder，**无名字注册** |
| 发现方式 | `ServiceManager.getService(name)` / `getSystemService` | `bindService` / `startService` 的 Intent 解析（靠 PMS 查 `ActivityService`） |
| 生命周期 | 随 system_server / native 进程 | 随 App 进程，可被 AMS 杀掉重建 |
| 位置 | native C++ 或 Java 系统服务 | 你的 APP 进程 |
| 安全 | SELinux + `svc_can_find` | 靠 `exported` + Intent filter + 权限 |

反过来问："**怎么添加一个系统服务**"（Framework 岗高频）：
1. 时机：在 `SystemServer` 启动阶段（分批：`BootstrapServices` → `CoreServices` → `OtherServices`）；
2. 服务端：起 binder 线程（`BinderInternal`/`ProcessState` 启动）→ 起一个工作线程（`DisplayThread/FgThread/IoThread` 或自己 new）→ `ServiceManager.addService(name, new XXXService())`；
3. 应用端：`Context.getSystemService` 从 `SystemServiceRegistry` 的 `sCache` 取（系统服务会预先 `registerService` 并缓存），或 `ServiceManager.getService` + `IServiceManager.asInterface`。

### Q28：Android 的"资源"从 aapt 编译到运行时被读到，中间经历了什么？

**答**：一次完整的资源访问链路：

**编译期（aapt2）**
1. `aapt2 compile`：把 `res/values/*.xml` 编译成 `compiled_resource_entries`（`.flat`），`res/layout/*.xml` 编译成**二进制 AXML**（标签名/属性名变成 ResStringPool 里的索引，数值直接内联），图片转成压缩后二进制；
2. `aapt2 link`：把所有 `.flat` 汇总成 **`resources.arsc`**（ResTable：全局字符串池 + 类型字符串池 + 一堆 `ResTable_typeSpec`/`ResTable_type` 条目，包含每种配置的 variant）+ 生成 `R.java`（`int` 常量 = `0xPPTTEEEE`，P=packageId, TT=typeId, EEEE=entryId）+ `AndroidManifest.xml` 也二进制化成 AXML。

**安装期（PMS）**
- `PackageManagerService` 解析 `AndroidManifest.xml`（AXML 反序列化）得到 `PackageParser.Package`，把 `res/` 目录 extract 到 `/data/app/**/...`，并给每个 Apk 分配 asset path。

**运行期（App 进程）**
1. `AssetManager.addAssetPath("/data/app/.../base.apk")` → native `nativeAddAssetPath` → 创建 `ApkAssets`（内部 mmap 了 `resources.arsc` 和 `assets/`），加入 `mApkAssets[]`；
2. 构造 `Resources`（持有 `mResourcesImpl` → `AssetManager`）；
3. `getResources().getString(id)`：
   - `ResourcesImpl.getValue(id, outValue, resolveRefs)` → `AssetManager.getResourceValue` → `nativeGetResourceValue(...)` 在 `android_util_AssetManager.cpp` 里解析 `ResTable`；
   - 若结果是引用（`TYPE_REFERENCE`）要二次 `resolveReference`；最终得到 `TypedValue{type=TYPE_STRING, data=index, string=resStringPool[index]}`；
4. `getIdentifier(name, type, pkg)`：先算 hash 查 `ResTable_map_entry` 的 key 索引，再拼 `0xPPTTEEEE`，这就是 R.java 常量的由来。

**布局 inflate 特别链路**（第十节展开）：`res.getLayout(id) → loadXmlResourceParser → ResourcesImpl.loadXmlResourceParser → mCachedXmlBlocks 环形缓存(默认 4 个) 命中直接 block.newParser(id)，miss 则 mAssets.openXmlBlockAsset(cookie, file) 生成 XmlBlock → block.newParser(id)`，得到 `XmlResourceParser`（`XmlBlock`（native，已经把 AXML 解析成 `ResXMLTree`）的 `.newParser()` 返回一个轻量解析器）。这就是为什么重复 inflate 同一布局性能很好——**AXML 已经在 native 里缓存了，不需要每次做 XML 解析**。

---

> **本文档的边界**：04/05/06 已经把 init/Zygote/SystemServer/AMS 启动、Binder 驱动与 AIDL、Handler/Looper/MessageQueue/同步屏障/IdleHandler 讲透，本文档刻意不重复这些内容，只做补集。
> 源目录 `08-Framework源码/` 中的配图大多是外链 URL（`https://img-blog.csdnimg.cn/...`、`https://cdn.qiniu.kailaisii.com/...`）或相对路径（`..\images\...`、`index_files/*.png`），**正文中已经把每张图承载的结论用文字重新描述**，因此即使源目录丢失，知识仍然完整；但源目录本身仍在（未做任何改动），涉及"纯图片承载"的内容建议保留源目录。

---

## 面试追问补充：19-Framework源码散点与冷门机制

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：19-Framework源码散点与冷门机制 的核心抽象是什么，边界在哪里？**  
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

