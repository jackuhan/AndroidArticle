# Android高级开发必备：Gradle自定义插件系统学习手册（上）

> 原文链接：https://mp.weixin.qq.com/s/rfoJ7PfdO8mQD3hAANqhsA
> 公众号：图解Android开发
> 发布时间：2025-12-26

---

在Android项目开发中，Gradle作为构建系统的核心，承载着编译、打包、依赖管理等关键流程，随着项目规模扩大与业务需求复杂化，重复的构建脚本、个性化的构建优化、统一的团队构建规范等需求日益凸显，而Gradle自定义插件正是解决这些问题的核心方案，它能将零散的构建逻辑封装复用，实现构建流程的自动化与定制化，是Android高级开发者必备的核心技能之一。

然而，Gradle自定义插件涉及的概念繁杂（如脚本插件与二进制插件、Task与Extension、AGP集成等），入门门槛较高，新手常陷入“概念混淆、步骤混乱、问题难排查”的困境，为帮助开发者系统梳理知识体系，本文采用“由浅入深、问答驱动”的形式，从基础认知、入门准备、实战实现，到核心进阶、发布分发、性能优化与问题排查，覆盖Gradle自定义插件开发的全流程关键问题，无论是刚接触插件开发的新手，还是需要解决进阶问题的资深开发者，都能通过这套问答体系快速定位需求、理清思路，实现从“懂概念”到“能实战”的能力跨越。

## 知识点汇总：

![图片](assets/31-android-gaojikaifabibei-gradle-zidingyichajian/01-100001351.png)

## 一、 基础认知类（核心概念&价值）

### 1.1、什么是Gradle自定义插件？它的核心作用是什么？

一、Gradle自定义插件的定义

Gradle本身是一款基于插件化架构的构建工具，其核心功能（编译、打包、依赖管理等）本质上也是通过内置插件实现的，而Gradle自定义插件，是指开发者不依赖Gradle官方或第三方现成插件，根据自身项目需求，基于Gradle核心API（Groovy/Kotlin DSL）封装的、可复用的构建逻辑组件，它的本质是实现了Gradle核心Plugin接口（org.gradle.api.Plugin）的代码集合，最终可嵌入到Gradle构建生命周期中，参与或干预项目的构建流程。

二、核心作用

封装复用构建逻辑：将项目中重复的构建代码（如打包配置、资源处理、依赖管理等）封装为插件，可在单个项目的多模块间或多个项目间复用，避免重复编码。

统一项目构建规范：通过插件强制统一团队内所有项目的构建配置（如编译版本、签名规则、代码检查标准等），避免人工配置不一致导致的构建问题。

定制化构建流程：扩展Gradle原生功能，实现个性化构建需求（如多渠道打包、编译期埋点、构建产物优化等），满足业务特殊场景。

解耦构建逻辑与业务代码：将构建相关的逻辑（非业务功能）抽离到插件中，使项目结构更清晰，便于业务开发与构建优化的分工协作。

### 1.2、Android项目中，使用Gradle自定义插件相比直接编写build.gradle脚本代码，有哪些优势？

直接在build.gradle（或build.gradle.kts）中编写脚本是Android开发的基础操作，但在中大型项目或团队协作场景下，自定义插件具有显著优势，核心对比优势如下：

![图片](assets/31-android-gaojikaifabibei-gradle-zidingyichajian/02-100001355.png)

除此之外，自定义插件还支持模块化拆分、单元测试、断点调试等高级能力，这些都是直接编写脚本难以实现的。

### 1.3、Gradle插件主要分为哪几类？（脚本插件&二进制插件）它们的区别是什么？

Gradle插件按存在形式、开发方式和使用场景，核心分为两类：脚本插件（Script Plugin）和二进制插件（Binary Plugin），二者的核心区别如下。

一、脚本插件（Script Plugin）

定义：本质是一个纯Gradle脚本文件（后缀为.gradle（Groovy）或.gradle.kts（Kotlin）），内部封装了一系列构建逻辑（如任务定义、依赖配置等），本质是“脚本片段的集合”。

开发方式：直接编写脚本代码，无需实现Plugin接口，无严格的类结构要求，入门门槛极低。

典型使用场景：单个项目内的简单逻辑复用（如多模块统一依赖配置、简单的本地任务封装）。

二、二进制插件（Binary Plugin）

定义：本质是编译后的字节码文件（.class）或JAR包，必须实现Gradle核心org.gradle.api.Plugin接口，是“面向对象的结构化组件”。

开发方式：基于Groovy或Kotlin进行面向对象开发，有严格的代码结构规范，支持模块化、依赖管理等高级特性。

细分场景：

项目内共享：通过buildSrc目录实现（无需发布，Gradle自动识别）。

跨项目共享：独立项目开发，编译后发布到仓库，供其他项目引用。

三、脚本插件与二进制插件核心区别

![图片](assets/31-android-gaojikaifabibei-gradle-zidingyichajian/03-100001353.png)

### 1.4、Android生态中，有哪些常见的Gradle自定义插件应用场景？

在Android开发生态中，Gradle自定义插件几乎覆盖了“构建前-构建中-构建后”的全流程，常见核心应用场景如下：

一、多渠道打包场景

这是Android开发最经典的插件应用场景，针对应用市场（华为、小米、应用宝）、统计平台（友盟、TalkingData）的多渠道需求。

1、自动修改AndroidManifest.xml中的渠道标识（<meta-data>标签）。

2、批量生成不同渠道的APK/AAB包，无需手动修改配置。

3、渠道信息与版本号、打包时间等关联，便于后续统计和问题排查。

4、典型案例：友盟多渠道打包插件的自定义改造。

二、构建产物优化场景

为了减小APK/AAB体积、提升应用启动速度，插件可嵌入到打包流程中。

1、自动剔除无用代码（R8/ProGuard规则统一配置、无用类/方法过滤）。

2、资源优化（压缩图片资源、剔除无用资源文件、统一资源命名规范）。

3、优化打包流程（跳过无用构建步骤、复用编译缓存、并行构建优化）。

4、典型场景：电商App剔除第三方SDK无用代码、图片资源自动压缩。

三、编译期埋点/日志收集场景

针对全量页面埋点、接口调用日志收集等需求，插件可在编译期实现如下。

1、基于ASM字节码插桩技术，自动在指定方法（如onCreate、接口请求方法）中插入埋点代码。

2、统一埋点规范，避免开发人员手动编写重复埋点代码，减少人为遗漏。

3、支持埋点开关配置（debug环境关闭埋点，release环境开启），不影响开发调试。

4、典型案例：美团、字节跳动内部的统一埋点插件。

四、构建信息注入场景

为了便于线上问题排查、版本追溯，插件可在构建时将关键信息注入到应用中。

1、注入git提交哈希、分支名称（便于定位线上问题对应的代码版本）。

2、注入打包时间、打包机器用户名、构建版本号（便于区分测试包/正式包）。

3、注入应用编译配置（编译SDK版本、AGP版本、混淆开关状态）。

4、应用内可通过BuildConfig或自定义文件读取这些信息，提升问题排查效率。

五、统一构建规范场景

在中大型团队/多项目场景下，插件可强制统一构建配置，避免人工配置不一致。

1、统一Android编译配置（compileSdk、minSdk、targetSdk版本）。

2、统一签名配置（隐藏敏感签名文件路径，避免签名信息泄露，多项目复用同一签名规则）。

3、统一依赖管理（强制使用指定版本的第三方库，避免依赖冲突）。

4、统一代码质量检查（集成Lint、Checkstyle、Ktlint，不符合规范则构建失败，保证代码质量）。

六、签名与打包流程定制场景

针对特殊的发布需求，插件可定制签名和打包流程。

1、分环境签名（debug环境使用测试签名，release环境使用正式签名，自动切换）。

2、打包后自动上传（将APK/AAB自动上传到测试平台（如蒲公英、TestFlight）或内部仓库）。

3、自定义打包产物命名（如App\_${versionName}\_${channel}\_${buildTime}.apk，便于识别）。

### 1.5、Gradle自定义插件与Android Gradle Plugin（AGP）是什么关系？

要理清二者的关系，首先要明确AGP的本质：Android Gradle Plugin（AGP）是Google官方基于Gradle核心API开发的二进制插件，专门用于适配Android项目的构建流程（编译Kotlin/Java代码、打包资源、生成APK/AAB、签名等），是Android项目构建的基础，在此基础上，Gradle自定义插件与AGP是“基础依赖-上层扩展”“标准流程-个性化定制”的核心关系，具体可拆解为四个层面。

一、层级关系：Gradle核心 → AGP → 自定义插件

这是一个自上而下的依赖层级：

Gradle核心：提供插件化架构、核心API（Project、Task、Extension等），是所有插件的基础运行环境。

AGP：基于Gradle核心API开发，封装了Android项目特有的构建逻辑（如资源编译、Dex打包、变体管理等），是Android项目构建的“标准插件”。

自定义插件：基于Gradle核心API + AGP提供的扩展API开发，是对AGP功能的补充和定制，满足个性化业务需求。

简单来说：AGP是Google为Android开发者提供的“通用构建工具”，而自定义插件是开发者基于这个“通用工具”打造的“专属功能插件”。

二、依赖关系：自定义插件通常需要依赖AGP实现Android相关功能

如果自定义插件的功能与Android项目强相关（如多渠道打包、字节码插桩、获取构建变体信息），则必须在插件中引入AGP的依赖，通过AGP暴露的API获取Android项目的构建上下文。

例如：通过AGP的ApplicationExtension获取Android项目的compileSdk、minSdk配置。

例如：通过AGP的ApplicationVariants获取项目的构建变体（如debug、release、flavor组合）。

例如：通过AGP的Task（如assemble、compileDebugJavaWithJavac）设置自定义Task的执行时机。

若自定义插件是通用型插件（与Android无关，如文件拷贝、命令行执行），则无需依赖AGP，仅依赖Gradle核心API即可。

三、功能关系：自定义插件是对AGP功能的补充与扩展

AGP提供了Android项目构建的“标准流程”，但无法覆盖所有个性化业务需求，而自定义插件的核心价值就是“补全”这些需求。

1、AGP提供了基础的打包功能，但不支持多渠道批量打包 → 自定义多渠道打包插件补充该功能。

2、AGP提供了代码编译功能，但不支持编译期自动埋点 → 自定义字节码插桩插件扩展该功能。

3、AGP提供了依赖管理功能，但不支持团队统一依赖版本 → 自定义依赖管理插件强化该功能。

四、生命周期关系：自定义插件的Task嵌入到AGP定义的Android构建生命周期中

AGP为Android项目定义了清晰的构建生命周期（如：初始化 → 配置 → 编译 → 打包 → 签名 → 输出产物），并提供了对应的核心Task（如compileJava、processResources、assemble、bundle），自定义插件要实现功能，必须将自身的Task嵌入到AGP的构建生命周期中，通过“依赖关系”控制执行时机：例如：自定义资源压缩Task，需要依赖AGP的processDebugResources Task（资源处理后），并在assembleDebug Task（打包前）执行，例如：自定义APK上传Task，需要在AGP的assembleRelease Task（打包完成后）执行，这种生命周期的联动，确保了自定义插件与AGP构建流程的兼容性，避免出现逻辑冲突。

## 二、 入门准备类（前置知识&环境）

### 2.1、开发Gradle自定义插件，需要掌握哪些前置知识？

开发Gradle自定义插件并非零基础即可上手，需要掌握语言基础、Gradle核心基础、Android构建基础三大核心模块，同时可选掌握进阶知识应对复杂场景，具体如下。

一、核心前置知识（必掌握）

构建脚本语言：Groovy DSL或Kotlin DSL

Gradle构建脚本基于Groovy或Kotlin编写，自定义插件（尤其是二进制插件）也基于这两种语言开发，核心掌握点：

Groovy核心特性：动态类型、闭包（Closure）、简化的语法格式（如省略分号、括号）、属性访问器（无需getter/setter），这是理解传统Gradle脚本的基础。

Kotlin DSL核心特性：静态类型、空安全、扩展函数、Lambda表达式，与Android项目主流开发语言一致，是目前推荐的插件开发语言。

关键要求：能独立编写基础的Gradle脚本（如配置依赖、定义简单Task、配置Android编译参数），理解DSL语法与普通Groovy/Kotlin代码的差异。

Gradle核心基础概念

这是插件开发的底层支撑，必须吃透：

Gradle插件化架构：理解“插件是Gradle功能扩展的核心载体”，以及插件的应用流程。

Gradle构建生命周期：明确初始化阶段（Initialization）、配置阶段（Configuration）、执行阶段（Execution）三个核心阶段的职责，知道插件代码、Task代码分别在哪个阶段执行（核心：插件配置逻辑多在配置阶段执行，Task业务逻辑在执行阶段执行）。

核心组件：Project、Task、Extension、Configuration（依赖配置）的基本概念，以及它们之间的关联。

本地仓库/远程仓库：理解Gradle依赖的拉取逻辑，为后续插件依赖配置、发布做铺垫。

Android构建基础（针对Android方向插件）

自定义插件多用于Android项目，必须掌握Android构建的核心逻辑：

AGP基础：理解Android Gradle Plugin的核心作用，以及build.gradle中android闭包的核心配置（compileSdk、minSdk、Build Type、Product Flavor等）。

Android构建流程：清楚“代码编译 → 资源处理 → Dex打包 → 签名 → 生成APK/AAB”的基本流程，以及核心Task（如assemble、compileDebugJavaWithJavac、processDebugResources）的作用。

构建变体（Variant）：理解Build Type（debug/release）、Product Flavor组合生成的构建变体，这是处理多渠道、多环境插件的关键。

面向对象编程（OOP）

二进制插件是结构化的类组件，必须掌握OOP核心特性：类、接口、方法的定义与实现（尤其是实现Gradle核心Plugin接口），继承与多态（如自定义Task继承Gradle内置DefaultTask），模块化拆分（将复杂插件逻辑拆分为多个类/方法，提升可维护性）。

