# 30-Compose数据持久化面试宝典

> 整理时间：2026-10-31　面向：有经验的 Android 工程师（Kotlin / 协程 / Compose 熟练）
> 源码基线：`androidx/androidx@androidx-main` 滚动分支（2026-10 抓取）。涉及模块：`compose/runtime/runtime-saveable`、`compose/ui/ui(androidMain)`、`lifecycle/lifecycle-viewmodel-savedstate`。稳定版可能有差异，版本相关结论见第十四章。
> 结构：全景与关键类 → 源码拆解 → 各层 API → ViewModel/SavedStateHandle → 磁盘层选型 → Compose 衔接 → 坑清单 → Demo 集 → 面试 Q&A（全部给答案） → 版本对照 → 速记卡
> 姊妹篇：`29 Compose 副作用 SideEffect 面试宝典.md`、`29-Compose触摸事件与手势面试宝典.md`

---

## 一、总览：三层持久化与全链路

### 1. 先分清"持久化"这个词在 Compose 语境下指三件不同的事

**面试第一句话必须是分层，否则后面全乱。**

| 层 | 典型载体 | 存到哪 | 跨配置变更（旋转） | 跨进程重建 | 离开组合 |
| --- | --- | --- | --- | --- | --- |
| L1 UI 临时状态 | `remember` | 内存（SlotTable） | 否 | 否 | 丢失 |
| L1 UI 临时状态 | `rememberSaveable` / `rememberSerializable` | Activity 的 saved instance state（Bundle） | 是 | 是 | 丢失 |
| L1+ UI 临时状态 | `SaveableStateHolder.SaveableStateProvider` | 内存 + Bundle | 是 | 是 | **保活** |
| L2 屏幕状态 | `ViewModel` 普通字段 | 内存（ViewModelStore） | 是 | 否 | 随 VM |
| L2 屏幕状态 | `SavedStateHandle` | Bundle | 是 | 是 | 随 VM |
| L3 业务数据 | DataStore / Room / MMKV / File / protobuf | 磁盘 | 是 | 是 | 是 |

判断口诀：**"重建时数据要从哪来"决定用哪层，而不是"数据多大"。** 同一个搜索词，作为 UI 状态放 `rememberSaveable`，作为"上次搜索历史"就是 L3 的 DataStore/Room。

### 2. 全链路图（中划线以上才是"状态恢复"，以下是完全独立的 persist 通道）

```text
用户交互 / 列表滚动 / 输入
        │
        ▼
┌───────────────────────────────────────────────────────────────┐
│ L1 Compose 层                                                  │
│   rememberSaveable / rememberSerializable                     │
│       └─► LocalSaveableStateRegistry                          │
│              └─► DisposableSaveableStateRegistry (ui:android) │
│                     └─► key = "SaveableStateRegistry:<id>"    │
└───────────────────────────────┬───────────────────────────────┘
                                ▼
┌───────────────────────────────────────────────────────────────┐
│ androidx.savedstate：SavedStateRegistry                        │
│   Owner = Activity / Fragment / NavBackStackEntry             │
│   ├─ SavedStateProvider：Compose 的 registry                    │
│   └─ SavedStateProvider：SavedStateHandleController            │
│         key = "androidx.lifecycle.internal.                    │
│                          SavedStateHandlesProvider"            │
│         └─ StateHolder（是个隐藏 ViewModel）                    │
│              └─ Map<vmKey, SavedStateHandle>                   │
└───────────────────────────────┬───────────────────────────────┘
                                ▼ ComponentActivity 触发保存
┌───────────────────────────────────────────────────────────────┐
│ Framework                                                      │
│   ActivityThread.callActivityOnSaveInstanceState               │
│     → ActivityClientRecord.state（Bundle）                     │
│     → 经 Binder 交给 system_server 的 ActivityRecord（icicle）  │
│     → 进程被杀后仍能凭这份 Bundle 重建 Activity                  │
└───────────────────────────────────────────────────────────────┘
                                ╳ 以下与上面完全无关、不走 Bundle
┌───────────────────────────────────────────────────────────────┐
│ L3 磁盘层：DataStore / Room / MMKV / 文件                       │
│   只有业务主观选择才落盘，系统不会替你做                          │
└───────────────────────────────────────────────────────────────┘
```

**两个致命区别要能脱口而出：**

1. **Bundle 通道有 1MB 量级上限，且属于系统机制**（写太多 → `TransactionTooLargeException`）；磁盘通道没有这个限制。
2. **Bundle 通道是"快照"，不是 store**。它是"系统在 Activity 即将可被销毁前问一句：有什么要存"，存的是当前值的一份拷贝；不能当数据库用。

### 3. 关键类对照表（源码定位）

| 类 / 符号 | 模块路径（源码） | 职责 |
| --- | --- | --- |
| `rememberSaveable` | `runtime-saveable/.../saveable/RememberSaveable.kt` | UI 层恢复入口 |
| `SaveableStateRegistry` | `runtime-saveable/.../saveable/SaveableStateRegistry.kt` | 抽象：注册 provider / 消费 restored / performSave |
| `SaveableStateValue` | `runtime-saveable/.../saveable/SaveableStateValue.kt` | 真正存 `Map<key, List<value>>` 的地方 |
| `Saver / autoSaver / mapSaver / listSaver` | `runtime-saveable/.../saveable/{Saver,MapSaver,ListSaver}.kt` | 值 ↔ 可保存形式转换 |
| `rememberSerializable` | `runtime-saveable/.../saveable/RememberSerializable.kt` | 基于 kotlinx.serialization 的新入口 |
| `SaveableStateHolder` | `runtime-saveable/.../saveable/SaveableStateHolder.kt` | 组合退出后仍保活（导航 pagers 依赖） |
| `DisposableSaveableStateRegistry` | `compose/ui/ui/src/androidMain/.../platform/DisposableSaveableStateRegistry.android.kt` | Compose ↔ Android Bundle 桥 |
| `canBeSavedToBundle` | 同上 | **Android 侧可保存类型白名单** |
| `SavedStateHandle` | `lifecycle-viewmodel-savedstate/.../SavedStateHandle.kt` | ViewModel 侧的 KV + Flow |
| `SavedStateHandleController` | `lifecycle-viewmodel-savedstate/.../SavedStateHandleController.kt` | 管理所有 handle 的创建/恢复/落 Bundle |
| `StateHolder`（internal ViewModel） | 同上 | 跨配置变更保留 handle 实例 |

---

## 二、两条重建线的本质区别（最容易被问倒的地方）

| 场景 | Activity | ViewModel 实例 | VM 普通字段 | SavedStateHandle | rememberSaveable | 磁盘数据 |
| --- | --- | --- | --- | --- | --- | --- |
| 配置变更（旋转 / 深色模式 / 语言 / 多窗口尺寸） | 重建 | **保留**（ViewModelStore 经 `NonConfigurationInstances` 传递） | 保留 | 保留 | 从 Bundle 恢复后组合更新 | 在 |
| 进程重建（后台被杀后回到前台 / "不保留活动"） | 重建 | **重建** | **丢失** | 从 Bundle 恢复 | 从 Bundle 恢复 | 在 |
| 用户主动 finish（返回键退出） | 销毁 | 清除（`onCleared`） | 丢失 | 丢失 | 丢失 | 在 |
| 相同 Activity 的新实例（再次 startActivity） | 新建 | 新实例 | 丢失 | 丢失 | 丢失 | 在 |

**推论（必答）：**

- "ViewModel 能扛旋转"≠"ViewModel 能做持久化"。进程重建时 ViewModel 会被重新创建，字段全部回到初始值，只有 `SavedStateHandle` 里的东西回来了。
- Android 并不会在你返回退出时调用 `onSaveInstanceState`（因为没有"将来要恢复"的预期），所以**不要把 Bundle 当"退出前的存档点"**，草稿类数据必须写磁盘。
- 调试手段：开发者选项 **"不保留活动（Don't keep activities）"** —— 它模拟的是"每次离开即调用保存 + 回来时重建"，是验证 `rememberSaveable` / `SavedStateHandle` 是否正确的最快开关。
- `SavedStateHandleController.performRestore()` 在宿主生命周期到达 `ON_CREATE` 时被调用（`getOrCreate` 里若已 CREATED 则立刻执行，否则注册一次性的 `LifecycleObserver`），所以**不要在 `Activity.onCreate` 之前碰它**。

