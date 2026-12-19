# 29-Compose 触摸事件与手势 面试宝典

> 适用对象：准备大厂社招 / 高级晋升的 Android 工程师，默认已有 View 事件分发基础。
> 源码基线：androidx-main（compose:ui / compose:foundation），文中"源码"均为 AOSP androidx 真实实现；版本差异见第十四章。
> 阅读方式：第一/四/六/七/十三章是面试高频区；第十二章是可直接编译的 demo；第十五章是考前速记。

---

## 一、总览：一次触摸在 Compose 里的完整旅程

### 1.1 全链路图

```text
系统层
---------------------------------------------------------------------
硬件 -> InputReader -> InputDispatcher(system_server) -> App 侧 InputChannel
     -> ViewRootImpl.javaView -> ViewRootImpl#deliverInputEvent
     -> ViewPostImeInputStage -> DecorView#dispatchTouchEvent
     -> ...父级 ViewGroup... -> ComposeView(普通 ViewGroup)
---------------------------------------------------------------------
桥梁层（Android 特有）
                    AndroidComposeView#dispatchTouchEvent(MotionEvent)
                              |
       1) MotionEventAdapter#convertToPointerInputEvent()
          MotionEvent -> PointerInputEvent
          重映射 PointerId、抽出 historical 历史点、ACTION_CANCEL 直接返回 null
                              |
       2) PointerInputEventProcessor#process()
          PointerInputEvent -> InternalPointerEvent(changes)
          返回 ProcessResult（3 个 bit：是否被 node 吃到 / move 是否被消费 / 有无被消费）
                              |
       3) AndroidComposeView 依据 ProcessResult：
          anyMovementConsumed -> parent.requestDisallowInterceptTouchEvent(true)
          return dispatchedToAPointerInputModifier  （决定要不要继续向父 View 冒泡）
---------------------------------------------------------------------
Compose 通用层（跨平台，与 View 无关）
        PointerInputEventProcessor#process
          |- PointerInputChangeEventProducer#produce   差分出 PointerInputChange
          |- 只在 DOWN / hover 时做命中测试：LayoutNode#hitTest -> HitTestResult
          |                              -> HitPathTracker#addHitPath(pointerId, nodes)
          - HitPathTracker#dispatchChanges
             |- Node#dispatchMainEventPass   own Initial -> children -> own Main
             -  Node#dispatchFinalEventPass  own Final   -> children
                    |
        SuspendingPointerInputModifierNode#onPointerEvent(event, pass, size)
                    |
        恢复 Modifier.pointerInput{} 中挂起的协程 -> awaitPointerEvent(pass) 返回
                    |
        detectTapGestures / detectDragGestures / scrollable / clickable...
```

一句话总结：**View 世界用"方法返回值"决定是否继续传递，Compose 世界用"三趟遍历 + consume 标记 + 协程挂起/恢复"表达同一件事。**

### 1.2 关键类对照表（源码定位）

| 类/对象 | 位置 | 职责 |
| --- | --- | --- |
| `AndroidComposeView` | ui/platform（androidMain） | 宿主 ViewGroup，桥接 MotionEvent 与 Compose；也是 `dispatchTouchEvent` 的入口 |
| `MotionEventAdapter` | ui/input/pointer（androidMain） | MotionEvent → PointerInputEvent；维护 Android pointerId ↔ Compose PointerId 映射表；处理 hover/触控板/手指ID回收 |
| `PointerInputEvent` | ui/input/pointer（internal） | 平台无关的"本次事件快照"：uptime + pointers 列表 |
| `PointerInputEventProcessor` | ui/input/pointer（common） | 事件处理中枢：算差分、做 hitTest、交给 HitPathTracker、产出 ProcessResult |
| `PointerInputChangeEventProducer` | 同上（private） | 用上一帧快照差分出 `PointerInputChange`（previousPosition/previousPressed 的来源） |
| `HitTestResult` / `LayoutNode#hitTest` | ui/node | 命中集合，按逆绘制顺序加入（后绘制的在上层，优先） |
| `HitPathTracker` / `NodeParent` / `Node` | ui/input/pointer（common） | 把"命中链"缓存成树，负责 Initial/Main/Final 三趟分发 |
| `SuspendingPointerInputModifierNodeImpl` | ui/input/pointer（common） | `Modifier.pointerInput` 背后的 Modifier.Node，内部跑 `pointerInputJob` 协程 |
| `PointerEvent` / `PointerInputChange` | ui/input/pointer（public） | 对外暴露的事件对象，业务代码直接接触的就是这俩 |
| `ProcessResult` | ui/input/pointer（internal, value class） | 3 个 bit 打包的返回值，由"是否被 node 消费过 + 是否发生过位移"推导 |

### 1.3 `ProcessResult` 三个 bit 的含义

```kotlin
internal value class ProcessResult(val value: Int) {
    val dispatchedToAPointerInputModifier get() = (value and 0x1) != 0 // 是否命中并分发到任一 pointerInputNode
    val anyMovementConsumed get() = (value and 0x2) != 0                // 位置发生变化且被消费
    val anyChangeConsumed get() = (value and 0x4) != 0                  // 任一 change 被消费
}
```

面试点：这三个 bit 决定了 **ComposeView 在 View 体系里的"返回值"**，也就是 Compose 与外部 ViewGroup 的契约。`anyMovementConsumed=true` 时会回调 `parent.requestDisallowInterceptTouchEvent(true)`——这是 Compose 侧主动向 View 父容器宣告"这波手势我接管了，别拦我"。

---

## 二、View 分发 vs Compose 分发：一张表讲清迁移

| 维度 | View 体系 | Jetpack Compose |
| --- | --- | --- |
| 事件载体 | `MotionEvent`：含 action + 多点坐标，偏"增量" | `PointerEvent.changes`：每根手指一个 `PointerInputChange`，自带 previous 值，偏"状态差分" |
| 分发主体 | `ViewGroup#dispatchTouchEvent` 递归 + `onInterceptTouchEvent` | `LayoutNode#hitTest` 生成命中链 + `HitPathTracker` 三趟遍历 |
| 拦截手段 | `onInterceptTouchEvent` + `requestDisallowInterceptTouchEvent` | **没有** onInterceptTouchEvent；用 `PointerEventPass.Initial` 阶段消费来表达"父抢占"，对外仍靠 `requestDisallowInterceptTouchEvent` |
| 消费语义 | `return true` 真正终止继续下发 | `consume()` 只是打标记，**分发照旧走完三趟**，下游必须自己检查 `isConsumed` 并主动放弃（"自律式单点裁决"） |
| 命中时机 | 每次事件按坐标找子 View；DOWN 后用 `mFirstTouchTarget` 缓存目标链 | **只在 DOWN（以及 hover）时做一次** hitTest，之后 MOVE/UP 复用缓存的 hit path |
| 处理入口 | `View#onTouchEvent` / `OnTouchListener` | `Modifier.pointerInput{}` 里的挂起协程：`awaitPointerEvent()` |
| 多指识别 | `getPointerId(i)` + actionIndex | `PointerId`（Compose 重新编号）+ `changes[it.id == myId]` 自行匹配 |
| 嵌套滑动 | `NestedScrollingChild/Parent` + `onNestedPreScroll/onNestedScroll` 回调 | `NestedScrollConnection` 四方法（Pre/Post × Scroll/Fling）+ `NestedScrollDispatcher` |
| 取消机制 | `ACTION_CANCEL` → `onTouchEvent` 收到 | `MotionEventAdapter` 遇 `ACTION_CANCEL` 返回 null → `processCancel()` → 所有 `await*` 抛 `CancellationException` |
| 触摸目标兜底 | 无内建，靠 `TouchDelegate` | `ViewConfiguration.minimumTouchTargetSize`（48.dp）/`extendedTouchPadding`；`interceptOutOfBoundsChildEvents` 控制是否接收移出自身边界的子节点事件 |

