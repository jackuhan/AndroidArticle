# 跨平台技术与 Flutter 深度解析


## 相关文档

- [[13-音视频与NDK-JNI]]
- [[15-计算机基础-网络OS算法设计模式]]
- [[16-存储-WebView-安全与工程细节]]
- [[21-音视频与图像进阶]]
- [[22-SQLite与本地存储进阶]]
- [[12-Jetpack与Compose]]

---

> 面向资深 Android 工程师的深度干货。覆盖 Flutter 架构与渲染原理、Dart 语言要点、三棵树、渲染管线、状态管理、Platform Channel 与混合开发、混合栈、性能与包体积，以及 React Native / Weex / 小程序 / KMM 等方案横向对比。
> 源文档：《Flutter技术进阶.pdf》《Flutter高频面试题》《Get源码解析》《攻坚点（进行中）》《Flutter-Practical》《DsBridge原理分析》《混合跨平台开发面试题》等。

---

## 一、跨平台技术全景与演进

### 1.1 五类跨平台方案的本质分野

跨平台方案的所有差异，最终都可以归约到两个问题：**UI 由谁渲染**、**逻辑由谁执行**。

- **UI 渲染**：自绘（Flutter / Unity） / 原生控件渲染（RN / Weex / 快应用） / WebView 渲染（Hybrid / 小程序） / 完全不共享 UI（KMM/KMP）
- **逻辑执行**：Dart AOT（Flutter） / JS 引擎（RN/Weex/小程序） / Kotlin Native 或 JVM（KMM） / 纯 JS（Hybrid）

**渲染方式决定了性能上限与一致性下限，逻辑执行方式决定了动态性上限。** 这是理解所有方案的钥匙：Flutter 牺牲了动态性（AOT 产物是机器码，iOS 上无法热更新）换取了渲染性能与跨端 UI 一致性；Hybrid 牺牲了性能换取了极致的动态化能力。

### 1.2 三代技术演进

| 代际 | 代表 | 渲染方式 | 通信方式 | 主要矛盾 |
|---|---|---|---|---|
| 第一代 | PhoneGap / Cordova / Ionic | WebView DOM 渲染 | JSBridge（拦截 URL / addJavascriptInterface） | 性能差、体验不像原生 |
| 第二代 | React Native / Weex | 映射为原生 View | Bridge（JSON 异步批量序列化） | Bridge 成为瓶颈、两端一致性难、升级依赖原生发版 |
| 第三代 | Flutter | 自绘（Skia/Impeller 直出 GPU） | Platform Channel / FFI | 包体积、生态、原生能力需要补齐 |
| 平行线 | KMM / KMP | 不共享 UI（各自原生） | 直接函数调用（无桥） | 只解决逻辑复用，不解决 UI 复用 |

### 1.3 选型决策树（纯文本）

```
                     是否需要跨端？
                          |
        +-----------------+------------------+
        | 否                                  | 是
    原生开发                        UI 是否必须复用一套代码？
                                              |
                        +---------------------+----------------------+
                        | 否（只复用业务逻辑）                        | 是
                    KMM / KMP                        是否要求极致动态化（不发版上线）？
                    (expect/actual)                         |
                                        +------------------+-------------------+
                                        | 是                                   | 否
                          Hybrid / 小程序容器 / WebView            团队是否已有 Web/前端栈？
                          (H5 动态下发)                                |
                                                    +-----------------+-----------------+
                                                    | 是                                | 否
                                          React Native (新架构 JSI)              Flutter
                                          两者皆可，看团队与生态                 (自绘, 高性能, 一致性)
                                                    |
                                    现有 App 是原生大量存量代码？
                                                    |
                                        +-----------+-----------+
                                        | 是                     | 否
                                  add-to-app 混合栈          纯 Flutter App
                                  (FlutterBoost / 单引擎)
```

### 1.4 Android 工程师看 Flutter 的心智映射

| Android 概念 | Flutter 对应 | 关键差异 |
|---|---|---|
| `View` / `ViewGroup` | `Widget` + `RenderObject` | Widget 只是配置，不可变，重建极廉价；真正的布局绘制在 RenderObject |
| `ViewRootImpl` / `Choreographer` | `WidgetsBinding` / `SchedulerBinding` + Engine Vsync | Flutter Vsync 来自 Engine 回调，不走 Choreographer 的 Java 层遍历 |
| `onMeasure/onLayout/onDraw` | `performLayout` / `paint` | 单次遍历布局（constraints 向下、size 向上），无多次 measure |
| `invalidate()` / `requestLayout()` | `markNeedsPaint()` / `markNeedsLayout()` | 标记脏后由 `BuildOwner`/`PipelineOwner` 统一 flush |
| `Activity` / `Fragment` | `Route` / `Navigator` | Flutter 页面是 Widget 树里的 Route，不必然对应原生四大组件 |
| `Handler` / `Looper` | Dart Event Loop（microtask + event queue） | 单线程事件循环，无锁 |
| `AsyncTask` / 线程池 | `Isolate` + `compute` | Isolate 内存隔离，无共享内存 |
| `Bundle`/`Intent` | `RouteSettings.arguments` | 传参靠 Dart 对象，无序列化 |
| `RecyclerView` | `ListView.builder` / `SliverList` | 懒加载由 Element 按需 inflate 实现 |

---

## 二、Flutter 三层架构：Framework / Engine / Embedder

### 2.1 架构全图（纯文本）

```
+------------------------------------------------------------------------------+
|  开发者代码  lib/main.dart                                                     |
|  runApp(MyApp()) -> MaterialApp / CupertinoApp / Widget 树                     |
+------------------------------------------------------------------------------+
|                                                                              |
|  ┌────────────────────── Framework（纯 Dart 层）──────────────────────────┐   |
|  │ Material / Cupertino   —— 两套设计语言的组件库                          │   |
|  │ Widgets                —— 基础组件（StatefulWidget/StatelessWidget）     │   |
|  │ Rendering              —— RenderObject / RenderBox / Layer / PipelineOwner│  |
|  │ Gestures / Animation / Painting / Semantics / Services                  │   |
|  │ Foundation / dart:ui   —— 基础类型 + 引擎绑定（Scene/Image/Paragraph）   │   |
|  └────────────────────────────────────────────────────────────────────────┘   |
|             ▲ dart:ui 通过 dart:ffi + Native 方法下沉到 Engine                |
+------------------------------------------------------------------------------+
|  ┌────────────────────── Engine（C/C++，libflutter.so）────────────────────┐   |
|  │ Dart Runtime        —— JIT(Debug) / AOT(Release)，GC、Isolate、热重载     │   |
|  │ Shell               —— Platform/UI/Raster/IO 四个 Task Runner 的调度      │   |
|  │ Animator            —— Vsync 驱动 beginFrame/drawFrame                   │   |
|  │ Rasterizer          —— LayerTree -> DisplayList -> 光栅化                 │   |
|  │ Skia / Impeller     —— 2D 图形后端（Impeller 预编译 shader，消除 jank）   │   |
|  │ SkParagraph         —— 文字排版（libtxt 演进版），字体、换行、BiDi        │   |
|  │ RuntimeController / Window / DartIsolate / AssetManager                  │   |
|  └────────────────────────────────────────────────────────────────────────┘   |
+------------------------------------------------------------------------------+
|  ┌────────────────────── Embedder（平台适配层）─────────────────────────────┐   |
|  │ Android: FlutterActivity / FlutterFragment / FlutterView                 │   |
|  │          FlutterEngine / FlutterJNI / FlutterRenderer / PlatformViewsController│
|  │          职责：提供 Surface、线程、事件（触摸/键盘/无障碍）、生命周期、    │   |
|  │                插件注册（GeneratedPluginRegistrant）、资源与 Asset 读取    │   |
|  │ iOS:     FlutterViewController / FlutterEngine / FlutterDartProject      │   |
|  └────────────────────────────────────────────────────────────────────────┘   |
+------------------------------------------------------------------------------+
|  OS：Android SurfaceFlinger / HWUI ；iOS CoreAnimation / Metal                |
+------------------------------------------------------------------------------+
```

### 2.2 三层职责对比

| 层 | 语言 | 主要职责 | Android 侧关键类 | 是否可跨端复用 |
|---|---|---|---|---|
| Framework | Dart | 组件、渲染对象、手势、动画、主题、路由 | `package:flutter/*` | 100% 复用 |
| Engine | C/C++ | Dart Runtime、图形后端、文字排版、Vsync、光栅化 | `libflutter.so`、`FlutterJNI` | 100% 复用 |
| Embedder | Java/Kotlin/ObjC/Swift | 提供 Surface、线程、输入事件、生命周期、插件宿主 | `FlutterActivity`、`FlutterEngine`、`FlutterView` | 平台专属，不可复用 |

### 2.3 Embedder 的四个核心职责

1. **Surface 提供**：把 `SurfaceTexture`（早期）或 `ImageReader`/`SurfaceControl`（新版本）交给 Engine，Engine 通过 EGL/Vulkan 拿到 `ANativeWindow` 建上下文。
2. **线程与消息循环**：Embedder 提供 Platform Task Runner（Android 上就是主线程 Looper），其余三个 Runner 由 Engine 内部创建。
3. **输入事件**：`MotionEvent` 被转换为 Flutter 的 `PointerEvent` 包（`PointerDataPacket`），通过 `FlutterJNI.dispatchPointerDataPacket` 下沉。
4. **插件与渠道**：`BinaryMessenger` 两端各有一个，Embedder 负责把 Dart 的二进制消息派发到平台线程上的 handler。

### 2.4 Engine 的四个 Task Runner

| Runner | 承担工作 | Android 线程来源 | 阻塞后果 |
|---|---|---|---|
| Platform Task Runner | 所有 platform channel 的原生侧回调、插件调用、Surface 事件 | 主线程（Main Looper） | 卡主线程，与原生 ANR 等价 |
| UI Task Runner | 执行 Dart 代码（isolate）、Build/Layout/Paint、生成 Layer 树 | Engine 自建 Dart 线程 | **掉帧**（jank），Dart 侧耗时直接体现为 UI 卡 |
| Raster Task Runner（旧称 GPU） | 拿 Layer 树做光栅化，提交 GPU 指令 | Engine 自建线程 | 掉帧（合成慢），常见于 shader 编译、超大纹理 |
| IO Task Reader | 图片解码、Asset/字体读取、上传纹理 | Engine 自建线程 | 图片首帧慢，不影响 UI 流畅度 |

> 关键结论：**Dart 中的耗时计算不会阻塞主线程，但会阻塞 UI Task Runner，一样会掉帧。** 因此重计算必须 `Isolate.spawn` / `compute`，而不是"反正不在主线程就无所谓"。

---

## 三、Dart 语言要点（面向 Kotlin/Java 工程师）

### 3.1 AOT 与 JIT：两种编译模式

| 维度 | JIT（Just-In-Time） | AOT（Ahead-Of-Time） |
|---|---|---|
| 产物 | Dart Kernel / IL，运行期解释或编译 | 平台原生机器码（arm64 / armv7 / x64） |
| 使用模式 | **Debug**（`flutter run`） | **Release / Profile** |
| 启动速度 | 慢（需热身） | 快，无解释开销 |
| 峰值性能 | 较低 | 高，接近原生 |
| 热重载 | **支持**（增量注入 Kernel + 重建 Element 树） | 不支持 |
| 包体积 | 大（含 Kernel + 解释器/编译器） | 小（仅机器码） |
| 调试能力 | 完整（断点、assert、Observatory） | 无断点，符号表需单独保存 |

### 3.2 Debug / Release / Profile 三模式

| 模式 | Dart 编译 | assert | Observatory/DevTools | 用途 |
|---|---|---|---|---|
| Debug | JIT（部分解释 + 运行期优化） | **开启** | 全开 | 日常开发与热重载 |
| Profile | AOT | 关闭 | **保留**（性能采样） | 真机性能分析，数据接近 Release |
| Release | AOT | 关闭 | 关闭 | 上线发布 |

> 面试高频陷阱：**"Release 上性能很好，Debug 上很卡"** —— Debug 是 JIT + assert + 大量框架校验，帧率数据无意义。性能必须以 **Profile 模式真机** 为准。

### 3.3 Isolate：内存隔离的并发模型

Dart 没有"线程 + 共享内存"，只有 **Isolate**：每个 Isolate 有独立的堆内存、独立的事件循环，彼此之间通过 `SendPort`/`ReceivePort` 传递**深拷贝消息**（部分类型如 `Uint8List` 可零拷贝转移）。

| 维度 | 线程（Java/Kotlin） | Isolate（Dart） |
|---|---|---|
| 内存 | 共享堆，需要锁/volatile/CAS | **独立堆**，天然无数据竞争 |
| 通信 | 共享对象直接读写 | `SendPort.send()`，消息编解码 + 拷贝 |
| 创建成本 | 高（1MB 栈 + 内核线程） | 高（独立堆，几十 MB 级别），因此不宜频繁创建 |
| 同步原语 | synchronized/ReentrantLock | 不需要，靠消息驱动 |
| 崩溃影响 | 进程级 | Isolate 级（其他 Isolate 存活） |

```dart
// 重计算放到独立 Isolate，避免阻塞 UI Task Runner
Future<int> heavySum(List<int> list) async {
  return await compute(_sum, list); // compute 是 flutter 封装的 Isolate 快捷方式
}

int _sum(List<int> list) {
  var total = 0;
  for (final v in list) { total += v; }
  return total;
}

// 需要长期双向通信时用 Isolate.spawn + ReceivePort
void startWorker() async {
  final receivePort = ReceivePort();
  final isolate = await Isolate.spawn(_workerEntry, receivePort.sendPort);
  final sendPort = (await receivePort.first) as SendPort; // worker 回传自己的 SendPort

  final response = ReceivePort();
  sendPort.send([ 'task', response.sendPort ]);
  final result = await response.first;
  print('result = $result');
  isolate.kill(priority: Isolate.immediate);
}

void _workerEntry(SendPort mainSendPort) {
  final port = ReceivePort();
  mainSendPort.send(port.sendPort);
  port.listen((message) {
    final task = message[0] as String;
    final replyTo = message[1] as SendPort;
    replyTo.send('$task done');
  });
}
```

