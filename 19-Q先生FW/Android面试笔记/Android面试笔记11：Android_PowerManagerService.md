原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483777&idx=1&sn=5075c6e96aeef276f085912124642f76&chksm=f40bf17ac37c786c8e55c95ffb83c1bf3e76f45143d7f75837327e28e6d4a3c31049394d380d

# Android面试笔记11：Android PowerManagerService

公众号：Q先生的奇思妙想 | 作者：Q先生的感恩 | 发布时间：2026-11-10 12:10

![封面图](Android面试笔记11：Android_PowerManagerService_img_01.jpg)


Android PowerManagerService

整体架构与流程详解

Power State Machine · WakeLock · Suspend Blocker · Power HAL

基于 AOSP（Android 12 ~ 15）电源管理子系统源码梳理

涵盖：分层架构 → 启动 → 状态机 → WakeLock → 亮灭屏 → Doze → Suspend → 调试 → 面试题

# 一、分层架构总览

Android 电源管理遵循严格分层：应用仅声明电源需求，system_server 统一决策，native 向内核申请 suspend blocker，HAL 控制硬件。PMS 本身不做具体策略，而是一个“状态聚合器与决策引擎”。

┌── App 进程 ─────────────────────────────────────────────┐

│ PowerManager (API) → PowerManager.WakeLock              │

│ PowerManagerGlobal → IPowerManager.aidl (Binder)        │

└─────────────────────────────────────────────────────────┘

↓

┌── system_server ────────────────────────────────────────┐

│ PowerManagerService (PMS)      ← 状态机 / wakelock 汇总  │

│  ├ Notifier                    ← 广播与 doze/交互通知    │

│  ├ WirelessChargerDetector     ← 无线充唤醒判定          │

│  ├ BatterySaverController      ← 省电模式状态机          │

│  ├ LowPowerStandbyController   ← 低功耗待机（A12+）      │

│  └ suspend blockers（Java 侧持有计数）                   │

│ DisplayManagerService          ← DisplayPowerController  │

│ ActivityManager / DeviceIdleController / ThermalService  │

│ BatteryStatsService            ← wakelock 耗电记账        │

└─────────────────────────────────────────────────────────┘

↓ JNI

┌── Native ───────────────────────────────────────────────┐

│ com_android_server_power_PowerManagerService.cpp         │

│ /sys/power/wake_lock、/sys/power/wake_unlock             │

│ Power HAL (android.hardware.power.IPower)               │

│  ├ setMode / setFeature / boost / hintSession (ADPF)     │

│  └ 与内核 sched / cpufreq / thermal 联动                 │

└─────────────────────────────────────────────────────────┘

↓

┌── Kernel ───────────────────────────────────────────────┐

│ suspend framework (wakeup source)、CPU idle、DVFS        │

└─────────────────────────────────────────────────────────┘

关键源码位置：

| 模块 | 源码路径 |
| --- | --- |
| Java 核心 | frameworks/base/services/core/java/com/android/server/power/PowerManagerService.java |
| 通知 / 广播 | .../power/Notifier.java |
| 省电模式 | .../power/batterysaver/BatterySaverController.java |
| 低功耗待机 | .../power/LowPowerStandbyController.java |
| 显示电源 | .../display/DisplayPowerController.java、DisplayPowerState.java |
| JNI | frameworks/base/services/core/jni/com_android_server_power_PowerManagerService.cpp |
| 应用 API | frameworks/base/core/java/android/os/PowerManager.java |
| Power HAL | hardware/interfaces/power/aidl/android/hardware/power/IPower.aidl |

# 二、核心类职责