**决策树（面试口述版）**：先看要"谁先拿到"（决定用 Initial 还是 Main）→ 再看"谁有权放弃"（决定谁检查 `isConsumed`）→ 最后看"放弃了怎么优雅退场"（`CancellationException` → `onDragCancel` / press cancel，ripple 随之消失）。

---

## 三、核心类型与方法速查

### 3.1 类型表

| 类型 | 关键成员 | 说明 |
| --- | --- | --- |
| `PointerEvent` | `changes: List<PointerInputChange>`、`type: PointerEventType`（Press/Release/Move/Enter/Exit/Scroll）、`buttons`、`keyboardModifiers` | 一次事件的整体快照。`awaitPointerEvent()` 拿到它 |
| `PointerInputChange` | `id: PointerId`、`position/previousPosition: Offset`、`pressed/previousPressed: Boolean`、`uptimeMillis`、`pressure`、`isConsumed: Boolean`、`type: PointerType`（Touch/Mouse/Stylus/Eraser）、`historical`、`scrollDelta` | 单根手指在本次事件的状态。所有业务逻辑围绕它展开 |
| `PointerInputChange.consume()` | - | 标记"已被处理"。**不改变分发链路** |
| `PointerEventPass` | `Initial` / `Main` / `Final` | 三趟遍历的阶段枚举，`awaitPointerEvent(pass = ...)` 指定挂起在哪一趟 |
| `InternalPointerEvent` | `changes: LongSparseArray<PointerInputChange>` | 内部按 pointerId 索引的 map，走完 3 趟之前一直复用同一个对象 |
| `ViewConfiguration` | `touchSlop`、`minimumTouchTargetSize`、`longPressTimeoutMillis`、`doubleTapTimeoutMillis`、`doubleTapMinTimeMillis`、`minimumFlingVelocity` | 手势阈值来源，`LocalViewConfiguration.current` 或 `PointerInputScope.viewConfiguration` |

### 3.2 扩展方法（几乎每次写手势都要用）

| 方法/属性 | 语义 |
| --- | --- |
| `positionChange()` / `positionChangeIgnoreConsumed()` | 本次相对上一次的位移；带 Consumed 的版本在已被消费时返回 Zero |
| `positionChanged()` / `positionChangedIgnoreConsumed()` | 是否发生过位移 |
| `changedToDown()` / `changedToDownIgnoreConsumed()` | `!previousPressed && pressed`；前者还要求未被消费 |
| `changedToUp()` / `changedToUpIgnoreConsumed()` | `previousPressed && !pressed` |
| `isOutOfBounds(size, extendedTouchPadding)` | 指针是否已移出自身的布局区域（含触摸目标外扩） |
| `change.consume()` | 标记消费 |
| `change.historical` | 一次 MOVE 内被合并的历史点（用于速度追踪，避免只取首尾两帧） |

记忆法：**带 `IgnoreConsumed` 后缀 = 不问有没有被消费过；不带后缀 = 默认排除已被消费的 change。** 这是理解所有 detector 源码的第一把钥匙。

---
## 四、三阶段分发模型：Initial / Main / Final

### 4.1 方向图（面试画图必杀）

```text
        Root(ListItem)
           |
           +-- Child(Button)
           +-- Leaf(Text)

Initial  : Root -> Child -> Leaf        祖先 -> 叶子（tunneling）
                                        父可在子之前拦截/抢占
Main     : Leaf -> Child -> Root        叶子 -> 祖先（bubbling，默认）
                                        叶子优先，绝大多数手势在这一趟处理
Final    : Root -> Child -> Leaf        祖先 -> 叶子再一次
                                        用来"看看下游有没有被别人吃掉"
```

一次事件的完整顺序（源码 `Node#dispatchMainEventPass` + `Node#dispatchFinalEventPass`）：

```text
Root.Initial -> Child.Initial -> Leaf.Initial
             -> Leaf.Main    -> Child.Main    -> Root.Main
             -> Root.Final   -> Child.Final   -> Leaf.Final
```

### 4.2 源码实现要点

```kotlin
// HitPathTracker.Node.dispatchMainEventPass — 一次调用完成 Initial + Main 两趟
return dispatchIfNeeded {
    modifierNode.dispatchForKind(Nodes.PointerInput) {
        it.onPointerEvent(event, PointerEventPass.Initial, size)   // 1. 自己先 Initial
    }
    if (modifierNode.isAttached) {
        children.forEach {                                          // 2. 递归孩子
            it.dispatchMainEventPass(relevantChanges, coordinates!!, internalPointerEvent, isInBounds)
        }
    }
    if (modifierNode.isAttached) {
        modifierNode.dispatchForKind(Nodes.PointerInput) {
            it.onPointerEvent(event, PointerEventPass.Main, size)   // 3. 回来再 Main
        }
    }
}
```

三点必须记住：

1. `dispatchForKind(Nodes.PointerInput)` 表示**同一个 LayoutNode 上整条 Modifier 链里的所有 pointerInput node 都被依次分发**：也就是说 `Modifier.pointerInput(A).clickable(B)` 里，两个 input node 都会在每个阶段收到事件。
2. `relevantChanges` 是已经按 node 过滤并把坐标换算到子节点坐标系后的子集——所以子节点拿到的 `position` 是**相对自己**的局部坐标。
3. Initial/Main 在同一趟递归里完成（先下发再上浮），Final 单独一趟；中间由 `buildCache`/`clearCache` 维护 node 的临时状态。

### 4.3 三个 pass 怎么用（对照表）

| pass | 默认？ | 干什么用 | 典型场景 |
| --- | --- | --- | --- |
| `Initial` | 需显式指定 | 父容器在子节点之前拿增量，**抢占**：自己在 `onTouchSlopReached` 里 `consume()`，子节点随后在 Main 看到已消费就放弃 | Pager/父容器在滑动前判定方向；tooltip 拦截长按；全局多指缩放容器胜过内部 `clickable` |
| `Main` | **默认** | 正常处理手势并消费，叶子优先 | `clickable`、`scrollable`、`detectTapGestures`、`detectDragGestures` 全部在 Main |
| `Final` | 需显式指定 | 只观察不抢占：看下游是否消费了某一 aspect，据此决定自己要不要收尾退场 | Button 的 ripple：父的可滚动容器把 press 变成 drag 后 → 移除按压态；`waitForUpOrCancellation` 用它做二次裁定 |

官方文档原文改写：*同一个事件会被 `awaitPointerEvent(Initial)`、`awaitPointerEvent(Main)`、`awaitPointerEvent(Final)` 三次返回，返回的事件内容相同，但消费状态可能已经被沿途修改。*

### 4.4 一个有趣结论：`awaitPointerEvent` 是同步恢复

`awaitPointerEvent()` 在限制型挂起作用域里**同步 resume**：下面的代码在上一个 handler 修改 consume 状态后、下一个 pass 之前就跑完了。因此"想在下一阶段之前影响别人"必须：拿 change → `consume()` → 才继续 await。这也是为什么 detector 源码里到处是先判断再 `consume()`，然后立刻 `awaitPointerEvent(PointerEventPass.Final)` 复审。

