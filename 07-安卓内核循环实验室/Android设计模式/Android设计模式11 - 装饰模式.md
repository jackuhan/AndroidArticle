原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483967&idx=1&sn=6b13fa9d2ac9529c290fb94ea40d1f83&chksm=c3d6b77af4a13e6cef8509d80401c8080a13e9d199dc2dcc16de1b2bf535b922227896a638ee

# Android设计模式11 - 装饰模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-19 07:00

![封面图](Android设计模式11_-_装饰模式_img_02.jpg)


> 在 Android 开发中，无论是我们每天写代码都离不开的 `Context` 体系（如 `Activity`、`Service`、`Application`），还是基础类库中的 `BufferedInputStream`，背后都运用了一个极为经典且高频的设计模式——**装饰模式（Decorator Pattern）**。 如果你想写出扩展性强、避免“类爆炸”的代码，或者希望看懂 Android 系统中 Context 作用域与主题（Theme）的传递原理，装饰模式绝对是必须掌握的技术利器。

## 生活故事引入

假设你下班后去街边小吃摊买**煎饼果子**：

- **基础煎饼果子**（煎饼 + 鸡蛋）：售价 5 元。
- **顾客 A**：想加根**烤肠**（+2 元）。
- **顾客 B**：想加份**辣条**（+1 元）。
- **顾客 C**：想加**烤肠 + 辣条 + 肉松**（+5 元）。

假设用传统的面向对象**继承思维**去设计程序： 为了满足每一种组合，你需要定义 `煎饼加烤肠` 类、`煎饼加辣条` 类、`煎饼加烤肠加辣条` 类、`煎饼加烤肠加辣条加肉松` 类……子类数量会呈组合式剧增（这就是著名的**类爆炸**）。

**装饰模式的解决之道（用组合代替继承）**： 大叔不需要预先做完所有组合的煎饼。大叔只做基础煎饼对象，然后外面套上一层**烤肠包装**、再套上一层**辣条包装**。 **每一层“包装”（装饰器）都包裹了内部的原对象，并在调用原对象方法的同时（比如计算价格、打印描述），动态叠加自己的新功能！**

**模式定义**：动态地给一个对象添加一些额外的职责。就增加功能来说，装饰模式相比生成子类更加灵活。

## 一张图秒懂模式

![装饰模式](Android设计模式11_-_装饰模式_img_01.png)

装饰模式| 角色 | 职责 | 奶茶类比 | Android类比 | **Component（抽象组件）** | 定义统一接口 | “茶”的概念（能喝） | `Context` | **ConcreteComponent（具体组件）** | 被装饰的核心对象 | 纯茶 | `ContextImpl` | **Decorator（抽象装饰器）** | 持有组件引用，维持接口一致性 | “加料”的抽象概念 | `ContextWrapper` | **ConcreteDecorator（具体装饰器）** | 真正添加额外功能 | 珍珠、椰果、奶盖 | `ContextThemeWrapper`、`BufferedInputStream`

## Android Framework 真实案例

Android 系统的核心基础设施 `Context`接口家族就是装饰模式的最典型示范：

1. `Context`（抽象构件 Component）：定义了所有上下文功能的抽象接口（如获取资源、启动 Activity、获取系统服务等）。
2. `ContextImpl`（具体构件 ConcreteComponent）：真正的核心实现类，直接与 Android Framework 系统底层及 AMS 交互。
3. `ContextWrapper`（抽象装饰类 Decorator）：继承自 `Context`，内部持有一个 `Context mBase` 对象（被装饰对象），并将所有方法委托给 `mBase` 执行。
4. `ContextThemeWrapper` / `Activity` / `Service`（具体装饰类 ConcreteDecorator）：继承自 `ContextWrapper`，在保持 `Context` 接口不变的前提下，各自叠加了特定领域的功能（如 `ContextThemeWrapper` 增加了主题 Theme 支持、`Service` 增加了后台服务生命周期支持）。

## Framework 源码解析

#### 1. 传统 GoF 定义方式（Java 代码标准结构）

在介绍源码前，我们先看装饰模式的标准写法：