| 类 | 职责 |
| --- | --- |
| PowerManagerService | 唯一权威状态机：维护 mWakefulness、全部 WakeLock、user activity，与 Display / Notifier 协同 |
| Notifier | 屏幕开关与亮度广播、交互状态、Doze 事件、无线充提示、电池告警 |
| DisplayPowerController | 把 PMS 的电源请求翻译为屏幕状态（OFF/DIM/ON）与亮度曲线，并回调 PMS |
| BatterySaverController | 省电模式状态机（手动/自动触发、与 Doze/自适应电池协同） |
| LowPowerStandbyController | Android 12+ 低功耗待机：限制网络与唤醒，仅白名单可用 |
| DeviceIdleController | Doze 调度者：进入 idle 后通知 PMS 进入 DOZING |
| BatteryStatsService | 记录 wakelock 持有者、时长、uid，供 dumpsys batterystats 分析 |

# 三、启动流程（SystemServer）

SystemServer.startBootstrapServices()

→ mSystemServiceManager.startService(PowerManagerService.class)

├─ 创建内部 Handler（后台任务）/ 状态机运行在主线程

├─ nativeInit()  → 创建 native 侧状态、注册 suspend blocker 名称

├─ 初始化 mWakefulness = AWAKE（或按 boot 参数）

└─ publishBinderService(Context.POWER_SERVICE, new BinderService())

SystemServer.startOtherServices()

→ powerManagerService.systemReady(...)

├─ 注册 DisplayManagerInternal.DisplayPowerCallbacks

├─ 读取设置：屏幕超时、亮度、省电模式

└─ 监听电池状态（BatteryService）

→ ActivityManagerService.systemReady()

→ onBootPhase(PHASE_BOOT_COMPLETED)

→ mBootCompleted = true

→ updatePowerStateLocked()   // 首次完整收敛

·线程模型：PMS 全程运行在 system_server 主线程，所有状态变更在 mLock 内串行执行，无独立工作线程；耗时任务（写设置等）经 mHandler 异步化。

·依赖关系：AMS 依赖 PMS（进程冻结/后台限制），DMS 依赖 PMS（屏幕状态），BatteryService 向 PMS 提供充电状态。

·LocalService：系统内部通过 PowerManagerInternal 调用（userActivity、setWakefulnessLocked 等），避免 Binder 开销。

# 四、核心状态机：四个状态 + 一个收敛函数

## 1. Wakefulness（设备唤醒状态）

| 状态 | 含义 | 典型场景 |
| --- | --- | --- |
| WAKEFULNESS_ASLEEP | 睡眠：屏幕灭、可 suspend | 电源键熄屏、超时熄屏 |
| WAKEFULNESS_AWAKE | 唤醒：正常使用 | 亮屏交互 |
| WAKEFULNESS_DREAMING | 屏保 / Daydream | 充电且空闲时启动 Dream |
| WAKEFULNESS_DOZING | Doze 低功耗显示 | 手机 Doze / 穿戴常亮 |

状态切换入口：wakeUpInternal() / goToSleepInternal() / napInternal() / dreamInternal()，最终都调 setWakefulnessLocked() → mDirty |= DIRTY_WAKEFULNESS → updatePowerStateLocked()。

## 2. mDirty：脏标记驱动的增量更新

// 典型 dirty 位

DIRTY_WAKE_LOCKS | DIRTY_WAKEFULNESS | DIRTY_USER_ACTIVITY

DIRTY_CHARGING_STATE | DIRTY_DISPLAY_POWER | DIRTY_SETTINGS ...

任何输入（acquire wakelock、用户触摸、插拔充电器、设置变化）只置位 dirty，再统一进入 updatePowerStateLocked() 收敛，避免多处直接改状态导致不一致。

## 3. updatePowerStateLocked()：整个 PMS 的“心脏”

PowerManagerService.java（节选）

private void updatePowerStateLocked() {

if (!mSystemReady || mDirty == 0) return;

updateIsPoweredLocked(mDirty);                 // 充电/电池状态

updateStayOnLocked(mDirty);                    // 保持唤醒（开发者选项）

updateWakeLockSummaryLocked(mDirty);           // 汇总 wakelock 能力

updateUserActivitySummaryLocked(now, mDirty);  // 计算超时

updateWakefulnessLocked(mDirty);               // 是否该睡/该醒

updateProfilesLocked(now);                     // 用户配置文件

updateDisplayPowerStateLocked(mDirty);         // 请求屏幕状态

updateDreamLocked(mDirty, displayBecameReady); // Dream/Doze 切换

updateSuspendBlockerLocked();                  // 内核 suspend blocker

finishWakefulnessChangeIfNeededLocked();

}