---

## 五、命中测试：谁会收到事件

### 5.1 只在 DOWN / hover 时做命中测试

```kotlin
// PointerInputEventProcessor#process
for (i in 0 until internalPointerEvent.changes.size()) {
    val pointerInputChange = internalPointerEvent.changes.valueAt(i)
    if (isHover || pointerInputChange.changedToDownIgnoreConsumed()) {
        root.hitTest(pointerInputChange.position, hitResult, pointerInputChange.type)
        if (hitResult.isNotEmpty()) {
            hitPathTracker.addHitPath(
                pointerId = pointerInputChange.id,
                pointerInputNodes = hitResult,
                prunePointerIdsAndChangesNotInNodesList = pointerInputChange.changedToDownIgnoreConsumed(),
            )
            hitResult.clear()
        }
    }
}
```

由此推出三条高频结论：

1. **命中链在 DOWN 那一刻固化**。后续 MOVE/UP 即使手指移出了 Composable 边界，也照样分发给它。所以 Compose 的 detector 必须显式判断 `isOutOfBounds(size, extendedTouchPadding)` 才能"出界就放弃"。
2. 反过来，**手指移入某个 Composable 不会让它开始收事件**（不同于 hover 场景，hover 每帧都重新 hitTest）。
3. 第二根手指 DOWN 时若它的命中链不包含某些旧 PointerId，`prunePointerIdsAndChangesNotInNodesList=true` 会把这些 Id 从旧链上剪掉——这就是动态变更 nested node 的支撑逻辑。

### 5.2 命中集合的顺序

- `LayoutNode#hitTest` 按**逆绘制顺序**遍历子节点（后绘制的在上层 → 先被命中）。
- 同层节点可用 `Modifier.zIndex()` 显式改变绘制顺序，从而改变命中优先级。
- 同一 LayoutNode 上的多个 pointerInput modifier：`dispatchForKind` 沿 Modifier 链从头向尾遍历，所以**书写顺序靠前（靠左）的先收到事件**（三个 pass 都是这个顺序）。

### 5.3 触摸目标兜底

- `ViewConfiguration.minimumTouchTargetSize`（默认 48.dp）：元素小于它时用 `extendedTouchPadding` 向外扩展，回调里的 `Offset` 可能是负数或超出自身尺寸——源码 KDoc 明确说明了这一点。
- `PointerInputScope.interceptOutOfBoundsChildEvents`：默认 false；置 true 时，已被移出自身边界的子节点收到事件，自己也会收到。

---

## 六、消费（consume）与手势竞争仲裁

### 6.1 三条铁律

1. **消费不中断分发**：`change.consume()` 之后，事件照样走完 Initial→Main→Final 三趟、照样到达所有命中节点。
2. **要靠下游"自律"**：下游必须检查 `it.isConsumed`、`awaitFirstDown(requireUnconsumed = true)`（默认就是 true）来主动放弃。
3. **抢占 = 在 Initial 消费 + 在 Main 检查**：父容器想在子之前拿走手势，就必须把 `await*` 系列都指定成 `PointerEventPass.Initial` 并 `consume()`。

### 6.2 为什么列表能滑动而 item 点击不误触发（源码级答案）

```kotlin
// TapGestureDetector.kt —— waitForUpOrCancellation 裁定 tap 是否还算数
public suspend fun AwaitPointerEventScope.waitForUpOrCancellation(
    pass: PointerEventPass = PointerEventPass.Main
): PointerInputChange? {
    while (true) {
        val event = awaitPointerEvent(pass)
        if (event.changes.fastAll { it.changedToUp() }) return event.changes[0]   // 正常抬起
        if (event.changes.fastAny { it.isConsumed || it.isOutOfBounds(size, extendedTouchPadding) }) {
            return null                                                          // 被抢走/出界 -> 取消
        }
        // Main 之后可能有人刚消费，再用 Final 复审一次
        val consumeCheck = awaitPointerEvent(PointerEventPass.Final)
        if (consumeCheck.changes.fastAny { it.isConsumed }) return null
    }
}
```

链路串起来：

```text
手指按下 -> 子 item 的 clickable 在 Main 拿到 down 并 consume()
手指微动 -> scrollable（也是 Main）尚未过 touchSlop，先不动
位移超过 touchSlop -> scrollable 在 onTouchSlopReached 里 consume() 位置变化
                -> 子 item 的 waitForUpOrCancellation 读到 consumed -> return null
                -> onTap 不触发，press scope 走 cancel，ripple 消失
手指抬起 -> 只有 scroll 消费了内容，点击不触发
```

### 6.3 drag 为什么能和 clickable 共存

```text
detectDragGestures: awaitFirstDown(requireUnconsumed = false)   // 别人消费过 down 我照样开始
detectTapGestures : awaitFirstDown()                            // 默认 requireUnconsumed = true
```

`requireUnconsumed = false` 是"我不在乎别人有没有吃过，我就是要开始算 slop"的开关；绝大多数自定义 drag/detect 内部都这样写，因此 `Modifier.clickable{}.pointerInput{ detectDragGestures{} }` 可以共存。

### 6.4 抢占三件套（自定义父容器模板）

```kotlin
Modifier.pointerInput(Unit) {
    awaitEachGesture {
        val down = awaitFirstDown(pass = PointerEventPass.Initial, requireUnconsumed = false)
        // 必要时按多指数量抢
        val slop = awaitTouchSlopOrCancellation(down.id) { change, over ->
            if (shouldTakeOver(over)) change.consume()      // 在 Initial 阶段消费 -> 子节点在 Main 看到已消费
        }
        if (slop != null) {
            drag(down.id, onDrag = { change -> change.consume(); /* 更新状态 */ })
        }
    }
}
```

补充：内部实现 `awaitPointerSlopOrCancellation` 的逻辑是——每帧检查 `dragEvent.isConsumed`（被别人抢就 return null），未过 slop 时还要 `awaitPointerEvent(Final)` 复审；过了 slop 调用 `onPointerSlopReached` 后若 change 已被消费则返回该 change 继续 drag。**这也是"同一个手势有多个候选者时靠 slop 到达先后 + Final 复审"仲裁**的实现依据。

---

## 七、`Modifier.pointerInput` 的协程模型

### 7.1 生命周期

```text
组合进入 -> ModifierNodeElement#create() -> SuspendingPointerInputModifierNodeImpl（协程还没起）
第一次事件到达 -> 懒启动 pointerInputJob -> 执行 pointerInput{ } 的 block
key 变化 / density 变化 / viewConfiguration 变化 / onDetach
   -> resetPointerInputHandler()
   -> pointerInputJob.cancel(PointerInputResetException)   // 特殊异常，内部识别
下一次事件 -> 重新懒启动（用新 block）
```

源码注释明确写了这一点：*"The coroutine that executes the passed pointer event handler is launched lazily when the first event is fired and is cancelled via resetPointerInputHandler()."*

三条实操结论：

1. `Modifier.pointerInput` **必须带 key**（`pointerInput(block)` 单参数重载是 `DeprecationLevel.ERROR`，编译期报错）。
2. block 里捕捉的变量会**永远停在第一次组合时的值**——除非把该变量放进 key（变更即重启）或用 `rememberUpdatedState` 包一层。
3. `density` / `ViewConfiguration` 变化会导致整个 handler 重启，不用自己处理。

### 7.2 `forEachGesture` 已废弃，用 `awaitEachGesture`

