原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484071&idx=1&sn=0eb9163186594cf5e392d134df04f2ce&chksm=c3d6b7e2f4a13ef4486dea9a44a0b45bef4e164107c67dbfffb1839c8dc68fb8c4a069bd6846

# Android设计模式20-命令模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-05 10:10

![封面图](Android设计模式20-命令模式_img_03.jpg)


## 生活故事引入

去餐厅吃饭时，你不会直接冲进后厨对厨师大喊：“炒一份宫保鸡丁！”

而是由服务员拿出一张**点菜单（Command 对象）**，写上你的需求，然后将点菜单送到后厨的**订单队列**中。厨师按照订单顺序依次做菜。如果此时你想取消点餐，只要菜还没下锅，服务员就可以直接从队列中撤回这张点菜单。

在这套流程中，**点菜单把“点菜请求”包装成了一个独立的对象**。它实现了“顾客（请求发送者）”与“厨师（请求执行者）”的彻底解耦，使得请求可以排队、延迟执行、记录日志，甚至随时撤销。

这种“把一个请求封装为一个对象，从而让你可用不同的请求对客户进行参数化、对请求排队或记录请求日志，以及支持可撤销的操作”**的设计，就是**命令模式（Command Pattern）。

## 一张图秒懂模式

![](Android设计模式20-命令模式_img_01.png)

| 角色 | 职责 | 遥控器类比 | Android 类比 |
| --- | --- | --- | --- |
| **Command（命令接口）** | 定义执行的统一规范（`execute`、`undo`） | “按钮”的标准（按下后要执行） | `Runnable` 接口 |
| **ConcreteCommand（具体命令）** | 封装具体的操作请求，持有 Receiver 引用 | “音量+按钮” / “频道+按钮” | 匿名 `Runnable` 或自定义 `Runnable` 实现 |
| **Receiver（接收者）** | 真正执行工作的对象 | 电视（负责音量/频道/电源的硬件） | `Handler`、`View`   、`Activity` |
| **Invoker（调用者）** | 持有命令对象，并在合适时机调用 `execute` | 遥控器（持有按钮，等待你按） | `Handler`（持有消息队列，Looper 执行） |
| **Client（客户端）** | 创建具体命令并绑定 Receiver | 你（按下按钮的人） | 你的业务代码 |

## Android Framework 真实案例

在 Android 中，最频繁使用的**线程间通信机制 `Handler` 以及 按键输入事件系统（`InputManagerService`），都是命令模式的绝佳体现。

以 `Handler.post(Runnable)` 为例：

- **命令接口（Command）**：`java.lang.Runnable` 接口（核心方法 `run()` 相当于 `execute()`）；
- **具体命令（Concrete Command）**：你传入的 `Runnable` 匿名内部类或 Lambda 表达式；
- **命令调用者/排队者（Invoker）**：`Handler` + `MessageQueue` + `Looper`；
- **命令接收者（Receiver）**：`Runnable` 内部持有的具体业务逻辑或 UI 控件。

发送方无需关注目标线程何时执行、怎么执行，只需要把操作打包成 `Runnable`（命令）丢进 `MessageQueue` 中排队即可。

## Framework 源码解析

### 1. 传统源码实现方法（未引入命令模式）

假设没有命令模式，线程间如果需要互相传递和执行逻辑，通常只能写死方法直接硬编码调用：

```
// 传统硬编码方式：发送者与接收者强耦合，无法排队或延迟执行
public class ThreadWorker {
    private UIController mController;

    public void doWorkOnBackgroundThread() {
        // 在后台线程做完耗时任务后
        String result = "网络数据";

        // 硬编码直接强行同步调用 UI 线程方法（无队列、无延迟、无法取消）
        mController.updateUI(result); 
    }
}
```

- **痛点分析**：

- **强耦合与无法异步排队**：发送者必须直接依赖接收者，无法将任务放入队列（Queue）中按顺序异步处理。
- **缺乏扩展性**：无法实现任务延迟（`postDelayed`）、任务取消（`removeCallbacks`）或任务取消恢复。

### 2. 设计模式源码实现（Android 框架命令模式解耦）

Android 框架通过 `Runnable` 与 `Message` 将请求命令对象化，实现了线程与任务的高效解耦。

#### 步骤 ①：命令接口与包装类 `Runnable` / `Message`

```
// java.lang.Runnable.java (抽象命令接口)
@FunctionalInterface
public interface Runnable {
    // 命令执行的统一入口
    public abstract void run(); 
}

// android.os.Message.java (命令对象的载体)
public final class Message implements Parcelable {
    public int what;
    // Message 内部持有了 Runnable 命令对象
    /*package*/ Runnable callback; 
    // 命令的接收者/调度者
    /*package*/ Handler target; 
}
```

#### 步骤 ②：命令调用者 `Handler` 负责包装并发送命令