## 4. 汇总逻辑（简化）

mWakeLockSummary   = 所有 wake lock 的 flags 按位或

mUserActivitySummary = 用户最近活动 + 超时策略（含 Doze、StayOn）

mDisplayReady      = DisplayPowerController 是否已就绪

→ updateWakefulnessLocked:

若 (无 full/bright wakelock) 且 (userActivity 超时) → ASLEEP

若 充电 + StayOn                                   → 保持 AWAKE

→ updateSuspendBlockerLocked:

mHoldingWakeLockSuspendBlocker = (存在 partial wakelock)

mHoldingDisplaySuspendBlocker  = (display 需要供电)

任一为真 → 持有 "PowerManagerService.WakeLocks"/".Display"

# 五、WakeLock 体系

## 1. 类型与标志

| Flag | 值 | 行为 |
| --- | --- | --- |
| PARTIAL_WAKE_LOCK | 1 | CPU 保持运行，屏幕可灭（最常用） |
| SCREEN_DIM_WAKE_LOCK | 6 | 保持屏幕暗显（已弃用） |
| SCREEN_BRIGHT_WAKE_LOCK | 10 | 保持屏幕高亮（已弃用） |
| FULL_WAKE_LOCK | 26 | CPU + 屏幕全亮 + 键盘灯（已弃用） |
| PROXIMITY_SCREEN_OFF_WAKE_LOCK | 32 | 贴近传感器灭屏（通话场景） |
| DOZE_WAKE_LOCK | 64 | 系统内部 Doze 使用 |
| DRAW_WAKE_LOCK | 128 | 系统绘制相关 |
| ACQUIRE_CAUSES_WAKEUP | 0x10000000 | 获取即亮屏 |
| ON_AFTER_RELEASE | 0x20000000 | 释放后延迟熄屏 |

注意：应用层 PowerManager.WakeLock 不是内核 wakelock，只是 PMS 内的一个计数对象；PMS 汇总后才会去持内核 suspend blocker。

## 2. Acquire 完整链路

PowerManager.newWakeLock(flags, tag)

→ PowerManager.WakeLock.acquire(timeout)

├─ timeout > 0 时 post 延迟释放消息（Handler）

→ PowerManagerGlobal.acquireWakeLock(...)

→ IPowerManager.acquireWakeLock(flags, tag, packageName,

workSource, historyTag, uid)   [Binder]

→ PMS.BinderService.acquireWakeLock()

→ acquireWakeLockInternal(...)

├─ 权限校验（PARTIAL 需 WAKE_LOCK；系统 flag 需签名权限）

├─ 按 (uid, tag, flags...) 复用已有 WakeLock 或增加引用

├─ BatteryStatsService.noteWakeLockStart(uid, tag)

├─ mDirty |= DIRTY_WAKE_LOCKS

└─ updatePowerStateLocked()    // 立即收敛，可能触发亮屏

## 3. 释放、超时与死亡清理

·release() → releaseWakeLockInternal()：引用计数减到 0 则移除对象，noteWakeLockStop，重新收敛。

·超时释放由应用进程 Handler 触发（acquire(timeout) 时 post 延迟消息）。

·应用进程被杀：Binder DeathRecipient 触发，PMS 清理该连接持有的全部 wakelock，防止泄漏。

·长持有告警：Notifier 记录 mNotifyLongScheduled/mNotifyLongNextCheck，dumpsys power 可见持有者与时长。

·wake lock 泄漏是待机耗电第一大类问题，看 dumpsys power / batterystats 即可定位。

# 六、亮 / 灭屏流程

① 按键: Kernel → InputReader → InputDispatcher

② 策略: PhoneWindowManager.interceptKeyBeforeQueueing(KEYCODE_POWER)

→ PowerManager.wakeUp() / goToSleep()