```kotlin
@Deprecated("Use awaitEachGesture instead. forEachGesture() can drop events between gestures.")
public suspend fun PointerInputScope.forEachGesture(block: suspend PointerInputScope.() -> Unit)
```

区别（背下来）：

| | `forEachGesture`（1.4 起废弃） | `awaitEachGesture` |
| --- | --- | --- |
| 作用域 | 每轮手势各自 `awaitPointerEventScope` | 整个循环在**同一个** `awaitPointerEventScope` 内 |
| 丢事件 | 两轮手势之间会漏掉事件 | 不丢 |
| 能力 | block 内可调用任意挂起函数 | block 局限于 `AwaitPointerEventScope`，不能用外层 suspend API |

`awaitEachGesture` 的容错语义：block 抛出 `CancellationException` 时，若协程仍 active，则先 `awaitAllPointersUp()`（等所有手指抬起）再进入下一轮；若是外部取消则原样抛出。**所以自定义 detector 里不要吞掉 `CancellationException`**，否则手势会错乱。

### 7.3 结构化并发

`PointerInputScope` **故意不实现 `CoroutineScope`**（源码设计注释写明了原因：防止在挂起扩展里随手 `launch` 破坏结构化并发）。要在 pointerInput 里并发就用 `coroutineScope { launch { ... } }`，并且别让它逃逸手势生命周期。

---
## 八、API 分层与常用 detector 速查

### 8.1 五层金字塔（越往下越灵活，越往上越省心）

| 层级 | 代表 API | 说明 |
| --- | --- | --- |
| L1 组件层 | `Button` / `Slider` / `LazyColumn` / `PullRefresh` | 手势已内置，`interactionSource` 可直接拿到按压状态 |
| L2 语义 Modifier | `clickable`、`combinedClickable`、`selectable`、`toggleable`、`triStateToggleable` | 内部用 `detectTapAndPress` / `detectTapGestures`；自带语义、无障碍、ripple |
| L3 容器 Modifier | `verticalScroll` / `horizontalScroll` / `scrollable` / `draggable` / `anchoredDraggable` / `transformable` / `rememberPagerState` | 内部 = detector + NestedScroll + VelocityTracker + FlingBehavior |
| L4 detector | `detectTapGestures`、`detectDragGestures`、`detectHorizontalDragGestures`、`detectDragGesturesAfterLongPress`、`detectTransformGestures` | 手写 `pointerInput{}` 时的首选 |
| L5 原子 await | `awaitPointerEvent` / `awaitFirstDown` / `waitForUpOrCancellation` / `awaitTouchSlopOrCancellation` / `awaitDragOrCancellation` / `awaitLongPressOrCancellation` / `drag` / `horizontalDrag` / `verticalDrag` / `awaitEachGesture` | 完全自定义（签名题：手写一个双指旋转就靠它） |

### 8.2 await 家族对照表

| API | 阻塞到… | 返回值 | 备注 |
| --- | --- | --- | --- |
| `awaitPointerEvent(pass = Main)` | 下一个事件到达指定 pass | `PointerEvent` | 默认 Main，可指定任意 pass |
| `awaitFirstDown(requireUnconsumed = true, pass = Main)` | 出现第一根按下且（默认）未被消费的手指 | `PointerInputChange` | 多指/要与 clickable 共存时传 `requireUnconsumed = false` |
| `waitForUpOrCancellation(pass = Main)` | 全部抬起，或被消费/出界导致取消 | `PointerInputChange?`（null = 取消） | tap 类手势的核心裁定器 |
| `awaitTouchSlopOrCancellation(pointerId) { change, over -> }` | 位移超过 `viewConfiguration.touchSlop`，或被取消 | `PointerInputChange?` | 抢占发生地：回调里 `change.consume()` |
| `awaitLongPressOrCancellation()` | 长按超时并成功 / 被取消 | `PointerInputChange?` | 阈值 `longPressTimeoutMillis` |
| `awaitDragOrCancellation(pointerId)` | 一次有效拖动点 / 取消 | `PointerInputChange?` | 已经被别人消费则返回 null |
| `drag(pointerId) { }` | 持续拖动直到抬起 | up 的 change? | 内部已处理"主手指抬起后换指"逻辑 |
| `awaitEachGesture { }` | 主协程生命周期 | Unit | 手写 detector 的循环外壳 |

### 8.3 clickable 的最小内部实现（背下来很有说服力）

```kotlin
// TapGestureDetector.kt（foundation 内部，简化注释后）
internal suspend fun PointerInputScope.detectTapAndPress(onPress, onTap) {
    val pressScope = PressGestureScopeImpl(this)
    coroutineScope {
        awaitEachGesture {
            val resetJob = launch(start = CoroutineStart.UNDISPATCHED) { pressScope.reset() }
            val down = awaitFirstDown().also { it.consume() }          // 消费 down
            if (onPress !== NoPressGesture) launchAwaitingReset(resetJob) { pressScope.onPress(down.position) }
            val up = waitForUpOrCancellation()
            if (up == null) launchAwaitingReset(resetJob) { pressScope.cancel() }   // 取消：ripple 退场
            else { up.consume(); launchAwaitingReset(resetJob) { pressScope.release() }; onTap?.invoke(up.position) }
        }
    }
}
```

要点：`clickable` 只消费 **第一个 down 和 最后的 up**，中间 move 不消费——这正是"列表里带 Button 还能滑动"的根本原因。

---

## 九、嵌套滚动 NestedScroll

### 9.1 协议四步（对齐 View 的 NestedScrolling）

```text
滚动开始前  父可以先分一杯羹：connection.onPreScroll(available, source)  -> 返回父已消耗量
自身滚动后  剩余给父二次处理：connection.onPostScroll(consumed, available, source) -> 返回父消耗量
惯性开始前  父优先：          suspend fun onPreFling(available: Velocity) : Velocity
惯性结束后  剩余给父：        suspend fun onPostFling(consumed, available) : Velocity（返回父消耗+剩余）
```

- `NestedScrollSource`：`Drag`（手指拖动）/ `Fling`（惯性）/ `UserInput` / `SideEffect`（如 `animateScrollTo` 触发的程序性滚动）。
- `Modifier.nestedScroll(connection, dispatcher = null)`（`androidx.compose.ui.input.nestedscroll`）：提供 connection 表示"我参与协作式分发"；提供 dispatcher 表示"父可以把 nested scroll 反向派发给我（子）"。
- 二者叠加后是链式结构：`NestedScrollNode` 挂在 LayoutNode 上，往上找出所有嵌套 connection 依次询问。

### 9.2 Modifier.nestedScroll 手写 Demo：可折叠 TopAppBar

```kotlin
@Composable
fun CollapsingToolbarScreen() {
    val toolbarHeightPx = with(LocalDensity.current) { 200.dp.toPx() }
    val toolbarOffset = remember { mutableFloatStateOf(0f) }   // 取值 [-toolbarHeightPx, 0]

    val connection = remember {
        object : NestedScrollConnection {
            override fun onPreScroll(available: Offset, source: NestedScrollSource): Offset {
                // 手指向下（available.y < 0 -> 内容下拉，toolbar 应该展开）
                val delta = available.y
                val old = toolbarOffset.floatValue
                val new = (old + delta).coerceIn(-toolbarHeightPx, 0f)
                val consumed = new - old
                toolbarOffset.floatValue = new
                // 返回父（此处即 toolbar）消费掉的量；返回 0 表示不参与
                return Offset(0f, consumed)
            }
            override suspend fun onPreFling(available: Velocity): Velocity {
                // 简单实现：把惯性也交给 maximize/minimize 动画处理
                return Velocity.Zero
            }
        }
    }

    Box(Modifier.fillMaxSize().nestedScroll(connection)) {                // 父：Modifier.nestedScroll
        LazyColumn(Modifier.fillMaxSize().padding(top = 200.dp)) { /* items */ }
        TopAppBarContainer(offsetPx = toolbarOffset.floatValue)           // 跟随折叠
    }
}
```

