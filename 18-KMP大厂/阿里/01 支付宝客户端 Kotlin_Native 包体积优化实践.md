原文地址：https://mp.weixin.qq.com/s/vcuo2YJsrn3kQcTNuoLuGQ

# 01 支付宝客户端 Kotlin_Native 包体积优化实践

公众号：支付宝体验科技 | 作者：李皓骅(亿晨) | 发布时间：2025-05-07 17:00

![封面图](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_01.jpg)


本文作者为支付宝技术部的李皓骅(亿晨)，他将在本文中讨论 Kotlin/Native 的包体积的优化方法，主要包括包括：编译参数优化、精细管理导出符号 + DCE 的优化方法（暂时未讨论 Kotlin/JVM 等情况）。文中提到的优化策略部分来源于社区的公开讨论，部分则是在阅读 Kotlin 源码基础上做出的扩展与定制，已取得一定初步成效。需要强调的是，优化始终是一个持续迭代的过程，未来仍有更多手段值得进一步探索，欢迎同行共同交流与探讨。![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_02.png)

背景在支付宝客户端采用三端一码（即 Android、iOS、鸿蒙使用同一套代码）的背景下，我们引入了基于 Kotlin Multiplatform (KMP) 的原生跨端开发模式。这意味着：
- Android 平台采用了 **Kotlin/JVM**。
- iOS 和鸿蒙平台则使用了 **Kotlin/Native**（未来可能扩展到 **Kotlin/JS 或 Kotlin/Wasm**）。

同时，我们的跨端 UI 方案也引入了 **Compose Multiplatform (CMP)**，并且使用了一些如 **Lottie（Compottie）** 等第三方库。

然而，随着 Kotlin 和 Compose 等框架的引入，整体应用安装包的体积明显增加。为了解决这一问题，我们需要深入分析和挖掘 Kotlin/Native 编译出的代码中，有哪些部分的体积可以进一步压缩和优化。

我们的目标很明确：

- **降低支付宝客户端的安装包大小**，提升用户的下载体验。
- **降低新接入 KMP 和 CMP 框架的独立应用的初次安装包体积成本**，让跨端技术更加高效、经济地落地。![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_03.png)

![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_02.png)

优化方案 1从 Kotlin 2.0 升级至 Kotlin 2.1 后，Kotlin/Native 编译产物的体积增加了数兆甚至更多。经搜索发现，这一现象的主要原因可能与 Kotlin/Native 使用了更高版本的 LLVM 工具链有关。

为解决该问题，我们向 Kotlin 官方提交 Issue 展开讨论，并确定了初步优化方案。

Issue 地址：https://youtrack.jetbrains.com/issue/KT-74981

**核心思路**：通过增加 LLVM 优化参数和优化 pass（如开启 `-Os` 尺寸优化模式、启用全局死代码消除 `globaldce`，以及链接时优化 `lto` 等）来减少产物体积，从而降低应用安装包大小，提升用户体验。

在“壳工程”里增加 freeCompilerArgs:

```
@OptIn(org.jetbrains.kotlin.gradle.ExperimentalKotlinGradlePluginApi::class)
kotlin {
    compilerOptions {
        freeCompilerArgs.add("-Xllvm-module-passes=default<Os>")
        freeCompilerArgs.add("-Xllvm-lto-passes=internalize,globaldce,lto<Os>")
        freeCompilerArgs.add("-Xoverride-konan-properties=clangOptFlags.ios_arm64=-Os")
    }
    // 或者
    targets.withType<org.jetbrains.kotlin.gradle.plugin.mpp.KotlinNativeTarget> {
        compilations.all {
            kotlinOptions.freeCompilerArgs += "-Xllvm-module-passes=default<Os>"
            kotlinOptions.freeCompilerArgs += "-Xllvm-lto-passes=internalize,globaldce,lto<Os>"
            kotlinOptions.freeCompilerArgs += "-Xoverride-konan-properties=clangOptFlags.ios_arm64=-Os"
        }
    }
    // 其他
}
```