**Isolate 与 Future 的区别**（高频必答）：
- `Future` 是**同一个 Isolate 内**的事件回调，用于 I/O 等待，不产生并行。
- `Isolate` 是**真正的并行执行单元**，跑在另一个线程 + 另一个堆上。
- 因此 `await Future(() => heavyCpu())` **依然会卡 UI**，必须用 `Isolate`。

### 3.4 事件循环：微任务队列与事件队列

```
                    Dart Event Loop（每个 Isolate 一个）
                                  |
        +-------------------------+--------------------------+
        |                                                    |
  microtask queue（优先）                        event queue（次之）
  - Future.microtask                             - I/O 完成回调
  - 当前 Future 的 then 链续体                    - Timer / 定时器
  - scheduleMicrotask                            - 手势/绘制/Vsync 事件
                                                 - Isolate 间消息（ReceivePort）
执行顺序：main() -> 清空 microtask -> 取一个 event 执行 -> 再清空 microtask -> 再取一个 event ...
```

```dart
void main() {
  print('A');
  Future(() => print('B'));                 // event queue
  Future.microtask(() => print('C'));       // microtask queue，优先
  Future(() => print('D')).then((_) => print('E'));
  scheduleMicrotask(() => print('F'));
  print('G');
}
// 输出：A G C F B D E
// 记住：同步代码先跑完 -> microtask 全部跑完 -> event 逐个跑（每个 event 后再次清空 microtask）
```

**为什么"不会 ANR"但依然会卡**：单线程模型下，一个任务的未捕获异常不会导致程序退出，只会导致该任务后续代码不执行；但一个**耗时同步任务**会独占事件循环，导致绘制事件得不到调度 → 掉帧。

### 3.5 空安全（Sound Null Safety）与 late

- Dart 2.12 起默认启用 sound null safety：类型系统区分 `String` 与 `String?`，非可空类型在编译期保证不会为 null，使 AOT 编译器可以省略大量 null 检查，并支持更强的优化（如 unboxing）。
- 关键操作符：`?`（可空声明）、`!`（非空断言，运行时可能抛 `TypeError`）、`?.`、`??`、`??=`、`...?`。
- `late`：延迟初始化。
  - `late int x;` 声明后首次读取才校验，未赋值读取抛 `LateInitializationError`。
  - `late final int x = computeX();` 懒初始化，首次访问才执行初始化表达式。
  - 注意：`late` 字段如果声明在 Widget/State 中且未初始化就使用，是线上崩溃的常见来源。

### 3.6 const 构造的价值

`const` 不只是"不可变"，它是**编译期常量 + 实例规范化（canonicalization）**：

```dart
const Padding(
  padding: EdgeInsets.all(8.0),
  child: Text('hello'),
);
```

1. 编译期完成对象创建，运行时零分配。
2. 相同的 `const` 构造参数在整个程序中复用同一个实例（`identical(a, b) == true`）。
3. 更关键的是：**`const` 子树在 Widget 重建时不会参与 diff**，Element 复用判定直接短路，大幅减少 build 开销。
4. `ListView` 中的 `const` item、静态装饰、不变的 `SizedBox`，都应该加 `const`。
5. 检测手段：`flutter_lints` 的 `prefer_const_constructors`、`prefer_const_literals_to_create_immutables`。

### 3.7 其他高频语言要点

| 主题 | 要点 |
|---|---|
| 一切皆对象 | 数字、函数、`null` 都是 `Object` 子类；未初始化变量默认 `null` |
| 传参语义 | **值传递（传递引用的副本）**。形参拿到的是对象地址的拷贝，修改对象字段会影响外部，但重新赋值不影响外部 |
| 可见性 | 没有 `public/private`，`_name` 前缀表示库私有 |
| 级联 `..` | 返回 `this` 而非方法返回值，用于链式配置 |
| 单继承 + Mixin | `extends` 单继承，`with` 混入，`implements` 实现；顺序 `extends -> with -> implements` |
| Mixin 约束 | `mixin X on Y` 限定宿主类型；混入冲突时后混入者优先，可用 `super.xxx()` 做链式调用 |
| 泛型型变 | Dart 泛型**协变**且 `List` 可变，存在型变安全问题；2.x 在运行时增加了类型检查（源码文档中的 `CatCage/DogCage` 例子），需要 `covariant` 强化 |
| 构造函数 | 支持 `const`、命名构造、工厂构造 `factory`、重定向、初始化列表、`super.param`（3.x 新增） |
| 异常 | `throw` 任意对象；`try/on/catch/finally`；`on SomeException catch(e, s)` 拿堆栈 |

---

## 四、Widget / Element / RenderObject 三棵树

### 4.1 三棵树关系与更新流程（纯文本图）

```
        ┌──────────────────────────────────────────────────────────────┐
        │ Widget 树：配置（Configuration），@immutable，final 字段       │
        │ 每次 setState / 父级 rebuild 都会重建，创建成本极低（只是一个  │
        │ 轻量级对象 + 几个引用），不代表屏幕上的像素                     │
        └──────────────────────────────────────────────────────────────┘
                                   │
             首次：createElement() inflate 插入树
             更新：Element.update(newWidget)，条件是 canUpdate() == true
                   canUpdate: oldWidget.runtimeType == newWidget.runtimeType
                              && oldWidget.key == newWidget.key
                                   │
                                   ▼
        ┌──────────────────────────────────────────────────────────────┐
        │ Element 树：上下文（BuildContext 就是 Element），可变、         │
        │ 持有 widget 引用 + （RenderObjectElement 额外持有 RenderObject）│
        │ 负责：父子关系、生命周期、依赖注册（InheritedWidget）、         │
        │       dirty 标记与重建调度、Key 决定的复用/移动/重建            │
        └──────────────────────────────────────────────────────────────┘
                                   │
             RenderObjectElement.createRenderObject() 首次
             RenderObjectElement.updateRenderObject() 更新（只改属性）
                                   │
                                   ▼
        ┌──────────────────────────────────────────────────────────────┐
        │ RenderObject 树：真正的布局 + 绘制 + 合成                      │
        │ performLayout / paint / hitTest / 合成边界                    │
        │ 创建与销毁最昂贵，框架尽一切努力复用（这也是"频繁重建不卡"的    │
        │ 根本原因）                                                     │
        └──────────────────────────────────────────────────────────────┘
                                   │  paint() 记录绘制指令到 Layer
                                   ▼
        Layer 树（PictureLayer / TransformLayer / OpacityLayer ...）
                                   │  提交 Scene
                                   ▼
                        Engine 光栅化上屏
```

### 4.2 三棵树对比表

| 维度 | Widget | Element | RenderObject |
|---|---|---|---|
| 本质 | 配置数据（蓝图） | 树中节点实例（上下文） | 布局绘制对象 |
| 可变性 | **不可变**（`@immutable`，字段 final） | 可变 | 可变 |
| 生命周期 | 短（每次 build 丢弃） | 长（跨帧存活） | 长（跨帧存活） |
| 数量关系 | 1 个 Widget 可对应 N 个 Element | 1:1 对应树中位置 | 仅 `RenderObjectWidget` 才有 |
| 主要职责 | 描述"想要什么" | 管理父子、状态、diff、依赖 | `performLayout` / `paint` / hitTest |
| 是否直接操作 | 开发者只写这个 | 框架内部 | 一般间接（自定义 RenderBox 例外） |
| 创建开销 | 极低 | 中 | 高 |
| 关键方法 | `createElement()`、`canUpdate()` | `update()`、`mount()`、`unmount()`、`rebuild()` | `markNeedsLayout()`、`markNeedsPaint()` |

### 4.3 Element 的两大分支

```
Element
 ├── ComponentElement        —— 不持有 RenderObject，只做组合
 │     ├── StatelessElement  —— 对应 StatelessWidget，build() 直接产出子树
 │     └── StatefulElement   —— 持有 State 实例，build() 委托给 State.build
 └── RenderObjectElement     —— 持有并管理 RenderObject
       ├── LeafRenderObjectElement     （无子节点，如 RenderParagraph）
       ├── SingleChildRenderObjectElement（一个 child，如 Padding）
       └── MultiChildRenderObjectElement（children，如 Row/Column/Stack）
```

- 组合型 Widget（`StatelessWidget`/`StatefulWidget`）本身**不产生 RenderObject**，它们只是把配置"翻译"为更底层的 `RenderObjectWidget`。
- 只有直接或间接继承 `RenderObjectWidget` 的 Widget 才接触渲染树。所以 `Container` 的性能开销，本质是它背后 `ConstrainedBox + DecoratedBox + Padding + Align` 一串 Element 的开销。

### 4.4 Key 的完整语义

`canUpdate(old, new)` 只在 **`runtimeType` 与 `key` 都相等**时返回 true。Key 决定了 Element 在 diff 时的身份。

| Key 类型 | 判定方式 | 典型场景 |
|---|---|---|
| 无 Key | 只按 `runtimeType` + 位置匹配 | 静态列表、无状态子树 |
| `ValueKey<T>` | `==` 比较值 | 列表项按业务 id 复用（最常见） |
| `ObjectKey` | 按对象**身份**（`identical`）比较 | 对象实例本身即身份，如 model 对象 |
| `UniqueKey` | 每次都不同（`==` 恒 false） | 强制重建，用于动画重置、甩掉旧状态 |
| `GlobalKey` | 全局唯一，跨树 | 跨 Widget 树访问 State/context（`GlobalKey.currentState`）、`RepaintBoundary` 截图；**代价高，勿滥用** |
| `LocalKey` | 抽象基类，仅同层级内唯一 | `ValueKey`/`ObjectKey`/`UniqueKey` 的父类 |

**Key 在列表中的经典问题**：`List<Widget>` 中删除首项时，若无 Key，框架按位置 diff，第 0 个 Element 复用给新的第 0 个 Widget，导致 State（如输入框内容、勾选态、动画进度）错位到错误的 item 上。加 `ValueKey(item.id)` 后，框架会做**同层级带 Key 的匹配**（`RenderObjectElement` 层用 keyed 匹配算法），正确地把 State 跟着数据走。

### 4.5 为什么 Widget 频繁重建不卡

1. **Widget 极轻量**：只是 final 字段的数据对象，创建 = 一次分配 + 若干赋值，没有 DOM 那样的重量级结构。
2. **Element 复用**：`canUpdate` 为真时只做 `element.update(newWidget)`，Element 与 RenderObject 都不重建。
3. **const 短路**：`const` 子树在编译期规范化，diff 时直接命中同一实例。
4. **脏集合最小化**：`setState` 只把自己对应的 Element 标脏，`buildScope` 只重建 dirty 集合（配合 `RepaintBoundary`/`RelayoutBoundary` 阻断向下扩散）。
5. **RenderObject 极少变动**：布局与绘制对象跨帧复用，只更新属性，不重新分配。

> 但是：如果每次 build 都在方法里创建大量非 const 的深层子树、或做复杂字符串/JSON 计算，**依然会卡**。这也是"降低 build 复杂度"优化项的原理（源文档《攻坚点》中"减少 build 中的逻辑处理，将逻辑尽量放在 initState"）。

---

## 五、State 生命周期与 StatefulWidget

### 5.1 生命周期全表

| 阶段 | 回调 | 调用时机 | 注意点 |
|---|---|---|---|
| 创建 | 构造函数 | 每次重建 Widget 时 | State 的构造不常用 |
| 挂载 | `initState()` | Element 首次插入树，**仅一次** | 不能调 `BuildContext.dependOnInheritedWidgetOfExactType` 之外的异步；不能在此 `setState` 之外的长耗时；订阅 Stream/Controller 在这里 |
| 依赖 | `didChangeDependencies()` | `initState` 之后立刻调用一次；此后**依赖的 InheritedWidget 变化时**再次调用 | 比 `initState` 更适合做依赖数据的初始化 |
| 构建 | `build()` | initState/didUpdateWidget/didChangeDependencies/setState 后，以及 deactivate 后重新插入时 | 必须是纯函数式的，不能有副作用/网络请求 |
| 热重载 | `reassemble()` | 仅 Debug 热重载触发，**Release 永不调用** | 调试断点用 |
| 更新 | `didUpdateWidget(oldWidget)` | 父级重建导致 Widget 配置变化，且 `canUpdate` 返回 true | 需要在这里对比 `oldWidget` 与 `widget` 手动迁移状态/重启动画 |
| 失活 | `deactivate()` | Element 从树中**临时**移除（如被 GlobalKey 移动、路由 pop 前） | 可能被重新插入，不要在此释放关键资源 |
| 销毁 | `dispose()` | Element 永久移除 | 取消 Stream 订阅、释放 Controller/AnimationController/FocusNode |

### 5.2 完整示例代码