（reason: WAKE_REASON_POWER_BUTTON / GO_TO_SLEEP_REASON_POWER_BUTTON）

③ PMS goToSleepInternal():

setWakefulnessLocked(ASLEEP)

→ mDirty |= DIRTY_WAKEFULNESS

→ updatePowerStateLocked()

├─ updateUserActivitySummaryLocked: 取消超时

├─ updateDisplayPowerStateLocked: 请求 Display.OFF

│    → DisplayManagerInternal.requestPowerState(...)

│      → DisplayPowerController 动画降亮度 → 关屏

├─ updateSuspendBlockerLocked: 释放 Display suspend blocker

└─ Notifier: 发 ACTION_SCREEN_OFF

④ 全部 wakelock 释放且屏幕关闭 → 释放最后一个 suspend blocker

→ 内核 autosuspend 进入 suspend（/sys/power/state）

亮屏路径对称：wakeUpInternal() → setWakefulnessLocked(AWAKE) → 请求 Display.ON → 点亮屏幕 → 持有 suspend blocker → 发 ACTION_SCREEN_ON。

屏幕超时熄屏是另一条路径：输入事件触发 PowerManagerInternal.userActivity()（PhoneWindowManager 调用）→ 重置 mLastUserActivityTime → updateUserActivitySummaryLocked 计算下次超时 → mHandler 定时到期 → 无 wakelock 则 goToSleepInternal(GO_TO_SLEEP_REASON_TIMEOUT)。

# 七、Doze / Dream / 省电模式 / 低功耗待机

| 机制 | 触发 | 行为 |
| --- | --- | --- |
| Doze | DeviceIdleController 判定 idle | PMS 进入 DOZING，SystemUI DozeService/DozeMachine 接管显示，限制网络与任务 |
| Dream（屏保） | 充电 + 空闲，DreamManagerService 启动 | PMS 进入 DREAMING，显示 Daydream |
| Battery Saver | 电量阈值 / 手动开关（BatterySaverController） | 降亮度、限制后台与网络、延迟 Job |
| Low Power Standby (A12+) | 屏幕关闭进入 | 限制网络/唤醒，仅白名单应用可用 |

# 八、与其它子系统的协同

| 子系统 | 协同点 |
| --- | --- |
| DisplayManagerService | DisplayPowerController 回调 onStateChanged；requestPowerState 控制屏幕 |
| InputManager / PhoneWindowManager | 电源键策略、userActivity() 重置超时 |
| ActivityManagerService | 后台限制、进程冻结、setStayOnWhilePluggedIn |
| BatteryService | 充电状态 → updateIsPoweredLocked |
| ThermalService | 温度 → Power HAL setMode / 限频提示 |
| AlarmManager / JobScheduler | Doze 下白名单与维护窗口对齐 |
| BatteryStatsService | wakelock 记账、dumpsys batterystats |

# 九、Suspend 与内核协作

·两个 Java 侧 suspend blocker：PowerManagerService.WakeLocks（存在 partial wakelock）、PowerManagerService.Display（屏幕需供电）。

·JNI 写入 /sys/power/wake_lock 与 /sys/power/wake_unlock；内核 wakeup_source 计数归零后才允许进入 suspend。

·调试接口：SuspendControlService、dumpsys suspend_control_internal、/sys/kernel/debug/suspend_stats。

·常见“睡不下去”根因：partial wakelock 泄漏、alarm 频繁唤醒、传感器未关闭、USB/充电唤醒源。

# 十、调试命令与典型问题

adb shell dumpsys power                  # 状态、wakelock 列表、display power state

adb shell dumpsys batterystats --power   # 耗电与 wakelock 统计

adb shell dumpsys deviceidle             # Doze 状态

adb shell dumpsys suspend_control_internal

adb shell cat /sys/kernel/debug/wakeup_sources

adb shell cmd power set-mode 0/1         # 模拟省电（需权限）

adb shell settings put system screen_off_timeout 60000

