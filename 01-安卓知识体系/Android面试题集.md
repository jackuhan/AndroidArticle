# Android 面试题集（guoxiaoxing/android-interview）精读总结

## 一、材料速览

- **来源**：GitHub 开源项目 `guoxiaoxing/android-interview` 的 `doc/Android面试题集.md`，作者 guoxiaoxing，本次 PDF 打印于 2018/4/11。原文 652 行 / 439 sloc / 38.6 KB。
- **篇幅**：PDF 共 16 页，提取文本约 2 万字符（含大量页眉页脚重复与图片占位）。
- **性质**：**Android 基础到进阶的中文面试问答清单**，覆盖面很广（四大组件、Framework、进程、内存、图片、打包、架构），但**几乎没有代码**，多数题目只给要点式结论，且配图在 PDF 中丢失。
- **一句话价值判断**：作为「八年前的一面/二面知识点 checklist」仍然好用，适合查漏补缺；但**它是一份 2018 年的快照**，其中约三分之一题目的答案在 2026 年已经过时或被现代 Android 明确废弃，**必须配合修正再看**，否则会答错。
- **本文约定**：`【原文】` 表示 PDF 里的原始答案；`【2026 修正】` 表示我补充/更正的现代答案，属于**扩展内容**。

## 二、核心内容（逐题整理）

### 2.1 系统架构与四大组件

#### Q1 手画 Android 系统架构图，描述各层作用

**【原文】** 从上到下六层：应用框架层、进程通信层、系统服务层、Android 运行时层、硬件抽象层（HAL）、Linux 内核层。

**【2026 修正】** 官方（AOSP）现行分层是五层：System Apps → Java API Framework（应用框架层）→ **Native C/C++ Libraries + Android Runtime（ART）** → HAL → Linux Kernel。原文所说的「进程通信层」指的是 **Binder IPC**，它不是一个独立层，而是横贯 Framework 与 Native 的机制。答题时建议按官方五层答，并额外强调 Binder 是跨层通信骨架。

#### Q2 Activity 如何与 Service 通信

**【原文】** 通过 `bindService()`：Activity 实现 `ServiceConnection`，传给 `bindService()`，在 `onServiceConnected()` 里拿到 Binder 后执行操作。

**【2026 修正】** 成立，但需补充完整通道：
- Activity → Service：`startService(intent)` 传参、`bindService` 拿 Binder 直接调用、`Messenger`、AIDL、`BroadcastReceiver`、共享文件/ContentProvider。
- Service → Activity：**原文漏了反向通信**，实际用 `Messenger`（双向）、`BroadcastReceiver`、`LiveData`/`StateFlow`（同进程）、`ResultReceiver`、`PendingIntent`。
- 现代写法：同进程优先用 **Service + Binder** 或干脆不用 Service（用 `WorkManager`/协程）；跨进程用 AIDL 或 `Messenger`。

#### Q3 Service 的生命周期与两种启动方式的区别

**【原文】**
- `startService()`：调用者退出后 Service 仍存在；生命周期 `onCreate() -> onStartCommand() -> onDestroy()`。
- `bindService()`：调用者退出后 Service 也随之退出；生命周期 `onCreate() -> onBind() -> onUnbind() -> onDestroy()`。
- 同时用：`onCreate() -> onStartCommand() -> onBind() -> onUnbind() -> onDestroy()`。

**【2026 修正】** 生命周期顺序正确（注意原文把 `onDestroy` 拼成了 `onDestory`）。必须补充的现代约束：
- **Android 8.0（API 26）起后台启动限制**：应用处于后台时调用 `startService()` 会抛 `IllegalStateException`，必须改用 `startForegroundService()`，且必须在 5 秒内调用 `startForeground()`，否则 ANR/崩溃。
- **Android 12（API 31）起** 后台启动前台服务被进一步限制，例外场景需用 `expedited` Job（`WorkManager.setExpedited`）。
- 只 `start` 不 `bind` 的 Service 需要显式 `stopSelf()`/`stopService()`；只 `bind` 的在所有客户端 `unbindService()` 后自动销毁；**先 start 再 bind 的必须「既 stop 又 unbind」才会销毁**（这是原文 Q4 的答案，此处合并说明）。
- `onStartCommand()` 的返回值：`START_STICKY` / `START_NOT_STICKY` / `START_REDELIVER_INTENT`，**`START_STICKY` 在现代系统上对保活已基本无效**（见 Q30）。

#### Q5 广播分为哪几种，应用场景

**【原文】** 普通广播（`sendBroadcast()`，最常用）、有序广播（`sendOrderedBroadcast()`，按 priority 从大到小依次接收，动态注册优先，可 `abortBroadcast()` 截断）。

**【2026 修正】** 补充：还有 **粘性广播 `sendStickyBroadcast()`（API 21 已废弃）**、**本地广播 `LocalBroadcastManager`（已废弃）**、**系统广播**（开机、充电、网络变化等）。必须强调的现代限制：
- **Android 7.0（API 24）**：删除了 `CONNECTIVITY_ACTION`、`ACTION_NEW_PICTURE`、`ACTION_NEW_VIDEO` 的静态注册支持。
- **Android 8.0（API 26）**：**静态注册的隐式广播被大面积禁用**（清单注册对绝大多数隐式广播失效），只能用动态注册或显式广播。这是面试高频。
- Android 9+：`NETWORK_STATE_CHANGED_ACTION` 不携带 SSID 等敏感信息。

#### Q6 广播两种注册方式的区别

**【原文】** 静态注册：常驻系统，不受组件生命周期影响，应用退出也能收到，耗电占内存。动态注册：非常驻，跟随组件生命周期，组件结束前需先取消注册，否则泄漏。

**【2026 修正】** 结论仍成立，但要补三点：
- 静态注册由 `PackageManagerService` 在应用安装/启动时解析清单得到，**进程未启动时 AMS 会先拉起进程再回调 `onReceive()`**；Android 8.0 后这条路对隐式广播基本断了。
- 动态注册必须在 `onStart()`/`onResume()` 配对 `onStop()`/`onPause()` 里 `unregisterReceiver()`。
- **Android 13（API 33）** 起，动态注册非系统广播必须显式指定 `RECEIVER_EXPORTED` / `RECEIVER_NOT_EXPORTED` flag；静态注册含 `intent-filter` 的 receiver 必须显式写 `android:exported`。

#### Q7 广播发送和接收的原理

**【原文】** 五步：继承 `BroadcastReceiver` 重写 `onReceive()` → 通过 Binder 向 `AMS` 注册 → 通过 Binder 向 `AMS` 发送 → `AMS` 按 `IntentFilter`/`Permission` 查找匹配的 Receiver 并投入其所在消息队列 → 消息队列取出后回调 `onReceive()`。

**【2026 修正】** 主干正确。细化：注册是 `AMS.registerReceiver()`（最终存在 `mRegisteredReceivers` 与 `mReceiverResolver`）→ 发送是 `AMS.broadcastIntentLocked()` → 分为 **并行队列（parallel，动态注册，同步分发）** 与 **串行队列（ordered，含静态注册，逐个分发并等待超时）** → `ApplicationThread.scheduleRegisteredReceiver()` → 主线程 `ActivityThread` 反射构造 Receiver 并回调 `onReceive()`。**`onReceive()` 主线程执行，超过 10 秒 ANR**，不能 `bindService()`，需要异步请用 `goAsync()` 或 `JobIntentService`/`WorkManager`。

#### Q8 广播传输的数据是否有限制，是多少，为什么

**【原文】** 未给出答案（题目列出但无正文）。

**【2026 修正】** 有，与 Intent 同一限制：数据经 Binder 传输，**Binder 事务缓冲区上限为 1MB**（`Binder.MAX_VM_SIZE`），且**这是整个进程所有并发事务共享的**，实际约 512KB 就可能出现 `TransactionTooLargeException`。原因：Binder 驱动用一块 mmap 的内核缓冲区做「一次拷贝」，缓冲区大小固定，无法动态扩容。解决：大对象走文件/ContentProvider/共享内存（`Ashmem`、`SharedMemory` API 27+）或 `MemoryFile`。

#### Q9 ContentProvider、ContentResolver 与 ContentObserver 的关系

**【原文】** ContentProvider 管理数据、提供增删改查，可以是数据库/文件/XML/网络，统一接口，可跨进程共享；ContentResolver 通过不同 URI 操作不同 Provider；ContentObserver 观察 Provider 数据变化并通知外界。

**【2026 修正】** 补充：
- 调用链是 `ContentResolver` → Binder → `AMS.getContentProvider()` → 目标进程 `ContentProvider`（首次访问会触发目标进程启动，`onCreate()` **早于 `Application.onCreate()`**）。
- `ContentProvider` 的 CRUD 运行在 **Binder 线程池**，需要自己处理线程安全。
- **Android 12（API 31）起** 带 `intent-filter` 的 provider 必须显式声明 `android:exported`。
- 现代替代：跨进程数据共享现在更多用 **AIDL**、**MMKV（多进程模式）**、**DataStore（不支持多进程，需注意）**，`ContentProvider` 主要用作「文件分享 / 与系统组件交互 / 初始化框架（如 Jetpack Startup）」。

#### Q10 Fragment 常见问题及处理

**【原文】**
- `getActivity()` 空指针：异步任务里调用而 Fragment 已 `onDetach()`；方案是在 Fragment 里用全局变量 `mActivity`，在 `onAttach()` 里赋值。
- Fragment 视图重叠：`onCreate()` 里加载 Fragment 时没判断 `savedInstanceState == null`，导致页面重启时 Fragment 被恢复后又重复 add。

**【2026 修正】**
- `getActivity()` 方案已过时。现代做法：用 **`viewLifecycleOwner`** 绑定协程/ LiveData（`viewLifecycleOwner.lifecycleScope`），异步任务在 `onDestroyView()` 自动取消；或用 `repeatOnLifecycle`。**不要再手动缓存 Activity 引用**（本身就是泄漏源）。
- 重叠问题现代写法：`if (savedInstanceState == null) { supportFragmentManager.commit { replace(R.id.container, MyFragment()) } }`，配合 **Fragment 1.2+ 的 `setMaxLifecycle`** 与 **`FragmentContainerView`**。另外 `androidx.fragment 1.6+` 对重复 add 同 tag 有更强校验。