答题要点：**NestedScroll 解决的是"滚动量怎么分"，而 TouchEvent 三阶段解决的是"谁有权开始滚动"**——二者是互补而非替代关系。

### 9.3 与 View 体系互操作

- Compose 在 View 父容器里（CoordinatorLayout / ViewPager2 等实现了 `NestedScrollingParent3` 的布局）：用 `rememberNestedScrollInteropConnection(LocalView.current)` 搭配 `Modifier.nestedScroll(...)`。其内部 `NestedScrollInteropConnection` 同时扮演 `NestedScrollingChild3`（通过 `NestedScrollingChildHelper`），把 Compose 侧的滚动量向上派发给 View 父。
- 反过来 Compose 作为父、内部嵌套 `AndroidView` 承载可滚动 View：需要在 Compose 侧给 `Modifier.nestedScroll` 传自己的 `NestedScrollDispatcher`，或在 `AndroidView` 侧额外做桥接 —— 实操结论是：**双向互操作只有"合作式父布局"这一条路是官方支持的，非合作式父布局（如普通 ScrollView 包 ComposeView）仍需靠 `requestDisallowInterceptTouchEvent` 兜底**。

---

## 十、与 View 体系的互操作

### 10.1 ComposeView 与父 ViewGroup 的契约

```text
Activity#dispatchTouchEvent -> ...ViewGroup -> ComposeView -> AndroidComposeView#dispatchTouchEvent
                                                                   |
                       返回值 = ProcessResult.dispatchedToAPointerInputModifier
                       true  -> 事件在 Compose 内部被消费，父 ViewGroup 不再处理
                       false -> 该点没有任何 pointerInput node 处理过，按普通 View 继续冒泡
                       且其 anyMovementConsumed=true 时 -> parent.requestDisallowInterceptTouchEvent(true)
```

因此：

1. ComposeView 里若整屏幕没有任何 `clickable`/`scrollable`/`pointerInput`，触摸会"穿透"到父 View（这点常被误判为"Compose 总是吃掉事件"，其实是相反的）。
2. 一旦 Compose 侧真的消费了 move，ComposeView 会通过 `requestDisallowInterceptTouchEvent(true)` 告诉父级 ViewGroup 别再拦截——这是跨体系解决滑动冲突的关键抓手。

### 10.2 ACTION_CANCEL 的处理

`MotionEventAdapter#convertToPointerInputEvent` 遇到 `ACTION_CANCEL` / `ACTION_OUTSIDE` 直接返回 `null`，宿主随后调用 `PointerInputEventProcessor#processCancel()` → 所有被跟踪的节点 `dispatchCancel()` → 挂起的 `await*` 抛 `CancellationException` → detector 的 `onDragCancel` / press cancel 回调。

所以面试问"ACTION_CANCEL 在 Compose 里怎么表达"，标准答案是：**没有 ACTION_CANCEL 事件；它是一次 processCancel + 协程取消。**

### 10.3 AndroidView 与 `pointerInteropFilter`

- `AndroidView` 内部是通过内部的 `pointerInteropFilter(view: AndroidViewHolder)` 把 Compose 事件流还原成 MotionEvent 派给嵌入的真 View 的。
- 公开 API `Modifier.pointerInteropFilter { motionEvent -> ... }` 的官方定位可以直接背：*它就是为与使用 MotionEvent 的既有 View 代码互操作而存在的；优先用 `pointerInput`，只在互操作场景用它*。
- 它还提供了 `RequestDisallowInterceptTouchEvent` 回调，等价于 `ViewParent.requestDisallowInterceptTouchEvent`，可以在 Compose 侧主动压制上层 View 拦截。

### 10.4 常见坑清单

| 现象 | 根因 | 处置 |
| --- | --- | --- |
| ComposeView 放在 ScrollView 里，内部列表滑不动 | 父 View 的 touchSlop 先到达并且 Compose 侧还没消费 move，`disallowIntercept` 还没发出 | 把 Compose 侧改成 `Modifier.nestedScroll(rememberNestedScrollInteropConnection())`；或让父容器支持 NestedScrollingParent3 |
| ViewPager2 里放 ComposeView，横向滑动掉帧/丢手势 | 两个体系各自做 hit 决策，父 View 先拦截 | 同上；必要时在 Compose 侧判断方向后主动 `requestDisallowInterceptTouchEvent` |
| AndroidView 里的 WebView 里点击位置偏移 | 坐标系转换 + 内嵌 View 的 dispatch 时机 | 用 Compose 的 hitTest 语义对齐，必要时 `pointerInteropFilter` 手动转发 |
| `pointerInput` 里拿到了事件但 UI 不更新 | block 捕获了旧值且 key 没变 | 值放进 key，或 `rememberUpdatedState` |

---
## 十一、性能、稳定性与常见坑清单

| # | 坑 | 后果 | 正确做法 |
| --- | --- | --- | --- |
| 1 | `pointerInput` 里直接读 Composable 局部变量 | 协程不重启，永远读到旧值 | 变量进 key，或 `rememberUpdatedState` |
| 2 | `pointerInput(Unit)` 万事用 Unit | 依赖变化时手势不更新；或反过来无故重启 | 只把真正影响语义的值放进 key |
| 3 | 在 block 里 `launch` 长期协程 | 手势结束后协程还在跑，泄漏/错乱 | `coroutineScope { launch {} }` 并随手势取消 |
| 4 | 吞掉 `CancellationException` | `awaitEachGesture` 无法判断"被取消"，手势状态错乱 | 不要 `catch(CancellationException)` 后继续 await；要清理就 try/finally |
| 5 | 每个 pass 都 await（Initial+Main+Final 全挂） | 一次事件要唤醒协程多次，深树放大 | 只在必要时监听两趟（抢占用 Initial，裁定用 Final） |
| 6 | 在 pointerInput 里做重活（解析大图/IO） | AndroidUiDispatcher 主线程卡帧 | block 里只做轻量状态更新，重活丢给业务协程 + 状态回落 |
| 7 | 假设 `changes[0]` 就是按下那根手指 | 多指错位 | 保存 `awaitFirstDown()` 返回的 `id`，用 `changes.firstOrNull { it.id == myId }` |
| 8 | 忽略 `viewConfiguration` 差异 | 不同设备/输入源阈值不一致 | 用 `viewConfiguration.touchSlop` / `pointerSlop(pointerType)` |
| 9 | 手指移出边界不处理 | Composable 仍在接收事件，UI 错乱 | `isOutOfBounds(size, extendedTouchPadding)` 判定放弃 |
| 10 | 手写 detector 没处理 pointer 换手 | 主手指抬起后 drag 中断 | 用 `drag(pointerId)`/`horizontalDrag`，内部已换指 |
| 11 | 速度追踪只取首尾两帧 | 高速滑动速度偏小/抖动 | 用 `historical` 与官方 `VelocityTracker` |

测试建议（面试加分）：手势是可以用 `ComposeTestRule` 单测的，不必靠手摸：