二、进阶前置知识（按需掌握，应对复杂场景）

字节码操作：如ASM框架，用于实现编译期插桩（如埋点、代码修改）类插件。

命令行操作：Java/Groovy/Kotlin调用系统命令行的API，用于插件中执行git、aapt等命令。

Maven/Nexus相关知识：用于插件的发布与分发。

增量构建原理：理解Gradle增量构建的缓存机制，用于优化自定义插件的执行性能。

单元测试框架：如JUnit + Gradle Test Kit，用于编写插件的单元测试。

### 2.2、Android Studio中开发Gradle自定义插件，需要满足哪些环境配置要求？

Android Studio中开发Gradle自定义插件，核心要求是保证Gradle、JDK、AGP、Android Studio四个组件的版本兼容性，同时做好插件项目的基础配置，具体如下。

一、核心组件版本要求及兼容性

![图片](assets/31-android-gaojikaifabibei-gradle-zidingyichajian/04-100001354.png)

二、关键兼容性对应关系（核心避坑点）

AGP与Gradle的版本绑定是核心配置要求，错误的搭配会直接导致插件构建失败，以下是官方推荐的对应关系（部分核心版本）：

```apache
AGP 7.0.x → Gradle 7.0.x
AGP 7.1.x → Gradle 7.2.x
AGP 7.2.x → Gradle 7.3.x
AGP 7.3.x → Gradle 7.4.x
AGP 7.4.x → Gradle 7.5.x
AGP 8.0.x → Gradle 8.0.x
AGP 8.1.x → Gradle 8.0.x+
```

查看完整兼容性：可通过Google AGP官方文档：https://developer.android.com/studio/releases/gradle-plugin查询

三、插件项目基础配置要求

buildSrc方式（项目内插件）：

1、无需额外创建项目，在Android项目根目录下创建buildSrc目录（Gradle自动识别，无需手动配置依赖仓库）。

2、在buildSrc下创建 src/main/groovy（Groovy插件）或src/main/kotlin（Kotlin插件）目录，遵循Java源码目录规范。

3、在buildSrc下创建build.gradle（Groovy）或build.gradle.kts（Kotlin），配置插件依赖（如AGP、Gradle核心API）。

4、确保buildSrc的JDK版本与项目一致（可通过AS → File → Project Structure → SDK Location → Gradle JDK配置）。

独立插件项目（跨项目共享）：

1、新建项目时选择“Gradle”（而非Android App/Library），勾选Groovy或Kotlin作为开发语言。

2、在项目根目录的settings.gradle中配置插件仓库（如mavenCentral()），用于拉取Gradle、AGP依赖。

3、在模块build.gradle中配置java-gradle-plugin插件（核心插件，用于构建Gradle自定义插件）。

4、配置插件ID、GAV坐标，以及AGP、Gradle核心API的依赖版本（需与目标Android项目兼容）。

四、额外配置要求

编码格式：统一设置为UTF-8（AS → File → Settings → Editor → File Encodings，全部配置为UTF-8），避免中文乱码。

依赖仓库：优先使用mavenCentral()或Google()仓库，避免使用已停止维护的JCenter仓库。

缓存配置：若依赖拉取失败，可清理Gradle缓存（AS → File → Invalidate Caches → Clear File System Cache and Local History）。

### 2.3、Gradle的核心API（如Project、Task、Extension）与自定义插件的开发有什么关联？

Project、Task、Extension是Gradle核心API的三大基石，自定义插件的所有功能实现，本质上都是围绕这三个API展开的，三者各司其职、相互联动，构成了插件开发的核心骨架，具体关联如下。

一、Project：插件的“上下文入口”与“全局管家”

Project接口是Gradle项目的抽象表示，也是自定义插件的核心入口，在插件开发中承担着“全局管理者”的角色，核心关联点：

插件初始化的核心参数：自定义二进制插件必须实现Plugin<T>接口（通常T为Project），插件的apply()方法会传入Project实例，这是插件获取项目上下文的唯一入口。

```kotlin
// Kotlin 插件示例：Project是apply方法的入参，通过它操作项目
class MyCustomPlugin : Plugin<Project> {
      override fun apply(project: Project) {
          // 所有插件逻辑都基于这个project实例展开
      }
}
```

获取项目全局信息：通过Project可获取项目名称、项目路径、构建目录（build/）、源码目录、依赖仓库配置等核心信息，为插件逻辑提供基础数据。

创建核心组件：插件中创建Task、Extension、Configuration（依赖配置）等组件，都需要通过Project的API实现（如project.tasks.create()创建Task，project.extensions.create()创建Extension）。

配置项目依赖：插件可通过Project为目标Android项目添加依赖（如强制添加某个第三方库、统一配置依赖版本）。

监听构建生命周期：通过Project可监听Gradle构建的初始化、配置、执行阶段，实现插件逻辑的时机控制。

简言之，Project是自定义插件与Gradle项目之间的“桥梁”，没有Project实例，插件无法实现任何功能。

二、Task：插件的“功能载体”与“执行单元”

Task是Gradle构建的最小执行单元，自定义插件的核心业务逻辑（如文件拷贝、渠道修改、字节码插桩）最终都要封装在Task中，核心关联点：

插件功能的落地载体：插件本身只是一个“配置容器”，不直接执行业务逻辑，而是通过创建一个或多个Task，将具体功能委托给Task实现。

自定义Task实现业务逻辑：插件可通过继承DefaultTask，并使用@TaskAction注解标记执行方法，实现自定义业务逻辑。

控制执行时机与依赖关系：插件可通过Task的dependsOn()、mustRunAfter()等API，设置自定义Task与Gradle内置Task（或其他自定义 Task）的依赖关系，从而嵌入到Android构建流程中。

支持增量构建：Task提供了输入（@Input）、输出（@OutputFile/@OutputDirectory）注解，插件可通过这些注解实现增量构建，提升构建性能。

简言之，Task是自定义插件的“功能执行者”，插件的业务价值最终通过Task的执行来体现。

三、Extension：插件的“配置入口”与“灵活适配载体”

Extension（扩展）是Gradle提供的配置扩展机制，用于让用户在build.gradle中对自定义插件进行参数配置，核心关联点：

暴露插件可配置参数：插件开发者可通过Extension定义可配置的属性（如渠道列表、埋点开关、资源压缩阈值等），让用户无需修改插件源码，即可灵活适配自身项目需求。

统一配置规范：Extension会在build.gradle中生成对应的闭包，提供统一的配置格式，提升用户使用体验。

```javascript
// 插件中创建Extension
project.extensions.create("myPluginConfig", MyPluginExtension::class.java)

// 用户在build.gradle中配置（结构化闭包，体验友好）
myPluginConfig {
      channelList = listOf("huawei", "xiaomi", "oppo")
      enableLog = true
}
```

插件读取配置参数：插件的Task可读取Extension中配置的参数，根据用户配置动态执行业务逻辑（如根据渠道列表批量生成渠道包）。

支持类型安全：基于Kotlin开发的Extension支持静态类型校验，用户配置错误时会在编译期报错，提升配置的准确性。

简言之，Extension是自定义插件的“配置面板”，让插件从“固定逻辑组件”变为“可灵活配置的通用组件”。

四、三者的联动关系

在自定义插件中，Project、Task、Extension三者形成闭环联动。

1、插件通过Project实例创建Extension（暴露配置）和Task（承载功能）。

2、用户在build.gradle中通过Extension配置参数。

3、插件的Task在执行前，通过Project获取Extension的配置参数。

4、Task根据配置参数执行具体业务逻辑，并通过Project获取项目信息、操作项目资源。

5、插件通过Project设置Task的依赖关系，控制Task执行时机。

### 2.4、选择Groovy还是Kotlin作为Gradle自定义插件的开发语言？它们各自的优缺点是什么？

Groovy和Kotlin都是Gradle官方支持的插件开发语言，二者各有优劣，选型需结合团队技术栈、插件复杂度、稳定性要求等因素，具体分析如下。

一、Groovy开发Gradle插件：优缺点及适用场景

优点：

入门门槛极低：Groovy语法简洁灵活，支持动态类型，无需严格的类型声明，可快速编写插件原型，适合新手入门或简单插件开发。

脚本风格适配性强：Groovy是Gradle的传统开发语言，与Gradle脚本语法完全一致，对老版本Gradle的兼容性更好。

代码简洁紧凑：Groovy支持闭包简化、属性访问器省略、方法括号省略等特性，相同功能的代码量远少于Kotlin。

社区资源丰富：早期Gradle插件多由Groovy开发，官方文档、第三方教程、问题解决方案的Groovy示例更丰富，便于查阅参考。

构建速度略快：Groovy代码编译速度略快于Kotlin，对于简单插件，构建效率差异明显。

缺点：

类型不安全：动态类型导致无编译期类型校验，拼写错误、参数类型错误等问题只能在运行时暴露，排查难度大，尤其在复杂插件中易引发隐蔽Bug。

代码提示不完善：Android Studio对Groovy的代码提示、自动补全支持远弱于Kotlin，开发效率较低。

可空安全缺失：无内置可空安全机制，容易出现空指针异常（NullPointerException），增加插件调试成本。

维护成本高：动态类型代码的可读性、可维护性较差，对于中大型插件或团队协作场景，后期迭代和问题排查难度大。

生态逐渐萎缩：Kotlin已成为Android官方推荐语言，Gradle也在逐步强化Kotlin DSL支持，Groovy的生态和更新迭代速度逐渐放缓。

二、Kotlin开发Gradle插件：优缺点及适用场景

优点：

类型安全：静态类型语言提供编译期类型校验，错误提前暴露，大幅降低运行时Bug概率，提升插件稳定性。

可空安全：内置可空类型系统，强制处理空指针问题，从语法层面避免空指针异常，提升代码健壮性。

与Android技术栈统一：绝大多数Android项目已采用Kotlin开发，团队无需额外学习新语言，便于技术复用和团队协作。

IDE支持完善：Android Studio对Kotlin提供完美的代码提示、自动补全、断点调试支持，开发效率远高于Groovy。

可维护性强：静态类型代码的可读性、规范性更好，支持模块化拆分、接口抽象等高级特性，适合中大型插件开发。

生态前景广阔：Gradle官方推荐Kotlin DSL作为未来的主流方向，提供更多新特性支持，长期维护更有保障。

缺点：

入门门槛略高：Kotlin语法相对严谨，需要掌握类型系统、Lambda表达式、扩展函数等特性，新手入门周期长于Groovy。

代码相对繁琐：相比Groovy的简洁风格，Kotlin需严格的类型声明、可空判断等，相同功能的代码量略多。

编译速度略慢：Kotlin代码编译流程更复杂，编译速度略低于Groovy（在大型插件项目中，差异可通过缓存优化抵消）。

部分老文档兼容性差：早期Gradle插件文档多为Groovy示例，需要手动转换为Kotlin语法，初期查阅资料略有不便。

三、选型建议

![图片](assets/31-android-gaojikaifabibei-gradle-zidingyichajian/05-100001352.png)

### 2.5、如何查看Gradle官方API文档，快速定位自定义插件开发所需的接口？

Gradle官方提供了完善的API文档和辅助工具，掌握正确的查阅方法，可快速定位自定义插件开发所需的接口，具体步骤和技巧如下。

一、先明确核心文档地址（避免无效查找）

Gradle核心API文档（通用插件开发）：这是所有Gradle插件开发的基础文档，包含Project、Task、Extension等核心API的详细说明。

1、官方在线地址：https://docs.gradle.org/current/javadoc/

2、注意：需在页面顶部选择对应的Gradle版本（与你的插件项目版本一致，避免API版本不兼容）。

3、核心包路径：org.gradle.api（包含核心API）、org.gradle.api.tasks（Task相关API）、org.gradle.api.plugins（插件相关API）。

二、AGP官方API文档（Android方向插件开发）

若开发Android专属插件，需依赖AGP提供的API，官方文档地址：https://developer.android.com/reference/tools/gradle-api

1、需选择对应的AGP版本（与 Gradle 版本兼容）。

2、核心包路径：com.android.build.gradle（AGP核心API）、com.android.build.gradle.api（Android项目相关API）、com.android.build.gradle.tasks（Android 构建Task相关API）。

三、Gradle官方用户指南（场景化教程）

除了纯API文档，官方用户指南还提供了插件开发的场景化教程，便于理解API的实际用法：在线地址：https://docs.gradle.org/current/userguide/custom\_plugins.html（全英内容，建议安装翻译软件食用）

四、快速定位接口的核心步骤

步骤 一：明确需求场景，缩小查找范围

先梳理自身插件的需求场景，避免盲目查找，例如：需求：创建自定义Task → 直接查找Task接口、DefaultTask类（org.gradle.api.tasks包），需求：暴露插件配置参数 → 直接查找Extension相关API（org.gradle.api.extensions 包），需求：获取Android构建变体 → 直接查找AGP的ApplicationExtension、ApplicationVariant类。

步骤二：掌握文档核心结构，高效浏览

包结构导航：文档左侧提供包结构树形导航，先定位到核心包（如org.gradle.api），再展开查看对应类/接口，避免全局搜索，类/接口核心信息：每个类/接口页面包含关键信息。

功能描述：类/接口的核心作用（快速判断是否符合需求）。

继承关系：父类/父接口的信息（便于理解API来源和扩展能力）。

方法列表：所有公共方法的参数、返回值、功能说明（重点关注常用方法，如Project.tasks.create()）。

注解说明：如@TaskAction、@Input等注解的用法（核心用于自定义Task）。

示例代码：部分核心API提供简单示例，便于快速上手。

步骤三：巧用搜索功能，精准定位

文档内搜索：在API文档页面使用浏览器自带搜索（Ctrl+F/Command+F），输入关键词（如Project、Task、Extension），快速定位相关类/方法。