#### Q11 Intent 传递数据大小限制与解决

**【原文】** 约 1M，超过会**静默崩溃**。解决：进程内用 EventBus、文件缓存、磁盘缓存；进程间用 ContentProvider。

**【2026 修正】**「静默崩溃」表述不准确——实际抛 `TransactionTooLargeException`（`startActivity` 场景下有时被系统吞掉只打日志，所以体感像静默）。上限同上：1MB 共享缓冲区。现代方案：
- 大数据走 **文件 + `content://` URI（`FileProvider`）**、**`ActivityResult API` + 临时文件**、**进程内单例/Repository**。
- 图片走 URI 或 `Bitmap` 的 ashmem 传输（Android 8+ 用 `SharedMemory`）。
- 同进程用 **ViewModel + SavedStateHandle / 共享 Repository / Kotlin Flow** 替代 EventBus。

### 2.2 事件分发与 View 绘制

#### Q12 描述 Android 的事件分发机制

**【原文】** 本质是「事件从哪个对象发出、经过哪些对象、最终由谁处理」，涉及 Activity、Window、View。顺序：`Activity(Window) -> ViewGroup -> View`。三个方法：`dispatchTouchEvent()`、`onInterceptTouchEvent()`、`onTouchEvent()`。给出了伪代码：父 View `dispatchTouchEvent` 先问 `onInterceptTouchEvent`，true 则自己 `onTouchEvent`，否则下发给子 View。

**【2026 修正】** 骨架正确，面试应补齐的关键点：
- `Activity.dispatchTouchEvent()` → `PhoneWindow.superDispatchTouchEvent()` → `DecorView` → `ViewGroup`。
- 完整顺序：`dispatchTouchEvent` →（`ViewGroup`）`onInterceptTouchEvent` → `onTouch`（View 的 `OnTouchListener`）→ `onTouchEvent` → `onClick`。**`onTouch` 返回 true 会吃掉事件，`onClick` 不再执行**。
- **事件序列一致性**：一旦某个 View 消费了 `ACTION_DOWN`，后续 MOVE/UP 都会直接发给它（除非父 View 在 MOVE 时拦截，此时子 View 收到 `ACTION_CANCEL`）。
- 若所有层级都不消费，事件最终回到 `Activity.onTouchEvent()`。
- `requestDisallowInterceptTouchEvent(true)` 可让子 View 反向禁止父 View 拦截（解决滑动冲突）。
- 现代：嵌套滑动统一用 **NestedScrollingParent3/Child3** 或 **RecyclerView + `NestedScrollView`**，手写拦截只作为兜底。

#### Q13 描述 View 的绘制原理

**【原文】** 三步：`onMeasure` 测量大小（顶层父 View 递归调用 `measure()`，`measure()` 调 `onMeasure()`）；`onLayout` 确定位置（递归 `layout()`）；`onDraw` 绘制（ViewRoot 创建 Canvas，顺序为：背景 → 画布图层 → View 内容 → 子视图 → 滚动条）。

**【2026 修正】** 三步仍成立，但必须补充现代细节：
- 起点是 `ViewRootImpl.performTraversals()`，经 `Choreographer` 在 VSYNC 信号到来时驱动（`requestLayout` → `scheduleTraversals` → VSYNC → `doTraversal`）。****这是「16.6ms 一帧」的根源**，也是原文没说的关键**。
- 测量规格是 `MeasureSpec`（`UNSPECIFIED`/`EXACTLY`/`AT_MOST`），父 View 通过 `getChildMeasureSpec()` 传递。
- **Android 5.0+ 默认硬件加速**：`onDraw(Canvas)` 里的 Canvas 实际是 `DisplayListCanvas`，绘制命令被记录成 `RenderNode` 的 DisplayList，真正执行在 **RenderThread**。所以「ViewRoot 创建一个 Canvas」的说法在现代硬件加速路径下已不准确。
- 自定义 View 现代要点：`onMeasure` 处理 `wrap_content` 与 padding、`onDraw` 里**不要创建对象**、用 `RenderEffect`/`Outline` 做圆角阴影、用 `View.invalidate()` 触发重绘。

#### Q14 requestLayout()、invalidate()、postInvalidate() 的区别

**【原文】** `requestLayout()` 递归调用父窗口 `requestLayout()` 直到 `ViewRootImpl`，置 `mLayoutRequested = true`，触发 `onMeasure()` 与 `onLayout()`，**不一定**触发 `onDraw()`。`invalidate()` 递归调用 `invalidateChildInParent()` 直到 `ViewRootImpl.performTraversals()`，`mLayoutRequested = false`，不触发 measure/layout，**但会触发 `onDraw()`**。`postInvalidate()` 功能同 `invalidate()`，可在非 UI 线程调用。总结：需要重新布局用 `requestLayout()`，需要重绘用 `invalidate()`。

**【2026 修正】** 结论正确，补充：
- `invalidate()` 在现代实现里通过 `ViewRootImpl` 的 **`invalidateRectOnScreen`** + `Choreographer` 排程，标脏的是 `RenderNode`，只重绘脏区域。
- `requestLayout()` 也会最终走 `performTraversals()`，且因为布局变化通常伴随重绘，**实际上大概率也会触发 draw**，原文说「不一定」是严谨的。
- `postInvalidate()` 本质是通过 Handler 切回主线程再调 `invalidate()`；现在更常见的是 `View.post { invalidate() }` 或直接切主线程。
- **`requestLayout()` 里改 View 尺寸后再 `invalidate()` 是多余但无害的**。

#### Q15 Scroller 用过吗，原理了解吗

**【原文】** 无答案（只列了题）。

**【2026 修正】** 补充完整：
- **Scroller 本身不滚动任何 View**，它只是一个「位置计算器」：调用 `startScroll(startX, startY, dx, dy, duration)` 后，通过 `computeScrollOffset()` 按插值器（`mInterpolator`）算出当前时刻的 `getCurrX()/getCurrY()`。
- 真正的滚动靠 View 自己：重写 `computeScroll()`，在其中调用 `scroller.computeScrollOffset()`，若返回 true 则 `scrollTo(currX, currY)` 再 `postInvalidate()`，形成循环直到滚动结束。
- 现代用法：**`OverScroller`**（支持边界回弹 over-scroll）+ `ViewCompat.postInvalidateOnAnimation()`；实际开发中绝大多数场景用 **`RecyclerView` / `ViewPager2` / `NestedScrollView`** 即可，手写 Scroller 主要用于自定义滑动控件。

### 2.3 打包、安装与启动流程

#### Q16 APK 的打包流程

**【原文】** 七步：AAPT 打包资源（含 AndroidManifest、布局、xml）→ AIDL 工具处理 .aidl 生成 Java → Javac 编译生成 .class → **DX 工具**将 class 转 DEX → **ApkBuilder** 打包资源与 DEX 成 APK → KeyStore 签名 → 正式版用 **ZipAlign** 对齐（偏移 4 字节整数倍，加快 mmap 访问）。

**【2026 修正】** 这是**本份材料中过时最严重的一题**，需要整体替换：
- `AAPT` → **AAPT2**（增量编译，先 compile 成 .flat 再 link）。
- `DX` → **D8**（dex 编译）+ **R8**（混淆、压缩、优化，取代 ProGuard）。AGP 3.4+ 默认 R8。
- `ApkBuilder` 工具**早已删除**；现代由 AGP 内部（早期 `zipflinger`/`bundletool`）完成打包。
- **ZipAlign 的顺序原文写反了**：正确顺序是 **zipalign → 签名**。`apksigner`（取代 `jarsigner`）要求 APK 先对齐，且**签名后不能再 zipalign**（会破坏 APK Signature Scheme v2/v3 的分块签名）。现在 AGP 自动完成 zipalign + v2/v3/v3.1 签名。
- 新增环节：Kotlin 编译（`kotlinc`）、**资源混淆/压缩**、**`AndroidManifest` 合并（manifest merger）**、**Jetifier/脱糖（desugaring，D8 的 core library desugaring 支持 Java 8+ API）**。
- 分发产物现在是 **AAB（Android App Bundle）**，由 `bundletool` 生成，Google Play 再按设备生成 APK。
- 打包产物目录：`intermediates/` 下 `dex/`、`res/merged/`、`packaged_manifests/` 等。

#### Q17 APK 的安装流程

**【原文】** 六步：复制 APK 到 `/data/app` 并扫描 → 资源管理器解析资源 → 解析 Manifest 并在 `/data/data/` 建应用数据目录 → **对 dex 优化并保存到 dalvik-cache** → 把四大组件信息注册到 `PackageManagerService` → 安装完成后发广播。

**【2026 修正】** 主干保留，修正术语：
- 目录现在是 `/data/app/<pkg>-<random>/`；数据目录 `/data/user/<userId>/<pkg>`。
- **「dalvik-cache」是 Dalvik 时代术语**。ART 时代对应 `/data/app/.../oat/`（以及 `/data/dalvik-cache/` 存放 boot image 与系统 dex 的 oat），`dex2oat` 把 dex 编译成 **`.odex`/`.oat`/`.art`**。
- 安装方式现代分支：PackageInstaller（Session API）、adb install、`pm install`、应用市场静默安装（需权限）。
- 校验环节现在是：v2/v3 签名校验 → `dex2oat` 按编译过滤器（`verify`/`quickend`/`speed-profile` 等）编译 → `PMS` 落库。
- Android 10+ **位置无关代码 + 分区存储**；Android 11+ 安装需要 `REQUEST_INSTALL_PACKAGES`；Android 12+ 需 `android:exported`。

#### Q18 点击应用图标后发生了什么（Activity 启动流程）

