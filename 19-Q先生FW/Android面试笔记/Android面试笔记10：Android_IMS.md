原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483772&idx=1&sn=a676700f07d4fe443f9c38b802608f8f&chksm=f40bf187c37c7891e5a812a1b42ff771d17600d23c9172f601fee28cd475aa3cba03e1c5a91e

# Android面试笔记10：Android IMS

公众号：Q先生的奇思妙想 | 作者：Q先生的感恩 | 发布时间：2026-11-09 11:57

![封面图](Android面试笔记10：Android_IMS_img_01.jpg)


Android 15 InputManagerService

流程详解 & 面试经典题详解

基于 AOSP android-15.0.0 分支（API 35）输入子系统源码梳理

# 第一部分　InputManagerService（IMS）完整流程详解

## 一、整体架构

Android 输入事件从内核到应用经历 5 层，核心代码分 Java 层（IMS 服务壳）与 Native 层（真正干活的 inputflinger）：

Linux Kernel (evdev 驱动, /dev/input/eventX)

↓ (read/epoll)

EventHub        —— native, 读设备节点 + 设备插拔监听

↓ RawEvent

InputReader     —— native 线程 "InputReader", 事件加工: Key/Motion, 坐标变换

↓ notifyKey / notifyMotion

InputDispatcher —— native 线程 "InputDispatcher", 策略 + 焦点 + ANR + 分发

↓ socketpair (InputChannel)

应用进程 ViewRootImpl —— WindowInputEventReceiver → InputStage 管道 → View 树

关键源码位置：

| 层次 / 模块 | 源码路径（frameworks/ 下） |
| --- | --- |
| Java 层 IMS | base/services/core/java/com/android/server/input/InputManagerService.java |
| IMS JNI | base/services/core/jni/com_android_server_input_InputManagerService.cpp |
| Native 入口 | native/services/inputflinger/InputManager.cpp |
| EventHub | native/services/inputflinger/reader/EventHub.cpp |
| InputReader | native/services/inputflinger/reader/InputReader.cpp |
| InputDispatcher | native/services/inputflinger/dispatcher/InputDispatcher.cpp |
| 进程间传输 | native/libs/input/InputTransport.cpp |
| WMS 输入注册 | base/services/core/java/com/android/server/wm/InputMonitor.java |
| 应用接收 | base/core/java/android/view/InputEventReceiver.java、ViewRootImpl.java |

## 二、SystemServer 启动 IMS

SystemServer.java（节选）

InputManagerService inputManager = new InputManagerService(context);

WindowManagerService wm = WindowManagerService.main(context, inputManager, ...);

inputManager.setWindowManagerCallbacks(wm);   // IMS 需要 WMS 提供窗口/焦点信息

inputManager.start();

·IMS 构造函数经 JNI 创建 NativeInputManager，进而创建 EventHub + InputReader + InputDispatcher + InputManager，并创建 "InputReader" 与 "InputDispatcher" 两个 native 线程。

·IMS.start() → nativeStart() → 启动两个线程进入事件循环。

·IMS 与 WMS 双向联动：WMS → IMS 推送窗口增删/布局/焦点变化；IMS → WMS 回调 interceptKeyBeforeQueueing / interceptKeyBeforeDispatching / interceptMotionBeforeQueueing（最终落在 PhoneWindowManager 的策略钩子）。

## 三、EventHub：从内核读取原始事件

·设备发现：扫描 /dev/input，open() 每个 eventX 节点，ioctl 读取设备名与能力位图（EV_KEY / EV_ABS / EV_REL 等）。

·插拔监听：对 /dev/input 使用 inotify，并把设备 fd 与 inotify fd 一并注册进 epoll。

·读取事件：getEvents() 中 epoll_wait 唤醒后 read() 出 input_event（type/code/value），打包成 RawEvent；设备增删同样作为事件（DEVICE_ADDED / DEVICE_REMOVED）返回。

·配置加载：为每个设备匹配 .kl（按键布局）、.kcm（字符映射）、.idc（设备配置），顺序 Vendor_XXXX_Product_XXXX → Vendor_XXXX → 设备名 → Generic。

·设备分类：依据能力位判定 KEYBOARD / TOUCH / TOUCHPAD / MOUSE / JOYSTICK 等 Device Class，决定由哪些 InputMapper 处理。

## 四、InputReader：原始事件 → KeyEvent / MotionEvent

InputReader.cpp（节选）

void InputReader::loopOnce() {

size_t count = mEventHub->getEvents(timeout, mEventBuffer, EVENT_BUFFER_SIZE);

for (RawEvent* raw = mEventBuffer; count; ) {

if (raw->type == EventHubInterface::DEVICE_ADDED) addDeviceLocked(...);

else processEventsForDeviceLocked(...);   // 常规输入事件

}

mQueuedListener->flush();  // 攒齐一批后一次性交给 InputDispatcher

}

·InputMapper 模式：KeyboardInputMapper（EV_KEY → notifyKey）、TouchInputMapper / TouchpadInputMapper（EV_ABS → notifyMotion）、CursorInputMapper（鼠标）、RotaryEncoder / Joystick / Sensor / Switch 等。

·多点触控：支持 Linux 多点协议 A/B（slot），合成 MotionEvent，并用 VelocityTracker 计算速度供 fling 使用。

·坐标变换：Raw 坐标经校准 → 旋转/翻转 → 缩放为 display 逻辑坐标，Display 旋转与分辨率变化对应用透明。

·QueuedInputListener：事件先入队列，loopOnce() 末尾 flush() 一次性刷给 Dispatcher，避免反复唤醒调度线程。

## 五、InputDispatcher：策略、焦点、ANR、分发

1. 入队：notifyKey / notifyMotion 把事件封装为 KeyEntry / MotionEntry 放入 mInboundQueue，必要时 mLooper->wake() 唤醒分发线程。

2. 分发主循环：

InputDispatcher.cpp（节选）

void InputDispatcher::dispatchOnce() {

if (have commands) runCommandsLockedInterruptible();  // 命令队列(延迟任务)

dispatchOnceInnerLocked(&nextWakeupTime);             // 真正分发

if (!havePendingEvents) processAnrsLocked();          // ANR 检查

mLooper->pollOnce(timeoutMillis);                     // 定时睡眠

}

3. 按键策略拦截：

·interceptKeyBeforeQueueing：入队后、分发前，决定是否唤醒屏幕、处理电源/音量等全局行为。

·interceptKeyBeforeDispatching：拦截 HOME（长按）、双击 power、全局快捷键等系统键。

·interceptMotionBeforeQueueing：屏幕唤醒等场景的 Motion 处理。

4. 目标窗口与焦点（Android 15 现状）：

·WMS 侧 InputMonitor.updateInputWindowsLw() 在窗口增删/relayout 时把每个窗口打包为 InputWindowHandle（inputChannel、touchableRegion、frame、flags、dispatchingTimeout、focusable 等）提交给 native。

·焦点显式化（Android 12 起）：WMS 调 setFocusedWindow(request)，native 的 FocusResolver 校验后确定焦点窗口，不再从窗口列表隐式推导。

·触摸目标：Dispatcher 对每个 display 的窗口按 Z 序做 hit test（touchableRegion.containsPoint）；DOWN 锁定目标窗口，接管整个手势序列；多指针跨窗口时做 split motion 拆分。