```
// android.os.Handler.java (Invoker 调用者)
public class Handler {

    // 1. 客户端提交命令：post(Runnable)
    public final boolean post(@NonNull Runnable r) {
        return sendMessageDelayed(getPostMessage(r), 0);
    }

    // 2. 将 Runnable 命令包装进 Message 命令容器中
    private static Message getPostMessage(Runnable r) {
        Message m = Message.obtain();
        m.callback = r; // 将 Runnable 赋值给 Message 的 callback 属性
        return m;
    }

    // 3. 将命令对象推入 MessageQueue 队列排队
    public boolean sendMessageAtTime(@NonNull Message msg, long uptimeMillis) {
        MessageQueue queue = mQueue;
        return enqueueMessage(queue, msg, uptimeMillis);
    }

    // 4. 当 Looper 从队列中取出命令时，触发命令分发
    public void dispatchMessage(@NonNull Message msg) {
        if (msg.callback != null) {
            // 触发具体命令的执行！
            handleCallback(msg); 
        } else {
            handleMessage(msg);
        }
    }

    private static void handleCallback(Message message) {
        // 核心：执行命令对象自身的 run() 方法！
        message.callback.run(); 
    }
}
```

> `sendMessageDelayed` 和 `sendMessageAtTime` 都是 `Handler` 用于发送定时消息的方法，它们最核心的区别在于**如何定义消息的执行时间**。`sendMessageDelayed`定义的是“从现在起延迟多久执行”，而 **`sendMessageAtTime`** 定义的是“在未来的哪个绝对时间点执行”

### 3. 客户端调用方法

外部客户端调用时，只需要将具体的业务逻辑“打包”成 `Runnable` 命令对象提交：

#### Kotlin 调用代码：

```
val handler = Handler(Looper.getMainLooper())

// 1. 创建命令并排队提交 (Post 命令)
val command = Runnable {
    // 真正的接收者逻辑：更新 UI
    textView.text = "数据加载完成"
}

// 2. 发送命令（支持延迟、排队）
handler.postDelayed(command, 1000)

// 3. 随时撤销/取消命令（命令模式的核心优势）
handler.removeCallbacks(command)
```

#### Java 调用代码：

```
Handler handler = new Handler(Looper.getMainLooper());

// 将请求封装为 Runnable 命令对象
Runnable taskCommand = new Runnable() {
    @Override
    public void run() {
        // 执行接收者逻辑
        updateUI();
    }
};

// 提交命令至消息队列
handler.post(taskCommand);
```

## 调用流程图

![](Android设计模式20-命令模式_img_02.jpg)

## 为什么这样设计

1. **请求发送者与接收者解耦**：发送命令的代码（如后台子线程）完全不需要知道命令何时执行、在哪个具体方法中执行，打破了强依赖。
2. **支持命令队列与异步调度**：命令被包装为对象后，可以天然地放入 `MessageQueue` 中进行优先级排序、延迟触发（`postDelayed`）或按序轮询。
3. **支持撤销与生命周期控制**：因为命令是具体的对象实例，在 Activity 销毁时可以通过 `handler.removeCallbacks(runnable)` 轻松取消未执行的命令，有效防止内存泄漏。

## Android 中的更多应用

- `View.post(Runnable)`：将布局测量或绘制完成后要执行的代码封装为 `Runnable` 命令，排队挂载到 `ViewRootImpl` 的帧绘制队列中。
- `InputManagerService` 输入事件分发：用户的按键或触摸屏动作被系统封装为 `KeyEvent` / `MotionEvent` 命令对象，在 Native 层与 Java 层之间的 `InputChannel` 管道中排队传递。
- `WorkManager` / `JobScheduler`：将复杂的后台任务（如数据库同步、文件上传）封装为 `WorkRequest` 命令对象，存入数据库并由系统统一调度执行。
- 撤销/重做机制 (`UndoManager`)：文本编辑器或画板应用中，将用户的每一次输入/撤销动作封装为 `UndoOperation` 命令对象，压入栈中实现撤销/重做。

## 一分钟识别该设计模式

当你阅读源码或设计架构时，满足以下 3 个特征即可判定为**命令模式**：

1. **行为被抽象为对象**：存在一个核心接口（如 `Runnable`、`Command`、`Action`），内部包含 `run()`、`execute()` 或 `perform()` 等核心执行方法；
2. **命令管理者持有队列**：存在一个调度者或队列（如 `Handler`、`MessageQueue`、`CommandPool`），负责接收、储存和分发这些命令对象；
3. **延迟/异步执行**：命令的“创建时刻”与“真正执行时刻”在时间和空间上是分离的。

## 一句话总结

**把请求与动作打包成可传递、可排队的对象，实现发号施令与具体执行的彻底解耦——命令模式是异步调度与事件驱动架构的灵魂。**