**【原文】** 涉及角色：`Instrumentation`（监控应用与系统交互）、`AMS`（组件管理调度中心）、`ActivityStarter`（处理 Intent 与 Flag）、`ActivityStackSupervisor`（管理多个 ActivityStack，高版本多屏引入）、`ActivityStack`（管理任务栈内的 Activity）、`ActivityThread`（最终干活的人）。四个进程：调用者进程（Launcher）、System Server（AMS）、Zygote（fork 新进程）、新应用进程（主线程）。流程：Launcher 以 Binder 请求 AMS → AMS 交 ActivityStarter 处理 Intent/Flag，交 ActivityStackSupervisor 处理进栈，同时以 **Socket** 请求 Zygote fork → Zygote fork 出新进程 → 新进程创建 `ActivityThread`，开 `Looper.loop()` → `ActivityThread` 用 `ClassLoader` 加载并创建 Activity 实例，回调 `onCreate()`。

**【2026 修正】** 这份描述在当时很准确，现代需要更新的点：
- **Android 10+ 引入了 `ActivityTaskManagerService`（ATMS）**，Activity/任务栈相关职责从 AMS 拆分到 ATMS（在 system_server 内），AMS 只管 Service/Provider/Broadcast。面试答「AMS」可以，加一句 ATMS 是加分项。
- `ActivityStackSupervisor` / `ActivityStack` 在 Android 12 之后重构为 **`Task`/`TaskFragment`（`WindowContainer` 树）**，类名与结构变化较大。
- Zygote 通信：老版本用 **Socket**，Android 11+ 引入了 **USAP（Unspecialized App Process）池** 与更高效的 Zygote 通信（`ZygoteProcess`，Android 13+ 部分场景用 **Zygote 的 socket + `ZygoteCommandBuffer`**）。
- `Application` 创建早于 Activity：`ActivityThread.handleBindApplication()` → `LoadedApk.makeApplication()` → `Application.onCreate()` → `handleLaunchActivity()`。
- `Instrumentation` 仍是 Hook 插件化的关键入口（`newActivity()`/`callActivityOnCreate()`）。

#### Q19 BroadcastReceiver 与 LocalBroadcastReceiver 的区别

**【原文】** `BroadcastReceiver` 是跨应用广播，用 Binder 实现；`LocalBroadcastReceiver` 是应用内广播，用 **Handler** 实现，利用了 `IntentFilter` 的 match 功能，效率高。

**【2026 修正】** **重要修正：`LocalBroadcastManager` 已在 `androidx.localbroadcastmanager` 1.1.0 被官方废弃（deprecated）**。官方推荐替代：
- 同进程事件通信 → **`LiveData` / `StateFlow` / `SharedFlow`**（生命周期安全）。
- 跨组件一次性结果 → `Activity Result API`。
- 如果一定要用事件总线，Jetpack 时代建议用 **`kotlinx.coroutines.flow` 的 `SharedFlow`** 或 `EventBus`（仅存量项目）。理由：`LocalBroadcastManager` 只能主线程、类型不安全、无生命周期感知，且是单例全局状态。

#### Q20 Handler 机制

**【原文】** 角色：`Message`（消息）、`MessageQueue`（消息队列，添加/取走消息）、`Looper`（循环器，分发消息给处理者）、`Handler`（发送与处理）。流程：`Handler.sendMessage()` → `MessageQueue` → `Looper.loop()` 取出交给 `target` Handler → `handleMessage()`。强调 **Java 层之外还有 C++ 层**，`MessageQueue` 是 Java 与 C++ 的桥梁（`nativePollOnce`/`nativeWake`）。

**【2026 修正】** 全部正确，补充高频追问点：
- **`Looper.loop()` 为什么不会卡死主线程**：没有消息时通过 `MessageQueue.next()` → `nativePollOnce()` → **epoll_wait 阻塞休眠**，释放 CPU；有消息/超时被 `nativeWake()` 唤醒。
- **主线程 Looper 不允许 `quit()`**，子线程 Looper 用完必须 `quitSafely()`，否则线程泄漏。
- **`Message` 用 `obtain()` 复用池（链表，默认 50）**，避免频繁 GC。
- **同步屏障（Sync Barrier，`postSyncBarrier()`）**：插一个无 target 的 Message，让异步消息（VSYNC、UI 刷新）优先执行；`Choreographer` 与 `ViewRootImpl.scheduleTraversals()` 正是靠它保证渲染优先。**用完必须 `removeSyncBarrier()`**。
- **`Handler()` 无参构造已废弃**（API 30），必须显式传 `Looper`。
- 现代替代：主线程切换用 **`Handler(Looper.getMainLooper())` / `View.post()` / `lifecycleScope.launch(Dispatchers.Main)` / `withContext(Dispatchers.Main)`**。
- `IdleHandler`：空闲时执行任务，可做启动优化（但要注意耗时）。

#### Q21 Binder 机制

**【原文】** 用途：进程间通信，各应用与系统服务都在独立进程。为什么不用 Linux 现有 IPC：管道（一页内存，缓存有限）、消息队列（两次拷贝 + CPU 消耗）、共享内存（无拷贝最快，但同步复杂、易死锁）、套接字（通用但效率低，适合跨机/跨网络）、信号量（锁机制，用于同步而非通信）、信号（适合中断控制）。选 Binder 的三个理由：**高性能**（只需一次拷贝，仅次于共享内存）、**稳定性**（C/S 架构，客户端服务端独立，不像共享内存要自己处理同步死锁）、**安全性**（为每个应用分配 UID 作为身份标识，UID/PID 由内核空间填充，传统 IPC 由用户自己填，可被篡改）。

**【2026 修正】** 三个理由仍是标准答案。补充：
- **一次拷贝的原理**：`mmap` 让内核缓冲区与用户空间接收方地址空间建立映射，数据从发送方用户空间 `copy_from_user` 到内核缓冲区，接收方直接读映射区 → 一次拷贝。
- Binder 线程：`ProcessState` 启动线程池（默认 15，`BinderInternal` 限制），`IPCThreadState` 负责 `talkWithDriver`。
- **Android 8.0+ 的 Treble 项目**：引入 **HIDL**（后被 **AIDL for HAL** / Stable AIDL 取代）与 `hwbinder`、`vndbinder` 三套 Binder 驱动，把 framework 与 vendor 解耦。
- **Android 10+**：`libbinder_ndk`，可用 C++ NDK 写 Binder 服务。
- 传输限制 1MB；`Binder` 死亡通知用 `linkToDeath()` / `DeathRecipient`。
- 现代面试高频：**AIDL 的 `oneway`（异步非阻塞）、`in/out/inout` 定向 tag、`Parcelable` 与 `Parcel` 的对应关系**。

#### Q22 Activity 的生命周期及如何管理

**【原文】** 只有三种是稳态：`Resumed`（前台可交互）、`Paused`（被部分遮挡，无法接受输入）、`Stopped`（完全隐藏进后台），其余是中间态。调度流程：点击跳转新 Activity，Activity 入栈、生命周期切换，这个过程在 `ActivityStack`（运行在 Server 进程）里完成 → Server 进程通过 `ApplicationThreadProxy` 向 app 进程的 `ApplicationThread` 发起 Binder 调用 → `ApplicationThread` 在其他线程，于是通过 Handler 向主线程 `ActivityThread` 发消息 → 主线程执行相应操作并回调生命周期方法。**注：`ActivityThread` 不是线程**，它没继承 Thread 也不是 Thread 接口，只是运行在主线程里的对象。

**【2026 修正】** 全部正确，`ActivityThread` 不是线程这一点是很好的加分项。补充：
- 现代生命周期管理统一走 **`LifecycleOwner` / `LifecycleRegistry`**（`ComponentActivity` 通过 `ReportFragment` 派发事件），推荐用 **`LifecycleObserver` / `repeatOnLifecycle`** 而不是手写回调。
- Android 10+ 的 **多窗口/折叠屏** 带来 `onMultiWindowModeChanged()`；Android 12+ `onPictureInPictureModeChanged()`。
- 横竖屏重建：`android:configChanges` 与 `ViewModel` + `SavedStateHandle`（`onSaveInstanceState` 有 1MB Binder 限制，`SavedStateHandle` 同样受限）。

#### Q23 Activity 的通信方式

**【原文】** `startActivityForResult`、`EventBus`、`LocalBroadcastReceiver`。

**【2026 修正】** 需要更新：
- **`startActivityForResult()` / `onActivityResult()` 已废弃**，官方替代是 **Activity Result API**：`registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { ... }`，且在 `CREATED` 之前注册。
- **`LocalBroadcastReceiver` 已废弃**（见 Q19）。
- 现代清单：`Activity Result API`、`ViewModel` + `StateFlow`（同一 Activity 内 Fragment 间共享，用 activityViewModels）、`SavedStateHandle`、`SharedFlow` 事件、进程间用 AIDL/ContentProvider。

#### Q24 Android 里有几种 Context 对象

**【原文】** `Context` 是抽象类，具体实现是 `ContextImpl`，`ContextWrapper` 是包装类（内部 mBase 也是 `ContextImpl`），`Activity`、`Service`、`Application` 都直接或间接继承 `ContextWrapper`。

**【2026 修正】** 正确。补充：
- 常见实例：`Application`、`Activity`、`Service`；`ContextWrapper` 的子类还有 **`ContextThemeWrapper`**（Activity 继承它，承载主题），以及 `MutableContextWrapper`（插件化常用）、`ReceiverRestrictedContext`（广播 `onReceive` 里的 context，不能 `registerReceiver`/`bindService`）。
- 数量：`Application`（1）+ `Activity`（n）+ `Service`（n）。
- 区别：**`startActivity()` 需要 `FLAG_ACTIVITY_NEW_TASK`（非 Activity context）**；**`Activity` 的 context 有主题，`Application` 没有，用于 `inflate` 和 Dialog 会出问题**；**不要持有 Activity context 的静态引用**（泄漏）。

#### Q25 进程和 Application 的生命周期

**【原文】** 一个安装的应用对应一个 `LoadedApk` 对象、一个 `Application` 对象，四大组件中 Application 的获取方式：`Activity`/`Service` 通过 `LoadedApk.makeApplication()` 创建；静态广播通过 `onReceive()` 的第一个参数指向 Application；**`ContentProvider` 无法获取 Application，因为此时 Application 不一定已初始化**。