这个编译参数优化手段能减小几兆（10%）的包体积，但是平均来讲，仅把 Kotlin 2.1 拉回到 Kotlin 2.0 同期包大小水平，我们还有没有其他的方法呢？进一步分析 binary 产物注：以下用 K/N 代替 Kotlin/Native 这个术语，这也是 Jetbrains 官方的用法。Kotlin/Native 顾名思义是把 Kotlin 语言编译到机器代码，也就是 iOS 和鸿蒙绝大部分情况是 arm64 代码。
- 鸿蒙上的 K/N 的产物是一个 libxxx.so 文件，会被 DevEco Studio 最终 hap 包编译的时候，strip 掉 DWARF 调试信息，然后直接 copy 到鸿蒙 hap 安装包内
- iOS 的 K/N 最终编译产物是一个 framework 包，里面包含 .h 头文件和 .o 目标文件，.o 中的代码包括了一份 Kotlin 逻辑编译生成的机器码

笔者并非专业的 iOS 开发，经过和专业同学的讨论，有以下几种方法可以查看 iOS & 鸿蒙端的 Kotlin/Native 产物：
- 方法 1： iOS 使用 LinkMap 分析包大小
- 方法 2：iOS & 鸿蒙，使用 IDA Pro 逆向查看带符号产物，间接推断哪些符号被裁掉了，以及函数长什么样子？

灵感点最初，我们尝试从 iOS 和鸿蒙 KMP 项目的“壳工程”入手。在其 `build.gradle.kts` 文件中，将 Kotlin Native 配置里的导出库（export library）设置为“不导出”（no export）。经过实验，这种方式确实能显著减少最终产物的体积，压缩幅度接近一半。然而，这也导致最终生成的 Framework 或者 so 文件中，导出的函数符号数量大幅减少，甚至只有少数几个可见的符号。（具体的摸索和调研过程此处省略……）经过多次试验和分析，以鸿蒙平台为例，最终确定 so 文件中的函数符号主要包括以下几种：kotlin 函数的机器码：即 "_kfun" 函数，包含了纯 kotlin 逻辑的函数![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_04.png)

从 C/ObjC 调用到 Kotlin 的桥接代码：即 ""，每个函数都包含了：检查 Kotlin runtime 初始化、检查安全点等![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_05.png)

从 Kotlin 调用到 C/ObjC的 c interop/oc interop 的代码，包含objc_alloc/init/createStableRef的模版代码：![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_06.png)

![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_07.png)

![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_08.png)

测试方法首先需要明确测试方法。iOS 测试方法：

在 iOS 平台上进行包体积评估时，必须在 **Xcode 配置为 Release 模式**，并使用以下 Gradle 命令构建：

```
./gradlew linkReleaseFrameworkIosArm64
```

⚠️ **注意**：绝不能使用 Debug 模式来评估包体积。因为最终上线构建会使用 Release 配置，并启用 `-opt` 编译选项，该选项会触发编译器的一系列优化 pass（包括 DCE、LTO 等），从而显著影响最终产物体积。

此外，评估结果应以最终生成的 IPA 包体积为准，而不仅仅是中间产物如 `Framework` 的大小。这是因为在 Xcode 链接阶段，系统还会进行符号裁剪和链接级优化，进一步影响最终的包大小。只有通过观察 IPA 体积变化，才能全面评估优化效果。

鸿蒙测试方法：

使用最新版本的 **DevEco IDE**（配合最新 SDK），执行以下 Gradle 命令构建鸿蒙应用：

```
./gradlew linkReleaseOhosArm64
```

构建后，我们分别分析了：

- **hap 包内未 strip 之前**的 `libkmp.so` 文件体积；
- **hap 包作为 zip 文件解压后**的 `libkmp.so` 文件体积。

通过以上分析，我们可以更加直观地评估和验证上述优化手段对实际二进制产物体积的影响。

Kotlin 2.1.0 官方方案经过深入代码分析，我们发现 Kotlin 2.1 相较于 Kotlin 2.0 增加了一个重要的特性：在 Kotlin 2.1 中，引入了新的配置选项 `objCExportEntryPointsPath`，允许开发者通过配置文件精细控制哪些 Kotlin 代码需要被导出到 Objective-C/Swift 中。

