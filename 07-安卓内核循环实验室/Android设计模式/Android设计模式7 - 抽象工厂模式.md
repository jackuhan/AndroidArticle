原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483923&idx=1&sn=f69a602cba7135778d611b8061d9adb1&chksm=c3d6b756f4a13e4050a7be23f9a1f1256f70d24e723de9c868c21d378e163daa1c1561b3df8f

# Android设计模式7 - 抽象工厂模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-04 21:00

![封面图](Android设计模式7_-_抽象工厂模式_img_03.jpg)


## 生活故事引入

想象你去快餐店点餐：

- **工厂方法模式**：你跟服务员说：“我要一个奥尔良鸡腿堡”，服务员去厨房用汉堡制作台给你单独做了一个汉堡。
- **抽象工厂模式**：你跟服务员说：“给我来一份**香辣鸡腿堡套餐**”！

- 这一份套餐里包含了：**香辣鸡腿堡 + 炸薯条 + 中杯可乐**。
- 如果你点的是“中式早餐套餐”，包含的则是：**皮蛋瘦肉粥 + 香酥油条 + 热豆浆**。

在套餐模式下，服务员不会把“香辣鸡腿堡”和“热豆浆”混搭给你，因为它们属于**完全不同的配套风格（产品族）**。

**抽象工厂的核心思想**：套餐打包，成套生产！不只生产单个产品，而是提供统一接口，成套生产一整组互相配套的相关产品，防止乱搭乱配。

## 一张图秒懂模式

![抽象工厂模式](Android设计模式7_-_抽象工厂模式_img_01.png)

抽象工厂模式| 角色 | 名称 | 职责 | 抽象工厂 (AbstractFactory) | 声明一组创建方法（每个方法对应一种产品） | 制定“全套生产标准” | 具体工厂 (ConcreteFactory1/2) | 实现所有创建方法，生产一整套产品族 | 决定“全套产品具体长什么样” | 抽象产品 (AbstractProductA/B) | 定义每类产品的接口 | 给每类产品立规矩 | 具体产品 (ProductA1/B1) | 实现抽象产品接口，是最终被创建的对象 | 真正被使用的对象

## Android Framework 真实案例

在 Android 系统中，最经典的抽象工厂体现之一就是 `LayoutInflater.Factory2` 与 `AppCompat` 组件替换机制。

当你在 XML 中写下 `<Button>` 或 `<TextView>` 时，系统并没有直接 `new Button(context)`，而是交给了 `AppCompatDelegateImpl`（它充当了具体工厂的角色），成套地将原生控件替换为对应的 `AppCompatButton`、`AppCompatTextView`、`AppCompatCheckBox` 等。

这保证了所有 UI 控件都出自同一套 `AppCompat` 风格族，拥有统一的控件主题继承、动态着色（Tinting）和向下兼容能力。

## Framework 源码解析

#### 传统定义方式（GoF 标准结构）

抽象工厂模式由以下 4 个核心角色组成：

1. **AbstractFactory（抽象工厂）**：声明创建一系列产品族的方法。
2. **ConcreteFactory（具体工厂）**：实现抽象工厂，负责生产某一特定风格的产品族。
3. **AbstractProduct（抽象产品）**：定义各类产品的接口。
4. **ConcreteProduct（具体产品）**：具体的实现类。

##### 传统标准代码实现：

```
// ================= 1. 抽象产品族 =================
public interface Button {
    void render();
}

public interface TextView {
    void render();
}

// ================= 2. 具体产品实现（亮色族） =================
public class LightButton implements Button {
    @Override
    public void render() { System.out.println("渲染：亮色按钮"); }
}

public class LightTextView implements TextView {
    @Override
    public void render() { System.out.println("渲染：亮色文本"); }
}

// ================= 2. 具体产品实现（暗色族） =================
public class DarkButton implements Button {
    @Override
    public void render() { System.out.println("渲染：暗色按钮"); }
}

public class DarkTextView implements TextView {
    @Override
    public void render() { System.out.println("渲染：暗色文本"); }
}

// ================= 3. 抽象工厂接口 =================
public interface ThemeFactory {
    Button createButton();      // 生产配套按钮
    TextView createTextView();  // 生产配套文本框
}

// ================= 4. 具体套餐工厂 =================
// 亮色风格工厂
public class LightThemeFactory implements ThemeFactory {
    @Override
    public Button createButton() { return new LightButton(); }
    @Override
    public TextView createTextView() { return new LightTextView(); }
}

// 暗黑风格工厂
public class DarkThemeFactory implements ThemeFactory {
    @Override
    public Button createButton() { return new DarkButton(); }
    @Override
    public TextView createTextView() { return new DarkTextView(); }
}
```

##### 传统调用方法（Client 端使用方式）：

```
public class Client {
    private Button mButton;
    private TextView mTextView;

    // 客户端仅依赖抽象工厂 ThemeFactory，实现解耦
    public void buildUI(ThemeFactory factory) {
        this.mButton = factory.createButton();
        this.mTextView = factory.createTextView();

        mButton.render();
        mTextView.render();
    }

    public static void main(String[] args) {
        Client client = new Client();

        // 调用方式：只需切换工厂，即可整体替换产品族
        System.out.println("--- 切换为亮色主题套餐 ---");
        client.buildUI(new LightThemeFactory());

        System.out.println("\n--- 切换为暗色主题套餐 ---");
        client.buildUI(new DarkThemeFactory());
    }
}
```