| 现象 | 排查方向 |
| --- | --- |
| 灭屏后很快又亮 | ACQUIRE_CAUSES_WAKEUP wakelock、通知唤醒；对比 mWakefulness 变化与 Notifier 日志 |
| 待机耗电高 | dumpsys batterystats 找 partial wakelock 持有者、alarm 唤醒次数、Doze 是否生效 |
| 屏幕不灭 | FLAG_KEEP_SCREEN_ON、setStayOnWhilePluggedIn、mStayOn、SCREEN_* wakelock |
| 无法进入 suspend | wakeup_sources 查活跃源；检查 suspend blocker 计数与 debug 统计 |

# 十一、Android 12 ~ 15 的演进要点

·Power HAL 重构（AIDL + ADPF）：IPower 提供 setMode / setFeature / createHintSession，游戏与相机可声明帧率与工作量，取代旧的 powerHint 粗粒度接口。

·Low Power Standby（A12）：屏幕关闭后的独立低功耗限制层，与 Doze 解耦。

·与进程冻结协同：配合 CachedAppOptimizer 冻结/压缩后台进程，减少唤醒。

·自适应省电策略：BatterySaverController 与 DeviceIdle 联动更细（按场景降亮度、限制网络、延迟 Job）。

·Android 15：ADPF hint session 精度与可用性增强、Doze 维护窗口策略优化、多 display / 多用户电源策略统一。

# 十二、高频面试题详解

### Q1　PowerManagerService 的整体职责是什么？为什么说它是“状态聚合器”？

PMS 是 system_server 中唯一的电源状态权威：它聚合三类输入——应用申请的 WakeLock、用户活动（输入/超时）、外部状态（充电、Doze、设置）——经 updatePowerStateLocked() 统一收敛，输出三类决策：mWakefulness（睡/醒/Doze/Dream）、屏幕电源请求（交给 DisplayPowerController）、内核 suspend blocker（能否 suspend）。它本身不做亮度曲线、不做省电策略，这些分别由 DisplayPowerController 与 BatterySaverController 负责。

【追问链】

·为什么不让应用直接控制内核 wakelock？——安全与可观测：应用可滥用导致耗电，PMS 可做权限校验、超时、记账（BatteryStats）、长持有告警。

### Q2　updatePowerStateLocked 为什么重要？它做了什么？

所有电源变化的收敛点。九个步骤：充电状态 → StayOn → wakelock 汇总 → 用户活动超时 → wakefulness 判定 → 用户配置 → 显示电源 → Dream 切换 → suspend blocker。用 mDirty 位图做增量，避免每次全量重算；任何入口只置 dirty 并调用它，保证屏幕、wakelock、suspend 三者一致。

【追问链】

·为什么用 dirty 标记而不是每个入口直接改状态？——状态互相依赖（wakelock 影响 wakefulness 影响 display 影响 suspend），集中收敛避免中间态与顺序 bug。

### Q3　WakeLock 的 acquire 到内核 suspend blocker 之间发生了什么？

·Java 层：WakeLock.acquire → PowerManagerGlobal → IPowerManager.acquireWakeLock（Binder）。

·PMS：acquireWakeLockInternal 做权限校验、按 (uid, tag, flags) 复用/新建 WakeLock、BatteryStats 记账、置 DIRTY_WAKE_LOCKS。

·收敛：updateWakeLockSummaryLocked 把 flags 汇总为 mWakeLockSummary；PARTIAL 存在则 mHoldingWakeLockSuspendBlocker = true。

·Native：updateSuspendBlockerLocked 变化时通过 JNI 写 /sys/power/wake_lock 持有 "PowerManagerService.WakeLocks" 或 ".Display"。

·内核：wakeup_source 计数 > 0，autosuspend 不进入 suspend。

【追问链】

·release 之后马上就能 suspend 吗？——还要看 display 是否需要供电（Display blocker）、是否有未释放的其他 wakelock。

·为什么屏幕亮着也要持 blocker？——屏幕刷新与显示链路需要 CPU/显示控制器工作，否则会花屏或黑屏。

### Q4　电源键亮灭屏的完整链路？

