原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484038&idx=1&sn=d34599ff65d66e5a0646717fb6c34a2f&chksm=c3d6b7c3f4a13ed5cb95212edf053ce007a697b6bceebff052fe33e785c6fbf4c20e4384acf7

# Android设计模式16-状态模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-02 18:30

![封面图](Android设计模式16-状态模式_img_03.jpg)


## 生活故事引入

去自动售货机买饮料时，售货机通常有 3 种状态：**未投币**、**已投币**、**已售罄**。

当你在不同状态下按下“选择商品”按钮时，售货机的反应完全不同：

- **未投币状态**下按按钮：屏幕提示“请先投币”；
- **已投币状态**下按按钮：吐出饮料，找零，状态自动变更为“未投币”；
- **已售罄状态**下按按钮：屏幕提示“商品已售完”，退回硬币。

同样的动作（按按钮），在不同状态下引发了截然不同的行为！如果把这些判断全写在一起，代码会被 `if-else` 或 `switch` 彻底挤爆。

而状态模式（State Pattern）的思路是：**将每种状态抽离成独立的“状态类”，让对象在内部状态改变时，自动切换对应的行为类**。

## 一张图秒懂模式

![](Android设计模式16-状态模式_img_01.png)

**交通信号灯”视角拆解**：

| 角色 | 职责 |
| --- | --- |
| 红绿灯类比 | Android StateMachine 类比 |
| **Context（上下文）** | 持有当前状态，委托状态处理请求 |
| 路口（灯在哪不重要，重要的是灯的颜色） | `StateMachine`    本身 |
| **State（抽象状态）** | 定义所有状态的统一行为接口 |
| “灯的颜色”这个抽象概念 | `State`    抽象类 |
| **ConcreteState（具体状态）** | 封装特定状态下的行为逻辑 |
| 红灯/绿灯/黄灯各自的行为 | `DefaultState`   、`InactiveState`    等 |
| **Client（客户端）** | 触发状态切换或发送消息 |
| 交通管制中心（控制灯变颜色） | 系统服务（发送消息触发状态切换） |

## Android Framework 真实案例

Android 系统底层对于 **Wi-Fi 状态管理**（`WifiStateMachine`）以及 **蓝牙连接流转**（`BluetoothStateMachine`）的处理，是状态模式最顶级的落地场景。

Wi-Fi 的连接过程包含大量状态：`DisabledState`（已关闭）、`EnablingState`（开启中）、`EnabledState`（已开启）、`ConnectedState`（已连接）、`DisconnectingState`（断开中）等。

系统通过 `com.android.internal.util.StateMachine` 框架，为每个状态都建立了一个独立的 `State` 类。每当收到系统消息（如 IP 获取成功、信号断开、用户点击关闭）时，由**当前状态对象**决定如何响应并触发状态跳转。

## Framework 源码解析

### 1. 传统源码实现方法（未引入状态模式）

假设 Android 没有引入状态模式，而是采用传统的硬编码条件判断来管理 Wi-Fi 状态：

```
// 传统硬编码方式：通过巨型 switch-case 分支控制行为与状态跳转
public class TraditionalWifiManager {
    public static final int STATE_DISCONNECTED = 0;
    public static final int STATE_CONNECTING = 1;
    public static final int STATE_CONNECTED = 2;

    private int mCurrentState = STATE_DISCONNECTED;

    // 处理“点击连接”事件
    public void handleConnect() {
        switch (mCurrentState) {
            case STATE_DISCONNECTED:
                System.out.println("开始发起 Wi-Fi 连接...");
                mCurrentState = STATE_CONNECTING; // 手动切换状态
                break;
            case STATE_CONNECTING:
                System.out.println("正在连接中，请勿重复点击");
                break;
            case STATE_CONNECTED:
                System.out.println("已经连接成功，无需再次连接");
                break;
        }
    }

    // 处理“连接断开”事件
    public void handleDisconnect() {
        switch (mCurrentState) {
            case STATE_DISCONNECTED:
                System.out.println("未连接，无需断开");
                break;
            case STATE_CONNECTING:
            case STATE_CONNECTED:
                System.out.println("正在断开连接...");
                mCurrentState = STATE_DISCONNECTED;
                break;
        }
    }
}
```

- **痛点分析**：

- **代码极度膨胀且难维护**：每新增一个行为（如 `handleIpAcquired`），都需要写一遍完整的 `switch-case` 分支；每新增一个状态（如 `STATE_AUTHENTICATING`），每个事件方法都要加新的判断逻辑。
- **状态流转隐蔽且易出错**：状态修改散落在各个方法的 `case` 中，缺少统一的切换和生命周期钩子（如进入/退出状态时的初始化），容易发生非法状态跳转。

### 2. 设计模式源码实现（Android 框架 StateMachine 解耦）

Android 系统源码通过抽象出 `State` 接口与 `StateMachine` 上下文，实现了状态逻辑的完全解耦。

#### 步骤 ①：定义状态基类 `State`

