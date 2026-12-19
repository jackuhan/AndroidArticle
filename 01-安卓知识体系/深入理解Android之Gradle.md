# 深入理解Android之Gradle

## 一、书籍速览

**定位**：innost（邓凡平）《深入理解Android》系列分册，主题是 **Gradle 构建体系在 Android 上的落地**，前半讲 **Groovy 语言基础**（因为 Gradle 的 DSL 就是 Groovy），后半讲 **Gradle 对象模型、生命周期与 Android 构建脚本的编写**。

**来源与作者**：基于 Gradle 2.x 与 **Android Gradle Plugin 1.2.3** 时代（约 2015 年），示例工程 `posdevice` 是一个多项目（multi-project）POS 设备 SDK。

**适合谁**：看得懂 `build.gradle` 但不知道 `apply plugin` 到底做了什么、不知道 `dependencies` 为什么这么写、想自己写 Task 和 Plugin 的 Android 工程师。

**前置知识**：Java / Android 开发经验、用过命令行 `gradle`、了解一点脚本语言。

**一句话价值判断**：**Groovy 部分与「Gradle 对象模型 + 生命周期」部分是全书中唯一能跨版本存活至今的硬核内容**；而 AGP 脚本部分（`compile`、`jcenter`、Transform 前的老 DSL）已全面过时，需要靠本文第五节大幅扩展才能用于当下。

**在这条主线上的位置**：主线是 **代码安全（Java Security） → 系统强制访问控制（SEAndroid） → 构建产物与流程（Gradle）**。本册处在**最后也是收口的一环**：前两册定义的「密钥如何保护」「进程能访问什么资源」，最终都要通过构建系统固化进产物——**签名配置 `signingConfigs`、变体 `buildTypes`/`productFlavors`、代码混淆 R8、APK 签名方案 v2/v3/v4、以及字节码插桩（AOP / 埋点 / 加固）**，全部在 Gradle 与 AGP 里完成。

## 二、知识地图

### 2.1 构建主流程与两阶段边界

```text
命令行 gradle assembleDebug
        |
        v
[ Initialization 初始化阶段 ]
   settings.gradle -> 决定哪些 Project 参与构建（include 'xxx'）
        |            创建 Settings 对象；为每个 module 创建 Project 对象
        v
[ Configuration 配置阶段 ]  <<<< 所有 build.gradle 在这里被执行完 >>>
   解析根 build.gradle 与各子 project 的 build.gradle
     -> apply plugin（注册 Extension、创建 Task）
     -> android { } / dependencies { } 等 Script Block 求值
     -> 建立 Task 之间的 dependsOn / mustRunAfter 依赖
     -> 形成 Task 有向无环图（DAG）
        |
        |==== 边界：taskGraph 冻结（afterEvaluate / whenReady 在此之后）====
        v
[ Execution 执行阶段 ]
   按 DAG 拓扑序执行被选中的 Task（assembleDebug 及其依赖）
   每个 Task 依次执行 actions: doFirst 队列 -> TaskAction 主体 -> doLast 队列
```

**关键边界**：`Configuration` 阶段执行的是**脚本本身**，`doLast { }` 里的闭包**不会**在配置期执行；`Execution` 阶段只跑 Task 的 action。混淆「配置期代码」与「执行期代码」是绝大多数 Gradle 脚本 bug 的根源。

### 2.2 Project / Task / Extension / Plugin 四者关系

```text
Settings
  | include ':app', ':lib'
  v
Project (根) -------------------------> Project (:app), Project (:lib)
  |                                        |
  | apply plugin: 'com.android.application'|
  v                                        v
Plugin.apply(Project)                  Extension: android { ... }
  |  1) project.extensions.create()        |  compileSdk / buildTypes /
  |  2) project.tasks.register(...)        |  productFlavors / signingConfigs
  |  3) afterEvaluate 里按 extension       v
  |     的值再派生 Task                   Variant（构建变体）
  v                                        |
Task 容器                                  | 由 buildTypes x flavors 笛卡尔积生成
  assemble / assembleDebug / compileDebugJavaWithJavac / ...
  |  每个 Task 有 inputs / outputs（增量构建依据）
  |  每个 Task 有 actions 列表（doFirst / doLast）
  v
NamedDomainObjectContainer<BuildType / ProductFlavor / SigningConfig>
   -> android.buildTypes { release { ... } } 里的 release 就是容器里的一个命名对象
```

### 2.3 Groovy 与 Gradle DSL 的映射

```text
Groovy 语言特性              Gradle DSL 中的体现
-------------------------------------------------------------
def / 动态类型          ->  脚本里几乎不写类型
Closure 闭包            ->  dependencies { }、android { } 的大括号
it 隐式参数             ->  tasks.withType(JavaCompile) { it.dependsOn ... }
尾随闭包省略圆括号       ->  repositories { jcenter() } 等价于 repositories({...})
Map 字面量              ->  manifestPlaceholders = [CHANNEL: "google"]
Range / List            ->  for (i in 1..10)
元编程 methodMissing     ->  DSL 里未定义的名字被动态派发（Extension 的属性）
```

## 三、核心干货

### 3.1 Groovy 基础（原书第一大块）

