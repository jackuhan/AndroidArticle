# 31-Compose布局性能面试宝典

> 源码基线：`androidx/androidx@androidx-main`（滚动分支，与线上稳定版本有差异，版本项见第十四章）。
> 取证文件：`LayoutNode.kt`、`MeasureAndLayoutDelegate.kt`、`MeasurePassDelegate.kt`、`LayoutNodeLayoutDelegate.kt`、`NodeCoordinator.kt`、`LayoutModifierNodeCoordinator.kt`、`NodeChain.kt`、`ModifierNodeElement.kt`、`IntrinsicsPolicy.kt`、`SubcomposeLayout.kt`、`Composer.kt`、`RecomposeScopeImpl.kt`、`DrawModifier.kt`、`LazyDsl.kt`、`LazyListPrefetchStrategy.kt`、`DepthSortedSet.kt`、`ComposeRuntimeFlags.kt`。

---

## 一、总览：一帧里钱花在哪

### 1.1 三阶段流水线（纯文本图）

```text
                一帧预算：60Hz = 16.67ms / 120Hz = 8.33ms
┌─────────────────────────────────────────────────────────────────────┐
│ 1. Composition（重组）                                               │
│    触发：State 写入 → Snapshot 通知 → RecomposeScopeImpl.invalidate   │
│    耗时点：可组合函数重跑次数 × 单次执行成本                          │
│    产出：SlotTable 变更 → LayoutNode 树 / Modifier.Node 链更新         │
└───────────────────────────────┬─────────────────────────────────────┘
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 2. Layout（测量 + 摆放）  MeasureAndLayoutDelegate                    │
│    2.1 Measure：父传 Constraints 下 → 子回传 size 上（单趟，不可再测） │
│    2.2 Placement：子相对父落位（可只 placement 不 measure）           │
│    调度器：relayoutNodes = DepthSortedSet（按 depth 排序，父先于子）   │
│    耗时点：被 remeasure 的 LayoutNode 数 × 每个节点的 MeasurePolicy   │
└───────────────────────────────┬─────────────────────────────────────┘
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 3. Drawing                                                           │
│    NodeCoordinator.draw → Canvas/DisplayList → RenderThread → GPU     │
│    耗时点：绘制指令条数、层（Layer）数量、过度绘制（overdraw）         │
└─────────────────────────────────────────────────────────────────────┘
```

**性能账本只有三本**：重组次数（阶段1）、被重新测量的节点数（阶段2）、绘制指令与层数（阶段3）。一切优化手段都可以归到这三本账里的某一本，答面试时先定位"这属于哪本账"，再给手段，结构性最强。

### 1.2 关键类对照表（源码定位）

| 类 / 接口 | 模块路径 | 承担的性能职责 |
| --- | --- | --- |
| `Composer` | `runtime/.../runtime/Composer.kt` | 重组执行器，`changed()` / `skipCurrentGroup()` / `skipToGroupEnd()` 是"跳过重组"的入口 |
| `RecomposeScopeImpl` | `runtime/.../runtime/RecomposeScopeImpl.kt` | 一个 restart group 对应一个作用域，`invalidate()` 决定谁被重跑 |
| `Snapshot` / `SnapshotState` | `runtime/.../runtime/snapshots/` | 状态写入 → 精确通知订阅者，是重组范围收敛的根 |
| `LayoutNode` | `ui/.../node/LayoutNode.kt` | UI 树节点，`LayoutState` 状态机、`requestRemeasure()` |
| `MeasureAndLayoutDelegate` | `ui/.../node/MeasureAndLayoutDelegate.kt` | Owner 级的测量/摆放调度中枢，持有 `relayoutNodes` |
| `DepthSortedSet` | `ui/.../node/DepthSortedSet.kt` | `SortedSet(DepthComparator)`，按 `LayoutNode.depth` 排序，保证父先于子 |
| `MeasurePassDelegate` | `ui/.../node/MeasurePassDelegate.kt` | 单节点的 `measure()` / `remeasure()`，短路判断在这里 |
| `NodeCoordinator` / `LayoutModifierNodeCoordinator` / `InnerNodeCoordinator` | `ui/.../node/` | 每个 LayoutModifier 包一层 Coordinator，形成"测量链" |
| `NodeChain` | `ui/.../node/NodeChain.kt` | Modifier 链 → Node 链的 diff 与自动失效（`autoInvalidate*`） |
| `ModifierNodeElement` | `ui/.../node/ModifierNodeElement.kt` | `create()` / `update()` / `equals()`，决定是否复用已有 Node |
| `IntrinsicsPolicy` | `ui/.../node/IntrinsicsPolicy.kt` | 固有特性测量，`measurePolicyState` 是 `mutableStateOf` |
| `SubcomposeLayoutState` / `LayoutNodeSubcompositionsState` | `ui/.../layout/SubcomposeLayout.kt` | 测量期子组合，`slotIdToNode`、`precomposeMap` |
| `LazyListPrefetchStrategy` | `foundation/.../lazy/LazyListPrefetchStrategy.kt` | 列表预取，`onScroll` / `onVisibleItemsUpdated` |
| `ComposeRuntimeFlags` | `runtime/.../runtime/ComposeRuntimeFlags.kt` | `isLinkBufferComposerEnabled`（新 SlotTable，默认关闭） |

### 1.3 一句话总纲

> Compose 布局性能 = **让重组作用域尽可能小 + 让被 remeasure 的节点尽可能少 + 让绘制可缓存**。
> 源码层面的三个支点分别是：`Composer.changed()` 的跳过判断、`MeasurePassDelegate.remeasure()` 的短路判断、`CacheDrawScope` 的绘制结果缓存。

---

## 二、View 体系 vs Compose 对比（迁移视角最加分）

| 维度 | View 体系 | Compose |
| --- | --- | --- |
| 树结构 | `ViewGroup/View` 双树 + `LayoutParams` | `LayoutNode` 单树 + `Modifier.Node` 链（Modifier 不再是"包装 View"，而是挂在 NodeChain 上） |
| 测量协议 | `measure(wSpec, hSpec)` + `MeasureSpec`（EXACTLY/AT_MOST/UNSPECIFIED） | `MeasureScope.measure(measurables, constraints)` + `Constraints(minW/maxW/minH/maxH)`，min 与 max 分离，表达力更强 |
| 多趟测量 | 允许（常见 2 趟，复杂布局更多），复杂度可能退化 | **每个 child 只能测量一次**，重复测量同一 `Measurable` 会抛异常；需要多趟时显式用 Intrinsics 或 `SubcomposeLayout` |
| 嵌套成本 | 每层 `ViewGroup` 都参与测量 + 可能触发多趟，深嵌套代价高 | 嵌套同样有成本（每个 Layout 一个 LayoutNode + 一层 Coordinator），但因为"单趟"约束，复杂度可控；官方仍建议减少无意义嵌套 |
| 状态驱动 | `invalidate()` / `requestLayout()` 手动粒度粗 | 状态读取精确到字段级，只有读到变化状态的 `RecomposeScope` 会重跑 |
| 摆放 | `layout(l,t,r,b)` | `Placeable.placeRelative(x,y)` / `place()`，摆放可独立于测量失效（`layoutPending` vs `measurePending`） |
| 复用 | `RecyclerView` 独立体系 | `LazyLayout`（底层 `SubcomposeLayout`），靠 `key` + `contentType` 决定复用槽位 |
| 失效粒度 | `invalidate`（画）/ `requestLayout`（量）两级 | 合成/测量/摆放/绘制四级，可单独失效（`invalidateDraw` / `requestRemeasure` / `invalidatePlacement`） |
| 典型坑 | 嵌套 `RelativeLayout` 指数级测量 | `BoxWithConstraints`（SubcomposeLayout）把组合推迟到测量期；`Modifier` 顺序导致意外重测量 |

---

## 三、核心类型与方法速查

### 3.1 Constraints（测量输入）

