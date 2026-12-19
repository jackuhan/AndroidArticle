原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483916&idx=1&sn=2ecfc599577945579ec803c519440358&chksm=c3d6b749f4a13e5f5bf464b1d974ffc6747b16775887d844115e1e1fdd11c013616c072789b7

# Android设计模式6 - 工厂方法模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-03 20:09

![封面图](Android设计模式6_-_工厂方法模式_img_02.jpg)


## 生活故事引入

想象一家大型汽车制造集团（如大众集团）。 集团总部（父类/抽象工厂）不会亲自去拧螺丝建造具体的汽车，它只负责制定标准和规程：

*“所有旗下工厂，必须提供一个 *`_createCar()_`* 的标准接口，出来的车都必须具备行驶、刹车功能。”*

至于具体出厂的是**保时捷**、**奥迪**还是**大众朗逸**：

- **保时捷工厂（具体工厂 A）** 决定实例化 `Porsche` 产品；
- **奥迪工厂（具体工厂 B）** 决定实例化 `Audi` 产品。

如果未来集团决定推出全新的电动车品牌（如 ID.系列），总部**完全不需要修改原有工厂的代码**，只需新建一个“ID 电动车工厂子类”即可。

这就是 **工厂方法模式（Factory Method Pattern）**：**权限下放！父类只管制定生产标准和接口，具体真正实例化哪一个产品，让子类自己说了算。**

## 一张图秒懂模式

工厂方法模式通过定义一个创建对象的接口，将具体的**实例化逻辑延迟（推迟）到子类**中完成：

![简单工程方法模式](Android设计模式6_-_工厂方法模式_img_01.png)

简单工厂方法模式| 名称 | 职责 | 抽象产品 (Product) | 定义产品的统一接口（如 Bitmap / Car） | 具体产品 (ConcreteProduct) | 具体的实现类（如 HWBitmap / AudiCar） | 抽象工厂 (Factory) | 声明 factoryMethod()，制定生产标准 | 具体工厂 (ConcreteFactory) | 重写 factoryMethod()，真正 new 出具体产品

## Android Framework 真实案例

在 Android 开发中，加载一张图片是一件极其复杂的事情。图片可能来自 **SD 卡文件（Path）**、**res/drawable 资源（Resource）**、**网络输入流（InputStream）** 或是 **内存字节数组（ByteArray）**。

如果让开发者每次都自己写复杂的 C/C++ Native 解码、Skia 引擎调用、内存分配逻辑，代码将会不堪重负。

Android 提供了 `BitmapFactory` 作为图片创建的工厂。虽然在 Java 层为了方便调用，它将工厂方法封装成了静态工厂形式（如 `decodeFile`、`decodeResource`、`decodeStream`），但在底层 Framework 及 Java 标准集合框架（如 `Iterable.iterator()`）中，工厂方法的“隐藏构建细节、按源生产对象”思想体现得淋漓尽致。

此外，Jetpack 中极其重要的 `ViewModelProvider.Factory` 和 AndroidX 的 `FragmentFactory`，则是标准的多态工厂方法模式！

## Framework 源码解析

让我们分别看看 Android Framework 中 `BitmapFactory` 与 Jetpack 中 `ViewModelProvider.Factory` 的工厂构建逻辑：

### 1. `BitmapFactory` 图片解码工厂

如果不使用 `BitmapFactory`（即不采用工厂模式，用所谓的“传统方式”来创建和装载图片），开发者将不得不**亲自处理大量极度繁琐、跨语言（Java与C++）、且极其容易出错的底层细节**。

为了让你直观感受到工厂模式带来的好处，我们可以从“假如直接用构造函数 (`new`)” 和 **“不用工厂时开发者必须手写的具体流程”** 两个角度对比：

#### ❌ 传统方式的困境一（**构造函数 (**`new`**) 的表达力缺陷**）：

如果图片创建不通过工厂静态方法（如 `decodeFile`、`decodeResource`），而是强制让开发者使用传统的 `new Bitmap(...)` 构造函数：

**重载冲突与语义不明**： 构造函数的名称必须与类名一致（都叫 `Bitmap`）。若想支持从“文件路径 `String`”、“资源 ID `int`”、“字节数组 `byte[]`”、“输入流 `InputStream`”等不同来源创建，就需要定义一堆同名的重载构造函数：

```
// 传统 new 方式：看起来极易传错参数，且无法区分语义
Bitmap b1 = new Bitmap("path/to/img.png");
Bitmap b2 = new Bitmap(R.drawable.avatar);
Bitmap b3 = new Bitmap(inputStream);
```