| 特性 | 要点 |
| --- | --- |
| `def` | 动态类型；`def x = 1` 与 `int x = 1` 在脚本中都能用 |
| 字符串 | 单引号是 `String`（不插值），双引号是 `GString`（`"${x}"` 插值），三引号支持多行 |
| 闭包 `Closure` | `{ param -> body }`；单参数可省略声明，用隐式 `it`；**闭包可以赋值给变量、作为参数传递、设置 `delegate`** |
| 尾随闭包 | `foo(Closure)` 可写成 `foo { }`，这是所有 Gradle DSL 长相的来源 |
| List / Map / Range | `def l = [1,2,3]`、`def m = [key: 'value']`、`1..10` |
| `XmlSlurper` | GPath 语法解析 XML，原书用它读 `AndroidManifest.xml` |
| I/O | `file.withInputStream { }` / `withOutputStream { }` 自动关闭流 |
| 方法的最后一行即返回值 | 不需要 `return` |

### 3.2 Gradle 三类核心对象

| 对象 | 生命周期 | 获取方式 | 典型用途 |
| --- | --- | --- | --- |
| `Gradle` | 单次构建一份 | `project.gradle` | 全局钩子 `gradle.taskGraph.whenReady`、`gradle.ext` 全局属性 |
| `Settings` | 初始化阶段 | `settings.gradle` 内 | `include` 决定参与构建的 module |
| `Project` | 每个 module 一份 | `project` | `apply plugin`、`dependencies`、`task`、`ext` |

**原书示例**：`gradle.ext.api = properties.getProperty('sdk.api')`，把命令行 `-Psdk.api=xx` 传进来的值存到 `Gradle` 的 extra property 上，供所有子 project 用 `gradle.api` 访问。

### 3.3 Script Block 的本质

原书的核心洞见：**`build.gradle` 里看到的每一个块（`buildscript`、`repositories`、`dependencies`、`android`、`subprojects`）都不是语法，而是「一个方法 + 一个 Closure 参数」的调用**，方法由 `Project` 或 Plugin 注册的 Extension 提供。

```groovy
// 原书 utils.gradle 里的典型写法：把闭包挂到 ext 上，供其他脚本复用
ext {
    getVersionNameAdvanced = this.&getVersionNameAdvanced
    disableDebugBuild      = this.&disableDebugBuild
}
```

`apply from: 'utils.gradle'` 之后，别的脚本就能直接调 `getVersionNameAdvanced()`。**这就是老项目里 `utils.gradle` 的原理。**

### 3.4 Task：Gradle 的最小执行单元

| 概念 | 说明 |
| --- | --- |
| `doFirst { }` | 向 action 队列**头部**插入，最先执行 |
| `doLast { }` | 向 action 队列**尾部**追加，最后执行；老写法 `task foo << { }` 的 `<<` 就是 `doLast` |
| `dependsOn` | 强依赖，决定执行顺序与被拉入 DAG |
| `mustRunAfter` | 只约束顺序，**不**引入依赖（不会导致对方被调度） |
| `shouldRunAfter` | 同上但更弱，可被忽略 |
| `finalizedBy` | 声明「谁在我之后必定执行」，常用于清理或报告生成 |
| `inputs` / `outputs` | **增量构建的判定依据**；两者都没变则 Task 被标记为 `UP-TO-DATE` 并跳过 |
| `onlyIf { }` | 条件跳过 |
| `enabled = false` | 直接禁用 |

**经典陷阱（原书重点强调）**：

```groovy
task myTask {           // 闭包体在 Configuration 阶段就执行！
    println "配置期"
}
task myTask2 << {       // << 即 doLast，在 Execution 阶段才执行
    println "执行期"
}
```

### 3.5 增量构建与 UP-TO-DATE

Gradle 在执行 Task 前会对比**上一次执行后的快照**：`inputs`（源文件、参数）与 `outputs`（产物文件、目录）的哈希都没变，则直接跳过并标记 `UP-TO-DATE`。

- 自定义 Task 必须用 `@Input` / `@InputFiles` / `@OutputDirectory` / `@OutputFile` / `@Internal` 注解标注属性，否则**增量构建失效**（要么永远重跑，要么错误地跳过）。
- `@TaskAction` 标注真正干活的方法。
- 一组相关的 `@Input` 建议用 `@Nested` 或 `@Input` 的 POJO 打包。

### 3.6 多项目构建（原书 `posdevice` 案例）

```groovy
// settings.gradle
include 'CPosSystemSdk', 'CPosDeviceSdk', 'CPosSdkDemo', 'CPosDeviceServerApk', 'CPosSystemSdkWizarPosImpl'

// 根 build.gradle：用 subprojects 统一给所有子模块注入配置
subprojects {
    buildscript {
        repositories { jcenter() }
        dependencies { classpath 'com.android.tools.build:gradle:1.2.3' }
    }
}
```

- `allprojects { }`：包含根 project；`subprojects { }`：只包含子 project。
- 原书还演示了 `clean.dependsOn 'cposCleanTask'`、`tasks.getByName("assemble") { it.doLast { copyOutput(true) } }`，即**在现有 Task 上挂自己的收尾逻辑**（拷贝产物到统一目录）。
- `project.afterEvaluate { disableDebugBuild() }`：等所有模块配置完成、Task 图基本成型后再做调整。