```kotlin
composeTestRule.onNodeWithTag("canvas").performTouchInput {
    down(pointerId = 0, position = Offset(100f, 100f))
    moveTo(position = Offset(200f, 200f))
    up(pointerId = 0)
}
// 高级版：swipeUp() / pinch() / click() / doubleClick() / advanceEventTime()
```

---

## 十二、Demo 代码集（可直接粘贴到工程）

> 依赖：`androidx.compose.foundation:foundation`、`androidx.compose.ui:ui`。
> 统一 import 提示：`androidx.compose.ui.input.pointer.*`（`pointerInput` / `consume` / `positionChange` / `PointerEventPass` / `changedToUp`）与 `androidx.compose.foundation.gestures.*`（`awaitEachGesture` / `awaitFirstDown` / `awaitTouchSlopOrCancellation` / `drag` / `detect*`）。

### Demo 1：最小自定义 Tap（理解 down/up 消费与取消）

```kotlin
fun Modifier.tapOnly(onTap: (Offset) -> Unit) = pointerInput(Unit) {
    awaitEachGesture {
        val down = awaitFirstDown()
        down.consume()                                   // 吃掉 down，阻止上层做别的事
        val up = waitForUpOrCancellation()
        if (up != null) {
            up.consume()                                 // 吃掉最后的 up
            onTap(up.position)
        }                                                // else：被拖拽/出界 -> 静默取消
    }
}
```

### Demo 2：可拖动的卡片（touch slop 抢占 + 状态回落）

```kotlin
@Composable
fun DraggableCard() {
    var offset by remember { mutableStateOf(Offset.Zero) }
    Box(
        Modifier.offset { IntOffset(offset.x.roundToInt(), offset.y.roundToInt()) }
            .size(80.dp).background(Color.Red, RoundedCornerShape(8.dp))
            .pointerInput(Unit) {
                detectDragGestures(
                    onDragStart = { /* 可以发一次 haptic */ },
                    onDrag = { change, dragAmount ->
                        change.consume()                 // 关键：告诉外层这是拖拽
                        offset = offset + dragAmount
                    },
                    onDragCancel = { offset = Offset.Zero },
                )
            }
    )
}
```

等价的手写版本（`awaitTouchSlopOrCancellation` + `drag`），面试时手写这个更体现功底：

```kotlin
fun Modifier.dragByHand(onDrag: (Offset) -> Unit) = pointerInput(Unit) {
    awaitEachGesture {
        val down = awaitFirstDown(requireUnconsumed = false)
        val slopChange = awaitTouchSlopOrCancellation(down.id) { change, _ -> change.consume() }
        if (slopChange != null) {
            drag(down.id) { change ->
                change.consume()
                onDrag(change.positionChange())
            }
        }
    }
}
```

### Demo 3：父容器多指缩放，压制内部 item 的点击

核心技巧：把 await 全改成 `PointerEventPass.Initial`，并在多指时直接 `consume()`。

```kotlin
@Composable
fun ZoomableBoard(content: @Composable () -> Unit) {
    var scale by remember { mutableFloatStateOf(1f) }
    Box(
        Modifier
            .fillMaxSize()
            .pointerInput(Unit) {
                detectTransformGesturesWithInitialPass(
                    shouldIntercept = { changes -> changes.size > 1 },
                    onGesture = { zoom -> scale = (scale * zoom).coerceIn(0.5f, 5f) }
                )
            },
        contentAlignment = Alignment.Center
    ) {
        Box(Modifier.graphicsLayer { scaleX = scale; scaleY = scale }) { content() }
    }
}

private suspend fun PointerInputScope.detectTransformGesturesWithInitialPass(
    shouldIntercept: (List<PointerInputChange>) -> Boolean,
    onGesture: (Float) -> Unit,
) {
    awaitEachGesture {
        val down = awaitFirstDown(pass = PointerEventPass.Initial, requireUnconsumed = false)
        do {
            val event = awaitPointerEvent(PointerEventPass.Initial)
            // 多指场景直接吃掉，子 layout 的 clickable 不会再看到未消费的 change
            if (shouldIntercept(event.changes)) {
                event.changes.forEach { it.consume() }
                onGesture(event.calculateZoom())
            }
        } while (event.changes.any { it.pressed })
        down.consume()
    }
}
```

### Demo 4：tap / 双击 / 长按一网打尽

```kotlin
Box(
    Modifier.size(120.dp).background(Color.Cyan)
        .pointerInput(Unit) {
            detectTapGestures(
                onDoubleTap = { toast("double tap @ $it") },
                onLongPress = { toast("long press @ $it") },
                onPress = { _ ->
                    // false 表示压按过程中被别的手势（如父容器滚动）抢走，ripple/按压态要在这里收尾
                    val released = tryAwaitRelease()
                    Log.d("gesture", "press done, released=$released")
                },
                onTap = { toast("tap @ $it") },
            )
        }
)
```

注意 KDoc 原话：*第一个 down 与最后的 up 会被消费；长按被识别之后的所有 change 也会被消费*——所以 `detectTapGestures` 能和同链上的其他 `pointerInput`（如 `draggable`）协同竞争，但它会"吃掉" down/up，同一区域再叠 `clickable` 时后者基本拿不到。

### Demo 5：自己写一个方向识别（类 ViewPager 简化版）

```kotlin
fun Modifier.consumeHorizontalSwipe(onSwipe: (Float) -> Unit) = pointerInput(Unit) {
    awaitEachGesture {
        val down = awaitFirstDown(requireUnconsumed = false)
        val slopChange = awaitTouchSlopOrCancellation(down.id) { change, _ ->
            if (abs(change.positionChange().x) > abs(change.positionChange().y)) change.consume()
        }
        if (slopChange != null) {
            horizontalDrag(down.id) { change -> onSwipe(change.positionChange().x) }
        }
    }
}
```

### Demo 6：Compose 与 View 互操作（`pointerInteropFilter`）

```kotlin
AndroidView(factory = { ctx -> WebView(ctx).apply { loadUrl("https://example.com") } })

// 需要拿到原始 MotionEvent 与既有 View 代码互操作时：
Box(
    Modifier.fillMaxSize().pointerInteropFilter { event ->
        when (event.actionMasked) {
            MotionEvent.ACTION_DOWN -> { /* ... */ true }
            MotionEvent.ACTION_MOVE -> true
            MotionEvent.ACTION_UP -> { /* ... */ true }
            else -> false
        }
    }
)
```

官方原话意思：*优先用 `pointerInput`，`pointerInteropFilter` 是为必须消费 MotionEvent 的既有 View 代码准备的互操作开关。* 注意它还暴露 `RequestDisallowInterceptTouchEvent`，等价于 `ViewParent.requestDisallowInterceptTouchEvent`。

### Demo 7：给手势加 Unit Test

```kotlin
@Test
fun dragCard_changesOffset() {
    composeTestRule.setContent { DraggableCard() }
    composeTestRule.onNodeWithTag("card").performTouchInput {
        down(Offset(50f, 50f))
        moveBy(Offset(60f, 0f))
        up()
    }
    // 断言 UI 状态
}
```

---

## 十三、面试 Q&A（40 题）

> 每题给"标准答案骨架"，口述时按 3~5 句展开即可。

**Q1. Compose 的触摸事件从哪里进入框架？**
经典的：InputDispatcher → ViewRootImpl → DecorView → ... → ComposeView → `AndroidComposeView#dispatchTouchEvent`；这里是 View 世界与 Compose 世界唯一的桥。

