原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483937&idx=1&sn=1f1aaef06c6fbee287482a0c0ca13589&chksm=c3d6b764f4a13e729d1bbaf75c6e150e6f0ebc1723bbba9b9548ade65fba5bb68ab6aa11dc21

# Android设计模式9 - 组合模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-06 19:00

![封面图](Android设计模式9_-_组合模式_img_02.jpg)


在 Android 开发中，无论是构建复杂的 UI 布局界面，还是处理树状层次数据，背后都贯穿着一个极具代表性的结构型设计模式——**组合模式（Composite Pattern）**。

如果你想写出高扩展性的 UI 布局或树形结构逻辑，或者希望真正看懂 Android 视图树（View Tree）的测量、布局与绘制原理，组合模式绝对是必须透彻理解的核心思想。今天我们就按照最清晰的逻辑全面拆解组合模式！

## 生活故事引入

假设你在使用电脑操作系统（Windows 或 macOS）管理文件。

- 你创建了一个文本文档 `hello.txt`（**叶子节点 Leaf**），你可以对它进行 **“计算大小”** 或 **“删除”** 操作。
- 你又创建了一个文件夹 `Projects`（**容器节点 Composite**），里面放了多个文本文档和子文件夹。

**关键在于操作的“一致性”**： 无论你右键点击的是一个独立的 `.txt` 文件，还是右键点击一个包含了上百个文件、多层嵌套的“大文件夹”，操作系统都允许你执行同样的 **“计算大小”** 或 **“删除”** 指令。操作系统**不需要**为文件写一套逻辑，再为文件夹写一套完全不同的指令。

这种“将对象组合成树形结构以表示『部分-整体』的层次结构，使得客户端对单个对象和组合对象的使用具有一致性”**的设计，就是**组合模式的核心本质！

## 一张图秒懂模式

![组合模式](Android设计模式9_-_组合模式_img_01.png)

组合模式| 角色 | 职责 | 文件系统类比 | Android类比 | **Component（抽象组件）** | 定义统一的接口，让叶子节点和容器节点有一致的行为 | “文件系统节点” | `View` | **Leaf（叶子节点）** | 没有子节点，实现具体的业务逻辑 | 单个文件（`photo.jpg）` | `Button`、`TextView`等没有子View的控件 | **Composite（容器节点）** | 持有子节点集合，管理子节点的增删改查 | 文件夹（可以装文件或子文件夹） | `ViewGroup`（可以装子View） | **Client（客户端）** | 通过统一接口操作整个树状结构 | 你（右键点属性） | Activity/Fragment中的View操作

## Android Framework 真实案例

在 Android 系统架构中，最经典、最伟大的组合模式实践非 `View` 与 **`ViewGroup`** 视图树体系 莫属！

在 Android 界面开发中：

- `TextView`、`Button`、`ImageView` 等基础控件是 **叶子节点（Leaf）**，它们不能再包含其他子 View。
- `LinearLayout`、`RelativeLayout`、`FrameLayout` 等布局容器是 **容器节点（Composite）**，它们不仅自己是一个 `View`，还可以添加其他的 `View` 或 `ViewGroup`。
- `View` 本身充当了 **抽象构件（Component）**。

#### 一致性体验：

当 Android 系统需要**绘制界面 (**`draw`**)**、**测量尺寸 (**`measure`**)** 或 **传递触摸事件 (**`dispatchTouchEvent`**)** 时，系统只需要向根节点 `DecorView` 发起一次调用，该指令就会沿着 View 树像涟漪一样自动**递归传递**到整棵树中的每一个 View 和 ViewGroup！

## Framework 源码解析

针对组合模式，我们分为 **传统定义方式（标准代码）**、**Android Framework 源码剖析** 以及 **客户端/开发者调用方法** 三部分进行深度拆解。

### 1. 传统定义方式（Java 标准代码实现）

#### 步骤 ①：定义抽象构件类（Component）