官方全局搜索：在Gradle官网顶部使用搜索框，输入需求关键词（如custom plugin create task、android variant api），直接检索相关API文档和教程。

IDE内置搜索：在Android Studio中，通过Ctrl+N（Windows）/ Command+O（Mac）输入类名（如 Project、ApplicationVariant），可直接查看类的源码和注释，注释中包含API用法说明，比在线文档更便捷。

五、实用技巧：提升查找效率

关联源码，按需查阅：在Android Studio中，将Gradle/AGP依赖配置为带源码的版本（默认依赖已包含源码），通过Ctrl+点击（Windows）/ Command+点击（Mac）可直接跳转到API源码，源码中的注释比在线文档更详细，还可查看官方的实现示例，理解API的底层逻辑。

记录常用API，建立索引：插件开发中常用的API有限（如Project的tasks.create()、extensions.create()，Task的dependsOn()等），可整理成常用清单，避免重复查找，核心常用API清单：

```css
插件核心：org.gradle.api.Plugin、org.gradle.api.Project
Task核心：org.gradle.api.Task、org.gradle.api.DefaultTask、@TaskAction
扩展核心：org.gradle.api.ExtensionAware、org.gradle.api.NamedDomainObjectContainer
Android核心：com.android.build.gradle.AppExtension、com.android.build.gradle.api.ApplicationVariant
```

结合官方示例项目：Gradle官方提供了插件开发示例项目：https://github.com/gradle/kotlin-dsl-samples（kotlin实现），可直接克隆查看，通过示例代码反推API用法，AGP官方也提供了示例插件，可参考其API调用方式，避免踩坑。

按版本筛选，避免兼容性问题：不同Gradle/AGP版本的API存在差异（部分API会被废弃或新增），查阅文档时务必选择与项目一致的版本，在线文档顶部可切换版本，IDE中可通过Project Structure确认依赖版本，确保API兼容。

## 三、 入门实现类（从简单到复杂的插件编写）

### 3.1、脚本插件入门

### 3.1.1、如何在Android项目中编写并使用本地Gradle脚本插件（.gradle文件）？

脚本插件是Gradle插件入门的最简形式，核心是“编写独立脚本文件+项目中引用该文件”，步骤清晰且无复杂配置，具体实操如下：

一、编写本地Gradle脚本插件（.gradle文件）

确定文件存放位置，有两种常用存放路径，按需选择：

项目根目录：适用于多模块共享的逻辑（如统一依赖配置、全局构建规范），方便所有模块引用。

单个模块目录（如app/目录）：仅适用于当前模块的私有逻辑，不对外共享。

二、创建.gradle脚本文件

新建后缀为.gradle（Groovy DSL）或.gradle.kts（Kotlin DSL）的文件，编写核心构建逻辑，示例（Groovy DSL，项目根目录创建common\_dependencies.gradle，用于统一依赖配置）：

```kotlin
// common_dependencies.gradle统一管理Android项目依赖
ext {
     // 定义依赖版本常量
     androidXVersion = "1.10.0"
     retrofitVersion = "2.9.0"

     // 定义依赖列表
     commonDependencies = [
         // AndroidX 核心依赖
         appcompat: "androidx.appcompat:appcompat:${androidXVersion}",
         constraintLayout: "androidx.constraintlayout:constraintlayout:2.1.4",
         // 网络请求依赖
         retrofit: "com.squareup.retrofit2:retrofit:${retrofitVersion}",
         gsonConverter: "com.squareup.retrofit2:converter-gson:${retrofitVersion}"
     ]
}
```

该脚本的核心功能是统一管理项目依赖版本和依赖列表，避免多模块重复配置。

三、在Android项目中使用该脚本插件

使用核心是通过apply from: "脚本文件路径" 语句引用脚本，分两种场景：

模块中引用（如app模块）：打开app/build.gradle（Groovy DSL），在文件顶部或对应位置添加引用语句，然后使用脚本中定义的变量：

```cs
// 引用项目根目录的common_dependencies.gradle脚本
// 路径说明：../ 表示向上回溯到根目录（app 模块目录 → 项目根目录）
apply from: "../common_dependencies.gradle"
android {
     // 省略其他配置...
}
dependencies {
     // 使用脚本中定义的依赖常量
     implementation commonDependencies.appcompat
     implementation commonDependencies.constraintLayout
     implementation commonDependencies.retrofit
     implementation commonDependencies.gsonConverter
     // 其他本地依赖...
}
```

项目根目录build.gradle中引用（全局生效）：若脚本逻辑是全局配置（如统一仓库地址），可在根目录build.gradle中引用：

```cs
// 引用根目录下的 global_repo.gradle 脚本
apply from: "global_repo.gradle"
buildscript {
   // 脚本中定义的仓库配置可在此生效
   repositories {
   // 省略...
  }
}
```

关键注意事项：

路径必须准确：相对路径的基准是当前build.gradle文件所在目录，避免因路径错误导致脚本引用失败。

同步验证：引用后点击Android Studio的Sync Project with Gradle Files按钮，同步成功即表示脚本生效，若报错需检查路径和脚本语法。

3.1.2、如何在脚本插件中定义简单的任务（Task），并让其参与Android构建流程？

脚本插件中定义Task语法简洁，核心是“定义自定义Task+通过依赖关系关联Android内置Task”，从而让自定义Task嵌入到Android构建流程中，具体实操如下。

步骤一：在脚本插件中定义自定义Task

以Groovy DSL为例，在.gradle脚本中使用task任务名 { ... } 语法定义Task，通过doLast闭包编写任务执行逻辑（doLast表示任务执行阶段的逻辑，避免在配置阶段提前执行），示例（创建printBuildInfo.gradle脚本，定义打印构建信息的Task）：

```java
// printBuildInfo.gradle - 定义自定义 Task，打印项目构建信息
// 定义自定义 Task：printAppBuildInfo
task printAppBuildInfo {
    // 配置阶段：可选，提前定义任务描述
    description = "自定义Task：打印Android项目的构建信息（版本号、构建类型等）"
    group = "CustomBuild" // 归类到自定义任务组，便于在Gradle面板中查找
    // 执行阶段：核心业务逻辑（doLast闭包包裹）
    doLast {
        // 获取项目信息
        def projectName = project.name
        def projectPath = project.projectDir.absolutePath
        // 获取Android项目的编译配置（需在Android模块中引用该脚本）
        def androidExtension = project.android
        def compileSdk = androidExtension.compileSdkVersion
        def minSdk = androidExtension.defaultConfig.minSdkVersion
        def targetSdk = androidExtension.defaultConfig.targetSdkVersion
        def versionName = androidExtension.defaultConfig.versionName
        def versionCode = androidExtension.defaultConfig.versionCode
        // 打印构建信息
        println "==================== 构建信息开始 ===================="
        println "项目名称：${projectName}"
        println "项目路径：${projectPath}"
        println "编译SDK版本：${compileSdk}"
        println "最小支持SDK版本：${minSdk}"
        println "目标SDK版本：${targetSdk}"
        println "应用版本名：${versionName}"
        println "应用版本号：${versionCode}"
        println "==================== 构建信息结束 ===================="
    }
}
```

步骤二：让自定义Task参与Android构建流程

核心是通过依赖关系，将自定义Task与Android内置Task（如assembleDebug、compileDebugJavaWithJavac等）绑定，实现“内置Task执行前/后自动执行自定义Task”，有两种核心绑定方式：

方式一：让Android内置Task 依赖自定义Task（自定义Task先执行，再执行内置Task）

示例（在上述脚本中添加配置，让assembleDebug打包任务依赖printAppBuildInfo任务）：

```javascript
// 绑定自定义Task到Android打包流程：打包debug包前，先执行打印构建信息的Task
project.tasks.named("assembleDebug") {
   dependsOn("printAppBuildInfo")
}
// 同理，可绑定release包构建流程
project.tasks.named("assembleRelease") {
    dependsOn("printAppBuildInfo")
}
```

方式二：让自定义Task依赖Android内置Task（内置Task先执行，再执行自定义Task）

示例（自定义Task在assembleDebug打包完成后执行）：

```cs
// 重新定义Task，指定依赖关系
task printAppBuildInfo {
     description = "自定义Task：打印Android项目的构建信息"
     group = "CustomBuild"
     // 依赖assembleDebug任务，先打包，再打印信息
     dependsOn("assembleDebug")
     doLast {
         // 省略打印逻辑...
   }
}
```

验证效果：

1、在app模块中引用该脚本（apply from: "../printBuildInfo.gradle"）。

2、同步项目后，打开Android Studio右侧的Gradle面板 → 对应模块 → Tasks → CustomBuild，可看到printAppBuildInfo任务。

3、直接执行assembleDebug任务（或在Gradle面板执行printAppBuildInfo任务），在Run窗口可看到自定义Task打印的构建信息，说明已成功参与Android构建流程。

3.1.3、如何在脚本插件中引用其他脚本插件或依赖？

脚本插件支持嵌套引用（引用其他脚本）和依赖第三方库，满足复杂逻辑的开发需求，具体操作如下：

一、 引用其他本地脚本插件

核心是在当前脚本插件中，使用apply from: "其他脚本文件路径" 语句，实现脚本逻辑的复用和拆分，示例（创建base.gradle核心脚本，printBuildInfo.gradle引用该脚本）：

编写base.gradle脚本（根目录）：

```javascript
// base.gradle - 核心公共逻辑
ext {
     // 定义全局常量
     buildTime = new Date().format("yyyy-MM-dd HH:mm:ss")
     author = "Android Developer"
}
```

在printBuildInfo.gradle中引用base.gradle：

```cs
// 先引用base.gradle，再使用其中定义的常量
apply from: "../base.gradle"
task printAppBuildInfo {
    description = "自定义Task：打印Android项目的构建信息"
    group = "CustomBuild"
    doLast {
        // 使用base.gradle中定义的常量
        println "构建时间：${buildTime}"
        println "构建作者：${author}"
        // 省略其他打印逻辑...
    }
}
```

注意：引用路径的基准是当前脚本文件所在目录，需确保路径准确。

二、给脚本插件添加依赖（第三方库/AGP等）

脚本插件中添加依赖，核心是通过buildscript闭包配置依赖仓库和依赖项（作用域为脚本自身）或直接在脚本中配置项目依赖（作用域为引用该脚本的项目/模块）。

方式一：脚本自身依赖第三方库（供脚本内部逻辑使用）

示例（脚本中引入Gson库，用于解析JSON配置）：

```java
// 在脚本开头配置buildscript，引入脚本自身需要的依赖
buildscript {
     // 配置依赖仓库
     repositories {
         mavenCentral()
         google()
    }
     // 配置脚本依赖：Gson库
     dependencies {
         classpath "com.google.code.gson:gson:2.10.1"
     }
}
// 脚本内部使用Gson库
task parseConfigJson {
    doLast {
       // 创建Gson实例
       def gson = new com.google.gson.Gson()
       // 解析JSON字符串（示例）
       def configJson = '{"enableLog": true, "channel": "huawei"}'
       def config = gson.fromJson(configJson, Map.class)
       println "JSON配置解析结果：enableLog=${config.enableLog}，channel=${config.channel}"
    }
}
```

方式二：通过脚本给引用它的项目/模块添加依赖

示例（脚本中给Android模块添加默认依赖）：

```javascript
// 在脚本中配置项目依赖，引用该脚本的模块会自动添加这些依赖
dependencies {
    implementation "androidx.core:core-ktx:1.12.0"
    implementation "androidx.lifecycle:lifecycle-viewmodel-ktx:2.6.2"
    testImplementation "junit:junit:4.13.2"
    androidTestImplementation "androidx.test.ext:junit:1.1.5"
}
```

3.2、二进制插件入门（项目内共享：buildSrc方式）

3.2.1、什么是buildSrc目录？它在Gradle自定义插件开发中的作用是什么？

buildSrc目录的定义：

buildSrc是Gradle官方提供的特殊内置目录，位于Android项目根目录下，具有以下天然特性：

1、Gradle会自动识别该目录，无需手动配置仓库地址、无需发布插件，同步项目时会自动编译该目录下的代码。

2、编译后的插件会自动加入项目的构建类路径，所有模块均可直接引用，无需额外配置依赖。

3、支持Groovy/Kotlin面向对象开发，遵循Java源码目录规范，是实现“项目内共享二进制插件”的最简方案。

buildSrc目录的核心作用：

相较于脚本插件，buildSrc方式的二进制插件在项目内复用场景下具有不可替代的优势，核心作用如下。

实现项目内多模块插件共享：解决脚本插件“跨模块引用繁琐、逻辑耦合严重”的问题，一次编写，所有模块均可直接应用。

提供类型安全保障：二进制插件基于Groovy/Kotlin面向对象开发，编译期进行类型校验，避免脚本插件的运行时语法错误，提升插件稳定性。

提升可维护性：支持类、方法、接口的模块化拆分，代码结构清晰，便于复杂插件逻辑的迭代和维护（如多渠道打包、字节码插桩等复杂逻辑）。

无需手动发布插件：相较于独立二进制插件项目，buildSrc目录无需配置GAV坐标、无需发布到本地/远程仓库，Gradle自动编译和加载，降低入门门槛。

支持依赖管理：可在buildSrc中灵活添加AGP、第三方库等依赖，满足Android专属插件的开发需求（如获取构建变体、修改AndroidManifest.xml等）。

3.2.2、如何在Android项目中创建buildSrc目录，并配置其基础构建环境？

buildSrc目录需要遵循标准的Gradle插件项目结构，配置步骤清晰，具体实操如下（分Groovy版本和Kotlin版本，按需选择）：

步骤一：创建buildSrc核心目录

1、打开Android项目根目录，新建文件夹，命名为buildSrc（名称不可修改，Gradle仅识别该固定名称）。

