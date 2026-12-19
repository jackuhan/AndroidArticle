原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483989&idx=1&sn=8daf7bf8764e22117ff837f8bc8511c3&chksm=c3d6b710f4a13e06f7dcfd0a543e02b12d9271241b15416979ad744e377d6ffa2fa72cd66d77

# Android设计模式13-外观模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-26 21:45

![封面图](Android设计模式13-外观模式_img_03.jpg)


## 生活故事引入

去办理企业营业执照时，在过去你需要自己分别跑工商局递交材料、去税务局做登记、去刻章店刻公章、去银行开立对公账户、去社保局开户，极其繁琐耗时。

而现在有了“政务服务大厅的一站式窗口”：你只需要在一个窗口提交一套材料，剩下的窗口内部审核、信息传递、部门联动全部由后台工作人员帮你对接，最后直接把执照和公章交到你手上。

这个“一站式服务窗口”**就是**外观模式（Facade Pattern）的完美写照——它把背后庞大、交织、复杂的各个子系统隐去，只向你暴露一个极简、好用的统一接待入口。

## 一张图秒懂模式

![外观模式](Android设计模式13-外观模式_img_01.png)**“酒店前台”视角拆解**：

| 角色 | 职责 | 酒店类比 | Android 类比 |
| --- | --- | --- | --- |
| **Facade（门面）** | 对外提供统一接口，协调子系统完成工作 | 酒店前台 | `Resources`   、`Context`   、`BitmapFactory` |
| **Subsystem（子系统）** | 真正干活的复杂组件，外部看不见 | 客房部、餐饮部、工程部 | `AssetManager`   、`ResourcesImpl`   、`TypedArray` |
| **Client（客户端）** | 只跟门面打交道，不碰子系统 | 住客（你） | Activity/Fragment 中的业务代码 |

## Android Framework 真实案例

在 Android 中，从资源目录加载一张图片（`R.drawable.ic_avatar`）看起来只是一行简单的操作，但其底层涉及了极其繁杂的过程：

1. 打开 APK 压缩包并使用 `AssetManager` 检索原始二进制流；
2. 解析 `TypedValue` 获取资源的配置属性；
3. 根据当前设备的屏幕密度（Density）计算 Bitmap 的采样与缩放比例；
4. 检查 `DrawableCache` 内存缓存池中是否已存在解析过的对象；
5. 判断文件格式（PNG/JPEG 走点阵解码，XML 走 `VectorDrawableInflater` 矢量图解析）；
6. 将当前的 `Theme` 主题属性渲染至 Drawable。

Android 框架通过 `Resources` 类扮演了外观门面（Facade），将上述 6 个复杂子系统的调度全部封装在内部，外部调用者只需要调用 `Resources.getDrawable()` 即可。

## Framework 源码解析

### 1. 传统源码实现方法（未引入外观模式）

假设 Android 没有提供 `Resources` 外观门面，开发者每次加载一张图片，都必须亲自与底层各个子系统硬编码交涉：

```
// 传统非外观方式：客户端需要手动调度多个底层的独立子系统
public Drawable getDrawableTraditionalWay(Context context, int resId) {
    // 1. 交互子系统 A：获取 Native 层的 AssetManager 资源检索器
    AssetManager assetManager = context.getAssets();
    
    // 2. 交互子系统 B：读取 typedValue 解析资源 ID 对应的数据流路径
    TypedValue value = new TypedValue();
    assetManager.getResourceValue(resId, 0, value, true);
    
    // 3. 交互子系统 C：处理 DisplayMetrics，手动计算屏幕密度（Density）缩放比例
    DisplayMetrics metrics = context.getResources().getDisplayMetrics();
    InputStream is = assetManager.openNonAsset(value.assetCookie, value.string.toString(), AssetManager.ACCESS_STREAMING);
    
    // 4. 交互子系统 D：处理 XML 矢量图与位图分支
    if (value.string.toString().endsWith(".xml")) {
        XmlResourceParser parser = assetManager.openXmlResourceParser(value.assetCookie, value.string.toString());
        return Drawable.createFromXml(context.getResources(), parser);
    } else {
        // 5. 交互子系统 E：解码位图并绑定 Theme 主题属性
        Bitmap bitmap = BitmapFactory.decodeResourceStream(context.getResources(), value, is, null, null);
        return new BitmapDrawable(context.getResources(), bitmap);
    }
}
```

- **痛点分析**：

- **高度耦合**：业务层代码被迫与 `AssetManager`、`TypedValue`、`DisplayMetrics`、`XmlResourceParser` 等 5-6 个底层子系统紧密绑定。
- **维护成本极高**：当 Android 引入 `VectorDrawable` 或修改资源缓存机制时，上层所有加载图片的代码全部需要重写。

### 2. 设计模式源码实现（Android 框架外观解耦）

Android 框架通过 `Resources` 类实现了外观门面，隐藏了底层复杂的资源获取细节。

