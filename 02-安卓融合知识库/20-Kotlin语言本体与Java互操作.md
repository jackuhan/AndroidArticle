# Kotlin 语言本体与 Java 互操作


## 相关文档

- [[01-JVM与Java核心]]
- [[02-Java并发与线程]]
- [[03-Kotlin与协程]]
- [[12-Jetpack与Compose]]

---

> 本篇补齐 `安卓文章汇总/kotlin/` 的语言本体内容，重点保留会影响 API 设计、字节码、性能、并发和 Java 混合工程的知识。语法入门只保留能解释编译产物和工程风险的部分。

## 一、Kotlin 的核心不是语法糖，而是类型系统与编译策略

Kotlin/JVM 最终仍然运行在 JVM/ART 上。`val`、扩展函数、属性、数据类、密封类、协程等特性，都会被编译成普通的 class、method、field 和状态机。高级工程师回答 Kotlin 问题时，要同时说清三层：源码语义、编译产物、运行时成本。

```text
Kotlin source
    -> Frontend type checking / contracts / inference
    -> IR lowering
    -> JVM bytecode + metadata
    -> DEX / ART JIT-AOT
```

## 二、类型系统：可空性、型变与智能转换

### 2.1 可空类型是编译期约束，不是运行时绝对保证

`String` 与 `String?` 在 Kotlin 类型系统中不同；`?.`、`?:`、`let`、`requireNotNull` 只是表达控制流。Java 平台存在平台类型 `String!`，编译器无法知道其 nullability，边界代码必须主动收敛：

```kotlin
fun parseName(raw: String?): String {
    val name = raw?.trim().orEmpty()
    require(name.isNotEmpty()) { "name is empty" }
    return name
}
```

风险点：Java 回调、反射、泛型数组、Android framework API 和旧三方库会产生平台类型；`!!` 将不确定性推迟到线上 NPE。优先在边界一次校验，内部使用非空类型。

### 2.2 `is` 智能转换有失效条件

智能转换要求变量在检查后不可被修改，或编译器能证明 getter 没有副作用。可变属性、开放属性、跨线程共享状态通常无法稳定 smart cast，应使用局部不可变变量：

```kotlin
val value = state.value
if (value is Loaded) {
    render(value.data)
}
```

### 2.3 `in` / `out` 是使用位置型变

- `out T`：只生产 `T`，等价于 Java `? extends T`。
- `in T`：只消费 `T`，等价于 Java `? super T`。
- 不变泛型用于既读又写。

```kotlin
interface Producer<out T> { fun get(): T }
interface Consumer<in T> { fun accept(value: T) }
```

型变的工程价值是让接口边界表达能力约束，减少强制转换，而不是为了“让所有泛型都协变”。如果一个类型需要既读又写，保持不变通常更安全。

### 2.4 `Nothing`、`Unit`、`Any`

`Nothing` 没有实例，可表示永不返回的函数或不可达分支；`Unit` 只有一个值，类似 Java `void` 但是真实类型；`Any` 是非空类型的根，`Any?` 才覆盖 null。异常函数可声明为 `Nothing`，帮助编译器完成控制流推断：

```kotlin
fun fail(message: String): Nothing = throw IllegalStateException(message)
```

## 三、类、属性和委托的真实产物

### 3.1 `val` 不是深度不可变

`val list: MutableList<T>` 只限制引用重新赋值，列表内容仍可变。并发和状态管理中应区分：引用稳定、对象不可变、集合只读视图、线程安全。

### 3.2 属性会生成 field、getter、setter

```kotlin
class User(var name: String) {
    val normalized: String
        get() = name.trim().lowercase()
}
```

构造参数 `name` 会产生 backing field；自定义 getter 的 `normalized` 默认没有 field。`@JvmField` 会暴露 field，减少 getter 但会损失封装；`@JvmStatic` 在 companion object 中生成静态桥接方法；`@JvmOverloads` 为默认参数生成重载，需控制 API 爆炸。

### 3.3 `lateinit` 与 `lazy`

`lateinit var` 只适用于非空引用类型，读取前未初始化会抛 `UninitializedPropertyAccessException`。Android 中适合与生命周期绑定的 view binding，但必须在 `onDestroyView` 清空，避免 Fragment view 泄漏。

`lazy` 默认 `SYNCHRONIZED`，首次读取时初始化；单线程对象可选 `LazyThreadSafetyMode.NONE`，多线程只读场景可选 `PUBLICATION`，不要为了省一次锁在不明确的共享对象上使用 NONE。

### 3.4 委托的价值在于统一状态策略

`by lazy`、`Delegates.observable`、自定义 `ReadWriteProperty` 都把读写策略抽离。委托对象本身可能持有 owner 或外部引用，生命周期敏感场景必须检查引用链。

## 四、函数、闭包与内联

### 4.1 默认参数和命名参数

JVM 没有默认参数，编译器生成 `$default` 静态桥接方法。对 Java 调用者使用 `@JvmOverloads` 或显式重载；公共 SDK 不要盲目生成大量重载。

### 4.2 扩展函数是静态分派

扩展函数不会修改目标类，也不会参与虚方法重写；选择哪个扩展由变量的静态类型决定：

```kotlin
open class View
class TextView : View()
fun View.tag() = "view"
fun TextView.tag() = "text"
fun printTag(view: View) = view.tag() // view
```

### 4.3 `inline`、`noinline`、`crossinline`