**Q2. `AndroidComposeView#dispatchTouchEvent` 的返回值怎么定？**
由 `PointerInputEventProcessor#process` 返回的 `ProcessResult.dispatchedToAPointerInputModifier` 决定；命中链上至少有 1 个 pointerInput node 则为 true，否则 false（事件继续向父 View 冒泡）。

**Q3. Compose 有 `onInterceptTouchEvent` 吗？**
没有。父容器抢占在语义上靠 `PointerEventPass.Initial` 阶段消费来表达；对外仍用 `requestDisallowInterceptTouchEvent` 影响 View 侧父容器。

**Q4. Initial / Main / Final 的方向分别是？**
Initial：祖先→叶子（隧道，父可抢占）；Main：叶子→祖先（冒泡，默认，绝大多数手势在此处理，叶子优先）；Final：祖先→叶子（再看一遍消费结果）。

**Q5. 为什么 consume 之后事件还会到达子节点？**
因为 consume 只是在 `PointerInputChange` 上打标记，分发链路无条件走完三趟。这套"自律式"设计的好处是父可以在 Final pass 看到子的处理结果，代价是所有自定义 detector 必须自己检查 `isConsumed`。

**Q6. hitTest 什么时候做？**
只在 `changedToDownIgnoreConsumed()`（新按下）或 hover 时调用 `LayoutNode#hitTest`，结果缓存到 `HitPathTracker`。后续 MOVE/UP 复用命中链。

**Q7. 手指按下后移出 Composable，它还会收到事件吗？**
会。命中链在 DOWN 时固化。所以 detector 必须显式判断 `isOutOfBounds(size, extendedTouchPadding)` 才会放弃，`detectTapGestures` 也确实是这么做的。

**Q8. 反过来手指移入新的 Composable 会怎样？**
触摸场景不会触发新的命中，新 Composable 拿不到；hover（鼠标）场景每帧重新 hitTest 才会走 Enter/Exit。

**Q9. 同层两个重叠 Box 谁先拿事件？**
后绘制的（写在后面的）在上层先命中；可用 `Modifier.zIndex()` 改变绘制顺序来改变优先级。

**Q10. 同一个 Modifier 链上两个 pointerInput 谁先？**
`dispatchForKind(Nodes.PointerInput)` 沿 Modifier 链自 head 向 child 遍历，所以**书写靠前（左侧）的先收到**，三个 pass 皆是如此。

**Q11. `pointerInput` 为什么必须带 key？**
key 标识 modifier 的身份；`pointerInput(block)` 无 key 版本是 `DeprecationLevel.ERROR`（编译失败）。key 变化时原协程被取消，重新执行新 block。

**Q12. key 变化到底做了什么？**
`ModifierNodeElement#update` → `SuspendingPointerInputModifierNodeImpl#update()` 比较 key → `resetPointerInputHandler()` → `pointerInputJob.cancel(PointerInputResetException())`。协程懒启动，下次事件到来时才重启。

**Q13. 协程什么时候起来？**
第一次有事件分发到该 node 时才 `launch`（源码注释明确写了 lazily when the first event is fired），不是组合时就起来。

**Q14. 除了 key，还有什么会重启 handler？**
`LocalDensity` / `ViewConfiguration` 变化，以及 node detach。旧实现里靠 key (`composed`) 兜底，现在是 `onDensityChange`/`onViewConfigurationChange` 手动 reset。

**Q15. `forEachGesture` 与 `awaitEachGesture` 的区别？**
前者每轮手势各自开 `awaitPointerEventScope`，两轮之间会丢事件，已于 foundation 1.4 废弃；后者整个循环在同一个 `awaitPointerEventScope` 内，不丢事件，代价是 block 不能调用任意挂起函数。

**Q16. `awaitEachGesture` 里能不能做网络请求？**
不能直接在 block 里调（block 的 receiver 是 `AwaitPointerEventScope`，且 `awaitEachGesture` 要求事件不被长时间挂起才能做到"不丢事件"）。要异步就 `coroutineScope { launch { ... } }`，或把手势结果写进状态、由外层 `LaunchedEffect` 处理。

**Q17. `awaitPointerEvent` 是同步返回的吗？**
是。在限制挂起作用域里同步 resume，因此可以在下一个 pass 之前修改 consume 状态——这也是 detector 内部"判断→consume→再 await Final 复审"成立的前提。

**Q18. `touchSlop` 从哪来？**
`ViewConfiguration.touchSlop`（可用 `LocalViewConfiguration` 替换或自定义）；新 API 还有 `viewConfiguration.pointerSlop(pointerType)` 区分输入源。

**Q19. `clickable` 消费了哪些东西？**
内部 `detectTapAndPress` 只消费第一个 down 和最后一个 up；中间的 move 不消费——这也是列表能滑动的原因。

**Q20. 列表里点 item 时列表滑动了，为什么点击不误触发？**
`waitForUpOrCancellation` 在 Main 或 Final 看到任一 change `isConsumed`（scroll 已消费位移）就返回 null，tap 流程走 cancel。

**Q21. Button 的 ripple 为什么会在父容器开始滚动时消失？**
父容器消费了 move 后，按钮的 press 协程在 Final pass 读到已消费 → `pressScope.cancel()` → ripple 退场。这正是 Final pass 存在的意义。

**Q22. 怎么让父容器优先，超过阈值后子 item 不再响应点击？**
父用 `awaitFirstDown(pass = Initial, requireUnconsumed = false)` + `awaitTouchSlopOrCancellation(id){ it.consume() }`，在 Initial 阶段消费；子在 Main 看到已消费自动放弃。

**Q23. 为什么自定义 drag 常用 `requireUnconsumed = false`？**
让 drag 能和 `clickable`/`Button` 共存：即使 down 已被别人消费，drag 仍开始扫描 slop。缺陷是不会因为子已消费 down 而让位，所以要靠 slop 之后的 `isConsumed` 检查来兜。

**Q24. `PointerId` 等于 Android 的 pointerId 吗？**
不等于。`MotionEventAdapter` 维护 `motionEventToComposePointerIdMap` 做重映射，Compose 侧拿到的是内部重新编号的结果，业务代码永远用 `PointerId` 比较，而不是原始 developer id。

**Q25. `historical` 有什么用？**
一次 MOVE 可能合并了多帧；`historical` 里是中间点，速度追踪（VelocityTracker）要靠它才准，只取首尾两点会低估速度。

**Q26. Compose 怎么处理 ACTION_CANCEL？**
`MotionEventAdapter` 遇到 CANCEL/OUTSIDE 直接返回 null（同时清理映射），宿主转调 `processCancel()` → 各节点 `dispatchCancel()` → 挂起的 `await*` 抛 `CancellationException` → `onDragCancel` / press cancel。**Compose 里没有 ACTION_CANCEL 事件对象**。

**Q27. 能不能 catch `CancellationException`？**
不要。`awaitEachGesture` 依赖它判断手势是否被外部/他人取消；要清理请用 `try/finally`，或者只在最外层（自己的协程）把它当正常退出处理。

**Q28. `requestDisallowInterceptTouchEvent` 由谁调用？**
`AndroidComposeView`：当 `ProcessResult.anyMovementConsumed == true`（move 位移被 Compose 侧消费）时对 `parent` 调用，防止 View 侧父容器再拦截。

**Q29. NestedScroll 的四步是什么？**
`onPreScroll(available, source)` → 父先消耗；自身滚动 → `onPostScroll(consumed, available, source)` → 父消耗剩余；惯性：`onPreFling(available)` → `onPostFling(consumed, available)`。

