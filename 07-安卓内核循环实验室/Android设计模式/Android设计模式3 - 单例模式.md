原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483901&idx=1&sn=80c5f679d731cfa0cb048ea4a2b5fb8f&chksm=c3d6b4b8f4a13dae552732130edbda8bce08443f476b5fb44d864cf5ad14a649da603243300d

# Android设计模式3 - 单例模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-02 12:20

![封面图](Android设计模式3_-_单例模式_img_02.jpg)


## 生活故事引入

想象一家公司的**财务公章**。如果公司里每个员工发工资、报销或签合同的时候，都自己去刻一枚新公章，不仅会造成巨大的资源浪费，更可怕的是盖出来的公章花样百出，公司管理立马陷入瘫痪。

因此，全公司只能有一枚**权威的公章**，专人保管在行政部门的保险柜里。所有人需要盖章时，都必须去同一个窗口申请获取这同一枚公章。

这就是 **单例模式（Singleton Pattern）**：**保证全系统运行期间某类只有一个独苗实例，大家都通过统一入口找到它。**

## 一张图秒懂模式

单例模式的核心在于 **私有化构造函数**，杜绝外部随意 `new` 对象，并提供一个 **静态方法** 返回全局唯一的实例 。

![image](Android设计模式3_-_单例模式_img_01.png)

单例模式

核心三要素：

```
- 私有构造器（别人没法new你）。
- 静态实例引用（自己保管自己的唯一实例）。
- 全局访问点（静态getInstance()方法）。
```

在实际应用中，单例模式主要有 6 种落地写法：

| 写法类型 | 核心特点 | 适用场景 |
| --- | --- | --- |
| 1. 饿汉式 | 类加载即初始化，线程安全 | 构造简单、占用内存小 |
| 2. 懒汉式 | 延迟加载，加锁锁住整个方法 | 性能开销大，一般不推荐 |
| 3. DCL双重锁 | 延迟加载 + 双重校验 + volatile | 兼顾线程安全与高性能 |
| 4. 静态内部类 | 利用类加载机制实现懒加载 | 代码优雅，极其推荐 |
| 5. 枚举单例 | 天生防反射与反序列化破坏 | 防安全漏洞的最佳选择 |
| 6. 容器管理 | Map 容器统一注册管理多单例 | Android 系统服务管理 |

## Android Framework 真实案例

在 **Android**中，当你写下 `LayoutInflater.from(context)` 来加载布局文件，或者通过 `context.getSystemService(Context.AUDIO_SERVICE)` 获取音量控制器时，背后运行的就是 Android 框架极其经典的“容器集中管理单例模式”。

在 Android系统中，存在上百种系统服务（如 `WindowManager`、`ActivityManager`、`JobScheduler`），如果每个组件都去重新创建一套服务实例，手机内存会瞬间爆满。

因此，通过 `SystemServiceRegistry` 将这些系统服务单例统一注册在一个全局的 `ArrayMap` 容器中，结合带索引缓存的 `ServiceFetcher`，实现了“按需延迟创建 + 全局单例复用” 。

## Framework 源码解析

让我们直接剖析源码中的 `SystemServiceRegistry` 与 `ContextImpl`，看看这套“容器化单例”是如何精妙运转的。

`LayoutInflater.from(context)` 在 Android 框架中体现的是单例模式的一个经典变体——**“容器单例模式”（Singleton Registry / 服务定位器单例）**。

与常见的“静态变量双重检查锁（DCL）单例”不同，Android 系统并没有为 `LayoutInflater` 维护一个全局唯一的静态变量，而是将它作为**系统服务（System Service）****注册到系统服务容器中。在****同一个 `Context`（如同一个 Activity）的生命周期范围内**，通过 `LayoutInflater.from(context)` 获得的永远是**同一个缓存实例**。

下面我们按照“传统实现 ➔ 模式源码 ➔ 客户端调用”三步法来深度剖析其背后的设计机制。

### ❌传统源码实现方式（不使用单例）