5. 事件状态机与队列：

| 队列 | 含义 |
| --- | --- |
| mInboundQueue | 待分发事件 |
| Connection.outboundQueue | 已决定发给该窗口、尚未写入 socket 的事件 |
| Connection.waitQueue | 已写入 socket、等待应用 ACK（finishInputEvent）的事件 |

6. ANR 检测：超时阈值来自窗口 dispatchingTimeout（默认 5000ms）；processAnrsLocked() 遍历 waitQueue，超时 → onAnr → IMS notifyANR → WMS/AMS 弹框。

## 六、InputChannel：为什么用 socket 而不是 Binder

InputChannel 基于 socketpair（Unix domain socket，非阻塞）：一端注册在 InputDispatcher，另一端随窗口交给应用，并注册进主线程 Looper 的 epoll。原因是高频双向 ACK 数据流不适合 Binder、socket 可直接进 Looper、保证事件主线程处理、socketpair 低延迟。

## 七、应用侧处理链（ViewRootImpl）

InputEventReceiver.dispatchInputEvent

→ ViewRootImpl.WindowInputEventReceiver

→ enqueueInputEvent → doProcessInputEvents → deliverInputEvent

→ InputStage 管道:

NativePreIme → ViewPreIme → Ime → EarlyPostIme

→ ViewPostIme(主战场) → NativePostIme → Synthetic

→ finishInputEvent(seq, handled)   # 必须回 ACK, 否则 5s ANR

## 八、Android 15 输入子系统相关演进

·不信任触摸事件（Untrusted Touch Events）持续收紧，遮挡穿透拦截更严格。

·触摸遮挡 API：WindowManager.setTouchOcclusionEnabled(boolean)。

·焦点事件显式分发：FOCUS 类型 EventEntry 随事件流按序分发。

·大屏 / 多显示 / 桌面模式：输入路由、指针捕获（Pointer Capture）持续增强。

·Dispatcher 可靠性：ANR 分类细化；MotionEvent batching + resampling 优化高刷屏体验。

# 第二部分　面试经典题详解（详细答案）

答题方法：先给结论（一句话），再讲机制（分层/时序），然后落到源码类名或关键常量，最后主动补充一个追问点，形成「结论 → 机制 → 证据 → 延伸」的完整闭环。

### Q1　简述 Android 点击一个按钮，事件如何传递到 onClick？

① 结论

一次点击 = 内核 evdev 采样 → native 侧 InputReader 加工、InputDispatcher 寻址并写入窗口通道 → 应用主线程 Looper 消费 → ViewRootImpl 的 InputStage 责任链 → DecorView/ViewGroup 逐层下发 → UP 时 performClick() → onClick()，最后回 ACK。整个链路跨 2 个进程、3 个线程。

② 完整时序（带源码位置）

一次点击的跨进程时序

[Kernel]  evdev 采样 → /dev/input/eventX

[system_server / InputReader 线程]  EventHub::getEvents → epoll_wait + read

TouchInputMapper::process → 合成 MotionEvent（坐标变换/多点/速度）

notifyMotion() → QueuedInputListener 攒批 → flush()

[system_server / InputDispatcher 线程]

notifyMotion() → mInboundQueue

dispatchOnce() → findTouchedWindowAtLocked()（touchableRegion 命中测试）

→ InputPublisher::publishMotionEvent() → socket 写入 + waitQueue 计时

[App / 主线程]

Looper epoll 唤醒 → NativeInputEventReceiver::handleEvent

→ InputEventReceiver.dispatchInputEvent

→ ViewRootImpl.WindowInputEventReceiver → enqueueInputEvent

→ deliverInputEvent → InputStage 链

→ ViewPostImeInputStage.processPointerEvent

→ DecorView.dispatchTouchEvent → Activity.dispatchTouchEvent

→ ViewGroup.dispatchTouchEvent（onInterceptTouchEvent → 子 View）

→ View.dispatchTouchEvent → OnTouchListener / onTouchEvent

→ ACTION_UP → performClick() → OnClickListener.onClick()

→ finishInputEvent(seq, handled) → socket 回传 → waitQueue 出队

③ 三个关键细节（面试官爱追问）

·两段式决策：native 决定"发给谁"（窗口），Java 决定"谁消费"（View）。二者解耦，所以 native 重启/窗口变化不会影响应用层事件语义。

·ACK 制：Dispatcher 把事件写入 socket 后放在 waitQueue 等应用 finishInputEvent，超时 5s 即 ANR，这是输入侧 ANR 的唯一来源。

·线程模型：InputReader、InputDispatcher 各一个 native 线程，应用侧在主线程，共 3 个线程；事件必须在主线程处理，才能与 UI 状态安全交互。

【追问链】

·为什么 InputReader 与 InputDispatcher 要分两个线程？——读写解耦：Reader 只做采样加工，不能被"等待应用 ACK"阻塞；Dispatcher 需持全局锁、可能阻塞数秒，若共用线程会导致所有设备事件停摆。

·一次点击只产生 1 个 DOWN + 1 个 UP，为什么还需要队列？——真实场景有 MOVE、多指、批量采样（batching），且不同窗口/指针的事件需要排序、拆分、重排（cancel），必须用队列维护状态机。

### Q2　InputDispatcher 如何确定触摸事件发给哪个窗口？按键呢？

① 触摸：hit test + 手势锁定

对触摸点所在 display，按 Z 序从高到低遍历 InputWindowHandle，用 touchableRegion.containsPoint(x, y) 找到第一个可触摸窗口；DOWN 命中后该窗口"捕获"整个手势序列（后续 MOVE/UP 不再重新寻址，即使手指滑出边界）。

InputDispatcher.cpp（示意）

// 简化后的寻址逻辑

spInputDispatcher::findTouchedWindowAtLocked(

int32_t displayId, int32_t x, int32_t y, TouchState* touchState,

bool isDown, bool* outIsObscured) {

for (const auto& handle : mWindowHandlesByDisplay[displayId]) {  // Z 序

if (!handle->getInfo()->touchableRegion.contains(x, y)) continue;

if (!canReceiveInput(handle)) continue;                      // 可见/可触摸校验

return handle;

}

return nullptr;

}

② 按键：焦点窗口 + 焦点请求

按键发给 FocusResolver 解析出的焦点窗口。WMS 通过 setFocusedWindow(FocusRequest{token, windowHandle, reason}) 提出请求，native 结合窗口可见性、focusable、FLAG_NOT_FOCUSABLE、是否被遮挡等校验后确定焦点；焦点变化会以 FOCUS 类型事件按序分发，避免"焦点已切但事件仍发给旧窗口"的竞态。

③ 窗口标志对寻址的影响

| 标志 / 属性 | 对输入的影响 |
| --- | --- |
| FLAG_NOT_TOUCHABLE | 整窗不参与 hit test，触摸穿透到下层 |
| FLAG_NOT_TOUCH_MODAL | 窗口外区域触摸穿透，区域内仍接收 |
| FLAG_NOT_FOCUSABLE | 不接收按键，但可接收触摸 |
| FLAG_WATCH_OUTSIDE_TOUCH | 窗口外 DOWN 产生 ACTION_OUTSIDE |
| touchableRegion 自定义 | 可镂空/限定接收区域（悬浮球） |
| FLAG_OBSCURED / PARTIALLY_OBSCURED | 标记被遮挡，Android 12+ 触发 untrusted touch 拦截 |