```dart
class CounterPage extends StatefulWidget {
  const CounterPage({Key? key, required this.title}) : super(key: key);
  final String title;

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage>
    with SingleTickerProviderStateMixin {
  int _count = 0;
  late final TextEditingController _controller;
  late final AnimationController _anim;

  @override
  void initState() {
    super.initState();
    _controller = TextEditingController();
    _anim = AnimationController(vsync: this, duration: const Duration(milliseconds: 300));
    // 网络请求可以在这里发起（不要在 build 里发）
  }

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    // 依赖 Theme / Provider / MediaQuery 等 InheritedWidget 的初始化放这里
  }

  @override
  void didUpdateWidget(covariant CounterPage oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.title != widget.title) {
      // 外部配置变化时，把副作用同步过来
    }
  }

  @override
  void reassemble() {
    super.reassemble(); // 仅 Debug 热重载
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(widget.title)),
      body: Column(
        children: [
          TextField(controller: _controller),
          Text('$_count'),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => setState(() => _count++),
        child: const Icon(Icons.add),
      ),
    );
  }

  @override
  void dispose() {
    _anim.dispose();
    _controller.dispose();
    super.dispose(); // 约定：super.dispose() 放最后
  }
}
```

### 5.3 setState 的真实代价

`setState(VoidCallback fn)` 内部等价于：

```dart
void setState(VoidCallback fn) {
  final result = fn() as dynamic;
  assert(() { /* 校验返回值不为 Future */ return true; }());
  _element!.markNeedsBuild();   // 核心：把自己标脏，加入 BuildOwner 的 dirty 列表
}
```

- **不重建整棵树**，只把当前 Element 标脏；`buildScope` 时按脏集合自顶向下 rebuild，直到遇到能复用的子树节点（`canUpdate` 为 true 且 child Widget 是 `const` 或同一实例时会短路）。
- 若在页面顶层 `setState`，会重建整棵子树 —— 因此优化原则是**把 setState 下发到最小受影响的节点**（源文档《攻坚点》第一条）。
- `setState` 后当前帧必然 rebuild；若同一帧多次调用，只会调度一次。
- 页面已 `dispose` 后调用 `setState` 会抛 "setState() called after dispose()" —— 用 `if (mounted)` 保护。

---

## 六、Flutter 渲染管线：从 Vsync 到像素

### 6.1 完整管线时序图（纯文本）

```
  [Embedder / Engine]                     [UI Task Runner]                [Raster Task Runner]
         |                                       |                                 |
   Display 硬件产生 Vsync                         |                                 |
         |                                       |                                 |
         v                                       |                                 |
  Animator::BeginFrame  <--------scheduleFrame---|                                 |
         |  (Dart 侧调用 window.scheduleFrame()    |                                 |
         |   请求下一帧，Engine 向系统注册 Vsync 回调) |                                |
         |                                       |                                 |
         +-------------- onBeginFrame ---------->|                                 |
         |                               1. transientCallbacks                     |
         |                               (AnimationController tick)                |
         +-------------- onDrawFrame ----------->|                                 |
         |                                       |                                 |
         |                        2. BUILD                                         |
         |                          buildOwner.buildScope(root)                    |
         |                          遍历 _dirtyElements（按深度排序）                |
         |                          element.rebuild() -> widget.build()            |
         |                          -> Element.update / RenderObject 更新          |
         |                                       |                                 |
         |                        3. LAYOUT                                        |
         |                          PipelineOwner.flushLayout()                    |
         |                          RenderObject.performLayout()                   |
         |                          constraints 自顶向下，size 自底向上              |
         |                          （RelayoutBoundary 阻断向上标记）                |
         |                          flushCompositingBits() 标记合成层               |
         |                                       |                                 |
         |                        4. PAINT                                         |
         |                          PipelineOwner.flushPaint()                     |
         |                          RenderObject.paint(PaintingContext, offset)    |
         |                          -> 在 PictureLayer 上记录 DisplayList 指令       |
         |                          （RepaintBoundary 生成独立 PictureLayer）         |
         |                                       |                                 |
         |                        5. COMPOSITING                                   |
         |                          Layer 树构建完成（TransformLayer 为根）           |
         |                          containerLayer.buildScene(sceneBuilder)          |
         |                          -> ui.Scene                                    |
         |                                       |                                 |
         |                        6. RASTERIZE                                     |
         |                          window.render(scene) ---------------> Rasterizer|
         |                                                          DisplayList     |
         |                                                        -> Skia/Impeller  |
         |                                                        -> GPU 指令       |
         |                                                        -> Surface 提交   |
         |                                                                         |
         v                                                                         v
   SurfaceFlinger / CoreAnimation 合成上屏
```

### 6.2 各阶段要点

| 阶段 | 执行线程 | 核心 API | 常见耗时来源 |
|---|---|---|---|
| Build | UI | `buildScope` / `Element.rebuild` | build 里做重计算、深层非 const 子树、过多 `saveLayer` 配置 |
| Layout | UI | `flushLayout` / `performLayout` | 嵌套过深、intrinsic 尺寸计算（`IntrinsicHeight` 会二次遍历）、`LayoutBuilder` 滥用 |
| Paint | UI | `flushPaint` / `paint` | 复杂 `CustomPainter`、大量 `Shader`/`Blur`（`BackdropFilter`） |
| Compositing | UI | `buildScene` | Layer 数量爆炸 |
| Rasterize | Raster | `Rasterizer::Draw` | **Shader 首次编译**（Skia 的顽疾）、超大图片纹理上传、`saveLayer` 离屏缓冲 |

### 6.3 UI 线程 与 GPU(Raster) 线程的解耦

- 两个线程**并行流水**：UI 线程产出第 N+1 帧的 Layer 树时，Raster 线程可能还在光栅化第 N 帧。
- 因此**总帧耗时 ≈ max(UI 耗时, Raster 耗时)**，而不是相加。DevTools 的 Timeline 会分别显示 `UI` 与 `Raster` 两条轨道，超过 16.67ms（60Hz）或 8.33ms（120Hz）即掉帧。
- UI 线程卡 → Dart 侧问题；Raster 线程卡 → 图形侧问题（纹理、shader、离屏渲染）。二者**排查方向完全不同**。

### 6.4 RelayoutBoundary 与 RepaintBoundary

| 机制 | 作用 | 触发/判定 | 性能价值 |
|---|---|---|---|
| RelayoutBoundary | 阻断 `markNeedsLayout()` 向上冒泡，使重布局只影响子树 | RenderObject 满足：`constraints.isTight`、`sizedByParent`（如 `SizedBox`）、父不依赖自身尺寸（`parentUsesSize == false`）、自身是边界（如 `ListView` viewport） | 局部刷新时避免整棵树重排 |
| RepaintBoundary | 生成**独立的 PictureLayer**，使重绘只重画自己的层 | 显式 `RepaintBoundary` Widget；或框架自动插入（如 `ListView` item、`Route`） | ①隔离重绘区域 ②让 Engine 可以缓存该层（raster cache），滚动时直接平移复用 |

```dart
// 优化范式：把高频重绘（动画）与低频背景分离到不同层
RepaintBoundary(
  child: AnimatedBuilder(
    animation: _controller,
    builder: (_, child) => Transform.rotate(angle: _controller.value, child: child),
    child: const HeavyStaticWidget(),   // child 不参与重建，直接复用
  ),
)
```

### 6.5 常用渲染优化清单

1. **降低 setState 触发点**：把状态刷新下发到最小子树。
2. **const 化**：不变的子树全部 `const`。
3. **拆分 Widget**：把一个大 build 拆成小 Widget，让 diff 粒度变细。
4. **用 `AnimatedBuilder` 的 `child`**：静态子树不重建。
5. **列表一律 `ListView.builder` / `SliverList`**，禁止 `ListView(children: [...])`（后者会一次性构建全部 child，源文档《攻坚点》明确列为禁止项）。
6. **圆角图片不用 `ClipRRect`**（触发 `saveLayer`），改用 `ImageProvider` + `borderRadius` 或在解码阶段生成圆角图（源文档《攻坚点》）。
7. **减少 `saveLayer`**：`Opacity`(非 0/1)、`ShaderMask`、`ColorFilter`、`BackdropFilter` 都会开离屏缓冲，代价极高。
8. **避免 `IntrinsicWidth/Height`**：会做 O(n²) 的额外布局遍历。
9. **`RepaintBoundary` 包裹独立动画**。
10. **列表预加载与缓存**：`cacheExtent`、`AutomaticKeepAliveClientMixin`。

---

## 七、状态管理

### 7.1 为什么 setState 不够用

| 问题 | 说明 |
|---|---|
| 状态与 UI 耦合 | 状态写在 State 里，无法单测，无法脱离 Widget 树复用 |
| 跨页面/跨层级共享困难 | 只能靠层层回调或 GlobalKey，样板代码爆炸 |
| 重建范围不可控 | 顶层 setState 会重建整棵子树 |
| 无法做依赖追踪 | 无法"只刷新用到该字段的那一小块 UI" |
| 生命周期易错 | dispose 时忘记取消订阅 → 泄漏 |

### 7.2 主流方案对比

| 方案 | 核心机制 | 样板代码 | 可测试性 | 精确刷新 | 学习成本 | 适用场景 |
|---|---|---|---|---|---|---|
| `setState` | `markNeedsBuild` | 极少 | 差 | 无（整子树） | 极低 | 局部、临时 UI 状态 |
| `InheritedWidget` | Element 依赖注册 + `updateShouldNotify` → `didChangeDependencies` | 多 | 中 | 部分（依赖者全刷新） | 中 | 框架/主题/小范围数据下发 |
| `Provider` | 对 `InheritedWidget` 的封装（`InheritedProvider`）+ `ChangeNotifier` | 少 | 好 | 依赖 `context.watch` 粒度 | 低 | 中小型项目，官方推荐 |
| `Riverpod` | 全局 Provider 容器，不依赖 `BuildContext`，编译期安全 | 中 | 很好 | 很精确（`select`） | 中 | 中大型项目，需要摆脱 context |
| `BLoC` | `Stream` + `Sink` 事件驱动，纯 Dart 业务逻辑层 | **多** | 很好 | 依赖 `BlocBuilder` 粒度 | 高 | 强业务分层、复杂事件流（源文档评价"比较繁琐"） |
| `GetX` | `Rx` 响应式 + `GetStream` 订阅 + 依赖注入容器 | 极少 | 中 | 很精确（`Obx`） | 低 | 快速开发，但依赖注入全局 Map 有泄漏风险 |
| `Redux` | 单一 store + reducer 纯函数 | 很多 | 很好 | 需 `StoreConnector` | 高 | 需要时间旅行/强可预测性 |

### 7.3 InheritedWidget 的依赖注册原理

```dart
class ShareDataWidget extends InheritedWidget {
  const ShareDataWidget({Key? key, required this.data, required Widget child})
      : super(key: key, child: child);

  final int data;

  static ShareDataWidget? of(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<ShareDataWidget>();

  @override
  bool updateShouldNotify(ShareDataWidget old) => old.data != data;
}
```

关键链路：
1. 子 Widget 调用 `dependOnInheritedWidgetOfExactType<T>()` 时，Element 会把自己登记到该 `InheritedElement` 的 `_dependents` 集合，并把这个 InheritedWidget 记入 Element 的 `_inheritedDependencies`（`getElementForInheritedWidgetOfExactType` 只取值**不注册依赖**，这是两者的核心区别）。
2. InheritedWidget 更新时，`InheritedElement.update()` → `updated(oldWidget)` → `notifyClients(oldWidget)`。
3. `updateShouldNotify(old)` 返回 true 时，对每个 dependent Element 调 `didChangeDependencies()`，并把该 Element 标脏 → 下一帧 rebuild。
4. 因此：**只有在 build 中真正调用过 `of(context)` 的 Widget 才会刷新**，这就是"依赖追踪"的本质 —— 它不是魔法，是 Element 注册表。

### 7.4 Provider 原理速览

- `ChangeNotifierProvider` = `InheritedProvider<T>`（InheritedWidget 子类）+ 生命周期管理（自动 dispose）。
- `context.watch<T>()` → 注册依赖，变化即 rebuild；`context.read<T>()` → 不注册，只取一次；`context.select((T t) => t.field)` → 只在该字段变化时 rebuild（靠 `select` 内部对比）。
- `Consumer` / `Selector` 的作用是把刷新范围**下沉**到小子树，避免整页 rebuild。
- `MultiProvider` 只是语法糖，仍是一棵嵌套的 InheritedWidget 树。

### 7.5 GetX 的 Obx 刷新机制（源码级）

GetX 的特点是**零样板 + 自动收集依赖**，其原理是一次"监听代理转移"（源文档《Get源码解析》）：

```dart
// 1) 响应式变量：0.obs == RxInt(0)
extension IntExtension on int {
  RxInt get obs => RxInt(this);
}

// 2) 读 value 时把自己注册到当前"代理观察者"
T get value {
  RxInterface.proxy?.addListener(subject);  // ★ 读取即订阅
  return _value;
}

// 3) 写 value 时通知
set value(T val) {
  if (_value == val && !firstRebuild) return;  // 值未变化不通知
  _value = val;
  subject.add(_value);                          // ★ 通知
}

// 4) Obx 在 build 前把"自己"设为全局代理，build 结束后还原
class _ObxState extends State<ObxWidget> {
  final _observer = RxNotifier();
  late StreamSubscription subs;

  @override
  void initState() {
    super.initState();
    subs = _observer.listen(_updateTree, cancelOnError: false); // 注册刷新回调
  }

  void _updateTree(_) { if (mounted) setState(() {}); }

  @override
  Widget build(BuildContext context) =>
      RxInterface.notifyChildren(_observer, widget.build);   // ★ 转移代理
}

static T notifyChildren<T>(RxNotifier observer, ValueGetter<T> builder) {
  final prev = RxInterface.proxy;
  RxInterface.proxy = observer;   // 代理 = 当前 Obx 的 RxNotifier
  final result = builder();       // 执行 build，期间所有 .value 读取都订阅到这个 Obx
  RxInterface.proxy = prev;       // 还原
  return result;
}
```