---

## 三、Compose 层 API 速查

### 1. remember vs rememberSaveable vs rememberSerializable

| API | 参数 | 保存位置 | 恢复触发 | 适用场景 |
| --- | --- | --- | --- | --- |
| `remember` | key(s) | SlotTable | 无（只能就地复用） | 滚动中不需要长期存活的中间对象、Animator 等 |
| `rememberSaveable(vararg inputs, saver, init)` | inputs / saver | Bundle | Activity/进程重建 | 少量 UI 状态：展开/收起、Tab 选中项、输入草稿 |
| `rememberSaveable(..., stateSaver, init): MutableState<T>` | stateSaver | Bundle | 同上 | 保存可变的 `mutableStateOf` 值本身 |
| `rememberSerializable(vararg inputs, configuration, init)` | KSerializer | Bundle（序列化后） | 同上 | `@Serializable` 数据类，不想写 Parcelize/Saver |

`rememberSerializable` 内部就是给 `rememberSaveable` 套一层 `serializableSaver`，走的仍是同一条通道：

```kotlin
// RememberSerializable.kt（摘）
private fun <Serializable> serializableSaver(
    serializer: KSerializer<Serializable>,
    configuration: SavedStateConfiguration = SavedStateConfiguration.DEFAULT,
): Saver<Serializable, SavedState> = Saver(
    save = { original -> encodeToSavedState(serializer, original, configuration) },
    restore = { savedState -> decodeFromSavedState(serializer, savedState, configuration) },
)
```

> 注意：它是 `runtime-saveable` 里 Copyright 2025 的新成员，依赖 `androidx.savedstate.serialization` 与 `kotlinx.serialization`。老项目/低版本 Compose 上不存在，**面试时先说"要看版本"，不要当成通用答案**。

### 2. Saver 家族

| API | 产出 | 特点 |
| --- | --- | --- |
| `autoSaver()` | `Saver<Any?, Any>` | `save = { it }`, `restore = { it }`，不做转换；`rememberSaveable` 不带 saver 时的默认值 |
| `Saver(save, restore)` | 自定义 | `save` 在 `SaverScope` 中，可调用 `canBeSaved()` 自检；返回 `null` 表示"不保存" |
| `mapSaver` | 把对象转为 `Map<String, Any?>` | 内部基于 `listSaver`（key/value 扁平成 list），带 `'non-zero remainder'` 校验 |
| `listSaver` | 把对象转为 `List<Saveable>` | 逐项 `require(canBeSaved(item))`；空 list 返回 `null`（=不保存） |
| `@Parcelize Parcelable` | 直接可存 | 无需 Saver，走 `canBeSavedToBundle` 的 Parcelable 分支 |

`Saver` 的契约两条：**`save` 返回 `null` → 该值不写入 Bundle；`restore` 返回 `null` → 恢复失败，退回 `init()` 重新计算。**

### 3. 组合外的接口：`SaveableStateRegistry`

```kotlin
public interface SaveableStateRegistry {
    public fun consumeRestored(key: String): Any?          // 一次性消费，取走后不能再取
    public fun registerProvider(key: String, valueProvider: () -> Any?): Entry
    public fun canBeSaved(value: Any): Boolean
    public fun performSave(): Map<String, List<Any?>>
    public interface Entry { public fun unregister() }
}
public val LocalSaveableStateRegistry: ProvidableCompositionLocal<SaveableStateRegistry?> =
    staticCompositionLocalOf<SaveableStateRegistry?> { null }   // 默认 null
```

**`LocalSaveableStateRegistry` 默认是 `null`** —— 这解释了三件事：

1. 脱离 `ComposeView`（比如纯 Compose for Desktop / 没有任何 `AbstractComposeView` 的宿主）时，`rememberSaveable` 会退化成 `remember`（值仍然在组合内记忆，但不跨重建）。
2. 自定义预览 / 单测里如果想模拟"恢复"，可以自己 `CompositionLocalProvider(LocalSaveableStateRegistry provides SaveableStateRegistry(...))`。
3. 同一个 key 可以有多个 provider（`performSave` 返回的是 `Map<String, List<Any?>>`），恢复时按注册顺序逐个 `consumeRestored`，先注册的先消费。

---

## 四、`rememberSaveable` 源码级拆解

### 1. 源码（简化过排版，逻辑未改）

```kotlin
// RememberSaveable.kt（androidx-main）
@Composable
public fun <T : Any> rememberSaveable(
    vararg inputs: Any?,
    saver: Saver<T, out Any> = autoSaver(),
    key: String? = null,        // ← 注：主线已标记 @Deprecated，见第十四章
    init: () -> T,
): T {
    val compositeKey = currentCompositeKeyHashCode
    val finalKey = if (!key.isNullOrEmpty()) key else compositeKey.toString(MaxSupportedRadix) // radix 36
    val registry = LocalSaveableStateRegistry.current

    val holder = remember {
        // 1) 先尝试从 registry 恢复
        val restored = registry?.consumeRestored(finalKey)?.let { saver.restore(it) }
        val finalValue = restored ?: init()        // 2) 恢复不到就初始化
        SaveableHolder(saver, registry, finalKey, finalValue, inputs)
    }

    val value = holder.getValueIfInputsDidntChange(inputs) ?: init()   // 3) inputs 变化 → 重置
    SideEffect { holder.update(saver, registry, finalKey, value, inputs) } // 4) 同步最新引用
    return value
}

private class SaveableHolder<T>(...) : SaverScope, RememberObserver {
    private val valueProvider = { with(saver) { save(value) } }

    private fun register() {
        registry?.let {
            it.requireCanBeSaved(valueProvider())        // 5) 注册时立即做可保存性校验！
            entry = it.registerProvider(key, valueProvider)
        }
    }
    override fun onRemembered() = register()             // 6) 进入组合 → 注册 provider
    override fun onForgotten() { entry?.unregister() }   // 7) 离开组合 → 注销，再也不保存
    override fun onAbandoned() { entry?.unregister() }
}
```

### 2. 七条结论

1. **默认 key 来自组合位置**（`currentCompositeKeyHashCode.toString(36)`），不是 inputs。所以"同一行代码 + 同一位置的多次重建"才能对上；`LazyColumn` 里同一个 composable 复用不同 item 时，位置 key 相同，靠 `SaveableStateHolder` 之类的机制才能区分。
2. **恢复是一次性消费**：`consumeRestored` 取走即删，`SaveableStateValue` 里 `restored?.remove(key)`；而当同一个 key 有多个值时，它保留剩余的尾部（`ArrayList(list.subList(1, list.size))`），供后续 provider 消费。
3. **inputs 变化 = 重置，不是"重新 key"**：`getValueIfInputsDidntChange` 用 `contentEquals` 比对，不等就重跑 `init()`。**但官方文档明确写了：`state restoration DOES NOT validate against inputs provided before value was saved`** —— 恢复时不校验 inputs，所以"以 userId 为 input，但上次保存的是另一个 userId 的状态"，照样把旧值还给你。这是最阴的一类 bug。
4. **校验发生在注册时**，不是保存时。存不可保存的类型会在第一次组合时直接抛 `IllegalArgumentException: xxx cannot be saved using the current SaveableStateRegistry...`，而非等到旋转屏幕才崩（这点对排查很关键：错误信息指明的是"注册时刻的值"）。
5. **保存是懒的**：保存时遍历 provider，**此刻才调用 lambda 取值**（`SaveableStateValue.value` getter 里 `list[0].invoke()`）。得到的永远是最新值，而不是注册时的快照。
6. **离开组合就注销**：`onForgotten` / `onAbandoned` 都会 `unregister()`。这解释了"为什么 `if (visible) { var x by rememberSaveable { 0 } }` 一旦 `visible=false` 之后即使再变 true 也是初值"。想要跨越"组合退出"保活，必须用 `SaveableStateHolder`。
7. **乐观重组的影响**：`SideEffect` 只在成功 apply 后执行，`update()` 里判断 registry 或 key 变化才重新注册 —— 保证被丢弃的组合不会污染 registry。