### 3.7 AGP 脚本配置（原书版本 + 现代对照）

| 原书（AGP 1.2.3） | 现代（AGP 7/8） | 说明 |
| --- | --- | --- |
| `apply plugin: 'com.android.application'` | `plugins { id 'com.android.application' }` | 推荐用 `plugins {}` 块 |
| `compileSdkVersion gradle.api` | `compileSdk 34` 或 `compileSdk = 34`（Kotlin DSL） | 去掉了 `Version` 后缀 |
| `buildToolsVersion "22.0.1"` | 通常省略（AGP 自动选） | 按需显式指定 |
| `compile 'xxx'` | `implementation 'xxx'` | **`compile` 已于 Gradle 7 移除** |
| `jcenter()` | `mavenCentral()` / `google()` | **jcenter 已于 2021 停止服务** |
| `sourceSets { main { manifest.srcFile ... } }` | 默认约定目录，一般不改 | 非标准目录结构才用 |
| `proguardFile 'proguard-project.txt'` | `proguardFiles(getDefaultProguardFile(...), 'proguard-rules.pro')` | R8 默认开启 |
| `applicationVariants.all` | `androidComponents { onVariants { } }` | AGP 10 将移除 legacy API |

**`android { }` 扩展的关键子块**：

| 子块 | 作用 |
| --- | --- |
| `defaultConfig` | `applicationId`、`minSdk`/`targetSdk`、`versionCode`/`versionName`、`testInstrumentationRunner` |
| `buildTypes` | `debug` / `release`：`minifyEnabled`、`proguardFiles`、`signingConfig`、`debuggable`、`shrinkResources` |
| `productFlavors` | 渠道/版本维度：`dimension`、`applicationIdSuffix`、`versionNameSuffix`、`manifestPlaceholders`、`buildConfigField` |
| `signingConfigs` | `storeFile`、`storePassword`、`keyAlias`、`keyPassword`；AGP 7+ 还有 `enableV1/V2/V3/V4Signing` |
| `sourceSets` | 源码/资源/ Manifest 路径重定向 |
| `compileOptions` / `kotlinOptions` | Java/Kotlin 版本与 JVM target |
| `packagingOptions` | 排除/合并冲突资源与 so |
| `variantFilter` | 过滤掉不需要的变体，加速构建 |

**构建变体（Variant）**：`buildTypes × productFlavors` 的**笛卡尔积**。2 个 flavor 维度 × 3 个 flavor × 2 个 buildType = 12 个变体，每个变体对应一组 Task（`assembleGoogleRelease` 等）。

### 3.8 依赖配置与冲突解决

| 配置 | 语义 |
| --- | --- |
| `implementation` | 只对当前模块可见，**不传递**给消费者，编译期隐藏 → 加速增量编译 |
| `api` | 传递给消费者（等同老 `compile`），改了会触发下游重编 |
| `compileOnly` | 只参与编译，不打进产物（如 `provided`） |
| `runtimeOnly` | 只参与运行 |
| `annotationProcessor` / `kapt` | 注解处理器 |
| `testImplementation` / `androidTestImplementation` | 测试依赖 |

**冲突解决三板斧**：

```kotlin
configurations.all {
    resolutionStrategy {
        force("com.squareup.okhttp3:okhttp:4.12.0")   // 强制指定版本
        failOnVersionConflict()                        // 有冲突直接失败，暴露问题
        eachDependency {                               // 统一改写
            if (requested.group == "org.jetbrains.kotlin") useVersion("1.9.24")
        }
    }
}
dependencies {
    implementation("com.example:lib:1.0") {
        exclude(group = "com.google.guava", module = "guava")  // 排除传递依赖
        isTransitive = false
    }
}
```

常用排查命令：`./gradlew :app:dependencies --configuration releaseRuntimeClasspath`，用 `dependencyInsight --dependency guava` 定位是谁引入的。

### 3.9 自定义 Plugin 与 Task

```groovy
// 直接在脚本里定义（原书风格）
apply plugin: 'com.android.library'
task buildNative(type: Exec) {
    commandLine "/${project.gradle.ndkDir}/ndk-build", '-C', file('jni').absolutePath
}
tasks.withType(JavaCompile) { compileTask -> compileTask.dependsOn buildNative }
```

这段的意思是：给所有 `JavaCompile` 类型的 Task 加一个前置依赖，让 NDK 编译先跑完。**`tasks.withType(X) { }` 是批量操作已有 Task 的标准写法。**

正式的独立插件写法（现代，Kotlin/Java）：

```kotlin
class MyPlugin : Plugin<Project> {
    override fun apply(project: Project) {
        val ext = project.extensions.create("myConfig", MyExtension::class.java)
        project.tasks.register("myTask", MyTask::class.java) {
            it.inputDir.set(ext.inputDir)
            it.outputFile.set(project.layout.buildDirectory.file("out.txt"))
        }
    }
}
```