```
// Android 源码：android.content.res.Resources.java

public class Resources {

    // 持有内部复杂的调度实现类（内部子系统统筹者）
    private final ResourcesImpl mResourcesImpl;

    public Resources(ClassLoader classLoader) {
        mResourcesImpl = new ResourcesImpl(...);
    }

    // -------------------------------------------------------------
    // 核心：外观方法（Facade Entry），提供极简的统一接口
    // -------------------------------------------------------------
    @NonNull
    public Drawable getDrawable(@DrawableRes int id, @Nullable Theme theme) throws NotFoundException {
        // 门面把复杂的任务安全地交由内部子系统调度员 mResourcesImpl 处理
        return getDrawableForDensity(id, 0, theme);
    }

    @NonNull
    public Drawable getDrawableForDensity(@DrawableRes int id, int density, @Nullable Theme theme) {
        final TypedValue value = obtainTempTypedValue();
        try {
            // 屏蔽所有流解析、缓存查找、XML校验、Theme应用等子系统细节
            return mResourcesImpl.loadDrawable(this, value, id, density, theme);
        } finally {
            releaseTempTypedValue(value);
        }
    }
}
```

看内部子系统调度员 `ResourcesImpl` 如何组装细节：

```
// android.content.res.ResourcesImpl.java
class ResourcesImpl {
    private final AssetManager mAssets;         // 子系统 1：原生文件检索
    private final DrawableCache mDrawableCache; // 子系统 2：内存缓存
    private final DisplayMetrics mMetrics;     // 子系统 3：屏幕密度计算

    Drawable loadDrawable(Resources wrapper, TypedValue value, int id, int density, Resources.Theme theme) {
        // 1. 查找 DrawableCache 内存缓存
        // 2. 若未命中，通过 AssetManager 读取流
        // 3. 区分 XML 矢量图 / 位图解析器
        // 4. 绑定 Theme 属性并写入 mDrawableCache
        // 5. 返回最终构建成功的 Drawable 产品
    }
}
```

### 3. 客户端调用方法

外部客户端（Activity / Fragment / View）的调用被简化为极其简单的单行代码：

#### Kotlin 调用代码：

```
// 无论底层解压的是 PNG、WebP 还是 XML 矢量图，外部调用永远保持一致
val drawable: Drawable? = context.getDrawable(R.drawable.ic_user_avatar)

// 或者通过 AndroidX 兼容门面类调用
val compatDrawable: Drawable? = ContextCompat.getDrawable(context, R.drawable.ic_user_avatar)
```

#### Java 调用代码：

```
// 获取统一门面实例并调用外观 API
Drawable drawable = context.getDrawable(R.drawable.ic_user_avatar);

// 设置给 ImageView
imageView.setImageDrawable(drawable);
```

## 调用流程图

![image](Android设计模式13-外观模式_img_02.png)

image

## 为什么这样设计

1. **遵循迪米特法则（Law of Demeter / 最少知识原则）**： 客户端只需要知道 `Resources` 这个门面类，不需要了解底层 `AssetManager`、`ResourcesImpl`、`DrawableCache` 等零散子系统的具体实现，降低了认知与使用成本。
2. **遵守开闭原则（Open-Closed Principle, OCP）**： 当 Android 框架后续引入全新的图片格式（如 AVIF/WebP 矢量动画）时，只需在 `ResourcesImpl` 内部扩展解码逻辑，上层应用业务代码完全**零修改**。
3. **构建防腐层（Abstraction Layer）**： 外观模式隔离了框架底层 Native 接口与上层 App 业务层，避免了客户端直接操作 Native 指针与原始流可能引发的内存泄漏与 Crash 风险。

## Android 中的更多应用

- `Context` / `ContextImpl`：Android 应用框架中最大的外观门面，将 `PackageManager`、`ActivityManager`、`NotificationManager` 等数十个独立系统服务的入口统括绑定在一个 `Context` 对象中。
- `Glide` / `Picasso` 图片加载库：`Glide.with(fragment).load(url).into(imageView)` 是一句典型的外观接口。背后屏蔽了网络请求、磁盘 LruCache、内存缓存、Bitmap 复用池、Lifecycle 生命周期监听等庞大的子系统结构。
- `Retrofit`：`retrofit.create(ApiService.class)` 门面封装了 OkHttp 请求构建、Gson/Moshi 序列化、RxJava/Kotlin Coroutines 协程适配器等多个底层框架的复杂协同。
- `Room` 数据库持久化：`AppDatabase` 外观屏蔽了 SQLite 复杂的 `SQLiteOpenHelper` 游标管理、`Cursor` 提取与 SQL 语句拼装逻辑。

## 一分钟识别该设计模式

在 Code Review 或架构设计时，符合以下特征的类即应用了**外观模式**：

1. **“一站式”入口类**：是否存在一个包装类（如 `Resources`、`Glide`、`Retrofit`），内部聚合/持有了一组独立的子系统对象；
2. **极简 API，复杂内部流转**：对外暴露的方法参数极少（如仅传一个 `resId` 或 `url`），内部却存在多级的方法分发、流转调度与缓存查找；
3. **只做调度，不做核心计算**：外观类本身通常不编写具体的解压或计算逻辑，而是充当“路由者”，将任务分发给内部各个专门的子系统执行。

## 一句话总结

**对外暴露简单统一的接待接口，对内协调复杂混乱的子系统——外观模式就是软件架构中的“一站式服务大厅”。**