**【2026 修正】** 最后一句需要修正：准确说法是 **`ContentProvider.onCreate()` 早于 `Application.onCreate()` 执行**，此时 `mApplication` 尚未赋值，因此 `getContext().getApplicationContext()` 可能返回 null（除非常规流程下 `LoadedApk` 已经创建 Application）。现代框架（Jetpack App Startup）正是利用 Provider 的这个时机做统一初始化。

#### Q26 哪些情况会导致内存泄漏，如何分析

**【原文】** 常见情况：持有静态的 Context(Activity) 引用；持有静态 View 引用；内部类/匿名内部类实例无法释放（延迟消息等）且持有外部类强引用（常见于监听器、Handler、Thread、TimerTask）；资源使用后未关闭（BroadcastReceiver、ContentObserver、File、Cursor、Stream）；不正确的单例（单例持有 Activity）；集合类泄漏（静态缓存 HashMap 只增不减）；**错误覆写 `finalize()`**（执行时机不确定导致引用无法释放）。分析工具：Android Profiler 或 **LeakCanary**。

**【2026 修正】** 清单仍是标准答案，补充与修正：
- **`finalize()` 已于 Java 9 被标记 `deprecated`**，Android 上也不建议使用；替代是 `Cleaner`（Java 9+）/ `PhantomReference` / 显式 `close()`。这一条在 2026 年面试中应表述为「历史原因 / 已废弃」。
- 现代高频泄漏源补充：**协程 `GlobalScope` 未取消**、**`lifecycleScope` 用错 scope（用 scope 而非 `viewLifecycleOwner`）**、**`Flow` 未取消收集**、**匿名 `BroadcastReceiver` 动态注册未反注册**、**`RxJava` 的 `Disposable` 未 dispose**、**`WebView` 未销毁**、**静态 `Dialog`/`Toast` 持有 Activity**。
- 工具：**LeakCanary 2.x 无需手动 `install()`（ContentProvider 自动初始化）**；Android Studio 的 **Memory Profiler + `adb shell dumpsys meminfo`**；线上用 **Probe（腾讯）/ KOOM（快手）** 做 OOM 归因。
- 检测原理：LeakCanary 用 `WeakReference` + `ReferenceQueue` + `Heap Dump`（`Debug.dumpHprofData`）+ Shark 分析最短引用链。

#### Q27 Android 有哪几种进程，如何管理

**【原文】** 五类（基本是官方文档译文）：前台进程、可见进程、服务进程、后台进程、空进程；`AMS` 根据策略算法计算进程的 **adj 值**，交由系统内核管理进程。

**【2026 修正】** 分类仍有效。精确化：
- 现代 adj 分级更细（`-1000` native、`-900` system、`-800` persistent、`0` foreground、`100` visible、`200` perceptible、`300` backup、`400` heavy-weight、`500` service、`600` home、`700` previous、`800` service-b、`900` cached、`1001` cached-empty 等，不同版本有微调）。
- **「交由内核管理」不准确**：现代 Android 的用户态守护进程 **`lmkd`（Low Memory Killer Daemon）** 根据 adj 与内存水位（PSI，Android 10+）杀进程，而不是内核 OOM killer。Android 9 之前 lmkd 用内核的 `lowmemorykiller` 驱动，现在完全在用户态。
- Android 12+ 对 cached 进程数量与后台限制更严格。

#### Q28 SharedPreference 性能优化，可以做进程同步吗

**【原文】** SP 是轻量级存储，背后是 xml，位于 `/data/data/<package>/shared_prefs`；创建时**把整个文件全部加载进内存**，文件大会导致：首次取值阻塞主线程（卡顿掉帧）、解析产生大量临时对象导致频繁 GC、key/value 常驻内存。优化建议：不放大 key/value；不相关配置分文件；频繁与不频繁的分开；不要乱 `edit`/`apply`，尽量批量一次提交（多次 apply 会阻塞主线程）；不要存 JSON/HTML（原文这句自相矛盾，意为「不要存大块 JSON/HTML」）。**SP 无法跨进程通信，`MODE_MULTI_PROCESS` 只在 API 11 以前保证重新读文件，仅此而已。**

**【2026 修正】** 需要重大更新：
- **`MODE_MULTI_PROCESS` 已在 API 23 被废弃**，且从未真正保证跨进程安全（无锁、无 mmap 同步），多进程下会出现数据丢失。
- **`commit()` 同步写盘并返回 boolean；`apply()` 异步落盘但会把任务放进 `QueuedWork`，在 `Activity.onStop()`/`Service` 销毁时 `QueuedWork.waitToFinish()` 等待所有写盘完成** → **这是 apply 造成 ANR 的真正原因**，原文「多次 apply 会阻塞主线程」说法笼统。
- **官方现代替代：`Jetpack DataStore`**（`PreferencesDataStore` 基于 Proto/Preferences + **Kotlin 协程 + Flow**，全异步、无主线程阻塞、有事务保证；`ProtoDataStore` 类型安全）。
- 需要多进程的场景：**MMKV（mmap + protobuf，支持多进程 Ashmem 锁）**、或 `ContentProvider` 包装、或 `SQLite`/Room。
- 迁移：`SharedPreferencesMigration` 可把 SP 一次性迁移到 DataStore。

#### Q29 如何做 SQLite 升级

**【原文】** 增表/删表不涉及数据迁移，改表需要迁移。步骤：现有表改名临时表 → 创建新表 → 临时表数据导入新表 → 删除临时表。跨版本升级两种方式：逐级升级（V1→V2→V3）或跨级升级（每个版本写专门升级代码）。

**【2026 修正】** 思路正确，现代实现：
- 首选 **Room**，用 `Migration(1, 2) { db.execSQL(...) }` + `addMigrations()`，或 `fallbackToDestructiveMigration()`（会丢数据，慎用）。Room 2.4+ 支持 **自动迁移 `@AutoMigration`**（配合 `exportSchema = true` 导出的 schema JSON）。
- 原生 `SQLiteOpenHelper.onUpgrade()` 的迁移必须在**事务**内执行，且注意 `PRAGMA foreign_keys`、`ALTER TABLE RENAME`（SQLite 3.25+ 才有 `RENAME COLUMN`）。

#### Q30 进程保活怎么做，如何唤醒其他进程

**【原文】** 两个思路：提升优先级降低被杀概率；拉活已死进程。提升优先级方案：**监控锁屏事件，锁屏时启动一个一像素 Activity，解锁时销毁**，让进程变前台进程优先级最高。拉活方案：利用广播拉活。

**【2026 修正】** **这是本份材料中最「过时且有害」的一题，必须明确否定**：
- 一像素 Activity、静态广播拉活、双进程守护、Native fork 守护、JobScheduler 循环唤醒、账号同步器拉活——这些**在 Android 8（后台服务限制/隐式广播限制）、Android 9（后台应用限制）、Android 12（后台启动限制）、Android 14（更严格的 cached 进程与后台启动）之后已大面积失效**，并且**违反 Google Play 的 Device & Network Abuse 政策**，海外上架会被拒。
- 现代合规做法：
  - 需要长期前台任务 → **`startForeground()` 前台服务**（必须有通知，Android 13+ 需 `POST_NOTIFICATIONS` 权限，Android 14 限制前台服务类型必须声明 `foregroundServiceType`）。
  - 需要延迟/周期任务 → **`WorkManager`**（含 `setExpedited` 加急任务、周期性任务、约束条件），系统统一调度。
  - 需要实时消息 → **推送通道**（FCM / 国内厂商推送：小米、华为、OPPO、vivo、荣耀的厂商推送 + 统一推送联盟）。
  - 需要长连接 → 单进程 Socket + `WorkManager` 保活 + 厂商推送 兜底。
- 面试正确表述：**「保活」本身已经不是一个被鼓励的方向，现代答案是「提升业务合理性 + 使用系统合规组件 + 接受被杀并快速恢复状态」**。

#### Q31 序列化，Android 为什么引入 Parcelable

**【原文】** 序列化是把对象变成二进制流便于存储传输。`Serializable` 是 Java 方案，可能触发频繁 IO，效率低，适合对象持久化/网络传输；`Parcelable` 是 Android 方案，把序列化字节流写入**共享内存**，其他进程从中读出并反序列化，效率高，适合对象间/进程间传递。

**【2026 修正】** 结论正确，但「写入共享内存」的说法需要精确化：`Parcel` 的数据本质是 **Binder 事务缓冲区（mmap 的内核内存）**，跨进程时通过 Binder 传递，并非通用的共享内存（Ashmem）。补充：
- `Parcelable` 需要手写 `writeToParcel`/`createFromParcel` 与 `CREATOR`，**顺序必须严格一致**。
- **Kotlin：`@Parcelize`**（`kotlin-parcelize` 插件）自动生成；Kotlin 2.0+ 已内置（不再需要单独插件）。
- `Serializable` 走反射 + `ObjectOutputStream`，性能差约 10 倍，且需要 `serialVersionUID`；适合**持久化到磁盘**。
- 其它：`Bundle` 内部就是 `Parcel`；`VersionedParcelable`（AOSP）用于跨版本兼容；`kotlinx.serialization` 用于跨端/JSON。

#### Q32 如何计算 Bitmap 占用内存，如何避免 OOM

**【原文】** 公式：**宽 × (inTargetDensity / inDensity) × 高 × (inTargetDensity / inDensity) × 每像素占用字节数**。`inDensity` 是图片所在资源文件夹 dpi，`inTargetDensity` 是屏幕 dpi。两个方法：`getByteCount()`（API 12，最少内存）、`getAllocationByteCount()`（API 19，实际分配内存，复用 Bitmap 时两者不同）。压缩手段：`inPreferredConfig` 改 `RGB_565`、`inSampleSize` 采样率、`inPurgeable` 让系统内存不足时回收。