Kernel input → InputReader → InputDispatcher → PhoneWindowManager.interceptKeyBeforeQueueing(KEYCODE_POWER) 策略判定（长按关机、短按熄屏/亮屏、双击相机）→ PowerManager.goToSleep/wakeUp → PMS setWakefulnessLocked → updatePowerStateLocked → DisplayPowerController 执行亮度动画与屏幕开关 → Notifier 发 ACTION_SCREEN_OFF/ON → 释放/持有 suspend blocker。

【追问链】

·长按电源键关机走哪里？——PWN 的 powerLongPress → GlobalActions（系统 UI）→ ShutdownThread，与 PMS 无关。

·为什么按键处理在 interceptKeyBeforeQueueing 而不是应用层？——电源键是系统级策略键，必须在分发到应用之前拦截。

### Q5　屏幕超时熄屏是怎么实现的？

输入事件（触摸/按键）触发 PowerManagerInternal.userActivity() 重置 mLastUserActivityTime 并置 DIRTY_USER_ACTIVITY；updateUserActivitySummaryLocked 根据屏幕超时设置与 StayOn 计算下次超时点，mHandler 定时唤醒；到期且无阻止睡眠的 wakelock 时 goToSleepInternal(GO_TO_SLEEP_REASON_TIMEOUT)。

【追问链】

·FLAG_KEEP_SCREEN_ON 怎么生效？——窗口 flag 经 WindowManager 汇总到 PMS 的 mUserActivitySummary/StayOn 判断，阻止超时熄屏但允许手动熄屏。

·为什么播放视频不熄屏？——视频应用持 SCREEN_BRIGHT/或设置 KEEP_SCREEN_ON，PMS 检测到 full/bright wakelock 时不进入 ASLEEP。

### Q6　Doze 与 Dream 的区别？PMS 在其中扮演什么角色？

Doze 是设备空闲的省电机制（限制网络/Job/Alarm），由 DeviceIdleController 调度，PMS 负责把状态切到 WAKEFULNESS_DOZING 并维持低功耗显示；Dream 是屏保（充电空闲时展示内容），由 DreamManagerService 启动，PMS 切到 WAKEFULNESS_DREAMING。PMS 只做状态与显示电源配合，具体限制策略不在 PMS。

【追问链】

·Doze 下为什么还能收到部分广播？——DeviceIdleController 维护白名单与 idle 维护窗口，PMS 仅提供睡眠状态。

### Q7　待机耗电异常如何排查？

·dumpsys batterystats --power 看 wakelock 排行、alarm 次数、各 uid 耗电。

·dumpsys power 看当前 Wake Locks 持有者、mWakefulness、mDisplayReady。

·cat /sys/kernel/debug/wakeup_sources 看内核唤醒源与活跃时长。

·dumpsys deviceidle 确认 Doze 是否正常进入、是否有应用在白名单。

·结合 Perfetto 的 power/suspend track 看唤醒频率与 suspend 间隔。

常见根因：第三方应用 partial wakelock 泄漏、高频 alarm/Job、传感器未注销、网络长连接保活、系统服务异常持锁。

【追问链】

·为什么“飞行模式”下耗电仍高？——排除网络因素后可定位 wakelock、传感器、显示或 SoC 唤醒。

### Q8　Power HAL 与 ADPF 是什么？与 PMS 什么关系？

Power HAL（IPower）是 PMS 向硬件表达电源/性能意图的接口：setMode 切换省电/性能模式，setFeature 开关特性，createHintSession（ADPF，Android 12+）让应用声明“每帧工作量与目标帧率”，HAL 据此调频调压。PMS 负责状态机与策略触发，HAL 负责落地到内核 sched/cpufreq。

【追问链】

·ADPF 与传统 cpufreq governor 的区别？——应用主动告知工作量与 deadline，系统提前调频，减少掉帧与过冲耗电。

·为什么游戏开性能模式仍会热降频？——ThermalService 与 HAL 的温度约束优先，性能提示不能突破热预算。

### Q9　应用如何正确使用 WakeLock？有哪些坑？

