原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484011&idx=1&sn=d7cfab19f45dcd5b341cc77e9ea2b9aa&chksm=c3d6b72ef4a13e387de2551005ed7f6f2a9b447a197eb32ca270179adcff5d1fd8bc20bea3f4

# Android设计模式14-桥接模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-29 09:41

![封面图](Android设计模式14-桥接模式_img_03.jpg)


## 生活故事引入

假设你要为房间安装灯具，手头有 **3 种开关**（按钮开关、触摸开关、智能 App 开关）和 **3 种灯**（LED 灯、白炽灯、霓虹灯）。

如果采用传统的**继承方式**：

你需要为每一种组合都写一个子类 —— `按钮LED灯`、`按钮白炽灯`、`触摸LED灯`……这就需要  个类！如果后续增加到 10 种开关和 10 种灯，类的数量会爆炸式增长到 100 个。

而如果采用**桥接模式（组合方式）**：

我们把“开关（控制抽象）”和“灯（执行实现）”**解绑分家**。开关内部持有一盏“灯”的抽象接口。无论开关怎么变，灯怎么变，两边各自独立扩展，总共只需要  个类！

这种**将抽象部分与实现部分分离，使它们都可以独立变化**的设计，就是**桥接模式**。

## 一张图秒懂模式

![image](Android设计模式14-桥接模式_img_01.png)**“解绑分家”视角拆解**：

| 角色 | 职责 | 盖楼类比 | Android 类比 |
| --- | --- | --- | --- |
| **Abstraction（抽象）** | 定义“做什么”的接口 | 老板的“盖楼”决策 | `Window`    抽象类 |
| **RefinedAbstraction（细化抽象）** | 抽象的具体形态 | “盖住宅”/“盖商场” | `PhoneWindow`   （`Window`    的唯一实现子类） |
| **Implementor（实现接口）** | 定义“怎么做”的规范 | 施工队的“施工标准” | `WindowManager`    接口 |
| **ConcreteImplementor（具体实现）** | 真正的干活逻辑 | 施工队的具体施工方案 | `WindowManagerImpl`    → `WindowManagerGlobal`    → WMS |

## Android Framework 真实案例

在 Android 系统中，**窗口展示**是一个典型的双维度变化场景：

1. **抽象维度（做什么）**：应用层需要不同类型的窗口容器（如 Activity 的 `PhoneWindow`、`Dialog` 窗口、`PopupWindow` 等），它们负责定义窗口的属性、背景、标题栏和 UI 布局结构。
2. **实现维度（怎么做）**：底层系统需要把窗口真正渲染到屏幕上（如 `WindowManagerImpl` 协调 `WindowManagerService` 进行 Surface 图层绘制、Z轴排序、屏幕触控事件分发等）。

如果把 UI 容器逻辑和 WMS 系统渲染逻辑硬编码绑在一起，系统架构会变得臃肿不堪。Android 框架通过 `Window` 抽象类内部持有 `WindowManager` 接口，将两者桥接解耦。

## Framework 源码解析

### 1. 传统源码实现方法（未引入桥接模式）

假设 Android 没有使用桥接模式，而是通过多重继承或硬编码强耦合方式来实现：

```
// 传统强耦合方式：将 UI 窗口逻辑与 WMS 系统渲染逻辑写死在一起
public class PhoneWindowWithWMS {
    // 既要处理应用层的 View 布局渲染...
    public void setContentView(int layoutResID) {
        // 解析 XML...
    }

    // 又要亲自去和系统的 WindowManagerService (WMS) 进行 IPC 通信排版...
    public void addToWMS() {
        IWindowSession session = WindowManagerGlobal.getWindowSession();
        // 直接调用底层 Native 图层和 Binder 逻辑
        session.addToDisplay(...); 
    }
}
```

- **痛点分析**：

- **类爆炸（Class Explosion）**：如果有  种窗口类型（PhoneWindow, DialogWindow, AppWidgetWindow），又有  种系统渲染引擎（WMS, Embedded Window, Testing Mock Window），需要写  个具体类。
- **严重违背单一职责**：窗口容器类既懂 UI 视图，又懂系统底层的 Binder IPC 与 Surface 绘制，无法独立测试和扩展。

### 2. 设计模式源码实现（Android 框架桥接解耦）

Android 框架将窗口划分为 `Window`**（抽象层）** 和 `WindowManager`**（实现层）**，两者通过组合关系建立“桥梁”。

#### 步骤 ①：抽象层基类 `Window`（持有实现层接口）

```
// android.view.Window.java (抽象部分)
public abstract class Window {
    
    // 桥接纽带：内部持有实现部分的接口引用
    private WindowManager mWindowManager;
    private Context mContext;

    // 设置桥接的具体实现类
    public void setWindowManager(WindowManager wm, IBinder appToken, String appName, boolean hardwareAccelerated) {
        // 创建具体的 WindowManagerImpl 实现类，并与当前 Window 建立关联
        mWindowManager = ((WindowManagerImpl) wm).createLocalWindowManager(this);
    }

    public WindowManager getWindowManager() {
        return mWindowManager; // 获取桥接的实现类
    }

    // 抽象层的业务方法（由子类如 PhoneWindow 实现）
    public abstract void setContentView(int layoutResID);
}
```