发布时需在 `src/main/resources/META-INF/gradle-plugins/<id>.properties` 中写 `implementation-class=...`，或使用 `gradlePlugin { plugins { create("x") { id = ...; implementationClass = ... } } }`（`java-gradle-plugin`）。

### 3.10 构建提速手段

| 手段 | 做法 |
| --- | --- |
| Daemon | 默认开启，复用 JVM，避免每次冷启动 |
| 并行执行 | `org.gradle.parallel=true`（`--parallel`），多个独立 module 同时构建 |
| 构建缓存 | `org.gradle.caching=true`，复用**跨机器/跨分支**的 Task 输出 |
| 配置缓存 | `org.gradle.configuration-cache=true`，**跳过 Configuration 阶段**（见第五节） |
| JVM 参数 | `org.gradle.jvmargs=-Xmx4g -XX:+HeapDumpOnOutOfMemoryError` |
| 按需配置 | `org.gradle.configureondemand=true`，只配置需要的 module |
| 精简变体 | `variantFilter` 过滤、开发期只留一个 flavor dimension |
| 避免配置期耗时 | 禁止在 `Configuration` 阶段做 I/O、网络请求、读 git |
| 分析工具 | `--profile`（HTML 报告）、`--scan`（Build Scan）、`--dry-run`（只看 Task 顺序） |

## 四、精华提炼

1. **Gradle 的 DSL 不是语法，是「方法 + Closure」**，理解了这点，所有 `build.gradle` 的写法都能推导出来。
2. **生命周期三阶段**：Initialization（`settings.gradle`） → Configuration（执行全部 `build.gradle`、建 DAG） → Execution（按 DAG 跑 Task）。
3. **`task foo { }` 在配置期执行，`task foo << { }`（`doLast`）在执行期执行**，这是最常见的坑。
4. **`doFirst` 从头插、`doLast` 从尾加**，Task 的 action 是一个有序列表。
5. **`dependsOn` 引入依赖，`mustRunAfter` 只定顺序**，后者不会把对方拉进执行图。
6. **增量构建靠 `inputs`/`outputs` 快照**，自定义 Task 不写注解就等于放弃增量。
7. **变体是 `buildTypes × productFlavors` 的笛卡尔积**，每个变体一套独立 Task。
8. **`implementation` 不传递、`api` 传递**；能用 `implementation` 就不用 `api`，能显著减少重编译范围。
9. **依赖冲突用 `force` / `exclude` / `resolutionStrategy` 三板斧**，`dependencyInsight` 定位来源。
10. **Plugin 的本质是 `Plugin<Project>.apply()`**：注册 Extension、注册 Task、在 `afterEvaluate` 里按配置派生 Task。
11. **`android { }` 是一个 Extension，里面的 `buildTypes`/`productFlavors` 是 `NamedDomainObjectContainer`**，所以既能 `release { }` 也能 `release { }` 之后再 `release.xxx` 访问。
12. **提速的优先级**：先升 Gradle/AGP/JDK 版本 → 再开并行与缓存 → 最后做变体与插件瘦身。

## 五、知识点扩展（明确区分原书与扩展）

### 5.1 原书内容边界

**原书覆盖**：Groovy 语法（类型、闭包、集合、I/O、XML）、Gradle 三对象（`Gradle`/`Settings`/`Project`）、生命周期、Script Block 原理、Task 与 Action、`posdevice` 多项目实战、AGP 1.2.3 的 `android { }` 配置。

**原书未覆盖**（以下全部为**我的扩展**）：Transform API 与 `AsmClassVisitorFactory`（Transform 在 2017 年才出现）、Configuration Cache（Gradle 6.6+）、Kotlin DSL、Version Catalog、AGP 7/8 的重大变更、Baseline Profile、构建分析工具链。

### 5.2 扩展：Transform API 的废弃与迁移（最重要的一条）

**时间线**：

| 版本 | 事件 |
| --- | --- |
| AGP 1.5 ~ 7.x | `com.android.build.api.transform.Transform` 是字节码插桩的唯一官方入口 |
| **AGP 7.2** | `Component.transformClassesWith()` 被标记 **deprecated** |
| **AGP 8.0** | **Transform API 被彻底移除**，包 `com.android.build.api.transform` 删除，老插件直接编译失败 |

**为什么废弃**：Transform 强制每个 transform 都要把**全部 class 文件读出来再整体写回磁盘**，N 个 Transform 就是 N 次全量 IO，且无法增量、无法并行，是 AGP 构建慢的主要元凶之一。

**官方替代方案**：`androidComponents` + **Instrumentation API**（`AsmClassVisitorFactory`）+ **Artifacts API**。新方案按 class 粒度流式处理、天然支持增量与并行。

```kotlin
androidComponents {
    onVariants(selector().all()) { variant ->
        variant.instrumentation.transformClassesWith(
            MyAsmFactory::class.java,
            InstrumentationScope.ALL        // ALL / PROJECT
        ) { params ->
            params.config.set("someValue")  // 参数变化会触发增量重跑
        }
        variant.instrumentation.setAsmFramesMode(
            FramesMode.COPY_FRAMES          // 或 COMPUTE_FRAMES_FOR_INSTRUMENTED_METHODS
        )
    }
}
```