| 成员 | 含义 | 性能相关 |
| --- | --- | --- |
| `minWidth` / `maxWidth` / `minHeight` / `maxHeight` | 约束区间（px，Int） | 父给子的全部信息，子必须在此区间内自选尺寸 |
| `Constraints.fixed(w,h)` | 固定尺寸 | min == max，子节点测量最省，**列表里优先给固定高度** |
| `hasBoundedWidth` / `hasBoundedHeight` | 是否有上界 | `max == Infinity` 时子节点可能"想要多大就多大"，易触发昂贵的 wrap_content 计算 |
| `isZero` | 是否退化为零 | 用于提前返回零尺寸，跳过子节点测量 |
| `copy(...)` / `offset(...)` / `constrain(...)` | 派生新约束 | 廉价对象，`copy` 不会触发任何失效 |

### 3.2 LayoutNode 状态机（读源码的钥匙）

`LayoutNode.LayoutState`（`LayoutNode.kt`）：

| 状态 | 含义 |
| --- | --- |
| `Measuring` | 正在测量，此时再请求测量会被合并成"测量待处理" |
| `LookaheadMeasuring` | 正在 lookahead 测量（在 `LookaheadScope` 内） |
| `LayingOut` | 正在摆放 |
| `LookaheadLayingOut` | 正在 lookahead 摆放 |
| `Idle` | 空闲；是否真的要做事，取决于 `measurePending` / `layoutPending` 两个 flag |

配套两个 flag 必须分清：**`measurePending` = 需要重新测量；`layoutPending` = 只需要重新摆放**（位置变了但尺寸没变）。优化摆放（例如用 `offset` 代替 `padding`）本质就是把 `measurePending` 降级成 `layoutPending`。

### 3.3 失效 API 对照

| API | 失效范围 | 典型用法 |
| --- | --- | --- |
| `Modifier.invalidateDraw` / `Node.invalidateDraw()` | 仅重绘 | 自定义 DrawModifier 颜色变化 |
| `Node.invalidatePlacement()` | 仅重新摆放 | 只改位置不改尺寸 |
| `Node.invalidateMeasurement()` / `requestRemeasure()` | 重新测量 + 摆放 | 尺寸相关参数变化 |
| `Node.invalidateSemantics()` | 语义树 | 无障碍属性变化 |
| `derivedStateOf { }` | 无直接失效，控制下游重组次数 | 高频输入降频 |

---

## 四、阶段一：重组（Composition）性能

### 4.1 重组作用域是怎么划出来的

编译器为每个**可重启（restartable）**的可组合函数生成一个 restart group，运行时对应一个 `RecomposeScopeImpl`（`RecomposeScopeImpl.kt`：由 `Composer.startRestartGroup` 创建，带 `anchor` 指向 SlotTable 中的位置）。当函数体内读取的 `State` 变化时，Compose 只把**读到了那个 State 的作用域**标脏。

```text
父 Composable（restart group A）
 ├─ Text(...)            ← 读了 stateA → A 脏 → Text 重跑
 └─ 子 Composable（restart group B）  ← 没读 stateA → B 整块跳过
```

**第一性优化：把状态读取下推到真正需要它的那个最小的子节点**，这样脏的是叶子而不是整棵子树。这就是官方文档说的 "defer reads as long as possible"。

### 4.2 跳过重组的判定（`Composer` 侧）

编译器生成的伪代码形状：

```kotlin
fun Foo(a: Int, b: String, $composer: Composer) {
    $composer.startRestartGroup(key)
    val $dirty = 0
    if ($composer.changed(a) or $composer.changed(b) or $composer.skipping.not()) {
        // 真正执行函数体
    } else {
        $composer.skipToGroupEnd()   // 整个 group 跳过，SlotTable 指针直接推到末尾
    }
    $composer.endRestartGroup()
}
```

要点：

1. `Composer.changed(value)`（`Composer.kt`）逐个参数比较，全部未变且当前作用域未被标脏 → 走 `skipCurrentGroup()` / `skipToGroupEnd()`；
2. 跳过是**以 group 为单位**的，粒度由"函数边界"决定 —— 所以拆小函数不只是可读性，也是性能；
3. 跳过的代价是**保留旧的 SlotTable 内容**，即记住的值不重算 —— 这也是为什么必须把能变的东西放进 `State` 而不是普通变量。

### 4.3 稳定性（Stability）与 Strong Skipping

| 类型 | 编译器判定 | 比较方式 |
| --- | --- | --- |
| 稳定（Stable） | 全部 `val` 且类型稳定（原始类型、`String`、函数类型、被 `@Stable`/`@Immutable` 标注或被编译模块推断为稳定） | `Object.equals()` |
| 不稳定（Unstable） | 有 `var`、含 `List`/`Set`/`Map` 接口等无法证明不可变的类型 | 默认策略下**不可跳过**，必然重组 |

**Strong Skipping（强跳过）**：从 **Kotlin 2.0.20** 起默认启用（`composeCompiler { enableStrongSkippingMode = true }` 用于更早版本）。它做两件事：

1. 所有**可重启**的可组合函数都变成可跳过（即使参数不稳定），不稳定参数改用**实例相等 `===`** 比较，稳定参数仍用 `equals()`；
2. 捕获了不稳定值的 lambda 会被自动 `remember`。

推论（面试高频）：

- 强跳过下，**`List` 传的是同一引用就能跳过**；反而盲目换成 `ImmutableList` 或加 `@Immutable` 会退化成逐元素 `equals()`，对大列表/懒列表可能比直接重组还慢；
- 想退回"可重启但不可跳过"，用 `@NonSkippableComposable`；
- 想让一个函数完全不参与重组调度（inline 类小组件），用 `@NonRestartableComposable`。

### 4.4 降频与收敛

| 手段 | 作用 | 典型场景 |
| --- | --- | --- |
| `derivedStateOf { }` | 多路输入 → 单个布尔/值，只有结果变化才通知下游 | 列表滚动位置 → "是否显示回到顶部按钮" |
| `remember(key) { }` | 跨重组复用计算结果 | 昂贵的对象构造（如 `Shader`、`Paint`） |
| `rememberUpdatedState` | 让副作用读最新值但不重启副作用 | `LaunchedEffect(Unit)` 里读变化的回调 |
| `snapshotFlow { }` | State → Flow，可 `debounce`/`distinctUntilChanged` | 搜索框输入 |
| `SideEffect(key1 = ...)` | 一次性副作用带 key（1.12 新增，见第十四章） | 埋点，替代 `LaunchedEffect(Unit)` |

**面试易错点**：`derivedStateOf` 只适合"结果变化次数 << 输入变化次数"的场景；如果每次输入都导致输出变化，它只是多了一层计算开销。

---

## 五、阶段二：Layout（测量 + 摆放）

### 5.1 谁在调度：`MeasureAndLayoutDelegate`

```text
LayoutNode.requestRemeasure()
   └─▶ Owner.onRequestMeasure(layoutNode, ...)
         └─▶ MeasureAndLayoutDelegate.requestRemeasure(...)
               └─▶ relayoutNodes.add(layoutNode, Invalidation.Measurement)
                     relayoutNodes = DepthSortedSetsForDifferentPasses(TreeSet + DepthComparator)

下一帧：
AndroidComposeView.measureAndLayout()
   └─▶ MeasureAndLayoutDelegate.measureAndLayout()
         └─▶ performMeasureAndLayout(fullPass = true) {
                relayoutNodes.popEach { node, affectsLookahead, relayoutNeeded ->
                     remeasureAndRelayoutIfNeeded(node) 或 remeasureIfNeeded(node)
                }
             }
```

两个关键性质：

1. **只有被标脏的节点会被访问**，不需要全树遍历；
2. **按 `depth` 升序处理**（`DepthSortedSet` 显式用 `DepthComparator` 比较 `a.depth`），保证父节点先于子节点测量，子节点拿到父的约束后不会二次返工。

### 5.2 短路条件（本题最重要的源码结论）

`MeasurePassDelegate.remeasure(constraints)`（源码）：

```kotlin
fun remeasure(constraints: Constraints): Boolean {
    ...
    if (layoutNode.measurePending || measurementConstraints != constraints) {
        // 真的测量：clearSubtreeIntrinsicsUsage → performMeasure(constraints) → 比较 size 是否变
        measurementConstraints = constraints
        performMeasure(constraints)
        ...
        return sizeChanged
    } else {
        // 不重测，但要保证子树状态一致
        ...
        return false
    }
}
```

**结论**：一个节点被重新测量，当且仅当