**本质**：Obx 在 build 期间"竖起一面旗"，被读取的 Rx 变量自动挂到这面旗下；值变化时只通知这些 Obx。`RxNotifier` 内部是 `GetStream` + `LightSubscription` 列表，`_notifyData` 遍历回调。

**GetX 的坑**：
- 自定义实体/List 需要手动 `.obs` 或 `Rx<T>` 包装，否则无通知（源文档明确提到这一缺陷）。
- 依赖注入容器是**全局 `Map`**（`GetInstance()._singl`，key = `Type + tag`），`Get.put` 的单例默认不销毁；靠 `RouterReportManager` 把依赖绑定到 Route，`Route.dispose` 时 `reportRouteDispose` → `delete()` → `onClose()` → 从 `_singl` 移除。`GetxService` 除外（永不销毁）。若使用不当（如 `permanent: true` 滥用）会长期占内存。
- `SmartManagement.onlyBuilder` 会跳过 Route 绑定自动回收，需谨慎。

### 7.6 状态管理选型建议

- **新项目 / 中小团队**：`Riverpod`（编译期安全、不依赖 context）或 `Provider`（官方、简单）。
- **强分层 / 复杂事件流 / 需要可审计**：`BLoC`。
- **快速迭代 / 小团队 / 能接受魔法**：`GetX`，但需规范依赖注册与销毁。
- **无论选哪个**：业务逻辑应与 Widget 解耦为纯 Dart 类，这样才能单测 —— 这是选型的第一原则，比语法糖重要得多。

---

## 八、Platform Channel 与原生互通

### 8.1 三种 Channel 对比

| 维度 | `MethodChannel` | `EventChannel` | `BasicMessageChannel` |
|---|---|---|---|
| 语义 | 方法调用（请求-响应） | 事件流（单向持续推送） | 通用消息（可双向、可自定义 codec） |
| Dart API | `invokeMethod<T>()` 返回 `Future<T>` | `receiveBroadcastStream()` 返回 `Stream` | `send(T)` / `setMessageHandler` |
| 原生 API | `setMethodCallHandler { call, result -> }` | `setStreamHandler`（`onListen`/`onCancel`） | `setMessageHandler { message, reply -> }` |
| 返回次数 | 一次（`success`/`error`/`notImplemented`） | 多次（`success` 可反复调用） | 一次 reply，也可不 reply |
| 典型场景 | 获取电量、调用相机、打开原生页 | 传感器、网络状态、GPS 持续回调 | 自定义协议、高频轻量消息 |
| 底层 | 都是 `BinaryMessenger` + `MessageCodec` | 同 | 同 |

### 8.2 编解码器（Codec）

| Codec | 说明 |
|---|---|
| `StandardMessageCodec`（**默认**） | 支持 `null`、`bool`、`num`（int/double）、`String`、`Uint8List`、`Int32List`、`Int64List`、`Float64List`、`List`、`Map`。自定义对象必须手动转 Map/List |
| `StringCodec` | UTF-8 字符串 |
| `JSONMessageCodec` | JSON（UTF-8），走 `JsonCodec` |
| `BinaryCodec` | 直接传 `ByteData`，**零编解码开销**，性能最好 |
| `StandardMethodCodec` | 在 `StandardMessageCodec` 上加了 method/args 信封 |

编码产物是 `ByteData`（`WriteBuffer`），跨越 JNI 边界传给原生，原生侧用 `StandardMessageCodec` 解出 `Object`。**所有跨边界数据都要序列化 + 拷贝**，这是 Channel 的核心成本。

### 8.3 跨线程通信时序（纯文本）

```
 [Dart UI isolate / UI Task Runner]
   MethodChannel('samples.flutter.io/battery')
       .invokeMethod('getBatteryLevel')
             |
             | StandardMethodCodec.encodeMethodCall -> ByteData
             v
   BinaryMessenger.send(name, bytes)  ------> (异步 Future，不阻塞)
             |
             |  JNI: FlutterJNI.dispatchPlatformMessage(channel, bytes, pos, replyId)
             v
 [Platform Task Runner / Android Main Looper]
   DartMessenger 分发 -> BinaryMessageHandler
             |
             v
   MethodChannel.setMethodCallHandler { call, result ->
       // ⚠️ 这里跑在主线程！耗时操作必须切线程
       val level = getBatteryLevel()
       result.success(level)
   }
             |
             | result.success -> StandardMethodCodec.encodeSuccessEnvelope -> ByteData
             | JNI: FlutterJNI.invokePlatformMessageResponseCallback(replyId, bytes)
             v
 [Dart UI isolate 事件循环]
   解码 -> _DefaultBinaryMessenger 完成对应 Completer -> await 返回 / then 回调
             |
             v
   setState(() => _level = level)
```

**线程规则（必考）**：
- **Dart → Native**：handler 默认运行在**平台线程**（Android 主线程 / iOS 主线程）。耗时操作必须 `Handler(Looper.getMainLooper()).post` 到子线程，完成后再 `result.success()`（reply 可以跨线程发，因为最终会 post 回平台线程再下沉）。
- **Native → Dart**：消息被投递到 Dart isolate 的**事件队列**，回调在 **UI Task Runner** 上执行。
- 因此 Channel 是**全异步**的，不存在 Dart 直调原生同步返回；需要同步语义时要用 `BasicMessageChannel` + 阻塞等待（不推荐）或 FFI。

### 8.4 MethodChannel 完整代码（Dart + Kotlin）

```dart
// ---------- Dart 侧 ----------
import 'package:flutter/services.dart';

class BatteryPlugin {
  static const _channel = MethodChannel('samples.flutter.io/battery');

  static Future<int?> getBatteryLevel() async {
    try {
      final int? level = await _channel.invokeMethod<int>('getBatteryLevel');
      return level;
    } on PlatformException catch (e) {
      // 原生 result.error(...) 会抛 PlatformException
      debugPrint('Failed: ${e.code} ${e.message}');
      return null;
    } on MissingPluginException catch (e) {
      // 原生没注册该 channel / 该方法
      debugPrint('Not implemented: ${e.message}');
      return null;
    }
  }

  // 打开原生页面
  static Future<void> openNativePage(String route) =>
      _channel.invokeMethod('openNativePage', {'route': route});
}
```

```kotlin
// ---------- Android / Kotlin 侧 ----------
class MainActivity : FlutterActivity() {
    private val CHANNEL = "samples.flutter.io/battery"
    private val handler = Handler(Looper.getMainLooper())

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        GeneratedPluginRegistrant.registerWith(flutterEngine)

        MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL)
            .setMethodCallHandler { call, result ->
                when (call.method) {
                    "getBatteryLevel" -> {
                        val level = getBatteryLevel()
                        if (level != -1) result.success(level)
                        else result.error("UNAVAILABLE", "Battery level not available.", null)
                    }
                    "openNativePage" -> {
                        val route = call.argument<String>("route")
                        startActivity(Intent(this, NativeActivity::class.java)
                            .putExtra("route", route))
                        result.success(null)
                    }
                    else -> result.notImplemented()
                }
            }
    }

    private fun getBatteryLevel(): Int {
        return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
            val bm = getSystemService(BATTERY_SERVICE) as BatteryManager
            bm.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
        } else -1
    }
}
```

### 8.5 EventChannel（原生持续推送）

```dart
// Dart
static const _eventChannel = EventChannel('samples.flutter.io/charging');
Stream<String> get chargingStream =>
    _eventChannel.receiveBroadcastStream().map((e) => e as String);
```

```kotlin
// Kotlin
EventChannel(flutterEngine.dartExecutor.binaryMessenger, "samples.flutter.io/charging")
    .setStreamHandler(object : EventChannel.StreamHandler {
        private var receiver: BroadcastReceiver? = null
        override fun onListen(arguments: Any?, events: EventChannel.EventSink) {
            receiver = object : BroadcastReceiver() {
                override fun onReceive(context: Context, intent: Intent) {
                    events.success(intent.action)      // 可反复调用
                }
            }
            registerReceiver(receiver, IntentFilter(Intent.ACTION_BATTERY_CHANGED))
        }
        override fun onCancel(arguments: Any?) {
            unregisterReceiver(receiver)                // 必须释放，否则泄漏
            receiver = null
            events?.endOfStream()
        }
    })
```

> `onListen` 在 Dart 端首次订阅时触发，`onCancel` 在取消订阅时触发。这是做广播注册/反注册的唯一正确位置。

### 8.6 插件开发（标准 FlutterPlugin 写法）

```kotlin
class BatteryPlugin : FlutterPlugin, MethodCallHandler, ActivityAware {
    private lateinit var channel: MethodChannel
    private var activity: Activity? = null

    override fun onAttachedToEngine(binding: FlutterPlugin.FlutterPluginBinding) {
        channel = MethodChannel(binding.binaryMessenger, "samples.flutter.io/battery")
        channel.setMethodCallHandler(this)
        // 注册 PlatformView、读取 binding.applicationContext、binding.flutterAssets
    }

    override fun onMethodCall(call: MethodCall, result: Result) { /* ... */ }

    override fun onDetachedFromEngine(binding: FlutterPlugin.FlutterPluginBinding) {
        channel.setMethodCallHandler(null)   // 必须置空，避免泄漏
    }

    override fun onAttachedToActivity(binding: ActivityPluginBinding) { activity = binding.activity }
    override fun onDetachedFromActivityForConfigChanges() { activity = null }
    override fun onReattachedToActivityForConfigChanges(b: ActivityPluginBinding) { activity = b.activity }
    override fun onDetachedFromActivity() { activity = null }
}
```

插件结构：`lib/xxx.dart`（Dart API）+ `android/src/main/kotlin/...`（`FlutterPlugin`）+ `ios/Classes/...`（`FlutterPlugin` 协议）+ `pubspec.yaml` 的 `flutter.plugin.platforms`。用 `flutter create --template=plugin --platforms=android,ios -a kotlin xxx` 生成。

### 8.7 Pigeon：类型安全的 Channel

Channel 的两个硬伤：字符串 channel 名/方法名无编译期校验、手写编解码代码量大。Pigeon 通过**一份 Dart 接口定义**生成两端代码（消除手写 codec）：

```dart
// pigeons/messages.dart
@HostApi()
abstract class BatteryApi {
  int getBatteryLevel();
  void openNativePage(String route);
}

@FlutterApi()
abstract class NativeToFlutterApi {
  void onBatteryChanged(int level);
}
```

```bash
flutter pub run pigeon \
  --input pigeons/messages.dart \
  --dart_out lib/messages.g.dart \
  --kotlin_out android/src/main/kotlin/.../Messages.g.kt \
  --java_out ...
```

生成的代码内部仍是 `MethodChannel` + `StandardMessageCodec`，但方法签名、参数类型、错误回传都在编译期受检，跨端契约不会漂移。

### 8.8 dart:ffi：绕过 Channel 直调 C

```dart
import 'dart:ffi' as ffi;
import 'dart:io';

typedef _NativeAdd = ffi.Int32 Function(ffi.Int32, ffi.Int32);
typedef _DartAdd = int Function(int, int);

final lib = ffi.DynamicLibrary.open('libnative.so'); // Android; iOS 用 DynamicLibrary.process()
final int Function(int, int) nativeAdd =
    lib.lookup<ffi.NativeFunction<_NativeAdd>>('native_add').asFunction();

void main() => print(nativeAdd(1, 2));
```

- **适用场景**：大量数据传递（图像/音频 PCM）、已有 C/C++ 库复用（OpenCV、FFmpeg）、对延迟极敏感的高频调用。
- **优势**：无序列化、无跨线程消息、无拷贝（可直接传 `Pointer<Uint8>` 操作 native 内存）。
- **成本**：Dart FFI 调用仍是同步阻塞 UI Task Runner；需要自己管理内存（`malloc.allocate/free`）；`dart:ffi` 里不能直接操作 Dart 对象，需 `NativeCallable`/`NativePort` 做回调。
- 高频大数据：**优先级 FFI > BinaryCodec Channel > StandardMessageCodec Channel**。Channel 传 10MB 图片会做两次内存拷贝 + 编解码，UI 线程明显卡顿。

### 8.9 PlatformView（原生 View 嵌入 Flutter）

| 模式 | 原理 | 代价 |
|---|---|---|
| Virtual Display（旧 Android） | 原生 View 渲染到 `VirtualDisplay` 离屏 Surface，Flutter 取纹理合成 | 有明显延迟、触摸/无障碍/键盘问题多 |
| Hybrid Composition（Android，默认） | 原生 View 直接 `addView` 到 `FlutterView` 之上，由 Android 合成 | **会强制 Flutter 输出走纹理**，打断 Impeller/Skia 的直接合成路径，滚动/动画性能下降明显 |
| Texture Layer（iOS） | 类似 VirtualDisplay | 同上 |

> 结论：**PlatformView 是不得已的最后手段**（地图、WebView、广告 SDK）。能用 Flutter 自绘或纹理共享（`Texture` Widget + `SurfaceTexture`）就别用 PlatformView。

---

## 九、混合开发：Flutter 接入原生 App

### 9.1 接入形态

| 形态 | 说明 | 适用 |
|---|---|---|
| 纯 Flutter App | `FlutterActivity` 作为 Launcher Activity | 新业务/新 App |
| add-to-app（Module） | 原生 App 依赖 `flutter` module（aar），页面级嵌入 | 存量原生 App 渐进改造 |
| Flutter 作为页面 | `FlutterActivity` / `FlutterFragment` / `FlutterView` | 最常见 |
| Flutter 作为 View | `FlutterView` 嵌入原生布局（卡片、Banner） | 小面积嵌 Flutter |

### 9.2 FlutterEngine 与预热