相比之下，`BitmapFactory` 提供的静态工厂方法 `decodeFile()`、`decodeResource()`、`decodeStream()` 语义极其明确，一目了然。

- **无法灵活控制返回值**： 传统的 `new` 构造函数**必须返回一个新对象**，如果解析失败只能抛出异常。而工厂方法可以在文件损坏或参数错误时优雅地返回 `null`，或者在内部做缓存复用。

#### ❌ 传统方式的困境二：开发者必须手写极度复杂的底层解码流程

在 Android 中，图片文件（如 PNG、JPEG）是经过**高倍率压缩的二进制文件**，而内存中的 `Bitmap` 是**未压缩的像素点阵矩阵**（如每个像素占 4 字节的 ARGB_8888）。

如果不用 `BitmapFactory`，传统方式下开发者每次加载一张图片，都必须手写以下噩梦般的逻辑：

```
传统的“手写/非工厂”流程：

 1. 打开流        ──► 2. 读取魔数         ──► 3. 关联 C++ 库      ──► 4. 分配 Native 内存
 (FileInputStream)    判断 PNG / JPEG        (如 libpng/libjpeg)      (按像素点阵大小)
                                                                            │
 7. 创建 Java Bitmap ◄── 6. 转换像素格式  ◄── 5. 逐行解压点阵     ◄──────────────┘
    (手动组装)            (如 YUV -> RGBA)       (解码算法计算)
```

#### ✅ 工厂方法模式的解决之道：

在 Android 源码中，`BitmapFactory` 屏蔽了不同数据源的复杂构建过程，统一返回最终的 `Bitmap` 产品：

```
// android.graphics.BitmapFactory.java
public class BitmapFactory {

    // 1. 从资源文件创建图片（资源工厂入口）
    public static Bitmap decodeResource(Resources res, int id, Options opts) {
        Bitmap bm = null;
        InputStream is = null;
        try {
            final TypedValue value = new TypedValue();
            is = res.openRawResource(id, value);
            // 内部转交给流式解码工厂处理
            bm = decodeResourceStream(res, value, is, null, opts);
        } finally {
            // 资源释放逻辑...
        }
        return bm;
    }

    // 2. 从本地文件路径创建图片（文件工厂入口）
    public static Bitmap decodeFile(String pathName, Options opts) {
        InputStream stream = null;
        try {
            stream = new FileInputStream(pathName);
            return decodeStream(stream, null, opts);
        } catch (Exception e) {
            // 异常处理...
        }
        return null;
    }

    // 3. 核心解码工厂方法：屏蔽 Native 层的 Skia 解码细节
    public static Bitmap decodeStream(InputStream is, Rect outPadding, Options opts) {
        if (is == null) return null;
        
        // 最终调用 Native 层的 C++ 工厂函数完成底层硬件加速与 Bitmap 实例化
        return nativeDecodeStream(is, tempStorage, outPadding, opts);
    }
}
```

在 `BitmapFactory` 的例子中，它采用的是**静态工厂模式（Static Factory Pattern）**。开发者不需要 `new BitmapFactory()`，而是直接通过类名调用静态方法，告诉工厂“数据的来源”和“生产配置”，工厂就会自动返回解析好的 `Bitmap` 产品。

```
// 1. 从资源文件生产
Bitmap bitmap1 = BitmapFactory.decodeResource(getResources(), R.drawable.avatar);

// 2. 从本地路径生产
Bitmap bitmap2 = BitmapFactory.decodeFile("/sdcard/photo.jpg");

// 3. 从输入流生产
InputStream inputStream = getAssets().open("logo.png");
Bitmap bitmap3 = BitmapFactory.decodeStream(inputStream);
```

### 2. 标准多态工厂：Jetpack `ViewModelProvider.Factory`

在 Android Jetpack 架构组件中，`ViewModel` 是专门用来 **存放和管理与 UI 界面相关的数据** 的类，并负责与底层的业务逻辑/数据源（如 Repository、数据库、网络请求）进行交互。`ViewModel` 的生命周期独立于 `Activity` 的重建过程。只要 `Activity` 没有彻底调用 `finish()` 退出，`ViewModel` 就会一直保留在内存中，重建后的 `Activity` 可以无缝重新挂载并复用之前的数据。`ViewModelStore` 是一个专门用于 **存储和管理 **`ViewModel`** 实例** 的容器类。它的底层结构非常纯粹，本质上就是一个 `HashMap<String, ViewModel>` 映射表。`ViewModelProvider` 内部持有 `ViewModelStore`（通过 `ViewModelStoreOwner` 获取）