配合 Artifacts API 读写产物：

```kotlin
variant.artifacts.use(MyTask::class.java)
    .wiredWith(MyTask::inputDirs, MyTask::outputDir)
    .toTransform(MultipleArtifact.ALL_CLASSES_DIRS)
```

### 5.3 扩展：Kotlin DSL 取代 Groovy

`build.gradle.kts` 已成为新项目默认。差异要点：

- 类型安全，IDE 可补全、可跳转，重构友好。
- 语法：`implementation("group:artifact:1.0")`（必须带括号）、`val x: String by project`（属性委托）、`tasks.named<JavaCompile>("compileDebugJavaWithJavac")`。
- 劣势：**首次编译的脚本编译开销更大**，因此更依赖 Configuration Cache。
- 迁移策略：先从 `settings.gradle` 与新建 module 开始，逐个文件改名为 `.kts`。

### 5.4 扩展：Version Catalog

Gradle 7.0 引入，7.4 稳定，AGP 8 项目模板默认生成 `gradle/libs.versions.toml`：

```toml
[versions]
agp = "8.5.0"
kotlin = "1.9.24"
[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version = "1.13.1" }
[plugins]
androidApplication = { id = "com.android.application", version.ref = "agp" }
```

使用：`implementation(libs.androidx.core.ktx)`；`plugins { alias(libs.plugins.androidApplication) }`。**价值是把版本号集中到一处，多模块不再各自为政。**

### 5.5 扩展：Configuration Cache

**它解决什么**：传统 Gradle 每次构建都要**重跑一遍 Configuration 阶段**（执行所有 `build.gradle`、创建所有 Task），大型项目这一步可能就要几十秒，且**与你要执行的 Task 无关**。

**机制**：Configuration 阶段结束后，把 **Task 图序列化**到 `.gradle/configuration-cache`，下次构建若**输入未变**（脚本、Gradle 属性、环境变量、系统属性）就**直接反序列化跳过配置阶段**。

**开启与注意**：

```properties
org.gradle.configuration-cache=true
```

- 严格要求：**Task 在执行期不能触碰 `project` 对象**（`project` 不可序列化），必须改用注入的 `ProjectLayout`、`ExecOperations`、`FileSystemOperations` 等；这也是大量老插件不兼容的原因。
- 报告在 `build/reports/configuration-cache`，可查 incompatible 任务。
- 可用 `--configuration-cache-problems=fail` 在 CI 上强制卡住违规。

### 5.6 扩展：AGP 8.x 的强制性变化

| 变化 | 影响 |
| --- | --- |
| **必须声明 `namespace`** | 取代 Manifest 里的 `package` 属性决定 R 类包名 |
| **默认关闭** `buildConfig`、`aidl`、`renderscript` | 需要就显式 `buildFeatures { buildConfig = true }` |
| **默认开启** `nonTransitiveRClass` | 各 module 的 R 类只含自身资源，引用需写全包名 |
| **R8 full mode 默认开启** | 混淆更激进，需充分回归测试 |
| `compileSdk` 必须显式指定 | 不再有默认值 |
| Transform API 移除 | 见 5.2 |

**AGP 10 方向**：删除 legacy 的 `applicationVariants.all` / `libraryVariants` 等 Variant API，全面转向 `androidComponents` + `variant.artifacts`。

### 5.7 扩展：Baseline Profile 与构建分析

- **Baseline Profile**：把「启动/关键路径上需要预编译的方法列表」打包进 APK（`assets/dexopt/baseline.prof`），安装时由 ART 做提前编译，首帧耗时可降 20%~40%。AGP 8+ 用 `baselineProfile { }` 与 `BaselineProfileGenerator`（需 Gradle Managed Device 或真机跑一遍生成）。
- **分析工具链**：`--profile`（本地 HTML）、`--scan`（Build Scan，含时间线与网络请求）、`gradle-profiler`（压测不同场景）、`-Dorg.gradle.internal.tasks.stats`、Android Studio 的 **Build Analyzer**（逐个 Task 耗时 + 插件耗时归因）。

## 六、关键代码/配置速查

### 6.1 自定义 Plugin + Task（现代 Kotlin，支持增量）

```kotlin
abstract class MyExtension @Inject constructor(objects: ObjectFactory) {
    val inputDir: DirectoryProperty = objects.directoryProperty()
}
abstract class MyTask : DefaultTask() {
    @get:Input abstract val config: Property<String>
    @get:InputFiles @get:PathSensitive(PathSensitivity.RELATIVE)
    abstract val inputDirs: ListProperty<Directory>
    @get:OutputDirectory abstract val outputDir: DirectoryProperty
    @TaskAction fun run() { /* 真正干活 */ }
}
class MyPlugin : Plugin<Project> {
    override fun apply(project: Project) {
        val ext = project.extensions.create("myConfig", MyExtension::class.java)
        project.tasks.register("myTask", MyTask::class.java) {
            it.inputDirs.add(ext.inputDir)                 // 晚绑定：配置期改值仍生效
            it.outputDir.set(project.layout.buildDirectory.dir("myout"))
        }
    }
}
```