#### 步骤 ②：扩充抽象类 `PhoneWindow`

```
// com.android.internal.policy.PhoneWindow.java (扩充抽象部分)
public class PhoneWindow extends Window {

    @Override
    public void setContentView(int layoutResID) {
        // 专注于 UI 视图容器的构建 (DecorView)
        if (mContentParent == null) {
            installDecor();
        }
        mLayoutInflater.inflate(layoutResID, mContentParent);
    }
}
```

#### 步骤 ③：实现层接口与具体实现类

```
// android.view.WindowManager.java (实现部分接口)
public interface WindowManager extends ViewManager {
    // 定义底层真正的排版与渲染接口
}

// android.view.WindowManagerImpl.java (具体实现部分)
public final class WindowManagerImpl implements WindowManager {
    
    // 桥接桥梁：持有 WindowManagerGlobal，由它最终向底层 WMS 发送指令
    private final WindowManagerGlobal mGlobal = WindowManagerGlobal.getInstance();
    private final Window mParentWindow;

    public WindowManagerImpl(Window parentWindow) {
        mParentWindow = parentWindow;
    }

    @Override
    public void addView(View view, ViewGroup.LayoutParams params) {
        // 将具体的窗口添加和渲染任务委托给 WindowManagerGlobal -> WMS 处理
        mGlobal.addView(view, params, mContext.getDisplay(), mParentWindow);
    }
}
```

### 3. 客户端调用方法

在 Activity 启动过程中，框架自动完成了抽象与实现的“桥接”组装：

#### ☕ Java / 📱 Kotlin 框架层调用逻辑：

```
// ActivityThread.java 中启动 Activity 的过程（源码逻辑）

// 1. 创建抽象部分产品：PhoneWindow
val window: Window = PhoneWindow(activityContext)

// 2. 获取系统服务的 WindowManager 实现
val wm = activityContext.getSystemService(Context.WINDOW_SERVICE) as WindowManager

// 3. 关键桥接绑定：将 WindowManagerImpl 注入到 PhoneWindow 中
window.setWindowManager(wm, token, name, hardwareAccelerated)

// 4. 业务层使用：通过 PhoneWindow 操作 UI
window.setContentView(R.layout.activity_main)

// 5. 渲染层使用：通过桥接的 WindowManager 将 UI 添加到底层 WMS 展现
window.windowManager.addView(decorView, layoutParams)
```

## 调用流程图

![](Android设计模式14-桥接模式_img_02.png)

## 为什么这样设计

1. 避免类爆炸，复杂度从 ******** 降至 ：

`Window` 衍生出的子类（`PhoneWindow`）可以自由扩充；`WindowManager` 衍生出的实现（`WindowManagerImpl`、`MockWindowManager`）也可以自由扩充。两者互不影响。

1. **符合开闭原则（Open-Closed Principle, OCP）**：

如果 Android 未来要在全新的设备（如 AR/VR 眼镜）上支持一套全新的窗口渲染引擎，只需扩展一个新的 `VRWindowManagerImpl` 实现类即可，现有的 `PhoneWindow` 和 `Dialog` 业务代码**一行都不需要改动**。

1. **运行时动态组合**：

可以通过 `setWindowManager()` 在运行时动态为 `Window` 替换不同的 `WindowManager` 实现，提高了框架的灵活性。

## Android 中的更多应用

- `Drawable` 与 **`Paint`** / `Canvas`：

`Drawable`（如 `BitmapDrawable`、`ColorDrawable`）作为 UI 图像抽象，内部持有一套绘制引擎（`Canvas` 和 `Paint` 实现层），决定如何绘制在不同的 Surface 上。

- `Adapter` 架构（如 `RecyclerView` 与 `Adapter`）：

`RecyclerView` 专注于列表的滚动、回收与布局排版（抽象 UI）；而 `Adapter` 专注于数据集绑定与 View 创建（具体实现）。两者通过 `setAdapter()` 建立桥接。

- `MediaPlayer` 与 Native 播放引擎：

Java 层的 `MediaPlayer` 是抽象控制类，底层通过 JNI 桥接连接 C++ 层的 `Stagefright` 或 `NuPlayer` 播放器具体实现引擎。

- HAL（硬件抽象层）架构：

Android 框架层的系统服务（如 `CameraService`）与底层的 Linux 硬件驱动（如 `Camera HAL`）之间也是典型的桥接设计，屏蔽不同芯片厂商的硬件差异。

## 一分钟识别该设计模式

当你阅读源码或设计架构时，满足以下 3 个特征即可判定为**桥接模式**：

1. **存在两个独立变化的维度**：类系统中明显存在“业务/功能抽象”与“具体底层实现”两条独立的继承树；
2. **Has-A 替换 Is-A**：抽象类内部持有实现类接口的引用（如 `Window` 持有 `WindowManager`）；
3. **委托执行**：抽象类的方法实现中，会将具体的操作**委托**给持有的实现类接口去执行（如 `window.getWindowManager().addView()`）。

## 一句话总结

**拆开“做什么”与“怎么做”，用组合代替继承，让抽象与实现各自自由演进——桥接模式是解耦多维变化的设计利器。**