**Q30. `NestedScrollDispatcher` 干嘛用？**
用于"父 → 子"方向的反向派发：`Modifier.nestedScroll(connection, dispatcher)` 中传入 dispatcher 后，父可以把 nested scroll 反向分发给子树（例如 ViewPager 中的子 page 需要被父询问时要它先消耗多少）。

**Q31. NestedScroll 和三阶段 pass 谁管谁？**
分工：三阶段决定"谁有权开始滚动"（抢占），NestedScroll 决定"滚动量怎么在父子间分配"。二者互补。

**Q32. ComposeView 放进 CoordinatorLayout 怎么协作？**
`Modifier.nestedScroll(rememberNestedScrollInteropConnection())`，内部 `NestedScrollInteropConnection` 通过 `NestedScrollingChildHelper` 扮演 `NestedScrollingChild3`，把 Compose 滚动量交给实现了 `NestedScrollingParent3` 的 View 父；只覆盖"合作式父布局"场景。

**Q33. Compose 作为父、内部 `AndroidView` 承载可滚动 View 的反向互操作怎么办？**
官方推荐的是 NestedScroll interop + `NestedScrollDispatcher`；非合作式父布局只能靠 `requestDisallowInterceptTouchEvent` 兜底，别指望串行体系能自动协同。

**Q34. 触摸目标小于 48dp 怎么办？**
`ViewConfiguration.minimumTouchTargetSize` 与 `extendedTouchPadding` 会把外扩 pad 算入命中；回调 `Offset` 可能超出自身 bounds（甚至为负），写逻辑时要能处理。

**Q35. 为什么 pointerInput 里读到的 Composable 状态是旧的？**
block 在第一次组合时被捕获，协程不会因快照变化重启。要么把依赖作为 key（重启协程），要么用 `rememberUpdatedState` 拿到最新引用。

**Q36. 在 pointerInput 里做动画可行吗？**
可以用，但不要混写：`pointerInput` 的 await 只负责输入语义，动画交给独立的 `Animatable` / `LaunchedEffect` 驱动（`Animatable.animateTo` 本身也提供 suspend 与非挂起两种用法）。混写的典型坑是动画协程与 await 争抢同一拨事件，导致状态抖动且难以取消。

**Q37. 手势怎么单测？**
`performTouchInput { down()/moveBy()/moveTo()/up()/cancel()/pinch()/swipe()/advanceEventTime() }`，配合 `SemanticsNodeInteraction`；先用 `Modifier.testTag("...")` 标记触摸目标即可定位。

**Q38. 性能上最该注意什么？**
避免在一个 node 上同时挂 Initial+Main+Final 三个 await（每次事件要唤醒多次）；避免在 pointerInput 里做重活；避免在深树上叠过多 pointerInput node（每个都会进 HitPathTracker）。

**Q39. Compose 的手势竞争和 Flutter 的 GestureArena 有什么区别？**
Flutter 用"竞技场"一次性决出 winner 后只回调 winner；Compose 是"三趟遍历 + consume 标记"，每个订阅者在自己的订阅点上都能看到最新消费状态，自行决定是否放弃。Compose 更灵活（父可事后观察），但要求开发者遵守消费约定。

**Q40. 一句话总结 Compose 触摸体系？**
事件从 AndroidComposeView 进入 → 转 PointerInputEvent → 差分出 PointerInputChange → DOWN 时做一次 hitTest 并把命中链缓存进 HitPathTracker → 每帧按 Initial（下）/Main（上）/Final（下）三趟分发 → 每个 pointerInput node 的挂起协程被恢复 → 谁 `(consume)` 谁就"说话"，其他人看到标记主动回避 → 返回结果决定要不要对 View 父容器 `requestDisallowInterceptTouchEvent`。

---

## 十四、版本演进与 API 废弃对照表

| API | 引入版本 | 现状 | 迁移去向 |
| --- | --- | --- | --- |
| `Modifier.pointerInput(key) {}` | 1.0 | 现役（推荐） | - |
| `Modifier.pointerInput { }`（无 key） | 1.0 | `DeprecationLevel.ERROR` | 必须传 key |
| `tapGestureFilter` / `doubleTapGestureFilter` / `longPressGestureFilter` / `dragGestureFilter` 等早期 API | 1.0 | 已废弃/移除 | `pointerInput` + `detectTapGestures` / `detectDragGestures` |
| `ConsumedData`、`consumePositionChange()`、`consumeDownChange()`、`positionChangeConsumed()`、`downChangeConsumed()` | Added 1.0.0，**Deprecated 1.2.0** | 废弃 | `PointerInputChange.isConsumed` / `consume()` |
| `forEachGesture` | Added 1.0.0，**Deprecated 1.4.0** | 废弃 | `awaitEachGesture` |
| `awaitPointerSlopOrCancellation`（旧名） | 1.x | 已改名 | `awaitTouchSlopOrCancellation(pointerId) { change, over -> }` |
| `Modifier.swipeable` | 1.x | 已废弃 | `anchoredDraggable` + `AnchoredDraggableState` |
| `rememberNestedScrollInterop()`（早期写法） | 早期 | 已更名 | `rememberNestedScrollInteropConnection(LocalView.current)` |
| `detectDragGestures(orientationLock, shouldAwaitTouchSlop, ...)` 新重载 | 近期（ExperimentalFoundationApi） | 新增能力 | 方向锁 / 跳过 slop 识别 |
| `SuspendingPointerInputModifierNode`（公开）+ `PointerInputEventHandler` fun interface | 近期 | 新增，用于自定义 Node | 允许不用 `Modifier.pointerInput` 也能写自带 pointer input 的 Modifier.Node |
| `ViewConfiguration.pointerSlop(pointerType)`、`pointerInputNode.interceptOutOfBoundsChildEvents` | 近期 | 新增 | 按输入源区分阈值 / 控制越界子元素事件 |

> 说明：带具体版本号的以 androidx release notes 为准；某些 API（尤其 `awaitTouchSlopOrCancellation`、`anchoredDraggable`）跨越多个 alpha/beta 版本才稳定，面试时回答"现用名 / 迁移方向"比死抠版本号更重要。

---

## 十五、一分钟速记卡

```text
入口      AndroidComposeView#dispatchTouchEvent -> MotionEventAdapter -> PointerInputEventProcessor
Inside    PointerInputChange = 增量差分（含 previous）
命中      DOWN 时 hitTest 一次 -> HitPathTracker 缓存命中链；MOVE/UP 复用（所以会"移出了还发"）
三趟      Initial 下 / Main 上（默认，叶子优先）/ Final 下（看别人吃没吃）
自律      consume() 不拦分发 -> 别人用 isConsumed 自查 -> requireUnconsumed 控制起跑
协程      pointerInput(key){ } 懒启动；key/density/viewConfig 变化 -> PointerInputResetException 取消重启
循环      awaitEachGesture > forEachGesture（后者会丢事件，1.4 废弃）
slop      awaitTouchSlopOrCancellation 是抢占分水岭：过了就 consume，子 view 自动退场
滚动      NestedScroll 管"滚动量分配"，三趟管制"谁先开始"
对外      ProcessResult.dispatchedToAPointerInputModifier -> View 的返回值
          anyMovementConsumed -> parent.requestDisallowInterceptTouchEvent(true)
取消      没有 ACTION_CANCEL -> processCancel() -> CancellationException
```