2、在buildSrc目录下，创建标准源码目录结构（根据开发语言选择）：若使用Groovy开发：创建src/main/groovy目录（存放Groovy插件源码），若使用Kotlin开发：创建src/main/kotlin目录（存放Kotlin插件源码），通用目录：可选创建src/main/resources目录（存放插件配置文件、资源文件等）。

3、目录结构示例（Kotlin版本）：项目根目录

```bash
    ├── app/
    ├── buildSrc/          # 特殊目录，名称不可改
    │   ├── src/
    │   │   ├── main/
    │   │   │   ├── kotlin/ # Kotlin源码目录
    │   │   │   └── resources/ # 资源目录（可选）
    │   └── build.gradle.kts # buildSrc的构建配置文件（Kotlin DSL）
    └── settings.gradle
```

步骤二：配置buildSrc的构建文件

在buildSrc目录下，创建build.gradle（Groovy DSL）或build.gradle.kts（Kotlin DSL）文件，配置插件开发所需的插件、依赖和编译选项，核心是应用java-gradle-plugin（Gradle插件开发核心插件）。

版本配置（build.gradle.kts）：

```java
plugins {
   // 1. 应用Kotlin JVM插件（支持Kotlin开发）
   kotlin-jvm
   // 2. 应用Gradle插件开发核心插件（必须），提供插件开发相关能力
   java-gradle-plugin
   // 3. 可选：应用Kotlin注解处理插件（若使用注解）
   kotlin-kapt
}
// 配置Java编译选项（兼容JDK 11+，与AGP版本匹配）
java {
    sourceCompatibility = JavaVersion.VERSION_11
    targetCompatibility = JavaVersion.VERSION_11
}
// 配置Kotlin版本（需与Android项目的Kotlin版本一致）
kotlin {
    jvmToolchain(11)
}
// 配置依赖仓库（拉取AGP、Gradle核心API等依赖）
repositories {
    google()
    mavenCentral()
}
// 后续可在此添加AGP、第三方库等依赖（步骤6会详细说明）
dependencies {
    // 暂时先配置Kotlin标准库依赖
    implementation(kotlin("stdlib-jdk8"))
}
```

步骤三：验证基础环境

1、点击Android Studio的Sync Project with Gradle Files按钮，同步项目。

2、若同步成功，buildSrc目录会被标记为“源码目录”（kotlin/groovy目录会显示为蓝色），且在External Libraries中可看到Gradle核心API依赖。

3、若同步失败，检查：目录名称是否为buildSrc、构建文件语法是否正确、JDK版本是否为11+。

3.2.3、如何在buildSrc中编写第一个Android相关的Gradle二进制插件？

buildSrc中编写二进制插件的核心是实现Plugin<Project>接口，并在apply方法中编写Android相关的插件逻辑，具体实操如下（以Kotlin版本为例，Groovy版本逻辑一致，语法略有差异）：

步骤一：创建插件类，实现Plugin<Project>接口

1、在buildSrc/src/main/kotlin目录下，创建包目录（如com.example.gradle.plugin，避免类名冲突）。

2、在该包下，创建插件类（如AndroidCommonPlugin.kt），实现Gradle核心Plugin<Project>接口，重写apply方法（插件的核心逻辑入口）。

3、编写基础逻辑：统一Android项目的编译配置（如compileSdk、minSdk等），实现项目内多模块配置统一。

示例代码（AndroidCommonPlugin.kt）：

```kotlin
package com.example.gradle.plugin
import org.gradle.api.Plugin
import org.gradle.api.Project
import com.android.build.gradle.AppExtension // AGP的Application扩展（需依赖AGP，步骤6会配置）
import com.android.build.gradle.LibraryExtension // AGP的Library扩展
/**
* 第一个Android相关自定义插件：统一Android项目编译配置
*/
class AndroidCommonPlugin : Plugin<Project> {
    // 插件核心入口方法：Project为插件上下文
    override fun apply(project: Project) {
        // 核心逻辑：判断当前模块是App模块还是Library模块，统一配置编译参数
        project.plugins.all { plugin ->
            when (plugin) {
                // 若当前模块是App模块（应用了com.android.application插件）
                is com.android.build.gradle.AppPlugin -> {
                    val appExtension = project.extensions.getByType(AppExtension::class.java)
                    configureAndroidCommonParams(appExtension)
                }
                // 若当前模块是Library模块（应用了com.android.library插件）
                is com.android.build.gradle.LibraryPlugin -> {
                    val libExtension = project.extensions.getByType(LibraryExtension::class.java)
                    configureAndroidCommonParams(libExtension)
                }
            }
        }
        // 可选：打印插件应用日志，便于调试
        project.logger.lifecycle("========= AndroidCommonPlugin 已成功应用到项目：${project.name} =========")
    }
    /**
     * 统一配置Android编译参数（App/Library模块通用）
     */
    private fun configureAndroidCommonParams(androidExtension: Any) {
        when (androidExtension) {
            is AppExtension -> {
                androidExtension.apply {
                    // 统一编译SDK版本
                    compileSdk = 34
                    // 统一默认配置
                    defaultConfig {
                        minSdk = 21
                        targetSdk = 34
                        versionCode = 1
                        versionName = "1.0.0"
                        // 可选：统一测试配置
                        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
                    }
                    // 统一构建类型配置
                    buildTypes {
                        release {
                            isMinifyEnabled = true // 开启混淆
                            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
                        }
                        debug {
                            isMinifyEnabled = false // 关闭混淆
                            isDebuggable = true
                        }
                    }
                }
            }
            is LibraryExtension -> {
                // Library模块配置与App模块一致，直接复用逻辑
                androidExtension.apply {
                    compileSdk = 34
                    defaultConfig {
                        minSdk = 21
                        targetSdk = 34
                        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
                    }
                    buildTypes {
                        release {
                            isMinifyEnabled = true
                            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
                        }
                        debug {
                            isMinifyEnabled = false
                            isDebuggable = true
                        }
                    }
                }
            }
        }
    }
}
```

步骤二：注册插件（可选，简化插件应用方式）

为了避免后续应用插件时需要写完整类路径，可在buildSrc中注册插件ID，步骤如下：

1、在buildSrc/src/main/resources目录下，创建META-INF/gradle-plugins目录（目录结构不可修改）。

2\.  在该目录下，创建属性文件，文件名即为插件ID（如com.example.android.common.properties，插件ID为com.example.android.common）。

3\.  在属性文件中，指定插件类的全限定名：

```ini
# 格式：implementation-class=插件类全限定名（包名+类名）
implementation-class=com.example.gradle.plugin.AndroidCommonPlugin
```

注册后，后续应用插件时可直接使用插件ID，无需写完整类路径，更简洁易用。

3.2.4、如何在自定义插件中定义一个简单的Task，并实现基础功能（如打印日志、文件拷贝）？

自定义插件的业务逻辑最终需封装在Task中，buildSrc插件中定义Task有两种常用方式，分别适用于简单逻辑和复杂逻辑，具体实操如下。

方式一：直接创建简单Task（适用于逻辑简单的场景）

在插件的apply方法中，通过project.tasks.create()直接创建Task，无需自定义Task类，语法简洁，示例（打印日志功能）：

```kotlin
// 在AndroidCommonPlugin的apply方法中添加如下逻辑
override fun apply(project: Project) {
    // 省略统一编译配置的逻辑...
    // 1. 直接创建自定义Task：打印项目构建日志
    val printBuildLogTask = project.tasks.create("printBuildLog") {
        // Task 描述和分组
        description = "自定义Task：打印项目构建日志（简单Task）"
        group = "CustomAndroidBuild"
        // 2. Task 执行逻辑（doLast 闭包，执行阶段执行）
        doLast {
            project.logger.lifecycle("========= 打印构建日志开始 =========")
            project.logger.lifecycle("项目名称：${project.name}")
            project.logger.lifecycle("项目路径：${project.projectDir.absolutePath}")
            project.logger.lifecycle("插件名称：AndroidCommonPlugin")
            project.logger.lifecycle("构建时间：${System.currentTimeMillis()}")
            project.logger.lifecycle("========= 打印构建日志结束 =========")
        }
    }
    // 可选：将该Task绑定到Android打包流程
    project.tasks.named("assembleDebug") {
        dependsOn(printBuildLogTask)
    }
}
```

方式二：自定义Task类（适用于逻辑复杂、可复用的场景）

当Task逻辑复杂（如文件拷贝、字节码处理）时，推荐自定义Task类（继承DefaultTask），通过@TaskAction注解标记执行方法，可复用性更强，示例（文件拷贝功能）：

步骤一：创建自定义Task类（在buildSrc的kotlin目录下）

```kotlin
package com.example.gradle.plugin
import org.gradle.api.DefaultTask
import org.gradle.api.tasks.TaskAction
import org.gradle.api.tasks.Input
import org.gradle.api.tasks.OutputDirectory
import java.io.File
import java.nio.file.Files
/**
* 自定义Task类：实现文件拷贝功能
* 继承 DefaultTask（Gradle内置Task基类）
*/
abstract class CopyFileTask : DefaultTask() {
    // 输入参数：源文件路径（@Input注解标记，支持增量构建）
    @Input
    var sourceFilePath: String = ""
    // 输出参数：目标目录（@OutputDirectory注解标记，支持增量构建）
    @OutputDirectory
    var targetDirPath: String = ""
    /**
     * Task 核心执行逻辑（@TaskAction注解标记，不可省略）
     */
    @TaskAction
    fun copyFile() {
        val sourceFile = File(sourceFilePath)
        val targetDir = File(targetDirPath)
        val targetFile = File(targetDir, sourceFile.name)
        // 1. 校验源文件是否存在
        if (!sourceFile.exists()) {
            project.logger.error("源文件不存在：${sourceFile.absolutePath}")
            return
        }
        // 2. 创建目标目录（若不存在）
        if (!targetDir.exists()) {
            targetDir.mkdirs()
            project.logger.lifecycle("目标目录已创建：${targetDir.absolutePath}")
        }
        // 3. 拷贝文件
        Files.copy(sourceFile.toPath(), targetFile.toPath(), java.nio.file.StandardCopyOption.REPLACE_EXISTING)
        project.logger.lifecycle("文件拷贝成功：")
        project.logger.lifecycle("源文件：${sourceFile.absolutePath}")
        project.logger.lifecycle("目标文件：${targetFile.absolutePath}")
    }
}
```

步骤二：在插件中创建并配置该自定义Task

```kotlin
// 在 AndroidCommonPlugin 的 apply 方法中添加如下逻辑
override fun apply(project: Project) {
   // 省略其他逻辑...
  // 1. 创建自定义Task实例（指定Task类型为CopyFileTask）
  val copyFileTask = project.tasks.create("copyConfigFile", CopyFileTask::class.java) {
       description = "自定义Task：拷贝配置文件（复杂Task，自定义类实现）"
       group = "CustomAndroidBuild"
       // 2. 配置输入输出参数（可由用户在build.gradle中覆盖配置）
       sourceFilePath = "${project.rootDir.absolutePath}/config.properties"
       targetDirPath = "${project.buildDir.absolutePath}/customConfig"
}
      // 3. 绑定到构建流程
      project.tasks.named("assembleDebug") {
          dependsOn(copyFileTask)
      }
}
```

验证Task功能：

1、同步项目后，打开Android Studio右侧Gradle面板 → 对应模块 → Tasks → CustomAndroidBuild，可看到printBuildLog和copyConfigFile任务。

2、直接执行该Task或执行assembleDebug任务，在Run窗口可看到日志输出，且能在目标目录找到拷贝后的文件，说明Task功能正常。

3.2.5、如何在Android项目的build.gradle中应用buildSrc中编写的自定义插件？

由于buildSrc目录的插件会被Gradle自动编译并加入类路径，应用方式非常简洁，有两种核心方式，按需选择。

方式一：通过插件类全限定名应用（无需注册插件ID）

直接在模块的build.gradle（或build.gradle.kts）中，使用apply plugin: 插件类全限定名语句（Groovy DSL），或project.plugins.apply(插件类::class.java)（Kotlin DSL）。

Kotlin DSL示例（app/build.gradle.kts）：

```cpp
// 应用 buildSrc 中的自定义插件
plugins.apply(com.example.gradle.plugin.AndroidCommonPlugin::class.java)
// 省略其他配置...
dependencies {
    // 省略依赖配置...
}
```

方式二：通过插件ID应用（推荐，更简洁，需提前注册插件ID）

若已在buildSrc中注册了插件ID，可直接通过插件ID应用，语法更简洁，与官方插件应用方式一致。

Kotlin DSL示例（app/build.gradle.kts两种写法）：

```cpp
// 写法1：直接应用
plugins {
      id("com.example.android.common")
}
// 写法2：兼容老版本
apply(plugin = "com.example.android.common")
// 省略其他配置...
```

验证插件是否生效：

1、同步项目后，若模块的build.gradle中未配置compileSdk、minSdk等参数，但同步无报错且在Gradle面板中能看到插件定义的Task（如 printBuildLog），说明插件已生效。

2、执行assembleDebug任务，若能看到插件打印的日志，且成功生成APK，说明插件功能正常。

3.2.6、如何给buildSrc中的插件添加依赖（如依赖AGP、第三方库）？

buildSrc中的插件依赖配置，核心是在buildSrc目录的build.gradle（或 build.gradle.kts）文件中，通过dependencies闭包添加依赖，需注意依赖版本与项目的兼容性，具体实操如下。

一、核心依赖类型及配置示例

以Kotlin版本（build.gradle.kts）为例，常见依赖配置如下（Groovy版本语法类似，仅需调整语法格式）：