```text
(有人显式 requestRemeasure)  OR  (父给的 Constraints 和上次不一样)
```

所以两个直接可执行的优化：

- **让 Constraints 稳定**：列表里给 `item` 固定高度（`Modifier.height(64.dp)`）或给父容器固定尺寸，滚动时子节点约束不变 → 整棵子树被短路；
- **别乱触发 requestRemeasure**：Modifier 变化、`Modifier.layout{}` 内读取会变的状态、尺寸动画，都会让它为 true。

### 5.3 测量与摆放可以分开失效

| 场景 | 失效等级 | 代价 |
| --- | --- | --- |
| 改变 `Modifier.size` / 内容尺寸 | measure + layout | 最贵 |
| 改变 `Modifier.offset`（相对位移） | 仅 placement | 便宜（不重跑 MeasurePolicy） |
| 改变 `Modifier.graphicsLayer { translationX }` | 甚至不重摆，只改层属性 | 最便宜 |
| 只改颜色 | 仅 draw | 最便宜（且可缓存） |

**结论**：动画优先用 `graphicsLayer`（translationX/scale/alpha/rotation）→ 其次 `offset` → 最后才动 `padding`/`size`。

### 5.4 单趟测量约束

Compose 的 `MeasurePolicy` 契约：`measurables.forEach { it.measure(constraints) }`，**每个 Measurable 只能测量一次**，重复调用会抛异常（这也是它保证 O(n) 复杂度的手段）。

因此传统 View 里"先量一遍算最大宽度，再量一遍排布"的写法在 Compose 里必须换成：

1. 用 `Constraints` 的数学能力一次算清（例如 `maxWidth` 除以列数后 `Constraints.fixed`）；
2. 用 **Intrinsics**（下一章）；
3. 用 **`SubcomposeLayout`**（再下一章，代价最高）。

---

## 六、固有特性测量（Intrinsics）

### 6.1 是什么

`Modifier.width(IntrinsicSize.Min)` / `height(IntrinsicSize.Max)`、以及 `MeasurePolicy` 的 `minIntrinsicWidth/Height`、`maxIntrinsicWidth/Height`，用于在**真正测量前**问一句"你最窄/最宽能多窄/多宽"。

### 6.2 代价（源码依据）

`IntrinsicsPolicy`（`IntrinsicsPolicy.kt`）内部：

```kotlin
internal class IntrinsicsPolicy(val layoutNode: LayoutNode, policy: MeasurePolicy) {
    private var measurePolicyState: MeasurePolicy by mutableStateOf(policy)
    fun minIntrinsicWidth(height: Int) = with(measurePolicyState) { ... }
    ...
}
```

两个事实：

1. intrinsic 查询**是一次额外的遍历计算**（不是缓存的测量结果），每个子节点都要被问一遍，等价于"多跑一趟测量"；
2. `measurePolicyState` 是 `mutableStateOf`，所以**读取 intrinsic 会建立状态订阅** —— 一旦 MeasurePolicy 或相关状态变化，依赖它的祖先会被重新测量。这是"Intrinsics 用多了会让上层反复重测量"的根因。

### 6.3 使用建议

| 场景 | 建议 |
| --- | --- |
| 一行文字的分割线想和最高 item 等高（`height(IntrinsicSize.Min)`） | 可用，item 数量少时成本可接受 |
| 几十上百个子节点的容器用 IntrinsicSize | 避免，改用固定高度或自定义 `Layout` 一次算完 |
| 需要"两趟"才能排的复杂布局 | 优先 `Constraints` 推导 → 其次自定义 `Layout` → 最后才 Intrinsics / SubcomposeLayout |

---

## 七、SubcomposeLayout 与 BoxWithConstraints

### 7.1 机制

`SubcomposeLayout` 把"组合"推迟到"测量"阶段：`SubcomposeMeasureScope.subcompose(slotId) { ... }` 在测量 lambda 里即时组合出子内容（源码 `SubcomposeLayout.kt`：`LayoutNodeSubcompositionsState` 持有 `slotIdToNode`、`precomposeMap`、`precomposedCount`）。

```text
普通 Layout：   compose（一次性把整棵子树组合完） → measure
SubcomposeLayout：measure 开始 → subcompose(slotId) 现场组合 → measure → 摆放
                   ↑ 每次需要新 slot 都可能触发一次组合（含 SlotTable 写入、Modifier 链构建）
```

### 7.2 为什么慢

1. 子组合发生在**测量帧内**，会与测量抢占同一帧预算；
2. slot 的创建/销毁/复用由 `SubcomposeSlotReusePolicy` 管理，`maxSlotsToRetainForReuse` 控制保留多少个槽位以复用；
3. 在 `LookaheadScope` 内，**子组合只在 lookahead pass 发生**，main pass 复用其 `Measurable` —— 这也是 `LookaheadScope` 能降低这类成本的原因。

### 7.3 典型受害者与替代方案

| 用法 | 问题 | 替代 |
| --- | --- | --- |
| `BoxWithConstraints` | 底层就是 `SubcomposeLayout`，把整个内容推迟到测量后组合 | 用 `BoxWithConstraintsScope.maxWidth` 能换成 `LocalConfiguration` + `WindowSizeClass`；或把约束转成 `Layout` 里算 |
| `LazyColumn` / `LazyRow` / `LazyGrid` | 本身就是 `SubcomposeLayout`，这是它的必要代价（换来只组合可见项） | 保留，但用 `key` + `contentType` 降低复用成本 |
| `TabRow` / `Pager` / `Scaffold`（部分场景） | 内部依赖子组合 | 无可避免，靠 `precompose` 提前做 |
| 自定义"先量后决定显示几个" | 自己写 `SubcomposeLayout` | 能用 `Constraints` 推导就别用 |

### 7.4 缓解手段（源码里就有）

- `precompose(slotId) { }`：提前组合出内容，返回 `PrecomposedSlotHandle`，让后续 `subcompose(slotId)` 在测量时几乎零成本（Lazy 列表预取的底层支撑）；
- `precomposePaused(slotId)`：返回 `PausedPrecomposition`，可分帧逐步完成组合，避免一帧内做完所有组合导致掉帧；
- `SubcomposeSlotReusePolicy(maxSlotsToRetainForReuse)`：配置保留多少槽位用于复用。

---

## 八、Modifier 链的代价

### 8.1 每个 LayoutModifier 都是一层 Coordinator

```text
LayoutNode
 ├─ outerCoordinator ──▶ LayoutModifierNodeCoordinator(padding)
 │                        └─▶ LayoutModifierNodeCoordinator(size)
 │                             └─▶ LayoutModifierNodeCoordinator(offset)
 │                                  └─▶ InnerNodeCoordinator（真正装 children 的那层）
 └─ children ...
```

`LayoutModifierNodeCoordinator.measure()`（源码）最终调用：

```kotlin
with(layoutModifierNode) { measure(wrappedNonNull, constraints) }
```

**含义**：每加一个"参与布局"的 Modifier（`padding`/`size`/`offset`/`fillMaxSize`…），测量时就要多走一层函数调用与坐标换算。`Modifier.Node` 体系（1.5 起大规模重写）已经把开销压得很低，但**数量级仍然随链长线性增长**，深链 + 高频重测仍会体现在 P99 上。

### 8.2 Modifier 变更如何触发失效

`NodeChain.updateFrom(modifier)` 会 diff 新旧 Modifier 链：

| 情况 | 行为 |
| --- | --- |
| 新旧 `ModifierNodeElement.equals()` 相等 | 不重建 Node（`update()` 不被调用），无失效 |
| 不等但同类型 | 调用 `ModifierNodeElement.update(node)` 就地更新，再 `autoInvalidateUpdatedNode(node)` |
| 类型不同 | 拆旧建新，`autoInvalidateRemovedNode` / `autoInvalidateInsertedNode` |

**因此**：自定义 `ModifierNodeElement` 时**必须正确实现 `equals()`/`hashCode()`**（用 data class 即可），否则每次重组都会走 update + 自动失效，把"重组"升级成"重测量"。

### 8.3 顺序：正确性优先，性能其次

```text
Modifier.padding(16.dp).background(Color.Red)   → 背景含 padding 区域（先定位再画）
Modifier.background(Color.Red).padding(16.dp)   → 背景只覆盖内容区（先画再内缩）
```