在 Android Jetpack 中，`ViewModel` 的创建是标准的工厂方法模式落地。因为 `ViewModel` 具有生命周期感知能力，不能直接 `new MyViewModel()`，必须交由工厂创建。

假设没有工厂方法模式，`ViewModelProvider` 想创建一个对象，只能自己去 `new`。

#### ❌ 传统方式的困境（不用工厂模式）：

`ViewModelProvider` 是 Android 系统框架写好的代码，它在编写时**根本不知道**你未来会写一个叫 `UserViewModel` 的类，更不知道这个类需要传入 `UserRepository`。因此框架无法直接写出：

```
// ViewModelProvider 内部代码无法这样写！因为它不知道外部具体的类和构造参数
ViewModel vm = new UserViewModel(new UserRepository());
```

#### ✅ 工厂方法模式的解决之道（权限下放）：

`ViewModelProvider` 不再试图自己去 `new`，而是**把实例化的权利交出去**。它只在内部调用抽象工厂方法：

**抽象工厂与管理者（`ViewModelProvider.java`结构）**

```
import androidx.annotation.NonNull;
import androidx.lifecycle.ViewModel;
import androidx.lifecycle.ViewModelStore;

public class ViewModelProvider {

    private final ViewModelStore mStore; // 缓存池：保存 ViewModel 实例
    private final Factory mFactory;       // 抽象工厂接口

    // 1. 抽象工厂接口：定义统一的生产标准
    public interface Factory {
        @NonNull
        <T extends ViewModel> T create(@NonNull Class<T> modelClass);
    }

    public ViewModelProvider(@NonNull ViewModelStore store, @NonNull Factory factory) {
        this.mStore = store;
        this.mFactory = factory;
    }

    // 2. 获取或创建 ViewModel 的通用入口方法
    @NonNull
    @SuppressWarnings("unchecked")
    public <T extends ViewModel> T get(@NonNull Class<T> modelClass) {
        String key = modelClass.getCanonicalName();

        // 第一步：先去 ViewModelStore 缓存池查找
        ViewModel existingVm = mStore.get(key);
        if (modelClass.isInstance(existingVm)) {
            // 缓存命中！说明是屏幕旋转等场景，直接复用老对象
            return (T) existingVm;
        }

        // 第二步：缓存未命中，触发工厂的 create() 方法创建新实例
        T newVm = mFactory.create(modelClass);

        // 第三步：将新创建的 ViewModel 存入缓存池
        mStore.put(key, newVm);

        return newVm;
    }
}
```

**自定义具体工厂（**`MyCustomViewModelFactory.java`**）**

而开发者实现的具体工厂子类才真正掌控实例化的细节：

```
import androidx.annotation.NonNull;
import androidx.lifecycle.ViewModel;
import androidx.lifecycle.ViewModelProvider;

// 具体工厂类：实现 ViewModelProvider.Factory 抽象接口
public class MyCustomViewModelFactory implements ViewModelProvider.Factory {

    private final UserRepository mRepository;

    // 关键点：通过构造方法接收 UserViewModel 所需的外部依赖参数
    public MyCustomViewModelFactory(UserRepository repository) {
        this.mRepository = repository;
    }

    @NonNull
    @Override
    @SuppressWarnings("unchecked") // 压制强转警告
    public <T extends ViewModel> T create(@NonNull Class<T> modelClass) {
        // 判断请求的 Class 是否属于 UserViewModel
        if (UserViewModel.class.isAssignableFrom(modelClass)) {
            // 在这里真正执行 new 操作，并将 repository 依赖注入进去
            return (T) new UserViewModel(mRepository);
        }
        throw new IllegalArgumentException("Unknown ViewModel class: " + modelClass.getName());
    }
}
```

**在 Activity / Fragment 中的 Java 调用方式**

```
public class MainActivity extends AppCompatActivity {

    private UserViewModel mUserViewModel;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // 1. 准备依赖对象
        UserRepository userRepository = new UserRepository();

        // 2. 创建具体工厂对象，并将依赖传给工厂
        ViewModelProvider.Factory factory = new MyCustomViewModelFactory(userRepository);

        // 3. 创建 ViewModelProvider 管理器，传入 ViewModelStoreOwner(this) 和 factory
        ViewModelProvider provider = new ViewModelProvider(this, factory);

        // 4. 获取 ViewModel 实例（首次创建时由工厂 new 出，旋转屏幕重建时从缓存读取）
        mUserViewModel = provider.get(UserViewModel.class);
    }
}
```

在标准的工厂方法模式中，有四个核心角色，在这个例子中它们**一 一对应**：