**【2026 修正】** 公式正确。必须更新的几点：
- **`inPurgeable` 已在 API 21 被废弃**，且行为不可靠（会导致重复解码），**不要再提这个方案**。
- **`RGB_565` 会丢失 alpha 通道**，且现代设备内存充足，收益有限；Android 8.0（API 26）引入了 **硬件位图 `Bitmap.Config.HARDWARE`**（像素存 GPU 显存，不计入 Java 堆）与 `ColorSpace`（如 `F16`）。
- **Android 8.0 起 Bitmap 像素数据存放在 native heap（不再占用 Java 堆 / ashmem）**，所以「Bitmap 导致 Java OOM」的概率大幅下降，但**总量仍然受内存限制，会触发 `OutOfMemoryError`（native 侧）或 LMK**。
- 现代正确做法：使用 **`Glide` / `Coil`（Kotlin 首选）/ `Picasso`**，它们自动处理采样、复用池（`BitmapPool`）、生命周期绑定；手动解码时用 `inSampleSize`（或 `inScaled`/`inDensity`）+ `inBitmap` 复用 + `inPreferredConfig`。
- 大图查看：`BitmapRegionDecoder` + 手势（或 `SubsamplingScaleImageView`）。

#### Q33 不压缩加载高清大图

**【原文】** 使用 `BitmapRegionDecoder` 分区域加载。

**【2026 修正】** 正确。`BitmapRegionDecoder.newInstance()` → `decodeRegion(rect, options)`。现代补充：配合 `ImageView` 手势缩放，或使用 **`SubsamplingScaleImageView`**（支持金字塔分块采样，还支持长图），或 Jetpack Compose 里用 ` coil` 的 `SubcomposeAsyncImage` + 自定义解码器。

#### Q34 内存缓存和磁盘缓存怎么实现

**【原文】** 内存缓存基于 `LruCache`，磁盘缓存基于 `DiskLruCache`，都基于 **LRU 算法 + LinkedHashMap**。LRU = Least Recently Used，最近最久未使用优先淘汰。`LruCache` 用 `LinkedHashMap` 持强引用，按 LRU 淘汰；`LinkedHashMap` 构造参数 `accessOrder = true` 时按访问顺序排序。`DiskLruCache` 多一个 **journal 文件**做磁盘文件管理，格式说明（第一行为固定字符串 `libcore.io.DiskLruCache`，第二行版本号，第三行 App 版本号，第四行每个 key 对应文件数，第五行空行，之后是操作记录：`DIRTY`/`CLEAN`/`REMOVE`/`READ`，`CLEAN` 后记录文件长度）。还提到用 `adb shell run-as` 与 `adb backup` 拷贝缓存目录。

**【2026 修正】** `LruCache` 部分仍完全正确（`androidx.collection.LruCache`）。补充与修正：
- `LruCache` 的 `sizeOf()` 必须重写（默认返回 1，即按条目数计算），否则缓存大小控制失效。
- `DiskLruCache` 是 **Jake Wharton 的第三方库**（`com.jakewharton:disklrucache`），并非 Android SDK 组件；原文里的 `libcore.io.DiskLruCache` 头是 AOSP 老版本的痕迹。现代实现更多用 **OkHttp 的 `Cache`**（内部是 okhttp 自己的 DiskLruCache 变体）或 **Glide/Coil 的磁盘缓存**。
- 现代缓存层次：**OkHttp 网络缓存（`Cache-Control` 驱动的 HTTP 语义缓存）+ 磁盘文件缓存 + 内存 `LruCache` + `BitmapPool`**。
- Android 12+ 有 `AppOpsManager` 限制后台访问缓存；`adb backup` 在现代 Android（尤其 Android 12+）已受限/移除，原文方法已不通用。

#### Q35 PathClassLoader 与 DexClassLoader 的区别

**【原文】** `PathClassLoader`：只能加载已安装到系统的 APK（`/data/app`），Android 默认类加载器。`DexClassLoader`：可以加载任意目录下的 dex/jar/apk/zip。

**【2026 修正】** **需要修正**：自 **Android 8.0（API 26）** 起，`PathClassLoader` 与 `DexClassLoader` 都继承 `BaseDexClassLoader`，且 **`PathClassLoader` 增加了可追加 `dexPath`/`librarySearchPath` 的构造**；**`DexClassLoader` 的 `optimizedDirectory` 参数在 API 26 起被废弃并在后续版本移除**。所以在现代 Android 上，**两者的能力差异已经很小**，插件化/热修复主要靠自定义 `BaseDexClassLoader` 或操作 `DexPathList` 的 `dexElements` 数组。补充：
- **API 27 新增 `InMemoryDexClassLoader`**（直接从 `ByteBuffer` 加载 dex，不落盘，常用于加固/热修复）。
- Android 5.0+ 的 `ClassLoader` 加载受 **ART 的 oat 编译** 影响；Android 9+ 对隐藏 API 有 `@hide` 访问限制（黑名单/灰名单）。
- 双亲委派模型：父加载器优先，热修复正是利用这一点或破坏这一点（如 Tinker 的 `TinkerClassLoader` 插到最前）。

#### Q36 WebView 优化，如何提高加载速度

**【原文】** 慢的原因：加载 H5 前要先初始化 WebView，完全初始化完成之前是阻塞的。优化围绕两点：预加载 WebView；加载 WebView 的同时请求 H5 页面数据。常见方法：全局 WebView；客户端代理页面请求（WebView 初始化完成后向客户端请求数据）；asset 存放离线包。其它：脚本最后运行不阻塞解析；DNS 与连接慢则复用域名与链接；React 框架代码拆分提前解析。

**【2026 修正】** 思路仍成立，现代补充：
- **Android 5.0+ WebView 由 Google Play 系统组件（WebView System Image）独立更新**，内核是 Chromium。可用 `WebView.getCurrentWebViewPackage()` 查看版本。
- 预创建：**WebView 缓存池**（提前在 Application 里 new 几个 WebView 预热，注意内存与 Context 泄漏）；`WebView.setDataDirectorySuffix()`（多进程 WebView 必需）。
- 资源离线：**离线包/预置 assets + 增量更新**（腾讯 VasSonic、阿里 Nebula 思路）。
- 现代 API：**`androidx.webkit.WebViewCompat` / `WebViewAssetLoader`（加载本地 assets 并以 `https://` 域访问，避免 `file://` 跨域与安全风险）**、**`WebSettings.setCacheMode`**、`setDomStorageEnabled`、**Safe Browsing 开关**、**`WebViewCompat.postWebMessage()`（替代 JSBridge 的 `loadUrl` hack）**。
- 现状判断：纯 H5 方案在性能敏感页面已让位给 **RN / Flutter / 小程序容器 / 自研 DSL**，WebView 更多用于协议页、活动页。

#### Q37 Java 和 JS 的相互调用怎么实现，有做过什么优化吗

**【原文】** 提到 `jockeyjs`（`https://github.com/tcoulter/jockeyjs`），对协议进行统一的封装和处理。

**【2026 修正】** 见同目录的 **`Android JSBridge的原理与实现.md`**（本次整理的另一份材料）。现代方案要点：`@JavascriptInterface`（API 17+，但要限制 URL 白名单）、`shouldOverrideUrlLoading` 拦截 scheme、`onJsPrompt` 拦截、**AndroidX WebKit 的 `postWebMessage`/`WebMessageListener`**（官方推荐，支持回调与 origin 白名单校验）。`jockeyjs` 项目早已停止维护，不宜在新项目使用。

#### Q38 JNI 了解吗，Java 与 C++ 如何相互调用

**【原文】** Java 调 C++：声明 native 方法 → `javac` 编译 → **`javah` 命令导出 JNI 头文件** → 实现 native 方法 → 编译 .so → 运行。C++ 调 Java：`FindClass()` → `GetMethodID("<init>")` → `GetMethodID(方法名)` → `NewObject()` → `CallVoidMethod()`，并给出完整 C++ 示例代码，最后 `DeleteLocalRef()` 删除局部引用。

**【2026 修正】** 流程正确，两处必须更新：
- **`javah` 工具在 JDK 10 已被移除**，现代做法是 `javac -h <dir> Xxx.java` 直接生成头文件（或完全用 **JNI 的 `RegisterNatives` 动态注册**，不需要按 `Java_包名_类名_方法名` 命名，这也是 ART 推荐的更优方式）。
- 现代开发首选 **Android NDK + CMake/`ndk-build`**，Kotlin/Java 侧用 `external fun` / `native`，加载用 `System.loadLibrary()`；调试用 `Debug.waitForDebugger()` 不可用时用 `ndk-stack`。
- 高频追问：JNI 引用类型（Local/Global/Weak Global）与必须手动 `DeleteLocalRef`（局部引用表上限 512）；`GetStringUTFChars`/`ReleaseStringUTFChars` 配对；`jni.h` 的 `JavaVM`/`JNIEnv` 线程绑定（`AttachCurrentThread`）；`FindClass` 在非 Java 线程中失败的原因（需用 `ClassLoader`）；`CheckJNI` 模式。
- 更现代的跨语言方案：**JNA（Java Native Access）**（无需写 C 胶水层）与 Rust 的 `jni` crate。

#### Q39 插件化和热修复，区别与原理

**【原文】** 插件化体现在功能拆分，独立开发独立测试，减少主应用规模；热修复体现在 bug 修复，不需重新发版安装即可修复 bug。原理：利用 `PathClassLoader` 和 `DexClassLoader` 加载与 bug 类同名的类替换掉 bug 类；打包时阻止类打上 **`CLASS_ISPREVERIFIED` 标志**，热修复时动态改变 `BaseDexClassLoader` 的 `dexElements` 替换旧类。框架两大类：**Sophix（修改方法指针）**、**Tinker（修改 dex 数组元素）**。