```java
plugins {
    kotlin-jvm
    java-gradle-plugin
    kotlin-kapt
}
java {
    sourceCompatibility = JavaVersion.VERSION_11
    targetCompatibility = JavaVersion.VERSION_11
}
kotlin {
    jvmToolchain(11)
}
repositories {
    google()
    mavenCentral()
}
dependencies {
    // 1. Kotlin 标准库依赖（必须，支持Kotlin开发）
    implementation(kotlin("stdlib-jdk8"))
    // 2. Gradle 核心 API 依赖（可选，按需添加，一般已自动引入）
    implementation("org.gradle:gradle-api:7.5") // 版本需与项目Gradle版本一致
    // 3. AGP 依赖（关键：Android相关插件必须依赖，获取Android项目构建信息）
    // 注意：版本需与项目的AGP版本一致（如项目AGP版本为7.4.2）
    implementation("com.android.tools.build:gradle:7.4.2")
    // 若需使用AGP的注解，添加kapt依赖
    kapt("com.android.tools.build:gradle:7.4.2")
    // 4. 第三方库依赖（按需添加，如Gson、ASM等）
    // 示例1：Gson（用于JSON解析）
    implementation("com.google.code.gson:gson:2.10.1")
    // 示例2：ASM（用于字节码插桩）
    implementation("org.ow2.asm:asm:9.5")
    implementation("org.ow2.asm:asm-commons:9.5")
    // 5. 测试依赖（可选，用于插件单元测试）
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.gradle:gradle-test-kit:7.5")
}
```

二、关键注意事项

版本兼容性：AGP版本必须与项目的AGP版本一致，Gradle核心API版本必须与项目的Gradle版本一致，否则会出现依赖冲突或API不兼容问题。

查看项目Gradle版本：项目根目录gradle/wrapper/gradle-wrapper.properties中的distributionUrl。

查看项目AGP版本：项目根目录build.gradle中的classpath "com.android.tools.build:gradle:xxx"。

依赖作用域：

implementation：插件自身使用的依赖，编译后会包含在插件类路径中。

kapt：注解处理器依赖（如AGP注解、自定义注解），仅用于编译期。

testImplementation：仅用于插件单元测试，不参与插件编译。

同步验证：添加依赖后，同步buildSrc目录（或整个项目），若同步成功，在External Libraries中可看到对应的依赖库，若同步失败，检查依赖版本、仓库配置（是否包含google()、mavenCentral()）。

避免重复依赖：buildSrc的依赖与项目的依赖相互独立，无需担心重复依赖问题，Gradle会自动处理依赖隔离。

### 3.3、二进制插件进阶（独立项目：跨项目共享）

### 3.3.1、为什么需要将Gradle自定义插件做成独立项目？与buildSrc方式有什么区别？

一、为什么需要独立Gradle插件项目

buildSrc方式虽能实现项目内插件共享，但其局限性在中大型团队、多项目协作场景下尤为突出，独立插件项目正是为了解决这些痛点而生，核心必要性如下。

支持跨项目/跨团队共享：buildSrc插件仅局限于当前项目内部，无法供公司内其他项目、外部合作团队使用，而独立插件项目可打包发布到本地/远程仓库，任何有权限的项目都能通过依赖引用，实现插件的全域复用。

实现版本化管理：buildSrc插件无版本概念，修改插件代码后，当前项目所有模块会强制同步更新，无法保留旧版本兼容，易引发“一处修改，全项目受影响”的风险，独立插件项目可配置GAV坐标（Group、Artifact、Version），支持多版本并存、版本升级/回滚，便于兼容不同版本项目的需求。

避免全项目重新编译：buildSrc代码一旦修改，Gradle会触发整个项目的全量重新编译（包括所有模块的源码、依赖等），项目规模越大，编译耗时越长，独立插件项目是单独编译、单独发布，修改插件仅需编译插件自身，不影响业务项目，大幅提升开发效率。

提升插件隔离性与可维护性：buildSrc插件与业务项目耦合在一起，插件代码易受业务项目配置干扰，且不利于单独维护，独立插件项目作为独立工程，可单独进行单元测试、断点调试、代码评审，形成完整的插件研发流程，提升插件质量。

支持精细化权限管控：独立插件发布到远程仓库（如Nexus）后，可通过仓库权限配置，控制插件的读取、发布权限（如仅核心开发人员可发布插件，其他人员仅可引用），而buildSrc插件代码完全暴露在项目中，无权限管控能力。

便于插件生态化建设：若需开发一系列配套插件（如打包插件、埋点插件、依赖管理插件），独立项目可实现插件的模块化拆分与统一管理，形成完整的插件生态，而buildSrc难以承载多插件的复杂依赖与管理需求。

二、独立插件项目与buildSrc方式的核心区别

![图片](assets/31-android-gaojikaifabibei-gradle-zidingyichajian/06-100001359.png)

### 3.3.2、如何创建一个独立的Gradle插件项目（非Android App/Library项目）？

独立Gradle插件项目无需依赖Android项目模板，直接通过Android Studio选择Gradle原生模板创建即可，支持Groovy/Kotlin两种开发语言，具体实操步骤如下（以Android Studio Giraffe版本为例）：

步骤一：新建项目，选择Gradle模板

1、打开Android Studio，点击File → New → New Project。

2、在项目模板列表中，滑动到最下方，选择Gradle（非Android App/Android Library），点击Next。

模板说明：该模板是Gradle官方提供的原生项目模板，专门用于开发Gradle插件、Java/Kotlin工具类等非Android项目。

步骤二：配置项目基础信息

1、配置Name：项目名称（如AndroidCustomPlugin）。

2、配置Location：项目存放路径。

3、配置Language：选择开发语言（Kotlin推荐，Groovy可选）。

4、配置Group：插件的Group坐标（如com.example.gradle，后续作为GAV坐标的Group）。

5、配置Artifact：插件的Artifact坐标（如android-common-plugin，后续作为GAV坐标的Artifact）。

6、配置Version：插件的初始版本（如1.0.0，后续作为GAV坐标的Version）。

7、取消勾选Java（若选择Kotlin语言），确保仅勾选对应开发语言，点击Finish。

步骤三：等待项目初始化

1、Android Studio会自动下载Gradle依赖，初始化项目结构，该过程需确保网络通畅。

2、初始化完成后，项目会自动同步，若同步无报错，说明独立Gradle插件项目创建成功。

3、若同步失败，检查：网络是否通畅、Android Studio的Gradle配置是否正常（File → Settings → Build, Execution, Deployment → Gradle）。

步骤四：验证项目可用性

1、查看项目目录结构，确认存在src/main/kotlin（或groovy）、build.gradle.kts（或build.gradle）等核心目录/文件。

2、新建一个简单的插件类，若能正常编译，说明项目环境可用。

### 3.3.3、独立Gradle插件项目的标准目录结构是什么？各目录的作用是什么？

独立Gradle插件项目遵循Gradle Java项目标准目录结构+插件专属配置目录，与buildSrc目录结构类似，但更完整（支持独立发布、测试等），分Kotlin版本和Groovy版本，核心目录结构及作用如下。

标准目录结构（Kotlin版本，推荐）：

```bash
AndroidCustomPlugin/（项目根目录）
├── src/（源码根目录）
│   ├── main/（主源码目录，插件核心代码）
│   │   ├── kotlin/（Kotlin 源码目录，蓝色标记）
│   │   │   └── com/（包目录，如 com/example/gradle/plugin）
│   │   │       └── plugin/（插件包目录）
│   │   │           ├── AndroidCommonPlugin.kt（核心插件类）
│   │   │           └── tasks/（自定义 Task 目录，可选）
│   │   │               └── CopyFileTask.kt（自定义 Task 类）
│   │   ├── resources/（资源文件目录，插件配置核心）
│   │   │   └── META-INF/（元信息目录，固定名称）
│   │   │       └── gradle-plugins/（插件注册目录，固定名称）
│   │   │           └── com.example.android.common.properties（插件ID配置文件）
│   │   └── java/（Java 源码目录，可选，混合开发时使用）
│   ├── test/（测试源码目录，可选，插件单元测试）
│   │   ├── kotlin/（测试用例 Kotlin 目录）
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── gradle/
│   │   │               └── plugin/
│   │   │                   └── AndroidCommonPluginTest.kt
│   │   └── resources/（测试资源目录，可选）
├── build.gradle.kts（项目构建配置文件，核心）
├── settings.gradle.kts（项目设置文件，配置项目名称、仓库等）
├── gradle/（Gradle 包装器目录，固定）
│   └── wrapper/
│       ├── gradle-wrapper.jar（Gradle 包装器核心包）
│       └── gradle-wrapper.properties（Gradle 版本配置）
├── gradlew（Linux/Mac 下 Gradle 执行脚本，固定）
└── gradlew.bat（Windows 下 Gradle 执行脚本，固定）
```

核心目录/文件作用说明：

![图片](assets/31-android-gaojikaifabibei-gradle-zidingyichajian/07-100001360.png)

与buildSrc目录结构的差异：

1、独立插件项目有完整的settings.gradle.kts、gradlew等文件，支持独立运行/编译/发布，而buildSrc无这些文件，依赖业务项目运行。

2、独立插件项目的test目录更完善，支持单独执行插件单元测试，而buildSrc的测试目录常被忽略，难以单独测试。

3、两者核心源码目录（main/kotlin/main/groovy）、插件注册目录（META-INF/gradle-plugins）完全一致，迁移成本低（可直接将buildSrc的源码复制到独立项目中）。

### 3.3.4、如何配置独立插件项目的build.gradle（如插件ID声明、依赖配置、打包配置）？

独立插件项目的build.gradle（Kotlin DSL为build.gradle.kts）是插件配置的核心，需涵盖核心插件应用、插件ID声明、GAV坐标配置、依赖配置、发布配置等关键内容，以下是完整配置示例及说明（分Kotlin DSL和Groovy DSL）：

核心配置示例（Kotlin DSL：build.gradle.kts）：

```cs
// 1. 应用核心插件（必须）
plugins {
    // Kotlin JVM 插件：支持 Kotlin 开发
    kotlin-jvm
    // Gradle 插件开发核心插件：提供插件开发/打包能力
    java-gradle-plugin
    // Kotlin 注解处理器：若使用注解（如AGP注解）需添加
    kotlin-kapt
    // Maven 发布插件：支持将插件发布到本地/远程Maven仓库
    maven-publish
}
// 2. 项目基础配置（GAV 坐标：核心，用于插件发布与引用）
group = "com.example.gradle" // Group 坐标（公司/组织唯一标识）
version = "1.0.0" // Version 坐标（插件版本）
description = "Android 通用 Gradle 插件：统一编译配置、多渠道打包等" // 插件描述
// 3. Java 编译配置（兼容 JDK 11+，与 AGP/Gradle 版本匹配）
java {
    sourceCompatibility = JavaVersion.VERSION_11
    targetCompatibility = JavaVersion.VERSION_11
    // 可选：配置发布源码包（方便他人调试）
    withJavadocJar() // 生成文档包
    withSourcesJar() // 生成源码包
}
// 4. Kotlin 配置（与项目 Kotlin 版本一致，需兼容 AGP 版本）
kotlin {
    jvmToolchain(11) // 指定 JDK 11 工具链
}
// 5. 插件 ID 声明（核心：两种方式二选一，推荐该方式，更简洁）
gradlePlugin {
    plugins {
        // 自定义插件配置名称（可自定义，如 androidCommonPlugin）
        create("androidCommonPlugin") {
            id = "com.example.android.common" // 插件 ID（全局唯一，用于项目引用）
            implementationClass = "com.example.gradle.plugin.AndroidCommonPlugin" // 插件类全限定名
            displayName = "Android Common Gradle Plugin" // 插件显示名称
            description = "统一 Android 项目编译配置、提供自定义构建 Task" // 插件描述
        }
    }
}
// 6. 依赖配置（核心：AGP、Gradle 核心 API、第三方库等）
repositories {
    // 依赖仓库：必须配置，否则无法拉取 AGP、第三方库
    google()
    mavenCentral()
}
dependencies {
    // 6.1 Kotlin 标准库
    implementation(kotlin("stdlib-jdk8"))
    // 6.2 Gradle 核心 API（版本与项目 Gradle 版本一致，如 7.5）
    implementation("org.gradle:gradle-api:7.5")
    // 6.3 AGP 依赖（Android 插件必须，版本与目标项目 AGP 一致，如 7.4.2）
    implementation("com.android.tools.build:gradle:7.4.2")
    kapt("com.android.tools.build:gradle:7.4.2")
    // 6.4 第三方库（按需添加，如 Gson、ASM）
    implementation("com.google.code.gson:gson:2.10.1")
    implementation("org.ow2.asm:asm:9.5")
    // 6.5 测试依赖
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.gradle:gradle-test-kit:7.5")
}
// 7. 发布配置（可选：配置发布到本地/远程 Maven 仓库）
publishing {
    publications {
        // 与 gradlePlugin 中的插件配置名称一致（androidCommonPlugin）
        create<MavenPublication>("androidCommonPlugin") {
            // 自动关联插件打包产物
            from(components["java"])
            // 可选：补充发布信息（便于仓库展示）
            pom {
                name.set("AndroidCommonPlugin")
                description.set(project.description)
                url.set("https://github.com/example/AndroidCustomPlugin") // 插件仓库地址
                // 开发者信息
                developers {
                    developer {
                        id.set("example_dev")
                        name.set("Android Developer")
                        email.set("dev@example.com")
                    }
                }
                // 许可证信息
                licenses {
                    license {
                        name.set("Apache License 2.0")
                        url.set("https://www.apache.org/licenses/LICENSE-2.0.txt")
                   }
                }
            }
        }
    }
    // 配置发布仓库（示例：发布到本地 Maven 仓库）
    repositories {
        maven {
            url = uri(System.getProperty("user.home") + "/.m2/repository") // 本地 Maven 仓库路径
        }
        // 可选：配置远程 Maven 仓库（如 Nexus）
        /*
        maven {
            url = uri("http://localhost:8081/repository/maven-releases/")
            credentials {
                username = "admin"
                password = "admin123"
            }
        }
        */
    }
}
```