一个 `FlutterEngine` = 一个 Dart isolate（UI）+ Raster 线程 + IO 线程 + 一套插件注册 + 一套注册表。创建成本约 **几十 ms + 数十 MB 内存**，这是 Flutter 页面"首帧慢/白屏"的根因。

```kotlin
object FlutterEngineManager {
    private const val ENGINE_ID = "my_engine_id"

    fun preload(context: Context) {
        // 用 idle handler 在消息队列空闲时预热，避免抢占启动资源
        Looper.myQueue().addIdleHandler {
            initFlutterEngine(context.applicationContext)
            false   // 返回 false 表示执行一次后移除
        }
    }

    fun initFlutterEngine(context: Context) {
        val engine = FlutterEngine(context).apply {
            dartExecutor.executeDartEntrypoint(
                DartExecutor.DartEntrypoint.createDefault()
            )
            // 提前跑主入口，让 Dart 侧完成初始化并渲染首帧
        }
        FlutterEngineCache.getInstance().put(ENGINE_ID, engine)
    }

    fun getEngine(context: Context): FlutterEngine =
        FlutterEngineCache.getInstance()[ENGINE_ID]
            ?: FlutterEngine(context).also {
                it.dartExecutor.executeDartEntrypoint(DartExecutor.DartEntrypoint.createDefault())
                FlutterEngineCache.getInstance().put(ENGINE_ID, it)
            }

    fun release() {
        FlutterEngineCache.getInstance()[ENGINE_ID]?.let { engine ->
            FlutterEngineCache.getInstance().remove(ENGINE_ID)
            engine.destroy()
        }
    }
}
```

使用缓存引擎启动页面：

```kotlin
startActivity(
    FlutterActivity
        .withCachedEngine(FlutterEngineManager.ENGINE_ID)
        .build(context)
)
```

或手动指定初始路由（单引擎下切页面靠 Dart 侧 Navigator，见 9.4）：

```kotlin
FlutterActivity.withNewEngine()
    .initialRoute("/detail")
    .build(context)
```

### 9.3 DartVM 预热（比引擎预热更轻）

- **一个进程只有一个 DartVM**；多个 FlutterEngine 共享同一个 DartVM（除非显式销毁时指定）。
- DartVM 的初始化可以脱离引擎启动流程单独做：

```java
// Android（旧版 API 示例，新版 API 名称略有不同，以 flutter_embedding 版本为准）
FlutterLoader.Settings settings = new FlutterLoader.Settings();
settings.setWarmUpDartVM(true);
FlutterLoader.getInstance().startInitialization(appContext, settings);

Handler mainHandler = new Handler(Looper.getMainLooper());
FlutterLoader.getInstance().ensureInitializationCompleteAsync(
    appContext, new String[]{}, mainHandler,
    () -> Log.i(TAG, "Flutter ensureInitializationCompleteAsync done"));
```

- **权衡（空间换时间）**：内存成本 引擎预加载 > DartVM 预热；性能提升 引擎预加载 > DartVM 预热。内存紧张时只做 DartVM 预热（源文档《攻坚点》结论）。

### 9.4 单引擎 vs 多引擎

| 维度 | 单引擎（共享一个 FlutterEngine） | 多引擎（每个页面一个 Engine） |
|---|---|---|
| 内存 | 优（约 1 份 isolate 开销） | 差（N 倍 isolate + 渲染资源） |
| 页面打开速度 | 快（已预热） | 慢（需新建或复用缓存） |
| Dart 侧页面栈 | **共享同一个 Navigator**，靠 Native 容器驱动切换 | 各自独立 Navigator，互不干扰 |
| 状态隔离 | 差（全局变量/单例跨页面残留） | 好 |
| 原生↔Flutter 页面交错 | 需要混合栈框架（FlutterBoost 等） | 天然支持（每个 FlutterActivity 自带引擎） |
| FlutterEngineGroup | 折中方案：共享 DartVM、共享字体/资源，spawn 更快、内存增量更小 | 推荐用于需要多引擎隔离的场景 |

> 业界主流：大厂（闲鱼、字节、美团）普遍采用**单引擎 + 混合栈容器**方案（FlutterBoost 思路），因为内存可控且页面秒开。

### 9.5 混合栈：原生栈与 Flutter 栈同步

问题本质：原生有 Activity/Fragment 栈，Flutter 内部有 Navigator 路由栈，两者是**两套独立的栈**。若不管控，会出现：
- 原生 A → Flutter B → 原生 C：Flutter 的 Navigator 仍在 B，返回时路由错乱。
- 多个 FlutterActivity 各自持有不同 Navigator，Dart 页面栈被割裂。
- 生命周期（onPause/onResume/onDestroy）与 Dart 侧 `WidgetsBindingObserver` 不同步。

```
┌─────────────── Native 栈（Activity / Fragment）───────────────┐
│  #1  HomeActivity       (Native)                             │
│  #2  FlutterContainerActivity  ─┐                            │
│  #3  NativeOrderActivity  (Native)                           │
│  #4  FlutterContainerActivity  ─┤ 复用同一个 FlutterEngine     │
└─────────────────────────────────┼────────────────────────────┘
                                  │
        ┌─────────────────────────▼─────────────────────────┐
        │  单一 FlutterEngine 内的 Navigator 栈              │
        │  /home  ->  /detail  ->  /comment                 │
        │  (由 Native 容器通过 MethodChannel 驱动 push/pop)  │
        └───────────────────────────────────────────────────┘

FlutterBoost 核心思路：
  1. Native 每打开一个 Flutter 页面 = 一个 Native 容器（Activity/Fragment）
     持有同一个 FlutterEngine 的 FlutterView（attach/detach 复用）
  2. 容器 onResume/onPause 通过 Channel 同步给 Dart 侧的 ContainerManager
  3. Dart 侧维护 containerId -> Navigator 的映射，push/pop 由 Dart 侧 BoostNavigator 驱动
  4. 原生返回键 -> 容器 pop -> 通知 Dart Navigator pop -> 双栈保持一致
  5. FlutterEngine 与 Activity 解耦（Engine 有独立生命周期，Activity 销毁只是 detach）
```

关键实现点：
- `FlutterView` 与 `FlutterEngine` 的 **attach/detach**（`attachToFlutterEngine()` / `detachFromFlutterEngine()`），避免 Activity 销毁时连带销毁引擎。
- 生命周期同步：通过 `ActivityLifecycleCallbacks` + `Application.ActivityLifecycleCallbacks` 把 `onResume/onPause/onStop/onDestroy` 转成 Dart 侧的 `AppLifecycleState`。
- 返回键：容器拦截 `onBackPressed` → 先让 Dart Navigator `maybePop`，不能 pop 再走原生 finish。

### 9.6 白屏与首帧优化

| 问题 | 原因 | 解法 |
|---|---|---|
| 打开 Flutter 页面白屏 | Engine 冷启动 + Dart 首帧 + 首屏数据加载串行 | ①引擎预热 ②DartVM 预热 ③预置首屏数据（原生通过 Channel 提前下发） |
| 黑屏/闪一下 | Surface 未就绪时背景透明 | AndroidManifest 给 FlutterActivity 设置 `windowBackground`/自定义 launch theme |
| 首帧慢 | 首帧需加载字体、图片、shader | 字体 subset、图片预解码、SkSL 预热 |
| 内存上涨 | 多引擎 + 引擎未释放 | 单引擎 + `FlutterEngineCache` + 明确 `destroy()` 时机 |
| 插件重复注册 | 每次 newEngine 都注册一遍 | 复用 cached engine；插件注册放 `onAttachedToEngine` |
| 路由不同步 | 双栈割裂 | 混合栈容器方案 |

---

## 十、性能与包体积

### 10.1 Release 包体积构成

| 组成 | 说明 | 大致量级 |
|---|---|---|
| `libflutter.so` | Engine（C++），按 ABI 各一份 | 单 ABI 约 5~8 MB（未压缩） |
| `libapp.so` | Dart AOT 产物（业务代码 + Framework） | 与业务量正相关，通常数 MB |
| `assets/flutter_assets` | `kernel_blob.bin`(Debug 才有)、AssetManifest、字体、图片、shader 快照 | 取决于资源 |
| `classes.dex`(Android 壳) | Embedder Java 代码 + 插件 Java/Kotlin | 小 |
| 资源与三方 SDK | 原生侧已有部分 | 取决于接入 |

**体积优化手段**：

1. **ABI 拆分**（收益最大）：
```bash
flutter build apk --split-per-abi
# 产出 app-armeabi-v7a-release.apk / app-arm64-v8a-release.apk / app-x86_64-release.apk
```
> 国内也可只保留 `armeabi-v7a` 或 `arm64-v8a`：`flutter build apk --target-platform android-arm64`。
2. `--obfuscate --split-debug-info=./symbols`：混淆 Dart 符号（同时减小体积），符号表单独保存用于 `flutter symbolize` 还原堆栈。
3. 资源压缩：图片转 WebP、字体 subset（`fonttools` 裁剪字形）、删除未使用资源（`flutter pub deps` + 人工梳理）。
4. 依赖治理：避免引入功能重叠的大包；`dependency_overrides` 统一版本。
5. **延迟加载**：
   - Android 侧 `deferred components`：把 Dart 代码 + 资源打包成 Android Dynamic Feature Module，运行时按需下载（`flutter build appbundle --deferred-components`）。
   - Dart 侧配合 `deferred as` 关键字实现懒加载库：`import 'package:x/y.dart' deferred as y; await y.loadLibrary();`
6. 去除 Debug 相关：`flutter build apk --release` 自动去掉 `kernel_blob.bin` 与 Observatory。

### 10.2 Shader 编译卡顿（jank）与 Impeller

**Skia 的顽疾**：Skia 是**运行期按需编译 shader** 的。某个动画/渐变/阴影首次出现时，需要现编译 GLSL → 驱动编译，可能耗时几十~上百 ms，出现明显卡顿（业界称 "shader compilation jank"）。

**解法一：SkSL 预热**
```bash
# 1) 真机跑一遍关键路径，抓取 shader 并导出
flutter run --profile --cache-sksl --purge-persistent-cache
# 手动操作 App，走完所有会触发 shader 的页面/动画，然后在命令行按 M 导出 flutter_01.sksl.json

# 2) 把 SkSL 打进 Release 包
flutter build apk --bundle-sksl-path flutter_01.sksl.json
```
这样 shader 在**应用启动时**统一预编译，而非首次使用时。

**解法二：Impeller**
- Impeller 是 Flutter 自研的新渲染后端，核心价值：**预编译一组固定 shader**（Impeller 使用提前生成的 shader 集合，运行期不再动态编译），从根本上消除 shader jank。
- 架构：`Aiks`（类 Skia 的绘制 API）→ `Entity`（渲染实体）→ `Renderer`（Metal / Vulkan / OpenGL ES 后端）。
- 与 Skia 最大的区别：不再依赖 Skia 的 SkCanvas/SkPicture 体系，绘制指令被编译为 `DisplayList` 后由 Impeller 的 Entity Pass 处理。
- 启用方式：`flutter run --enable-impeller`；iOS 在较新的 Flutter 版本中已默认启用，Android 也在后续版本逐步默认开启 `[补充]`。
- 注意：Impeller 与 Skia 在部分边缘绘制效果（某些 `saveLayer`、复杂 `Blur`）上仍有差异，迁移需回归 UI。

### 10.3 帧率监控与工具链

| 工具 | 用途 |
|---|---|
| DevTools — Performance（Timeline） | 逐帧看 UI / Raster 两条轨道耗时，定位 jank 帧；`--profile` 模式下数据才可信 |
| DevTools — CPU Profiler | 采样 Dart 方法耗时，找热点函数 |
| DevTools — Memory | Dart 堆快照、对象分配追踪、GC 观察、泄漏排查 |
| DevTools — Widget Inspector | 查看 Widget/Element/RenderObject 树；**Track Widget Rebuilds** 找出多余重建（源文档《Flutter性能优化工具》第一条） |
| `debugDumpApp()` / `debugDumpRenderTree()` | 命令行 dump 树结构 |
| `debugProfileBuildsEnabled = true` | Timeline 中显示每个 Widget 的 build 耗时 |
| `debugRepaintRainbowEnabled = true` | 重绘区域彩色闪烁，直观看出 RepaintBoundary 是否合理 |
| `SchedulerBinding.addTimingsCallback` | 线上帧耗时采集（自研 APM） |
| `--trace-skia` | 追踪 Skia 层调用 |
| Observatory / `dart:developer` | 断点、`Timeline.startSync/endSync`、`debugger()` |

**线上帧率采集示例**：

```dart
void startFrameMonitor() {
  SchedulerBinding.instance.addTimingsCallback((List<FrameTiming> timings) {
    for (final t in timings) {
      final build = t.buildDuration.inMicroseconds;
      final raster = t.rasterDuration.inMicroseconds;
      final total = t.totalSpan.inMicroseconds;
      // 16.67ms(60Hz) / 8.33ms(120Hz) 为预算
      if (total > 16670) {
        reportJank(build, raster, total);
      }
    }
  });
}
```

### 10.4 内存优化要点

- **引擎销毁**：页面彻底退出时 `FlutterEngineCache.remove(id)` + `engine.destroy()`；`FlutterView.detachFromFlutterEngine()`（源文档《攻坚点》）。
- **Dart 侧**：`dispose` 中释放 `AnimationController`/`TextEditingController`/`StreamSubscription`/`ImageStream`；`AutomaticKeepAliveClientMixin` 谨慎使用（会让列表项常驻）。
- **图片**：`cacheWidth/cacheHeight` 按显示尺寸解码，避免原图直出；`ResizeImage`；列表 `RepaintBoundary` + 缓存。
- **GetX/Provider 单例**：确认随路由销毁。