**要点**：输入用 `Property` / `ListProperty`（晚绑定），输出用 `DirectoryProperty`，全部标注解 → 增量构建与 Configuration Cache 才生效。

### 6.2 AsmClassVisitorFactory 插桩（Transform 的现代替代）

```kotlin
abstract class MyAsmFactory : AsmClassVisitorFactory<MyAsmFactory.Params> {
    interface Params : InstrumentationParameters {
        val config: Property<String>
    }
    override fun createClassVisitor(
        classContext: ClassContext, nextClassVisitor: ClassVisitor
    ): ClassVisitor = MyClassVisitor(nextClassVisitor, parameters.get().config)
    override fun isInstrumentable(classData: ClassData): Boolean =
        !classData.className.startsWith("androidx.")   // 排除三方库，省时间
}
```

### 6.3 变体与签名配置（现代 AGP）

```kotlin
android {
    namespace = "com.example.app"
    compileSdk = 34
    defaultConfig {
        applicationId = "com.example.app"
        minSdk = 24
        targetSdk = 34
        versionCode = 1; versionName = "1.0"
    }
    signingConfigs {
        create("release") {
            storeFile = file("keystore.jks")
            storePassword = System.getenv("KS_PWD")   // 不要硬编码进仓库
            keyAlias = "mykey"
            keyPassword = System.getenv("KEY_PWD")
            enableV2Signing = true
            enableV3Signing = true
        }
    }
    flavorDimensions += listOf("channel")
    productFlavors {
        create("google") { dimension = "channel"; manifestPlaceholders["CHANNEL"] = "google" }
        create("huawei") { dimension = "channel"; manifestPlaceholders["CHANNEL"] = "huawei" }
    }
    buildTypes {
        getByName("release") {
            isMinifyEnabled = true
            signingConfig = signingConfigs.getByName("release")
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
    }
    variantFilter {                                  // 过滤不需要的变体，加速构建
        if (buildType.name == "debug" && flavors.any { it.name == "huawei" }) ignore = true
    }
}
```

### 6.4 依赖冲突治理

```kotlin
configurations.all {
    resolutionStrategy {
        failOnVersionConflict()
        force("org.jetbrains.kotlin:kotlin-stdlib:1.9.24")
        eachDependency {
            if (requested.group == "com.google.guava") useVersion("33.2.1-jre")
        }
    }
}
dependencies {
    implementation(libs.okhttp) {
        exclude(group = "org.jetbrains.kotlin")
    }
}
```

### 6.5 gradle.properties 提速模板

```properties
org.gradle.jvmargs=-Xmx4g -XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
org.gradle.configureondemand=true
android.useAndroidX=true
android.nonTransitiveRClass=true
kotlin.incremental=true
```

### 6.6 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `./gradlew :app:assembleRelease` | 打 release 包 |
| `./gradlew :app:tasks --all` | 列出全部可用 Task |
| `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` | 打印依赖树 |
| `./gradlew :app:dependencyInsight --dependency okhttp` | 定位某个依赖被谁引入 |
| `./gradlew assembleDebug --profile` | 生成构建耗时报告 |
| `./gradlew assembleDebug --dry-run` | 只打印将要执行的 Task |
| `./gradlew --scan` | 生成在线 Build Scan |
| `./gradlew build --configuration-cache-problems=fail` | CI 强制校验配置缓存兼容 |

## 七、面试宝典

Q: Gradle 的 Configuration 阶段和 Execution 阶段分别做什么？
A: **Configuration 阶段**执行 `settings.gradle` 和所有 `build.gradle` 脚本本身：创建 `Project` 对象、`apply plugin`、注册 Extension 与 Task、求值 `android { }` / `dependencies { }` 等块、根据 `dependsOn`/`mustRunAfter` 建立 **Task 有向无环图（DAG）**。此阶段结束时 Task 图冻结（`afterEvaluate`、`gradle.taskGraph.whenReady` 是最后两个钩子）。**Execution 阶段**只按拓扑序执行被选中 Task 的 action 列表（`doFirst` 队列 → `@TaskAction` 主体 → `doLast` 队列）。关键陷阱：`task foo { println 1 }` 里的代码在**配置期**就执行，`doLast { }` 里的才在执行期执行，把耗时操作写在配置期会拖慢每次构建。

Q: Configuration Cache 解决了什么问题？有什么限制？
A: 传统构建中，**无论你要跑哪个 Task，Configuration 阶段每次都要完整重跑一遍**（解析所有脚本、创建所有 Task），大型项目这一步可达数十秒。Configuration Cache 在配置结束后把 Task 图**序列化**到磁盘，下次构建若输入（脚本内容、Gradle 属性、环境变量、系统属性）未变，就**直接反序列化，跳过配置阶段**。限制是：**Task 执行期不能再访问 `project` 对象**（不可序列化），必须改用注入的 `ProjectLayout`、`ExecOperations`、`FileSystemOperations` 等服务；在配置期读取环境变量/系统属性也是不兼容点。这是大量老插件（尤其依赖 `project` 的）需要改造才能适配的原因。