关键配置说明：

插件ID声明：有两种方式，一是上述gradlePlugin闭包（推荐，简洁高效），二是通过src/main/resources/META-INF/gradle-plugins/ 下的属性文件（与buildSrc一致），两种方式效果相同。

GAV坐标：group + name（默认项目名称/Artifact） + version构成插件的唯一标识，是其他项目引用插件的核心依据。

依赖配置：AGP和Gradle核心API版本必须与目标Android项目一致，否则会出现兼容性问题。

发布配置：maven-publish插件是发布到Maven仓库的核心，配置repositories可指定本地/远程仓库地址，配置pom可补充插件元信息。

### 3.3.5、如何在独立插件项目中编写支持Android项目的自定义插件逻辑？

独立插件项目中编写Android相关插件逻辑，核心与buildSrc方式一致（均实现Plugin<Project>接口），差异仅在于独立项目需先配置AGP依赖，再编写Android相关逻辑，具体实操步骤如下（以Kotlin为例）。

步骤一：确认前置条件

1、已在独立插件项目的build.gradle.kts中添加AGP依赖。

2、已创建标准源码目录（src/main/kotlin），并建立包目录（如com.example.gradle.plugin）。

步骤二：创建插件类，实现Plugin<Project>接口

核心是在apply方法中，通过AGP提供的API识别Android模块类型、获取Android项目配置、编写自定义逻辑，示例如下（实现统一Android编译配置 + 处理构建变体）：

```kotlin
package com.example.gradle.plugin
import org.gradle.api.Plugin
import org.gradle.api.Project
import com.android.build.gradle.AppExtension
import com.android.build.gradle.LibraryExtension
import com.android.build.gradle.api.ApplicationVariant
import com.android.build.gradle.api.LibraryVariant
/**
* 独立插件项目中的 Android 通用插件
* 功能：1. 统一 App/Library 模块编译配置 2. 处理构建变体 3. 绑定自定义Task
*/
class AndroidCommonPlugin : Plugin<Project> {
    override fun apply(project: Project) {
        // 打印插件应用日志，便于调试
        project.logger.lifecycle("========= AndroidCommonPlugin（独立项目）已应用到项目：${project.name} =========")
        // 核心逻辑：监听项目插件应用，识别 Android 模块类型
        project.plugins.all { plugin ->
            when (plugin) {
                // 处理 App 模块（应用了 com.android.application 插件）
                is com.android.build.gradle.AppPlugin -> {
                    val appExtension = project.extensions.getByType(AppExtension::class.java)
                    // 1. 统一 App 模块编译配置
                    configureAppCommonParams(appExtension)
                    // 2. 处理 App 模块构建变体（如debug/release、Flavor组合）
                    handleAppVariants(appExtension, project)
                }
                // 处理 Library 模块（应用了 com.android.library 插件）
                is com.android.build.gradle.LibraryPlugin -> {
                    val libExtension = project.extensions.getByType(LibraryExtension::class.java)
                    // 1. 统一 Library 模块编译配置
                    configureLibCommonParams(libExtension)
                    // 2. 处理 Library 模块构建变体
                    handleLibVariants(libExtension, project)
                }
            }
        }
        // 3. 创建自定义Task（与 buildSrc 方式一致）
        createCustomTask(project)
    }
    /**
     * 统一 App 模块编译配置
     */
    private fun configureAppCommonParams(appExtension: AppExtension) {
        appExtension.apply {
            // 统一编译 SDK 版本
            compileSdk = 34
            // 统一默认配置
            defaultConfig {
                minSdk = 21
                targetSdk = 34
                versionCode = 1
                versionName = "1.0.0"
                testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
                // 可选：统一多渠道配置
                flavorDimensions += "channel"
                productFlavors {
                    create("huawei") { dimension = "channel" }
                    create("xiaomi") { dimension = "channel" }
                    create("oppo") { dimension = "channel" }
                }
            }
            // 统一构建类型配置
            buildTypes {
                release {
                    isMinifyEnabled = true
                    isShrinkResources = true
                    proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
                }
                debug {
                    isMinifyEnabled = false
                    isDebuggable = true
                    applicationIdSuffix = ".debug"
                }
            }
        }
    }
    /**
     * 统一 Library 模块编译配置
     */
    private fun configureLibCommonParams(libExtension: LibraryExtension) {
        libExtension.apply {
            compileSdk = 34
            defaultConfig {
                minSdk = 21
                targetSdk = 34
                testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
            }
            buildTypes {
                release {
                    isMinifyEnabled = true
                    proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
                }
                debug {
                    isMinifyEnabled = false
                }
            }
        }
    }
    /**
     * 处理 App 模块构建变体，绑定自定义逻辑
     */
    private fun handleAppVariants(appExtension: AppExtension, project: Project) {
        // 遍历所有 App 构建变体（如 debug、release、huaweiDebug 等）
        appExtension.applicationVariants.all { variant: ApplicationVariant ->
            project.logger.lifecycle("========= 识别到 App 构建变体：${variant.name} =========")
            // 示例：给每个变体的打包 Task 绑定自定义逻辑
            val assembleTask = variant.assembleProvider.get()
            assembleTask.doLast {
                project.logger.lifecycle("变体 ${variant.name} 打包完成，APK 路径：${variant.outputs.first().outputFile?.absolutePath}")
            }
        }
    }
    /**
     * 处理 Library 模块构建变体
     */
    private fun handleLibVariants(libExtension: LibraryExtension, project: Project) {
        // 遍历所有 Library 构建变体
        libExtension.libraryVariants.all { variant: LibraryVariant ->
            project.logger.lifecycle("========= 识别到 Library 构建变体：${variant.name} =========")
            // 示例：给每个变体的打包 Task 绑定自定义逻辑
            val assembleTask = variant.assembleProvider.get()
            assembleTask.doLast {
                project.logger.lifecycle("变体 ${variant.name} 打包完成，AAR 路径：${variant.outputs.first().outputFile?.absolutePath}")
            }
        }
    }
    /**
     * 创建自定义 Task（与 buildSrc 方式完全一致）
     */
    private fun createCustomTask(project: Project) {
        // 1. 简单 Task：打印项目信息
        project.tasks.create("printAndroidProjectInfo") {
            description = "打印 Android 项目信息"
            group = "CustomAndroidBuild"
            doLast {
                project.logger.lifecycle("项目名称：${project.name}")
                project.logger.lifecycle("项目类型：${if (project.plugins.has("com.android.application")) "App 模块" else "Library 模块"}")
                project.logger.lifecycle("构建目录：${project.buildDir.absolutePath}")
            }
        }
        // 2. 绑定到 Android 打包流程
        project.tasks.named("assembleDebug") {
            dependsOn("printAndroidProjectInfo")
        }
    }
}
```

步骤三：注册插件ID（可选，简化引用）

与buildSrc方式一致，可通过gradlePlugin闭包（推荐）或resources目录注册插件ID（注册后其他项目可通过插件ID快速引用）。

步骤四：编译并验证插件

编译插件：在独立插件项目中，执行gradlew build命令（Windows）或./gradlew build 命令（Linux/Mac），编译成功后会在build/libs/目录下生成插件JAR包。

发布插件：执行gradlew publish命令，将插件发布到本地/远程Maven仓库。

验证插件：在Android项目中引用该插件（通过插件ID或GAV坐标），同步后执行assembleDebug任务，若能看到插件打印的日志、统一的编译配置生效，说明插件功能正常。

核心注意事项：

AGP版本兼容：插件中使用的AGP API需与目标Android项目的AGP版本一致，避免因API变更导致插件失效。

模块类型判断：必须通过project.plugins.all监听插件应用，再判断是App还是Library模块，避免直接获取AndroidExtension导致空指针异常。

构建变体处理：通过applicationVariants（App模块）或libraryVariants（Library模块）遍历所有变体，实现对不同构建环境的适配。

代码复用：独立插件项目可直接复用buildSrc中的插件代码，仅需调整包名和依赖配置，迁移成本极低。

## 四、 核心进阶类（插件核心功能开发）

### 4.1、如何给Gradle自定义插件添加可配置的扩展（Extension），让用户在build.gradle中自定义参数？

技术原理：Extension是Gradle提供的配置扩展机制，本质是通过自定义数据类（Kotlin/Groovy/Java）封装可配置参数，再通过Project.extensions.create()将其注册到Gradle上下文，最终用户可在build.gradle中通过结构化闭包配置参数，插件内部可读取这些参数动态调整逻辑。

核心关键点：

1、扩展类需提供公开属性（支持默认值），便于用户配置和插件读取。

2、注册扩展时需指定唯一名称（用户配置时的闭包名称）。

3、插件需在Task执行前读取扩展配置，确保参数生效。

实操步骤（Kotlin示例）：

步骤一：定义扩展类（封装可配置参数）

创建数据类，存放用户可配置的参数，支持默认值，便于用户快速上手。

```kotlin
package com.example.gradle.plugin.ext

import org.gradle.api.provider.ListProperty
import org.gradle.api.provider.Property
import org.gradle.api.model.ObjectFactory
/**
* 自定义扩展类：供用户配置多渠道、日志开关等参数
* 推荐使用 Gradle Provider 类型（Property/ListProperty），支持延迟配置
*/
class AndroidPluginExtension(objects: ObjectFactory) {
    // 渠道列表（可配置，默认空列表）
    val channelList: ListProperty<String> = objects.listProperty(String::class.java)
    // 是否启用日志（可配置，默认 false）
    val enableLog: Property<Boolean> = objects.property(Boolean::class.java).convention(false)
    // 资源压缩阈值（可配置，默认 100KB）
    val resourceCompressThreshold: Property<Int> = objects.property(Int::class.java).convention(102400)
    // 自定义输出目录（可配置，默认项目 build 目录下的 custom 文件夹）
    val customOutputDir: Property<String> = objects.property(String::class.java)
}
```

说明：使用Provider类型（Property/ListProperty）而非普通变量，可支持Gradle延迟配置（避免配置阶段获取到未初始化的参数）。

步骤二：在插件中注册扩展

在插件apply方法中，通过Project.extensions.create()注册扩展，指定扩展名称（用户配置时的闭包名）。

```kotlin
package com.example.gradle.plugin

import com.example.gradle.plugin.ext.AndroidPluginExtension
import org.gradle.api.Plugin
import org.gradle.api.Project
class AndroidCommonPlugin : Plugin<Project> {
    override fun apply(project: Project) {
        // 注册自定义扩展：扩展名称为 "androidCommonPluginConfig"（用户配置时的闭包名）
        val extension = project.extensions.create(
            "androidCommonPluginConfig",
            AndroidPluginExtension::class.java,
            project.objects // 传入ObjectFactory，用于创建Provider类型属性
        )
        // 后续读取扩展配置（需在Task执行阶段或配置阶段后期读取）
        registerCustomTasks(project, extension)
    }
    private fun registerCustomTasks(project: Project, extension: AndroidPluginExtension) {
        // 注册 Task，后续在Task中读取扩展配置
        project.tasks.create("printExtensionConfig") {
            group = "CustomAndroidBuild"
            description = "打印用户配置的扩展参数"
            doLast {
                // 读取扩展配置
                val channels = extension.channelList.get()
                val enableLog = extension.enableLog.get()
                val threshold = extension.resourceCompressThreshold.get()
                val outputDir = extension.customOutputDir.orElse("${project.buildDir}/custom").get()
                // 打印配置
                project.logger.lifecycle("========= 扩展配置信息 =========")
                project.logger.lifecycle("渠道列表：${channels.joinToString(",")}")
                project.logger.lifecycle("日志开关：${if (enableLog) "开启" else "关闭"}")
                project.logger.lifecycle("资源压缩阈值：${threshold} 字节")
                project.logger.lifecycle("自定义输出目录：${outputDir}")
            }
        }
    }
}
```

步骤三：用户在build.gradle中配置扩展

用户通过扩展名称（androidCommonPluginConfig）创建闭包，配置自定义参数，语法简洁且类型安全。

```bash
plugins {
    id("com.example.android.common")
}
// 配置自定义扩展参数
androidCommonPluginConfig {
    channelList.set(listOf("huawei", "xiaomi", "oppo", "vivo"))
    enableLog.set(true)
    resourceCompressThreshold.set(204800)
    customOutputDir.set("${project.buildDir}/my_custom")
}
```

步骤四：验证效果

同步项目后，执行printExtensionConfig任务，可在Run窗口看到用户配置的参数，说明扩展配置生效。

### 4.2、如何在自定义插件中依赖并集成AGP，获取Android项目的构建信息？

一、技术原理

依赖AGP：在插件项目（buildSrc/独立项目）的build.gradle中添加AGP依赖，获取Android构建相关API。

识别Android模块：通过Project.plugins判断当前模块是否应用了com.android.application（App模块）或com.android.library（Library模块）。

获取Android扩展：通过Project.extensions.getByType()获取AGP提供的AppExtension（App模块）或LibraryExtension（Library模块），进而获取编译版本、签名信息、变体等构建信息。

二、实操步骤

步骤一：配置AGP依赖

在插件项目的build.gradle.kts（Kotlin DSL）中添加AGP依赖（版本需与目标Android项目一致）。

```javascript
dependencies {
    // AGP 依赖（Android 插件核心 API）
    implementation("com.android.tools.build:gradle:7.4.2")
    // 注解处理器（若使用AGP注解）
    kapt("com.android.tools.build:gradle:7.4.2")
}
```

步骤二：识别Android模块并获取核心扩展

在插件apply方法中，判断模块类型并获取AppExtension/LibraryExtension。