【追问链】

·手指按住后滑出窗口，事件还给原窗口吗？——给。DOWN 时锁定 TouchState 的目标窗口，保证手势连续；窗口只能通过取消（CANCEL）或动画期间的 freeze 逻辑被动终止。

·两个手指分别按在两个窗口？——split motion：Dispatcher 按 pointerId 拆分 MotionEvent，各自发给捕获它的窗口。

·为什么不用 Java 层 WMS 直接算目标窗口？——输入是高频路径，native 侧一次加锁即可完成寻址与派发，避免每帧多次 Binder 往返；WMS 只负责推送窗口快照。

### Q3　ANR 中的 "Input dispatching timed out" 是谁检测的？机制是什么？

① 结论

由 InputDispatcher 检测，不是 AMS。事件写入应用 socket 后进入 waitQueue 并开始计时；应用处理完必须 finishInputEvent 回 ACK，超时未 ACK 则回调 IMS → WMS → AMS 弹 ANR。

② 关键常量与判定

| 常量 / 字段 | 值 | 含义 |
| --- | --- | --- |
| DISPATCH_TIMEOUT | 5000 ms | 单次事件从派发到 ACK 的超时 |
| APP_SWITCH_TIMEOUT | 500 ms | HOME/RECENT 等 app switch 键的额外冻结窗口 |
| STALE_EVENT_TIMEOUT | 10 s | 队列中事件过旧则直接丢弃 |
| dispatchingTimeout | 5000 ms（窗口） | 可由窗口自定义（如 IME） |
| AnrTracker | 按连接/指针 | 记录每个等待项 deadline，Looper 定时唤醒检查 |

③ 触发链

dispatchOnceInnerLocked

→ dispatchEventLocked(entry) → 找到 Connection

→ connection->inputPublisher.publishXxx()        // 写入 socket

→ connection->waitQueue.push_back(entry)         // 入 waitQueue, 带 deadline

...

processAnrsLocked()                                // 无 pending 事件时执行

→ 遍历 connection.waitQueue，超过 dispatchingTimeout

→ onAnr(connection, reason)                       // 例: WAITING_WITH_WINDOW

→ NativeInputManager::notifyAnr → IMS.notifyANR() → WMS/AMS

④ 计时规则

·触摸：从该手势第一个事件（DOWN）派发开始计时，整个手势只有一次机会；UP/ACK 后重置。

·按键：每个按键独立计时；长按重复事件也被纳入同一次派发语义。

·主线程卡死必然 ANR：事件由主线程 Looper 的 epoll 监听，主线程不跑消息循环就无法消费与 ACK。

·系统侧还有 watchdog 监控 "InputDispatcher"/"InputReader" 线程持锁超时，防止分发线程自身卡死。

【追问链】

·为什么主线程 sleep 4s 可能不 ANR，sleep 10s 必 ANR？——超时统计的是"派发 → ACK"的时长。派发前主线程已在 sleep 时，事件尚未进入 waitQueue；只要 5s 内处理并 ACK 就不会 ANR。若 sleep 期间多次事件堆积，或处理中再有阻塞，就会超时。

·ANR 日志里怎么确认是输入型 ANR？——logcat 有 "ANR in ... (Input dispatching timed out (Waiting to send key event because the focused window has not finished processing...))"，结合 /data/anr 的 trace 看主线程栈。

·输入型 ANR 与 Binder 型 ANR 的区分？——输入型 trace 主线程常在 MessageQueue.nativePollOnce 之外（正在执行 onTouchEvent/onDraw/业务锁）；Binder 型在 binder 调用等待。

### Q4　为什么输入事件用 socket（InputChannel）而不用 Binder？

InputChannel 由 InputChannel::openInputChannelPair() 创建 socketpair，一端给 system_server 的 InputDispatcher（InputPublisher），一端经 WMS 交给应用（InputConsumer）。事件下行、ACK 上行走同一条内核 socket，天然双向。

InputTransport.cpp（示意）

status_t InputChannel::openInputChannelPair(const String8& name,

sp* outServer, sp* outClient) {

int channelFds[2];

socketpair(AF_UNIX, SOCK_SEQPACKET, 0, channelFds);  // 消息边界 + 双向

fcntl(channelFds[0], F_SETFL, O_NONBLOCK);

fcntl(channelFds[1], F_SETFL, O_NONBLOCK);

...

}

·性能：输入是高频小消息 + 每条都要 ACK，Binder 事务模型（一次拷贝、1MB 缓冲、线程池调度）开销与形态都不匹配。

·Looper 集成：socket fd 可直接 addFd 进主线程 epoll；Binder 回调无法保证落在主线程消息队列，会引入额外线程切换。

·语义：SOCK_SEQPACKET 保留消息边界，事件是独立消息，天然匹配 publish/consume 模型；fd 还可通过 Binder 传递一次后长期复用。

·可靠性：ACK 用 seq 号确认，丢连接能立即感知（EPIPE），便于清理窗口；Binder 死亡回调粒度粗。

【追问链】

·InputChannel 的 fd 怎么到应用？——WMS.addWindow 时创建 pair，server 端自己注册，client 端作为 Binder parcelable 随 addToDisplay 的结果返回，应用拿到后注册进 Looper。

·那 IMS 的 Java 层服务为什么还要 Binder？——控制面（注册通道、setFocusedWindow、注入事件、查询设备）用 Binder 合适；数据面走 socket。控制面/数据面分离是通用设计。

### Q5　dispatchTouchEvent / onInterceptTouchEvent / onTouchEvent 三者关系？返回值含义？

① 职责

| 方法 | 所属 | 作用 | 返回值 |
| --- | --- | --- | --- |
| dispatchTouchEvent | View / ViewGroup | 分发入口，决定自己处理还是交给子 View | true = 本层消费 |
| onInterceptTouchEvent | 仅 ViewGroup | 是否拦截给子 View | true = 拦截，子 View 收 CANCEL |
| onTouchEvent | View | 自身处理事件 | true = 消费，false = 不消费 |

② ViewGroup 分发伪代码（对应真实实现）

ViewGroup.dispatchTouchEvent（简化）

public boolean dispatchTouchEvent(MotionEvent ev) {

boolean handled = false;

if (onFilterTouchEventForSecurity(ev)) {          // 遮挡过滤(untrusted touch)

final int action = ev.getAction();

// DOWN 或已有 target 时才有必要询问拦截

if (actionMasked == ACTION_DOWN || mFirstTouchTarget != null) {

final boolean disallowIntercept =

(mGroupFlags & FLAG_DISALLOW_INTERCEPT) != 0;

if (!disallowIntercept) {

intercepted = onInterceptTouchEvent(ev);   // ← 拦截决策

} else {

intercepted = false;

}

} else {

intercepted = true;                       // 无 target 的后续事件自己处理

}

if (!intercepted) {

// 逆序遍历子 View（Z 序），命中且可接收则下发

for (child : children) {

if (dispatchTransformedTouchEvent(ev, false, child, idBits)) {

mFirstTouchTarget = child;         // 记录手势归属

handled = true; break;

}

}

}

if (mFirstTouchTarget == null) {

handled = dispatchTransformedTouchEvent(ev, canceled, null, ...); // 自己处理

} else {

// 已锁定 target：事件全部给它；若被拦截则发 CANCEL

}

}

return handled;

}