### 3. 不可用 `mutableStateListOf` 直接套 `stateSaver`

`mutableStateSaver` 明确要求 `state is SnapshotMutableState<T>`；`SnapshotStateList`（`mutableStateListOf` 的产物）不是它，直接传会抛：

```text
java.lang.IllegalStateException:
If you use a custom MutableState implementation you have to write a custom Saver and pass it as a saver param to rememberSaveable()
```

同理，**自定义 `SnapshotMutationPolicy` 的 `MutableState` 也不可存**（`canBeSavedToBundle` 只允许 `neverEqualPolicy` / `structuralEqualityPolicy` / `referentialEqualityPolicy` 三者之一）。

---

## 五、桥到 Android：什么能存，什么不能存

### 1. 白名单源码

```kotlin
// DisposableSaveableStateRegistry.android.kt
private fun canBeSavedToBundle(value: Any): Boolean {
    if (value is SnapshotMutableState<*>) {              // 1) State 容器
        val policy = value.policy
        if (policy !== neverEqualPolicy<Any?>() &&
            policy !== structuralEqualityPolicy<Any?>() &&
            policy !== referentialEqualityPolicy<Any?>()) return false
        val stateValue = value.value
        return stateValue == null || canBeSavedToBundle(stateValue)   // 递归校验内部值
    }
    // 2) lambda 即使实现了 Serializable 也不能存（这是专门踩过坑加的判断）
    if (value is Function<*> && value is Serializable) return false
    // 3) Parcelable / Serializable（String、Int 等装箱类型都是 Serializable）
    if (value is Parcelable || value is Serializable) return true
    // 4) 少数不实现上述接口的 Bundle 兼容类型
    if (value is Binder || value is Size || value is SizeF || value is SparseArray<*>) return true
    return false
}
```

**白名单速记：基础装箱类型 + String + Parcelable + Serializable + `Binder/Size/SizeF/SparseArray`。**

**黑名单要背下来：**

| 不能存 | 原因 / 后果 |
| --- | --- |
| `Bitmap` | 不是 Serializable/Parcelable（Parcelable 的是 `Bitmap` 在 framework 里其实是可以的，但 Compose 白名单不含，且体积灾难）→ 抛 `IllegalArgumentException` |
| lambda / function reference | 特判拦截，注释写明"crash on save" |
| `SnapshotStateList`（`mutableStateListOf`） | 不是 `SnapshotMutableState`，又没有内置 Saver |
| 自定义 policy 的 State | policy 不可序列化 |
| 大对象 / 大列表 | 技术可行但要过 1MB 量级的 Binder 限制 |
| `NavController`、`ViewModel`、`Context`、`View` | 语义错误：它们有自己生命周期，恢复出来的是死物 |

### 2. 多 ComposeView 同名 id 的经典事故

```kotlin
// DisposableSaveableStateRegistry.android.kt（摘注释）
// The view id of AbstractComposeView is used as a key for SavedStateRegistryOwner. If there are
// multiple AbstractComposeViews in the same Activity/Fragment with the same id (or with no id)
// this means only the first view will restore its state. There is also an internal mechanism to
// provide such id not as an Int to avoid ids collisions via view's tag.
val id = idFromTag ?: composeView.id.toString()
val key = "SaveableStateRegistry:$id"
```

结论：**同一个 Activity/Fragment 里放多个没有唯一 id 的 `ComposeView`，只有第一个的状态能恢复。** 解决办法是给每个 `ComposeView` 独立 id（或复用 Compose 提供的 tag 机制）。这条在"混合 View/Compose 页面状态丢了"的排查里非常实用。

### 3. 为什么要用 `ParcelableMapHolder` 包一层

源码注释讲得很清楚：Android 的 `Parcel.writeValue` **先匹配 `Map` 接口，再匹配 `Serializable`/`Parcelable`** —— 如果一个类实现了 `Map`，会被当成普通 `HashMap` 走 `writeMapInternal` 序列化，从而**绕过自定义的 Parcelable 实现**。所以 `ScatterMapWrapper` 必须实现 `JvmSerializable` 来通过 `canBeSaved` 检查，同时 `ParcelableMapHolder` 用持有（而非实现）的方式保住自定义 parcel 逻辑。这是一个可以体现"读过源码"的细节加分项。

---

## 六、`SaveableStateHolder`：让状态跨越"组合退出"

### 1. 它解决什么问题

`rememberSaveable` 一旦组合退出就注销 provider，状态随之丢失。但导航、Tab、Pager 场景要求：**返回/切回时，滚动位置、展开状态还在**。这就是 `SaveableStateHolder` 的职责。

### 2. 源码要点

```kotlin
@Composable
public fun rememberSaveableStateHolder(): SaveableStateHolder =
    rememberSaveable(saver = SaveableStateHolderImpl.Saver) { SaveableStateHolderImpl() }
        .apply { parentSaveableStateRegistry = LocalSaveableStateRegistry.current }

private class SaveableStateHolderImpl(
    private val savedStates: MutableMap<Any, Map<String, List<Any?>>> = mutableMapOf()
) : SaveableStateHolder {
    @Composable
    override fun SaveableStateProvider(key: Any, content: @Composable () -> Unit) {
        ReusableContent(key) {
            val registry = remember {
                require(canBeSaved(key)) { "Type of the key $key is not supported..." }
                SaveableStateRegistryWrapper(base = SaveableStateRegistry(savedStates[key], canBeSaved))
            }
            CompositionLocalProvider(
                LocalSaveableStateRegistry provides registry,
                LocalSavedStateRegistryOwner provides registry,
                content = content,
            )
            DisposableEffect(Unit) {
                require(key !in registries) { "Key $key was used multiple times" }
                savedStates -= key
                registries[key] = registry
                onDispose {
                    if (registries.remove(key) === registry) {
                        savedStates[key] = registry.performSave()   // ← 退出组合时主动 performSave
                    }
                }
            }
        }
    }
    override fun removeState(key: Any) { ... }

    companion object {
        val Saver = Saver(
            save = { holder ->
                holder.registries.forEach { key, r -> holder.savedStates[key] = r.performSave() }
                holder.savedStates.values.removeAll { it.isEmpty() }  // 空的丢掉，省 Bundle
                holder.savedStates.ifEmpty { null }
            },
            restore = { savedStates -> SaveableStateHolderImpl(savedStates) },
        )
    }
}
```

**四条结论：**

1. **每个 key 一个子 registry**，退出时 `performSave()` 把整棵子树的值抓进内存 map；再次进入时用它构造新 registry，于是 `rememberSaveable` 消费到旧值。
2. **key 必须能进 Bundle**（`require(canBeSaved(key))`），**且同一个 holder 内不能重复**（`"Key $key was used multiple times"`）。
3. **holder 自身也被 `rememberSaveable(saver = Saver)` 包着** → 内存 map 会写进 Bundle → 所以**进程重建后仍能恢复**（注意：空 map 会被丢弃，对应 keys 也就恢复不了）。
4. `removeState(key)` 显式丢弃 —— 导航里"目标已从返回栈移除"就必须调用，否则内存泄漏 + 状态错误。

> `Navigation Compose` 就是靠它为 back stack 上的每个 destination 保状态的（见 Demo 7）。

## 七、ViewModel 与 SavedStateHandle 层

### 1. `SavedStateHandle` 在 AndroidX 主线里长什么样

```kotlin
// SavedStateHandle.kt（androidx-main，已是 expect class，KMP 化）
public expect class SavedStateHandle {
    public operator fun contains(key: String): Boolean
    public fun <T> getStateFlow(key: String, initialValue: T): StateFlow<T>
    public fun <T> getMutableStateFlow(key: String, initialValue: T): MutableStateFlow<T>
    public fun keys(): Set<String>
    public operator fun <T> get(key: String): T?
    public operator fun <T> set(key: String, value: T?)          // throws IllegalArgumentException 类型不可存
    public fun <T> remove(key: String): T?
    public fun setSavedStateProvider(key: String, provider: SavedStateProvider)
    public fun clearSavedStateProvider(key: String)
    public fun asContainer(): SavedStateContainer
    public fun getOrCreateContainer(key: String): SavedStateContainer
    public fun getOrCreateSavedStateHandle(key: String): SavedStateHandle   // 嵌套 handle
}
```