```kotlin
package com.example.gradle.plugin

import com.android.build.gradle.AppExtension
import com.android.build.gradle.LibraryExtension
import org.gradle.api.Plugin
import org.gradle.api.Project
class AndroidCommonPlugin : Plugin<Project> {
    override fun apply(project: Project) {
        // 监听插件应用，确保 AGP 已加载后再获取扩展
        project.plugins.all { plugin ->
            when (plugin) {
                // App 模块（应用了 com.android.application 插件）
                is com.android.build.gradle.AppPlugin -> {
                    val appExtension = project.extensions.getByType(AppExtension::class.java)
                    // 获取 App 模块构建信息
                    getAppBuildInfo(project, appExtension)
                }
                // Library 模块（应用了 com.android.library 插件）
                is com.android.build.gradle.LibraryPlugin -> {
                    val libExtension = project.extensions.getByType(LibraryExtension::class.java)
                    // 获取 Library 模块构建信息
                    getLibBuildInfo(project, libExtension)
                }
            }
        }
    }
}
```

步骤三：获取各类Android构建信息

1、获取编译版本信息（compileSdk/minSdk/targetSdk）

```kotlin
private fun getAppBuildInfo(project: Project, appExtension: AppExtension) {
    // 编译 SDK 版本（两种获取方式：直接获取/从 defaultConfig 获取）
    val compileSdkVersion = appExtension.compileSdkVersion
    val minSdkVersion = appExtension.defaultConfig.minSdkVersion?.apiLevel ?: 0
    val targetSdkVersion = appExtension.defaultConfig.targetSdkVersion?.apiLevel ?: 0
    val versionName = appExtension.defaultConfig.versionName ?: "unknown"
    val versionCode = appExtension.defaultConfig.versionCode ?: 0
    // 打印编译版本信息
    project.logger.lifecycle("========= App 模块编译信息 =========")
    project.logger.lifecycle("compileSdk：${compileSdkVersion}")
    project.logger.lifecycle("minSdk：${minSdkVersion}")
    project.logger.lifecycle("targetSdk：${targetSdkVersion}")
    project.logger.lifecycle("versionName：${versionName}")
    project.logger.lifecycle("versionCode：${versionCode}")
}
2、获取签名信息（SigningConfig）
private fun getAppBuildInfo(project: Project, appExtension: AppExtension) {
    // 读取 release 签名配置
    val releaseSigningConfig = appExtension.signingConfigs.findByName("release")
    if (releaseSigningConfig != null) {
        val keyAlias = releaseSigningConfig.keyAlias
        val keyPassword = releaseSigningConfig.keyPassword
        val storeFile = releaseSigningConfig.storeFile?.absolutePath ?: "unknown"
        val storePassword = releaseSigningConfig.storePassword
        project.logger.lifecycle("========= Release 签名信息 =========")
        project.logger.lifecycle("密钥别名：${keyAlias}")
        project.logger.lifecycle("密钥密码：${keyPassword}")
        project.logger.lifecycle("签名文件路径：${storeFile}")
        project.logger.lifecycle("仓库密码：${storePassword}")
    } else {
        project.logger.lifecycle("未配置 Release 签名信息")
    }
}
3、获取构建类型（Build Type）信息
private fun getAppBuildInfo(project: Project, appExtension: AppExtension) {
    // 遍历所有构建类型（debug/release 等）
    appExtension.buildTypes.all { buildType ->
        val buildTypeName = buildType.name
        val isMinifyEnabled = buildType.isMinifyEnabled
        val isDebuggable = buildType.isDebuggable
        val applicationIdSuffix = buildType.applicationIdSuffix ?: ""
        project.logger.lifecycle("========= 构建类型：${buildTypeName} =========")
        project.logger.lifecycle("是否混淆：${if (isMinifyEnabled) "是" else "否"}")
        project.logger.lifecycle("是否可调试：${if (isDebuggable) "是" else "否"}")
        project.logger.lifecycle("应用ID后缀：${applicationIdSuffix}")
    }
}
```

### 4.3、如何在自定义插件中创建多个Task，并设置它们之间的依赖关系（执行顺序控制）？

一、技术原理

Gradle中Task之间的依赖关系核心分为两类：

强依赖（dependsOn）：若Task A dependsOn Task B，则执行Task A时，会先强制执行Task B（即使Task B无需执行）。

弱依赖（mustRunAfter/shouldRunAfter）：仅指定Task执行顺序，不强制执行前置Task，mustRunAfter优先级高于shouldRunAfter，若前置Task执行，当前Task必须在其后执行，若前置Task不执行，当前Task仍可正常执行。

创建多个Task后，通过上述API即可控制执行顺序，实现“先执行Task A → 再执行Task B → 最后执行Task C”的逻辑。

二、实操步骤（Kotlin 示例）

步骤一：创建多个自定义Task

```kotlin
private fun registerMultipleTasks(project: Project) {
    // Task 1：准备工作（创建目录）
    val prepareTask = project.tasks.create("prepareDir") {
        group = "CustomTaskChain"
        description = "准备工作：创建自定义输出目录"
        doLast {
            val dir = File("${project.buildDir}/task_chain")
            if (!dir.exists()) {
                dir.mkdirs()
                project.logger.lifecycle("已创建目录：${dir.absolutePath}")
            } else {
                project.logger.lifecycle("目录已存在：${dir.absolutePath}")
            }
        }
    }
    // Task 2：核心工作（生成文件）
    val generateFileTask = project.tasks.create("generateFile") {
        group = "CustomTaskChain"
        description = "核心工作：生成自定义文本文件"
        doLast {
            val file = File("${project.buildDir}/task_chain/test.txt")
            file.writeText("Hello Gradle Task Chain! ${System.currentTimeMillis()}")
            project.logger.lifecycle("已生成文件：${file.absolutePath}")
        }
    }
    // Task 3：收尾工作（打印文件内容）
    val printFileTask = project.tasks.create("printFileContent") {
        group = "CustomTaskChain"
        description = "收尾工作：打印生成的文件内容"
        doLast {
            val file = File("${project.buildDir}/task_chain/test.txt")
            if (file.exists()) {
                val content = file.readText()
                project.logger.lifecycle("文件内容：${content}")
            } else {
                project.logger.error("文件不存在：${file.absolutePath}")
            }
        }
    }
}
```

步骤二：设置Task之间的依赖关系

```kotlin
private fun registerMultipleTasks(project: Project) {
    // 省略 Task 创建代码...
    // 方式 1：强依赖（dependsOn）- 构建任务链
    // generateFileTask 依赖 prepareTask（执行 generateFileTask 前必须执行 prepareTask）
    generateFileTask.dependsOn(prepareTask)
    // printFileTask 依赖 generateFileTask（执行 printFileTask 前必须执行 generateFileTask）
    printFileTask.dependsOn(generateFileTask)
    // 方式 2：弱依赖（mustRunAfter）- 仅指定顺序，不强制执行
    // 若 printFileTask 和 generateFileTask 都被执行，printFileTask 必须在 generateFileTask 之后执行
    // printFileTask.mustRunAfter(generateFileTask)
    // 方式 3：弱依赖（shouldRunAfter）- 优先级低于 mustRunAfter
    // printFileTask.shouldRunAfter(generateFileTask)
}
```

步骤三：验证Task执行顺序

执行printFileContent任务，可在Run窗口看到执行顺序：prepareDir → generateFile → printFileContent，说明依赖关系生效。

### 4.4、如何控制自定义插件中Task的执行时机，使其嵌入到Android构建生命周期的指定阶段？

技术原理：Android构建生命周期（由AGP定义）分为核心阶段：初始化 → 配置 → 编译（代码/资源） → 打包 → 签名 → 输出产物，对应一系列内置Task（如processDebugResources、compileDebugJavaWithJavac、assembleDebug等）。

控制自定义Task执行时机的核心是将自定义Task与AGP内置Task建立依赖关系，通过两种方式实现：

自定义Task依赖内置Task：自定义Task在内置Task执行后执行（如打包后上传APK）。

内置Task依赖自定义Task：自定义Task在内置Task执行前执行（如编译前检查配置）。

使用finalizedBy：内置Task执行后自动执行自定义Task（无需手动触发自定义Task）。

核心内置Task对应构建阶段：

![图片](assets/31-android-gaojikaifabibei-gradle-zidingyichajian/08-100001358.png)

实操示例：

示例一：编译前执行（自定义Task → 内置Task依赖）

```javascript
// 自定义Task：编译前检查代码规范
val checkCodeTask = project.tasks.create("checkCodeBeforeCompile") {
    group = "CustomBuildTiming"
    description = "编译前检查：确保代码规范符合要求"
    doLast {
        project.logger.lifecycle("========= 开始代码规范检查 =========")
        // 模拟检查逻辑（实际可集成 Lint/Ktlint）
        project.logger.lifecycle("代码规范检查通过！")
    }
}
// 让 Debug 代码编译 Task 依赖自定义 Task（编译前先执行检查）
project.tasks.named("compileDebugJavaWithJavac") {
    dependsOn(checkCodeTask)
}
// 让 Release 代码编译 Task 依赖自定义 Task
project.tasks.named("compileReleaseJavaWithJavac") {
    dependsOn(checkCodeTask)
}
```

示例二：打包后执行（自定义Task依赖内置Task）

```kotlin
// 自定义 Task：打包后上传 APK 到蒲公英
val uploadApkTask = project.tasks.create("uploadApkAfterAssemble") {
    group = "CustomBuildTiming"
    description = "打包后上传：将 APK 上传到蒲公英测试平台"
    doLast {
        val apkDir = File("${project.buildDir}/outputs/apk/debug/")
        val apkFile = apkDir.listFiles { file -> file.name.endsWith(".apk") }?.firstOrNull()
        if (apkFile != null) {
            project.logger.lifecycle("开始上传 APK：${apkFile.absolutePath}")
            // 模拟上传逻辑
            project.logger.lifecycle("APK 上传成功！")
        } else {
            project.logger.error("未找到 Debug 版本 APK")
        }
    }
}
// 自定义 Task 依赖 assembleDebug（打包后执行上传）
uploadApkTask.dependsOn(project.tasks.named("assembleDebug"))
```

示例三：打包后自动执行（finalizedBy）

```javascript
// 自定义 Task：打包后自动清理临时文件
val cleanTempTask = project.tasks.create("cleanTempAfterAssemble") {
    group = "CustomBuildTiming"
    description = "打包后自动清理：删除构建临时文件"
    doLast {
        val tempDir = File("${project.buildDir}/temp")
        if (tempDir.exists()) {
            tempDir.deleteRecursively()
            project.logger.lifecycle("已清理临时目录：${tempDir.absolutePath}")
        }
    }
}
// 让 assembleDebug 执行后自动执行 cleanTempTask
project.tasks.named("assembleDebug") {
    finalizedBy(cleanTempTask)
}
```

### 4.5、如何在自定义插件中实现文件操作（如读取/修改AndroidManifest.xml、复制编译产物、生成自定义文件）？

技术原理：Gradle提供了强大的文件操作API（基于Java IO/NIO，封装了更简洁的接口），核心API包括：

1、Project.file(String path)：根据路径获取File实例（支持相对路径/绝对路径）。

2、Project.copy(Closure)：快速实现文件/目录拷贝。

3、FileTree：遍历目录下的所有文件（支持过滤）。

AGP提供AndroidManifest操作API：直接读取/修改清单文件属性，无需手动解析XML。

分场景实操示例：

场景一：读取/修改AndroidManifest.xml（AGP API方式，推荐）

```kotlin
private fun operateAndroidManifest(project: Project, appExtension: AppExtension) {
    // 遍历Debug变体的清单文件
    appExtension.applicationVariants.all { variant ->
        variant.outputs.all { output ->
            // 获取清单文件处理任务
            val processManifestTask = variant.processManifestProvider.get()
            // 获取清单文件路径
            val manifestFile = File("${processManifestTask.manifestOutputDirectory.get().asFile}/AndroidManifest.xml")
            // 读取清单文件（AGP API）
            processManifestTask.doLast {
                if (manifestFile.exists()) {
                    // 手动读取（简单属性）
                    val manifestContent = manifestFile.readText()
                    // 提取应用包名
                    val packagePattern = Regex("package=\"(.*?)\"")
                    val packageName = packagePattern.find(manifestContent)?.groups?.get(1)?.value ?: "unknown"
                    project.logger.lifecycle("AndroidManifest 包名：${packageName}")
                    // 修改清单文件（示例：修改版本名称）
                    val newContent = manifestContent.replace(
                        Regex("android:versionName=\".*?\""),
                        "android:versionName=\"${variant.versionName}_custom\""
                    )
                    manifestFile.writeText(newContent)
                    project.logger.lifecycle("已修改 AndroidManifest 版本名称：${variant.versionName}_custom")
                }
            }
        }
    }
}
```

场景二：复制编译产物（如APK/AAB）

```kotlin
private fun copyBuildOutput(project: Project) {
    // 自定义 Task：复制 Debug APK 到项目根目录
    project.tasks.create("copyDebugApk") {
        group = "CustomFileOperation"
        description = "复制 Debug APK 到项目根目录"
        doLast {
            val sourceDir = File("${project.buildDir}/outputs/apk/debug/")
            val targetDir = File("${project.rootDir}/apk_output")
            if (!targetDir.exists()) {
                targetDir.mkdirs()
            }
            // Gradle 内置 copy API（简洁高效）
            project.copy {
                from(sourceDir) {
                    include("*.apk") // 仅复制 APK 文件
                    exclude("*unaligned.apk") // 排除未对齐的 APK
                }
                into(targetDir)
                // 重命名文件
                rename { fileName ->
                    "App_${project.name}_debug_${System.currentTimeMillis()}.apk"
                }
            }
            project.logger.lifecycle("已复制 Debug APK 到：${targetDir.absolutePath}")
        }
    }
    // 依赖assembleDebug，打包后自动复制
    project.tasks.named("copyDebugApk") {
        dependsOn(project.tasks.named("assembleDebug"))
    }
}
```