| 工厂模式角色 | 在示例中的具体类 | 职责与作用 |
| --- | --- | --- |
| 1. 抽象产品 | `ViewModel` (Jetpack 框架类) | 所有 View State 容器的统一基类/接口 |
| 2. 具体产品 | `UserViewModel` (开发者自定义)，继承于ViewModel | 需要用户仓库依赖 (`UserRepository`) 的产品 |
| 3. 抽象工厂 | `ViewModelProvider.Factory` (框架接口) | 声明 `create()` 工厂方法，制定“生产 ViewModel”的标准 |
| 4. 具体工厂 | `MyCustomViewModelFactory` (开发者自定义子类) | 实现 `create()` 方法，真正执行 `new` 操作并注入 `UserRepository` |

`UserViewModel` 与 `MyCustomViewModelFactory` 的配合，完美体现了工厂方法模式带来的设计原则优势：

1. **符合“开闭原则”（Open-Closed Principle, OCP）**： 未来如果你在项目中新增了一个 `OrderViewModel`（订单模块），需要传入 `OrderRepository`。你**完全不需要修改 **`ViewModelProvider`** 的任何代码**，只需要再扩展新增一个 `OrderViewModelFactory` 子类即可。对扩展开放，对修改封闭。
2. **符合“依赖倒置原则”（Dependency Inversion Principle, DIP）**： `ViewModelProvider`（高层模块）只依赖 `ViewModelProvider.Factory`（抽象接口），不直接依赖 `MyCustomViewModelFactory` 或 `UserViewModel`（低层具体实现）。
3. **职责分离（Separation of Concerns）**：

- `ViewModelProvider` 只管 **“生命周期与缓存管理”**（旋转屏幕不销毁）；
- `MyCustomViewModelFactory` 只管 **“对象的组装与创建”**（传参数 `new` 出对象）；
- `UserViewModel` 只管 **“UI 状态与业务逻辑”**。

## 调用流程图

Plaintext

```
开发者 / 客户端代码
   │
   ├─► 1. ViewModelProvider(store, customFactory)
   │
   ├─► 2. provider.get(UserViewModel::class.java)
   │      │
   │      └─► 3. customFactory.create(modelClass) 【触发工厂方法】
   │             │
   │             ├─► 校验参数 / 准备依赖对象 (Repository)
   │             │
   │             └─► 4. new UserViewModel(repository) 【真正实例化】
   │                    │
   │                    └─► 返回给 ViewModelProvider 统一管理生命周期
```

## 为什么这样设计（核心优势）

1. **完美遵循“开闭原则”（OCP - Open/Closed Principle）** 当系统需要新增一种产品类型时（例如新增一种图片格式解析，或新增一种 ViewModel 的创建逻辑），**只需要扩展添加一个新的工厂子类**，无需修改原有工厂或客户端的代码。
2. **解耦对象的“使用”与“创建”** 调用者（如 Activity / Fragment）只需要关心产品的接口，完全不需要了解产品内部复杂的 `new` 细节、初始化依赖项（如 C++ 指针、解密逻辑、数据库句柄等）。
3. **符合“单一职责原则”（SRP）** 将复杂对象的创建代码集中在具体的工厂子类中，避免主业务逻辑代码被大量的实例化逻辑搞得杂乱无章。

## Android 中的更多应用

1. `Iterable.iterator()` (Java / Kotlin 集合框架)： `List` 接口定义了工厂方法 `iterator()`。`ArrayList` 返回 `ArrayListIterator`，而 `LinkedList` 返回 `ListItr`。使用者只需调用 `list.iterator()`，无需知道底层迭代器的具体实现类。
2. `ThreadFactory` (线程池工厂)： `Executors.newFixedThreadPool(n, threadFactory)` 中，通过自定义 `ThreadFactory.newThread(Runnable r)`，开发者可以统一为线程池中的线程设置自定义名称、优先级或异常捕获器。
3. `FragmentFactory` (AndroidX)： 用于依赖注入（如 Hilt/Dagger）动态实例化带有带参构造函数的 `Fragment`。

## 一分钟识别该设计模式

当你看到代码符合以下三大特征，即可判定为**工厂方法模式**：

1. 存在一个 **抽象工厂接口/类**，定义了创建对象的抽象方法（如 `create()`、`newInstance()`）。
2. 存在 **多个具体工厂子类**，分别重写该方法以返回不同的具体产品。
3. 客户端针对 **抽象工厂与抽象产品** 编程，不直接依赖具体的 `new` 操作。

## 一句话总结

**“父类定标准，子类做生产”——用多态将对象的实例化延迟到子类，扩展新产品零伤旧代码！**