③ 拦截后的正确姿势

·父级 onInterceptTouchEvent 返回 true 后，子 View 会收到 ACTION_CANCEL，必须清理自己的按下状态（如取消长按计时、恢复 pressed）。

·子 View 调 requestDisallowInterceptTouchEvent(true) 后，父级不再询问拦截（FLAG_DISALLOW_INTERCEPT），DOWN 时该 flag 会被重置。

·点击能否触发取决于 View 是否 clickable/longClickable/contextClickable——三者都 false 时 onTouchEvent 返回 false，事件继续上抛。

【追问链】

·onInterceptTouchEvent 会收到所有事件吗？——只在 DOWN 或已有 mFirstTouchTarget 时被询问；一旦拦截并自己处理，后续不再询问（因为 intercepted 分支直接走自身 onTouchEvent）。

·为什么 DOWN 时父级通常返回 false？——保证子 View 有机会获得手势；若 DOWN 就拦截，子 View 永远收不到事件，RecyclerView 内按钮就点不动了。

### Q6　onTouch、onClick、onLongClick 同时设置，谁能收到？

① 源码判定顺序

View.dispatchTouchEvent（简化）

// View.dispatchTouchEvent

if (li != null && li.mOnTouchListener != null

&& (mViewFlags & ENABLED_MASK) == ENABLED

&& li.mOnTouchListener.onTouch(this, event)) {

result = true;             // onTouch 消费 → 不再走 onTouchEvent

}

if (!result && onTouchEvent(event)) {

result = true;

}

因此优先级：OnTouchListener.onTouch > onTouchEvent（内部再触发 performClick / performLongClick）。onTouch 返回 true 时，onClick 与 onLongClick 都不会触发；返回 false 则继续走 onTouchEvent，点击链路正常。

② 长按与点击的互斥

·DOWN 后 500ms（ViewConfiguration.getLongPressTimeout）触发 CheckForLongClick → performLongClick，并置 mHasPerformedLongPress = true。

·长按已触发时，UP 不再执行 performClick；因此一次手势不会既 longClick 又 click。

·长按期间 MOVE 超出 touchSlop → 移除长按回调，转为滑动（不触发任何点击语义）。

·View 处于 DISABLED 但 clickable 时：onTouchEvent 仍返回 true（消费事件）但不触发 performClick。

【追问链】

·为什么给父容器设置 onTouch 会"吃掉"子 View 的点击？——父级 onTouch 在 dispatchTouchEvent 里先执行且返回 true 时，结果直接为消费态，子 View 根本收不到事件。

·onClick 与 onLongClick 能否同时触发？——不能，长按触发后 UP 不再 click；若想两者都响应，需要在 longClick 里手动处理或改用 GestureDetector。

### Q7　为什么 onClick 在 UP 时触发？响应慢会不会丢点击？

View.onTouchEvent 把"原始触摸"抽象为"语义手势"：DOWN 记录起点并置 pressed，MOVE 越界（超过 touchSlop）取消 tap 检测，UP 时若仍在 bounds 内且未被父级拦截则 performClick()。这样用户按下后滑走可以取消误触，符合平台交互规范。

| 常量 | 值 | 用途 |
| --- | --- | --- |
| getLongPressTimeout | 500 ms | 长按判定 |
| getTapTimeout | 100 ms | 按下后延迟置 pressed 状态（避免闪烁） |
| getDoubleTapTimeout | 300 ms | 双击间隔上限 |
| getTouchSlop | 8 dp | 滑动判定阈值 |
| getDoubleTapSlop | 100 dp | 双击两次落点容差 |
| getPressedStateDuration | 64 ms | pressed 态最短持续 |

事件时间戳 eventTime 来自内核单调时钟，Dispatcher 保证顺序与时间语义，因此即使主线程忙、事件延迟消费，点击/长按的判定依然基于真实按下时间，不会"因为处理慢就变成另一次手势"。但若延迟超过 5s 未 ACK，会先 ANR。

【追问链】

·为什么按下时按钮不变色、松手才变？——pressed 状态由 CheckForTap（100ms 延迟）设置，若在这之前抬起则认为是快速点击，直接走 click。

·可以不用 onClick 而自己在 ACTION_DOWN 做业务吗？——可以但不推荐：会破坏无障碍、声音反馈、滑动取消等平台语义，也容易与父级拦截冲突。

### Q8　Activity 和 View 谁先收到触摸/按键事件？

Activity 先。DecorView.dispatchTouchEvent 首先调用 Window.Callback（Activity 实现）的 dispatchTouchEvent；Activity 通常 super 转发给 Window → DecorView → View 树。按键同理：DecorView.dispatchKeyEvent 先走 Activity.dispatchKeyEvent。

DecorView.java（示意）

// DecorView

public boolean dispatchTouchEvent(MotionEvent ev) {

final Window.Callback cb = mWindow.getCallback();     // 通常就是 Activity

return cb != null && !mWindow.isDestroyed() && mFeatureId < 0

? cb.dispatchTouchEvent(ev)                   // Activity 先感知

: super.dispatchTouchEvent(ev);

}

因此埋点/全局手势可以在 Activity.dispatchTouchEvent 处统一拦截；这也是"Activity 分发 → Window → DecorView → ViewGroup → View"这一经典链路的入口。

【追问链】

·为什么 Activity 不能直接拿到子 View 的 onTouchEvent？——Activity 只负责窗口级分发入口，具体命中与消费由 View 树决定，Activity 只能通过返回值知道是否被消费。

·Android 13+ 返回键为什么不在 dispatchKeyEvent 里了？——预测性返回（Predictive Back）改为 OnBackInvokedDispatcher 回调，系统手势直接触发，不再依赖 KEYCODE_BACK 事件。

### Q9　滑动冲突怎么解决？外部拦截法与内部拦截法？

① 外部拦截法（父容器决策）

@Override

public boolean onInterceptTouchEvent(MotionEvent ev) {

switch (ev.getActionMasked()) {

case MotionEvent.ACTION_DOWN:

mDownX = ev.getX(); mDownY = ev.getY();

return false;                        // DOWN 必须放行

case MotionEvent.ACTION_MOVE:

float dx = Math.abs(ev.getX() - mDownX);

float dy = Math.abs(ev.getY() - mDownY);

if (dx > mTouchSlop && dx > dy) {    // 横向手势归属自己

return true;                     // 子 View 将收到 CANCEL

}

return false;

case MotionEvent.ACTION_UP:

return false;                        // UP 放行, 否则子 View 收不到点击

}

return false;

}

② 内部拦截法（子 View 决策）

·子 View 在 dispatchTouchEvent 中：DOWN 时 parent.requestDisallowInterceptTouchEvent(true)，需要让出时置 false。

·父级 onInterceptTouchEvent 采用"DOWN 返回 false，其余返回 true"的模板，保证一旦子级放手父级能立即接管。

·适合子 View 自身知道滑动方向的场景（如 ViewPager 内嵌横向列表）。

③ 现代方案：NestedScrolling