·必须成对 acquire/release，优先用 acquire(timeout) 兜底，避免进程异常导致长持有。

·只在前台必要时用 PARTIAL_WAKE_LOCK；后台任务优先 WorkManager/JobScheduler，让系统统一调度。

·Doze 下普通 wakelock 无法阻止网络限制，必须用 setExactAndAllowWhileIdle 或高优先级 FCM。

·避免 SCREEN_* 系列（已弃用），保持屏幕用 FLAG_KEEP_SCREEN_ON。

·注意 WorkSource 传递，便于归因到实际发起方，避免代持导致耗电统计错误。

【追问链】

·为什么 wakelock 在应用被杀后没有泄漏？——PMS 通过 Binder DeathRecipient 清理；但系统进程代持（如 JobService）可能延续。

### Q10　如果要把设备“永不休眠”做进产品，有哪几种方式？各自风险？

·应用层：持 PARTIAL_WAKE_LOCK（常驻）——耗电、易被系统限制、可能触发长持有告警；不推荐。

·窗口层：FLAG_KEEP_SCREEN_ON——只保屏幕，进程退到后台失效。

·系统层：setStayOnWhilePluggedIn(true)——充电时保持唤醒，需系统权限，属开发者选项能力。

·定制 ROM：修改 PMS 的 updateWakefulnessLocked / 关闭超时逻辑，或用 DeviceOwner 策略；影响功耗与热设计，需要产品评估。

·车载/固定设备：走 config 层策略（StayOn + 专用电源 HAL 模式），避免应用层 hack。

【追问链】

·为什么很多“常亮”方案在 Doze 下失效？——Doze 是系统级低功耗状态，普通 wakelock 不能阻止其限制；需白名单或系统级配置。

# 附录 A　状态与常量速查

| 项目 | 值 / 说明 |
| --- | --- |
| WAKEFULNESS_ASLEEP / AWAKE / DREAMING / DOZING | 0 / 1 / 2 / 3（内部状态） |
| PARTIAL_WAKE_LOCK | 1（CPU 运行，屏幕可灭） |
| FULL_WAKE_LOCK | 26（已弃用） |
| PROXIMITY_SCREEN_OFF_WAKE_LOCK | 32（贴近灭屏） |
| ACQUIRE_CAUSES_WAKEUP | 0x10000000（获取即亮屏） |
| ON_AFTER_RELEASE | 0x20000000（释放后延迟熄屏） |
| Suspend blocker 名称 | PowerManagerService.WakeLocks / .Display |
| socket 接口 | /sys/power/wake_lock、/sys/power/wake_unlock |
| GO_TO_SLEEP_REASON_POWER_BUTTON / TIMEOUT | 电源键 / 超时熄屏原因码 |

# 附录 B　答题模板

1. 定位：PMS 是 system_server 的电源状态机与聚合器，不做具体策略。

2. 输入输出：输入 = wakelock + 用户活动 + 充电/设置；输出 = wakefulness + 屏幕电源请求 + suspend blocker。

3. 核心函数：updatePowerStateLocked 九步收敛，mDirty 增量更新。

4. 关键链路：WakeLock acquire → Binder → PMS 汇总 → JNI wake_lock；电源键 → PWN → goToSleep/wakeUp → DisplayPowerController。

5. 延伸：Doze/Dream/Low Power Standby、Power HAL/ADPF、BatteryStats 排查。

# 附录 C　一句话杀手锏

·本质：PMS = 三个输入（wakelock/活动/充电）经一个收敛函数，输出三个决策（wakefulness/display/suspend）。

·关键设计：mDirty + updatePowerStateLocked 单点收敛，保证屏幕、wakelock、suspend 一致。

·应用视角：PowerManager.WakeLock 只是 PMS 内的计数对象，不是内核 wakelock。

·调试三件套：dumpsys power、dumpsys batterystats、/sys/kernel/debug/wakeup_sources。

·演进主线：从粗粒度 powerHint 走向 AIDL Power HAL + ADPF hint session，性能与功耗由应用与 HAL 协同决策。