```
// 1. 抽象构件
public interface Component {
    void operation();
}

// 2. 具体构件
public class ConcreteComponent implements Component {
    @Override
    public void operation() {
        System.out.println("执行核心基础业务");
    }
}

// 3. 抽象装饰类
public abstract class Decorator implements Component {
    protected Component mComponent; // 持有被装饰者的引用

    public Decorator(Component component) {
        this.mComponent = component;
    }

    @Override
    public void operation() {
        if (mComponent != null) {
            mComponent.operation(); // 委托给目标对象
        }
    }
}

// 4. 具体装饰类
public class ConcreteDecorator extends Decorator {
    public ConcreteDecorator(Component component) {
        super(component);
    }

    @Override
    public void operation() {
        super.operation(); // 调用原有逻辑
        addedBehavior();   // 叠加增强逻辑
    }

    private void addedBehavior() {
        System.out.println("动态扩展的新功能！");
    }
}
```

#### 2. Android Context 源码剖析

看 Android 框架 `android.content.ContextWrapper` 源码是如何实现的：

##### 步骤 ①：抽象构件 `Context.java`

```
public abstract class Context {
    public abstract Object getSystemService(@ServiceName @NonNull String name);
    public abstract void startActivity(Intent intent);
    public abstract Resources.Theme getTheme();
    // ... 庞大的系统抽象 API
}
```

##### 步骤 ②：具体构件 `ContextImpl.java`

系统真正干活的实现类（负责底层的进程间通信 IPC 与系统服务检索）：

```
class ContextImpl extends Context {
    @Override
    public Object getSystemService(String name) {
        // 从 SystemServiceRegistry 检索系统服务实例
        return SystemServiceRegistry.getSystemService(this, name);
    }
    // ... 真正的底层逻辑
}
```

##### 步骤 ③：抽象装饰类 `ContextWrapper.java`

```
public class ContextWrapper extends Context {
    @UnsupportedAppUsage
    Context mBase; // 被装饰的具体构件实例 (ContextImpl)

    public ContextWrapper(Context base) {
        mBase = base;
    }

    // 允许动态装配/替换被装饰对象
    protected void attachBaseContext(Context base) {
        if (mBase != null) {
            throw new IllegalStateException("Base context already set");
        }
        mBase = base;
    }

    public Context getBaseContext() {
        return mBase;
    }

    // 所有 API 默认纯转发给 mBase 处理
    @Override
    public Object getSystemService(String name) {
        return mBase.getSystemService(name);
    }

    @Override
    public void startActivity(Intent intent) {
        mBase.startActivity(intent);
    }
}
```

##### 步骤 ④：具体装饰类 `ContextThemeWrapper.java` 与 `Activity.java`

```
// ContextThemeWrapper 赋予了 Context 关联 Theme（主题样式）的能力
public class ContextThemeWrapper extends ContextWrapper {
    private int mThemeResource;
    private Resources.Theme mTheme;

    public ContextThemeWrapper(Context base, int themeResId) {
        super(base);
        mThemeResource = themeResId;
    }

    @Override
    public Resources.Theme getTheme() {
        if (mTheme != null) {
            return mTheme;
        }
        // 在底层 mBase 的基础上，扩展了解析与应用特定 ThemeResource 的功能
        initializeTheme();
        return mTheme;
    }
}

// Activity 继承自 ContextThemeWrapper，进一步拓展了 UI Window 与 View 渲染逻辑
public class Activity extends ContextThemeWrapper { ... }
```

#### 3. 系统的调用流程与绑定方法

在 `Activity` 启动时，系统（`ActivityThread`）会通过以下调用方式将 `ContextImpl` 装饰并装配进 `Activity`：

```
// 1. 创建真正干活的具体构件 ContextImpl
ContextImpl appContext = ContextImpl.createActivityContext(r.packageInfo, ...);

// 2. 实例化具体装饰类 Activity
Activity activity = (Activity) cl.loadClass(r.activityInfo.name).newInstance();

// 3. 将 ContextImpl 通过 attach 方法绑定到 Activity 内部的 mBase 变量（完成装配）
activity.attach(appContext, ...); 
// activity.attach 内部会调用 super.attachBaseContext(appContext);
```