三个容易忽略的点：

- `getStateFlow` 拿到的 `StateFlow` **在 `set()` 同名 key 时会被更新**；反过来 `getMutableStateFlow` 改 flow 的 value 也会写回 handle —— 二者是同一个 key 的两种访问方式。
- **同一 key 上 `getMutableStateFlow` 与 `getLiveData` 互斥**，混用抛 `IllegalStateException`（源码注释明确）。
- `Parcelable` 数组会发生**类型擦除**：恢复后是 `Array<Parcelable>`，直接强转成 `Array<CustomParcelable>` 会 `ClassCastException`。正确做法是先取 `Array<Parcelable>` 再逐个 cast（源码注释给了完整示例）。

### 2. 谁在管这些 handle：`SavedStateHandleController`

```
+---------------------------------+        +---------------------------------+
|     SavedStateRegistryOwner     |        |       ViewModelStoreOwner       |
+----------------+----------------+        +----------------+----------------+
                 |                                          |
                 v  registerProvider(SAVED_STATE_KEY)       v scopes
+----------------+----------------+                         |
|    SavedStateHandleController   |<------------------------+
+----------------+----------------+
                 |
                 v holds lazily
+----------------+----------------+
|        StateHolder : ViewModel  |  <-- 靠 ViewModel 跨配置变更存活
+----------------+----------------+
                 |
                 +====> [ViewModel key A] ---> SavedStateHandle A
                 +====> [ViewModel key B] ---> SavedStateHandle B

SAVED_STATE_KEY = "androidx.lifecycle.internal.SavedStateHandlesProvider"
```

落 Bundle 时会同时照顾"还没重建的 ViewModel"：

```kotlin
override fun saveState(): SavedState = savedState {
    restoredState?.let { putAll(it) }                       // 保留尚未重建 VM 的旧状态
    for ((key, handle) in stateHolder.handles) {            // 活跃 VM 的状态优先
        val savedState = handle.asContainer().saveState()
        if (savedState.read { !isEmpty() }) putSavedState(key, savedState)
    }
    isRestored = false                                      // 允许下次再恢复一次
}
```

**面试可以顺出来的两点：**

1. `StateHolder` 本身是一个 `internal` ViewModel → 它天然跨配置变更存活 → **旋转不会丢 handle 实例**；而 `onCleared` 后置位 `isCleared`，下次访问会重建 `StateHolder`，防止持有过期 handle 造成泄漏。
2. `saveState()` 里 `putAll(restoredState)` 的用意：进程重建后如果用户还没进第二个页面，那第二个页面的 ViewModel 尚未创建，**它的旧状态不能被丢掉**，所以要原样带回 Bundle。这也是"为什么有时回栈深处页面的状态还能救回来"的答案。

### 3. Compose 里 ViewModel 的作用域

| owner | 获取方式 | 清理时机 |
| --- | --- | --- |
| Activity | `viewModel()` | Activity finish（非配置变更） |
| Fragment | `viewModel()` | Fragment 销毁 |
| `NavBackStackEntry` | `hiltViewModel()` / `viewModel()` 在 `NavHost` route 作用域内调用 | 该 destination 出栈被销毁 |

关键点：**在 `NavHost` 的 composable 体内调用 `viewModel()`，作用域默认是当前的 `NavBackStackEntry`**，所以返回即清理 —— 这是很多"返回后再进来数据没了 / 反而还在"的疑问的答案。想让它活在 Activity 级，要显式传 `viewModelStoreOwner = LocalViewModelStoreOwner.current`（Activity）。

### 4. 自定义 Factory 时如何拿到 handle

```kotlin
// ViewModel 2.x CreationExtras 写法
class MyVm(private val savedStateHandle: SavedStateHandle, private val repo: Repo) : ViewModel()

val factory = viewModelFactory {
    initializer {
        MyVm(
            savedStateHandle = this.createSavedStateHandle(),   // CreationExtras 扩展
            repo = ServiceLocator.repo,
        )
    }
}
val vm: MyVm = viewModel(factory = factory)
```

Hilt 场景无需手工 `@Provides`，`@HiltViewModel` + 构造器里声明 `SavedStateHandle` 即可。

---

## 八、磁盘层：四种主流方案的取舍

### 1. 方案对比表

| 维度 | SharedPreferences | DataStore(Preferences) | DataStore(Proto) | Room | MMKV |
| --- | --- | --- | --- | --- | --- |
| 存储格式 | XML | protobuf（无 schema key set） | protobuf（强 schema） | SQLite | mmap + protobuf |
| 类型安全 | 无 | 弱（key 类型有限） | 强 | 强（编译期校验 SQL） | 弱 |
| 读写 API | 同步 get / `commit` 同步写 / `apply` 异步 | `Flow` + suspend | 同左 | DAO suspend / `Flow` / `PagingSource` | 同步 |
| 线程模型 | `apply` 走 QueuedWork，主线程可能撞 ANR | 单 actor 串行，IO 线程 | 同左 | 默认禁主线程查询 | 同步，无跨线程切换开销 |
| 一致性 | 无事务，`apply` 与 `commit` 混用易乱 | 单进程内 read-modify-write 原子 | 同左 | SQLite 事务，最稳 | 单 key 原子，跨 key 无事务 |
| 异常处理 | 静默失败 | `IOException` 需 catch，否则 Flow 终止 | 同左 + `CorruptionHandler` | Migration 失败 | 自带 CRC + `mmkv` 有恢复策略 |
| 迁移能力 | — | `SharedPreferencesMigration` | proto→proto 需手写 | `Migration` / `AutoMigration` | `importFromSharedPreferences` |
| 跨进程 | `MODE_MULTI_PROCESS` 已废弃不可用 | **不支持**（官方实验性多进程实现已被弃用） | 同左 | 需 ContentProvider/单进程 ContentProvider 封装 | **支持**（mmap + 文件锁） |
| 适用场景 | 遗留代码 | 小体量 KV、**SP 的官方替代品** | 中等结构化配置 | 大量/关系型/查询/分页 | 高频写、要求极低延迟、跨进程 KV |

**选型结论（一句话）：配置与小 KV → DataStore Preferences；结构化且要类型安全 → DataStore Proto；业务数据/列表/关系查询 → Room；极高频同步写 + 跨进程 → MMKV；不要再新增 SharedPreferences 代码。**

### 2. DataStore 的运行模型（说清这五条就够了）

1. **单实例共轭：** 同一个文件上同时激活两个 DataStore 实例会抛 `IllegalStateException: There are multiple DataStores active for the same file`。因此必须用 **Koin/Hilt 单例**或顶层 `val xxxDataStore by preferencesDataStore(name)`（`Preferences` 单例委托在 Android 上是 per-file 单例）。
2. **串行 + 原子：** 内部是一个 actor（协程 + Channel），所有 `updateData {}` 串行执行，保证"读—改—写"不被并发打断；写盘采用 **先写临时文件、再 `atomic move` 覆盖**的方式，避免写一半进程死掉导致文件损坏。
3. **异常要 catch：** 读 Flow 上要做：`catch (ioe: IOException) { if (ioe is IOException) emit(emptyPreferences()) else throw ioe }`，否则一次 IO 异常会永久终止这个 Flow（`FileNotFoundException` 属于 IOException）。
4. **首次读取要等文件加载完**，即 `data.first()` 会 suspend 到磁盘内容读完；不要在 `Activity.onCreate` 主线程阻塞式等待。
5. **不适合放大数据**：整个文件内容被反序列化进内存并每次整体重写。大对象、列表请用 Room。

### 3. Room 与 Compose 的配合要点

- DAO 返回 `Flow<T>`：底层是 Room 的 InvalidationTracker，表变更自动重发查询 → 天然适配 Compose 的响应式 UI。
- 主线程查询默认禁止；`allowMainThreadQueries()` 只是给测试和小 sample 用。
- `@Transaction` 保证多语句原子；`@Upsert` 简化插入或更新。
- 迁移：`exportSchema = true` 导出 JSON → `@AutoMigration(from = 1, to = 2)` 处理简单变更 → 复杂变更写 `Migration` → 开发期可用 `fallbackToDestructiveMigration()`，**线上慎用**（会清库）。
- Room 的数据**不要塞进 `rememberSaveable`**：它既可能超 Bundle 上限，也违背分层，UI 只应持有 id / 页码等"指针"。