性能视角的排序经验：

1. 把**稳定不变**的 Modifier 放前面，变化的放后面（减少 Node 复用失效的范围）；
2. 能用 `graphicsLayer` 完成的（位移/缩放/透明度）不要用 `layout`/`offset`；
3. 尽量合并 Modifier：一次 `Modifier.padding(horizontal = 8.dp, vertical = 4.dp)` 优于两次 `.padding(8.dp, 0.dp).padding(0.dp, 4.dp)`。

---

## 九、阶段三：绘制（Draw）性能

### 9.1 drawWithCache：把"每次绘制都重建对象"变成"只建一次"

`Modifier.drawWithCache { }`（`DrawModifier.kt`）内部是 `CacheDrawModifierNodeImpl`：

```text
首次/失效后：  cacheDrawScope 上执行 onBuildDrawCache → 得到 DrawResult 并缓存
每帧绘制：    直接返回 cacheDrawScope.drawResult（不再重建 Brush/Path/Shader）
失效时机：    尺寸变化、density/字体缩放变化 → invalidateDrawCache() → invalidateDraw()
```

对比：

| API | 每帧行为 | 适用 |
| --- | --- | --- |
| `Modifier.drawBehind { }` / `Modifier.drawWithContent { }` | lambda 每次执行；在里面 `remember` 之外新建 `Paint`/`Path`/`Shader` 就是每帧分配 | 极简绘制、或已在外部 `remember` 好对象 |
| `Modifier.drawWithCache { }` | 构建缓存，绘制 lambda 复用缓存对象 | 有渐变、复杂 Path、图片、文字排版的场景 |
| `Modifier.drawWithContent` + `invalidateDraw()` | 手动控制重绘 | 自定义 Node 内部按需重绘 |

**铁律**：绘制 lambda 里不要分配对象。要么用 `drawWithCache`，要么把对象放在 `remember` 里（如 `remember { Paint() }`）。

### 9.2 graphicsLayer 与层提升

| 手段 | 效果 | 代价 |
| --- | --- | --- |
| `Modifier.graphicsLayer { alpha/scale/translationX/rotationX }` | 改属性**不触发重测量、不触发重摆放**，只更新 layer | 会引入一个 RenderNode/层，占用显存与合成带宽 |
| `Modifier.graphicsLayer { clip = true; shape = RoundedCornerShape(...) }` | 圆角裁剪 | 裁剪 + 可能的离屏缓冲，成本高于纯色背景 |
| `Modifier.alpha(0.5f)` | 单独 alpha 不会提升为层（走绘制指令） | 便宜，但复杂子树上反而不如 layer |
| `Modifier.shadow(...)` / `blur` | 阴影/模糊 | 昂贵，列表项里慎用 |
| 系统自动提升 | 动画中的 layer 会被自动提升到 RenderNode | 注意避免过度提升导致层爆炸 |

经验：

- 动画 → `graphicsLayer`（尤其 `translationX/Y`、`scale`、`rotation`）；
- 静态圆角 → 优先 `background(color, shape)`，它只在背景绘制时裁剪，不提升层；
- 列表滚动时，避免每个 item 都带阴影/模糊/layer。

### 9.3 过度绘制（Overdraw）

| 现象 | 检查 | 治理 |
| --- | --- | --- |
| 同一像素被多次绘制 | 开发者选项"调试 GPU 过度绘制" | 去掉不可见背景、用 `Modifier.background` 只画一次、避免全屏半透明叠加 |
| 大面积半透明叠加 | 同上 | 合并图层，改用预合成颜色 |
| 不可见内容仍被组合 | Layout Inspector 看节点数 | 用 `LazyLayout` 只组合可见项、滚动出屏的用 `AnimatedVisibility` 移除而非 alpha=0 |

---

## 十、Lazy 列表性能（面试必考）

### 10.1 底层结构

```text
LazyColumn
 └─ LazyLayout（foundation/lazy/layout）
      └─ SubcomposeLayout  ← "只组合可见项"的能力来源，代价是测量期子组合
           ├─ slotId = item 的 key（无 key 时用 index）
           ├─ contentType 决定可复用的组合槽池
           └─ PrefetchStrategy：onScroll(delta, layoutInfo) / onVisibleItemsUpdated(layoutInfo)
```

### 10.2 四条硬手段

| 手段 | 作用 | 源码/API 依据 |
| --- | --- | --- |
| 给 `key` | slotId 稳定 → 数据顺序变化时组合能跟着移动而不是重建；无 key 时增删中间项会导致后面所有项重新组合 | `LazyDsl.kt`：`items(key = { ... })`、`itemsIndexed` |
| 给 `contentType` | 同类型 item 之间才能复用组合，避免"文字项复用图片项"的重建 | `LazyDsl.kt`：`items(contentType = { ... })` |
| 固定尺寸 | 子节点 Constraints 不变 → `remeasure()` 短路 → 滚动时几乎零测量 | `Modifier.height(64.dp)` / `fillMaxWidth()` + 固定高 |
| 预取 | 提前把下一屏内容组合+测量掉 | `LazyListPrefetchStrategy`（`onScroll` / `onVisibleItemsUpdated`）、`rememberLazyListState(prefetchStrategy = ...)` |

### 10.3 列表里的"自杀式写法"

| 写法 | 后果 |
| --- | --- |
| `Column { items.forEach { ... } }` | 一次性组合 + 测量全部 item，几千条直接 ANR；必须用 `LazyColumn` |
| `LazyColumn { items(list) { var state by remember { ... } } }` | item 状态随复用槽漂移，需要 `rememberSaveable` + key，或状态上提到 ViewModel |
| 在 item 里 `Modifier.animateItem()` 之外再叠加 `Modifier.shadow` | 每帧合成成本叠加 |
| 无 key + 数据频繁插入头部 | 全部可见项重新组合 |
| item 内 `BoxWithConstraints` | 每个可见项都多一次子组合 |
| 滚动时读 `lazyListState.firstVisibleItemIndex` 在最外层 | 每帧触发最外层重组 → 整个列表重组（正确做法见 10.4） |

### 10.4 正确读取滚动位置（经典题）

```kotlin
// 错误：读在父作用域 → 每帧整个 LazyColumn 重组
@Composable
fun Bad(state: LazyListState) {
    val showButton = state.firstVisibleItemIndex > 3   // ← 每帧变，父作用域重跑
    Box { LazyColumn(state = state) { /* ... */ } }
}

// 正确：derivedStateOf 降频 + 读取下推到使用的叶子
@Composable
fun Good(state: LazyListState) {
    Box {
        LazyColumn(state = state) { /* ... */ }
        val showButton by remember { derivedStateOf { state.firstVisibleItemIndex > 3 } }
        AnimatedVisibility(visible = showButton) { ScrollToTopButton() }
    }
}
```

### 10.5 缓存窗口与其他

- `LazyListCacheWindowStrategy`（`foundation/.../lazy/LazyListCacheWindowStrategy.kt`）：把"额外保留多少屏的已组合项"配置化，滚动回退时无需重新组合；
- `Modifier.animateItem()`：item 重排动画优先用它，而不是自定义 `onGloballyPositioned` 计算偏移；
- 嵌套滚动：`LazyColumn` 里嵌 `LazyRow` 是官方支持的，但要注意内层不要 `fillMaxSize` 无界高度。

---

## 十一、量化与调试工具

| 工具 | 看什么 | 怎么用 |
| --- | --- | --- |
| Layout Inspector（重组计数） | 每个 Composable 的 recomposition / skip 次数 | Android Studio → Layout Inspector → 勾选 "Show Recomposition Counts"；数值异常高就是重组热点 |
| Layout Inspector（节点树） | LayoutNode 数量与深度 | 深嵌套一目了然 |
| System Trace / Perfetto | `Compose:remeasure`、`Compose:relayout`、`Compose:compose` 段 | 抓取滚动 trace，看每帧各段耗时 |
| Macrobenchmark | 启动/滚动/跳转的 `FrameTimingMetric`（P50/P95/P99） | `CompilationMode.Partial()` 暴露真实 JIT 状况 |
| Baseline Profile | 预先 AOT 编译关键路径 | `BaselineProfileGenerator` + 启动/滚动关键路径 |
| JankStats | 线上掉帧率 | 接入后按屏幕维度上报 jank%，定位真实用户侧问题 |
| 编译器稳定性报告 | 哪些类被判定 unstable、函数是否 skippable/restartable | `composeCompiler { reportsDestination = layout.buildDirectory.dir("compose_compiler") }` |
| 稳定性配置文件 | 强制把第三方类标记为 stable | `composeCompiler { stabilityConfigurationFile = rootProject.file("stability_config.conf") }` |
| `ComposeRuntimeFlags.isLinkBufferComposerEnabled` | 新 SlotTable 实验开关（默认关闭） | 见第十四章 |