特性 commit 地址：https://github.com/JetBrains/kotlin/commit/9ef93a1ad5ff0e31375d7d588d261cc498bb0802

这个提交为我们提供了 **DCE** 和 **export** 的精细化控制思路。

### 入口点确定：

Kotlin 代码通过 **ObjCEntryPoints** 接口来控制哪些代码暴露给 ObjC。官方 commit 中新增的功能允许通过配置文件来精确指定导出规则。如果没有指定配置，则默认使用 `ObjCEntryPoints.ALL`，即导出所有可见代码。

### DCE 处理流程：

在 K/N 编译流程中，DCE 在文件（`kotlin-native/backend.native/compiler/ir/backend.native/src/org/jetbrains/kotlin/backend/konan/driver/phases/TopLevelPhases.kt）的` `runCodegen` 方法中调用：

```
/**
 * Compile lowered [module] to object file.
 * @return absolute path to object file.
 */
private fun PhaseEngine<NativeGenerationState>.runCodegen(module: IrModuleFragment) {
    val optimize = context.shouldOptimize()
    module.files.forEach {
        runPhase(ReturnsInsertionPhase, it)
    }
    val moduleDFG = runPhase(BuildDFGPhase, module, disable = !optimize)
    val devirtualizationAnalysisResults = runPhase(DevirtualizationAnalysisPhase, DevirtualizationAnalysisInput(module, moduleDFG), disable = !optimize)
    // 这里:
    val dceResult = runPhase(DCEPhase, DCEInput(module, moduleDFG, devirtualizationAnalysisResults), disable = !optimize)
    runPhase(RemoveRedundantCallsToStaticInitializersPhase, RedundantCallsInput(moduleDFG, devirtualizationAnalysisResults, module), disable = !optimize)
    runPhase(DevirtualizationPhase, DevirtualizationInput(module, devirtualizationAnalysisResults), disable = !optimize)
    // Have to run after link dependencies phase, because fields from dependencies can be changed during lowerings.
    // Inline accessors only in optimized builds due to separate compilation and possibility to get broken debug information.
    module.files.forEach {
        runPhase(PropertyAccessorInlinePhase, it, disable = !optimize)
        runPhase(InlineClassPropertyAccessorsPhase, it, disable = !optimize)
        runPhase(RedundantCoercionsCleaningPhase, it)
        // depends on redundantCoercionsCleaningPhase
        runPhase(UnboxInlinePhase, it, disable = !optimize)

    }
    runPhase(CreateLLVMDeclarationsPhase, module)
    runPhase(GHAPhase, module, disable = !optimize)
    runPhase(RTTIPhase, RTTIInput(module, dceResult))
    val lifetimes = runPhase(EscapeAnalysisPhase, EscapeAnalysisInput(module, moduleDFG, devirtualizationAnalysisResults), disable = !optimize)
    runPhase(CodegenPhase, CodegenInput(module, lifetimes))
}
```

具体执行代码是：

```
val dceResult = runPhase(DCEPhase, DCEInput(module, moduleDFG, devirtualizationAnalysisResults), disable = !optimize)
```

DCE 的核心实现在 kotlin-native/backend.native/compiler/ir/backend.native/src/org/jetbrains/kotlin/backend/konan/optimizations/DCE.kt 文件中。DCE 如何识别未使用的代码：
- DCE 过程首先构建一个调用图(CallGraph)，标记所有从根节点可达的函数
- 根节点包括：

- 所有被 ObjC 导出的函数（通过 ObjCEntryPoints 配置决定）

- 程序入口点和其他必要函数

- 所有从这些根节点无法达到的函数被视为"死代码"，会被 DCE 移除

ObjC导出与DCE的关系：
- 当你通过 objcExportEntryPointsPath 配置文件限制导出的函数时，那些不在白名单中的函数不会被标记为"根节点"
- 如果这些函数同时也没有被 Kotlin 代码本身使用（即从其他根节点不可达），它们会被 DCE 识别为死代码并移除
- 这样可以有效减少最终二进制文件的大小，因为只有真正需要的代码才会被保留