---

## 九、Compose 与数据层的衔接（这是面试最能拉开差距的地方）

### 1. 收集 Flow 的正确姿势

```kotlin
// ✅ 生命周期感知：页面不可见时停止收集（默认 STARTED）
val uiState by viewModel.uiState.collectAsStateWithLifecycle()
// 需要更严格时可指定 minActiveState（如 RESUMED）
val uiState by viewModel.uiState.collectAsStateWithLifecycle(
    lifecycleOwner = LocalLifecycleOwner.current,
    minActiveState = Lifecycle.State.RESUMED,
)
```

| 写法 | 问题 |
| --- | --- |
| `flow.collectAsState(initial)` | 页面进后台仍继续收集，白耗 CPU/内存，还可能弹无焦点的 Snackbar/Toast |
| `LaunchedEffect { flow.collect { state = it } }` | 等价于上面的旧写法，且多一层样板代码 |
| `collectAsStateWithLifecycle` | 推荐，来自 `androidx.lifecycle:lifecycle-runtime-compose` |

### 2. ViewModel 侧把冷流转热流的默认写法

```kotlin
val uiState: StateFlow<UiState> = combine(query, results) { q, r -> UiState(q, r) }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),  // 关键：留 5s 宽限期扛住旋转
        initialValue = UiState(),
    )
```

`WhileSubscribed(5000)` 的理由是 Compose 在配置变更时会短暂"取消订阅再订阅"，没有宽限期会导致上游被取消重试（例如重新发起一次数据库/网络的装载）。

### 3. 谁负责"写"

| 场景 | 正确写法 | 反例 |
| --- | --- | --- |
| 按钮提交 | `onClick` → `rememberCoroutineScope().launch { vm.save() }` 或直接把事件抛给 VM | 在 composable 体内直接 `scope.launch` |
| 输入联想/搜索 | VM 内 `query` 用 `debounce(300)` 后落 DataStore/Room | 在 composable 里 `LaunchedEffect(text) { writeIt(text) }`（每次重组都可能重复） |
| 离开页面保存草稿 | `DisposableEffect(lifecycleOwner) { observer ON_STOP → vm.flushDraft(); onDispose { removeObserver } }` | 靠 `onDispose { save() }`（可见性不等于组合退出，且参数可能过期） |
| 状态同步给外部 SDK | `SideEffect { analytics.setUserProperty(...) }` | 在组合体内直接写全局单例 |

一个常考组合拳：**搜索框去抖 + 持久化搜索历史**：UI 层只用 `rememberSaveable` 之类的东西承接"当前输入"，去抖与落盘全部下沉到 VM；否则重组一多就写出重复历史。

---

## 十、坑清单（按出现频率排序）

| # | 坑 | 后果 | 正确做法 |
| --- | --- | --- | --- |
| 1 | 把整份列表/网络数据塞进 `rememberSaveable` | 超 Bundle 上限 → `TransactionTooLargeException`；UI 卡顿 | 只存"指针"：id、页码、选中项、滚动位置 |
| 2 | `rememberSaveable` 放在 `LazyColumn` 的 item 里指望保活 | item 退出组合即注销，滚回来丢失 | 放到上层 VM/`UiState`，或用稳定 key + `SaveableStateProvider` |
| 3 | 用 `mutableStateListOf` + `stateSaver` | `IllegalStateException: custom MutableState implementation` | 自定义 `listSaver`，或 `@Parcelize` 元素类 |
| 4 | 保存 lambda / Bitmap / Context | 要么被白名单特判拦截，要么直接崩 | 存 id 或原始可序列化字段 |
| 5 | 以 `inputs` 作为"数据隔离"的手段 | 恢复时不校验 inputs，可能拿到别的实体状态 | inputs 只用于"重置"，不要把不同实体的状态挂在同一处；必要时把 id 写进自定义 Saver 的 restore 校验 |
| 6 | 依赖"退出时保存" | 用户返回 finish 不会走 restore path，草稿丢失 | 草稿用 `ON_STOP` 主动落盘到 DataStore/Room |
| 7 | ViewModel 普通字段被当成持久化 | 进程死亡后全部回到初始值 | 需要跨进程恢复的字段一律进 `SavedStateHandle` 或磁盘 |
| 8 | 在 composable 里直接读/写 DataStore | 重组重复执行、数据竞争、难以测试 | 读：`collectAsStateWithLifecycle`；写：事件回调 → VM |
| 9 | 同一 key 混用 `getMutableStateFlow` 与 `getLiveData` | `IllegalStateException` | 二选一 |
| 10 | `Array<CustomParcelable>` 直接受 | 类型擦除 → `ClassCastException` | 取 `Array<Parcelable>` 再逐元素 cast |
| 11 | 同一 Activity 多个无 id 的 `ComposeView` | 只有第一个能恢复状态 | 给每个 ComposeView 显式唯一 id |
| 12 | 同一文件 new 两个 DataStore 实例 | `IllegalStateException: multiple DataStores active` | 用 DI 单例或 `preferencesDataStore` 委托 |
| 13 | DataStore Flow 不处理 `IOException` | 一次 IO 错误后永久收不到数据 | `catch` 后 `emit(emptyPreferences())` |
| 14 | 用 `LaunchedEffect(Unit)` 做"只加载一次" | 组合退出重进（导航返回、分支切换）会重跑 | 幂等标记/加载状态下沉到 VM |
| 15 | 忘记 `fallbackToDestructiveMigration` 只在 debug 开 | 线上静默清库 | 用 `Migration` + `exportSchema`，把 destructive 限制在 dev variant |

---

## 十一、Demo 集

### Demo 1：自定义 Saver（最推荐的可控写法）

```kotlin
data class FilterUi(val keyword: String, val onlyVip: Boolean, val sort: Sort)
enum class Sort { TIME, PRICE }

val FilterUiSaver = run {
    val KEYWORD = "keyword"; val VIP = "vip"; val SORT = "sort"
    mapSaver(
        save = { mapOf(KEYWORD to it.keyword, VIP to it.onlyVip, SORT to it.sort.name) },
        restore = { m ->
            FilterUi(
                keyword = m[KEYWORD] as String,
                onlyVip = m[VIP] as Boolean,
                sort = Sort.valueOf(m[SORT] as String),
            )
        },
    )
}

@Composable
fun FilterBar(onSubmit: (FilterUi) -> Unit) {
    var filter by rememberSaveable(stateSaver = FilterUiSaver) {
        mutableStateOf(FilterUi("", false, Sort.TIME))
    }
    // ... UI
}
```

### Demo 2：`mutableStateListOf` 的正确保存

```kotlin
@Parcelize
data class Chip(val id: String, val text: String) : Parcelable

@Composable
fun Chips() {
    val items = rememberSaveable(saver = listSaver(
        save = { it.toList() },                       // Chip 是 Parcelable，元素天然可存
        restore = { it.toMutableStateList() },        // 恢复到 SnapshotStateList
    )) { mutableStateListOf<Chip>() }
}
```

### Demo 3：ViewModel + SavedStateHandle + StateFlow（承上启下的标准骨架）

```kotlin
class SearchViewModel(
    private val savedStateHandle: SavedStateHandle,
    private val repo: SearchRepository,
) : ViewModel() {

    // 查询词：进 bundle，进程死亡也能回来；写流即写 handle
    val query: StateFlow<String> = savedStateHandle.getStateFlow(KEY_QUERY, "")

    private val _history = MutableStateFlow<List<String>>(emptyList())
    val history: StateFlow<List<String>> = _history.asStateFlow()

    @OptIn(FlowPreview::class)
    val result: StateFlow<List<Hit>> = query
        .debounce(300)
        .distinctUntilChanged()
        .filter { it.length >= 2 }
        .flatMapLatest { repo.search(it).catch { emit(emptyList()) } }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    fun onQueryChanged(value: String) {
        savedStateHandle[KEY_QUERY] = value          // 等价于 set(key, value)
    }

    init {
        viewModelScope.launch {
            query.debounce(800).distinctUntilChanged().filter { it.isNotBlank() }
                .collect { repo.appendHistory(it) }  // 落 DataStore/Room
        }
        viewModelScope.launch { repo.historyFlow().collect { _history.value = it } }
    }

    companion object { const val KEY_QUERY = "query" }
}

@Composable
fun SearchScreen(vm: SearchViewModel = viewModel()) {
    val result by vm.result.collectAsStateWithLifecycle()
    val history by vm.history.collectAsStateWithLifecycle()
    val query by vm.query.collectAsStateWithLifecycle()
    SearchContent(
        query = query,
        result = result,
        history = history,
        onQueryChanged = vm::onQueryChanged,
    )
}
```