---

## 十一、Hybrid / WebView 与 JSBridge（DSBridge 原理）

Flutter 之外，存量 App 中占比最高的仍是 **WebView 混合**。理解 JSBridge 是理解所有"脚本 ↔ 原生"通信的基础。

### 11.1 WebView 双向通信的四种通路

| 通路 | 方向 | 原理 | 局限 |
|---|---|---|---|
| `addJavascriptInterface` | JS → Native | WebView 把 Java 对象注入 JS 上下文 | Android 4.2 前存在任意代码执行漏洞；序列化类型受限 |
| `evaluateJavascript` / `loadUrl("javascript:...")` | Native → JS | 直接执行 JS 字符串 | 异步获取返回值（4.4+ 用 `ValueCallback`）；`loadUrl` 会触发页面跳转副作用 |
| `shouldOverrideUrlLoading` 拦截 | JS → Native | 约定 scheme（如 `jsbridge://method?params=xx`），原生拦截解析 | 有 URL 长度限制，连续调用会丢消息 |
| `prompt` / `confirm` 拦截 | JS → Native | 拦截 `onJsPrompt` | 同步阻塞，已较少使用 |

### 11.2 DSBridge 的原理（源文档《DsBridge原理分析》）

DSBridge 的本质：**只向 WebView 注入一个对象，靠"命名空间 + 反射"做内部分发**。

```
JS 侧：dsBridge.call("namespace.testAsyn", {data: ...}, cb)
           |
           v  封装成 { _dscbstub: "回调id", data: ... } 的 JSON 字符串
           |
           v  调用 window._dsbridge.call(methodName, argStr)
           |
   [WebView addJavascriptInterface(this.innerJavascriptInterface, "_dsbridge")]
           |
           v
Native: DWebView 内部对象 InnerJavascriptInterface.call(String methodName, String argStr)
           |
           |  1. parseNamespace -> [namespace, method]
           |  2. javaScriptNamespaceInterfaces.get(namespace) -> 业务对象
           |  3. JSONObject 解析参数；取出 _dscbstub 作为回调句柄
           |  4. 反射：先试 getMethod(name, Object.class, CompletionHandler.class)
           |      命中 -> 异步 API；失败 -> getMethod(name, Object.class) 同步 API
           |  5. 校验 @JavascriptInterface 注解（安全要求）
           |  6. method.invoke(obj, arg, CompletionHandler)
           |
           v  业务回调 handler.complete(ret)
           |
           v  DWebView.evaluateJavascript("window.dscb['stub'](ret)") 回到 JS
```

```java
// 注册：按命名空间管理，而不是注入 N 个对象
dWebView.addJavascriptObject(new JsApi(), "namespace");

public class JsApi {
    @JavascriptInterface
    public String testSyn(Object msg) { return msg + "［syn call］"; }

    @JavascriptInterface
    public void testAsyn(Object msg, CompletionHandler<String> handler) {
        handler.complete(msg + " [asyn call]");
    }
}
```

**设计价值**：
1. 只注入一个对象 → 攻击面小、WebView 兼容问题少。
2. 命名空间统一管理 → 多业务模块 API 不冲突。
3. 同步/异步统一签名（靠反射探测参数列表自动区分）→ JS 侧一套 `call` 走天下。
4. 跨端一致（Android/iOS/前端同协议）。

**自建 JSBridge 的要点**：消息队列化（避免连续调用丢失）、回调 id 管理、参数 JSON 化、统一超时与错误处理、鉴权（防止第三方页面调用敏感 API）。

### 11.3 WebView 性能关键点

- WebView 内核初始化耗时大 → **全局 WebView 池 / 预创建**，或用 `WebView` 复用容器。
- 首屏白屏 → 预加载模板、离线包（HTML/CSS/JS 内置 + 增量更新）。
- 内存泄漏 → WebView 必须 `onDestroy` 时 `removeAllViews` + `destroy()`，且不能持有 Activity 引用。
- 多进程 WebView → 独立进程隔离崩溃与内存。

---

## 十二、跨平台方案横向对比

### 12.1 主方案全维度对比

| 维度 | Flutter | React Native（新架构） | Weex | 小程序容器 | KMM/KMP | 原生 |
|---|---|---|---|---|---|---|
| UI 渲染 | **自绘**（Skia/Impeller → GPU） | 映射原生 View（Fabric → C++ Shadow Tree） | 映射原生 View | WebView 渲染 | 无（各自原生 UI） | 原生 |
| 跨端一致性 | 极高（像素级） | 中（依赖原生控件差异） | 中 | 高（Web 技术栈） | — | 低（需两套） |
| 性能 | 接近原生（自绘，无桥） | 较好（JSI 后大幅改善） | 较好 | 一般（WebView 瓶颈） | 原生 | 最好 |
| 动态化 | iOS 不可热更（AOT）；Android 可产物替换 | 可（JS Bundle 下发，iOS 需合规） | 可 | 极强 | 不可 | 不可 |
| 语言 | Dart | JS/TS | JS | JS/TS | Kotlin | Kotlin/Java + Swift |
| 通信机制 | Platform Channel / FFI | JSI（新）/ Bridge（旧） | Bridge | JSBridge / Native 渲染桥 | 直接函数调用 | — |
| 包体积增量 | 较大（+5~15MB） | 小（+几 MB） | 小 | 中（容器 SDK） | 极小（仅共享模块） | — |
| 原生能力 | 需插件（生态较全但需补齐） | 原生模块丰富 | 一般 | 受容器约束 | 完全原生 | 完全 |
| 学习成本 | 中（需学 Dart + Widget 思维） | 低（前端友好） | 低 | 低 | 低（对 Kotlin 团队） | — |
| 团队适配 | 客户端团队友好 | 前端团队友好 | 前端友好 | 前端友好 | 客户端团队友好 | 客户端团队 |
| 成熟度/维护 | Google 主推，活跃 | Meta 主推，活跃 | **已停止维护**（Apache Attic） | 国内大厂自维护 | JetBrains 主推，增长快 | — |
| 典型场景 | 高性能 UI、跨端一致性要求高的新业务 | 已有前端栈、需动态化 | 历史项目遗留 | 强运营、高频迭代、多渠道投放 | 存量原生 App 逻辑复用 | 性能/系统能力极致场景 |

### 12.2 React Native 新旧架构对比

| 维度 | 旧架构 | 新架构（0.68+ 逐步默认） |
|---|---|---|
| JS↔Native 通信 | **Bridge**：JSON 序列化 + 批量异步（每 5ms 或事件触发） | **JSI**：C++ 层直接持有 `jsi::Object`，同步调用，无序列化 |
| 原生模块 | 启动时全量注册（启动慢） | **TurboModules**：按需懒加载，类型由 Codegen 生成 |
| 渲染 | `UIManager` + Shadow Tree 在 JS 线程（Yoga 布局） | **Fabric**：Shadow Tree 移到 C++，可同步测量/渲染，支持 React 并发特性 |
| 启动性能 | 全量注册 + Bridge 初始化 | 显著改善 |
| 列表性能 | `FlatList` 白屏/掉帧常见 | Fabric 下改善明显 |
| 类型安全 | 手写 | **Codegen**：由 TS/Flow 类型定义生成原生接口 |

> 面试要点：RN 新旧架构的核心区别就是 **Bridge（异步 JSON）→ JSI（同步 C++ 直调）**，以及 **渲染树从 JS 线程搬到 C++（Fabric）**。这与 Flutter 的"UI 线程直接构建 Layer 树、无桥"形成对比——Flutter 从来就没有这层桥，这是它性能优势的结构性来源。

### 12.3 小程序容器的双线程模型

```
┌─────────────── 逻辑层（AppService）───────────────┐
│ JSCore / V8，无 DOM/BOM API                       │
│ 执行业务 JS、处理数据、调 setData                  │
└────────────────────┬──────────────────────────────┘
                     │ setData(JSON) 序列化 + 跨线程通信
                     │ (Native 层做 diff -> 生成指令)
┌────────────────────▼──────────────────────────────┐
│ 渲染层（WebView / 多个页面各自一个 WebView）        │
│ 接收指令 -> 更新虚拟 DOM -> 渲染                    │
└───────────────────────────────────────────────────┘
        ▲
        │  JSBridge（事件、API 调用：相机、定位、支付）
        ▼
   Native 宿主（小程序容器：运行时、沙箱、包管理、鉴权、离线缓存）
```

- **为什么逻辑层不用 WebView**：JSCore 无 DOM，天然隔离；且可以控制 JS 上下文，做安全沙箱与多页面并行。
- **性能瓶颈在 setData**：数据要序列化 + 跨线程 + WebView 侧 diff。优化原则：**setData 传最小数据集**（只传变化字段，不传整个大对象）、避免高频 setData、用 `WXS` 做视图层响应。
- **小程序容器**（mPaaS / FinClip / 自家 SDK）本质是在 App 内实现这套双线程 + 沙箱 + 包管理，成本较高，一般只有超大体量 App 才自建。

### 12.4 KMM / KMP 的定位

| 要点 | 说明 |
|---|---|
| 共享范围 | **只共享非 UI 逻辑**：网络、数据库（SQLDelight）、序列化、业务规则、算法、埋点 |
| 机制 | Kotlin 编译到：Android → JVM bytecode；iOS → Kotlin/Native（LLVM）；Web → JS/Wasm |
| 平台差异 | `expect` / `actual` 声明 —— 编译期保证两端都实现 |
| 并发 | `kotlinx.coroutines` 多平台；Kotlin 2.x 用 `@OptIn(ExperimentalForeignApi)` + 新的 memory model（无 StrictMode 线程隔离） |
| UI 复用 | 可选 **Compose Multiplatform**（JetBrains），但 iOS 侧成熟度与原生互操作仍弱于 Flutter |
| 适用 | **已有成熟原生团队的渐进迁移**：把双端重复的业务逻辑抽到 shared module，UI 保持各自原生 |
| 不适用 | 需要从零快速搭一套跨端 UI、或团队没有 Kotlin 基础 |

### 12.5 一句话选型结论

- **新业务、重 UI、追求一致性与性能**：Flutter。
- **存量原生 App、只想消除双端重复逻辑**：KMM/KMP。
- **运营驱动、需要不发版上线**：Hybrid / 小程序。
- **前端团队主导、需要动态化且能接受原生控件差异**：React Native（新架构）。
- **Weex**：不再建议在新项目使用。

---

## 十三、常见坑与排查手段

### 13.1 坑位清单

| 现象 | 根因 | 解法 |
|---|---|---|
| 列表项状态错位 | 无 Key，按位置 diff | `ValueKey(item.id)` |
| `setState() called after dispose()` | 异步回调在页面销毁后触发 | `if (mounted)` 保护；或用 `CancelableOperation` |
| 页面卡在 30fps | UI 线程 build 过重，或 Raster 侧 shader/texture | 先看 Timeline 的 UI 还是 Raster 超预算 |
| 动画首次卡顿 | Skia 运行期 shader 编译 | SkSL 预热 / Impeller |
| Release 崩溃堆栈全是 `dart` 偏移 | 未保存符号表 | `--obfuscate --split-debug-info` + `flutter symbolize` |
| 混合页面白屏 | 引擎冷启动 | 预热引擎 + DartVM |
| 原生↔Flutter 页面栈错乱 | 双栈不同步 | 混合栈容器 |
| 大量数据传输卡顿 | Channel 序列化 + 拷贝 | FFI / `BinaryCodec` / 共享纹理 |
| 内存只涨不降 | 引擎未 destroy、GetX 单例、Stream 未取消 | 逐项排查，用 DevTools Memory 快照对比 |
| `PlatformException` | 原生 `result.error` 或未实现方法 | Dart 侧 try/catch `PlatformException` / `MissingPluginException` |
| PlatformView 滚动掉帧 | Hybrid Composition 打断合成路径 | 减少 PlatformView；或改用纹理方案 |
| iOS 无法热更新 | AOT 机器码，且 App Store 审核规则 | 用业务配置化 / 服务端下发 UI DSL / 小程序容器补位 |
| 图片内存暴涨 | 未做尺寸限制，原图解码 | `cacheWidth`/`cacheHeight`、`ResizeImage` |
| 圆角/裁剪卡顿 | `ClipRRect` + `saveLayer` | `ImageProvider` 层处理圆角 |

### 13.2 排查方法论

1. **先定性**：是 UI 线程慢、Raster 线程慢、还是 GPU/IO 慢？→ DevTools Timeline 两条轨道。
2. **再定位到 Widget**：`debugProfileBuildsEnabled` + `Track Widget Rebuilds` 找多余重建；`debugRepaintRainbowEnabled` 看重绘范围。
3. **后定位到函数**：CPU Profiler 采样，看 `self time` 最高的 Dart 方法。
4. **内存**：Memory 页做两次快照对比，看 Retained Size 增量的类；结合 `Observatory` 的 Allocation Profile。
5. **线上**：`addTimingsCallback` 采帧耗时；`FlutterError.onError` + `PlatformDispatcher.instance.onError` 收 Dart 异常；`runZonedGuarded` 兜异步异常。

```dart
void main() {
  FlutterError.onError = (details) {
    // 框架捕获的异常（含 build/layout/paint 期间）
    reportToApm(details.exceptionAsString(), details.stack);
  };
  PlatformDispatcher.instance.onError = (error, stack) {
    reportToApm(error.toString(), stack);
    return true; // 返回 true 表示已处理
  };
  runZonedGuarded(() => runApp(const MyApp()), (error, stack) {
    reportToApm(error.toString(), stack);   // try-catch 抓不到的异步异常
  });
}
```

---

## 面试宝典