**【2026 修正】** 这是**过时最严重的技术题之一**，需要整体更新：
- **`CLASS_ISPREVERIFIED` 是 Dalvik（Android 4.x 及更早）时代的问题**。ART（Android 5.0+）不再有这个预校验标志，QQ 空间「插桩」方案（在每个类里插一个 hack dex 的引用以避免被打上标志）在 ART 上已无必要。
- 现代热修复主流方案：
  - **底层替换（Sophix/AndFix 思路）**：替换 `ArtMethod` 结构体（Java 方法在 ART 中的表示）的 `entry_point_from_quick_compiled_code` 等字段，即时生效但兼容性风险高（各版本 `ArtMethod` 结构不同）。
  - **类加载（Tinker 思路）**：把补丁 dex 插到 `dexElements`（或 `PathList`）最前面，利用双亲委派让新类优先被加载，**需冷启动生效**。Tinker 现在是腾讯开源主流方案，支持 dex/so/资源修复。
  - **Instant Run / Robust（美团）**：编译期为每个方法插入 `changeQuickRedirect` 钩子（字节码插桩），运行时替换补丁类，即时生效、兼容性好（不依赖 ART 内部结构）。
  - **官方方案**：Google Play 的 **In-App Updates**（不是热修复，是提示用户更新）与 **Play Feature Delivery / Dynamic Feature Module**（动态下发模块，属于合规的「插件化」替代）。
- **合规红线**：Google Play 开发者政策**禁止从 Google Play 以外的来源下载并执行代码**（除特定豁免），因此热修复/插件化在**海外版本基本不可行**，仅国内应用广泛使用。面试要能区分国内外政策。
- 现状：Android 官方 + AGP 8 之后很多热修复框架维护放缓，插件化（RePlugin、VirtualApk、Shadow）也趋于稳定维护状态，新项目更多用 **动态化框架（RN/Flutter/小程序）** 替代。

#### Q40 如何做性能优化

**【原文】** 节制使用 Service（系统倾向保留其进程），可用 `IntentService` 执行完自动停止；界面不可见时释放内存，重写 `onTrimMemory()` 监听 `TRIM_MEMORY_UI_HIDDEN`；避免在 Bitmap 上浪费内存，用压缩图片或 Fresco；使用优化的数据集合 `SparseArray` 代替 `HashMap`（避免基本类型装箱）。

**【2026 修正】** 需要更新：
- **`IntentService` 已在 AndroidX 中被废弃**（Android 8.0 后台限制 + 它的串行后台执行模型不再适用）。替代：**`WorkManager`**（可延期、有约束、需持久化）或 **`CoroutineWorker`**；不需要持久化的即时任务用 **Kotlin 协程 / `ExecutorService`**。
- `onTrimMemory()` 仍有效，但现代更推荐 **`ComponentCallbacks2`** + **`LifecycleObserver`（`ON_STOP`）** + **`onLowMemory()`**；Android 14+ 还有 **`onTrimMemory` 的新等级**。
- `SparseArray` 仍可用，但要注意它内部用二分查找，数据量上千时性能不如 `HashMap`；现代还有 **`ArrayMap`**、**`LongSparseArray`**、以及 Kotlin 的 `IntArray`/原始类型特化集合。
- 2026 年真正会被问的性能方向：**启动优化**（App Startup、类加载、IO 异步化、Baseline Profile / Cloud Profiles）、**渲染与卡顿**（`Choreographer`、`FrameMetricsAggregator`、JankStats、Macrobenchmark）、**包体积**（R8、资源缩减、AAB、动态模块）、**内存**（Heap 与 native 双维度、KOOM）、**电池与后台**（Doze、App Standby、WorkManager 约束）、**基准化测试**（Jetpack Macrobenchmark + Baseline Profile）。

#### Q41 如何防止过度绘制，如何做布局优化

**【原文】** 使用 `include` 复用布局；使用 `merge` 标签避免嵌套；使用 **`stub` 标签**（即 `ViewStub`）仅在需要时展示。

**【2026 修正】** 三点仍正确（注意原文写了「stub 标签」，正式名称是 `ViewStub`）。补充：
- 用 **ConstraintLayout** 扁平化布局（一层搞定，减少嵌套）；`ConstraintLayout 2.x` 的 `Flow`、`MotionLayout`。
- 去掉多余背景（`android:background` 层层叠加是过度绘制首因）；**开发者选项 → 调试 GPU 过度绘制** 与 Layout Inspector 检查。
- `ViewStub` 现代替代：Compose 里完全不需要；View 体系里可用 `AsyncLayoutInflater` 异步 inflate。
- 现代答案：**Jetpack Compose** 从根本上改变了这一题——Compose 没有 `findViewById`、没有深层 View 树，靠重组（Recomposition）与 `Modifier` 绘制，优化方向变成「减少不必要重组（stable 类型、`derivedStateOf`、`remember`）」与「`LazyColumn` 复用」。

#### Q42 如何提交（提升）代码质量

**【原文】** 避免创建不必要的对象（如 for 循环内），减少 GC；尽量用基本数据类型代替引用类型；静态方法调用效率高于动态方法；基本类型与 String 常量用 `static final` 修饰（dex 初始化时即可用）；多使用系统 API（如 `System.arrayCopy()` 比 for 循环快 9 倍以上，底层汇编）。

**【2026 修正】** 方向正确，但需说明**这些是 2010 年代（尤其 Dalvik 时代）的经验**，在 ART + R8 的优化下收益已小得多，2026 年面试更应强调：
- 现代实操：`ArrayDeque` 替代 `Stack`、避免 `enum`（除非必要，ART 上 enum 开销可接受）、`StringBuilder` 复用、`String.format` 少用（慢）、`for-each` 对 `ArrayList` 是 `Iterator`（有对象分配），对数组是索引循环。
- 架构与质量：单向数据流（UDF）、`ViewModel` + `StateFlow`、`Repository` 分层、单元测试（`JUnit` + `Truth`/`Turbine`）与 UI 测试（Compose Testing、Espresso）。
- 静态检查：**Android Lint**、**Detekt**（Kotlin）、**ktlint**、CI 集成；性能：Macrobenchmark + Baseline Profile。

#### Q43 有没有遇到 64k 问题，为什么，如何解决

**【原文】** DEX 文件中 method/field/class 的个数用 **short 类型做索引（两字节，65535）** 限制。安装时 `dexopt` 用 **`LinearAlloc`** 存储方法信息，缓冲区经历 4M/8M/16M 限制，超出抛 `INSTALL_FAILED_DEXOPT`。解决方案是 Google 的 **MultiDex**。

**【2026 修正】** 需要区分两个不同问题：
- **65536 方法数限制（DEX method_idx 是 16 位）**：这是真实且**依然存在**的限制。解决方案是 **MultiDex**。现代细节：**`minSdkVersion >= 21`（ART 原生支持多 dex）时，构建工具默认自动分包，无需 `MultiDex.install()`**；`minSdkVersion < 21` 才需要 `androidx.multidex:multidex` 并在 `Application.attachBaseContext()` 里 `MultiDex.install()`。
- **`LinearAlloc` 限制**：这是 **Dalvik/早期 Android（2.x-4.x）的安装期限制**，主要影响 `minSdk < 21` 的老设备，**在 ART 上已不是问题**。面试中要说明「这是老设备问题，现在基本不用管」。
- 现代更常见的解法其实是：**R8 代码缩减 + 移除无用依赖 + 开启 `minifyEnabled` + 使用 AAB（按 ABI/语言/密度拆分）**，而不是无脑开 MultiDex。
- 相关：Android Gradle Plugin 8+ 默认开启 **DEX 的 `--minimal-main-dex` 智能分包**；还可设置 `multiDexKeepFile` 保证启动必需类在主 dex。

#### Q44 MVC、MVP 与 MVVM 的对比分析

**【原文】** MVC：PC 时代就有，Android 上最早的方案，`Activity`/`Fragment` 这些「上帝角色」承担了 C，小项目顺手，大项目耦合过重、类过大。MVP：为解决 MVC 耦合，核心是提供 `Presenter` 把视图逻辑与业务逻辑解耦。MVVM：用 `ViewModel` 代替 `Presenter`，实现数据与 View 的**双向绑定**，最早的实现是把逻辑写在 xml 里（大规模应用不行），但数据绑定是有用的概念，后续 Google 推出了 `ViewModel` 与 `LiveData` 组件：`ViewModel` 规范了其地位/生命周期/生产方式/跨 Fragment 共享，`LiveData` 提供 Java 层面 View 订阅 ViewModel 数据源的实现。

**【2026 修正】** 这是本份材料里**最具前瞻性、今天依然正确**的一题。补充现代发展：
- **Jetpack ViewModel**：配置变更后存活（因 `ViewModelStore` 存在 `Activity` 的 `NonConfigurationInstances` 中），`viewModelScope` 自动取消协程；`SavedStateHandle` 支持进程死亡恢复；`hiltViewModel()` 依赖注入。
- **LiveData** 在 Kotlin 时代逐渐被 **`StateFlow`/`SharedFlow`** 取代（Flow 有更丰富的操作符、协程原生、可测试性更好）；官方推荐 `repeatOnLifecycle(STARTED) { flow.collect {} }` 或 `flowWithLifecycle`。
- **MVI（Model-View-Intent）** 成为 Android 主流：单向数据流（UDF），`UiState` 不可变，`ViewModel` 暴露单一 `StateFlow<UiState>`，事件走 `SharedFlow<UiEffect>`，View 发 `Intent`/`Action`。
- **Jetpack Compose** 是官方现代 UI 方案，天然适配 MVI：UI 是状态的函数，`remember`/`mutableStateOf` 驱动重组。新项目建议 Compose + ViewModel + StateFlow + Hilt + Room。
- 双向绑定（DataBinding）在现代已**不再推荐用于新项目**（编译慢、调试难），Compose 用单向数据流替代。

## 三、精华提炼

1. 这份材料的价值是**覆盖面**：四大组件、Framework、IPC、内存、图片、打包、架构一网打尽，适合做面试 checklist。
2. **Binder 三性（高性能/稳定性/安全性）** 是全书最经典的答题范式，值得背下来。
3. `ActivityThread` **不是线程**，只是运行在主线程的对象——这是判断候选人是否真读过源码的试金石。
4. **AMS（现代为 ATMS）负责调度，ActivityThread 负责执行，通过 `ApplicationThread` + Handler 跨进程跨线程协作**——整个 Framework 的骨架。
5. 事件分发是 `dispatchTouchEvent` → `onInterceptTouchEvent` → `onTouch`/`onTouchEvent` → `onClick`，并且**事件序列一旦被消费就锁定目标**。
6. View 绘制的驱动者是 **`Choreographer` + VSYNC**，不是简单的递归调用——这是理解卡顿的入口。
7. **LRU 缓存的实现关键是 `LinkedHashMap(accessOrder = true)`**，这一个点能撑起一整道题。
8. `Parcelable` 快在**没有反射、走 Binder 缓冲区**，`Serializable` 慢在反射与 IO，二者场景不同不可混用。
9. **「进程保活」与「Dalvik 时代热修复插桩」是这份材料里最该被淘汰的两个知识点**。
10. MVVM 那道题是全书最现代的一题，它准确预判了 `ViewModel` + `LiveData`（今为 `StateFlow`）的技术走向。