### Demo 4：DataStore Preferences（定义、迁移、异常兜底）

```kotlin
private val Context.historyDataStore by preferencesDataStore(
    name = "search_history",
    produceMigrations = { context ->
        // SP → DS 一次性迁移，迁移完成自动删除旧 SP 文件
        listOf(SharedPreferencesMigration(context, "sp_search_history"))
    },
)

object HistoryKeys { val HISTORY = stringSetPreferencesKey("history") }

class HistoryRepository(private val context: Context) {

    companion object { private const val MAX = 20 }

    val history: Flow<List<String>> = context.historyDataStore.data
        .catch { if (it is IOException) emit(emptyPreferences()) else throw it }
        .map { it[HistoryKeys.HISTORY]?.toList() ?: emptyList() }

    // 注意：stringSet 不保证顺序；若要严格的最近优先顺序，请用 Proto DataStore 或 Room 存 List
    suspend fun append(word: String) {
        context.historyDataStore.edit { prefs ->
            val set = prefs[HistoryKeys.HISTORY].orEmpty().toMutableSet()
            set += word
            if (set.size > MAX) set.removeAll(set.take(set.size - MAX).toSet())
            prefs[HistoryKeys.HISTORY] = set
        }
    }
}
```

### Demo 5：Room + Compose

```kotlin
@Entity
data class Draft(@PrimaryKey val id: String, val body: String, val updatedAt: Long)

@Dao
interface DraftDao {
    @Query("SELECT * FROM draft WHERE id = :id")
    fun observe(id: String): Flow<Draft?>

    @Upsert
    suspend fun upsert(draft: Draft)
}

class DraftViewModel(id: String, dao: DraftDao) : ViewModel() {
    val draft: StateFlow<DraftUi> = dao.observe(id)
        .map { DraftUi(it?.body.orEmpty()) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), DraftUi(""))

    fun onBodyChanged(text: String) {
        viewModelScope.launch(Dispatchers.IO) {   // 写入不再 debounce，靠 DB 事务保证
            dao.upsert(Draft(id, text, System.currentTimeMillis()))
        }
    }
}

@Composable
fun EditorScreen(vm: DraftViewModel) {
    val draft by vm.draft.collectAsStateWithLifecycle()
    TextField(value = draft.body, onValueChange = vm::onBodyChanged)
}
```

### Demo 6：用 `SaveableStateHolder` 手写 Tab 保活

```kotlin
@Composable
fun TabHost(tabs: List<Tab>) {
    var current by rememberSaveable { mutableIntStateOf(0) }
    val holder = rememberSaveableStateHolder()
    Column {
        TabRow(selectedTabIndex = current) {
            tabs.forEachIndexed { i, t -> Tab(selected = current == i, onClick = { current = i }, text = { Text(t.title) }) }
        }
        holder.SaveableStateProvider(tabs[current].key) {
            tabs[current].content()          // 内部 rememberSaveable / LazyListState 会被保活
        }
    }
}
```

> 要点：切走 Tab 后 `SaveableStateProvider` 会把子树状态抓进内存，再次进入时用它构造新的子 registry；只有调用 `holder.removeState(key)` 才会真正丢弃。

### Demo 7：Navigation Compose 的 `saveState` / `restoreState`

```kotlin
NavHost(navController, startDestination = "home") {
    composable("home") { HomeScreen { navController.navigate("detail/$it") {
        popUpTo("home") { saveState = true }   // 栈顶弹出时保存 entry 的状态
        launchSingleTop = true
        restoreState = true                    // 回来时恢复
    } } }
    composable("detail/{id}") { DetailScreen() }
}
```

底层依赖的就是 `SaveableStateHolder`：每个 destination 对应一个 `NavBackStackEntry`，退出时会 `performSave()` 到内存，`restoreState` 时用同一个 entry 组合回来。

### Demo 8：状态恢复的单测

```kotlin
class RestoreTest {
    @get:Rule val compose = createComposeRule()
    private val restorationTester = StateRestorationTester(compose)

    @Test
    fun counterRestored() {
        restorationTester.setContent {
            var count by rememberSaveable { mutableIntStateOf(0) }
            Button(onClick = { count++ }) { Text("$count") }
        }
        compose.onNodeWithText("0").performClick()
        compose.onNodeWithText("1").assertExists()

        restorationTester.emulateSavedInstanceStateRestore()   // 模拟重建

        compose.onNodeWithText("1").assertExists()             // 值仍在
    }
}
```

## 十二、面试 Q&A（40 题，全部附答案）

**Q1 `remember` 与 `rememberSaveable` 的本质区别是什么？**
答：`remember` 只在 slot table 里存对象，能力限于"重组之间不丢"；`rememberSaveable` 额外把值登记进 `SaveableStateRegistry`，再由 Android 侧的 `DisposableSaveableStateRegistry` 写进 Activity 的 saved instance state（Bundle），因此能跨配置变更与进程死亡。实现上它比 `remember` 多做了三件事：`consumeRestored` 取值、`registerProvider` 登记 provider、`RememberObserver` 在入/离组合时注册注销。

**Q2 Compose 里到底什么类型能被自动保存？**
答：由 Android 侧的 `canBeSavedToBundle()` 白名单决定：基础装箱类型与 String（都是 `Serializable`）、`Parcelable`、`Serializable`、`Binder`、`Size`/`SizeF`、`SparseArray`；`SnapshotMutableState` 会被拆开递归校验内部值，且只允许三种内置 policy。其余一律抛 `IllegalArgumentException: xxx cannot be saved using the current SaveableStateRegistry...`。

**Q3 为什么 lambda 不能存？**
答：Kotlin 的 lambda 很多时候实现了 `Serializable`，但序列化 lambda 会捕获外部引用并在恢复时崩。源码专门做了拦截：`if (value is Function<*> && value is Serializable) return false`（注释写着 "Lambdas implement Serializable but crash on save"）。

**Q4 `rememberSaveable(inputs)` 的 inputs 起什么作用？**
答：两条语义。一是像 `remember(key)` 一样：inputs 变化时重跑 `init()` 把值重置；二是**不影响 key** —— key 默认来自组合位置，所以 inputs 变化不会生成新的存储槽。源码通过 `getValueIfInputsDidntChange(inputs)` 的 `contentEquals` 比较来判断是否重置。

**Q5 状态恢复时会校验 inputs 吗？**
答：**不会。** 源码文档与 `rememberSerializable` 的文档都明确写了：`state restoration DOES NOT validate against inputs provided before value was saved`。因此"以 userId 作为 input 保存的状态"，在另一个 userId 下也会被照原样恢复。要避免这种污染，应把 id 编进 Saver 的 restore 校验，或干脆让 keys 互斥。

**Q6 主线里 `rememberSaveable(key = "...")` 还能用吗？**
答：**已标记废弃**。官方弃用理由是"自定义 key 绕过了组合位置作用域，会带来状态共享/丢失、嵌套 LazyLayout 行为不一致等问题"，建议移除 key 参数、改用位置作用域。具体在哪个稳定版落地以后面 release notes 为准，但答题时说明"官方正在推动移除"是加分项。

**Q7 `Saver.save` 返回 null 会怎样？`restore` 返回 null 呢？**
答：`save` 返回 null → 该值不写入 Bundle（`listSaver` 就利用这点：空 list 返回 null 表示不保存）；`restore` 返回 null → 视为恢复失败，退回 `init()` 重新计算。