Android 5.0 起推荐 NestedScrollingParent/NestedScrollingChild（RecyclerView、NestedScrollView、CoordinatorLayout），通过 dispatchNestedPreScroll / dispatchNestedScroll 把"消费多少"交给父级协商，避免 onIntercept 的"一刀切"，也是折叠 toolbar 等联动效果的基础。

【追问链】

·为什么外部拦截的 UP 必须返回 false？——若 UP 被拦截，子 View 拿不到 UP，无法 performClick（点击丢失）；返回 false 让手势自然结束。

·requestDisallowInterceptTouchEvent 何时失效？——每次 ACTION_DOWN 都会重置 FLAG_DISALLOW_INTERCEPT，所以必须在 DOWN 时重新设置。

### Q10　getHistoricalX / getHistoricalY 是什么？为什么存在？

触摸屏采样率（常见 120/240Hz）高于显示刷新率（60/90/120Hz），一个 VSYNC 周期内可能采样多次。InputReader 会把同一帧内的多个采样点打包进同一个 MotionEvent（batch），历史点通过 getHistoricalX/Y、getHistorySize 访问，当前点用 getX/Y。

@Override

public boolean onTouchEvent(MotionEvent ev) {

// 当前点

float x = ev.getX(), y = ev.getY();

// 一帧内的历史采样点

for (int i = 0; i < ev.getHistorySize(); i++) {

float hx = ev.getHistoricalX(i);

float hy = ev.getHistoricalY(i);

long ht = ev.getHistoricalEventTime(i);

// 交给 VelocityTracker / 轨迹绘制

}

return true;

}

·为什么 batch：若每个采样点单独分发，主线程会被高频输入打爆；合并为每帧一个事件，UI 线程压力可控。

·resampling：Dispatcher 按 VSYNC 时间在相邻采样点间插值（resampleTouchState），让事件时间与渲染帧对齐，消除抖动、降低输入延迟感知。

·实践：手写/绘图要用历史点，否则快速滑动轨迹会变成折线；VelocityTracker 也应喂入历史点，fling 速度才准确。

【追问链】

·为什么每个事件都带 downTime？——同一手势所有事件的 downTime 相同，应用可用 (eventTime - downTime) 判断手势持续时长，不依赖自己记录。

·batching 会不会导致点击变慢？——不会，batch 只合并同一帧内的 MOVE 采样，DOWN/UP 仍按序及时送达。

### Q11　为什么手速极快的点击有时无效？按键为何"吞键"？

① Dispatcher 侧：事件重排 / CANCEL / DROP

窗口切换、焦点变化、出现更新的手势（新的 DOWN）时，Dispatcher 会把旧手势转换为 ACTION_CANCEL 或直接丢弃，保证目标窗口收到的手势序列自洽。dumpsys input 中可直接看到 drop 原因。

| 场景 | 行为 | 新 DOWN 到来时旧手势未结束 |
| --- | --- | --- |
| 旧手势发 CANCEL 或丢弃 | HOME/RECENT 触发 app switch | 冻结旧窗口输入（APP_SWITCH_TIMEOUT 500ms），期间事件丢弃 |
| 目标窗口不可见/已销毁 | DROP_REASON_WINDOW_IS_OBSCURED / NO_WINDOW | 事件过旧（> STALE_EVENT_TIMEOUT 10s） |
| 直接丢弃并记录 | 触摸被遮挡（untrusted） | DROP_REASON_BLOCKED（Android 12+） |

② 应用侧：窗口标志

·FLAG_NOT_FOCUSABLE：收不到按键，但可收触摸。

·FLAG_NOT_TOUCHABLE：收不到触摸（穿透）。

·FLAG_NOT_TOUCH_MODAL：区域外触摸穿透（区域内正常）。

·窗口动画/转场期间 freeze 输入：事件被暂存或丢弃，避免动画中误触。

【追问链】

·为什么"返回桌面再点回来"第一次点击常无效？——应用切换期间的 DOWN 可能落在转场/冻结窗口上被丢弃，系统要求用户重新建立手势（Android 有意为之，防止跨应用误触）。

·如何确认是系统丢了还是应用没处理？——dumpsys input 看该事件是否进入 outboundQueue 以及 drop 原因；应用侧可在 dispatchTouchEvent 打点对比。

### Q12　如何把触摸事件"穿透"给下面的窗口？

·FLAG_NOT_TOUCHABLE：整窗不参与 hit test，所有触摸穿透。

·FLAG_NOT_TOUCH_MODAL：窗口区域外穿透，区域内仍接收（悬浮窗常用）。

·自定义 touchableRegion：InputWindowHandle.touchableRegion 可镂空（如悬浮球只让圆形区域可点，其余穿透）。

·FLAG_WATCH_OUTSIDE_TOUCH：窗口外点击时收到 ACTION_OUTSIDE，用于"点外部关闭"。

安全限制：untrusted touch（Android 12+）

若上层窗口是"不可信"的遮挡层（不同 UID 且未被系统标记为 trusted overlay，如普通应用悬浮窗、无障碍遮罩），Dispatcher 会拦截其穿透触摸，防止 tapjacking 诱导点击。判定依据 InputWindowHandle.flags 中的 FLAG_WINDOW_IS_OBSCURED / PARTIALLY_OBSCURED 与遮挡比例、alpha 阈值；系统可用 Settings.Global 的 block_untrusted_touches 全局控制，应用可用 View.setFilterTouchesWhenObscured(true) 自我保护（此时被遮挡的触摸会被丢弃）。

【追问链】

·为什么我的悬浮窗在 Android 12 之后点不穿到下面了？——untrusted touch 拦截：普通应用悬浮窗被视为不可信遮挡层，穿透被禁止。可使用系统 trusted overlay 或改为全屏透明且不遮挡（不可行则需系统签名）。

·怎么判断当前触摸是否被遮挡？——MotionEvent.getFlags() 含 FLAG_WINDOW_IS_OBSCURED / FLAG_WINDOW_IS_PARTIALLY_OBSCURED；View.onFilterTouchEventForSecurity 默认在 filterTouchesWhenObscured 时丢弃。

### Q13　注入事件（adb shell input tap / monkey）走什么路径？

InputManager.injectInputEvent(event, mode)（需 INJECT_EVENTS 权限，shell/system uid 具备）→ IMS → native InputManager::injectInputEvent → Dispatcher injectInputEventLocked，构造 InjectedEntry，走与真实事件完全相同的分发管道（同样做焦点寻址、hit test、策略拦截、ANR 计时），因此对应用无差别。

| 模式 | 语义 |
| --- | --- |
| INJECT_INPUT_EVENT_MODE_ASYNC | 异步投递，立即返回 |
| INJECT_INPUT_EVENT_MODE_WAIT_FOR_RESULT | 等待分发完成（不含应用处理） |
| INJECT_INPUT_EVENT_MODE_WAIT_FOR_FINISH | 等待应用 finishInputEvent（含处理） |

adb shell input / monkey 最终都调用 injectInputEvent；测试框架 UiAutomator 也基于注入（配合无障碍）。注意注入事件同样受策略与遮挡规则约束，且 eventTime 会被校验（异常时间戳会被修正/拒绝）。

【追问链】

·注入事件会被 ANR 检测吗？——会，同样在 waitQueue 等待 ACK；因此 monkey 触发 ANR 也是真实反映了应用卡顿。