**方法论（面试加分）**：先量化再优化。文档（官方 Fix stability issues）明确要求：在修复稳定性问题前，先用基准测试确认 recomposition 真的是瓶颈。

---

## 十二、坑清单（编号表）

| # | 坑 | 后果 | 正确做法 |
| --- | --- | --- | --- |
| 1 | 在父层读取高频变化的 State（滚动位置、动画值） | 整棵子树每帧重组 | `derivedStateOf` 降频 + 读取下推到叶子 |
| 2 | 盲目给含 `List` 的模型加 `@Immutable` / 换 `ImmutableList` | 强跳过模式下退化成逐元素 `equals()`，比 `===` 更慢 | 优先保证集合引用稳定（ViewModel 里缓存、`remember`），只在 benchmark 证明有效时才标注解 |
| 3 | `BoxWithConstraints` 滥用 | 内容被推迟到测量期组合 | 用 `WindowSizeClass` / `LocalConfiguration` / 自定义 `Layout` |
| 4 | 自定义 `ModifierNodeElement` 没实现 `equals` | 每次重组都 update + 自动失效 → 升级为重测量 | 用 `data class` 或显式实现 `equals`/`hashCode` |
| 5 | `Modifier.height(IntrinsicSize.Min)` 用在长列表容器 | 每次布局多跑一趟 intrinsic 计算 | 固定高度 / 自定义 `Layout` |
| 6 | 绘制 lambda 里 new `Paint`/`Path`/`Shader` | 每帧 GC 压力 | `Modifier.drawWithCache` 或 `remember { }` |
| 7 | 用 `Modifier.offset` / `padding` 做动画 | 触发测量或摆放 | `graphicsLayer { translationX }` |
| 8 | `LazyColumn` 不给 `key` | 数据变动时大规模重新组合 | `items(key = { it.id })` |
| 9 | `LazyColumn` 不给 `contentType` | 不同类型 item 无法复用组合 | `items(contentType = { it.type })` |
| 10 | 用 `Column { list.forEach {} }` 渲染长列表 | 一次性组合测量全部 | `LazyColumn` + 固定 item 高度 |
| 11 | item 内 `remember` 保存业务状态 | 复用槽时状态错位 | `rememberSaveable` 或状态上提 ViewModel |
| 12 | 每个列表项加阴影/模糊/layer | 合成成本线性叠加 | 静态背景色圆角替代，或只在必要项使用 |
| 13 | `Modifier.onGloballyPositioned` 里写 State | 摆放 → 写状态 → 重组 → 摆放，可能成环 | 用 `onSizeChanged` + 阈值判断，或改用 `LookaheadScope` |
| 14 | 把整个屏幕写成一个大 Composable | 任意一个状态变化都重跑整屏 | 按状态边界拆分函数，让 group 变小 |
| 15 | Lambda  Modifier（`Modifier.clickable { ... }`）每次新建 lambda | 强跳过前会导致 Node 更新；强跳过后会被自动 remember，但仍建议稳定 lambda | 用 `rememberUpdatedState` 或稳定的函数引用 |
| 16 | 在 `Modifier.layout{}` 里读 State | 每次状态变化触发 requestRemeasure | 能用 `graphicsLayer` 就用；必须测量时尽量把值下推 |
| 17 | `CompositionLocal` 的值频繁变化 | 读它的所有作用域全部失效（范围远大于普通参数） | 只放低频变化的环境值（theme、密度）；业务值用参数传递 |
| 18 | 忽略 release 构建的 R8 / Baseline Profile | 调试构建很好、线上首屏卡顿 | 必做 Baseline Profile + 开启 R8 |
| 19 | 用 `SideEffect`/`LaunchedEffect(Unit)` 做高频一次性副作用 | LaunchedEffect 有协程调度开销 | 1.12 起用带 key 的 `SideEffect(key1 = ...) ` |
| 20 | 在 rolling 分支源码和线上版本之间混用 API | 结论与线上不符 | 版本差异一律核对第十四章与 release notes |

---

## 十三、Demo 代码集（可直接粘贴编译）

### Demo 1：把状态读取下推（缩小重组作用域）

```kotlin
// 反例：父作用域读高频状态 → 整块重组
@Composable
fun BadCounter() {
    var count by remember { mutableIntStateOf(0) }
    Column {
        Text("count = $count")          // 只有这里需要 count
        HeavyStaticContent()            // 却被带着一起重组
        Button(onClick = { count++ }) { Text("+1") }
    }
}

// 正例：只让真正使用状态的叶子重组
@Composable
fun GoodCounter() {
    var count by remember { mutableIntStateOf(0) }
    Column {
        CountText(count)                // 只有 CountText 是 restart group 且被标脏
        HeavyStaticContent()
        Button(onClick = { count++ }) { Text("+1") }
    }
}

@Composable
private fun CountText(count: Int) { Text("count = $count") }
```

### Demo 2：列表滚动位置降频（derivedStateOf）

```kotlin
@Composable
fun ScrollAwareList(listState: LazyListState, items: List<String>) {
    Box(Modifier.fillMaxSize()) {
        LazyColumn(state = listState) {
            items(items, key = { it }, contentType = { "row" }) { title ->
                Row(
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(56.dp)          // 固定高度 → 滚动时 Constraints 不变 → 跳过重测量
                        .padding(horizontal = 16.dp),
                    verticalAlignment = Alignment.CenterVertically
                ) { Text(title, maxLines = 1, overflow = TextOverflow.Ellipsis) }
            }
        }
        val showFab by remember(listState) {
            derivedStateOf { listState.firstVisibleItemIndex > 5 }
        }
        AnimatedVisibility(visible = showFab, modifier = Modifier.align(Alignment.BottomEnd)) {
            FloatingActionButton(onClick = { }) { Icon(Icons.Default.KeyboardArrowUp, null) }
        }
    }
}
```

### Demo 3：自定义 Layout 替代多趟测量（单趟算完网格）

```kotlin
@Composable
fun FixedGrid(
    columns: Int,
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit
) {
    Layout(
        modifier = modifier,
        content = content,
        measurePolicy = { measurables, constraints ->
            val total = measurables.size
            val rows = (total + columns - 1) / columns
            val cellW = constraints.maxWidth / columns
            val cellH = if (rows == 0) 0 else constraints.maxHeight / rows
            val cellConstraints = Constraints.fixed(cellW, cellH)   // 固定约束 → 子项测量最省
            val placeables = measurables.map { it.measure(cellConstraints) }
            layout(constraints.maxWidth, cellH * rows) {
                placeables.forEachIndexed { index, p ->
                    p.placeRelative((index % columns) * cellW, (index / columns) * cellH)
                }
            }
        }
    )
}
```

### Demo 4：自定义 Modifier.Node（含正确的 equals 与自动失效）

```kotlin
private class PaddingNode(var dp: Dp) : Modifier.Node(), LayoutModifierNode {
    private val density get() = requireDensity()
    override fun MeasureScope.measure(
        measurable: Measurable,
        constraints: Constraints
    ): MeasureResult {
        val px = with(density) { dp.roundToPx() }
        val placeable = measurable.measure(constraints.offset(-px * 2, -px * 2))
        val w = (placeable.width + px * 2).coerceIn(constraints.minWidth, constraints.maxWidth)
        val h = (placeable.height + px * 2).coerceIn(constraints.minHeight, constraints.maxHeight)
        return layout(w, h) { placeable.place(px, px) }
    }
}

private data class PaddingElement(val dp: Dp) : ModifierNodeElement<PaddingNode>() {
    // data class → equals/hashCode 正确 → dp 不变时不会 update，也就不会触发重测量
    override fun create(): PaddingNode = PaddingNode(dp)
    override fun update(node: PaddingNode) { node.dp = dp }
    override fun InspectorInfo.inspectableProperties() { name = "myPadding"; value = dp }
}

fun Modifier.myPadding(dp: Dp): Modifier = this then PaddingElement(dp)
```