**Q8 `mapSaver` 和 `listSaver` 是什么关系？**
答：`mapSaver` 是 `listSaver` 的上层封装：把 map 摊平成 `[key1, value1, key2, value2, ...]` 的 list 保存，恢复时按偶对还原并在长度不为偶数时报 `check(list.size.rem(2) == 0) { "non-zero remainder" }`。二者都逐项 `require(canBeSaved(item))`。

**Q9 什么是 `autoSaver`？**
答：`rememberSaveable` 不传 saver 时的默认值，实现是 `Saver<Any?, Any>(save = { it }, restore = { it })`，即不做任何转换。所以它只能配合"本身就能进 Bundle"的类型使用。

**Q10 为什么 `mutableStateListOf` 不能直接配 `stateSaver`？**
答：`stateSaver` 走 `mutableStateSaver()`，内部 `require(state is SnapshotMutableState<T>)`。`mutableStateListOf` 返回的是 `SnapshotStateList`，两者不同 —— 于是抛 `IllegalStateException: If you use a custom MutableState implementation you have to write a custom Saver...`。解决办法是自定义 `listSaver`（见 Demo 2）。

**Q11 自定义 `SnapshotMutationPolicy` 的 State 能存吗？**
答：不能。`canBeSavedToBundle` 只允许 `neverEqualPolicy` / `structuralEqualityPolicy` / `referentialEqualityPolicy` 三者，命中其他 policy 直接返回 false，且错误信息会专门提示"custom SnapshotMutationPolicy → 需自定义 Saver"。

**Q12 `SaveableStateRegistry` 的四个方法分别是干什么的？**
答：`consumeRestored(key)` 取出并删除恢复值（一次性）；`registerProvider(key, provider)` 登记"保存时如何取值"，返回 Entry；`canBeSaved(value)` 类型白名单校验；`performSave()` 执行所有 provider，产出 `Map<String, List<Any?>>`。

**Q13 为什么 `performSave()` 的 value 是 List 而不是单个值？**
答：同一个 key 允许注册多个 provider（例如同一位置多处 `rememberSaveable` 复用同一 key）。保存时按注册顺序得到 list，恢复时按注册顺序逐个 `consumeRestored`，先注册的先拿到。

**Q14 保存是"注册时取快照"还是"保存时取最新值"？**
答：保存时才取值。`SaveableStateValue.value` 的 getter 在 `performSave` 时逐一 `list[i].invoke()` 执行 provider lambda，所以拿到的是**保存那一刻的最新值**。

**Q15 离开组合后 `rememberSaveable` 还能恢复吗？**
答：不能。`SaveableHolder` 实现 `RememberObserver`，`onForgotten()` / `onAbandoned()` 都会 `entry?.unregister()`，注销后不再被 `performSave` 采集。

**Q16 那怎么在"退出组合后"还保住状态？**
答：用 `SaveableStateHolder`：`rememberSaveableStateHolder()` + `holder.SaveableStateProvider(key) { content() }`。它在离开时主动 `registry.performSave()` 存进内存 map，回来时用这份 map 构造新的子 registry。

**Q17 `SaveableStateProvider` 的 key 有什么限制？**
答：必须是能进 Bundle 的类型（`require(canBeSaved(key))`，否则抛 "Type of the key ... is not supported"），且同一 holder 内不能重复（`require(key !in registries)` → "Key $key was used multiple times"）。

**Q18 `SaveableStateHolder` 自己跨进程死亡能恢复吗？**
答：能。`rememberSaveableStateHolder()` 本身就是 `rememberSaveable(saver = SaveableStateHolderImpl.Saver) { SaveableStateHolderImpl() }`，其内存 map 会被写进 Bundle。但注意：map 为空时 `save` 返回 null → 不保存 → 进程重建后 keys 集会丢。

**Q19 `LocalSaveableStateRegistry` 为 null 意味着什么？**
答：当前组合不在受 Android saved state 支持的宿主里（或没有 `AbstractComposeView`）。此时 `rememberSaveable` 会退化成普通 `remember`：值仍在组合内记忆，但不会与 Bundle 有任何交互。

**Q20 同一个 Activity 里多个 `ComposeView` 会出什么问题？**
答：Compose 用 `AbstractComposeView` 的 id（或内部 tag）拼 key `"SaveableStateRegistry:$id"`。若多个 ComposeView 使用相同 id 或都没 id，**只有第一个能恢复状态**，其余被静默忽略（源码有 TODO 说明未来可能改进）。给每个 ComposeView 设置唯一 id 即可。

**Q21 Bundle 到底能放多大？**
答：save state 的 Bundle 最终要通过 Binder 传给 system_server，受事务缓冲区限制（量级 ~1MB，且是**整个进程共享**的，不是独享）。放太多会触发 `TransactionTooLargeException`。工程上 Bundle 里只放"指针"（id、页码、选中项），体数据放磁盘。

**Q22 配置变更时 ViewModel 为什么会活下来？**
答：`ComponentActivity` 的 `ViewModelStore` 借助 `NonConfigurationInstances` 在 Activity 重建时被完整传递；只有非配置变更导致的销毁才会 `ViewModelStore.clear()`。`SavedStateHandleController.StateHolder` 也是 ViewModel，因此 handle 实例同样跨旋转存活。

**Q23 ViewModel 普通字段与 SavedStateHandle 有什么区别？**
答：普通字段只在 ViewModelStore 存活期内有效 —— 跨配置变更、不跨进程死亡；SavedStateHandle 会被 `SavedStateHandleController` 序列化进 Bundle，进程死亡重建后仍然存在。需要"死后猶存"的状态必须走 handle 或磁盘。

**Q24 SavedStateHandle 如何转成 Compose 可用的响应式数据？**
答：`getStateFlow(key, initialValue)` 得到 `StateFlow`；在 ViewModel 里再用 `stateIn(viewModelScope, WhileSubscribed(5_000), initial)` 组合/加工，UI 侧 `collectAsStateWithLifecycle()` 收集。注意"已有值时 initialValue 会被忽略"。

**Q25 `set()` 与 `getMutableStateFlow().value =` 的区别？**
答：效果等价 —— 都作用于同一个 key 的存储；区别在访问方式：`set` 是一次性写入，`getMutableStateFlow` 返回一个可持续读写的 `MutableStateFlow`。二者与 `getStateFlow` 是同一份底层数据。

**Q26 同一个 key 混用 `getMutableStateFlow` 和 `getLiveData` 会怎样？**
答：抛 `IllegalStateException`。源码注释明确二者互斥，同一个 key 只能用其中一种方式访问。

**Q27 `SavedStateHandle` 里放 `Array<CustomParcelable>` 有什么坑？**
答：进程死亡/重建时类型信息丢失，恢复出来的是 `Array<Parcelable>`，直接强转成 `Array<CustomParcelable>` 会 `ClassCastException`（"不保留活动" 开关也会复现）。正确做法：取 `Array<Parcelable>` 后逐元素 cast 到具体类型。

**Q28 自定义 ViewModelProvider.Factory 如何获得 SavedStateHandle？**
答：用 CreationExtras：`val factory = viewModelFactory { initializer { MyVm(savedStateHandle = this.createSavedStateHandle(), ...) } }`；或者用 `SavedStateViewModelFactory`。直接 `new SavedStateHandle()` 的构造器是 `@VisibleForTesting`，它能通过编译但**不会绑定 SavedStateRegistryOwner，因而不能跨进程死亡恢复**。

**Q29 Compose 里 `viewModel()` 默认作用域是谁？**
答：`LocalViewModelStoreOwner.current`。在 `NavHost` 的 composable 体内调用时，它指向当前 `NavBackStackEntry`，因此 ViewModel 会随该 destination 出栈而清理；若想让它在 Activity 级，需显式传入 `LocalViewModelStoreOwner.current`（Activity）或使用外层 `hiltViewModel()`。

**Q30 为什么 `NavBackStackEntry` 既是 ViewModelStoreOwner 又是 SavedStateRegistryOwner 很重要？**
答：因为它同时具备两种能力： ViewModel 级内存保活 + Bundle 级 saved state，再叠加 NavHost 内部为每个 entry 建立的 `SaveableStateHolder`，所以 `popUpTo { saveState = true }` + `restoreState = true` 能把整个目标页面的滚动位置、输入、LazyList 状态完整恢复。

