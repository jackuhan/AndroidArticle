原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484146&idx=1&sn=c54d1729581cac572c41b0bc885ec294&chksm=c3d6b7b7f4a13ea1576ea302b0d51ae674a19b43d4c752eba34e5fd16be26037496f433c5870

# Android设计模式21-备忘录模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-10 07:00

![封面图](Android设计模式21-备忘录模式_img_03.jpg)


## 生活故事引入

玩单机游戏打 Boss 前，你一定会做一件事：**存档（Save）**。

如果不小心被 Boss 击败，你不需要从头开始重新玩，只需选择**读档（Load）**，游戏就会恢复到发起挑战前满血满状态的那一刻。

更酷的是，游戏存档文件把你当时的位置、装备、血量全打包存了下来，但你完全不需要知道存档文件内部的具体二进制格式是如何加密组织的。

这种 **“在不破坏封装性的前提下，捕获一个对象的内部状态，并在该对象之外保存这个状态，以便以后当需要时能将该对象恢复到原先保存的状态”** 的设计，就是 **备忘录模式（Memento Pattern）**。

## 一张图秒懂模式

![](Android设计模式21-备忘录模式_img_01.png)

**“游戏存档”视角拆解**：

| 角色 | 职责 | 游戏类比 | Android 类比 |
| --- | --- | --- | --- |
| **Originator（原发器）** | 需要被保存状态的对象，提供创建和恢复备忘录的方法 | 游戏进度（血量、装备、位置） | `Activity`    / `View`    / `Fragment` |
| **Memento（备忘录）** | 存储原发器内部状态的对象 | 那个“存档文件” | `Bundle`   （存储键值对） |
| **Caretaker（管理者）** | 负责保存和管理备忘录，但不能修改其内容 | 游戏存档列表（管理多个存档） | `Activity`    或系统框架 |

## Android Framework 真实案例

在 Android 开发中，应用随时面临系统资源不足引起的 **Activity 被系统回收（Process Death）**，或者**屏幕旋转引发的 Activity 销毁重建**。

如果用户在填写的长表单界面突然收到电话，回过头发现输入的内容全没了，体验将是灾难性的。

Android 通过 `onSaveInstanceState(Bundle outState)` 与 `onRestoreInstanceState(Bundle savedInstanceState)` 机制完美解决了这个问题：

- **发起人（Originator）**：`Activity` 和 `View`（它们拥有需要被保存的内部 UI 状态）；
- **备忘录（Memento）**：`Bundle` 对象（专门用来保存 Key-Value 状态快照）；
- **管理者（Caretaker）**：系统底层服务 `ActivityManagerService` / `ActivityRecord`（负责在内存或持久化数据中持有 Bundle，并在 Activity 重建时传回）。

## Framework 源码解析

### 1. 传统源码实现方法（未引入备忘录模式）

假设没有备忘录模式，外部如果想在 Activity 销毁前把 UI 状态存起来，必须强行暴露出内部所有的私有变量：

```
// 传统强耦合方式：破坏封装性，且外部管理者需要手动读写私有变量
public class UnsafeActivity {
    // 为了让外部 Caretaker 能够保存状态，不得不把私有变量公开
    public String mEditTextContent;
    public int mScrollPosition;
    public boolean mIsCheckBoxChecked;

    // 外部管理者直接访问内部细节...
}
```

- **痛点分析**：

- **严重破坏封装性**：类的私有状态被迫向外暴露，任何外部代码都可以随意修改这些数据。
- **高耦合与脆弱性**：每当 `Activity` 内部增加一个需要保存的变量（如新加入一个选中的 Tab 索引），外部负责保存和恢复的代码都必须同步修改。

### 2. 设计模式源码实现（Android 框架 `Bundle` 解耦）

Android 框架把状态捕获与恢复的职责全部封装在 `Activity` 和 `View` 内部，通过 `Bundle` 传递状态，完美保障了类的封装性。

#### 步骤 ①：定义备忘录载体 `Bundle`（Memento）

```
// android.os.Bundle.java (备忘录对象)
// 内部通过 ArrayMap<String, Object> 安全封存 Key-Value 数据，隐藏底层序列化细节
public final class Bundle extends BaseBundle implements Cloneable, Parcelable {
    // 专门提供安全存取的接口
    public void putString(@Nullable String key, @Nullable String value) { ... }
    public String getString(@Nullable String key) { ... }
}
```

#### 步骤 ②：发起人 `Activity` 创建与恢复快照（Originator）