### Q1：Flutter 的三层架构是什么？各自职责与语言？

自下而上三层：
1. **Embedder**（平台适配层）：Java/Kotlin/ObjC/Swift 编写。负责提供 Surface、线程（Platform Task Runner = Android 主线程）、输入事件转换（`MotionEvent` → `PointerDataPacket`）、生命周期、插件注册、Asset 读取。Android 侧关键类 `FlutterActivity`/`FlutterFragment`/`FlutterView`/`FlutterEngine`/`FlutterJNI`。不可跨端复用。
2. **Engine**（C/C++，`libflutter.so`）：Dart Runtime（JIT/AOT + GC + Isolate）、Shell（四个 Task Runner 调度）、Animator（Vsync 驱动）、Rasterizer（Layer 树 → 光栅化）、Skia/Impeller 图形后端、SkParagraph 文字排版。100% 跨端复用。
3. **Framework**（Dart）：从下往上 `Foundation` → `Animation`/`Painting`/`Gestures` → `Rendering`（RenderObject/PipelineOwner/Layer）→ `Widgets`（基础组件）→ `Material`/`Cupertino`。开发者代码全部在这一层，100% 复用。
层间通过 `dart:ui` 的 native 绑定下沉。

### Q2：Widget、Element、RenderObject 三者的关系与区别？

- **Widget** 是不可变的配置数据（`@immutable`，字段 final），描述"想要什么 UI"。创建极廉价，每次 rebuild 都会重新创建。
- **Element** 是 Widget 在树中特定位置的实例，可变，持有 Widget 引用、`BuildContext` 就是 Element 本身。负责父子关系、生命周期、依赖注册、dirty 调度、`canUpdate` 判定。跨帧存活。
- **RenderObject** 是真正的布局与绘制对象，执行 `performLayout`/`paint`/`hitTest`。创建销毁最昂贵，框架尽最大努力复用。
- 关系：Widget inflate 成 Element；`RenderObjectElement` 创建/更新 RenderObject；`ComponentElement`（Stateless/Stateful）不持有 RenderObject，仅做组合。
- 一个 Widget 可对应多个 Element（同一配置用在树的不同位置）。

### Q3：Widget 频繁重建为什么不卡？

四层原因：① Widget 只是轻量数据对象，分配成本极低；② `canUpdate`（runtimeType + key 相等）成立时只做 `element.update(newWidget)`，Element 与 RenderObject 都不重建；③ `const` 子树编译期规范化，diff 直接短路；④ `setState` 只把当前 Element 标脏，`buildScope` 只遍历 dirty 集合，配合 `RelayoutBoundary`/`RepaintBoundary` 阻断扩散。
但前提是 build 方法本身不能做重计算，也不能构建过深的非 const 子树。

### Q4：Key 有什么用？几种 Key 的区别？

Key 决定 Element 在 diff 中的身份：`canUpdate = runtimeType相等 && key相等`。
- `ValueKey<T>`：按值 `==` 比较，列表按业务 id 复用最常用。
- `ObjectKey`：按对象身份 `identical` 比较。
- `UniqueKey`：永不相等，强制重建（重置 State、重新播放动画）。
- `GlobalKey`：全局唯一，可跨树访问 `currentState`/`currentContext`，用于 `RepaintBoundary` 截图、跨 Widget 树操作；代价高，勿滥用。
- `LocalKey`：抽象基类，ValueKey/ObjectKey/UniqueKey 的父类，仅在同层级内唯一。
经典问题：列表删除首项时无 Key 会导致 State 错位（输入框内容、勾选态跑到错误的 item 上）。

### Q5：StatefulWidget 的生命周期？各回调时机？

构造 → `initState`（仅一次，订阅 Stream/Controller 在这里）→ `didChangeDependencies`（initState 后立即一次，之后依赖的 InheritedWidget 变化时再调用）→ `build`（initState/didUpdateWidget/didChangeDependencies/setState 后，以及 deactivate 后重新插入时）→ `reassemble`（仅 Debug 热重载，Release 永不）→ `didUpdateWidget`（父级重建且 `canUpdate` 为 true）→ `deactivate`（临时移除，可能被重新插入）→ `dispose`（永久移除，释放资源，`super.dispose()` 放最后）。
注意：`dispose` 后调用 `setState` 会抛异常，需 `if (mounted)` 保护。

### Q6：Flutter 一帧的完整渲染管线？

1. Dart 侧 `setState`/动画触发 `window.scheduleFrame()`，Engine 向系统注册 Vsync 回调。
2. Vsync → `Animator::BeginFrame` → Dart `onBeginFrame`（执行 transient callbacks，如 `AnimationController` tick）→ `onDrawFrame`。
3. **Build**：`buildOwner.buildScope()` 遍历 dirty Elements，`element.rebuild()` → `widget.build()` → 更新 Element/RenderObject。
4. **Layout**：`PipelineOwner.flushLayout()`，constraints 自顶向下、size 自底向上；随后 `flushCompositingBits()`。
5. **Paint**：`flushPaint()`，`RenderObject.paint()` 把绘制指令记录到 `PictureLayer`（DisplayList）。
6. **Compositing**：构建 Layer 树，`buildScene()` 生成 `ui.Scene`。
7. **Rasterize**：`window.render(scene)` 把 Scene 交给 Raster 线程，由 Skia/Impeller 生成 GPU 指令并提交到 Surface，最终由 SurfaceFlinger/CoreAnimation 合成上屏。
UI 线程与 Raster 线程**流水并行**，总帧耗时 ≈ max(两者)。

### Q7：RelayoutBoundary 和 RepaintBoundary 分别解决什么问题？

- **RelayoutBoundary**：阻断 `markNeedsLayout()` 向上冒泡。当 RenderObject 满足 `constraints.isTight`、`sizedByParent`、父不依赖自身尺寸（`parentUsesSize == false`）等条件时成为边界，重布局只影响子树。价值：局部刷新不引发整树重排。
- **RepaintBoundary**：为子树生成**独立的 `PictureLayer`**，使重绘被隔离在这一层内；同时让 Engine 可以把该层加入 **raster cache**，滚动/动画时直接复用缓存纹理。价值：把高频重绘的动画与静态背景分层。
两者是"减少工作量"和"隔离工作量"的两种手段，是 Flutter 性能优化的核心杠杆。

### Q8：Dart 是单线程吗？如何做并发？Isolate 和 Future 区别？

Dart 是**单线程事件循环模型**，但**可以用 Isolate 做并发**。
- **Future**：同一个 Isolate 内的异步回调，用于 I/O 等待（网络、文件、延时），**不产生并行**。`await Future(() => heavyCpu())` 依然会卡 UI。
- **Isolate**：真正的并行单元，有独立堆内存、独立事件循环、跑在独立线程上；通过 `SendPort`/`ReceivePort` 传消息（深拷贝），天然无数据竞争、无锁。创建成本高（独立堆），适合 CPU 密集任务，用 `Isolate.spawn` 或 `compute()`。
- 事件循环两个队列：**microtask queue**（`Future.microtask`、`scheduleMicrotask`、Future 的 then 续体）优先于 **event queue**（I/O、Timer、手势、绘制、Isolate 消息）。顺序：同步代码 → 清空 microtask → 取一个 event → 再清空 microtask → …

### Q9：Flutter 的 Debug / Release / Profile 三种模式区别？为什么性能要在 Profile 下测？

| 模式 | 编译 | assert | 调试设施 |
|---|---|---|---|
| Debug | JIT | 开启 | 全开（热重载、断点、Observatory） |
| Profile | AOT | 关闭 | **保留 Observatory**，用于性能采样 |
| Release | AOT | 关闭 | 全关 |

Debug 是 JIT + 大量框架校验 + assert，帧率数据完全不可信；Release 无法挂载 Observatory。Profile 是 AOT 且保留性能采集能力，数据最接近线上，因此**性能必须在 Profile 模式真机测量**。

### Q10：热重载（Hot Reload）的原理？为什么 Release 不行？

- 依赖 **JIT**：开发机把修改的 Dart 源码增量编译为 Kernel 字节码，通过 Observatory 的 RPC 注入到正在运行的 DartVM 中。
- 注入后，Flutter 框架触发一次**全局 reassemble**：遍历 Element 树调用 `rebuild()`，重建 Widget 树。因为 Element 与 State 实例被复用，所以**状态得以保留**（这就是 `reassemble()` 回调只在 Debug 存在的原因）。
- Release 是 AOT 机器码，无法增量替换代码，因此不支持热重载。
- 热重载失效的场景：修改 `main()`、修改全局变量初始化、修改枚举/类继承结构、修改 `initState`（需热重启 Hot Restart 重新执行 initState）。

### Q11：三种 Platform Channel 的区别？线程模型是怎样的？

| | MethodChannel | EventChannel | BasicMessageChannel |
|---|---|---|---|
| 语义 | 请求-响应（`Future<T>`） | 事件流（`Stream`，可多次 success） | 通用消息，可自定义 codec |
| 原生 | `setMethodCallHandler` | `setStreamHandler`（onListen/onCancel） | `setMessageHandler` |

线程模型：
- Dart → Native：消息经 `BinaryMessenger` 编码为 `ByteData`，通过 JNI（`FlutterJNI.dispatchPlatformMessage`）下沉，handler **运行在平台线程**（Android 主线程 / iOS 主线程）。耗时操作必须切子线程，完成后再 `result.success()`。
- Native → Dart：消息投递到 Dart isolate 的事件队列，回调在 **UI Task Runner** 执行。
- 全程**异步**，不存在 Dart 同步调用原生的语义。

### Q12：Channel 传大数据的性能问题？有什么替代方案？

Channel 的问题是**两次内存拷贝 + 编解码**：Dart 对象 → `ByteData` → 跨 JNI → 原生对象，都在 UI/平台线程上完成。传 10MB 图片会造成明显卡顿。
替代方案优先级：
1. **`dart:ffi`**：直接操作 native 内存，传 `Pointer<Uint8>`，零拷贝零序列化。适合已有 C/C++ 库、图像/音频等大数据、高频调用。
2. **`BinaryCodec`** 的 `BasicMessageChannel`：跳过编解码，只传 `ByteData`，比 `StandardMessageCodec` 快很多。
3. **共享纹理**：`Texture` Widget + `SurfaceTexture`（Android）/ `CVPixelBuffer`（iOS），图像数据完全不经过 Dart。相机、视频、地图都走这条路。
4. 共享内存（ashmem / mmap）+ FFI 传 fd `[补充]`。

### Q13：FlutterEngine 是什么？混合开发中如何做预热处理？

一个 `FlutterEngine` = 一个 Dart isolate（UI Task Runner）+ Raster 线程 + IO 线程 + 插件注册表 + FlutterRenderer。创建成本约数十毫秒 + 数十 MB 内存，这是 Flutter 页面首帧慢/白屏的根因。
预热手段：
1. **引擎预加载**：App 启动时（或 `Looper.myQueue().addIdleHandler` 空闲时）创建 `FlutterEngine`，`dartExecutor.executeDartEntrypoint()` 跑主入口，放入 `FlutterEngineCache`；页面用 `FlutterActivity.withCachedEngine(id)` 启动。
2. **DartVM 预热**：一个进程只有一个 DartVM，多个 Engine 共享。可以只初始化 DartVM（`FlutterLoader` 的 warmUp 相关 API）而不创建完整 Engine，内存成本更低。
3. 权衡：内存成本 引擎预加载 > DartVM 预热；性能收益 引擎预加载 > DartVM 预热。空间换时间，视内存压力决定。
4. 释放：`FlutterEngineCache.remove(id)` + `engine.destroy()`；`FlutterView.detachFromFlutterEngine()`。

### Q14：单引擎和多引擎怎么选？混合栈问题怎么解决？

- **多引擎**：每个 Flutter 页面一个 Engine，页面栈天然隔离，但内存 N 倍增长、每次创建有冷启动成本。可用 `FlutterEngineGroup` 折中（共享 DartVM/字体/资源，spawn 更快、增量内存更小）。
- **单引擎**：内存可控、页面秒开，但 Dart 侧只有**一个 Navigator**，原生页面与 Flutter 页面交错时会出现**双栈不同步**（返回键、路由、生命周期错乱）。
- 业界主流是**单引擎 + 混合栈容器**（FlutterBoost 思路）：
  1. 每个 Flutter 页面对应一个 Native 容器（Activity/Fragment），容器 attach/detach 同一个 `FlutterEngine` 的 `FlutterView`；
  2. 容器生命周期通过 Channel 同步给 Dart 侧的容器管理器；
  3. Dart 侧维护 `containerId → Navigator` 映射，`push/pop` 由 Dart 侧驱动；
  4. 返回键先让 Dart Navigator `maybePop`，失败再 finish 原生容器；
  5. Engine 生命周期与 Activity 解耦，Activity 销毁只 detach 不 destroy。

### Q15：Flutter Release 包体积由什么构成？怎么优化？

构成：`libflutter.so`（Engine，按 ABI 各一份）、`libapp.so`（Dart AOT 产物）、`assets/flutter_assets`（AssetManifest、字体、图片、shader 快照）、Android 壳的 dex 与资源、接入的三方 SDK。
优化：
1. `--split-per-abi`（收益最大，避免多 ABI 冗余）或 `--target-platform android-arm64`；
2. `--obfuscate --split-debug-info` 混淆并剥离符号（既减小体积又保护代码），符号表单独保存用于 `flutter symbolize`；
3. 资源治理：图片转 WebP、字体 subset、删除无用资源；
4. 依赖治理，避免功能重叠的包；
5. **延迟加载**：`deferred components`（Android Dynamic Feature Module）+ Dart `deferred as` 懒加载库；
6. 确保 Release 构建去掉 `kernel_blob.bin` 与 Observatory（默认已去）。