在代码实现上，主要涉及几个关键部分：
- ObjCExportMapper.shouldBeExposed 方法，这个方法决定了一个类或函数是否应该暴露给 ObjC，它会检查：

- 是否在 entryPoints 中被指定（通过entryPoints.shouldBeExposed(descriptor)）

- 是否有 ObjCName 注解（通过 hasExportAnnotation(descriptor)）

- 还会检查其他条件如可见性、是否被标记为 hidden 等

- ObjCEntryPoints 实现：

- 默认实现 ObjCEntryPoints.ALL 总是返回 true

- 自定义实现会检查给定的描述符是否匹配配置文件中指定的规则

- DCE 实现，实际执行 DCE 的代码，它会：

- 构建调用图

- 标记所有可达的函数

- 移除不可达的函数

总结

当通过配置项 `-Xbinary=objcExportEntryPointsPath=export-entrypoints.txt` 指定了导出白名单后，Kotlin Native 编译器将首先根据此白名单确认哪些代码需要暴露给 ObjC。在随后的 DCE 阶段中，只有以下代码会被保留：

- 被明确指定导出的代码；
- 从导出代码可达的（间接被调用或依赖的）代码。

未满足上述条件的其他代码，将会被 DCE 自动移除。通过这种方式，可以有效地减小最终产物的二进制大小。

换句话说，我们通过对需要导出的符号（包括全局函数、类方法 method、属性 property、可调用对象 callable 等）做精确的导出配置，便于 DCE 更细粒度地确定哪些代码是实际需要的，从而移除大量无用的 Kotlin 代码，以达到压缩安装包体积的目标。

可以通过下图来直观说明为什么精细化的导出配置能够协助 DCE 更有效地删除死代码、降低包体积。

![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_09.png)

![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_10.png)

![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_02.png)

最终优化方案 2

通过以下两项优化，我们成功实现了 iOS Framework 的大幅裁剪，体积减少超过 **50%**，而鸿蒙的包体积则减少了 **15%** 以上。

1. **增强官方 `-Xbinary=objcExportEntryPointsPath` 配置能力：**   通过支持对 **class** 的导出，我们可以更加灵活地控制哪些类需要暴露给 ObjC，从而优化导出符号的管理。
2. **引入新的注解 `@ObjCExport` 和 `@CExport`：**   这些注解类似于官方的 `@CName` 和 `@ObjCName`。我们在编译器的 `ObjCExportMapper.shouldBeExposed` 方法中，加入了对 `descriptor` 或其“父级”是否具有 `@ObjCExport` 注解的判断逻辑。如果符号或其父级标记了该注解，符号则会被导出到头文件，否则不进行导出。

代码实现细节已存储在内部仓库，具体代码略去。在逻辑上，这个过程与 `@HiddenFromObjC` 注解的反向操作类似。值得注意的是，`@HiddenFromObjC` 注解通常用于处理 **@Composable** 函数，在经过 Compose 编译器的语法糖处理后，结构发生较大变化，导致无法进行导出的场景。我们在鸿蒙平台也实现了类似的处理方案。

通过上述优化方案，我们达成了以下显著的包体积优化效果：

- **iOS Framework** 编译后的二进制产物体积从 **28MB** 减少到 **15MB**。
- 支付宝 **iOS 整个 IPA 包**体积减少约 **4.4MB**。
- 鸿蒙（OHOS）平台 KMP 动态库在进行 strip 优化后体积减少约 **8MB**。

通过使用 IDA Pro 对鸿蒙平台的 compottie 包体积进行分析：![image.png](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_11.jpg)

裁剪前：存在大量未被实际调用的 Kotlin 符号。![image.png](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_12.jpg)

开启 export 裁剪后：未被调用且未在 objcexport/cexport 配置导出的 Kotlin 符号成功被 DCE 移除。![](01_支付宝客户端_Kotlin_Native_包体积优化实践_img_02.png)

总结本文分享了我们在使用 Kotlin/Native 优化编译产物包体积方面的一些探索与实践。此外，我们团队还在运行时性能优化、稳定性监控等方面开展了一些技术探索，并已成功落地上线，后续我们将继续分享更多实践经验，敬请期待。