`inline` 可能消除高阶函数对象和调用开销，也会增大字节码；大型函数、公共 API、递归函数不适合强行 inline。`noinline` 保留 lambda 对象；`crossinline` 禁止 lambda 内部非局部 return，但仍允许异步调用。

`reified` 只在 inline 函数中可用，它把部分类型信息在调用点展开，绕过 JVM 泛型擦除的常见限制；它不等于运行时保留所有泛型参数。

## 五、类模型与数据表达

### 5.1 `data class` 的边界

编译器生成 `equals/hashCode/toString/componentN/copy`，比较依据是主构造参数。可变字段参与 hash 后再修改，会破坏 HashMap/HashSet 的查找；实体对象应尽量不可变。

### 5.2 `sealed class` 是受限层次结构

密封类使 `when` 在编译期检查穷尽性，适合 UI state、业务结果和错误类型。跨 module 的密封层次、Kotlin 版本和 Java 调用要确认兼容性；如果状态类型会被第三方扩展，使用接口而不是 sealed class。

### 5.3 `object` 与 companion object

`object` 是单例，JVM 使用静态初始化保证线程安全，但初始化时机和类加载器绑定。companion object 不是 Java 的 static class；Java 侧调用需要 `Companion`，或用 `@JvmStatic` 生成桥接。

### 5.4 内联类 / value class

`@JvmInline value class UserId(val raw: String)` 用类型包装避免语义混淆，许多非 nullable 场景可被擦除为底层类型；泛型、nullable、接口、反射等场景可能发生装箱。它适合表达 ID、单位、协议字段，不应假设零成本覆盖所有调用路径。

## 六、集合、序列与性能

- `Iterable` 立即执行，每个高阶操作通常产生中间集合。
- `Sequence` 惰性执行，能融合多步操作，但单元素开销和调试复杂度更高；小集合或只遍历一次不必机械使用。
- `List` 接口不保证可变性；`listOf` 的实现细节不是 API 契约。
- Android 高频路径要关注装箱、临时对象、lambda 捕获和 hash 计算，使用 Benchmark/Profiler 验证，而不是凭感觉替换集合。

```kotlin
val result = source.asSequence()
    .filter { it.enabled }
    .mapNotNull { it.payload }
    .take(20)
    .toList()
```

## 七、Java 互操作的生产约束

### 7.1 平台声明与注解

`@Nullable/@NonNull` 让 Kotlin 识别 Java API；没有注解时形成平台类型。对公共 Java API 增加 nullability 注解，避免调用方被迫使用 `!!`。

### 7.2 SAM、函数类型和检查异常

Kotlin lambda 可直接适配 Java 单抽象方法接口；Kotlin 不强制检查异常，Java 调用 Kotlin 时异常仍会传播。需要让 Java 看到 checked exception 时使用 `@Throws`。

### 7.3 名称与签名冲突

`@JvmName` 解决顶层函数或重载签名冲突；`@JvmField`、`@JvmStatic`、`@JvmOverloads` 只在跨语言 API 有明确收益时使用。默认参数、挂起函数、value class 和协程函数生成的 JVM 签名不应直接作为稳定 ABI，SDK 需要提供 Java facade。

### 7.4 关键字与类型映射

Java 的 `is`、`object`、`when` 等名称在 Kotlin 中需要反引号；`Integer`、数组、通配符和平台类型在 Kotlin 中有专门映射。泛型通配符可通过 `@JvmSuppressWildcards` / `@JvmWildcard` 精确控制，但应先看 Java 调用方报错再添加。

## 八、Kotlin 工程审查清单

1. 公共 API 是否暴露平台类型、可变集合、默认参数生成的巨大重载集。
2. `!!` 是否集中在边界校验，而不是散落在业务流程。
3. `data class` 是否被当作可变实体放进 HashMap。
4. `lazy`、`lateinit`、委托是否和 Android 生命周期一致。
5. 高阶函数、序列、inline 是否经过 profile 验证。
6. Java 调用是否需要 `@JvmStatic`、`@Throws`、nullability 注解和 facade。
7. 协程部分是否遵守结构化并发；详见 [[03-Kotlin与协程]]。

## 面试宝典

### Q1：Kotlin 的 `val` 能保证线程安全和深度不可变吗？

不能。它只保证引用不能重新赋值；对象内部、集合元素和跨线程可见性仍需不可变数据结构或同步策略。

### Q2：扩展函数能否实现多态？

不能。扩展函数静态分派，按调用点变量的静态类型选择；真正的运行时多态需要成员函数或接口虚派发。

### Q3：`inline` 一定更快吗？

不一定。它可能消除 lambda 分配和调用开销，也可能造成代码膨胀、Instruction Cache 压力和编译时间增加；应在热路径用 benchmark 验证。

### Q4：为什么 Java 调 Kotlin 的默认参数经常不顺手？

JVM 没有默认参数语义，Kotlin 通过 `$default` 桥接实现，Java 看不到命名参数。对 Java API 提供显式重载、`@JvmOverloads` 或 facade。

### Q5：`reified` 解决了什么，没解决什么？

它在 inline 调用点保留被请求的具体类型，使 `is T`、`T::class` 等可用；它没有让 JVM 泛型整体具备运行时类型信息，也不能恢复被擦除的嵌套泛型参数。

---

## 面试追问补充：20-Kotlin语言本体与Java互操作

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：20-Kotlin语言本体与Java互操作 的核心抽象是什么，边界在哪里？**  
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