开发者在 `MainActivity` 中调用 `startActivity()` 或 `getTheme()` 时，表面上是在调用 `Activity` 的方法，实际上是在调用被包装的 `ContextImpl` 并叠加了 `Activity` 独有的逻辑。

## 调用流程图

下图展示了开发者调用 `activity.getTheme()` 或 `activity.getSystemService()` 时，请求在装饰链路中的传递流程：

```
[ 开发者代码 ] 
      │
      ▼  1. 调用 activity.getTheme()
[ Activity / ContextThemeWrapper ] <--- ConcreteDecorator (拦截并补充 Theme 增强逻辑)
      │
      ▼  2. 调用 super.getSystemService()
[ ContextWrapper ]                 <--- Decorator (持有 mBase 引用)
      │
      ▼  3. 最终委托 mBase.getSystemService()
[ ContextImpl ]                    <--- ConcreteComponent (真正与 Android 系统底层 IPC 通信)
```

## 为什么这样设计

| 比较维度 | 优点 | 缺点 |
| --- | --- | --- |
| **开闭原则 (OCP)** | 扩展功能极具弹性。不需要修改 `ContextImpl`    的核心代码，就能派生出带有主题能力的 `ContextThemeWrapper`   、带有后台服务能力的 `Service`   。 | 如果过度使用，会产生很多功能微小的 Wrapper 类，增加理解门槛。 |
| **避免类爆炸** | 如果使用纯继承，要组合“系统能力 + Theme能力 + Window能力 + Lifecycle能力”，需要派生海量的子类；而装饰模式用**组合代替继承**，极大地精简了类体系结构。 | 相比单层继承，排查问题时的调用栈（Call Stack）变长，定位底层异常稍显复杂。 |
| **单一职责原则 (SRP)** | `ContextImpl`    专注于底层 IPC 与系统服务查找；`ContextThemeWrapper`    专注于主题资源的解析与匹配。各司其职，高度解耦。 | 装饰类与被装饰类必须遵循同一套抽象接口契约。 |

## Android 中的更多应用

1. **Java / Android I/O 流体系**：

```
// FileInputStream 是 ConcreteComponent
InputStream fis = new FileInputStream(file);
// BufferedInputStream 是 ConcreteDecorator，为基础流增加了缓冲区读取能力
InputStream bis = new BufferedInputStream(fis);
// DataInputStream 也是 ConcreteDecorator，进一步增强了解析基本数据类型的能力
DataInputStream dis = new DataInputStream(bis);
```

1. **RecyclerView Adapter 的动态增强**： 在不侵入修改原有 `RecyclerView.Adapter` 内部业务逻辑的情况下，通过编写一个 `HeaderFooterAdapterWrapper` 包装类（持有一个原 `Adapter`），重写 `getItemViewType()` 和 `onCreateViewHolder()`，即可动态为任意 RecyclerView 添加 Header 和 Footer。
2. **OkHttp 响应体/请求体扩展**： 在实现文件下载进度监听时，通常通过自定义一个继承自 `ResponseBody` 的 `ProgressResponseBody`，内部包裹 OkHttp 原生的 `ResponseBody`，重写 `source()` 方法拦截读取字节数，从而动态扩展出下载进度回调功能。

## 一分钟识别该设计模式

要在源码或开源库中快速辨认出装饰模式，只需看它是否同时满足以下 **3 个标志**：

1. **同源继承/实现**：装饰类（如 `ContextWrapper`）与被装饰类（如 `ContextImpl`）继承自同一个抽象类或接口（如 `Context`）。
2. **内部持有引用**：装饰类内部持有该接口类型的对象引用（如 `protected Context mBase`）。
3. **委托+增强**：重写的方法在内部调用被持有对象（`mBase`）的原有方法，并在调用前或调用后加入新逻辑。

## 一句话总结

**“用组合代替继承，用套娃增强能力——给对象穿上一件件‘外套’，动态扩展功能而不破坏原类结构！”**