## 四、知识点扩展（超出原文）

> 以下全部是**我的扩展**，原文未涉及。

### 4.1 已过时/需修正答案的题目总表

| 题号 | 原文答案的问题 | 2026 正确表述 |
| --- | --- | --- |
| Q16 APK 打包 | 用 AAPT/DX/ApkBuilder；ZipAlign 写在签名之后 | AAPT2 / D8+R8 / AGP 内部打包；**zipalign 必须在 apksigner 之前**；产物是 AAB |
| Q17 APK 安装 | 「dalvik-cache」是 Dalvik 术语 | ART 的 `dex2oat` 生成 `.oat`/`.art`，落在 `/data/app/.../oat/` |
| Q18 启动流程 | 只有 AMS/ActivityStack | Android 10+ 新增 **ATMS**；Android 12+ 重构为 Task/TaskFragment |
| Q19 本地广播 | 推荐 `LocalBroadcastReceiver` | **`LocalBroadcastManager` 已废弃**，改用 `StateFlow`/`SharedFlow` |
| Q23 Activity 通信 | `startActivityForResult` | **已废弃**，改用 **Activity Result API** |
| Q28 SharedPrefs | 提到 `MODE_MULTI_PROCESS` | **API 23 已废弃**且不可靠；迁移到 **DataStore**/MMKV |
| Q30 进程保活 | 一像素 Activity、广播拉活 | **已失效且违反 Google Play 政策**；改用前台服务/WorkManager/厂商推送 |
| Q32 Bitmap | 推荐 `inPurgeable` | **API 21 已废弃**；Android 8+ 像素在 native heap，用 Glide/Coil |
| Q35 类加载器 | DexClassLoader 才能加载外部 dex | **API 26 起差异消失**，`optimizedDirectory` 被移除；新增 `InMemoryDexClassLoader` |
| Q38 JNI | 用 `javah` 生成头文件 | **JDK 10 移除 `javah`**，改用 `javac -h` 或 `RegisterNatives` |
| Q39 热修复 | `CLASS_ISPREVERIFIED` 插桩 | **Dalvik 时代方案，ART 上不适用**；现代为 Tinker/Robust；海外受 Play 政策限制 |
| Q40 性能优化 | 推荐 `IntentService` | **`IntentService` 已废弃**，改用 `WorkManager`/协程 |
| Q43 64k | `LinearAlloc` 限制 | **Dalvik/老设备问题**；`minSdk >= 21` 自动分包，主战场是 R8 缩减 + AAB |
| Q26 内存泄漏 | 提 `finalize()` | **`finalize()` 已废弃**，改用显式 `close()`/`Cleaner` |
| Q34 磁盘缓存 | `adb backup` 导出缓存 | **Android 12+ `adb backup` 已被移除/受限** |
| Q27 进程管理 | 「交由内核管理」 | 实际是用户态 **`lmkd`** 按 adj + PSI 水位杀进程 |

### 4.2 2026 年真正高频、但原文没写的题

- **Kotlin 与协程**：`suspend` 函数的 CPS 转换与状态机、`CoroutineScope`/`Job`/`SupervisorJob`、`Dispatchers` 四种、结构化并发、`Flow` 的冷流/热流、`StateFlow` 与 `SharedFlow` 区别、`channelFlow`/`callbackFlow`、`launch` vs `async`。
- **Jetpack 全家桶**：`ViewModel` 生命周期与 `ViewModelStore`、`SavedStateHandle`、`Lifecycle` 与 `repeatOnLifecycle`、`Room` 与 Migration、`WorkManager` 约束与加急任务、`Navigation`（尤其 Compose Navigation）、`Paging3`、`Hilt`（`@HiltAndroidApp`/`@Inject`/`@AndroidEntryPoint`/Scope）。
- **Jetpack Compose**：重组（Recomposition）与跳过、`remember`/`mutableStateOf`/`derivedStateOf`、`SideEffect` 三件套（`LaunchedEffect`/`DisposableEffect`/`SideEffect`）、`Modifier` 链、`LazyColumn` 与 key、状态提升、`snapshotFlow`。
- **性能与稳定性**：启动优化的四个阶段（App Startup / 首页预加载 / 懒加载 / Baseline Profile）、`Macrobenchmark` + `BaselineProfile`、`JankStats` 监控卡顿、ANR 的成因与 `/data/anr/traces.txt`（现为 `tombstones` + `DropBox`）、OOM 与 native 内存（KOOM/Probe）。
- **Framework 新机制**：`Choreographer` 与 VSYNC、同步屏障、`RenderThread`、`ATMS`、`lmkd`、`ART` 的 AOT/JIT/Profile-guided 编译、隐藏 API 限制（Android 9+）。
- **安全与合规**：Android 13 通知权限与运行时权限细分、Android 12 的 `android:exported` 强制、Android 11+ 分区存储、`PendingIntent` 必须声明 `FLAG_IMMUTABLE`、签名方案 v2/v3/v3.1、Play 政策对动态代码加载的限制。

## 五、关键代码速查

### 5.1 Handler 跨线程通信（含内存安全写法）

```java
// 现代写法：显式传 Looper，静态内部类 + WeakReference 避免泄漏
public class MainActivity extends AppCompatActivity {
    private static class SafeHandler extends Handler {
        private final WeakReference<MainActivity> ref;
        SafeHandler(@NonNull Looper looper, MainActivity activity) {
            super(looper);                      // 必须显式传 Looper（无参构造已废弃）
            this.ref = new WeakReference<>(activity);
        }
        @Override public void handleMessage(@NonNull Message msg) {
            MainActivity a = ref.get();
            if (a == null) return;              // Activity 已销毁，直接丢弃消息
            if (msg.what == MSG_RESULT) {
                a.render((String) msg.obj);
            }
        }
    }
    private final SafeHandler mHandler = new SafeHandler(Looper.getMainLooper(), this);

    private void loadAsync() {
        Executors.newSingleThreadExecutor().execute(() -> {
            String data = doHeavyWork();
            Message m = Message.obtain(mHandler, MSG_RESULT, data); // 复用 Message 池
            mHandler.sendMessage(m);
        });
    }
}
```

Kotlin 等价写法（2026 推荐）：

```kotlin
viewLifecycleOwner.lifecycleScope.launch {           // 自动随 View 销毁取消
    val data = withContext(Dispatchers.IO) { doHeavyWork() }
    render(data)                                     // 自动切回主线程
}
```

### 5.2 View 绘制与自定义 View 骨架

```java
public class MyView extends View {
    private Paint mPaint;

    public MyView(Context context, AttributeSet attrs) { super(context, attrs); init(); }

    private void init() {
        // 不要在 onDraw 里 new 对象：绘制每帧都会调用，会产生大量临时对象触发 GC
        mPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
    }

    @Override
    protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        // 必须处理 wrap_content：默认实现下 wrap_content 等价于 match_parent
        int w = resolveSize(200, widthMeasureSpec);
        int h = resolveSize(200, heightMeasureSpec);
        setMeasuredDimension(w, h);
    }

    @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);
        // 顺序：背景(drawBackground) -> 自身内容 -> 子 View(dispatchDraw) -> 滚动条
        canvas.drawCircle(getWidth() / 2f, getHeight() / 2f, 50f, mPaint);
    }

    /** 触发重绘：不触发 measure/layout */
    void refresh() { invalidate(); }

    /** 触发重新布局：会走 measure + layout */
    void resize() { requestLayout(); }
}
```

### 5.3 Scroller 驱动滚动（原文无答案，补充）

```java
public class ScrollLayout extends ViewGroup {
    private final OverScroller mScroller;   // 现代用 OverScroller（支持边界回弹）

    public ScrollLayout(Context c) {
        super(c);
        mScroller = new OverScroller(c);
    }

    public void smoothScrollTo(int dx, int dy) {
        mScroller.startScroll(getScrollX(), getScrollY(), dx, dy, 500);
        ViewCompat.postInvalidateOnAnimation(this);   // 与 VSYNC 对齐，比 invalidate 更平滑
    }

    @Override
    public void computeScroll() {                     // invalidate 循环中反复回调
        if (mScroller.computeScrollOffset()) {        // 按插值器算出当前时刻位置
            scrollTo(mScroller.getCurrX(), mScroller.getCurrY());
            ViewCompat.postInvalidateOnAnimation(this);
        }
    }
}
```

### 5.4 LruCache 内存缓存（要点：`sizeOf` 必须重写）

```java
int maxMemory = (int) (Runtime.getRuntime().maxMemory() / 1024);
int cacheSize = maxMemory / 8;                       // 取可用内存的 1/8

LruCache<String, Bitmap> mMemoryCache = new LruCache<String, Bitmap>(cacheSize) {
    @Override protected int sizeOf(String key, Bitmap bitmap) {
        // 默认返回 1（按条目数算），必须重写为按字节算，否则缓存容量控制失效
        return bitmap.getByteCount() / 1024;
    }
    @Override protected void entryRemoved(boolean evicted, String key,
                                          Bitmap oldValue, Bitmap newValue) {
        // 淘汰回调：此处可回收到 BitmapPool（Glide 的做法）
    }
};
// 内部实现：LinkedHashMap(initialCapacity, 0.75f, true) —— accessOrder=true 按访问顺序排序
```

### 5.5 现代 IPC：AIDL 与 Kotlin Flow 替代本地广播

```aidl
// IUserService.aidl
interface IUserService {
    oneway void reportEvent(in String event);   // oneway = 异步非阻塞
    String getUserName(in int userId);
}
```