场景三：生成自定义文件（如BuildConfig扩展文件）

```kotlin
private fun generateCustomFile(project: Project) {
    // 自定义 Task：生成自定义构建信息文件
    project.tasks.create("generateBuildInfoFile") {
        group = "CustomFileOperation"
        description = "生成自定义构建信息文件"
        doLast {
            val targetFile = File("${project.buildDir}/generated/custom/build_info.properties")
            // 创建父目录
            targetFile.parentFile?.mkdirs()
            // 生成文件内容
            val buildInfo = """
                # 自定义构建信息
                project_name=${project.name}
                build_time=${System.currentTimeMillis()}
                gradle_version=${project.gradle.gradleVersion}
                agp_version=7.4.2
                git_commit=unknown
            """.trimIndent()
            // 写入文件
            targetFile.writeText(buildInfo)
            project.logger.lifecycle("已生成自定义构建信息文件：${targetFile.absolutePath}")
        }
    }
}
```

### 4.6、如何在自定义插件中执行命令行操作（如调用git命令、执行aapt命令等）？

技术原理：Gradle提供两种执行命令行的方式。

直接使用Exec Task：专门用于执行命令行操作，配置简洁，支持输出捕获。

在自定义Task中调用Project.exec()：灵活度更高，可嵌入到现有Task逻辑中。

核心配置项：

commandLine：指定命令及参数（跨平台需注意命令差异，如git在Windows/Linux/Mac下一致，ls/dir需区分）。

workingDir：指定命令执行工作目录。

standardOutput/errorOutput：捕获命令输出/错误信息。

ignoreExitValue：是否忽略命令执行失败（默认 false，命令失败则 Task 失败）。

实操示例：

示例一：调用git命令（获取提交哈希/分支名称）

```kotlin
private fun executeGitCommand(project: Project) {
    // 方式 1：直接创建 Exec Task
    val gitCommitTask = project.tasks.create("getGitCommit", Exec::class.java) {
        group = "CustomCommand"
        description = "获取 Git 最新提交哈希"
        // 命令执行工作目录（项目根目录）
        workingDir = project.rootDir
        // 命令及参数：git rev-parse --short HEAD（获取短提交哈希）
        commandLine("git", "rev-parse", "--short", "HEAD")
        // 捕获命令输出
        val output = ByteArrayOutputStream()
        standardOutput = output
        // 执行后处理
        doLast {
            val commitHash = output.toString().trim()
            project.logger.lifecycle("Git 最新提交哈希：${commitHash}")
            // 可将提交哈希写入构建信息文件
            val buildInfoFile = File("${project.buildDir}/git_info.txt")
            buildInfoFile.writeText("commit_hash=${commitHash}")
        }
    }
    // 方式 2：在自定义Task中调用Project.exec()
    project.tasks.create("getGitBranch") {
        group = "CustomCommand"
        description = "获取 Git 当前分支名称"
        doLast {
            val output = ByteArrayOutputStream()
            // 执行 git branch --show-current（获取当前分支）
            project.exec {
                workingDir = project.rootDir
                commandLine("git", "branch", "--show-current")
                standardOutput = output
                ignoreExitValue = true // 忽略命令执行失败（如非 Git 项目）
            }
            val branchName = output.toString().trim()
            if (branchName.isNotEmpty()) {
                project.logger.lifecycle("Git 当前分支：${branchName}")
            } else {
                project.logger.warn("未获取到 Git 分支（非 Git 项目或命令执行失败）")
            }
        }
    }
}
```

示例二：执行aapt命令（查看APK信息）

```kotlin
private fun executeAaptCommand(project: Project) {
    project.tasks.create("showApkInfo") {
        group = "CustomCommand"
        description = "使用 aapt 查看 Debug APK 信息"
        dependsOn(project.tasks.named("assembleDebug"))
        doLast {
            // 获取aapt路径（Android SDK build-tools 目录下）
            val sdkDir = project.properties["android.sdk.dir"] ?: System.getenv("ANDROID_HOME")
            val buildToolsVersion = "34.0.0"
            val aaptPath = if (System.getProperty("os.name").toLowerCase().contains("windows")) {
                "${sdkDir}/build-tools/${buildToolsVersion}/aapt.exe"
            } else {
                "${sdkDir}/build-tools/${buildToolsVersion}/aapt"
            }
            // 获取 Debug APK 路径
            val apkDir = File("${project.buildDir}/outputs/apk/debug/")
            val apkFile = apkDir.listFiles { file -> file.name.endsWith(".apk") && !file.name.endsWith("unaligned.apk") }?.firstOrNull()
            if (apkFile != null && File(aaptPath).exists()) {
                // 执行 aapt dump badging（查看 APK 详细信息）
                project.exec {
                    commandLine(aaptPath, "dump", "badging", apkFile.absolutePath)
                    workingDir = project.rootDir
                    // 输出到 Gradle 控制台
                    standardOutput = System.out
                    errorOutput = System.err
                }
            } else {
                project.logger.error("aapt 不存在或未找到 APK 文件")
            }
        }
    }
}
```

### 4.7、如何在自定义插件中处理Android项目的构建变体（Flavor、Build Type）？

技术原理：Android构建变体（Variant）由Build Type（构建类型：debug/release） + Product Flavor（产品风味：如huawei/xiaomi）组合而成（若未配置Flavor，则变体即为Build Type），AGP提供了applicationVariants（App模块）和libraryVariants（Library模块）两个集合，用于遍历所有构建变体，通过all()方法可监听所有变体并执行自定义逻辑。

实操步骤：

步骤一：遍历所有构建变体

```kotlin
private fun handleBuildVariants(project: Project, appExtension: AppExtension) {
    // 遍历 App 模块所有构建变体
    appExtension.applicationVariants.all { variant ->
        // 获取变体核心信息
        val variantName = variant.name // 变体名称（如 huaweiDebug、xiaomiRelease）
        val buildTypeName = variant.buildType.name // 构建类型（debug/release）
        val flavorName = variant.productFlavors.joinToString(",") { it.name } // 风味名称（如 huawei）
        val versionName = variant.versionName // 变体版本名称
        val versionCode = variant.versionCode // 变体版本号
        project.logger.lifecycle("========= 构建变体：${variantName} =========")
        project.logger.lifecycle("构建类型：${buildTypeName}")
        project.logger.lifecycle("产品风味：${flavorName}")
        project.logger.lifecycle("版本名称：${versionName}")
        project.logger.lifecycle("版本号：${versionCode}")
    }
}
```

步骤二：针对不同变体执行自定义逻辑

```kotlin
private fun handleBuildVariants(project: Project, appExtension: AppExtension) {
    appExtension.applicationVariants.all { variant ->
        // 场景 1：给 release 变体启用混淆，debug 变体禁用
        if (variant.buildType.name == "release") {
            variant.buildType.isMinifyEnabled = true
            variant.buildType.isShrinkResources = true
            project.logger.lifecycle("已为 ${variant.name} 启用混淆和资源压缩")
        } else {
            variant.buildType.isMinifyEnabled = false
            variant.buildType.isShrinkResources = false
            project.logger.lifecycle("已为 ${variant.name} 禁用混淆和资源压缩")
        }
        // 场景 2：给huawei风味的变体添加应用ID后缀
        if (variant.productFlavors.any { it.name == "huawei" }) {
            variant.applicationId = "${variant.applicationId}.huawei"
            project.logger.lifecycle("已为 ${variant.name} 修改应用 ID：${variant.applicationId}")
        }
        // 场景 3：给每个变体绑定自定义Task
        val variantTask = project.tasks.create("process${variantName.capitalize()}Variant") {
            group = "CustomVariant"
            description = "处理 ${variantName} 变体的自定义逻辑"
            doLast {
                project.logger.lifecycle("正在处理 ${variantName} 变体，输出 APK 路径：${variant.outputs.first().outputFile?.absolutePath}")
            }
        }
        // 绑定到变体的打包 Task
        variant.assembleProvider.get().dependsOn(variantTask)
    }
}
```

### 4.8、如何在自定义插件中实现增量构建，提升Android项目的构建速度？

技术原理：Gradle增量构建的核心是通过输入/输出注解，判断Task的输入或输出是否发生变化，若输入/输出均未变化，Gradle会跳过该Task执行（标记为UP-TO-DATE），若输入/输出发生变化，Gradle会执行该Task，并更新输出缓存。

核心注解（用于自定义Task类）：

![图片](assets/31-android-gaojikaifabibei-gradle-zidingyichajian/09-100001356.png)

实操步骤（自定义增量Task）：

步骤一：创建支持增量构建的Task类

```kotlin
package com.example.gradle.plugin.tasks
import org.gradle.api.DefaultTask
import org.gradle.api.tasks.*
import java.io.File
/**
* 增量构建 Task：拷贝文件（仅拷贝变更的文件）
*/
@Incremental // 标记支持增量构建
abstract class IncrementalCopyTask : DefaultTask() {
    // 输入目录
    @InputDirectory
    lateinit var sourceDir: File
    // 输出目录
    @OutputDirectory
    lateinit var targetDir: File
    /**
     * 增量构建核心方法（支持IncrementalTaskInputs）
     */
    @TaskAction
    fun copy(incrementalInputs: IncrementalTaskInputs) {
        // 创建目标目录
        if (!targetDir.exists()) {
            targetDir.mkdirs()
        }
        // 判断是否为增量构建
        if (incrementalInputs.isIncremental) {
            project.logger.lifecycle("执行增量构建：仅拷贝变更的文件")
            // 遍历变更的文件（新增/修改）
            incrementalInputs.outOfDate { change ->
                val sourceFile = change.file
                val targetFile = File(targetDir, sourceFile.name)
                // 拷贝变更文件
                sourceFile.copyTo(targetFile, overwrite = true)
                project.logger.lifecycle("已拷贝变更文件：${sourceFile.name}")
            }
            // 遍历已移除的文件
            incrementalInputs.removed { change ->
                val targetFile = File(targetDir, change.file.name)
                if (targetFile.exists()) {
                    targetFile.delete()
                    project.logger.lifecycle("已删除移除的文件：${change.file.name}")
                }
            }
        } else {
            project.logger.lifecycle("执行全量构建：拷贝所有文件")
            // 非增量构建（首次执行/输入目录变更），拷贝所有文件
            sourceDir.listFiles()?.forEach { sourceFile ->
                val targetFile = File(targetDir, sourceFile.name)
                sourceFile.copyTo(targetFile, overwrite = true)
                project.logger.lifecycle("已拷贝文件：${sourceFile.name}")
            }
        }
    }
}
```

步骤二：注册增量Task并验证

```kotlin
private fun registerIncrementalTask(project: Project) {
    // 注册增量拷贝 Task
    project.tasks.create("incrementalCopy", IncrementalCopyTask::class.java) {
        group = "CustomIncremental"
        description = "增量拷贝文件（仅处理变更文件）"
        // 配置输入/输出目录
        sourceDir = File("${project.rootDir}/source_files")
        targetDir = File("${project.buildDir}/incremental_target")
    }
}
```

步骤三：验证增量构建

1、首次执行incrementalCopy：执行全量构建，拷贝所有文件。

2、新增/修改source\_files下的文件，再次执行incrementalCopy：执行增量构建，仅拷贝变更文件（日志显示“执行增量构建”）。

3、未修改任何文件，再次执行incrementalCopy：Task标记为UP-TO-DATE，直接跳过执行。

### 4.9、如何给自定义插件添加自定义属性或方法，供外部调用？

技术原理：给插件添加自定义属性/方法，核心分两种场景：

插件类自身的属性/方法：通过扩展插件类（实现Plugin<Project>），提供公共属性/方法，用户通过project.plugins.get()获取插件实例后调用。

给Project添加扩展属性/方法：通过Project.extensions或Project.ext，给Project全局添加属性/方法，用户可直接在build.gradle中调用。

实操示例：

场景一：插件类自身的自定义属性/方法

```kotlin
// 1. 插件类添加公共属性/方法
class AndroidCommonPlugin : Plugin<Project> {
    // 公共属性（可外部读取/修改）
    var pluginVersion: String = "1.0.0"
    // 私有属性（仅插件内部使用）
    private var projectName: String = ""
    override fun apply(project: Project) {
        this.projectName = project.name
        project.logger.lifecycle("插件 ${pluginVersion} 已应用到项目：${projectName}")
    }
    // 公共方法（供外部调用）
    fun getPluginInfo(): String {
        return "PluginName: AndroidCommonPlugin, Version: ${pluginVersion}, Project: ${projectName}"
    }
}
// 2. 用户在 build.gradle 中调用（Groovy DSL）
apply plugin: com.example.gradle.plugin.AndroidCommonPlugin
// 获取插件实例
def plugin = project.plugins.get(com.example.gradle.plugin.AndroidCommonPlugin)
// 读取属性
println "插件版本：${plugin.pluginVersion}"
// 调用方法
println "插件信息：${plugin.getPluginInfo()}"
// 修改属性
plugin.pluginVersion = "1.0.1"
```

场景二：给Project添加全局扩展属性/方法

```kotlin
private fun addProjectExtension(project: Project) {
    // 方式 1：添加扩展属性
    project.ext.set("customPluginVersion", "1.0.0")
    // 简化写法（Groovy DSL）
    // project.ext.customPluginVersion = "1.0.0"
    // 方式 2：添加扩展方法
    project.extensions.add("androidPluginHelper", AndroidPluginHelper::class.java)
    // 用户可在build.gradle中直接调用
    // println "自定义属性：${project.customPluginVersion}"
    // project.androidPluginHelper.printHelperInfo()
}
// 自定义辅助类（封装扩展方法）
class AndroidPluginHelper(private val project: Project) {
    fun printHelperInfo() {
        project.logger.lifecycle("Android 插件辅助类：${project.name}")
    }
    fun getBuildDirPath(): String {
        return project.buildDir.absolutePath
    }
}
```