Q: `doFirst` 和 `doLast` 有什么区别？`dependsOn` 和 `mustRunAfter` 呢？
A: 每个 Task 持有一个 **action 列表**，`doFirst` 往**头部**插、`doLast` 往**尾部**加，因此 `doFirst` 先于主体、`doLast` 后于主体执行；旧语法 `task foo << { }` 的 `<<` 就是 `doLast`。`dependsOn` 声明**依赖**：不仅决定顺序，还会把被依赖的 Task **拉进执行图**（执行 A 必然先执行 B）。`mustRunAfter` **只约束顺序**，不引入依赖——若 B 不在本次执行图中，不会因为它而被调度；`shouldRunAfter` 更弱，冲突时可被忽略。`finalizedBy` 表示「我跑完必定跑它」，常用于清理与报告。

Q: 增量构建是怎么实现的？自定义 Task 要注意什么？
A: Gradle 为每个 Task 维护**上一次执行后的输入输出快照**（`.gradle` 下的 execution history）。执行前重新计算 `inputs`（源文件内容哈希、参数值）与 `outputs`（产物文件哈希）并与快照比对：都没变则跳过并标记 `UP-TO-DATE`；只有输入变则重跑；输出被外部删除也会重跑。自定义 Task 必须：用 `@Input` / `@InputFile(s)` / `@OutputFile` / `@OutputDirectory` / `@Nested` / `@Internal` **精确标注每个属性**，用 `Property<T>`/`ListProperty<T>`/`DirectoryProperty` 做**晚绑定**（配置期改值仍生效），并用 `@TaskAction` 标注干活的方法。漏标注解的后果是要么永远重跑、要么错误跳过。

Q: Transform API 为什么被废弃？迁移方案是什么？
A: 废弃原因：**性能**。Transform 的模型是「把全部 class 文件读出来，处理完再整体写回磁盘」，N 个 Transform 就是 N 次全量 I/O，无法按类增量、无法并行，是 AGP 构建慢的主因之一。时间线：**AGP 7.2 标记 deprecated，AGP 8.0 彻底移除**（`com.android.build.api.transform` 包被删）。迁移方案是 **`androidComponents` + Instrumentation API**：`variant.instrumentation.transformClassesWith(AsmClassVisitorFactory::class.java, InstrumentationScope.ALL) { params -> ... }`，用 ASM 的 `ClassVisitor` 按类流式处理，天然支持增量与并行；需要读写其它产物时配合 **Artifacts API**（`variant.artifacts.use(...).toTransform(MultipleArtifact.ALL_CLASSES_DIRS)`）。

Q: `implementation` 和 `api` 有什么区别？对构建速度有什么影响？
A: `api` 会把依赖**传递**给消费者（等同已废弃的 `compile`），下游模块能直接引用这些类；一旦它的版本变化，所有下游都要重编译。`implementation` 只对本模块可见，**编译期不暴露给下游**，下游即便间接用到也无法直接引用。因此对构建速度的影响是：用 `implementation` 能显著**缩小重编译范围**，改一个底层库不会引发全项目重编。原则是：**能用 `implementation` 就绝不用 `api`**；库模块的公共 API 中出现的类型才必须用 `api`。

Q: 依赖冲突怎么排查和解决？
A: 排查先看树：`./gradlew :app:dependencies --configuration releaseRuntimeClasspath` 打印完整依赖树；`dependencyInsight --dependency guava` 精确定位「这个版本是被谁、通过哪条路径引入的」，Gradle 默认取**最高版本**。解决三板斧：一是 `force("group:artifact:version")` 强制统一；二是 `exclude(group=..., module=...)` 剔除某条传递路径；三是 `resolutionStrategy.eachDependency { }` 按规则批量改写，配合 `failOnVersionConflict()` 让冲突在 CI 上暴露而不是被静默解决。

Q: 构建变体（Variant）是怎么生成的？
A: **变体 = `buildTypes × productFlavors` 的笛卡尔积**。每个 flavor 必须声明 `dimension`（如 `channel`、`env`），不同 dimension 之间做叉乘，再与 buildType 叉乘。例如 2 个 dimension（channel 3 个、env 2 个）× 2 个 buildType = 12 个变体，每个变体拥有独立的一组 Task（`assembleGoogleProdRelease`）和独立的 `BuildConfig` 字段、资源合并优先级（flavor > buildType > main）。变体过多会显著拖慢构建，用 `variantFilter { ignore = true }` 裁掉开发期不需要的组合。

Q: `build.gradle` 里那些大括号到底是什么？
A: 它们**不是语法结构，而是「方法调用 + 一个 Closure 参数」**。`dependencies { }` 调用的是 `Project.dependencies(Closure)`，`android { }` 调用的是 AGP 注册的 `android` Extension 对应的方法，闭包的 **delegate/owner 被设置成目标对象**，所以块内可以直接写 `implementation(...)`、`compileSdk(...)`。理解这一点后，`subprojects { }`、`allprojects { }`、`buildscript { }`、`configurations { }` 全部可以推导；也可以自己写 `ext { xxx = this.&method }` 把函数导出给别的脚本复用（老项目的 `utils.gradle` 就是这个原理）。