·为什么有的设备/应用能检测到注入？——可通过 InputEvent.getDeviceId()（虚拟设备 id）、InputDevice.isVirtual()、事件时间戳连续性等特征识别；这不是安全边界，不应作为防作弊手段。

### Q14　KEYCODE 与字符如何对应？.kl / .kcm 是什么？

三段映射：Linux scan code（如 158）→ Android KeyCode（KEYCODE_BACK）→ 字符（KeyCharacterMap）。EventHub 加载 .kl 完成第一段，InputReader 的 KeyboardInputMapper 产出 KeyEvent；需要字符时用 KeyCharacterMap 完成第二段。

.kl / .kcm 示例

# Generic.kl（按键布局）

key 158   BACK

key 172   HOME

key 115   VOLUME_UP

# Generic.kcm（字符映射，节选）

key A {

label:                              'A'

base:                               'a'

shift, capslock:                    'A'

}

·查找顺序：Vendor_XXXX_Product_XXXX → Vendor_XXXX → 设备名 → Generic（/system/usr/keylayout、/vendor/usr/keylayout）。

·.idc：输入设备配置（触摸屏校准、键盘类型、是否内置等），与 .kl 同目录体系。

·自定义：遥控器/扫码枪通常 push 定制 .kl 到 /system/usr/keylayout 或 /vendor 下，adb reboot 生效；应用侧可用 KeyCharacterMap.load(deviceId).getEvents() 反查字符。

·组合键：KeyCharacterMap 支持 dead key（重音符）与组合（如 Shift+A），getUnicodeChar(metaState) 返回字符码点。

【追问链】

·为什么外接键盘某些键没反应？——scan code 未在 .kl 中映射，或映射到了 KEYCODE_UNKNOWN；可先用 getevent 观察原始 code 再补 .kl。

·软键盘也会走这条链路吗？——不会。软键盘是 IME 进程通过 InputConnection.commitText 直接上屏，不经过 InputDispatcher；只有硬键盘/遥控器按键才走 EventHub → Dispatcher。

### Q15　ViewRootImpl 的 InputStage 责任链有哪些？各自干什么？

事件进入 deliverInputEvent 后沿责任链传递，每个 Stage 返回 FORWARD（继续）/ FINISH_HANDLED / FINISH_NOT_HANDLED，任一环节处理即终止；最终无论结果如何都 finishInputEvent 回传 Dispatcher。链路在 setView 时一次性串好：

ViewRootImpl.setView（示意）

InputStage viewPostIme   = new ViewPostImeInputStage(mSyntheticInputStage);

InputStage nativePostIme = new NativePostImeInputStage(viewPostIme, "...");

InputStage earlyPostIme  = new EarlyPostImeInputStage(nativePostIme);

InputStage ime           = new ImeInputStage(earlyPostIme);

InputStage viewPreIme    = new ViewPreImeInputStage(ime);

mFirstInputStage         = new NativePreImeInputStage(viewPreIme);

| Stage | 职责 |
| --- | --- |
| 典型处理 | NativePreImeInputStage |
| native 输入队列的前置处理 | KeyEvent 经 InputQueue 预分发 |
| ViewPreImeInputStage | View 层预输入法 |
| View.dispatchKeyEventPreIme（如返回键先于 IME） | ImeInputStage |
| 交给输入法 | InputMethodManager.dispatchKeyEvent / 输入法消费 |
| EarlyPostImeInputStage | IME 之后、View 之前 |
| 音量键（无障碍）、鼠标 hover 等预处理 | ViewPostImeInputStage |
| 主战场 | key → DecorView；pointer → View 树；trackball |
| NativePostImeInputStage | native 侧后处理 |
| 按键反馈/辅助处理，多数情况直通 | SyntheticInputStage |
| 合成事件 | 未处理按键兜底、摇杆/轨迹球合成 |

【追问链】

·为什么要分 PreIme / PostIme？——输入法需要优先处理部分按键（如删除、候选上下键），未被 IME 消费的才交给 View；返回键等还可在 PreIme 阶段拦截，实现"先收起键盘再退出页面"。

·AsyncInputStage 是什么？——部分 Stage 继承 AsyncInputStage，用 Handler 异步执行（如 IME 分发），避免阻塞主线程队列；Trace 中会看到对应计数器。

### Q16　eventTime、downTime、repeatCount 的含义与使用陷阱？

| 字段 | 含义 | 用途 |
| --- | --- | --- |
| downTime | 本次手势第一个 DOWN 的内核时间戳 | 手势持续时长、双击判定基准 |
| eventTime | 当前事件的内核时间戳 | 长按/双击/速度计算、性能分析 |
| repeatCount | 长按重复序号（0 为首次） | 连续按键处理（如遥控器方向键） |
| deviceId / source | 来源设备与输入类型 | 区分触屏/鼠标/键盘，判断 SOURCE_MOUSE 等 |

陷阱一：判断间隔必须用事件时间戳。若用 SystemClock.uptimeMillis() 或 System.currentTimeMillis()，主线程卡顿期间消费的事件会被误判为"间隔很久"，双击丢失、长按失效。

陷阱二：事件时间来自内核单调时钟（CLOCK_MONOTONIC），注入事件/跨进程转发时 Dispatcher 会校验并修正异常时间戳，不要假设它等于当前时间。

陷阱三：同一手势的 downTime 相同，但 eventTime 严格递增；多指时每个 pointer 的坐标独立，事件时间共享。

【追问链】

·长按为什么会连续收到多个 DOWN？——KeyboardInputMapper 在按键保持时按 repeat 间隔生成 repeatCount>0 的 KeyEvent，应用可据此实现"按住加速"。

·为什么用 eventTime 做防抖更可靠？——它反映物理发生顺序，不受消费延迟影响；用系统当前时间会把排队时间算进间隔。

### Q17　Android 15 相比老版本输入子系统有哪些值得说的点？

| 方向 | 变化 | 涉及源码/API |
| --- | --- | --- |
| 遮挡穿透（安全） | untrusted touch 拦截持续收紧，低 alpha/全屏遮罩判定更严格 | InputDispatcher 遮挡计算；FLAG_WINDOW_IS_OBSCURED |
| 触摸遮挡控制 | 应用可声明遮挡层不阻塞触摸 | WindowManager.setTouchOcclusionEnabled() |
| 焦点事件 | 焦点变化作为 FOCUS Entry 按序分发 | FocusResolver / FocusRequest（Android 12 起） |
| 大屏/桌面 | 多显示输入路由、鼠标指针捕获增强 | Pointer Capture、per-display 输入 |
| ANR 可观测性 | 等待原因分类更细（WAITING_WITH_WINDOW 等） | InputDispatcher::processAnrsLocked |
| 流畅性 | batching + resampling，高刷屏轨迹更平滑 | InputReader batching、resampleTouchState |
| 应用侧入口 | InputManagerGlobal 统一应用进程全局输入状态 | android.hardware.input.InputManagerGlobal |

回答策略：不要背"版本号新特性清单"，而是选 2~3 个能讲清机制的点展开（推荐 untrusted touch + focus event + batching/resampling），并说明它们解决了什么问题（安全、竞态、流畅性）。

【追问链】