#### Android Framework 源码落地拆解

以 Android 系统视图加载过程中的 `LayoutInflater` 为例：

##### 步骤 ①：`LayoutInflater.Factory2` 抽象工厂接口

```
// android.view.LayoutInflater.java
public interface Factory2 extends Factory {
    // 抽象工厂方法：根据标签名成套创建各种 View
    View onCreateView(View parent, String name, Context context, AttributeSet attrs);
}
```

##### 步骤 ②：`AppCompatDelegateImpl` 担任具体工厂

```
// androidx.appcompat.app.AppCompatDelegateImpl.java
public class AppCompatDelegateImpl implements AppCompatDelegate, LayoutInflater.Factory2 {

    @Override
    public final View onCreateView(View parent, String name, Context context, AttributeSet attrs) {
        // 调用统一的 View 创建器（生产 AppCompat 风格族）
        return createView(parent, name, context, attrs);
    }

    public View createView(View parent, final String name, Context context, AttributeSet attrs) {
        if (mAppCompatViewInflater == null) {
            mAppCompatViewInflater = new AppCompatViewInflater();
        }
        // 交由具体的 ViewInflater 生产整套 AppCompat 控件族
        return mAppCompatViewInflater.createView(parent, name, context, attrs, ...);
    }
}
```

##### 步骤 ③：`AppCompatViewInflater` 生产 `AppCompat` 控件族

```
// androidx.appcompat.app.AppCompatViewInflater.java
public class AppCompatViewInflater {

    public final View createView(View parent, final String name, Context context, AttributeSet attrs) {
        View view = null;
        // 根据 XML 节点名称，成套生产对应的 AppCompat 族控件
        switch (name) {
            case "TextView":
                view = createTextView(context, attrs);
                break;
            case "ImageView":
                view = createImageView(context, attrs);
                break;
            case "Button":
                view = createButton(context, attrs);
                break;
            case "CheckBox":
                view = createCheckBox(context, attrs);
                break;
            // ... 其他控件族成员
        }
        return view;
    }

    protected AppCompatButton createButton(Context context, AttributeSet attrs) {
        return new AppCompatButton(context, attrs);
    }

    protected AppCompatTextView createTextView(Context context, AttributeSet attrs) {
        return new AppCompatTextView(context, attrs);
    }
}
```

##### 步骤 ④：调用方法（Framework 内部调用）

在 Activity 启动加载 XML 时：

1. `Activity.setContentView()` 内部会触发 `LayoutInflater.inflate()`。
2. `LayoutInflater` 遍历 XML 节点，调用被设置进来的 `Factory2`（即 `AppCompatDelegateImpl`）。
3. 工厂根据标签名生成 `AppCompatButton`、`AppCompatTextView` 等一整套具有向下兼容和主题能力的 View。

## 调用流程图

下图展示了在 Android 中通过 `LayoutInflater.Factory2` 批量生产 `AppCompat` 控件族的完整调用时序：

![](Android设计模式7_-_抽象工厂模式_img_02.png)

## 为什么这样设计

| **维度** | **优点** | **缺点** |
| --- | --- | --- |
| **开闭原则 (OCP)** | 增加一个新的**产品族**（例如要新增一套 `Material3ThemeFactory）非常简单，只需扩展新的工厂和产品类。` | 增加一个新的**产品等级结构/单品**（例如在 `ThemeFactory`    接口中新增 `createRadioButton()）很困难，必须修改抽象工厂及所有子类。` |
| **产品族约束** | **强制约束同一套餐内的产品搭配使用**，避免出现“暗黑主题背景上渲染亮色按钮”的视觉错误。 | 类数量容易膨胀（每个产品族都需要一套完整的对应实现类）。 |
| **依赖倒置 (DIP)** | 客户端只依赖抽象接口（`ThemeFactory`    / `Factory2），无需关心具体控件的实例化逻辑。` | 增加系统的抽象层理解成本。 |

## Android 中的更多应用

1. **动态主题/换肤框架（如 Skin-Support）**：

通过自定义 `LayoutInflater.Factory2`，拦截 XML 构建过程。白天模式工厂生成 `DayColor` + `DayDrawable`；黑夜模式工厂生成 `NightColor` + `NightDrawable` 对象族。

1. **跨平台 UI 渲染引擎（如 Flutter 原生渲染桥接）**：

根据当前宿主系统环境选择具体的渲染工厂：`CupertinoFactory`（生产 iOS 风格的 Button/Dialog/Slider 套餐）或 `MaterialFactory`（生产 Android 风格的控件套餐）。

1. **多环境数据存储 SDK**：

构建测试环境与生产环境的数据服务族：`MockDataFactory`（生产 `MockUserApi` + `MockDatabase`）与 `ProductionDataFactory`（生产 `RetrofitUserApi` + `RoomDatabase`）。

## 一分钟识别该设计模式

当你满足以下三个条件时，代码使用的就是 **抽象工厂模式**：

1. **工厂接口定义了多个创建方法**（如 `createButton()`、`createTextView()`），而不是单个方法。
2. **存在多组一成套对应的子类**（如 `DarkXxx` 系列与 `LightXxx` 系列）。
3. **客户端批量获取并使用这一整组相互依赖的对象**，而不是零散地 `new` 某个单品。

## 一句话总结

**“工厂方法造单品，抽象工厂造套餐。”**

抽象工厂通过统一接口打包生产整套互相关联的产品族，从根本上保证了组件风格与体验的一致性！