```
// android.app.Activity.java (发起人)
public class Activity extends ContextThemeWrapper {

    // 1. 发生异常销毁前，创建备忘录（快照）
    protected void onSaveInstanceState(@NonNull Bundle outState) {
        // 保存 Activity 自身的状态
        outState.putBundle(WINDOW_HIERARCHY_TAG, mWindow.saveHierarchyState());

        // 递归保存 View 树的状态（每个 View 自己捕获自己的状态）
        View view = mWindow.getCurrentFocus();
        if (view != null) {
            outState.putInt(SAVED_DIALOG_KEY, ...);
        }
    }

    // 2. 重建时，根据备忘录恢复内部状态
    protected void onRestoreInstanceState(@NonNull Bundle savedInstanceState) {
        if (mWindow != null) {
            Bundle windowState = savedInstanceState.getBundle(WINDOW_HIERARCHY_TAG);
            if (windowState != null) {
                // 恢复窗口和 View 树的状态
                mWindow.restoreHierarchyState(windowState);
            }
        }
    }
}
```

#### 步骤 ③：`View` 自身的备忘录机制（以 `EditText` 为例）

```
// android.widget.TextView.java
public class TextView extends View {

    // 保存内部特有状态（如当前输入的文本、光标位置）
    @Override
    public Parcelable onSaveInstanceState() {
        Parcelable superState = super.onSaveInstanceState();
        SavedState ss = new SavedState(superState);
        ss.text = mText.toString(); // 保存当前文本
        ss.selStart = getSelectionStart(); // 保存光标起始位置
        return ss;
    }

    // 从快照恢复
    @Override
    public void onRestoreInstanceState(Parcelable state) {
        SavedState ss = (SavedState) state;
        super.onRestoreInstanceState(ss.getSuperState());
        setText(ss.text); // 恢复文本
        setSelection(ss.selStart); // 恢复光标位置
    }
}
```

### 3. 客户端调用方法

开发者在使用时，完全无需关心底层系统是如何打包和转移数据的，只需要在回调中对 `Bundle` 进行存取：

#### Kotlin 调用代码：

```
class FormActivity : AppCompatActivity() {

    private var currentStep = 1

    // 1. 异常销毁前：打快照存档
    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        // 将私有状态存入备忘录 Bundle
        outState.putInt("KEY_STEP", currentStep)
    }

    // 2. 重新创建后：读档恢复
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_form)

        // 从备忘录 Bundle 读取快照还原状态
        savedInstanceState?.let { bundle ->
            currentStep = bundle.getInt("KEY_STEP", 1)
        }
    }
}
```

#### Java 调用代码：

```
@Override
protected void onSaveInstanceState(@NonNull Bundle outState) {
    super.onSaveInstanceState(outState);
    outState.putInt("KEY_STEP", currentStep);
}

@Override
protected void onRestoreInstanceState(@NonNull Bundle savedInstanceState) {
    super.onRestoreInstanceState(savedInstanceState);
    currentStep = savedInstanceState.getInt("KEY_STEP", 1);
}
```

## 调用流程图

![](Android设计模式21-备忘录模式_img_02.jpg)

## 为什么这样设计

1. **保护对象封装性**：`Bundle` 作为中介，保存了对象内部的私有数据，但外界无法也不需要修改内部的业务逻辑，实现了数据的封装隐藏。
2. **简化了状态恢复的复杂度**：发起人对象（`Activity` / `View`）自己最清楚哪些属性需要保存、哪些不需要。由它们自己负责存取，职责非常明确（符合**单一职责原则**）。
3. **黑盒化管理者**：系统框架层（`ActivityManagerService`）充当 Caretaker，它只需要关心“把 `Bundle` 保存好，并在合适的时候还给 `Activity`”，完全不需要知道 `Bundle` 里面究竟装了些什么。

## Android 中的更多应用

- `Canvas.save()` 与 `Canvas.restore()`： 在自定义 View 绘制时，通过 `canvas.save()` 抓取当前画布的坐标系、矩阵与剪切区域快照（保存到内部的栈中），做完旋转/缩放平移绘制后，调用 `canvas.restore()` 一键恢复到之前的画布坐标系状态。
- `WebHistoryItem` (WebView 历史记录快照)： `WebView` 的 `saveState(Bundle)` 和 `restoreState(Bundle)` 方法，用于打包保存当前的网页浏览历史堆栈与页面滚动位置。
- `Fragment.SavedState`： `FragmentManager` 在进行 Fragment 替换或销毁时，利用 `saveFragmentInstanceState(Fragment)` 生成 `SavedState` 快照，用于在后续重新附着该 Fragment 时还原数据。

## 一分钟识别该设计模式

当你阅读源码或设计架构时，满足以下 3 个特征即可判定为**备忘录模式**：

1. **存在快照数据结构**：有一个专门的数据容器类（如 `Bundle`、`SavedState`、`Memento`），用来封存内部状态；
2. **提供创建与恢复接口**：发起人对象拥有 `saveState()` / `createMemento()` 建立快照，以及 `restoreState()` / `setMemento()` 还原快照的方法；
3. **管理者隔离存储**：存好的快照对象被交由第三方管理者（如 `AMS`、`Stack` 栈）代为保管，管理者不参与快照内部数据的读取与修改。

## 一句话总结

打个快照存起来，随时无缝读档还原——备忘录模式是在不打破封装的前提下，实现状态备份与悔棋撤销的最佳方案。