假设系统没有提供 `LayoutInflater.from(context)` 的单例获取机制，开发者每次加载布局（如在 `RecyclerView` 的 `onCreateViewHolder` 或 `ListView` 的 `getView` 中）都需要手动通过构造函数去 `new` 一个具体的解析器：

```
// 传统非单例方式：每次 inflate 都手动 new 一个 PhoneLayoutInflater
public View getView(int position, View convertView, ViewGroup parent) {
    if (convertView == null) {
        // 每次都需要实例化一个 PhoneLayoutInflater
        LayoutInflater inflater = new PhoneLayoutInflater(context); 
        convertView = inflater.inflate(R.layout.item_user, parent, false);
    }
    return convertView;
}
```

- **痛点剖析**：

1. **内存与 GC 压力剧增**：`LayoutInflater` 内部持有 `Context`、`Factory2`（用于把 XML 标签反射替换为 `AppCompat` 控件，如 `<Button>` 替换为 `<AppCompatButton>`）以及解析缓存。频繁 `new` 会产生大量短期重复对象，极易引发内存抖动（Memory Churn）与 GC 卡顿。
2. **上下文状态（Theme/Factory）丢失**：直接 `new` 出来的解析器没有绑定当前 Activity 的主题（Theme）和拦截器（Factory2）。这会导致解析出来的 View 样式缺失（例如按钮主题颜色变默认灰色、自定义 View 属性不生效等）。

### ✅ 设计模式源码实现（容器单例模式）

Android 框架通过 `SystemServiceRegistry`（服务注册表）和 `ContextImpl`（上下文实现类）共同实现了**容器单例管理**。

#### 1. 单例注册中心：`SystemServiceRegistry.java`

在`SystemServiceRegistry` 类加载时，静态代码块会把所有系统服务对应的 `ServiceFetcher` 注册到静态容器中：

```
// android.app.SystemServiceRegistry.java
@UiContext
final class SystemServiceRegistry {

    // 容器集中管理：Key 为服务名称，Value 为 Fetcher 抽象
    private static final Map<String, ServiceFetcher<?>> SYSTEM_SERVICE_FETCHERS =
            new ArrayMap<>();

    static {
        // ... 注册各类服务 ...

        // 注册 LayoutInflater，使用 CachedServiceFetcher 实现单例缓存
        registerService(Context.LAYOUT_INFLATER_SERVICE, LayoutInflater.class,
                new CachedServiceFetcher<LayoutInflater>() {
            @Override
            public LayoutInflater createService(ContextImpl ctx) {
                // 仅在首次调用时创建 PhoneLayoutInflater 对象
                return new PhoneLayoutInflater(ctx);
            }});

        // ... 注册其他系统服务 ...
    }

    /**
     * 根据服务名从 Map 容器中取出 Fetcher 并获得单例
     */
    public static Object getSystemService(ContextImpl ctx, String name) {
        ServiceFetcher<?> fetcher = SYSTEM_SERVICE_FETCHERS.get(name);
        return fetcher != null ? fetcher.getService(ctx) : null;
    }
}
```

#### 2. 客户端调用入口：`LayoutInflater.from(context)`

在`LayoutInflater.java` 中：

```
// android.view.LayoutInflater.java

@NonNull
public static LayoutInflater from(@NonNull Context context) {
    // 转发给 contextImpl 去检索全局服务
    LayoutInflater LayoutInflater =
    (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
    if (LayoutInflater == null) {
        throw new AssertionError("LayoutInflater not found.");
    }
    return LayoutInflater;
}
```

#### 3. 带缓存的单例生成器：`CachedServiceFetcher`

为了避免每次都查 Map 或者重复 `new` 对象，Android在 `CachedServiceFetcher` 中采用了 **数组索引 + 加锁缓存** 的设计：