```
// 抽象构件：定义叶子与容器的统一接口
public abstract class Component {
    protected String name;

    public Component(String name) {
        this.name = name;
    }

    // 核心业务方法
    public abstract void doOperation();

    // 容器管理方法（叶子节点默认不支持，可抛异常或为空）
    public void add(Component component) {
        throw new UnsupportedOperationException("叶子节点无法添加子节点");
    }

    public void remove(Component component) {
        throw new UnsupportedOperationException("叶子节点无法移除子节点");
    }
}
```

#### 步骤 ②：定义叶子节点类（Leaf）

```
// 叶子节点：树形的终端，真正执行具体业务
public class Leaf extends Component {

    public Leaf(String name) {
        super(name);
    }

    @Override
    public void doOperation() {
        System.out.println("【叶子节点 " + name + "】执行具体的绘制/业务逻辑");
    }
}
```

#### 步骤 ③：定义容器节点类（Composite）

```
import java.util.ArrayList;
import java.util.List;

// 容器节点：持有 Component 集合，并进行递归分发
public class Composite extends Component {
    // 关键点：维护一个 Component 类型的子节点集合
    private final List<Component> children = new ArrayList<>();

    public Composite(String name) {
        super(name);
    }

    @Override
    public void add(Component component) {
        children.add(component);
    }

    @Override
    public void remove(Component component) {
        children.remove(component);
    }

    @Override
    public void doOperation() {
        System.out.println("--> 【容器节点 " + name + "】开始遍历分发方法...");
        // 核心递归调用：统一调用每个子节点的 doOperation()
        for (Component child : children) {
            child.doOperation();
        }
    }
}
```

### 2. Android Framework 源码剖析

在 Android 源码中，`View` 体系完美贯彻了这一设计：

#### ① 抽象构件：`android.view.View`

`View` 是所有 UI 元素的基类，定义了测量、布局、绘制等基础核心行为：

```
public class View implements Drawable.Callback, KeyEvent.Callback, AccessibilityEventSource {

    // 基础绘制入口（所有 View 与 ViewGroup 都拥有）
    public void draw(Canvas canvas) {
        /* ... 绘制背景、自绘内容等 ... */
    }

    // 测量入口
    public final void measure(int widthMeasureSpec, int heightMeasureSpec) {
        onMeasure(widthMeasureSpec, heightMeasureSpec);
    }

    // 触摸事件分发入口
    public boolean dispatchTouchEvent(MotionEvent event) {
        return onTouchEvent(event);
    }
}
```

#### ② 容器构件：`android.view.ViewGroup`

`ViewGroup` 继承自 `View`，既是一个 `View`，也是包含其他 `View` 的容器：

```
public abstract class ViewGroup extends View implements ViewParent, ViewManager {

    // 1. 内部维护子 View 数组
    private View[] mChildren;
    private int mChildrenCount;

    // 2. 实现 ViewManager 接口，提供容器管理能力
    @Override
    public void addView(View child) {
        addView(child, -1);
    }

    public void removeView(View view) {
        /* ... 移除子节点逻辑 ... */
    }

    // 3. 递归分发绘制流程（以 dispatchDraw 为例）
    @Override
    protected void dispatchDraw(Canvas canvas) {
        final int childrenCount = mChildrenCount;
        final View[] children = mChildren;

        // 遍历所有子控件（无论子控件是 TextView 还是子 ViewGroup）
        for (int i = 0; i < childrenCount; i++) {
            final View child = children[i];
            if ((child.mViewFlags & VISIBILITY_MASK) == VISIBLE) {
                // 触发子节点的绘制，形成递归
                drawChild(canvas, child, drawingTime);
            }
        }
    }

    protected boolean drawChild(Canvas canvas, View child, long drawingTime) {
        // 最终调用 child.draw(canvas, this, drawingTime)
        return child.draw(canvas, this, drawingTime);
    }
}
```

### 3. 客户端 / 开发者调用方法

在实际业务开发中，得益于组合模式带来的“一致性”，开发者构建与控制 UI 极其简洁高效：