### Q16：什么是 shader compilation jank？如何彻底解决？

Skia 采用**运行期按需编译 shader**：某个渐变/阴影/动画首次出现时才编译 GLSL 并交给 GPU 驱动编译，耗时可达几十~上百 ms，表现为首次进入页面或首次播放动画时明显卡顿。
两种解法：
1. **SkSL 预热**：`flutter run --profile --cache-sksl --purge-persistent-cache` 真机走完关键路径导出 `flutter_01.sksl.json`，再 `flutter build apk --bundle-sksl-path flutter_01.sksl.json` 打进包里，让 shader 在启动时统一预编译。
2. **Impeller**：Flutter 自研渲染后端，**使用提前生成的固定 shader 集合**，运行期不再动态编译，从根本上消除该问题。架构是 Aiks（绘制 API）→ Entity → Renderer（Metal/Vulkan/GLES）。
注意：Impeller 与 Skia 在部分边缘绘制效果（`saveLayer`、复杂 `Blur`）仍有差异，迁移需回归 UI。

### Q17：Flutter 与 React Native 的核心差异？RN 新架构改进了什么？

核心差异在**渲染方式与通信方式**：
- Flutter **自绘**：Dart 在 UI 线程直接构建 Layer 树提交给 Engine 光栅化，中间**没有任何跨语言桥**；UI 由 Skia/Impeller 画出，两端像素级一致。
- RN（旧）**映射原生 View + Bridge**：JS 线程计算 → JSON 序列化 → 异步批量 Bridge → 原生 UIManager 创建/更新原生 View。Bridge 的序列化与异步批处理是性能瓶颈。

RN 新架构三点改进：
1. **JSI** 取代 Bridge：JS 直接持有 C++ 的 `jsi::Object`，同步调用原生，无 JSON 序列化；
2. **TurboModules**：原生模块由启动时全量注册改为**按需懒加载**，缩短启动；
3. **Fabric**：Shadow Tree 从 JS 线程搬到 **C++**，支持同步布局测量与 React 并发特性；
4. **Codegen**：由 TS/Flow 类型定义生成跨端接口，解决类型不安全问题。
但 RN 仍然是"映射原生控件"，两端一致性与复杂自定义 UI 的能力弱于 Flutter。

### Q18：KMM/KMP 和 Flutter 的定位差异？什么场景选 KMM？

- **Flutter**：从 UI 到底层逻辑**全部复用一套 Dart 代码**，换来了最高的一致性和 UI 复用率，代价是包体积、生态、以及需要接受 Dart 技术栈。
- **KMM/KMP**：**只共享非 UI 逻辑**（网络、数据库、序列化、业务规则、算法），UI 保持各自原生。机制上 Kotlin 编译到 JVM bytecode（Android）/ Native（iOS，LLVM）/ JS-Wasm（Web），平台差异用 `expect`/`actual` 在编译期约束。
- 选 KMM 的典型场景：**已有成熟原生团队的存量 App**，希望消除双端重复业务逻辑但不愿重写 UI、不愿引入 Dart。它是**渐进式、低风险**的。
- 不适合：从零快速搭跨端 UI（应选 Flutter）；或需要强动态化（KMM 是编译产物，不能热更）。
- 若也想复用 UI，可选 Compose Multiplatform，但 iOS 侧成熟度与原生互操作仍弱于 Flutter。

### Q19：小程序为什么用双线程模型？setData 为什么慢？

- **双线程**：逻辑层跑在 JSCore/V8（**无 DOM/BOM**），渲染层是 WebView。这样做的好处是：① JS 无法直接操作 DOM，可控、可沙箱化、安全；② 逻辑层不被渲染阻塞，多页面可并行；③ 便于 Native 做包管理、鉴权、离线缓存。
- **setData 慢**的原因：数据需要 **JSON 序列化 → 跨线程传输 → Native 做 diff → 生成指令 → WebView 侧更新虚拟 DOM → 渲染**，链路长且涉及序列化。
- 优化：**只传最小变化字段**（不要整个大对象）、合并/节流高频 setData、用 `WXS` 在视图层做轻量响应、避免在 setData 中传超长列表。

### Q20：DSBridge 的实现原理？如果自己写一个 JSBridge 要注意什么？

DSBridge 只在 WebView 注入**一个对象**（`addJavascriptInterface(innerJavascriptInterface, "_dsbridge")`），JS 侧 `dsBridge.call("namespace.method", args, cb)` 都走这个对象的 `call(methodName, argStr)` 方法；Native 内部：① 解析命名空间 → 找到注册的业务对象；② `JSONObject` 解析参数并取出回调句柄 `_dscbstub`；③ **反射探测**方法签名，先试 `(Object, CompletionHandler)` 判为异步，失败则 `(Object)` 判为同步；④ 校验 `@JavascriptInterface` 注解（安全）；⑤ `method.invoke` 调用；⑥ 结果通过 `evaluateJavascript` 回调给 JS。
设计价值：注入面小（安全）、命名空间统一管理（多模块不冲突）、同步异步统一签名（反射自动识别）、跨端协议一致。

自建 JSBridge 要点：**消息序列化与队列化**（避免 `shouldOverrideUrlLoading` 方案下连续调用丢消息）、**回调 id 管理**、**统一超时与错误码**、**鉴权白名单**（防止第三方页面调敏感 API）、**同步/异步 API 设计**、**线程切换**（JS 调用默认在主线程，耗时需切线程）、以及**兼容 Android 4.2 以下 `addJavascriptInterface` 漏洞**。

### Q21：PlatformView 有哪几种实现？为什么性能不好？

- **Virtual Display（旧 Android）**：原生 View 渲染到 `VirtualDisplay` 的离屏 Surface，Flutter 取作纹理参与合成。问题是触摸事件、无障碍、键盘输入需要额外转发，延迟明显。
- **Hybrid Composition（Android 默认）**：原生 View 直接 `addView` 到 `FlutterView` 之上，由 Android 合成器合成。代价是**强制 Flutter 的输出走纹理层**，打断 Impeller/Skia 的直接合成路径，滚动和动画性能显著下降。
- **Texture Layer（iOS）**：类似 VirtualDisplay。
结论：PlatformView 是**不得已的最后手段**（地图、WebView、广告 SDK），能用 Flutter 自绘或 `Texture` + `SurfaceTexture` 共享纹理就别用。

### Q22：`InheritedWidget` 是怎么做到"只刷新依赖它的 Widget"的？

靠 **Element 的依赖注册表**，不是魔法：
1. Widget 在 `build` 中调用 `context.dependOnInheritedWidgetOfExactType<T>()` 时，当前 Element 被登记到该 `InheritedElement` 的 `_dependents` 集合，并记入自己的 `_inheritedDependencies`。（`getElementForInheritedWidgetOfExactType` 只取值**不注册**，这是两者唯一区别。）
2. InheritedWidget 更新时，`InheritedElement.update()` → `notifyClients(old)`；
3. `updateShouldNotify(old)` 返回 true 时，对每个 dependent Element 调用 `didChangeDependencies()` 并标脏 → 下一帧 rebuild。
4. 因此只有**真正读取过该数据的 Widget** 才会刷新。
`Provider` 正是对这套机制 + `ChangeNotifier` 的封装；`context.watch` 注册依赖，`context.read` 不注册，`context.select` 只在选定字段变化时刷新。

### Q23：GetX 的 Obx 为什么能自动知道要刷新哪个 Widget？

一次"**监听代理转移**"（见 7.5）：
1. `Obx` 的 `_ObxState` 持有一个 `RxNotifier _observer`，`initState` 中 `_observer.listen(_updateTree)`，而 `_updateTree` 就是 `setState(() {})`；
2. `build` 时调用 `RxInterface.notifyChildren(_observer, widget.build)`，把**全局静态变量 `RxInterface.proxy` 设为当前 Obx 的 `_observer`**；
3. 执行 `builder()`，期间每读取一次 Rx 变量的 `value`，getter 里就执行 `RxInterface.proxy?.addListener(subject)` —— 把该 Rx 的 `GetStream` 订阅到"当前这个 Obx"；
4. build 结束后把 `proxy` 还原为原值。
5. 此后 Rx 的 `set value` 会 `subject.add()` → 通知所有订阅者 → 触发对应 Obx 的 `setState`。
坑：自定义实体/List 需要手动 `.obs` 包装才有通知；依赖注入是全局 Map，需靠 `RouterReportManager` 在 Route dispose 时回收，滥用 `permanent: true` 会泄漏。

### Q24：Flutter 中如何做线上性能与异常监控？

- **帧耗时**：`SchedulerBinding.instance.addTimingsCallback((List<FrameTiming> t) {...})`，逐帧取 `buildDuration`/`rasterDuration`/`totalSpan`，超过 16.67ms（60Hz）或 8.33ms（120Hz）记为 jank 上报。
- **Dart 异常**：`FlutterError.onError`（框架捕获，含 build/layout/paint 期间异常）+ `PlatformDispatcher.instance.onError`（其余未捕获异常）+ `runZonedGuarded`（兜住 try-catch 抓不到的异步异常）。
- **内存**：DevTools Memory 页做前后快照对比看 Retained Size 增量；线上可用 `dart:developer` 的 `Service.getInfo()` 结合 VM Service 采集堆快照 `[补充]`。
- **崩溃符号化**：`--obfuscate --split-debug-info=./symbols` 保存符号表，崩溃后用 `flutter symbolize -i stack.txt -d ./symbols/app.android-arm64.symbols` 还原。
- **卡顿归因**：先分清是 UI 线程慢（Dart 逻辑）还是 Raster 线程慢（shader/纹理/离屏渲染），两者排查方向完全不同。

## 十四、Flutter 学习路线与推荐资源

> 面向"已具备 Android/Kotlin 基础、要在 1~2 个月内能独立做 Flutter 业务或混合开发"的工程师。按 **入门 → 语言与框架 → 项目实战 → 混合开发进阶 → 源码与工程化** 五段递进，每段标注"要拿到什么"，避免在教程里打转。

### 14.1 五段式路线（纯文本）

```
段1 环境与第一屏（1~2 天）
   Flutter SDK 安装 → flutter doctor → 跑通官方 Counter → 热重载体感
        │
段2 Dart 语言 + Widget 体系（1~2 周）
   Isolate/事件循环/空安全/const → 三棵树 → State 生命周期 → 布局与列表
        │
段3 项目实战（2~3 周）
   电商类 App：路由 + 网络 + 状态管理 + 列表/详情/登录，形成完整工程
        │
段4 混合开发进阶（1~2 周）
   接老原生工程：FlutterEngine 预热 / 单多引擎 / PlatformView / Channel
        │
段5 源码与工程化（长期）
   Engine 渲染管线 / Impeller / 状态管理原理 / 包体积与性能监控
```

### 14.2 各阶段资源与"要拿到什么"

| 阶段 | 资源 | 重点拿什么 |
| --- | --- | --- |
| 段1 | [Flutter 官方文档 - 安装与上手](https://flutter.cn/docs/get-started/install/windows) | SDK 与编辑器环境一次配通；理解 `flutter doctor` 每一项的含义 |
| 段2 | [Flutter 实战（中文开源书）](https://book.flutterchina.club/chapter2/first_flutter_app.html) | Widget 体系、布局、基础组件的系统过一遍，不必逐章背 |
| 段2 | [Dart / Flutter 入门实战视频教程（B 站）](https://www.bilibili.com/video/BV1S4411E7LY?p=31&t=1842) | 跟敲一遍，建立"写 Dart 不别扭"的肌肉记忆 |
| 段3 | [gsy_flutter_book（开源项目）](https://github.com/CarGuo/gsy_flutter_book) | 一个结构完整的 Flutter 工程怎么组织：网络、列表、路由、状态 |
| 段3 | Flutter 移动电商实战（已完成的跟练项目） | 把"登录→列表→详情→购物车"主链路走通，沉淀自己的模板 |
| 段4 | [慕课网架构师课程 · 混合开发 Flutter 篇章](https://coding.imooc.com/class/321.html) | 重点看混合栈、引擎预热、与原生互调，对照本文件第八/九章 |
| 段4 | 实战携程网 App / B 站类实战 | 验证 PlatformView、原生栈与 Flutter 栈同步、首屏白屏优化 |
| 段5 | [闲鱼 Flutter 系列（语雀）](https://www.yuque.com/xytech/flutter) | 大厂在混合栈、性能、工程化上的真实踩坑，对应本文件第十/十三章 |
| 段5 | [Flutter 核心技术与实战](https://www.kancloud.cn/alex_wsc/flutter_demo/1570992) | 对渲染管线、三棵树、状态管理做源码级补集 |

### 14.3 给 Android 工程师的三条提速建议

1. **别从"Dart 语法全书"开始**：你是 Kotlin/Java 工程师，Dart 的空安全、Isolate、`async/await` 与协程高度同构，边写边查即可；把时间花在 Widget 三棵树与渲染管线（本文件第四/六章）上，那才是和原生 View 体系最不一样的地方。
2. **先跑混合开发，再谈纯 Flutter**：绝大多数团队是"老原生 App 嵌几页 Flutter"。直接按本文件第九章（FlutterEngine 预热、单/多引擎、混合栈、首帧优化）准备，比从零做一个纯 Flutter App 更贴合面试与实际工作。
3. **每学完一段就用文章或脑图沉淀**：把组件用法、踩坑、原理对比写成自己的笔记（而非收藏链接），面试时"我做过什么、为什么这么选"比"我看过哪个教程"有说服力得多。

---

## 面试追问补充：14-跨平台与Flutter

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：14-跨平台与Flutter 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：原理、边界条件、工程实践与可验证性。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

