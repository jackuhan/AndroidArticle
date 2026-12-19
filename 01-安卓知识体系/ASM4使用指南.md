# 《ASM4 使用指南》
## 一、书籍速览
### 定位
- **主线位置**：位于“字节码操作（ASM）→ 编译期/运行期织入（AOP）→ 运行期方法 Hook（Xposed）”的最底层，是后两者理解“代码如何被改写”的基础。
- **原书内容**：系统讲解 ASM 4 的 CORE API、TREE API、类/方法/元数据访问、数据流与控制流分析。
- **作者/来源**：ASM 官方 User Guide 中文译本，中文译者为贾洪峰，文档由 OneAPM 赞助翻译。
- **适合谁**：Android 构建插件作者、字节码插桩开发者、性能/监控 SDK 工程师、希望理解 AspectJ/热修复/Hook 底层的高级 Android 工程师。
- **前置知识**：Java/Kotlin、JVM class 文件、Gradle/AGP；最好了解栈、图和编译器基本概念。
- **一句话价值**：把“修改 class”从黑魔法还原为一条严格有序、可验证、可组合的事件流。
- **内容边界**：第二至四节主要提炼原书；第五节为当下扩展；第六节使用现代 ASM/AGP 写法。
## 二、知识地图
### 核心遍历与职责图
```text
.class 字节数组
      │
      ▼
┌───────────────┐   accept(visitor, flags)
│  ClassReader  │ ─────────────────────────┐
└───────────────┘                          ▼
                                  ┌──────────────────┐
                                  │ ClassVisitor 链  │
                                  │ 类头/字段/方法    │
                                  └───────┬──────────┘
                         ┌────────────────┼────────────────┐
                         ▼                ▼                ▼
                ┌────────────────┐ ┌──────────────┐ ┌──────────────────┐
                │ FieldVisitor   │ │MethodVisitor │ │AnnotationVisitor │
                │ 字段注解/属性   │ │指令/帧/标签   │ │注解键值/数组/嵌套│
                └────────────────┘ └──────┬───────┘ └──────────────────┘
                                         │
                                         ▼
                                  ┌──────────────────┐
                                  │  ClassWriter     │
                                  │ 常量池/class 输出 │
                                  └────────┬─────────┘
                                           ▼
                                    新 .class 字节数组
```
### CORE API 与 TREE API 的关系
```text
CORE API（类似 SAX）                         TREE API（类似 DOM）
ClassReader → Visitor 事件流                 ClassReader → ClassNode
                 │                                      │
                 ▼                                      ▼
         边读边改、低内存                         完整对象树、任意增删改
                 │                                      │
                 └──────── ClassNode.accept ────────────┘
                                      │
                                      ▼
                                 ClassWriter
```
### 方法执行模型
```text
线程执行栈
┌──────────────────────────────────────────┐
│ Frame：一次方法调用                       │
│ ┌─────────────────┐  ┌────────────────┐ │
│ │ Local Variables │  │ Operand Stack  │ │
│ │ 0:this 1:arg... │  │ 后进先出       │ │
│ └─────────────────┘  └────────────────┘ │
└──────────────────────────────────────────┘
```
## 三、核心干货
### 1. CORE API 与 TREE API：如何选
| 维度 | CORE API | TREE API |
|---|---|---|
| 表示 | 事件流，`ClassVisitor`/`MethodVisitor` | 对象树，`ClassNode`/`MethodNode`/`InsnList` |
| 类比 | SAX | DOM |
| 性能 | 快、内存低，可流式处理 | 原书测试约慢 25%～30%，内存更高 |
| 修改能力 | 适合单遍、局部、顺序转换 | 适合全方法、跨指令、需回看/前插的转换 |
| 典型任务 | 打点、替换调用、删指令、加字段 | 控制流优化、复杂模式匹配、全局分析 |
| 关键限制 | 必须遵守 `visitXxx` 顺序 | 一个 `AbstractInsnNode` 只能属于一个 `InsnList` |
- **原书结论**：能单遍完成时优先 CORE API；必须看到完整结构时用 TREE API。
- **工程判断**：只在少数复杂方法上落入 `MethodNode`，其余类继续流式处理，通常是性能与可维护性的平衡点。
### 2. class 文件里的名字与描述符
| Java 形式 | class/ASM 形式 | 含义 |
|---|---|---|
| `java.lang.String` | `java/lang/String` | internal name |
| `String` | `Ljava/lang/String;` | 对象类型描述符 |
| `int` | `I` | 基元类型描述符 |
| `long` | `J` | 占两个 slot |
| `int[]` | `[I` | 一维数组 |
| `Object[][]` | `[[Ljava/lang/Object;` | 二维对象数组 |
| `int m(Object)` | `(Ljava/lang/Object;)I` | 方法描述符 |
- `Type.getInternalName(clazz)`、`Type.getDescriptor(clazz)`、`Type.getMethodDescriptor(method)` 可避免手写出错。
- 泛型不进入普通 descriptor，而写入 `signature`；运行字节码仍按擦除后的 descriptor 工作。
### 3. `ClassVisitor` 的访问顺序与参数
```text
visit
visitSource?
visitOuterClass?
(visitAnnotation | visitAttribute)*
(visitInnerClass | visitField | visitMethod)*
visitEnd
```
- `visit(version, access, name, signature, superName, interfaces)`：分别表示 class file 版本、访问标志、内部名、泛型签名、父类内部名、接口内部名数组。
- `visitField(access, name, desc, signature, value)`：`value` 只应给真正的 `static final` 常量；删除字段时返回 `null`。
- `visitMethod(access, name, desc, signature, exceptions)`：方法重载必须由 **name + descriptor** 唯一识别；删除方法时返回 `null`。
- 增加字段最稳妥的位置是 `visitEnd()`：此时已看到全部旧字段，可防止重名。
- 适配器默认应委托下游 `cv`/`mv`；“不委托”就是删除，“改参数再委托”就是替换，“额外调用”就是新增。
### 4. `ClassReader.accept()` flags
| flag | 行为 | 适用场景 | 代价/风险 |
|---|---|---|---|
| `0` | 读取代码、帧、调试信息 | 保真转换 | 最完整 |
| `SKIP_CODE` | 不访问方法代码 | 只扫描类结构/注解 | 无法方法插桩 |
| `SKIP_DEBUG` | 跳过源码、行号、局部变量表 | 不需要调试映射；减少人为 `Label` | 输出丢失调试信息 |
| `SKIP_FRAMES` | 跳过 StackMapFrame | 后续用 `COMPUTE_FRAMES` 重算 | 不能依赖原帧做增量分析 |
| `EXPAND_FRAMES` | 将压缩帧展开为 `F_NEW` | 需要统一处理帧 | 时间与内存增加 |
- flags 可按位或组合，例如 `SKIP_DEBUG | EXPAND_FRAMES`，但 `SKIP_FRAMES` 与 `EXPAND_FRAMES` 语义冲突，不应同时使用。
### 5. `ClassWriter`：`COMPUTE_MAXS` 与 `COMPUTE_FRAMES`
| 选项 | 自动计算 | 仍需调用 | 原书性能结论 | 常见坑 |
|---|---|---|---|---|
| `0` | 无 | 有效的 `visitFrame`、`visitMaxs` | 最快 | 人工维护最易错 |
| `COMPUTE_MAXS` | `maxStack`、`maxLocals` | `visitMaxs`，参数会被忽略 | 约慢 10% | 帧仍要有效 |
| `COMPUTE_FRAMES` | 帧、最大栈、局部变量 | `visitMaxs`，参数会被忽略；不应再手写帧 | 原书测试约慢一半 | 需解析公共父类 |
- `COMPUTE_FRAMES` 更慢，因为它要构建控制流、传播每个基本块的局部变量/栈类型，并在汇合点求共同类型。
- 默认 `getCommonSuperClass()` 会用当前 JVM 的类加载器反射加载类；Android/插件环境中类可能不可见，容易出现 `ClassNotFoundException` 或错误父类。
- 解决方式：基于 AGP 提供的 class context/自己的类层次索引重写 `getCommonSuperClass()`，不要盲目把所有类型都降级为 `java/lang/Object`。
- `new ClassWriter(classReader, flags)` 可复制原常量池和未修改方法，原书测得增量型转换可提速约 15%～20%；大量删除/重命名时可能让输出变大。
### 6. `MethodVisitor` 的严格顺序
```text
visitAnnotationDefault?
(visitAnnotation | visitParameterAnnotation | visitAttribute)*
visitCode
(visitTryCatchBlock | visitLabel | visitFrame | visitXxxInsn |
 visitLocalVariable | visitLineNumber)*
visitMaxs
visitEnd
```
- 抽象/原生方法没有代码段，不调用 `visitCode()` 与 `visitMaxs()`。
- `visitTryCatchBlock(start, end, handler, type)` 通常应在对应标签与指令前声明，`type == null` 表示 catch-all/finally。
- `visitLabel(label)` 把后续第一条真实指令绑定到标签；同一 `Label` 不能跨方法复用，且在一个方法中只能定义一次。
- `visitLineNumber(line, start)` 要在 `start` 已访问后调用；`visitLocalVariable` 的 `start/end` 也必须是已访问标签。
### 7. `visitXxxInsn` 与 opcode 对照
| Visitor 方法 | 常见 opcode | 参数语义 |
|---|---|---|
| `visitInsn(opcode)` | `NOP`、`DUP`、`IADD`、`RETURN`、`ATHROW` | 无额外操作数字节 |
| `visitIntInsn(opcode, operand)` | `BIPUSH`、`SIPUSH`、`NEWARRAY` | 小整数或数组类型 |
| `visitVarInsn(opcode, var)` | `ILOAD`、`ALOAD`、`ISTORE`、`ASTORE` | 局部变量 slot |
| `visitTypeInsn(opcode, type)` | `NEW`、`ANEWARRAY`、`CHECKCAST`、`INSTANCEOF` | 类型内部名 |
| `visitFieldInsn(opcode, owner, name, desc)` | `GETFIELD`、`PUTFIELD`、`GETSTATIC` | 所有者/字段名/字段描述符 |
| `visitMethodInsn(...)` | `INVOKEVIRTUAL`、`INVOKESTATIC`、`INVOKESPECIAL`、`INVOKEINTERFACE` | 所有者/方法名/方法描述符/是否接口 |
| `visitJumpInsn(opcode, label)` | `IFEQ`、`IFNULL`、`GOTO` | 目标标签 |
| `visitLdcInsn(cst)` | `LDC` | 数值、字符串、`Type` 等常量 |
| `visitIincInsn(var, inc)` | `IINC` | 某 int slot 自增 |
| `visitInvokeDynamicInsn(...)` | `INVOKEDYNAMIC` | 名称、描述符、bootstrap handle/参数 |
### 8. 常用字节码指令速查
| 指令 | 栈效果/语义 | Java 直觉 |
|---|---|---|
| `ALOAD n` | `... → ..., ref` | 加载对象/数组局部变量 |
| `ILOAD n` | `... → ..., int` | 加载 int/boolean/byte/char/short |
| `ASTORE n` | `..., ref → ...` | 引用写入局部变量 |
| `GETFIELD C.f:T` | `..., obj → ..., value` | `obj.f` |
| `PUTFIELD C.f:T` | `..., obj, value → ...` | `obj.f = value` |
| `GETSTATIC C.f:T` | `... → ..., value` | `C.f` |
| `NEW C` | 压入未初始化引用 | 分配对象，尚未调用构造器 |
| `DUP` | 复制栈顶一个 slot 值 | `new` 后保留对象供 `<init>` 使用 |
| `INVOKESPECIAL C.<init>()V` | 消费对象和参数 | 构造器、私有方法、`super` |
| `INVOKEVIRTUAL` | 消费 receiver+参数，压入返回值 | 普通虚调用 |
| `INVOKESTATIC` | 消费参数，压入返回值 | 静态调用 |
| `CHECKCAST C` | 检查/收窄引用类型 | `(C) obj` |
| `IFEQ L` | 弹出 int，为 0 跳转 | 条件分支 |
| `IRETURN`/`ARETURN` | 弹出并返回 | 返回 int/引用 |
| `RETURN` | 无返回值 | `void` 返回 |
| `ATHROW` | 弹出异常并抛出 | `throw e` |
### 9. 局部变量表、操作数栈与帧
- 非静态方法 slot 0 是 `this`；静态方法从第一个参数开始。
- `long`/`double` 占两个 slot；第 N 个参数不必位于 slot N。
- 局部变量 slot 可在不同控制流阶段复用，类型也可变化；调试用 LocalVariableTable 只描述名字、类型和有效区间。
- operand stack 是每个 Frame 私有的后进先出栈，不等于线程调用栈。
- StackMapFrame 描述某些控制流入口执行前的局部变量与栈类型；Java 6+ 验证器用它加速校验。
- `UNINITIALIZED_THIS` 与 `Uninitialized(label)` 只能在构造流程使用；调用 `<init>` 后才变为真实对象类型。
### 10. 方法插桩的正确落点
- **方法入口**：普通方法可在 `visitCode()` 后插入；构造器不能在 `super()`/`this()` 前任意访问未初始化的 `this`，优先用 `AdviceAdapter.onMethodEnter()`。
- **正常出口**：在 `visitInsn()` 看到 `IRETURN..RETURN` 前插入。
- **显式抛出**：在 `ATHROW` 前插入；但被调用方法抛出的异常不一定经过当前方法中的显式 `ATHROW`。
- **真正 finally 语义**：给整个方法包一层 catch-all，handler 中记录后再重新 `ATHROW`，避免漏掉隐式异常。
- **返回值保护**：在 `xRETURN` 前插代码时，返回值仍在栈顶；复杂逻辑应先用 `newLocal()` 保存，再恢复到栈顶。
### 11. 工具链与分析框架
- `TraceClassVisitor`/`TraceMethodVisitor`：打印访问轨迹；可放在 visitor 链任意位置定位是谁改坏了字节码。
- `ASMifier`：先写 Java 样例并编译，再反推出生成同等字节码的 ASM 代码，是最稳的学习/排错手段。
- `CheckClassAdapter`/`CheckMethodAdapter`：检查 visitor 调用与部分字节码合法性；生产前建议离线验一次。
- `AnalyzerAdapter`：增量计算指令前栈状态；插入指令时要调用 `super.visitXxx` 才能同步内部状态。
- `LocalVariablesSorter`：安全分配新 slot；`AdviceAdapter` 已继承它。
- TREE 分析包由 `Analyzer + Frame + Interpreter + Value` 组成；`BasicVerifier` 做基础类型验证，`SimpleVerifier` 进一步依据类层次验证引用类型。
- 控制流图边可通过重写 `newControlFlowEdge()`/`newControlFlowExceptionEdge()` 收集；不可达指令对应的分析帧为 `null`。
## 四、精华提炼
1. ASM 不是“编辑 Java 源码”，而是按 class 文件语义重放并过滤事件。
2. descriptor 决定运行时类型，signature 只补充泛型元数据；两者不可混用。
3. 删除一个成员最简单的方式是让 `visitField`/`visitMethod` 返回 `null`。
4. CORE API 赢在流式与性能，TREE API 赢在全局视野；选型取决于是否需要回看和跨指令分析。
5. 一切插桩 Bug 最终都可归为三类：访问顺序错、栈/局部变量错、StackMapFrame 错。
6. `COMPUTE_MAXS` 只算容量，`COMPUTE_FRAMES` 还要做控制流数据流分析，后者自然更慢。
7. `AdviceAdapter` 的核心价值不是少写几行代码，而是正确处理构造器的安全进入点。
8. `Label` 是控制流与调试元数据的锚点，不是一条可执行指令。
9. 用 `ASMifier` 从可编译 Java 反推 ASM，通常比背 opcode 更可靠。
10. Android 插桩必须把“改 class”与“接入构建流水线”分开设计，ASM 只负责前者。
11. 线上插件要先缩小扫描范围，再保证幂等，否则增量构建可能重复插桩。
12. 最可信的验收不是“编译通过”，而是 `CheckClassAdapter`、反编译、运行测试三者同时通过。
## 五、知识点扩展（超出原书，延伸到当下）
### 1. ASM 5→9 与 Java 8→21
> 本节为**扩展内容**；原书停留在 ASM 4/Java 7。
| ASM 里程碑 | 主要 class 特性 | Java/class major version |
|---|---|---|
| ASM 5 | Java 8：lambda、type annotation、method parameter | `V1_8` / 52 |
| ASM 6 | Java 9：module、nest 前期支持 | `V9` / 53 |
| ASM 7 | Java 11：nestmate、constant dynamic 等 | `V11` / 55 |
| ASM 8 | Java 14：record 预览等 | `V14` / 58 |
| ASM 9 | Java 16：record/sealed 演进 | `V16` / 60 |
| ASM 9.1+ | Java 17 及后续 class 版本持续补齐 | `V17` / 61 |
| ASM 9.5+ | 正式支持 Java 21 class 文件 | `V21` / 65 |
- Java 18～21 的 major version 依次为 62～65；处理 JDK 21 产物最低应选 ASM 9.5，工程上优先使用当前 AGP 暴露/兼容的 ASM 版本。
- 截至 2026-10，ASM 官方站点列出的最新发布为 9.10.1；不要为追新强行覆盖 AGP 内置 ASM，避免类冲突。
- 新版 `visitMethodInsn` 增加 `isInterface`，新 class 特性还引入 `visitModule`、`visitNestHost`、`visitRecordComponent`、`visitPermittedSubclass` 等回调。
### 2. Android：从 Transform API 迁移到 Instrumentation API
> 本节为**扩展内容**。原书不涉及 AGP。
- 旧链路：`Transform` 收到目录/JAR → 全量/增量遍历 → ASM 改写 → 写 output provider。
- 新链路：`androidComponents.onVariants` → `variant.instrumentation.transformClassesWith(AsmClassVisitorFactory)` → AGP 逐 class 并行、缓存、增量处理。
- 常见说法是“AGP 7.0 开始废弃”；官方 API tracker 更精确地标为 **AGP 7.2 deprecated、AGP 8.0 removed**。
- 迁移映射：
| 旧 Transform 概念 | 新 API |
|---|---|
| `TransformInvocation` | `variant.instrumentation` |
| scope | `InstrumentationScope.PROJECT` / `ALL` |
| 遍历 class/JAR | `AsmClassVisitorFactory.createClassVisitor()` |
| 自己管理增量 | AGP 按 class 自动增量与并行 |
| 帧计算 | `FramesComputationMode` |
| 添加新 class | `Artifacts` + `MultipleArtifact.ALL_CLASSES_DIRS` |
- 新 API 限制单个 visitor 对全局 classpath 的随意访问，换来更稳定的缓存、并行和构建正确性；需要全局分析时采用“收集任务 + 插桩任务”分阶段设计。
### 3. Android 字节码库的现实选择
> 本节为**扩展内容**。
| 工具 | 底层/特点 | 当下判断 |
|---|---|---|
| ByteX | ASM + 多插件合并为单 Transform | 经典平台化思路，但主设计依赖旧 Transform；AGP 8+ 需确认 fork/迁移状态 |
| Booster | ASM/Javassist、构建优化与 CHA | 公开版本重点覆盖 AGP 7.x；AGP 8+ 接入前做兼容验证 |
| Lancet | 注解描述 `@Insert`/`@Proxy`，编译期织入 | 原版年代较早；可考察 LancetX 等维护分支 |
| AspectJX | ajc + Android Gradle 插件 | 对 Kotlin 有一定支持，但与新 AGP/Java 版本耦合强 |
| 官方 Instrumentation API | `AsmClassVisitorFactory` | 新项目首选，生命周期和增量语义由 AGP 保证 |
- 不要把“框架 Star 多”当兼容保证；检查最新 release、AGP 集成测试与是否仍引用 `com.android.build.api.transform`。
## 六、关键代码速查
### 1. 进入/退出耗时插桩
```java
final class TraceMethod extends AdviceAdapter {
    private int start; private final String name;
    TraceMethod(int access, String name, String desc, MethodVisitor mv) {
        super(Opcodes.ASM9, mv, access, name, desc); this.name = name;
    }
    @Override protected void onMethodEnter() {
        invokeStatic(Type.getType(System.class), new Method("nanoTime", "()J"));
        start = newLocal(Type.LONG_TYPE); storeLocal(start);
    }
    @Override protected void onMethodExit(int opcode) {
        visitLdcInsn(name);
        invokeStatic(Type.getType(System.class), new Method("nanoTime", "()J"));
        loadLocal(start); math(SUB, Type.LONG_TYPE);
        invokeStatic(Type.getType(TraceSink.class),
                new Method("record", "(Ljava/lang/String;J)V"));
    }
}
```
- `ClassReader → ClassVisitor → TraceMethod → ClassWriter(COMPUTE_FRAMES)` 即可接入；`onMethodExit` 覆盖显式 `RETURN`/`ATHROW`，完整异常 finally 语义需另加 catch-all handler。
### 2. TREE API：在正常返回前插日志
```java
void insertBeforeReturns(MethodNode mn) {
    for (AbstractInsnNode in : mn.instructions.toArray()) {
        int op = in.getOpcode();
        if (op < Opcodes.IRETURN || op > Opcodes.RETURN) continue;
        InsnList p = new InsnList();
        p.add(new LdcInsnNode("Bytecode"));
        p.add(new LdcInsnNode(mn.name + " exit"));
        p.add(new MethodInsnNode(Opcodes.INVOKESTATIC, "android/util/Log", "d",
                "(Ljava/lang/String;Ljava/lang/String;)I", false));
        p.add(new InsnNode(Opcodes.POP));
        mn.instructions.insertBefore(in, p);
    }
}
```
### 3. AGP `AsmClassVisitorFactory`
```kotlin
abstract class TraceFactory : AsmClassVisitorFactory<InstrumentationParameters.None> {
    override fun isInstrumentable(data: ClassData) =
        data.className.startsWith("com.example.") && !data.className.endsWith("BuildConfig")
    override fun createClassVisitor(context: ClassContext, next: ClassVisitor): ClassVisitor =
        TraceClassVisitor(Opcodes.ASM9, next)
}
androidComponents.onVariants { variant ->
    variant.instrumentation.transformClassesWith(
        TraceFactory::class.java, InstrumentationScope.PROJECT
    ) { }
    variant.instrumentation.setAsmFramesComputationMode(
        FramesComputationMode.COMPUTE_FRAMES_FOR_INSTRUMENTED_METHODS)
}
```
## 七、面试宝典
### Q: 1：ASM 的 CORE API 与 TREE API 本质区别是什么？
A:CORE 是事件驱动、单遍流式模型，`ClassReader` 按顺序回调 visitor，速度快、内存低；TREE 先把整个类构造成 `ClassNode/MethodNode/InsnList`，可任意回看和修改，但更耗时耗内存。局部插桩优先 CORE，全局控制流或复杂模式变换优先 TREE。
### Q: 2：`ClassReader → ClassVisitor → ClassWriter` 各负责什么？
A:`ClassReader` 解析 class 并产生事件，`ClassVisitor` 过滤、改写或追加事件，`ClassWriter` 消费事件并重建常量池及 class 字节数组。多个 visitor 可按装饰器模式串联。
### Q: 3：`COMPUTE_MAXS` 和 `COMPUTE_FRAMES` 选哪个？
A:只改变线性指令且原帧仍有效时用 `COMPUTE_MAXS`；改变控制流、局部变量类型或不确定帧正确性时用 `COMPUTE_FRAMES`。后者还要传播类型并合并控制流分支，所以更慢，并可能触发公共父类解析。
### Q: 4：为什么 `COMPUTE_FRAMES` 会在 Android 插件里报类找不到？
A:默认 `ClassWriter.getCommonSuperClass()` 通过 JVM 类加载器加载两个类型求公共父类，但 Android 依赖可能只存在于构建 classpath 或尚未生成。应使用 AGP 的 class context/自建继承索引，而不是依赖插件进程的默认类加载器。
### Q: 5：如何在方法入口和出口插桩？
A:入口在 `visitCode` 后插；出口在 `visitInsn` 遇到 `IRETURN..RETURN` 或 `ATHROW` 前插。构造器优先 `AdviceAdapter.onMethodEnter`，它会延迟到 `super()/this()` 完成后，避免使用未初始化 `this`。
### Q: 6：为什么只拦 `ATHROW` 仍可能漏记异常退出？
A:当前方法调用的下游指令可直接抛异常并沿异常表向外传播，当前方法字节码不一定出现对应 `ATHROW`。完整 finally 语义要用覆盖整个方法的 catch-all handler，记录后再抛出。
### Q: 7：`Label` 是什么，为什么不能跨方法复用？
A:它是方法内字节码偏移的符号锚点，被跳转、异常表、帧、行号和局部变量范围引用；最终偏移只在所属方法布局确定后计算，所以跨方法复用没有意义且会破坏解析。
### Q: 8：`visitMethodInsn` 的参数分别是什么？
A:`opcode` 指调用类型，`owner` 是内部类名，`name` 是方法名，`descriptor` 描述参数和返回类型，现代 ASM 的 `isInterface` 表示 owner 是否接口。构造器名固定为 `<init>` 并用 `INVOKESPECIAL`。
### Q: 9：Transform API 为什么被移除，迁移到什么？
A:Transform 让插件自行遍历全量目录/JAR，妨碍 AGP 做细粒度增量、并行和缓存，也容易破坏构建正确性。AGP 8.0 移除后，字节码修改迁到 `variant.instrumentation.transformClassesWith` 与 `AsmClassVisitorFactory`；增加产物则走 Artifacts API。
### Q: 10：如何定位 `VerifyError`？
A:先用 `CheckClassAdapter.verify`，再用 `TraceClassVisitor/ASMifier` 比较转换前后；重点检查每个分支汇合点的局部变量/栈类型、返回值是否仍在栈顶、`long/double` 双 slot、构造器未初始化对象以及异常 handler 入口栈。
### Q: 11：为什么说 ASM 是 AOP 的底层能力之一？
A:AOP 先用 pointcut 决定“改哪里”，再用 advice 决定“加什么”；在编译期织入时，最终仍要把 advice 调用写入目标 class。ASM 提供的是更底层、无语义约束的 class 改写能力。
### Q: 12：Kotlin 字节码插桩有什么额外坑？
A:源码函数可能生成 `$default`、`access$`、桥接方法、lambda/匿名类和 `Continuation` 状态机；`suspend` 方法实际返回 `Object` 并多一个 `Continuation` 参数。切点必须基于编译后 descriptor 设计，并防止同一语义被多个合成方法重复统计。
## 八、篇幅评估与去留建议
- **原文篇幅**：用户标注约 13.7 万字符、102 页；提取文本为 4,543 行、约 224 KB，正文页码显示 101 页。
- **内容密度评估**：**高**。
- **去留建议**：**建议保留原 PDF**。
- **理由**：原书包含完整 visitor 协议、帧/控制流推导、TREE 分析框架和大量边界案例，本总结适合复习，但不能替代原书作为实现细节参考。

---

## 面试追问补充：ASM4

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：ASM4 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：visitor 生命周期、字节码验证、增量与兼容性。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