```
// 1. 创建容器（Composite 节点）
LinearLayout containerLayout = new LinearLayout(context);
containerLayout.setOrientation(LinearLayout.VERTICAL);

// 2. 创建叶子控件（Leaf 节点）
TextView titleTextView = new TextView(context);
titleTextView.setText("标题文本");

Button confirmButton = new Button(context);
confirmButton.setText("确认按钮");

// 3. 构建组合树结构
containerLayout.addView(titleTextView);
containerLayout.addView(confirmButton);

// 4. 一致性调用示例：
// 开发者只需要针对父容器调用一次逻辑，便能透明地作用于全树
containerLayout.setVisibility(View.GONE);  // 递归隐藏整块区域
containerLayout.invalidate();             // 递归触发视图重绘
```

## 调用流程图

下图展示了当系统触发 `draw()` 时，绘制指令在 View 树中的**递归分发流程**：

```
               ┌────────────────────────┐
               │    DecorView (Root)    │
               └───────────┬────────────┘
                           │  draw()
                           ▼
               ┌────────────────────────┐
               │  LinearLayout (Parent) │
               └───────────┬────────────┘
                           │  dispatchDraw() [遍历子节点]
             ┌─────────────┴─────────────┐
             │                           │
             ▼                           ▼
┌────────────────────────┐  ┌────────────────────────┐
│   TextView (Leaf 节点)  │  │ FrameLayout (Composite)│
├────────────────────────┤  └───────────┬────────────┘
│  执行独立的 draw()       │              │  dispatchDraw() [进一步递归]
└────────────────────────┘              ▼
                            ┌────────────────────────┐
                            │   ImageView (Leaf 节点) │
                            ├────────────────────────┤
                            │  执行独立的 draw()       │
                            └────────────────────────┘
```

## 为什么这样设计

1. **统一对待单节点与容器，极大降低使用门槛**： 系统渲染服务（如 ViewRootImpl）不需要区分“当前处理的是 `Button` 还是 `RelativeLayout`”。对根节点触发一次 `measure / layout / draw`，即可透明地完成对整棵视图树的渲染。
2. **遵循开闭原则（OCP），扩展性极强**： 你可以任意增加新的自定义控件（Leaf）或新的自定义布局容器（Composite），完全不需要修改 `View` 和 `ViewGroup` 底层的树遍历调度逻辑。
3. **天然契合层级化结构**： 图形界面（UI 树）、DOM 树、文件目录等数据结构天生具有“部分-整体”的嵌套特性，组合模式是用面向对象语言表达树形结构的最优雅方案。

## Android 中的更多应用

1. `Preference`与 `PreferenceGroup` Android 设置界面的配置体系中，`Preference` 是基本设置项（Leaf），而 `PreferenceCategory` 和 `PreferenceScreen` 继承自 `PreferenceGroup`（Composite），用于构建多层级嵌套的设置菜单。
2. `Menu`与 `SubMenu` 在 Android 菜单体系中，`MenuItem` 代表单菜单项，而 `SubMenu` 既包含子 `MenuItem` 集合，自身又是一个 `MenuItem`，形成了树状菜单。
3. **Java 文件管理体系（**`java.io.File`**）**`File` 类既可以代表一个具体文件，也可以代表一个目录。调用 `file.delete()` 或 `file.length()` 时，不需要关心它是文件还是文件夹。

## 一分钟识别该设计模式

当你在阅读源码或设计架构时，只要发现以下**三大特征**，即可快速判定为组合模式：

1. **统一基类**：容器类（Composite）和叶子类（Leaf）继承自**同一个抽象基类或接口**（如 `ViewGroup` 和 `TextView` 都继承自 `View`）。
2. **持有同类集合**：容器类内部持有一个**基类/接口类型的集合**（如 `ViewGroup` 内部维护 `View[] mChildren` 数组）。
3. **递归调用**：容器类在重写基类核心业务方法时，内部必定通过循环或迭代**递归调用每一个子对象的相同方法**。

## 一句话总结

**“树状嵌套分整体，单项容器一视同仁”** —— 组合模式将个体与容器统一抽象，让复杂的层级结构操作如同一条指令般自动穿透递归全树！