·untrusted touch 为什么会影响游戏/直播悬浮窗？——悬浮窗对下层应用构成"不可信遮挡"，其触摸穿透被拦截；需要系统 trusted overlay 或调整窗口形态。

·focus event 解决了什么老问题？——旧实现焦点变化只改内部状态、不产生事件，导致"窗口已获焦但事件仍发旧窗口"的竞态；改为事件后可保证顺序一致。

### Q18　如何排查一个 "Input dispatching timed out" ANR？

① 现场信息采集（按顺序）

adb shell dumpsys input                      # 看 Dispatcher 状态/队列/drop 原因

adb shell dumpsys window windows             # 焦点窗口、窗口标志、超时配置

adb shell dumpsys activity processes | grep -A5 "ANR"

adb logcat -b events | grep am_anr           # ANR 事件时间线

adb shell cat /data/anr/anr_*                # 主线程栈（需 root/eng）

② dumpsys input 里重点看什么

·InputDispatcher 段的 waitQueue：目标窗口、事件 age（是否已远超 5s）、DispatchState（WAITING_WITH_WINDOW / WAITING_WITH_POINTER / WAITING_FOR_IME）。

·RecentQueue / inboundQueue：是否有大量堆积（说明分发侧或应用侧处理不过来）。

·Windows 段：焦点窗口是否正确、窗口是否 FLAG_NOT_RESPONSIVE、dispatchingTimeout 是否被改小。

·Drop 日志：DROP_REASON_* 判断事件是否被系统主动丢弃而非应用卡住。

③ 定位根因的常见模式

| 主线程栈特征 | 可能根因 |
| --- | --- |
| monitor contention / 等对象锁 | 主线程锁被 Binder 线程/子线程长持有 |
| BinderProxy.transact（同步 Binder） | 主线程同步调用系统服务超时 |
| SQLite / SharedPreferences / IO | 主线程磁盘读写 |
| ContentProvider 初始化 | 启动阶段 Provider 阻塞 |
| onDraw / measure / layout 长时间执行 | 布局过于复杂、重复 inflate、自定义 View 死循环 |

修复方向：把重活移出主线程、避免主线程同步 Binder、检查锁顺序（主线程与 binder 线程交叉持锁）、减少单帧工作量；系统侧可结合 Perfetto 的 input track 看事件从采样到 ACK 的时延分布。

【追问链】

·输入型 ANR 一定是应用问题吗？——不全是。系统侧 InputDispatcher 持锁过久（如窗口数量爆炸、遮挡计算量大）也会导致；看 watchdog 与 dumpsys 分发线程状态。

·为什么 ANR 弹窗有时不出现？——后台进程/被冻结进程可能只记录不弹窗；或系统开启了 ANR dialog 抑制（如测试环境）。

### Q19　手写题——实现支持子 View 冲突的嵌套滑动容器关键代码

外部拦截法

@Override

public boolean onInterceptTouchEvent(MotionEvent ev) {

switch (ev.getActionMasked()) {

case MotionEvent.ACTION_DOWN:

mDownX = ev.getX(); mDownY = ev.getY();

return false;                       // DOWN 不拦截, 让子 View 拿到

case MotionEvent.ACTION_MOVE:

float dx = Math.abs(ev.getX() - mDownX);

float dy = Math.abs(ev.getY() - mDownY);

return dx > mTouchSlop && dx > dy;  // 横向滑动才拦截

case MotionEvent.ACTION_UP:

return false;                       // UP 必须放行, 否则子 View 收不到点击

}

return false;

}

要点：mTouchSlop 用 ViewConfiguration.get(context).getScaledTouchSlop()；拦截后子 View 收到 CANCEL，其内部 pressed/长按状态会自动清理；若用内部拦截法则需配合 requestDisallowInterceptTouchEvent 与父级"DOWN false、其余 true"模板。

【追问链】

·拦截后为什么还要处理 ACTION_CANCEL？——父级自己若不消费 CANCEL，可能残留滑动状态；实践中在 onTouchEvent 里对 CANCEL 做 reset 更稳妥。

·多指场景要注意什么？——用 actionMasked + actionIndex 处理 POINTER_DOWN/UP，滑动判定基于主指针；否则双指缩放会被误判为滑动。

### Q20　手写题——用 eventTime 实现双击检测

private long mLastUpTime;

@Override

public boolean onTouchEvent(MotionEvent ev) {

switch (ev.getActionMasked()) {

case MotionEvent.ACTION_DOWN:

long now = ev.getEventTime();  // 用事件时间, 不是 uptimeMillis

if (now - mLastUpTime < ViewConfiguration.getDoubleTapTimeout()) {

onDoubleTap();

}

break;

case MotionEvent.ACTION_UP:

mLastUpTime = ev.getEventTime();

break;

}

return true;

}

要点：① 必须用 MotionEvent 自带时间戳（Dispatcher 保证语义），否则主线程卡顿时间隔判断失真；② 还应叠加落点距离判断（getScaledDoubleTapSlop，100dp）与移动阈值；③ 生产代码优先用 GestureDetector.SimpleOnGestureListener#onDoubleTap，它已处理多指、CANCEL、长按互斥等边界。

【追问链】

·为什么双击检测要放在 DOWN 而不是 UP？——第二次 DOWN 时即可判定"双击开始"，能更早响应；也可在第二次 UP 判定，取决于交互需求（如双次点击才算数）。

·GestureDetector 内部用什么时钟？——同样基于 eventTime，并配合 Handler 的延迟消息处理长按/双击超时。

# 第三部分　进阶追问（高频加试题）

### Q21　InputFilter 是什么？系统如何把输入事件"偷看"一遍？

InputFilter 是 IMS 提供的输入过滤机制（主要给自动化测试/无障碍/厂商调试用）。通过 IMS.monitorInput(InputFilter) 安装后，Dispatcher 会把所有输入事件先发给 filter 的连接（InputPublisher 的另一条通道），filter 在 filterInputEvent 中可修改、吞掉或放行，系统再按策略重新注入 or 继续分发。

·实现在 IMS 的 mInputFilter / mInputFilterEnabled 与 native 侧 monitor 通道；filter 回调运行在 system_server。

·常用于 CTS/UI 自动化：注入并断言事件序列；也用于厂商手势增强（读取后放行）。

·代价：所有事件多一次跨进程回调，会引入延迟，正式用户版本通常禁用。

【追问链】

·InputFilter 能拦截 touch 吗？——能，且能改写坐标/动作后再放行（带 POLICY_FLAG_PASS_TO_USER 语义），但会破坏时间戳一致性，需谨慎。

·和 InputStage 的区别？——InputFilter 在系统进程、应用之前；InputStage 在应用进程内、View 之前，二者层次完全不同。

### Q22　系统手势（返回/上滑 Home）与输入事件是什么关系？

系统导航手势由 SystemUI 的导航区域窗口（或 WM 的 SystemGesturesPointerEventListener）接收触摸，本质仍是普通 InputWindowHandle 参与 hit test：这些窗口位于屏幕边缘且优先级高，先拿到 DOWN，再通过 GestureDetector/NavigationBar 逻辑判定，最后触发返回、Home、Recents 等动作。

·边缘手势区域通过 touchableRegion 限定，避免抢占全屏触摸。

·Android 10+ 手势导航与三键导航的差异主要体现在这些系统窗口的布局与判定逻辑。