```
// android.app.SystemServiceRegistry.java 

abstract static class CachedServiceFetcher<T> implements ServiceFetcher<T> {
    private final int mCacheIndex; // 对应的缓存数组索引

    @Override
    @SuppressWarnings("unchecked")
    public final T getService(ContextImpl ctx) {
        // 每一个 ContextImpl 内部都维护了一个 Object[] mServiceCache 数组
        final Object[] cache = ctx.mServiceCache;
        synchronized (cache) {
            Object service = cache[mCacheIndex];
            if (service == null) {
                // 缓存未命中（第一次请求）：调用抽象方法创建单例
                service = createService(ctx);
                // 写入当前 Context 的 service 缓存池，保证后续直接复用
                cache[mCacheIndex] = service;
            }
            return (T) service;
        }
    }

    public abstract T createService(ContextImpl ctx);
}
```

## 调用流程图

```
开发者代码
   │
   ├─► 1. LayoutInflater.from(context)
   │      │
   │      └─► 2. ContextImpl.getSystemService(Context.LAYOUT_INFLATER_SERVICE)
   │             │
   │             └─► 3. SystemServiceRegistry.getSystemService(ctx, name)
   │                    │
   │                    ├─► 在 SYSTEM_SERVICE_FETCHERS (ArrayMap) 中找到对应的 CachedServiceFetcher
   │                    │
   │                    └─► 4. CachedServiceFetcher.getService(ctx)
   │                           │
   │                           ├──► 检查 ctx.mServiceCache[mCacheIndex]
   │                           │
   │                           ├──► 缓存存在？ ─────► 5a. 直接返回已有的单例对象
   │                           │
   │                           └──► 缓存为空？ ─────► 5b. 执行 createService() 创建并写入 mServiceCache
```

## 为什么这样设计

1. **极其高效的内存开销与性能** 系统服务、硬件交互代理（如 `AudioManager`、`Vibrator`）属于重量级对象。通过单例模式，避免了重复创建与频发 GC 引起的界面卡顿。
2. **容器与依赖解耦** 将近百种服务的创建逻辑隐藏在 `SystemServiceRegistry` 中。对于开发者而言，只需要调用 `getSystemService(String)` 即可，无需知道底层究竟是 `PhoneLayoutInflater` 还是具体的硬件 Binder 服务。
3. **保证独占性与状态一致性** 屏幕旋转、音量调节、键盘输入等硬件与系统状态在同一时刻只能有一种状态，通过单例模式可以天然规避多实例并发冲突。

## Android 中的更多应用

### 实战最推荐的两种单例写法：

#### 方案 A：DCL 双重检查锁（适用于需动态传参或延迟加载）

```
public class NetworkClient {
    // volatile 关键字：禁止指令重排序，保证多线程可见性
    private static volatile NetworkClient sInstance;

    private NetworkClient() { }

    public static NetworkClient getInstance() {
        if (sInstance == null) { // 第一重校验：避免不必要的 synchronized 性能损耗
            synchronized (NetworkClient.class) {
                if (sInstance == null) { // 第二重校验：防止多线程并发下创建多个实例
                    sInstance = new NetworkClient();
                }
            }
        }
        return sInstance;
    }
}
```

#### 方案 B：静态内部类（无需显式加锁，代码最优雅）

```
public class AppDatabase {
    private AppDatabase() { }

    // 利用 Java 类加载机制保障线程安全与懒加载
    private static class Holder {
        private static final AppDatabase INSTANCE = new AppDatabase();
    }

    public static AppDatabase getInstance() {
        return Holder.INSTANCE;
    }
}
```

### 三方库中的单例应用：

- **EventBus**：`EventBus.getDefault()`。
- **Retrofit / OkHttpClient**：推荐全局维持单个客户端实例以共享连接池与 ThreadPool 。

## 一分钟识别该设计模式

当你看到代码符合以下三大特征，即可判定为**单例模式**：

1. **构造函数私有化**：`private ClassName()`
2. **持有自身静态私有变量**：`private static ClassName instance`
3. **提供全局统一获取入口**：`public static ClassName getInstance()` 或 `from(context)`

## 一句话总结

**“独一无二全局唯一，控制资源统一访问”——用私有构造封死随意 **`new`** 的出口，用容器与缓存打造高性能唯一的入口！**