### Demo 5：drawWithCache 复用绘制对象

```kotlin
fun Modifier.verticalFade() = drawWithCache {
    val shader = LinearGradientShader(
        from = Offset(0f, 0f),
        to = Offset(0f, size.height),
        colors = listOf(Color.Transparent, Color.Black)
    )
    val paint = Paint().apply { this.shader = shader }
    onDrawWithContent {
        drawContent()
        drawRect(paint = paint, blendMode = BlendMode.DstIn)   // 对象只创建一次
    }
}
```

### Demo 6：动画用 graphicsLayer（不触发测量/摆放）

```kotlin
@Composable
fun SlideInCard(visible: Boolean) {
    val transition = updateTransition(visible, label = "card")
    val offsetX by transition.animateDp(label = "x") { if (it) 0.dp else 32.dp }
    val alpha by transition.animateFloat(label = "a") { if (it) 1f else 0f }
    Card(
        modifier = Modifier
            .graphicsLayer {
                translationX = offsetX.toPx()   // 只改 layer 属性
                this.alpha = alpha
            }
            .fillMaxWidth()
    ) { Text("内容") }
}
```

### Demo 7：LazyColumn 预取策略 + contentType

```kotlin
@Composable
fun Feed(items: List<FeedItem>, state: LazyListState) {
    LazyColumn(
        state = state,
        contentPadding = PaddingValues(8.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        items(
            items = items,
            key = { it.id },                          // 稳定 slotId
            contentType = { if (it.imageUrl == null) "text" else "image" }   // 同类型复用
        ) { item ->
            when (item.imageUrl) {
                null -> TextRow(item, Modifier.fillMaxWidth().height(72.dp))
                else -> ImageRow(item, Modifier.fillMaxWidth().height(200.dp))
            }
        }
    }
}
```

### Demo 8：SubcomposeLayout 的 precompose（把组合挪出测量关键帧）

```kotlin
@Composable
fun PrecomposedTabContent(state: SubcomposeLayoutState, index: Int) {
    LaunchedEffect(index) {
        // 提前把下一页内容组合好，滚动到它时 subcompose 几乎零成本
        state.precompose(index) { TabPage(index + 1) }
    }
}
```

### Demo 9：编译器稳定性报告（Gradle 配置）

```kotlin
// build.gradle.kts
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
    stabilityConfigurationFile = rootProject.file("stability_config.conf")
    // Kotlin < 2.0.20 才需要显式开启强跳过
    enableStrongSkippingMode = true
}
```

```text
# stability_config.conf 示例：把无法修改的第三方类标记为稳定
com.example.sdk.ImmutablePoint
com.example.sdk.ImmutableRect
```

### Demo 10：Macrobenchmark 滚动帧时间（P50/P95/P99）

```kotlin
class ScrollBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test
    fun scrollFeed() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(FrameTimingMetric()),
        compilationMode = CompilationMode.Partial(),
        startupMode = StartupMode.WARM,
        iterations = 10
    ) {
        pressHome(); startActivityAndWait()
        device.findObject(By.text("Feed")).click()
        val list = device.findObject(By.res("com.example.app", "feed_list"))
        list.setGestureMargin(device.displayWidth / 5)
        repeat(5) { list.fling(Direction.DOWN); device.waitForIdle() }
    }
}
```

---

## 十四、面试 Q&A（40 题全含答案）

### Q1. Compose 渲染分哪几个阶段？各阶段的产出是什么？
三个阶段：Composition（执行可组合函数，产出/更新 SlotTable 与 LayoutNode 树、Modifier.Node 链）、Layout（Measure：父传 Constraints 下，子回传 size 上；Placement：子相对父落位）、Drawing（NodeCoordinator 依次绘制到 Canvas，生成 DisplayList 交给 RenderThread）。性能问题必须先定位属于哪一阶段，因为三者的优化手段完全不通用。

### Q2. 为什么 Compose 声称"避免了 View 的多趟测量"？
Compose 的 MeasurePolicy 契约规定每个 `Measurable` 在一次测量中只能被 `measure()` 一次，重复调用会抛异常。这从协议层面把测量复杂度钉在 O(n)，避免了传统 `RelativeLayout` 嵌套时可能出现的指数级测量。需要两趟语义时必须显式使用 Intrinsics 或 `SubcomposeLayout`，代价由使用者显式承担。

### Q3. 什么条件下一个 LayoutNode 会被重新测量？
源码依据在 `MeasurePassDelegate.remeasure()`：`if (layoutNode.measurePending || measurementConstraints != constraints)`。即"有人显式请求重测量"或"父传入的 Constraints 与上次不同"。两者都不成立时直接短路返回 false，整棵子树都不参与本轮测量。

### Q4. 列表滚动时如何做到几乎不测量子节点？
给 item 固定尺寸（`Modifier.height(64.dp)`），父容器给 `fillMaxWidth()`，这样每次滚动传给可见 item 的 Constraints 完全相同，命中 `remeasure()` 的短路分支。配合 `key` 与 `contentType`，滚动的开销只剩组合新出现的 item 与摆放。

### Q5. `measurePending` 和 `layoutPending` 有什么区别？工程意义是什么？
`measurePending` 表示需要重新跑 MeasurePolicy，`layoutPending` 表示只需要重新摆放（位置变了、尺寸没变）。工程意义是：能用 `offset`（仅摆放）就不要用 `padding`（测量），能用 `graphicsLayer { translationX }`（连摆放都不用）就不要用 `offset`。

### Q6. `relayoutNodes` 为什么要用按深度排序的集合？
`MeasureAndLayoutDelegate` 用 `DepthSortedSetsForDifferentPasses`（内部 `SortedSet(DepthComparator)` 比较 `LayoutNode.depth`）。按深度升序处理保证父节点先于子节点测量，子节点拿到的是父节点最新的约束，避免"先量子、父再变约束"导致的返工。DepthSortedSet 还会在 debug 断言 depth 在集合内没被修改，因为改动 depth 会破坏 TreeSet 的比较契约。

### Q7. 重组作用域（Recompose Scope）是怎么划定的？
编译器为每个可重启（restartable）可组合函数生成一个 restart group，运行时对应 `RecomposeScopeImpl`（持有指向 SlotTable 的 `anchor`）。函数体内读取的 State 变化时，只有那些"读过该 State"的作用域被 `invalidate()`，其余 group 走 `skipToGroupEnd()` 直接跳过。

### Q8. 稳定性（Stability）如何影响重组？
参数稳定用 `equals()` 比较，不稳定默认策略下会导致该函数不可跳过。稳定的判定是：全部 `val` 且类型稳定（原始类型、String、函数类型、被 `@Stable`/`@Immutable` 标注、或由 Compose 编译器模块推断为稳定）。含 `List`/`Set`/`Map` 接口的类因为无法证明不可变，通常被判为 unstable。

### Q9. 什么是 Strong Skipping？从哪个版本默认开启？
强跳过让所有可重启的可组合函数都可跳过，不稳定参数改用实例相等 `===` 比较，稳定参数仍用 `equals()`；同时会自动 remember 捕获了不稳定值的 lambda。自 **Kotlin 2.0.20** 起默认启用，更早版本需要在 `composeCompiler { enableStrongSkippingMode = true }` 中开启。

### Q10. 强跳过之后，还需要给含 List 的模型加 `@Immutable` 吗？
通常不需要，且可能有害。强跳过后标准 `List` 只要引用不变就能用 `===` 跳过；而换成 `ImmutableList` 或加 `@Immutable` 会变成逐元素 `equals()`，对大列表或懒列表可能比直接重组更慢。官方文档的建议是优先保持集合引用稳定（ViewModel 缓存、`remember`），只有在 benchmark 证明结构相等更快时才加注解。