·应用内滑动冲突（如侧滑返回）本质是应用窗口与系统边缘窗口的 hit test 竞争，可用 View.setSystemGestureExclusionRects 声明排除区域（有面积上限）。

【追问链】

·为什么有的区域侧滑返回不灵敏？——该区域被应用声明为 gesture exclusion，或存在可滚动容器（系统对可滚动区域有延迟判定）。

·setSystemGestureExclusionRects 有限制吗？——有，单屏排除面积不能超过屏幕的一定比例（约 200dp 高度总量），超出会被裁剪。

### Q23　多显示器 / 分屏 / 折叠屏下，输入事件如何路由？

核心是"按 display 隔离"：InputDispatcher 维护 mWindowHandlesByDisplay 与每个 display 的 TouchState，事件携带 displayId（来自 InputDevice 关联的 display 或触摸坐标所在 display），只在对应 display 的窗口集合中做 hit test。

·焦点也按 display 维护（Android 12+ per-display focus），每个 display 有自己的焦点窗口与 IME 目标。

·分屏时两个窗口同属一个 display，靠 Z 序与 bounds 区分；焦点在分屏间切换由 WMS 请求、native 校验。

·折叠屏形态变化会触发窗口 relayout → InputMonitor.updateInputWindowsLw 刷新 InputWindowHandle，同时坐标系随 display 变换。

·多屏时鼠标指针归属某个 display，hover/滚轮事件只发给该 display 的窗口。

【追问链】

·为什么外接屏上点击没反应？——常见是 displayId 不匹配：窗口注册到了错误 display，或触摸设备的 display 关联错误（.idc 配置）。

·分屏下按键给谁？——给该 display 的焦点窗口；若焦点窗口不可见，Dispatcher 会重新解析焦点或丢弃并记录。

### Q24　硬键盘按键与软键盘输入，链路有何本质差异？

硬键盘：EventHub → InputReader（KeyboardInputMapper）→ InputDispatcher → 焦点窗口 → ViewRootImpl InputStage（PreIme/Ime/View）→ 若目标是 EditText，KeyEvent 由 View 消费并触发 InputConnection 编辑；软键盘：IME 进程直接通过 InputConnection.commitText/setComposingText 修改 Editable，完全不经过 InputDispatcher。

| 维度 | 硬键盘 | 软键盘 |
| --- | --- | --- |
| 入口 | EventHub / evdev | InputMethodService（IME 进程） |
| 通道 | InputChannel socket | InputConnection（Binder） |
| 事件类型 | KeyEvent | commitText / 编辑指令 |
| 目标 | 焦点窗口的 View | 当前编辑器（EditorInfo） |
| 系统策略 | interceptKeyBeforeDispatching 等 | IME 自身 + InputMethodManager |

因此"硬件按键被输入法吞掉"的现象（如方向键在候选词间移动）发生在 ImeInputStage：IME 先消费，未消费才下发给 View。

【追问链】

·为什么 EditText 里按回车有时不触发 onKeyDown？——IME 先处理（如搜索/换行），通过 InputConnection 完成；可用 setOnEditorActionListener 或 IME options 控制。

·InputConnection 会跨进程吗？——会，Editor 在应用进程，IME 在输入法进程，通过 Binder 调用 + 批量编辑指令传递。

### Q25　输入事件为什么必须在主线程处理？和渲染、Choreographer 什么关系？

因为输入最终要驱动 View 状态（pressed、滑动、点击），而 View 树不是线程安全的；同时事件消费必须与 measure/layout/draw 串行，否则会出现"读到的布局与点击坐标不一致"。InputEventReceiver 因此把 fd 注册进主线程 Looper 的 epoll，事件作为消息在主线程串行处理。

·处理完输入后，若 View 状态变化触发 invalidate，会经 Choreographer 在下一个 VSYNC 执行 traversal/draw，形成"输入 → 状态 → 渲染"的帧内闭环。

·典型输入延迟约 1~2 帧：采样 → 分发 → VSYNC 渲染；高刷屏 + resampling 可显著降低感知延迟。

·主线程被长任务占用时，输入消息排队 → 5s 内无法 ACK → 输入型 ANR。

·因此禁止在主线程做重 IO/同步 Binder；可用 StrictMode、Perfetto 的 input track 与 jank 分析定位。

【追问链】

·能不能在子线程处理输入？——可以用 InputEventReceiver 自定义 Looper 接收（如游戏引擎的输入线程），但绝不能在该线程直接操作 View；需自行同步到 UI 线程。

·为什么点击响应感觉比滑动慢？——点击需等 UP 才 performClick；滑动/按压反馈在 DOWN/MOVE 即发生，感知上更快。

# 附录 A　关键数字与常量速查

| 项目 | 数值 | 出处 / 说明 |
| --- | --- | --- |
| 输入事件 ACK 超时 | 5000 ms | InputDispatcher DISPATCH_TIMEOUT，触发输入型 ANR |
| app switch 冻结窗口 | 500 ms | APP_SWITCH_TIMEOUT（HOME/RECENT） |
| 过期事件丢弃 | 10 s | STALE_EVENT_TIMEOUT |
| 长按判定 | 500 ms | ViewConfiguration.getLongPressTimeout |
| 双击间隔上限 | 300 ms | getDoubleTapTimeout |
| tap 状态延迟 | 100 ms | getTapTimeout |
| pressed 最短持续 | 64 ms | getPressedStateDuration |
| 滑动阈值 | 8 dp | getScaledTouchSlop |
| 双击落点容差 | 100 dp | getScaledDoubleTapSlop |
| InputReader / Dispatcher 线程 | 各 1 个 | "InputReader" / "InputDispatcher" |
| 一次点击跨进程次数 | 2 个进程 3 个线程 | system_server(native×2) + 应用主线程 |

# 附录 B　答题模板（可直接套用）

1. 一句话结论：先给判断（是谁、在哪一层、关键机制）。

2. 分层展开：Java 层（IMS/WMS）→ Native 层（Reader/Dispatcher）→ 应用层（ViewRootImpl/View），按事件流向讲。

3. 落到证据：类名（InputDispatcher）、方法名（findTouchedWindowAtLocked）、常量（5000ms）、数据结构（inbound/outbound/waitQueue）。

4. 主动延伸：给一个追问点（如 untrusted touch、batching、ANR 分类），把面试官引到自己熟悉的领域。

5. 兜底：不确定的细节说"大致在 XX 层，具体常量记不清"，不要编造数值。

# 附录 C　面试回答的"杀手锏"总结

·一句话架构：EventHub 读硬件 → InputReader 加工 → InputDispatcher 按策略分发 → InputChannel socket → 主线程 Looper → ViewRootImpl InputStage → View 树。

·两个 5s：应用必须 5s 内 ACK（finishInputEvent），否则 InputDispatcher 报 ANR。

·两个线程 + 一个通道：Reader/Dispatcher 解耦，socket 双向 ACK，控制面 Binder / 数据面 socket。

·三次责任链：Dispatcher 内部队列状态机 + ViewRootImpl 的 InputStage + ViewGroup 的三层拦截。

·版本演进：untrusted touch、touch occlusion、focus event、split motion、batching/resampling。

·排查三件套：dumpsys input、ANR trace 主线程栈、Perfetto input track。