```kotlin
// 替代 LocalBroadcastManager：进程内事件总线（StateFlow / SharedFlow）
object EventBus {
    private val _events = MutableSharedFlow<AppEvent>(extraBufferCapacity = 1)
    val events: SharedFlow<AppEvent> = _events.asSharedFlow()
    suspend fun post(e: AppEvent) = _events.emit(e)
}

// 收集端（生命周期安全）
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        EventBus.events.collect { handle(it) }
    }
}
```

## 六、面试宝典（12 问，含原文答案修正）

**Q1：Binder 为什么只需要一次拷贝？传统 IPC 需要几次？**

传统 IPC（管道、消息队列、Socket）：发送方用户态 → 内核缓冲区 → 接收方用户态，**两次拷贝**。Binder 通过 `mmap` 把内核缓冲区同时映射到**接收方用户空间**，数据只需 `copy_from_user` 一次进入内核缓冲区，接收方直接读映射区域，因此是**一次拷贝**。共享内存是零拷贝但需自行处理同步。

**Q2：为什么 `Looper.loop()` 死循环不会 ANR 掉主线程？**

`loop()` 里调用 `MessageQueue.next()`，无消息时通过 `nativePollOnce()` 走 **epoll_wait 阻塞**，主线程进入休眠让出 CPU；新消息入队时 `nativeWake()` 写 eventfd 唤醒。**ANR 的本质是某条消息处理超时**（广播 10s、前台服务 20s、输入事件 5s），而不是 loop 本身。

**Q3：`invalidate()` 和 `requestLayout()` 的区别，为什么 `requestLayout` 有时不触发 `onDraw`？**

`invalidate()` 只标脏绘制（`mLayoutRequested = false`），只走 `draw`；`requestLayout()` 置 `mLayoutRequested = true`，走 `measure` + `layout`。但如果 `layout()` 后 View 的尺寸位置没变，`draw` 可能被跳过（脏区域为空）。二者最终都会通过 `ViewRootImpl` 的 `scheduleTraversals()` 由 `Choreographer` 在下一个 VSYNC 统一调度。

**Q4：为什么 Android 8.0 之后后台 `startService()` 会崩？**

Android 8.0（API 26）引入后台服务限制：应用进入后台（无可见 Activity、无前台服务）后有短暂宽限期，此后 `startService()` 抛 `IllegalStateException`。替代：`startForegroundService()`（必须 5 秒内 `startForeground()` 显示通知）、`WorkManager`、或 `JobScheduler`。Android 12（API 31）进一步禁止后台启动前台服务（少数豁免场景需用 `setExpedited` 的 WorkManager）。

**Q5：静态注册的广播在 Android 8.0 上收不到，为什么？怎么改？**

Android 8.0（API 26）为抑制后台耗电，**禁止清单静态注册隐式广播**（系统白名单广播除外）。解决：改为 `context.registerReceiver()` 动态注册（进程存活期间有效）；或发送**显式广播**（指定 `setPackage()` / `setComponent()`）；或改用 `WorkManager`/`JobScheduler` 响应系统事件。

**Q6：`SharedPreferences` 的 `apply()` 是异步的，为什么还会 ANR？**

`apply()` 把写盘任务投递到 `QueuedWork`（`QueuedWork.singleThreadExecutor`），看似异步；但 `ActivityThread` 在 `handleStopActivity()`/`handleStopService()`/暂停时会调用 **`QueuedWork.waitToFinish()`**，主线程在此**阻塞等待所有写盘任务完成**。若 SP 文件很大或 IO 拥塞，就会 ANR。这正是官方推荐迁移到 **DataStore**（基于协程 + 文件事务，不在 `waitToFinish` 链路中）的原因之一。

**Q7：说一下 `Bitmap` 内存计算，以及 Android 8.0 之后的变化。**

大小 = 宽 × (inTargetDensity / inDensity) × 高 × (inTargetDensity / inDensity) × 每像素字节数（`ARGB_8888` = 4，`RGB_565` = 2）。Android 8.0 起 **Bitmap 像素数据存放在 native heap**（此前在 Java 堆/ashmem），Java 堆压力降低但 native 内存仍受总内存限制；同时引入 `Bitmap.Config.HARDWARE`（像素在 GPU 显存，不可读像素）。`getByteCount()` 是像素所需最小内存，`getAllocationByteCount()` 是实际分配（`inBitmap` 复用时两者不同）。**`inPurgeable` 已废弃，不要在 2026 年使用。**

**Q8：热修复为什么在现代 ART 上不能再用「阻止打上 `CLASS_ISPREVERIFIED`」的插桩方案？**

`CLASS_ISPREVERIFIED` 是 **Dalvik（Android 5.0 之前）** 为优化 dex 校验加的类标志：若一个类仅引用了同 dex 内的类，会被打上该标志，导致运行时加载其它 dex 中的同名类时报错，因此需要在每个类构造里插桩引用一个外部 dex 的类来规避。**ART 使用 AOT/JIT 编译，没有这个预校验机制**，插桩失去意义。现代方案是 Tinker（改 `dexElements` 顺序，冷启动生效）或 Robust（编译期方法级插桩，即时生效）。

**Q9：为什么会 ANR？线上如何定位？**

成因：主线程消息队列被阻塞，或某条消息执行超时（输入事件 5s、前台广播 10s/后台 60s、前台服务 20s、`ContentProvider` 10s）。常见原因：主线程做 IO/网络/重计算、主线程等锁（与子线程死锁）、Binder 调用对端阻塞、`QueuedWork.waitToFinish()`。定位：本地看 `/data/anr/`；线上用 **`ApplicationExitInfo`（API 30+，`getReason()` 可区分 ANR / 低内存 kill / crash）** + 主线程 `Looper` 的 Printer 监控消息耗时 + 自定义 watchdog 线程 dump 主线程堆栈 + 开源方案（BlockCanary 原理、Matrix、Probe）。

**Q10：`ViewModel` 为什么能在旋转屏幕后存活？和 `onSaveInstanceState` 有什么区别？**

`Activity` 因配置变更重建时，AMS 会把 `NonConfigurationInstances`（含 `ViewModelStore`）经 `ActivityThread` 直接传递给新的 Activity 实例，不经过 Binder 序列化，因此 `ViewModel` 对象本身被保留。**但 `ViewModel` 不能抵御「进程被杀」**——那需要 `SavedStateHandle`（数据会经 `Bundle` 落到 `onSaveInstanceState`，受 Binder 1MB 限制）。区别：`ViewModel` 存大对象与运行时状态、进程死亡即失效；`SavedStateHandle` 存轻量可序列化状态、可跨进程死亡恢复。

**Q11：Kotlin 的 `StateFlow` 和 `LiveData` 该怎么选？**

`LiveData` 生命周期感知、主线程分发、Java 友好，但操作符少、需切线程、测试麻烦，官方在 Kotlin 优先项目中已不再首推。`StateFlow` 是协程原生热流，有 `distinctUntilChanged`（默认去重）、丰富的 Flow 操作符、可在任意 `Dispatcher` 发射、配合 `repeatOnLifecycle(STARTED)` 实现生命周期安全收集，可测试性好。结论：**新项目 Compose/Kotlin 用 `StateFlow`；一次性事件用 `SharedFlow`（或 `Channel`）；存量 Java 项目可继续用 `LiveData`。**

**Q12：启动优化你会怎么做（现代答案）？**

分四层：
1. **减少任务**：用 `Jetpack App Startup` 统一 `ContentProvider` 初始化，把 SDK 初始化改懒加载，去掉 `MultiDex.install()`（minSdk ≥ 21 不需要）。
2. **并行化与异步化**：`ExecutorService`/协程并行跑无依赖任务，IO 提前到 Application 阶段。
3. **延迟与预取**：`IdleHandler` 在首帧空闲后执行非关键任务；`SplashScreen` API（Android 12+）；首页数据预取与视图预加载（`AsyncLayoutInflater` / `Fragment` 预创建）。
4. **编译优化**：**Baseline Profile**（随 AAB 下发，让 ART 安装时预编译热路径）+ R8 全量优化 + AAB 分发。
度量用 **Jetpack Macrobenchmark** 的 `StartupTimingMetric`，线上用 `androidx.tracing` + `JankStats`。

## 七、篇幅评估与去留建议

- **原文篇幅**：PDF 16 页；提取纯文本约 2 万字符（含大量重复的 GitHub 页眉页脚与 URL，实际有效内容约 1.2 万字符，GitHub 原文件标注 38.6 KB / 652 行）。
- **内容密度**：**中**。题目数量多（44 题）、覆盖面广，但**每题平均只有 3-6 行要点**，无代码、无图（原 PDF 的架构图/流程图在文本提取中完全丢失，且 PDF 本身是 GitHub 网页打印版，图片是外链，离线也看不到）。
- **信息是否已被本 md 完整覆盖**：**是**。原文的每一道题、每一条答案要点都已在第二节逐条收录，并且补上了原文缺失答案的题（Q8 广播数据限制、Q15 Scroller）、修正了 16 处过时答案、扩展了现代高频考点。本 md 的信息量**显著大于**原 PDF。
- **结论**：**建议删除原 PDF（`Android面试题集.md.pdf`，2.85 MB），保留本 md 即可。**
- **理由**：
  1. 原文件的唯一价值是「2018 年的一份题目清单」，而清单内容已被本 md 完整搬运；
  2. 原 PDF 是 **网页打印版**，图片在打印时已丢失/外链失效，剩下的纯文本在 md 里更易读、可搜索、可复制；
  3. 2.85 MB 的体积换来的信息量远低于同 md；
  4. 内容本身来自 GitHub 开源仓库（`guoxiaoxing/android-interview`），需要看最新版时直接访问仓库即可，不必保留本地快照；
  5. 反面风险极低——删除后如需复核，本 md 第二节已保留全部原文要点。
- **补充建议**：如果希望保留一份「原始出处」以便追溯，只需在 md 顶部保留仓库链接（已在第一节写明），不必保留 PDF 实体文件。

---

## 面试追问补充：Android 面试题

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：Android 面试题 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：原理到实践的追问与验证。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