**Q31 进程死亡后 ViewModel 重建，哪些数据能回来？**
答：只有 `SavedStateHandle` 中的内容与磁盘数据。ViewModel 的普通字段、`viewModelScope` 中未完成的协程、内存缓存全部消失。这也是"VM 不该承载不可重建的长任务"的原因。

**Q32 搜索框文本到底放 `rememberSaveable` 还是 ViewModel？**
答：看语义。只关心"旋转不丢"——放进 VM 的 SavedStateHandle 更合适，因为要去抖、拼接历史、请求接口，本来就该在 VM 里处理 UI 事件；`rememberSaveable` 只适合"纯 UI 的、与业务无关"的局部状态（展开与否、Tab index）。二者不必二选一，但不能让同一份状态在两处各存一份。

**Q33 `collectAsState` 与 `collectAsStateWithLifecycle` 的差别？**
答：后者在 `repeatOnLifecycle` 语义下工作，默认在 `STARTED` 之后才收集、低于该状态时停止收集，避免后台做无用 CPU/Network 工作。前者从 Android 早期沿用至今，只要组合存活就一直收集。现在统一推荐后者（`androidx.lifecycle:lifecycle-runtime-compose`）。

**Q34 `SharingStarted.WhileSubscribed(5000)` 的 5000 是什么意思？**
答：最后一个订阅者消失后再保持上游 5 秒。配置变更时 Compose 会短暂地"取消订阅 + 重新订阅"，没有宽限期会导致上游被取消再重启（例如重新查询数据库）。同时它也能让"短暂离开页面再回来"不至于重跑。

**Q35 SharedPreferences 有什么是 DataStore 不能忍的？**
答：四点——①`apply` 异步提交依赖 QueuedWork，`Activity.onStop` 可能被迫等待 fsync → ANR；②`getXxx` 主线程同步读；③返回 null 语义混乱、无类型安全；④`MODE_MULTI_PROCESS` 早已失效。DataStore 全部读写都在 Dispatchers.IO 上串行执行并以 Flow 暴露，是把 KV 存储现代化后的官方替代品。

**Q36 DataStore 为什么能保证 read-modify-write 原子？**
答：内部是一个 actor（单协程 + Channel）串行处理消息，`updateData {}` 的消息执行期间外部无法插入其他写入；写盘时先写临时文件再原子地 move 覆盖目标文件，避免半写导致文件损坏。注意这份原子性只在**单进程单实例**内成立。

**Q37 同一个文件上创建了两个 DataStore 实例会怎样？**
答：抛 `IllegalStateException: There are multiple DataStores active for the same file`。务必通过 DI 单例或顶层 `by preferencesDataStore(name)` 委托来保证单例。

**Q38 DataStore 支持多进程吗？**
答：不支持面向文件的多进程一致性。官方曾提供实验性的多进程实现，后续已弃用/移除，生产不要依赖；跨进程请用 ContentProvider 封装、Room+ContentProvider、MMKV，或把数据放在单一进程的服务里代理访问。具体版本变化以官方 release notes 为准。

**Q39 DataStore 的 Flow 为什么要加 `catch (IOException)`？**
答：因为底层把 IOException 当作 Flow 的异常抛出（`FileNotFoundException` 也属此类），一次 IO 异常会让 Flow 直接终止，UI 从此永久收不到任何新值。标准处理：`catch { if (it is IOException) emit(emptyPreferences()) else throw it }`。

**Q40 Room 数据在 Compose 里怎么组织？为什么不进 Bundle？**
答：DAO 返回 `Flow` → ViewModel 里 `stateIn(WhileSubscribed(5000))` → UI `collectAsStateWithLifecycle()`。不进 Bundle 有三条理由：Bundle 有 ~1MB 量级上限；整个列表会被系统序列化到 system_server，代价高；更重要的是分层错误 —— UI 层应持有"如何取数据"的指针（id/页码），而不是数据本身。

---

## 十三、版本演进与废弃对照

| 主题 | 演进 / 现状 | 迁移去向 |
| --- | --- | --- |
| 状态恢复 API | `rememberSaveable` → 新增 `rememberSerializable`（基于 kotlinx.serialization + `androidx.savedstate.serialization`） | 复杂数据类优先 `@Serializable` + `rememberSerializable`，少写 Parcelize/Saver 样板；但注意其引入版本较新，低版本 Compose 不可用 |
| `rememberSaveable(key =)` | 主线已 `@Deprecated`：绕过位置作用域，会导致状态共享/丢失、嵌套 LazyLayout 行为不一致 | 删除 key，改用位置作用域；需要"多实例隔离"时用 `SaveableStateHolder` 或 `LazyColumn` 的稳定 key |
| saved state 载体 | 早期基于 Android `Bundle`，主线已演进为抽象的 `SavedState` / `SavedStateContainer` / `SavedStateValue`（跨平台） | 写新的 `SavedStateProvider` 时优先用新 API；`SaveableStateValue` 现在是 Compose 侧的 `SavedStateValue<Map<String, List<Any?>>>` 实现 |
| Flow 收集 | `collectAsState` → `collectAsStateWithLifecycle` | 统一改用后者（`lifecycle-runtime-compose`） |
| KV 存储 | `SharedPreferences` → `DataStore` | 用 `SharedPreferencesMigration` 一次性迁移，之后删除旧 SP |
| DataStore 多进程 | 官方实验性多进程实现已被弃用/移除 | ContentProvider / MMKV / 单进程代理 |
| ViewModel 工厂 | `ViewModelProvider.Factory` +自行传 factory → `CreationExtras` + `initializer` / `viewModelFactory` | 用 `createSavedStateHandle()` 拿 handle；Hilt 直接构造注入 |
| Room | 逐步完善 `AutoMigration`、`@Upsert`、KSP 支持（kapt 已可被 KSP 替代） | 新项目优先 KSP + AutoMigration + `exportSchema = true` |

> 上表中版本相关结论以官方 Release Notes 为准：本文基于 androidx-main 滚动分支，硬写的版本号会随时间失效，所以这里只写"演进方向 + 现状"。面试被追问版本时照实说即可："这条我看的是主线，具体落在哪个稳定版以 release notes 为准"。

---

## 十四、一分钟速记卡

```text
1. 分层先行：L1 组合状态(rememberSaveable) / L2 屏幕状态(ViewModel+SavedStateHandle) / L3 业务数据(DataStore·Room·MMKV)。
2. 只有 L1·L2(Bundle 通道) 与系统重建有关；L3 完全独立，要自己写。
3. Bundle 是快照不是数据库：受 ~1MB 量级上限约束，超限触发 TransactionTooLargeException。
4. 可存白名单：基础装箱 / String / Parcelable / Serializable / Binder / Size / SizeF / SparseArray。
5. 黑名单：lambda、Bitmap、SnapshotStateList(无 Saver)、自定义 policy 的 State、大对象。
6. rememberSaveable 默认 key = 组合位置 hash(radix 36)；自定义 key 主线已废弃。
7. inputs 变化=重置；恢复不校验 inputs —— 会串数据。
8. 注册即校验：不能存的类型在第一次组合就抛 IllegalArgumentException，不等到保存时。
9. 保存取的是保存那一刻的最新值（provider lambda 延迟执行），不是注册快照。
10. 离开组合即注销 → 想保活用 rememberSaveableStateHolder() + SaveableStateProvider(key)。
11. ViewModel 抗旋转不抗进程死亡；只有 SavedStateHandle 和磁盘能跨进程。
12. SavedStateHandle: getStateFlow/getMutableStateFlow/set 同 key 互通；与 getLiveData 互斥；Parcelable 数组会类型擦除。
13. Compose 侧统一 collectAsStateWithLifecycle + stateIn(WhileSubscribed(5000))。
14. 写入时机别靠组合：事件回调 → VM；离开页面草稿用 ON_STOP 主动落盘；搜索去抖放 VM。
15. SP 不再新增代码 → DataStore(Preferences/Proto)；关系型/列表 → Room；高频+跨进程 KV → MMKV。
16. DataStore 三戒：单例、catch IOException、同一文件别双实例；官方多进程已弃用。
17. 调试三板斧：开发者选项"不保留活动"、StateRestorationTester、给 ComposeView 唯一 id。
```