Q: 自定义 Gradle Plugin 的标准写法是什么？
A: 实现 `Plugin<Project>`，在 `apply(project)` 里做三件事：**注册 Extension**（`project.extensions.create("myConfig", MyExtension::class.java)`，对应脚本里的 `myConfig { }`）、**注册 Task**（`project.tasks.register("myTask", MyTask::class.java) { ... }`，用 `register` 而非 `create` 以惰性化）、**在 `afterEvaluate` 里根据 Extension 的最终值派生 Task**（因为用户在脚本里配置 Extension 的时机晚于 `apply`）。Task 类继承 `DefaultTask`，属性用 `Property` 并加 `@Input`/`@Output` 注解，方法加 `@TaskAction`。发布时通过 `java-gradle-plugin` 的 `gradlePlugin { plugins { create("x") { id = "com.example.myplugin"; implementationClass = ... } } }` 生成插件标记。

Q: `settings.gradle` 是干什么的？它和根 `build.gradle` 谁先执行？
A: `settings.gradle` 在 **Initialization 阶段**执行，是整个构建的入口：它创建 `Settings` 对象，通过 `include ':app', ':lib'` 决定**哪些模块参与本次构建**，并为每个模块创建 `Project` 对象；还负责 `pluginManagement { repositories { } }`、`dependencyResolutionManagement { repositoriesMode.set(FAIL_ON_PROJECT_REPOS) }`（AGP 7+ 推荐集中管理仓库）以及 `gradle.ext` 全局属性。执行顺序是 **settings.gradle → 根 build.gradle → 各子模块 build.gradle**，全部属于 Configuration 阶段。

Q: 有哪些实测有效的 Gradle 提速手段？优先级如何？
A: 优先级从高到低：**第一，升级 Gradle Wrapper、AGP 与 JDK**（官方每个大版本都有可观的性能改进，往往比任何调参都有效）；**第二，开启并行与缓存**——`org.gradle.parallel=true`（独立 module 并行）、`org.gradle.caching=true`（跨分支/跨机器复用 Task 输出）、`org.gradle.configuration-cache=true`（跳过配置阶段）、`org.gradle.configureondemand=true`；**第三，调大 JVM 内存** `org.gradle.jvmargs=-Xmx4g`；**第四，裁剪变体**（`variantFilter`）并删掉不必要的插件与 Transform；**第五，杜绝配置期耗时操作**（不要在配置阶段做 I/O、网络、执行 git 命令）。定位瓶颈用 `--profile`、Build Scan 或 Android Studio 的 Build Analyzer 按 Task 与插件归因，不要凭感觉调参。

Q: `buildTypes` 和 `productFlavors` 分别用来干什么？
A: `buildTypes` 描述**构建形态**（`debug` / `release`），控制的是 `minifyEnabled`（是否开 R8）、`signingConfig`、`debuggable`、`shrinkResources`、`proguardFiles` 等，通常只有两三种。`productFlavors` 描述**产品形态**（渠道、环境、付费/免费版），控制 `applicationId`（或 suffix）、`versionNameSuffix`、`manifestPlaceholders`、`buildConfigField`、`resValue`，可以有很多个并按 dimension 分组。两者组合出变体，AGP 的资源与 Manifest 合并优先级为 **flavor > buildType > main**（高优先级覆盖低优先级）。

Q: Kotlin DSL 相比 Groovy 有什么优劣？为什么首次构建更慢？
A: 优势是**类型安全**：IDE 能补全、能跳转到 AGP/Gradle 的 API、重构安全，且能在编译期发现拼写错误；劣势是脚本本身需要先被**编译成 class**，因此首次构建（以及脚本改动后）要付出额外的 Kotlin 编译开销，在小型项目上感知明显。缓解办法是开启 Configuration Cache 与 daemon 复用。语法差异主要是：`implementation("g:a:1.0")` 必须带括号、`val x: String by project` 用属性委托、访问 Task 需 `tasks.named<JavaCompile>("...")`。迁移可渐进：先改 `settings.gradle.kts`，再逐个 module 改。

## 八、篇幅评估与去留建议

**原文篇幅**：PDF 60 页，提取文本 1605 行 / 约 83 KB（约 4.9 万字符体量）。

**内容密度评估**：**中**。Groovy 语言部分（约占 40%）与「Gradle 对象模型 + 生命周期 + Task」部分（约占 30%）是**跨版本有效的硬知识**，至今仍是理解 Gradle 的骨架；但 AGP 1.2.3 的脚本示例（`jcenter()`、`compile`、`buildToolsVersion`、`proguard-project.txt`、老的 `sourceSets` 写法）已**全面过时**，且原书完全没有 Transform、Configuration Cache、Kotlin DSL、Version Catalog 这些当下必考内容——这些已由本 md 第五、六节补齐。

**建议**：**建议保留原 PDF**。理由是 Groovy 与 Gradle 对象模型的讲解体系完整、推导过程清晰，是理解「DSL 为什么长这样」的最佳中文材料；但**日常复习与面试只看本 md 即可**，尤其第五节的 AGP 7/8 变更与 Transform 迁移是原书完全没有的。

---

## 面试追问补充：Gradle

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：Gradle 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：配置/执行/完成、Variant、缓存与自定义插件。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