### Q11. `@NonRestartableComposable` 和 `@NonSkippableComposable` 有什么区别？
`@NonRestartableComposable` 让函数不生成 restart group（不可重启，也就不会被单独 invalidate），适合极小的内联型组件；`@NonSkippableComposable` 让函数仍可重启但不可跳过，用于必须每次都执行的可组合项。前者省掉 scope 开销，后者保留重启能力但放弃跳过。

### Q12. `derivedStateOf` 解决什么问题？什么时候不该用？
它把多个 State 归并成一个计算结果，只有结果变化时才通知下游，用于给高频输入降频（如滚动位置 → 布尔）。如果输入每次变化都会导致输出变化，它就只是多了一层无谓的计算，此时不该用。另需注意 `derivedStateOf` 必须配合 `remember` 使用，否则每次重组都会创建新实例。

### Q13. 什么是 Intrinsics（固有特性测量）？代价是什么？
`min/maxIntrinsicWidth/Height` 以及 `Modifier.width(IntrinsicSize.Min)` 用于在真正测量前查询"能有多窄/多宽"。代价是：它是一次额外的遍历计算（等价于多跑一趟），且 `IntrinsicsPolicy` 内部用 `mutableStateOf` 承载 MeasurePolicy，读取 intrinsic 会建立状态订阅，上游依赖者会在相关状态变化时跟着重测量。

### Q14. `BoxWithConstraints` 为什么被反复警告慎用？
它的底层是 `SubcomposeLayout`，把整个内容 lambda 的组合推迟到测量阶段执行。这意味着每次约束变化都要在测量帧内做一次子组合（SlotTable 写入、Modifier 链构建），帧预算内多了一份工作。更轻的替代是用 `WindowSizeClass` / `LocalConfiguration` 拿到尺寸信息，或自定义 `Layout` 一次算完。

### Q15. `SubcomposeLayout` 有哪些官方提供的缓解手段？
`precompose(slotId)` 提前组合并返回句柄；`precomposePaused(slotId)` 返回可分帧推进的 `PausedPrecomposition`；`SubcomposeSlotReusePolicy(maxSlotsToRetainForReuse)` 控制保留多少个槽位用于复用。Lazy 列表的预取正是建立在 precompose 之上。

### Q16. `SubcomposeLayout` 与 `LookaheadScope` 一起用会怎样？
在 `LookaheadScope` 内，子组合只在 lookahead pass 发生；post-lookahead/main pass 的 `subcompose(slotId)` 直接返回 lookahead pass 组合出来的 `Measurable` 列表，从而省掉一次子组合。源码 KDoc 也提示：如果内容结构依赖 incoming constraints，应让两趟都使用 lookahead 的约束。

### Q17. 为什么每个 LayoutModifier 都会增加成本？
每个参与布局的 Modifier 在 `NodeChain` 上对应一个 `LayoutModifierNodeCoordinator`，形成一条从 `outerCoordinator` 到 `InnerNodeCoordinator` 的链。`LayoutModifierNodeCoordinator.measure()` 会调用 `layoutModifierNode.measure(wrappedNonNull, constraints)`，即多一层函数调用与坐标换算。`Modifier.Node` 体系已大幅降低单次开销，但成本仍随链长线性增长。

### Q18. 自定义 `ModifierNodeElement` 最容易犯的性能错误是什么？
忘记正确实现 `equals()`/`hashCode()`。`NodeChain.updateFrom` 依赖相等性判断决定是否复用 Node：不相等就会调用 `update()` 并触发 `autoInvalidateUpdatedNode`，把一次重组升级成重测量/重绘。用 `data class` 即可规避。

### Q19. Modifier 顺序为什么既影响正确性又影响性能？
正确性上，链是从外到内逐层生效的：`.padding().background()` 与 `.background().padding()` 绘制区域不同。性能上，把稳定不变的 Modifier 放前面、变化的放后面，可以缩小 Node 更新与失效的波及范围；同时合并同类 Modifier（一次 `padding(horizontal, vertical)`）能减少链长。

### Q20. 为什么动画优先用 `graphicsLayer`？
`graphicsLayer { translationX/scale/alpha/rotation }` 只修改 layer 的属性，既不触发重测量也不触发重摆放，是三阶段里最便宜的一档。`offset` 只触发摆放，`padding`/`size` 会触发测量。代价是 layer 会引入合成层，占用显存与合成带宽，所以静态 UI 不要无谓提升层。

### Q21. `Modifier.drawWithCache` 与 `drawBehind` 有什么区别？
`drawWithCache` 内部是 `CacheDrawModifierNodeImpl`，在 `CacheDrawScope` 上构建一次 `DrawResult` 并缓存，之后每帧直接复用，只在尺寸/density/字体缩放变化时 `invalidateDrawCache()`。`drawBehind` 的 lambda 每帧执行，若在 lambda 里新建 `Paint`/`Path`/`Shader` 就是每帧分配。有渐变、复杂 Path 的场景必须用 `drawWithCache`。

### Q22. 绘制 lambda 里分配对象为什么是性能问题？
绘制发生在每帧的 UI 线程上，每帧分配 `Paint`/`Path` 会造成高频 GC，在中低端机上直接表现为掉帧。解决方式是用 `drawWithCache` 缓存，或把对象放进 `remember { }`（如 `remember { Paint() }`）后只更新其字段。

### Q23. LazyColumn 的 `key` 有什么作用？不给会怎样？
`key` 会成为底层 `SubcomposeLayout` 的 `slotId`。有稳定 key 时，数据集顺序变化可以让组合跟着"移动"而不是重建；不给 key 时以 index 作为 slotId，在列表头部插入数据会导致其后所有可见项重新组合。

### Q24. LazyColumn 的 `contentType` 有什么作用？
`contentType` 决定哪些 item 的组合可以互相复用。不指定时异构列表（文字项/图片项交替）在滚动时无法复用已有的组合槽，会不断销毁重建。指定后同类型 item 复用同一池，滑动更稳。

### Q25. LazyColumn 的底层是什么？为什么它比 Column 快？
底层是 `LazyLayout`，建立在 `SubcomposeLayout` 之上：只有进入视口（及预取窗口）的 item 才会被组合和测量，滚出屏幕的组合会被销毁或保留为可复用槽。而 `Column { list.forEach {} }` 会一次性组合并测量全部子项，几千条直接卡死。

### Q26. LazyColumn 的预取是怎么实现的？
`LazyListPrefetchStrategy` 提供 `onScroll(delta, layoutInfo)` 与 `onVisibleItemsUpdated(layoutInfo)` 两个回调，实现通过 `schedulePrefetch(index)` 提前组合测量下一项，其内部就是 `SubcomposeLayout` 的 precompose。注意自定义 `prefetchScheduler` 已废弃（源码标注 "Customization of PrefetchScheduler is no longer supported"）。

### Q27. 为什么在 LazyColumn 外层读取 `firstVisibleItemIndex` 会导致卡顿？
这个状态每帧都可能变化，若在最外层读取，整个 LazyColumn 的父作用域都会被标脏并每帧重组，等于"每帧重组整个列表"。正确做法是 `remember { derivedStateOf { ... } }` 降频，并把读取下推到真正使用它的叶子组件。

### Q28. item 内部用 `remember` 保存业务状态有什么风险？
组合是随复用槽漂移的：item A 滚出后被 item B 复用，`remember` 的值要么跟着槽走导致状态错位，要么在销毁时丢失。业务状态应上提到 ViewModel，或用 `rememberSaveable` 按 key 保存。

### Q29. `CompositionLocal` 为什么是性能陷阱？
`CompositionLocal` 的值变化时，所有读取它的作用域全部失效，影响范围远大于普通参数传递（参数可以通过稳定性判断跳过）。它只适合低频变化的环境值（主题、密度、本地化），业务数据应当显式传参。

### Q30. `Modifier.onGloballyPositioned` 的常见误用是什么？
在回调里直接写 State 会形成"摆放 → 写状态 → 重组 → 摆放"的闭环，极端情况造成布局抖动甚至死循环。应使用 `onSizeChanged` 并加阈值判断，或改用 `LookaheadScope` / `SubcomposeLayout` 处理依赖尺寸的布局。