```
// com.android.internal.util.State.java (状态抽象类)
public class State implements IState {
    @Override
    public void enter() { // 进入该状态时的初始化回调 }

    @Override
    public void exit() { // 离开该状态时的清理回调 }

    @Override
    public boolean processMessage(Message msg) { 
        return NOT_HANDLED; // 由具体的子类去重写处理消息
    }
}
```

#### 步骤 ②：具体状态类实现（以 `ConnectedState` 为例）

```
// android/net/wifi/WifiStateMachine.java (具体状态实现)
class ConnectedState extends State {
    @Override
    public void enter() {
        // 进入已连接状态，更新系统 UI 并广播状态改变
        updateNetworkCapabilities();
    }

    @Override
    public boolean processMessage(Message message) {
        switch (message.what) {
            case CMD_DISCONNECT:
                // 收到断开指令，自动切换到 DisconnectingState 状态
                transitionTo(mDisconnectingState);
                return HANDLED;

            case CMD_IP_CONFIGURATION_LOST:
                // IP 丢失，切换到 L2ConnectedState 重新获取 IP
                transitionTo(mL2ConnectedState);
                return HANDLED;
        }
        // 当前状态无法处理的消息，抛给父状态处理
        return NOT_HANDLED; 
    }
}
```

#### 步骤 ③：环境上下文 `StateMachine` 控制流转

```
// com.android.internal.util.StateMachine.java (Context 上下文)
public class StateMachine {

    private SmHandler mSmHandler;

    // 切换当前状态
    protected final void transitionTo(IState destState) {
        mSmHandler.transitionTo(destState);
    }

    // 消息分发：将消息发送给当前状态去处理
    public final void sendMessage(Message msg) {
        mSmHandler.sendMessage(msg);
    }
}
```

### 3. 客户端调用方法

外部系统或服务向状态机发送消息指令，无需关心当前是什么状态以及内部如何跳转：

#### Kotlin 调用代码：

```
// 1. 实例化 Wi-Fi 状态机 (Context)
val wifiStateMachine = WifiStateMachine(context)

// 2. 启动状态机 (自动进入初始状态并触发 enter 回调)
wifiStateMachine.start()

// 3. 向状态机发送消息（事件驱动）
// 状态机会自动将消息分发给“当前状态”的 processMessage() 去处理
wifiStateMachine.sendMessage(CMD_START_CONNECT)

// 当网络断开时，再次发送消息，触发状态机自动 transitionTo 到断开状态
wifiStateMachine.sendMessage(CMD_DISCONNECT)
```

#### Java 调用代码：

```
// 实例化并启动状态机
WifiStateMachine wifiStateMachine = new WifiStateMachine(context);
wifiStateMachine.start();

// 发送指令触发状态流转
wifiStateMachine.sendMessage(WifiStateMachine.CMD_START_CONNECT);
```

## 调用流程图

![](Android设计模式16-状态模式_img_02.png)

## 为什么这样设计

1. **消灭臃肿的分支逻辑**：将独立状态的代码解耦到各自的 `State` 类中，彻底消除了巨型 `if-else` 与 `switch-case` 块。
2. **显式化状态流转与生命周期**：通过 `transitionTo()` 明确驱动状态变更，配合 `enter()` 与 `exit()` 钩子，让状态切换时的初始化与资源清理逻辑非常清晰。
3. **遵循单一职责与开闭原则（SRP & OCP）**：每一个 `State` 类只关注自己状态下的行为。如果新增一种状态（如 `L2ConnectedState`），只需新建一个 `State` 类加入状态机，无需修改已有状态代码。

## Android 中的更多应用

- `MediaPlayer`状态管理：`MediaPlayer` 拥有 `Idle`, `Initialized`, `Prepared`, `Started`, `Paused`, `Stopped` 等多种状态。在 `Paused` 状态下调用 `start()` 会恢复播放，而在 `Stopped` 状态下直接调用 `start()` 则会引发异常报错。
- View 的 `StateListDrawable` (Selector)：Android 根据 View 的状态（`state_pressed`, `state_focused`, `state_enabled`）自动切换对应的背景 Drawable。
- 蓝牙协议栈 (`BluetoothStateMachine`)：管理蓝牙的 `Disconnected` ➔ `Connecting` ➔ `Connected` ➔ `Disconnecting` 等复杂连接状态。
- 下载/音视频 SDK：处理任务的 `Idle` ➔ `Downloading` ➔ `Paused` ➔ `Completed` ➔ `Error` 状态流转。

## 一分钟识别该设计模式

当你阅读源码或设计业务逻辑时，满足以下 3 个特征即可判定为**状态模式**：

1. **行为依赖状态**：对象的行为会随着内部属性（状态）改变而改变；
2. **状态独立成类**：不再使用 `int` 或 `String` 结合条件判断来代表状态，而是为每个状态定义独立的类/接口（如 `State`）；
3. **状态自驱动切换**：在状态对象内部处理完消息后，有权主动触发 `transitionTo()` 将 Context 的状态切换到下一个状态。

## 一句话总结

**把状态抽成独立类，将复杂的条件分支转化为状态间的自驱动流转——状态模式是解决复杂状态机与行为切换的最佳武器。**