### Q31. 如何知道某个可组合函数是否真的被跳过了？
两个途径：一是 Android Studio Layout Inspector 的 "Show Recomposition Counts"，直接看每个组件的重组/跳过次数；二是打开 `composeCompiler` 的 reports/metrics，看生成的 `<name>_classes.txt`（稳定性）与 `<name>_composables.txt`（skippable / restartable 标记）。

### Q32. 稳定性配置文件（`stability_config.conf`）是干什么用的？
用于把无法修改源码的第三方类强制声明为 stable，让依赖它们的函数变为可跳过。它只是覆盖编译器的推断，并不真的让类不可变，用错会导致该重组时不重组，属于最后手段。

### Q33. 为什么调试构建很流畅，线上却卡？
两个主要原因：一是没有 R8 优化，Compose runtime 大量虚调用无法去虚拟化（官方在新 SlotTable 的 flag 文档里明确指出这一点）；二是缺少 Baseline Profile，关键路径没有被 AOT 预编译，首次执行要走解释/JIT。两者必须都做。

### Q34. Baseline Profile 对 Compose 为什么特别重要？
Compose 的核心路径（Composer、SlotTable、Modifier.Node）是大量小方法的组合，解释执行与 JIT 未优化时成本极高。Baseline Profile 把这些热点方法提前编译，能显著降低启动与首次滚动的掉帧。

### Q35. 如何量化滚动性能？看什么指标？
用 Macrobenchmark 的 `FrameTimingMetric` 采集帧耗时，并强制看 **P50/P95/P99**（不能只看均值），`CompilationMode.Partial()` 更接近用户首次安装的真实状态。线上用 JankStats 按页面维度上报 jank 百分比。

### Q36. System Trace 里关注哪些 Compose 段？
`Compose:compose`、`Compose:remeasure`、`Compose:relayout`（`MeasureAndLayoutDelegate` 里用 `traceMeasureLayout` 打点）以及 lookahead 相关段。哪一段在帧内占比高，就对应哪一阶段的优化。

### Q37. 新 SlotTable（LinkComposer）是什么？现在能开吗？
Runtime 1.11 引入的实验实现，用链表替代 gap buffer，减少数组拷贝；官方给出的数据是"对长列表重排类变更可能快两倍以上，其他操作约快 10%"。通过 `ComposeRuntimeFlags.isLinkBufferComposerEnabled = true` 开启，**默认关闭**，release 构建还需在 proguard 中 `-assumevalues ... return true`，否则 R8 会假定为 false。

### Q38. `SideEffect` 带 key 的重载（1.12）解决什么问题？
过去只想做一次性副作用时只能用 `LaunchedEffect(Unit)`，但它需要协程调度。1.12 的 `SideEffect(key1 = ..., key2 = ...) { }` 在 key 变化时执行一次，官方数据称比 `LaunchedEffect` 快最多约 90%、比 `DisposableEffect` 快约 20%。注意它的执行时机早于 `DisposableEffect`/`LaunchedEffect`，迁移时需注意顺序依赖。

### Q39. 优化 Compose 布局性能的标准流程是什么？
四步：先用工具量化（Trace 定位阶段 → Layout Inspector 找重组热点 → 编译器报告看稳定性）；再判断属于三本账中的哪一本；然后按"缩小重组作用域 → 稳定 Constraints → 缓存绘制"的优先级出手；最后用 Macrobenchmark 回归验证 P95/P99，避免凭感觉优化。

### Q40. 能不能背一句总结？
能：Compose 布局性能的核心是把三件事做小 —— **重组次数**（状态读取下推 + `derivedStateOf` + 稳定性/强跳过）、**重测量节点数**（固定尺寸让 Constraints 稳定 + 少用 Intrinsics/SubcomposeLayout + 控制 Modifier 链）、**绘制开销**（`drawWithCache` + `graphicsLayer` + 减少层与过度绘制），并且所有结论都要用 Macrobenchmark 的 P95/P99 验证。

---

## 十五、版本演进与 API 对照

| 版本 / 时点 | 变化 | 对性能的影响 |
| --- | --- | --- |
| Compose 1.5 起 | `Modifier.Node` 体系（`ModifierNodeElement` / `DelegatingNode` / `NodeChain`）取代旧的 `Modifier.Element` 实现 | 大幅降低 Modifier 的分配与更新成本，支持就地 `update()` 而非重建 |
| Kotlin 2.0.20 | **Strong Skipping 默认启用** | 不稳定参数改用 `===` 比较，绝大多数"因为 unstable 而重组"的问题自动消失 |
| Runtime 1.11（2026-04） | 实验性新 SlotTable（LinkTable / `isLinkBufferComposerEnabled`，默认关闭）、`compositionLocalWithHostDefaultOf`、`SnapshotFlowManager` | 长列表重排类变更可显著加速；snapshotFlow 观察更高效 |
| Runtime 1.11.x | 修复 `derivedStateOf` 未正确 remember 时的内存泄漏、vararg `remember` 失效 bug | 修复后需重新编译生效 |
| Runtime 1.12（2026-08） | `SideEffect(key1, key2)` 重载；新 SlotTable 继续推进稳定；`DisposableEffect`/`SideEffect` verbose tracing | 一次性副作用可用 `SideEffect` 替代 `LaunchedEffect(Unit)` |
| Compose 1.12（2026-08） | BOM `2026.08.00`；`compileSdk` 升到 37（`compileSdk` 要求 AGP 9.x）；`Modifier.onFirstVisible()` 废弃 → `onVisibilityChanged()`；MeshGradient / WCG / Grid 命名区域 | 可见性回调更精确；升级需注意 AGP 与废弃项 |

> 说明：以上版本事实取自 androidx release notes 与官方博客，具体小版本号以项目实际使用的 BOM 为准。滚动分支 `androidx-main` 上的 API 可能与稳定版不同，第十四章的结论在使用前请与线上版本核对。

---

## 十六、一分钟速记卡

```text
1. 三阶段：Composition / Layout(Measure+Placement) / Draw —— 先定位阶段再谈优化
2. 三本账：重组次数 · 重测量节点数 · 绘制指令与层数
3. 重测量短路：measurePending == false && Constraints 未变 → 整棵子树跳过
4. 调度顺序：relayoutNodes = DepthSortedSet（按 depth，父先于子），只访问标脏节点
5. 失效四级：draw < placement < measure（能降级就降级）
6. 动画三档：graphicsLayer（最省） > offset（仅摆放） > padding/size（要测量）
7. 重组收敛：状态读取下推 + derivedStateOf 降频 + 拆分小函数缩小 group
8. 稳定性：val + 稳定类型 = 稳定；List/Set/Map 默认不稳定
9. 强跳过：Kotlin 2.0.20 起默认；不稳定参数走 ===，别乱加 @Immutable
10. Intrinsics = 多跑一趟 + 建立状态订阅，长列表别用
11. BoxWithConstraints = SubcomposeLayout，组合推迟到测量期，慎用
12. Subcompose 缓解：precompose / precomposePaused / SlotReusePolicy
13. Modifier 链：每个 LayoutModifier 多一层 Coordinator；equals 必须正确
14. 绘制：drawWithCache 构建一次；lambda 内禁止 new 对象
15. Lazy 四件套：key + contentType + 固定高度 + 预取
16. 滚动位置：remember + derivedStateOf，读在叶子，别读在父层
17. CompositionLocal：只放低频环境值，业务值显式传参
18. 工具：Layout Inspector 重组计数 / 编译器稳定性报告 / Macrobenchmark / Baseline Profile / JankStats
19. 线上必做：R8 + Baseline Profile（否则调试流畅线上卡）
20. 所有优化用 P95/P99 回归验证，不用均值、不凭感觉
```

---

## 十七、风险与待确认项

1. 本文源码结论基于 `androidx-main` 滚动分支，与线上稳定版本可能存在 API 差异，用到生产前须与项目实际 BOM 核对。
2. 文中引用的性能数据（如新 SlotTable 的加速幅度、`SideEffect` 相对 `LaunchedEffect` 的提速）来自官方 release notes 与博客的公开表述，具体收益随机型、列表规模与业务代码而异，落地前应在目标机型上自行 benchmark。
3. `isLinkBufferComposerEnabled` 仍为实验特性且默认关闭，release 构建需要额外的 proguard 规则才能生效，不建议在未充分回归前开启。
