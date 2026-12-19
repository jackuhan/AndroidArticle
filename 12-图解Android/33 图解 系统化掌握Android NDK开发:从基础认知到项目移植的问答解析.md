# 系统化掌握Android NDK开发：从基础认知到项目移植的问答解析

> 原文链接：https://mp.weixin.qq.com/s/CTJd8zpE85dBOOyh0A5cig
> 公众号：图解Android开发
> 发布时间：2026-01-08

---

在Android开发生态中，Java/Kotlin凭借便捷的开发效率成为主流，但在高性能计算、底层硬件交互、核心算法保护等场景下，Android NDK（原生开发工具包）的价值不可或缺，它不仅弥补了上层语言在底层操作能力上的短板，更是实现跨平台代码复用、提升应用性能的关键技术，然而，NDK开发涉及JNI交互、C/C++编程、编译构建配置等多领域知识，入门门槛较高，许多开发者往往在基础认知、环境搭建或实战交互环节陷入困惑，难以形成系统化的知识体系。

为帮助开发者突破NDK学习瓶颈，本文以“问答驱动”为核心，构建了一套从0到1、由浅入深的完整学习体系，内容涵盖基础认知、环境搭建与配置、JNI基础、开发实践、构建与调试、高级主题六大核心模块，通过多个精准聚焦的核心问题，层层拆解NDK开发的关键知识点与实战难点，无论你是刚接触NDK的入门开发者，还是需要突破技术瓶颈的进阶工程师，都能通过本文的问答引导，理清学习脉络、攻克核心难点，逐步构建起扎实的NDK开发能力，为实现高性能Android应用开发、底层技术探索筑牢基础。

## 知识点汇总：

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/01-100001413.png)

## 一、基础认知

### 1.1、什么是Android NDK？它的全称是什么？

Android NDK的全称是Android Native Development Kit，即Android原生开发工具包，它是Google官方提供的一套开发工具集，核心作用是允许开发者在Android应用开发中，使用C、C++等“原生语言”编写应用的部分核心模块，最终将这些原生代码编译成适用于不同Android设备CPU架构（如arm64-v8a、armeabi-v7a、x86等）的动态链接库（.so 文件），并与Java/Kotlin编写的上层代码通过JNI（Java Native Interface）实现交互，共同构成完整的Android应用。

从技术本质来看，NDK并未脱离Android应用的整体运行架构，而是为开发者提供了直接操作底层系统资源、调用原生代码的能力入口，其核心设计初衷是弥补上层Java/Kotlin语言在底层操作、高性能计算等场景下的不足，同时兼容已有的大量C/C++开源项目与原生代码资产。

### 1.2、为什么需要使用NDK进行Android开发？它解决了哪些纯Java/Kotlin开发难以解决的问题？

纯Java/Kotlin作为Android上层开发的主流语言，具备开发效率高、内存管理自动化（垃圾回收GC）、与Android系统API适配性好等优势，但在特定场景下存在难以突破的瓶颈，NDK的核心价值正是解决这些瓶颈，具体可分为以下五类核心问题。

一、高性能计算场景的效率不足问题

Java/Kotlin作为解释型（或半编译型）语言，运行时依赖虚拟机（JVM/ART），存在类型检查、GC等额外开销，而C/C++是编译型语言，代码直接编译为机器指令，执行效率更高，对于需要密集计算的场景（如游戏引擎渲染、音视频编解码、图像处理、科学计算等），NDK开发能显著提升运行性能，减少卡顿，例如：主流手机游戏的核心渲染模块、短视频App的视频解码模块，均采用C/C++原生开发。

二、跨平台代码复用问题

大量开源项目（如OpenCV计算机视觉库、FFmpeg音视频处理库、SQLite数据库等）均基于C/C++开发，具备跨平台特性，若使用纯Java/Kotlin开发，需重新实现这些库的核心逻辑，不仅开发成本高，还可能引入兼容性问题，通过NDK可直接将这些成熟的C/C++开源库集成到Android应用中，实现跨平台代码复用，降低开发成本与风险。

三、核心代码的安全保护问题

Java/Kotlin代码编译后的字节码（.dex 文件）易被反编译工具（如Apktool）破解，核心业务逻辑（如加密算法、支付逻辑、核心算法等）存在泄露风险，而C/C++代码编译后的.so文件反编译难度极高，即使被反编译，得到的也是可读性极差的汇编代码，能有效提升核心代码的安全性，例如：金融类App的加密传输模块、游戏的防作弊逻辑，通常采用NDK开发。

四、底层系统资源与硬件交互问题

Java/Kotlin语言通过虚拟机隔离了与底层系统的直接交互，无法直接操作硬件寄存器、系统内核接口、设备驱动等底层资源，而NDK允许原生代码直接调用Linux内核API（Android基于Linux内核），实现与底层硬件的深度交互，例如：物联网设备的传感器数据采集、硬件外设（如蓝牙、NFC）的底层驱动适配、定制化设备的系统级功能开发，均需依赖NDK。

五、已有的原生代码资产复用问题

很多企业或开发者可能已拥有成熟的C/C++项目（如传统桌面应用、嵌入式设备代码），若需迁移到Android平台，使用NDK可直接复用这些代码资产，无需重新用Java/Kotlin重写，大幅缩短迁移周期。

### 1.3、NDK开发与传统的Android SDK开发（Java/Kotlin）的主要区别和联系是什么？

主要区别：

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/02-100001416.png)

主要联系：

NDK开发与SDK开发并非对立关系，而是互补协作的关系，共同构成完整的Android应用。

交互桥梁：两者通过JNI（Java Native Interface）实现通信，Java/Kotlin代码可通过native方法调用C/C++原生代码，原生代码也可通过JNI接口调用Android系统的Java API（如日志输出、UI更新）。

功能分工：实际开发中通常采用“上层SDK+核心NDK”的混合架构，上层用Java/Kotlin快速实现UI交互、业务流程等轻量功能，核心模块（如音视频、加密、游戏渲染）用NDK开发提升性能与安全性。

依赖同一生态：NDK开发需依赖Android SDK提供的基础环境（如Android系统版本、API级别），原生代码的功能拓展也需基于Android系统框架的底层支持。

### 1.4、哪些类型的Android应用或功能场景特别适合使用NDK开发？能否举例说明？

结合NDK开发的核心优势（高性能、底层交互、代码保护、跨平台复用），以下场景最适合采用NDK开发，具体示例如下。

一、游戏类应用（尤其是3D游戏）

游戏的核心渲染模块（如OpenGL ES调用）、物理引擎计算（如碰撞检测）、AI逻辑等需要极高的执行效率，纯Java/Kotlin无法满足性能需求，示例：《王者荣耀》《和平精英》等3D手游的核心游戏引擎（如Unity、Unreal Engine）均基于C/C++开发，通过NDK集成到Android平台，休闲类游戏的核心逻辑若涉及密集计算，也会采用NDK优化。

二、音视频处理类应用

音视频的编解码（如H.264、H.265视频解码、MP3音频编码）、格式转换、实时滤镜、美颜算法等均属于高频密集计算场景，且存在大量成熟的C/C++开源库，示例：抖音、快手等短视频App的视频解码与特效处理模块（集成FFmpeg库），微信、QQ的音视频通话模块（核心编解码逻辑用C/C++实现），剪映等视频编辑App的剪辑、渲染功能。

三、计算机视觉与图像处理类应用

这类应用需要处理大量像素数据，算法复杂度高（如特征提取、图像识别、目标检测），OpenCV等主流视觉库均为C/C++实现，示例：支付宝、微信的人脸识别登录模块（集成OpenCV库实现人脸特征提取），行车记录仪App的车牌识别功能，美图秀秀等图像美化App的滤镜算法。

四、金融与安全类应用

核心加密逻辑（如RSA加密、AES加密）、支付签名逻辑需要严格的安全保护，避免被反编译破解，示例：支付宝、微信支付的核心加密模块，银行App的转账签名逻辑，VPN应用的加密传输模块。

五、物联网（IoT）与硬件交互类应用

需要与设备底层硬件（如传感器、蓝牙模块、NFC芯片、自定义外设）直接交互，调用底层驱动或Linux内核API，示例：智能家居App与智能硬件的蓝牙底层通信，工业控制App与传感器的数据采集，智能手表的健康数据（心率、步数）采集模块。

六、跨平台应用的Android端适配

若企业存在跨平台代码资产（如C/C++编写的核心业务逻辑），需快速迁移到Android平台，示例：跨平台办公软件（如WPS）的核心文档解析模块（复用C/C++解析逻辑），跨平台播放器的Android端适配（复用原生播放内核）。

七、科学计算与数据分析类应用

需要处理大量数据的统计分析、矩阵运算、数值计算等场景，C/C++的计算效率优势明显，示例：移动端数据分析工具，工程计算App（如建筑力学计算），气象数据可视化App的核心计算模块。

### 1.5、NDK的主要组成部分有哪些？（例如：编译器、头文件、工具链等）

Android NDK是一套完整的原生开发工具集合，核心组成部分围绕“代码编译-链接-调试-部署”的全流程设计，各组件相互配合，确保原生代码能顺利集成到Android应用中，主要组成部分如下。

一、原生工具链（Native Toolchain）

这是NDK的核心组件，包含编译器、链接器、汇编器等工具，负责将C/C++代码编译为适用于不同Android设备CPU架构的机器指令，NDK为每种支持的CPU架构（arm64-v8a、armeabi-v7a、x86、x86\_64等）提供了对应的工具链，确保编译产物能适配不同设备。

编译器：主要是Clang（NDK r11及以上默认编译器，支持C11、C++17等最新标准），早期版本也支持GCC（目前已逐步淘汰），用于将C/C++源代码编译为目标文件（.o文件）。

链接器：ld（链接器），负责将多个目标文件与库文件（静态库.a、动态库.so）链接为最终的动态链接库（.so文件）。

汇编器：as（汇编器），负责将汇编代码编译为机器指令。

二、头文件（Header Files）

提供了C/C++代码与Android系统、Java层交互的接口声明，包括：

JNI头文件：如jni.h，定义了JNI的核心数据类型（jint、jstring、jobject等）、函数接口（如FindClass、GetMethodID等），是Java与C/C++交互的基础。

Android系统头文件：如android/log.h（日志输出接口 \_\_android\_log\_print）、android/native\_window.h（原生窗口渲染接口）等，允许原生代码调用Android系统的核心功能。

标准库头文件：如stdio.h、stdlib.h等C/C++标准库头文件，确保原生代码能使用标准库的基础功能（如文件操作、内存分配、字符串处理）。

三、系统库与第三方库（Libraries）

NDK内置了一系列预编译的静态库（.a）和动态库（.so），供开发者直接链接使用，避免重复开发。

C/C++标准库：如libc（C 标准库）、libstdc++（C++标准库）、libc++（NDK推荐的C++标准库，支持C++11及以上标准）。

Android系统原生库：如liblog（日志输出库）、libz（压缩库）、libandroid（Android系统核心功能库）、libEGL/libGLESv2（图形渲染库，用于OpenGL ES开发）。

第三方开源库：部分NDK版本内置了常用开源库（如libpn 图像库、libjpeg图像库），开发者可直接链接使用。

四、构建工具（Build Tools）

负责管理编译流程、配置编译参数（如目标架构、API级别、优化级别），核心工具包括如下。

ndk-build：早期NDK开发的核心构建工具，基于Makefile语法，通过Android.mk（模块配置）和Application.mk（全局配置）文件定义编译规则，适用于简单项目。

CMake：目前Google推荐的NDK构建工具，跨平台特性好，支持复杂项目的构建管理，通过CMakeLists.txt文件配置编译规则，与Android Studio集成度更高。

Gradle插件：Android Studio中通过Android Gradle Plugin集成NDK构建能力，开发者可在build.gradle文件中配置NDK相关参数（如目标架构、CMake路径），实现构建流程自动化。

五、调试与性能分析工具

用于定位原生代码的错误、优化性能，核心工具包括：

LLDB：NDK推荐的调试器，支持断点调试、变量查看、内存查看等功能，可与Android Studio无缝集成，替代了早期的GDB调试器。

ndk-stack：崩溃日志分析工具，用于解析原生代码崩溃时生成的tombstone日志（崩溃堆栈），将内存地址映射为对应的C/C++代码行号，帮助定位崩溃原因。

perf：性能分析工具，用于采集原生代码的运行性能数据（如函数执行时间、CPU占用率），帮助开发者找到性能瓶颈。

valgrind（可选）：内存检测工具，用于检测原生代码中的内存泄漏、野指针等内存问题（NDK需单独配置支持）。

六、文档与示例代码

NDK提供了详细的技术文档（如JNI规范、API手册）和示例项目（如hello-jni、native-activity等），帮助开发者快速入门，示例项目涵盖了Java调用原生代码、原生代码调用Java方法、图形渲染等基础场景，是学习NDK开发的重要参考，这些组件相互协同，形成了从“代码编写”到“编译构建”再到“调试优化”的完整原生开发链路，确保开发者能高效地完成NDK模块的开发与集成。

## 二、环境搭建与配置

### 2.1、进行NDK开发需要准备哪些开发工具和环境？（例如：Android Studio版本要求、NDK版本选择、CMake等）

NDK开发的工具链核心围绕“代码编写-编译构建-调试运行”全流程设计，需结合Android生态的兼容性要求选择合适版本，具体工具与环境要求如下，同时说明选型背后的技术原理。

一、核心开发IDE：Android Studio

作为Google官方推荐的Android开发IDE，Android Studio对NDK开发提供了完善的集成支持（如CMake/ndk-build自动关联、LLDB调试集成、代码高亮提示等），版本选择直接影响NDK功能兼容性。

最低版本要求：建议使用Android Studio 3.0及以上版本，3.0版本是NDK集成的关键里程碑，首次实现CMake与Gradle的深度联动，支持原生代码的一键编译与调试，低于3.0的版本需手动配置构建脚本，兼容性差，已逐步淘汰。

推荐版本：Android Studio Hedgehog（2023.1.1）或更高稳定版本，可适配最新NDK版本（如r26），支持C++17及以上标准，同时修复了旧版本的构建缓存、调试链路等问题。

二、核心工具包：NDK（Native Development Kit）

NDK是原生开发的核心依赖，提供编译器、工具链、头文件等关键组件，版本选择需兼顾“项目API级别兼容性”与“功能需求”，版本选择原则如下。

匹配项目minSdkVersion：NDK每个版本对应最低支持的Android API级别（如NDK r26最低支持API 21，r25最低支持API 19），需确保NDK最低支持API≤项目minSdkVersion，否则编译后的.so文件无法在低版本设备运行。

适配功能需求：若需使用最新C++标准（如C++20）、新系统API（如Android 14原生特性），需选择较新版本NDK（r25及以上），若项目需兼容旧设备（minSdkVersion ≤ 16），需选择NDK r23及以下版本（r24起不再支持API 16及以下）。

规避不稳定版本：优先选择官方标记为“LTS（长期支持）”的版本（如r26 LTS），这类版本修复了关键bug，稳定性更高，适合商业项目，避免使用刚发布的预览版，可能存在构建或调试问题。

推荐版本：NDK r26 LTS（兼容API 21+，支持C++20，修复了大量编译与调试bug，是当前主流稳定版本）。

三、构建工具：CMake/ndk-build

用于定义原生代码的编译规则，将C/C++代码编译为.so文件，两者为互补关系，选择需结合项目复杂度。

CMake：

定位：Google当前推荐的构建工具，跨平台特性好（支持Windows/macOS/Linux），支持复杂项目构建（如多模块、第三方库集成），与Android Studio集成度最高。

版本要求：需与NDK版本兼容，Android Studio通常会捆绑适配的CMake版本（如NDK r26适配CMake 3.22+），建议使用IDE捆绑版本，避免版本不兼容导致的构建失败。

ndk-build：

定位：基于Makefile的传统构建工具，配置简单（依赖Android.mk/Application.mk），适合简单原生项目或legacy项目（旧项目迁移）。

使用场景：仅当项目需复用旧的Android.mk配置，或团队更熟悉Makefile语法时使用，新项目优先选择CMake。

四、调试工具：LLDB

用于原生代码的断点调试、变量查看、内存分析，是NDK开发的必备调试工具。

获取方式：Android Studio默认捆绑LLDB，无需单独安装，版本会随IDE或NDK更新自动适配（如Android Studio 2023.1.1捆绑LLDB 15.0）。

作用：替代早期的GDB调试器，支持C/C++代码的单步调试、断点条件设置、调用栈查看，可直接在Android Studio中与Java代码调试联动（如同时调试Java调用原生代码的链路）。

五、辅助工具（可选）

NDK Stack：用于解析原生代码崩溃日志（tombstone文件），将内存地址映射为C/C++代码行号，定位崩溃原因，随NDK默认安装。

Perf：性能分析工具，用于采集原生代码的CPU占用、函数执行时间等数据，需单独配置环境变量后使用。

文本编辑器（如VS Code）：若需单独编写C/C++代码，可搭配VS Code及C/C++插件（如Microsoft C/C++ Extension），提升代码编写效率。

六、系统环境基础要求

操作系统：支持Windows 10及以上（64位）、macOS 10.14及以上、Linux（Ubuntu 18.04及以上，64位）。

硬件要求：至少8GB内存（编译大型原生项目需16GB及以上），预留10GB以上磁盘空间（NDK安装包约2GB，解压后约6-8GB，加上项目文件和依赖库）。

### 2.2、如何在Android Studio中安装和配置NDK？

Android Studio提供了图形化的NDK安装与配置方式，无需手动下载解压，步骤清晰且兼容性更优，核心分为“安装NDK”和“项目配置NDK”两个环节，具体操作如下。

一、安装NDK（通过SDK Manager）

1、打开Android Studio，进入“Settings”（Windows：File → Settings，macOS：Android Studio → Settings）。

2、在左侧导航栏中找到“Appearance & Behavior → System Settings → Android SDK”，切换到“SDK Tools”选项卡。

3、勾选“NDK (Side by Side)”和“CMake”选项，点击版本下拉框选择需要安装的NDK版本（如26.1.10909125，即r26 LTS），CMake会自动匹配适配版本。

4、点击“Apply”或“OK”，在弹出的确认窗口中点击“OK”，Android Studio会自动下载并安装所选NDK和CMake，等待安装完成（需联网，视网络速度耗时5-30分钟）。

5、安装完成后，可在“SDK Location”中查看NDK安装路径（默认路径：Windows：C:\\Users\\用户名\\AppData\\Local\\Android\\Sdk\\ndk\\版本号，macOS/Linux：~/Library/Android/sdk/ndk/版本号）。

二、项目中配置NDK（两种核心场景）

场景一：新建项目时自动配置NDK

若创建支持NDK开发的新项目，Android Studio会自动关联已安装的NDK和CMake，无需手动配置。

1、打开Android Studio，点击“Start a new Android Studio project”。

2、在模板列表中选择“Native C++”，点击“Next”。

3、填写项目名称、包名、保存路径等信息，点击“Next”。

4、在“Cpp Standard”下拉框中选择C++标准（如C++17），勾选“Exceptions Support”（异常支持）和“Runtime Type Information Support”（运行时类型信息支持），点击“Finish”。

5、项目创建完成后，Android Studio会自动生成CMakeLists.txt（编译配置文件）和native-lib.cpp（原生代码示例），并在build.gradle中自动配置NDK和CMake路径。

场景二：现有项目手动配置NDK

若需为已存在的纯Java/Kotlin项目添加NDK支持，需手动在Gradle中配置NDK版本，步骤如下。

1、打开项目的“Module级build.gradle”文件（通常是app/build.gradle）。

2、在android闭包中添加ndkVersion和externalNativeBuild配置，指定NDK版本和CMake路径：

```java
android {
    compileSdk 34 // 项目编译SDK版本，需与NDK兼容
    defaultConfig {
        applicationId "com.example.ndkdemo"
        minSdk 21 // 需 ≤ NDK最低支持API级别（如r26最低支持21）
        targetSdk 34
        versionCode 1
        versionName "1.0"
        // 配置原生构建参数
        externalNativeBuild {
            cmake {
                // 指定C++标准
                cppFlags '-std=c++17'
                // 指定目标CPU架构（可选，默认会编译所有支持的架构）
                abiFilters 'arm64-v8a', 'armeabi-v7a'
            }
        }
    }
    // 指定NDK版本（需与安装的版本一致）
    ndkVersion "26.1.10909125"
    // 配置CMake构建脚本路径
    externalNativeBuild {
        cmake {
            path file("src/main/cpp/CMakeLists.txt") // CMakeLists.txt的相对路径
            version "3.22.1" // CMake版本，需与安装的版本一致
        }
    }
}
```

3、点击Sync Now，Gradle会自动同步NDK和CMake配置，若配置无误，同步成功，若提示“NDK not found”，需检查ndkVersion是否与安装的版本一致，或重新安装对应版本的NDK。

三、配置验证

配置完成后，可通过以下方式验证NDK是否生效。

1、在项目中创建cpp目录，新建native-lib.cpp文件，编写简单的C++函数（如返回字符串）。

2、在CMakeLists.txt中添加该文件的编译配置（如add\_library关联源文件）。

3、点击Build → Make Project，若能成功编译生成.so文件（路径：app/build/intermediates/cmake/debug/obj/对应架构/），则说明NDK配置生效。

### 2.3、如何在Windows/macOS/Linux系统上配置NDK的环境变量？

配置NDK环境变量的核心目的是：让系统在任意目录下都能直接调用NDK的工具链（如ndk-build、clang），方便手动编译原生代码或使用命令行工具（如ndk-stack），不同系统的环境变量配置方式不同，以下是详细步骤，同时说明关键配置原理。

一、前提：获取NDK安装路径

首先确定NDK的安装路径，默认路径如下（若自定义安装，需替换为实际路径）：

Windows：C:\\Users\\你的用户名\\AppData\\Local\\Android\\Sdk\\ndk\\你的NDK版本号（如26.1.10909125）

macOS：~/Library/Android/sdk/ndk/你的NDK版本号（~/表示用户根目录，即/Users/你的用户名/）

Linux：~/Android/Sdk/ndk/你的NDK版本号

验证路径正确性：进入该路径，若能看到ndk-build、toolchains、include等目录/文件，则路径正确。

二、Windows系统配置步骤（以Windows 10/11为例）

1、右键点击“此电脑” → 选择“属性” → 点击“高级系统设置” → 切换到“高级”选项卡 → 点击“环境变量”。

2、在“系统变量”区域，找到“Path”变量，点击“编辑”。

3、点击“新建”，粘贴NDK的安装路径（如C:\\Users\\ZhangSan\\AppData\\Local\\Android\\Sdk\\ndk\\26.1.10909125），点击“确定”。

4、（可选）若需使用ndk-build等工具，可再新建一个“NDK\_ROOT”系统变量，变量值为NDK安装路径，后续可在脚本中通过%NDK\_ROOT%引用路径，点击“确定”保存。

5、关闭所有已打开的命令行窗口（环境变量配置需重启命令行生效），打开新的命令提示符（CMD）或PowerShell。

6、验证配置：输入ndk-build --version或clang --version，若能输出对应的版本信息，则配置成功，若提示“不是内部或外部命令”，需检查路径是否正确，或重新配置环境变量。

三、macOS系统配置步骤

macOS的环境变量配置分为“当前用户生效”和“全局生效”，推荐“当前用户生效”（无需管理员权限），步骤如下。

1、打开终端（Terminal）。

2、判断终端使用的shell类型：输入echo $SHELL，若输出“/bin/zsh”（macOS 10.15及以上默认），则编辑~/.zshrc文件，若输出“/bin/bash”，则编辑~/.bash\_profile文件。

3、编辑配置文件：输入open -e ~/.zshrc（zsh）或open -e ~/.bash\_profile（bash），会用文本编辑器打开该文件。

4、在文件末尾添加以下内容（替换为实际NDK路径）：

```bash
# 配置NDK环境变量
export NDK_ROOT=~/Library/Android/sdk/ndk/26.1.10909125
export PATH=$PATH:$NDK_ROOT
```

5、保存文件并关闭文本编辑器，返回终端，输入source ~/.zshrc（zsh）或source ~/.bash\_profile（bash），使配置立即生效（无需重启终端）。

6、验证配置：输入ndk-build --version 或 clang --version，若输出版本信息，则配置成功。

四、Linux系统配置步骤（以Ubuntu为例）

与macOS类似，推荐配置当前用户的环境变量，步骤如下。

1、打开终端。

2、编辑.bashrc文件（Ubuntu默认shell为bash）：输入nano ~/.bashrc（使用nano编辑器，也可使用vim）。

3、在文件末尾添加以下内容（替换为实际NDK路径）：

```bash
# 配置NDK环境变量
export NDK_ROOT=~/Android/Sdk/ndk/26.1.10909125
export PATH=$PATH:$NDK_ROOT
```

4、按Ctrl+O保存文件，按Enter确认，按Ctrl+X退出nano编辑器。

5、输入source ~/.bashrc，使配置立即生效。

6、验证配置：输入ndk-build --version或clang --version，若输出版本信息，则配置成功。

五、关键注意事项

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/03-100001456.png)

### 2.4、如何创建一个支持NDK开发的Android项目？

创建支持NDK开发的项目核心是选择正确的模板、配置C++标准及原生构建参数，Android Studio提供了“Native C++”模板，可一键生成包含JNI交互、CMake配置的基础项目，步骤如下，同时解析项目结构与核心配置文件的作用：

一、新建项目步骤

1、打开Android Studio，点击“Start a new Android Studio project”（若已打开项目，点击File → New → New Project）。

2、在“Select a Project Template”页面，选择“Native C++”模板（位于“Phone and Tablet”分类下），点击“Next”。

3、项目基础信息配置：

Name：项目名称（如NDKDemo）。

Package name：应用包名（如com.example.ndkdemo），需符合Java包名规范。

Save location：项目保存路径，建议路径无空格和中文。

Language：选择Java或Kotlin（上层代码语言，不影响原生代码），推荐Kotlin。

Minimum SDK：选择项目最低支持的Android版本（如API 21，需与NDK最低支持API匹配），点击“Next”。

4、原生代码配置（关键步骤）：

Cpp Standard：选择C++标准，推荐“C++17”（兼容性与功能兼顾），若需兼容旧NDK版本，可选择“C++11”。

Exceptions Support：勾选（启用C++异常机制，避免原生代码抛出异常时崩溃）。

Runtime Type Information Support：勾选（启用运行时类型信息，支持dynamic\_cast等C++特性）。

其他选项默认即可，点击“Finish”。

5、等待项目同步完成：Android Studio会自动下载依赖、配置CMake和NDK，同步成功后，项目结构自动生成。

二、项目核心结构解析（重点关注原生相关目录/文件）

```bash
NDKDemo/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── cpp/                # 原生代码目录（核心）
│   │   │   │   ├── CMakeLists.txt  # CMake编译配置文件（核心）
│   │   │   │   └── native-lib.cpp  # 原生代码示例（C++）
│   │   │   ├── java/               # 上层Java/Kotlin代码目录
│   │   │   │   └── com/example/ndkdemo/
│   │   │   │       └── MainActivity.kt  # 调用原生方法的Activity
│   │   │   └── AndroidManifest.xml # 应用配置文件
│   └── build.gradle                # Module级Gradle配置（含NDK/CMake配置）
└── build.gradle                    # Project级Gradle配置
```

三、核心文件作用与关键代码解析

1、native-lib.cpp（原生代码示例）

定义了供Java/Kotlin调用的原生函数，核心是JNI函数签名格式，代码如下。

```cpp
#include <jni.h>
#include <string>

// JNI函数签名格式：Java_包名_类名_方法名（包名中的.替换为_，类名含路径）
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_stringFromJNI(
        JNIEnv* env,
        jobject /* this */) {
    std::string hello = "Hello from C++";
    // 将C++字符串转换为jstring，返回给Java层
    return env->NewStringUTF(hello.c_str());
}
```

关键说明：extern "C" 用于指定C语言编译规则，避免C++名称修饰导致Java层无法找到该函数，JNIEnv\*是JNI环境指针，提供了Java与C++交互的核心接口，jobject是调用该方法的Java对象（此处为MainActivity实例）。

2、CMakeLists.txt（编译配置文件）

定义了原生代码的编译规则，核心是指定源文件、生成库名称、链接依赖等，代码如下。

```perl
# 指定CMake最低版本
cmake_minimum_required(VERSION 3.22.1)
# 定义项目名称（可自定义）
project("ndkdemo")
# 添加原生库：add_library(库名称 库类型 源文件路径)
# SHARED表示生成动态库（.so文件），STATIC表示静态库（.a文件）
add_library(
        ndkdemo
        SHARED
        native-lib.cpp)
# 查找系统库（此处查找日志库，用于原生代码输出日志）
find_library(
        log-lib
        log)
# 链接库：将生成的原生库与系统库/第三方库链接
target_link_libraries(
        ndkdemo
        ${log-lib})
```

3、MainActivity.kt（上层调用原生方法）

声明native方法，加载原生库，调用原生函数并显示结果，代码如下。

```kotlin
package com.example.ndkdemo

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.widget.TextView
class MainActivity : AppCompatActivity() {
    // 加载原生库（库名称与CMakeLists.txt中定义的一致，即"ndkdemo"）
    init {
        System.loadLibrary("ndkdemo")
    }
    // 声明native方法（方法名与C++中JNI函数签名的方法名一致）
    external fun stringFromJNI(): String
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        // 调用native方法，获取C++返回的字符串并显示
        val tv: TextView = findViewById(R.id.sample_text)
        tv.text = stringFromJNI()
    }
}
```

四、运行项目验证

1、连接Android设备或启动模拟器（需确保设备/模拟器的Android版本 ≥ 项目minSdkVersion）。

2、点击Android Studio的“Run”按钮，等待项目编译并安装到设备上。

3、运行成功后，界面会显示“Hello from C++”，说明Java/Kotlin成功调用了C++原生函数，NDK项目创建与配置生效。

### 2.6、如何在现有Android项目中集成NDK模块？

现有Android项目（纯Java/Kotlin）集成NDK模块，核心是“添加原生代码目录与文件”“配置CMake/ndk-build编译规则”“在Gradle中关联原生构建”“实现Java与原生代码的JNI交互”，根据需求不同分为“集成自定义原生代码”和“集成预编译的.so库”两种场景，以下分别详解实操步骤与原理。

场景一：集成自定义原生代码（从零编写C/C++代码）

适用于需要开发新的原生功能（如自定义加密算法、高性能计算模块），步骤如下。

步骤一：创建原生代码目录与文件

1、在项目的app/src/main目录下，右键点击 → New → Directory，创建名为“cpp”的目录（用于存放C/C++代码）。

2、右键点击cpp目录 → New → C/C++ Source File，创建原生代码文件（如native-lib.cpp），选择“C++”类型，点击“OK”。

3、在native-lib.cpp中编写基础JNI函数（如返回字符串），确保函数签名格式正确。

步骤二：创建并配置CMakeLists.txt

1、右键点击cpp目录 → New → File，创建名为“CMakeLists.txt”的文件。

2、在CMakeLists.txt中编写编译配置，核心是指定源文件、生成库名称、链接依赖，关键配置如下：

```perl
cmake_minimum_required(VERSION 3.22.1)
project("customndk")
# 添加原生库，关联native-lib.cpp
add_library(
        customndk  # 库名称，后续加载时需使用
        SHARED
        native-lib.cpp)
# 链接日志库（可选，用于原生代码输出日志）
find_library(
        log-lib
        log)
target_link_libraries(
        customndk
        ${log-lib})
```

步骤三：在Gradle中配置原生构建

1、打开app/build.gradle（Module级），在android闭包中添加ndkVersion和externalNativeBuild配置，关联CMake：

```java
android {
    compileSdk 34
    defaultConfig {
        applicationId "com.example.existingproject"
        minSdk 21
        targetSdk 34
        versionCode 1
        versionName "1.0"
        // 配置原生构建参数
        externalNativeBuild {
            cmake {
                cppFlags '-std=c++17' // 指定C++标准
                abiFilters 'arm64-v8a', 'armeabi-v7a' // 目标CPU架构
            }
        }
    }
    // 指定NDK版本（需与安装的版本一致）
    ndkVersion "26.1.10909125"
    // 关联CMakeLists.txt路径
    externalNativeBuild {
        cmake {
            path file("src/main/cpp/CMakeLists.txt")
            version "3.22.1"
        }
    }
}
```

2、点击Sync Now，Gradle同步完成后，原生模块与项目成功关联。

步骤四：实现Java/Kotlin与原生代码的交互

1、在Java/Kotlin类中（如MainActivity），声明native方法并加载原生库

```kotlin
package com.example.existingproject

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.widget.TextView
class MainActivity : AppCompatActivity() {
    // 加载原生库（名称与CMakeLists.txt中定义的customndk一致）
    init {
        System.loadLibrary("customndk")
    }
    // 声明native方法（方法名与C++中JNI函数签名一致）
    external fun getNativeString(): String
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        // 调用native方法并显示结果
        val tv: TextView = findViewById(R.id.tv_result)
        tv.text = getNativeString()
    }
}
```

2、同步项目后，点击Build → Make Project，编译生成.so文件（路径：app/build/intermediates/cmake/debug/obj/）。

3、运行项目，若能正常显示原生代码返回的字符串，说明集成成功。

场景二：集成预编译的.so库（复用现有原生库）

适用于需要集成第三方原生库（如OpenCV、FFmpeg）或复用已编译好的.so文件，步骤如下。

步骤一：创建存放.so库的目录

1、在app/src/main目录下，创建“jniLibs”目录（Android Studio默认的原生库存放目录，无需额外配置路径）。

2、 在jniLibs目录下，按CPU架构创建子目录（如arm64-v8a、armeabi-v7a），将对应的.so文件放入对应架构目录，目录结构如下：

```bash
jniLibs/
├── arm64-v8a/
│   └── libthirdparty.so  # 适配arm64-v8a架构的第三方库
└── armeabi-v7a/
    └── libthirdparty.so  # 适配armeabi-v7a架构的第三方库
```

3、注意：.so库的名称必须以“lib”开头（如libthirdparty.so），后续加载时使用“thirdparty”作为库名称。

步骤二：在Gradle中配置.so库的架构支持

1、打开app/build.gradle，在defaultConfig的externalNativeBuild → cmake中，指定与.so库对应的abiFilters（避免编译不必要的架构，减少APK体积）：

```javascript
defaultConfig {
    // ... 其他配置
    externalNativeBuild {
        cmake {
            cppFlags '-std=c++17'
            abiFilters 'arm64-v8a', 'armeabi-v7a' // 与jniLibs中的架构一致
        }
    }
}
```

2、（可选）若jniLibs目录位置自定义（非默认路径），需在android闭包中配置sourceSets：

```javascript
android {
    // ... 其他配置
    sourceSets {
        main {
            // 指定自定义jniLibs路径（如src/main/libs）
            jniLibs.srcDirs = ['src/main/libs']
        }
    }
}
```

3、点击Sync Now，同步Gradle配置。

步骤三：调用预编译.so库中的方法

1、获取.so库中导出的JNI函数签名（需参考第三方库的文档，或通过nm工具解析.so库获取，如nm -D libthirdparty.so）。

2、在Java/Kotlin类中，按函数签名声明native方法并加载.so库：

```kotlin
class MainActivity : AppCompatActivity() {
    // 加载预编译的第三方.so库（名称为thirdparty，对应libthirdparty.so）
    init {
        System.loadLibrary("thirdparty")
    }
    // 声明第三方库中的native方法（函数名需与.so库中的JNI签名一致）
    external fun thirdPartyFunc(param: String): String
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        // 调用第三方库的native方法
        val result = thirdPartyFunc("test param")
        findViewById<TextView>(R.id.tv_result).text = result
    }
}
```

3、运行项目，若能正常调用方法并获取结果，说明预编译.so库集成成功。

关键注意事项：

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/04-100001460.png)

## 三、JNI（Java Native Interface）基础

### 3.1、什么是JNI？它在NDK开发中扮演什么角色？

一、JNI的定义

JNI全称Java Native Interface，即Java原生接口，它是Java虚拟机（JVM/ART）提供的一套编程规范（而非具体实现），核心目的是实现Java代码与其他“原生语言”（如C、C++、汇编）之间的双向通信，既允许Java代码调用原生语言编写的函数，也支持原生代码调用 Java代码中的方法、访问Java对象的字段，甚至创建Java对象，从技术本质来看，JNI是一套“中间协议”：它屏蔽了不同原生语言的语法差异，为Java层与原生层提供了统一的交互接口（如数据类型映射、函数调用规范），让运行在ART虚拟机中的Java代码能安全地与直接运行在CPU上的原生代码协同工作。

二、JNI在NDK开发中的核心角色

NDK开发的核心是“用C/C++编写原生模块并集成到Android应用”，而JNI是实现这一目标的“必经桥梁”，具体扮演以下4个关键角色。

跨语言交互媒介：这是JNI最核心的作用，在NDK项目中，上层Java/Kotlin代码（如UI交互、业务逻辑）需要通过JNI调用C/C++原生代码（如音视频编解码、加密算法），同时，原生代码也需通过JNI调用Android系统的Java API（如日志输出、UI更新、权限申请），两者通过JNI完成数据传递与函数调用。

数据类型转换适配器：Java与C/C++的数据类型存在本质差异（如Java的String是对象，C的char\*是字符指针，Java的int固定32位，C的int长度随系统变化），JNI定义了一套统一的“中间数据类型”（如 jstring、jint），并提供了对应的转换接口（如NewStringUTF、GetStringUTFChars），实现Java类型与原生类型的安全转换，避免数据错乱。

原生代码访问Java生态的入口：C/C++原生代码本身无法直接访问Android系统的Java层资源（如Activity、Context、系统服务），而通过JNI提供的接口（如FindClass查找Java类、GetMethodID获取Java方法、GetFieldID获取Java字段），原生代码可直接操作Java对象，复用Android系统的Java层能力，无需重复开发底层逻辑。

交互安全与生命周期管理者：JNI规范定义了原生代码访问Java资源的规则（如引用类型的创建与释放），避免因原生代码非法访问或内存泄漏导致ART虚拟机崩溃，例如，JNI通过“局部引用”“全局引用”机制管理Java对象的生命周期，确保原生代码使用的Java对象在合适的时机被GC回收，同时防止过早回收导致的野指针问题。

核心总结：NDK提供了原生开发的工具链（编译器、库等），而JNI提供了原生代码与Java代码的交互规范，没有JNI，NDK开发的原生模块无法与Android应用的上层代码协同工作，也就无法集成到应用中。

JNI图解：

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/05-100001412.other)

### 3.2、JNI的核心数据类型有哪些？（例如：基本类型jboolean, jint等，引用类型jobject, jclass等）

JNI的数据类型是Java类型与C/C++类型的“中间映射”，核心分为两大类：基本数据类型（值传递，无需内存管理）和引用数据类型（引用传递，需遵循JNI引用规则），各类类型的映射关系、含义及使用场景如下。

基本数据类型：

JNI基本类型直接对应Java的基本类型，采用“值传递”方式（传递的是数据本身，而非引用），无需手动管理内存，其命名规则为“j”+Java基本类型名（首字母大写），具体映射关系如下表。

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/06-100001414.png)

关键特性：JNI基本类型的字节数是固定的，与底层操作系统无关（如jint始终4字节，jlong始终8字节），这保证了跨平台兼容性，无论Android设备是32位还是64位，Java与C/C++之间的数据传递都不会因类型长度差异导致错乱。

引用数据类型：

JNI引用类型对应Java的引用类型（对象、数组等），采用“引用传递”方式（传递的是对象的引用地址，而非对象本身），所有引用类型最终都继承自最顶层的jobject，其核心作用是让原生代码安全地访问Java对象，同时由JNI管理引用的生命周期，避免内存泄漏，具体分类及含义如下。

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/07-100001415.png)

注意：原生代码不能直接修改JNI引用类型指向的Java对象（如直接操作jstring的内存），必须通过JNI提供的官方接口进行操作，这是JNI规范的要求，也是避免破坏ART虚拟机内存结构的关键。

### 3.3、如何编写一个简单的JNI函数签名？（例如：Java\_com\_example\_ndkdemo\_MainActivity\_stringFromJNI）

JNI函数签名是Java层native方法与C/C++原生函数的“绑定标识”，只有签名完全匹配，Java层才能正确找到并调用对应的原生函数，JNI函数签名分为两部分：函数名格式和参数与返回值类型标识，其中“简单函数签名”通常指函数名格式的编写（参数与返回值类型标识在复杂场景中补充），以下详解编写规则、原理及示例。

一、核心规则：JNI函数名格式

JNI函数名的核心作用是“唯一标识Java层的native方法”，其格式严格遵循相关规范：Java\_<包名>\_<类名>\_<方法名>

Java\_：固定前缀，用于告诉ART虚拟机“该函数是JNI函数，供Java层调用”。

<包名>：Java层native方法所在类的完整包名，包名中的“.”需替换为“\_”，若包名中包含下划线“\_”，需用“\_1”代替（避免与分隔符冲突）。

<类名>：Java层native方法所在的类名（含内部类，内部类用“\_”与外部类分隔，如Outer\_Inner）。

<方法名>：Java层声明的native方法名，若方法名中包含下划线“\_”，同样用“\_1”代替。

二、必选参数：JNIEnv\*与jobject/jclass

所有JNI函数的前两个参数是固定的（由ART虚拟机在调用时自动传入），用于提供JNI环境和Java层调用上下文，具体如下。

JNIEnv\*：JNI环境指针，是JNI接口的核心入口，通过它可调用所有JNI提供的接口（如创建Java对象、转换数据类型、访问Java字段/方法），其本质是一个指向函数表的指针，不同Android版本的函数表可能存在差异，但使用方式一致。

jobject或jclass：

若native方法是实例方法（非 static）：第二个参数为jobject，代表调用该方法的Java对象实例（如MainActivity的实例）。

若native方法是静态方法（static）：第二个参数为jclass，代表native方法所在的Java类的Class对象（如MainActivity.class）。

三、简单JNI函数签名编写示例

结合实际场景，分“实例方法”和“静态方法”演示完整的签名编写过程：

示例一：实例native方法的JNI函数签名

步骤一：Java层声明native方法（包名：com.example.ndkdemo，类名：MainActivity，实例方法名：stringFromJNI，无参数，返回 String）：

```java
package com.example.ndkdemo;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
public class MainActivity extends AppCompatActivity {
   // 加载原生库
   static {
       System.loadLibrary("ndkdemo");
   }
   // 实例 native 方法
   public native String stringFromJNI();
   @Override
   protected void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);
   }
}
```

步骤二：编写对应的JNI函数签名（C++）：

包名：com\_example\_ndkdemo（将“.”替换为“\_”）。

类名：MainActivity。

方法名：stringFromJNI。

参数：JNIEnv\* env（固定）、jobject thiz（实例方法，代表MainActivity 实例）。

返回值：jstring（对应Java的String）。

完整JNI函数代码：

```cpp
#include <jni.h>
#include <string>

// extern "C"：关键！避免 C++ 名称修饰导致 Java 层找不到函数
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_stringFromJNI(
       JNIEnv* env,
       jobject thiz) { // thiz 对应 MainActivity 实例
   std::string hello = "Hello from C++";
   // 通过 JNI 接口将 C++ string 转换为 jstring 返回给 Java 层
   return env->NewStringUTF(hello.c_str());
}
```

示例二：静态native方法的JNI函数签名

步骤一：Java层声明静态native方法（包名：com.example.ndkdemo，类名：MainActivity，静态方法名：staticAdd，参数：int a、int b，返回 int）：

```java
// 静态 native 方法
public static native int staticAdd(int a, int b);
```

步骤二：编写对应的JNI函数签名（C++）：

函数名：Java\_com\_example\_ndkdemo\_MainActivity\_staticAdd。

参数：JNIEnv\* env（固定）、jclass clazz（静态方法，代表MainActivity.class）、jint a（对应Java的int）、jint b（对应Java的int）。

返回值：jint（对应 Java 的 int）。

完整JNI函数代码：

```kotlin
extern "C" JNIEXPORT jint JNICALL
Java_com_example_ndkdemo_MainActivity_staticAdd(
       JNIEnv* env,
       jclass clazz, // clazz对应MainActivity.class
       jint a,
       jint b) {
   return a + b; // 直接返回计算结果（jint与int可直接转换）
}
```

四、关键注意事项

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/08-100001457.png)

### 3.4、如何在Java代码中声明native方法，并加载对应的本地库（.so 文件）？

在Java层使用NDK开发的原生模块，核心两步是“声明native方法”（定义调用接口）和“加载本地库（.so 文件）”（将原生模块引入应用），这两步是Java层与原生层交互的“前置准备”，必须遵循规范，否则会抛出UnsatisfiedLinkError（找不到native方法或库），以下详解具体步骤、原理及注意事项。

第一步：声明native方法

native方法是Java层定义的“抽象接口”，用于声明“该方法的实现由原生代码（C/C++）提供”，声明规则如下：

```css
// 语法格式
[访问修饰符] native [返回值类型] [方法名]([参数列表]);
```

native：固定关键字，标记该方法为原生方法，无Java实现（无需写方法体，直接用“;”结束）。

访问修饰符：支持public、private、protected、默认（包访问权限），根据业务需求选择，若仅在当前类调用，用private，若需对外暴露，用public。

返回值类型/参数列表：需与对应的JNI函数的返回值类型、参数类型匹配（如Java的int对应JNI的jint，Java的String对应JNI的jstring），否则会导致交互异常。

声明示例：

```java
package com.example.ndkdemo;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
public class MainActivity extends AppCompatActivity {
   // 1. 实例 native 方法（无参数，返回 String）
   public native String stringFromJNI();
   // 2. 静态 native 方法（参数 int a、int b，返回 int）
   public static native int staticAdd(int a, int b);
   // 3. 私有 native 方法（参数 String，返回 String）
   private native String privateNativeFunc(String input);
   @Override
   protected void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);
       // 直接调用 native 方法（如同调用普通 Java 方法）
       String result1 = stringFromJNI();
       int result2 = staticAdd(10, 20);
       String result3 = privateNativeFunc("test");
   }
}
```

第二步：加载本地库（.so 文件）

native方法的实现位于编译后的本地库（.so 文件，动态链接库）中，因此必须在调用native方法前，将.so库加载到应用进程中，加载方式有两种：System.loadLibrary()（推荐）和System.load()，具体使用及原理如下：

方式一：System.loadLibrary()（推荐）

通过“库名”加载库，无需指定库的完整路径（Android系统会自动在默认路径下查找库文件），步骤如下。

确定库名：.so库的文件名格式为lib<库名>.so（如 libndkdemo.so），加载时只需传入“库名”（即ndkdemo，去掉lib前缀和.so后缀）。

选择加载时机：建议在static静态代码块中加载，静态代码块在类加载时执行，且仅执行一次，能确保在调用native方法前库已加载完成，避免重复加载。

编写加载代码：

```java
package com.example.ndkdemo;

public class MainActivity extends AppCompatActivity {
   // 静态代码块加载本地库（推荐）
   static {
       // 加载 libndkdemo.so 库，传入库名 "ndkdemo"
       System.loadLibrary("ndkdemo");
   }
   // 声明 native 方法（略）
   // ...
}
```

原理：Android系统会自动在以下路径查找 .so库：

1、应用安装后的/data/app/<包名>/lib/<架构>/ 目录（NDK编译后会自动将.so库打包到APK中，安装时解压到该路径）。

2、系统默认库路径（如 /system/lib/），但不推荐将应用库放在此处（需系统权限）。

方式二：System.load()（不推荐，适用于自定义库路径）

通过“库的完整路径”加载库，需手动指定.so文件的绝对路径（如/sdcard/libndkdemo.so），适用于库文件不在默认路径的场景（如动态下载的.so库），示例：

```javascript
static {
   // 加载 /sdcard 目录下的 libndkdemo.so 库（需申请存储权限）
   System.load("/sdcard/libndkdemo.so");
}
```

注意：该方式需申请对应路径的访问权限（如读写外部存储），且路径容易因设备差异导致错误，非特殊需求不推荐使用。

关键注意事项：

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/09-100001458.png)

### 3.5、JNI中的引用类型（局部引用、全局引用、弱全局引用）是什么？它们的区别和使用场景是什么？

JNI中的引用类型（局部、全局、弱全局）是用于管理Java对象生命周期的核心机制，原生代码通过引用访问Java对象时，ART虚拟机会通过引用计数判断对象是否可被GC回收，不同引用类型的生命周期、创建/释放方式不同，适用场景也不同，若使用不当会导致内存泄漏或野指针问题，以下详解三种引用的定义、区别及使用场景。

一、局部引用（Local Reference）

定义：局部引用是最常用的JNI引用类型，用于在“单个JNI函数调用期间”临时访问Java对象，其生命周期与当前JNI函数的调用周期绑定：当JNI函数执行完成并返回Java层后，ART虚拟机会自动释放该引用，对应的Java对象可被GC回收（若没有其他强引用）。

创建方式：

局部引用无需手动调用创建函数，通过以下场景自动创建：

1、JNI函数的参数（如jobject thiz、jclass clazz、jstring参数等）。

2、调用JNI接口返回的引用类型（如NewStringUTF返回jstring、FindClass返回jclass、GetObjectField返回jobject等）。

示例（自动创建局部引用）：

```java
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_stringFromJNI(
       JNIEnv* env,
       jobject thiz) { // thiz是局部引用（自动创建）
   // env->FindClass 返回的 jclass 是局部引用（自动创建）
   jclass stringClass = env->FindClass("java/lang/String");
   // env->NewStringUTF 返回的 jstring 是局部引用（自动创建）
   jstring result = env->NewStringUTF("Hello from C++");
   return result;
}
```

手动释放（可选，推荐在大对象场景使用）：

虽然局部引用会自动释放，但如果JNI函数中创建了大量局部引用（如循环创建jstring）或引用了占用内存较大的Java对象（如Bitmap），可能导致函数执行期间内存占用过高，此时可通过DeleteLocalRef手动释放局部引用，提前回收内存：

```cs
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_largeLocalRefDemo(
       JNIEnv* env,
       jobject thiz) {
   for (int i = 0; i < 10000; i++) {
       jstring tempStr = env->NewStringUTF("temp string"); // 局部引用
       // 使用 tempStr 完成操作后，手动释放
       env->DeleteLocalRef(tempStr);
   }
}
```

使用场景：仅在当前JNI函数内部临时访问Java对象的场景，如：

1、接收Java层传入的参数（如jstring、jarray）并处理。

2、在JNI函数内部创建Java对象（如jstring、jobject）并返回给Java层。

3、临时访问Java类的字段/方法（如通过FindClass获取jclass，使用后自动释放）。

二、全局引用（Global Reference）

定义：全局引用用于在“多个JNI函数调用之间”长期访问Java对象，其生命周期不受JNI函数调用周期的限制，只有手动调用释放函数，全局引用才会被释放，对应的Java对象才能被GC回收。

核心作用：跨JNI函数保存Java对象（如缓存全局的Context、单例对象），避免每次调用JNI函数都重新获取对象，提升效率。

创建与释放方式：

创建：通过NewGlobalRef函数，将“局部引用”转换为全局引用（不能直接创建全局引用，必须基于局部引用）。

释放：通过DeleteGlobalRef函数手动释放，否则会导致内存泄漏（全局引用会强引用Java对象，使其无法被GC回收）。

示例（缓存全局 Context）：

```cpp
#include <jni.h>
// 全局变量：保存全局引用（跨JNI函数访问）
jobject g_global_context = nullptr;

// 初始化全局引用（Java 层调用该方法传入 Context）
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_initGlobalContext(
       JNIEnv* env,
       jobject thiz,
       jobject context) { // context是局部引用
   // 先释放旧的全局引用（避免重复创建导致内存泄漏）
   if (g_global_context != nullptr) {
       env->DeleteGlobalRef(g_global_context);
       g_global_context = nullptr;
   }
   // 将局部引用context转换为全局引用
   g_global_context = env->NewGlobalRef(context);
}

// 其他JNI函数：使用全局引用g_global_context
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_useGlobalContext(
       JNIEnv* env,
       jobject thiz) {
   if (g_global_context != nullptr) {
       // 通过全局引用访问 Context 的方法/字段（如获取应用包名）
       jclass contextClass = env->GetObjectClass(g_global_context);
       jmethodID getPackageNameMethod = env->GetMethodID(contextClass, "getPackageName", "()Ljava/lang/String;");
       jstring packageName = (jstring)env->CallObjectMethod(g_global_context, getPackageNameMethod);
       // 处理 packageName...
       env->DeleteLocalRef(contextClass);
       env->DeleteLocalRef(packageName);
   }
}

// 释放全局引用（Java层在退出时调用）
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_releaseGlobalContext(
       JNIEnv* env,
       jobject thiz) {
   if (g_global_context != nullptr) {
       env->DeleteGlobalRef(g_global_context);
       g_global_context = nullptr;
   }
}
```

使用场景：

需要跨多个JNI函数长期访问Java对象的场景，如：

1、缓存全局的Context、Application实例（用于在原生代码中访问Android系统服务）。

2、保存跨函数复用的Java单例对象（如配置管理器、数据缓存对象）。

3、原生线程中访问Java对象（原生线程不是由Java线程创建，无法自动获取JNI环境，需通过全局引用关联Java对象）。

三、弱全局引用（Weak Global Reference）

定义：弱全局引用是一种“弱引用”类型，用于在“多个JNI函数之间”访问Java对象，但不会阻止该Java对象被GC回收，其核心特点是：当Java对象仅被弱全局引用引用时，ART虚拟机会正常回收该对象，在使用弱全局引用前，需先检查对象是否已被回收。

核心作用：缓存Java对象以提升效率，同时避免因强引用导致的内存泄漏（如缓存频繁使用但非必需的对象）。

创建与释放方式：

创建：通过NewWeakGlobalRef函数，将“局部引用”转换为弱全局引用。

释放：通过DeleteWeakGlobalRef函数手动释放（虽然弱引用不阻止GC，但手动释放可减少内存占用）。

检查有效性：通过IsSameObject函数检查弱全局引用对应的Java对象是否已被回收（若返回JNI\_TRUE，说明对象已回收）。

示例（缓存弱全局引用的 Bitmap 对象）：

```cpp
#include <jni.h>
// 弱全局引用：缓存 Bitmap 对象（不阻止 GC 回收）
jweak g_weak_bitmap = nullptr;

// 初始化弱全局引用
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_initWeakBitmap(
       JNIEnv* env,
       jobject thiz,
       jobject bitmap) { // bitmap 是局部引用
   if (g_weak_bitmap != nullptr) {
       env->DeleteWeakGlobalRef(g_weak_bitmap);
       g_weak_bitmap = nullptr;
   }
   // 将局部引用 bitmap 转换为弱全局引用
   g_weak_bitmap = env->NewWeakGlobalRef(bitmap);
}
// 使用弱全局引用
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_useWeakBitmap(
       JNIEnv* env,
       jobject thiz) {
   if (g_weak_bitmap == nullptr) {
       return;
   }
   // 检查弱全局引用对应的对象是否已被 GC 回收
   jobject bitmap = env->NewLocalRef(g_weak_bitmap);
   if (bitmap == nullptr) {
       // 对象已回收，重新创建或提示
       return;
   }
   // 操作 bitmap 对象...
   // 释放局部引用
   env->DeleteLocalRef(bitmap);
}
// 释放弱全局引用
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_releaseWeakBitmap(
       JNIEnv* env,
       jobject thiz) {
   if (g_weak_bitmap != nullptr) {
       env->DeleteWeakGlobalRef(g_weak_bitmap);
       g_weak_bitmap = nullptr;
   }
}
```

使用场景：

需要缓存Java对象以提升效率，但又不希望阻止对象被GC回收的场景，如：

1、缓存频繁使用但非必需的大对象（如Bitmap、大尺寸数组），避免内存泄漏。

2、实现对象缓存池（当内存紧张时，GC可回收缓存对象，释放内存）。

3、跨函数访问Java对象，但该对象可能被Java层主动回收的场景（如用户手动销毁的视图对象）。

三种引用类型的核心区别（表格总结）：

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/10-100001419.png)

### 3.6、JNI基础总结

JNI（Java Native Interface）是Android NDK开发的核心桥梁，贯穿Java/Kotlin上层代码与C/C++原生代码的交互全流程，理解JNI的基础概念、数据类型、函数签名规则及引用机制，是实现跨语言通信、避免内存泄漏与交互异常的关键。

## 四、NDK开发实践

### 4.1、如何编写一个简单的NDK程序，实现Java调用C/C++函数，并返回一个字符串？

核心思路：通过“Java层声明native接口→C/C++实现JNI函数→编译生成.so库→Java加载库并调用”的流程，完成跨语言通信，核心是保证JNI函数签名与Java native方法完全匹配，同时通过JNI接口实现字符串类型转换。

一、前置条件：确认NDK环境已配置

已完成Android Studio中NDK与CMake的安装，确保项目build.gradle中已配置ndkVersion和externalNativeBuild。

二、完整实操步骤

步骤一：创建支持NDK的项目（或在现有项目中添加）

新建项目时选择“Native C++”模板（自动生成CMake配置和cpp目录），现有项目需手动创建cpp目录和CMakeLists.txt。

步骤二：Java层声明native方法并加载.so库

在Activity或工具类中，用native关键字声明接口，通过静态代码块加载编译后的.so库（库名与CMakeLists.txt中定义一致）：

```java
package com.example.ndkpractice;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
import android.widget.TextView;
public class MainActivity extends AppCompatActivity {
   // 1. 静态代码块加载.so库（库名：ndkpractice，对应libndkpractice.so）
   static {
       System.loadLibrary("ndkpractice");
   }
   // 2. 声明native方法：无参数，返回String
   public native String getHelloFromCpp();
   @Override
   protected void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);
       // 3. 调用native方法，获取C/C++返回的字符串并显示
       TextView tvResult = findViewById(R.id.tv_result);
       tvResult.setText(getHelloFromCpp());
   }
}
```

步骤三：C/C++层实现JNI函数

在cpp目录下的native-lib.cpp（或自定义文件名）中，按JNI函数签名规则实现对应函数，通过NewStringUTF将C字符串转换为jstring返回：

```cpp
#include <jni.h>
#include <string>
// JNI函数签名：Java_包名_类名_方法名

// extern "C"：避免C++名称修饰，确保Java层能找到该函数
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkpractice_MainActivity_getHelloFromCpp(
       JNIEnv* env,        // JNI环境指针（核心交互入口）
       jobject thiz) {     // 调用该方法的Java对象实例（MainActivity实例）

   // C++字符串
   std::string hello = "Hello from C++! This is a simple NDK program.";

   // 通过JNI接口将C++ string转换为jstring（返回给Java层）
   // NewStringUTF：将UTF-8编码的C字符串转换为Java的String
   return env->NewStringUTF(hello.c_str());
}
```

步骤四：配置CMakeLists.txt

指定编译规则，关联C/C++源文件，生成动态库：

```perl
# 指定CMake最低版本（需与Android Studio兼容）
cmake_minimum_required(VERSION 3.22.1)
# 项目名称（可自定义）
project("ndkpractice")
# 添加动态库：库名（ndkpractice）、类型（SHARED动态库）、源文件路径
add_library(
       ndkpractice
       SHARED
       native-lib.cpp)  # 对应上述C++文件
# 查找Android系统日志库（可选，用于原生代码打印日志）
find_library(
       log-lib
       log)
# 链接库：将生成的动态库与系统库关联
target_link_libraries(
       ndkpractice
       ${log-lib})
```

步骤五：编译运行验证

1、连接Android设备或启动模拟器（系统版本≥项目minSdkVersion，如API 21）。

2、点击Android Studio的“Run”按钮，等待编译并安装应用。

3、运行成功后，界面会显示C/C++返回的字符串，说明Java调用C/C++成功。

三、核心原理说明

JNIEnv\*：是JNI环境的指针，封装了所有与Java交互的接口（如字符串转换、对象操作），每个JNI函数的第一个参数均为该指针。

jobject thiz：对应Java层调用该方法的对象实例（实例方法），若为静态native方法，此处为jclass clazz（对应Java类的Class对象）。

NewStringUTF：JNI提供的字符串转换接口，将UTF-8编码的C/C++字符串转换为Java的String对象，是C/C++向Java传递字符串的核心接口。

### 4.2、如何在JNI中处理Java字符串（jstring），包括将其转换为C字符串（char\*）和反之？

Java的String（jstring）与C/C++的char\*编码格式、内存管理机制不同（Java String是UTF-16编码，C char\*通常是UTF-8编码），需通过JNI提供的专用接口实现安全转换，核心是“转换-使用-释放”的流程，避免内存泄漏或数据错乱。

一、核心接口说明

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/11-100001418.png)

二、具体实现示例

场景一：Java字符串（jstring）转换为C字符串（char\*）

Java层传递String参数给C/C++，C/C++接收后转换为char\*处理（如拼接字符串）：

```cpp
// Java层声明native方法（接收String参数，返回String）
public native String concatString(String input);
// 调用
String result = concatString("Hello ");
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkpractice_MainActivity_concatString(
       JNIEnv* env,
       jobject thiz,
       jstring input_jstr) {  // 接收Java传递的jstring

   // 步骤1：jstring → char*（UTF-8编码）
   const char* input_char = nullptr;
   jboolean is_copy = JNI_FALSE;  // 标记是否是拷贝（true：拷贝；false：直接指向Java内存）

   // 转换：GetStringUTFChars返回UTF-8编码的char*
   input_char = env->GetStringUTFChars(input_jstr, &is_copy);

   // 异常处理：若转换失败（input_jstr为null），返回空
   if (input_char == nullptr) {
       return env->NewStringUTF("");
   }

   // 步骤2：使用char*处理业务（拼接字符串）
   std::string input_str(input_char);
   std::string result_str = input_str + "from C++! (Concat Success)";

   // 步骤3：释放资源（关键！避免内存泄漏）
   env->ReleaseStringUTFChars(input_jstr, input_char);

   // 步骤4：将处理后的C字符串转换为jstring返回给Java
   return env->NewStringUTF(result_str.c_str());
}
```

场景二：C字符串（char\*）转换为Java字符串（jstring）

C/C++生成字符串（如读取本地文件内容），转换为jstring返回给Java（核心是NewStringUTF接口）。

三、关键注意事项

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/12-100001421.png)

### 4.3、如何在JNI中处理Java数组（例如：jintArray, jfloatArray），并进行元素的读写操作？

Java基本类型数组（如int\[\]、float\[\]）对应JNI的jintArray、jfloatArray等类型，JNI提供了两类核心操作接口：临界区接口（直接操作数组内存），复制接口（通过缓冲区读写数组），核心原则是“获取数组资源→读写元素→释放资源”，避免内存泄漏或数组数据错乱。

一、核心接口说明（以jintArray为例）

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/13-100001420.png)

说明：其他基本类型数组（jfloatArray、jdoubleArray等）的接口格式完全一致，只需将“Int”替换为对应类型（如Float、Double）。

二、具体实现示例

场景一：读取Java int\[\]数组，计算所有元素的和（临界区接口）

```cpp
// Java层声明native方法（接收int[]，返回int）
public native int calculateArraySum(int[] arr);
// 调用
int[] testArr = {1, 2, 3, 4, 5};
int sum = calculateArraySum(testArr);
extern "C" JNIEXPORT jint JNICALL
Java_com_example_ndkpractice_MainActivity_calculateArraySum(
       JNIEnv* env,
       jobject thiz,
       jintArray arr_jint) {  // 接收Java的int[]

   // 步骤1：判断数组是否为null
   if (arr_jint == nullptr) {
       return 0;
   }

   // 步骤2：获取数组长度
   jsize arr_len = env->GetArrayLength(arr_jint);
   if (arr_len <= 0) {
       return 0;
   }

   // 步骤3：获取数组元素指针（jint*）
   jint* arr_elems = nullptr;
   jboolean is_copy = JNI_FALSE;
   arr_elems = env->GetIntArrayElements(arr_jint, &is_copy);
   if (arr_elems == nullptr) {
       return 0;
   }

   // 步骤4：读写数组元素（计算和）
   jint sum = 0;
   for (int i = 0; i < arr_len; i++) {
       sum += arr_elems[i];  // 读取元素
       // 可选：修改元素（如arr_elems[i] *= 2;）
   }

   // 步骤5：释放资源（关键！mode参数说明）
   // mode取值：0（复制回Java数组并释放资源）、JNI_COMMIT（复制回Java数组不释放）、JNI_ABORT（不复制直接释放）
   env->ReleaseIntArrayElements(arr_jint, arr_elems, 0);

   return sum;
}
```

场景二：修改Java float\[\]数组的部分元素（复制接口）

```cpp
// Java层声明native方法（接收float[]，修改后返回）
public native void modifyFloatArray(float[] arr);
// 调用
float[] testFloatArr = {1.1f, 2.2f, 3.3f, 4.4f};
modifyFloatArray(testFloatArr);

// 调用后testFloatArr变为：{1.1f, 20.2f, 30.3f, 4.4f}
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkpractice_MainActivity_modifyFloatArray(
       JNIEnv* env,
       jobject thiz,
       jfloatArray arr_jfloat) {

   if (arr_jfloat == nullptr) {
       return;
   }

   jsize arr_len = env->GetArrayLength(arr_jfloat);
   if (arr_len <= 2) {
       return;
   }

   // 步骤1：创建C/C++缓冲区（用于存储要修改的元素）
   jfloat buf[2];  // 要修改索引1和2的元素（共2个）

   // 步骤2：读取数组部分元素到缓冲区（start=1，length=2）
   env->GetFloatArrayRegion(arr_jfloat, 1, 2, buf);

   // 步骤3：修改缓冲区元素
   buf[0] *= 10;  // 2.2f → 22.2f（索引1）
   buf[1] *= 10;  // 3.3f → 33.3f（索引2）

   // 步骤4：将修改后的缓冲区元素写入Java数组
   env->SetFloatArrayRegion(arr_jfloat, 1, 2, buf);

   // 注意：复制接口无需调用Release类方法（缓冲区是栈内存，方法结束后自动释放）
}
```

三、关键注意事项

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/14-100001459.png)

### 4.4、如何在JNI中访问Java对象的字段（实例字段和静态字段）？

JNI访问Java对象的字段，核心流程是“获取类（jclass）→获取字段ID（jfieldID）→访问字段值”，其中，字段ID是字段的唯一标识（通过类和字段名+签名获取），区分“实例字段”（属于对象）和“静态字段”（属于类），两者的获取和访问接口略有差异。

一、核心概念与接口说明

字段签名：用于唯一标识字段类型（避免字段名重复导致混淆），格式为：基本类型用单个字符（如int→I、float→F），引用类型用“L全类名;”（如String→Ljava/lang/String;、自定义类→Lcom/example/ndkpractice/User;），可通过javah工具自动生成签名（后续示例说明）。

核心接口：

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/15-100001417.png)

二、具体实现示例

先定义一个Java实体类（User），包含实例字段和静态字段，用于后续访问：

```java
package com.example.ndkpractice;

// 自定义Java类
public class User {
   // 实例字段（基本类型+引用类型）
   public int age;
   public String name;

   // 静态字段
   public static String staticDesc = "This is a static field";

   // 构造方法（后续问题21使用）
   public User(int age, String name) {
       this.age = age;
       this.name = name;
   }
}
```

场景一：访问实例字段（age和name）

```cpp
// Java层声明native方法（接收User对象，返回修改后的User）
public native User accessInstanceField(User user);
// 调用
User user = new User(20, "Zhang San");
User modifiedUser = accessInstanceField(user);
// 预期结果：age=21，name="Zhang San (Modified by C++)"
extern "C" JNIEXPORT jobject JNICALL
Java_com_example_ndkpractice_MainActivity_accessInstanceField(
       JNIEnv* env,
       jobject thiz,
       jobject user_obj) {  // 接收Java的User对象

   if (user_obj == nullptr) {
       return nullptr;
   }

   // 步骤1：获取User类的jclass（两种方式）
   // 方式1：通过对象实例获取（适用于已知对象）
   jclass user_clazz = env->GetObjectClass(user_obj);
   // 方式2：通过类名查找（适用于未知对象，需完整包名）
   // jclass user_clazz = env->FindClass("com/example/ndkpractice/User");

   if (user_clazz == nullptr) {
       return nullptr;
   }

   // 步骤2：获取实例字段ID（字段名+签名）
   // 1. 获取age字段ID（int类型，签名"I"）
   jfieldID age_field_id = env->GetFieldID(user_clazz, "age", "I");
   // 2. 获取name字段ID（String类型，签名"Ljava/lang/String;"）
   jfieldID name_field_id = env->GetFieldID(user_clazz, "name", "Ljava/lang/String;");

   if (age_field_id == nullptr || name_field_id == nullptr) {
       env->DeleteLocalRef(user_clazz);  // 释放局部引用
       return nullptr;
   }

   // 步骤3：读取实例字段值
   // 读取age（int类型，用GetIntField）
   jint age = env->GetIntField(user_obj, age_field_id);
   // 读取name（String类型，用GetObjectField，返回jobject）
   jstring name_jstr = (jstring)env->GetObjectField(user_obj, name_field_id);

   // 步骤4：修改实例字段值
   // 修改age：+1
   env->SetIntField(user_obj, age_field_id, age + 1);

   // 修改name：拼接字符串
   const char* name_char = env->GetStringUTFChars(name_jstr, nullptr);
   std::string new_name = std::string(name_char) + " (Modified by C++)";
   env->ReleaseStringUTFChars(name_jstr, name_char);
   jstring new_name_jstr = env->NewStringUTF(new_name.c_str());
   env->SetObjectField(user_obj, name_field_id, new_name_jstr);

   // 步骤5：释放局部引用（避免内存泄漏）
   env->DeleteLocalRef(user_clazz);
   env->DeleteLocalRef(name_jstr);
   env->DeleteLocalRef(new_name_jstr);

   return user_obj;
}
```

场景二：访问静态字段（staticDesc）

```java
// Java层声明native方法（修改静态字段）
public native void accessStaticField();
// 调用
accessStaticField();
// 调用后staticDesc变为："Static field modified by C++"
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkpractice_MainActivity_accessStaticField(
       JNIEnv* env,
       jobject thiz) {

   // 步骤1：查找User类（静态字段属于类，无需对象实例）
   jclass user_clazz = env->FindClass("com/example/ndkpractice/User");
   if (user_clazz == nullptr) {
       return;
   }

   // 步骤2：获取静态字段ID（字段名+签名）
   jfieldID static_desc_field_id = env->GetStaticFieldID(
       user_clazz,
       "staticDesc",          // 静态字段名
       "Ljava/lang/String;"   // 签名
   );
   if (static_desc_field_id == nullptr) {
       env->DeleteLocalRef(user_clazz);
       return;
   }

   // 步骤3：读取静态字段值
   jstring desc_jstr = (jstring)env->GetStaticObjectField(user_clazz, static_desc_field_id);

   // 步骤4：修改静态字段值
   jstring new_desc_jstr = env->NewStringUTF("Static field modified by C++");
   env->SetStaticObjectField(user_clazz, static_desc_field_id, new_desc_jstr);

   // 步骤5：释放局部引用
   env->DeleteLocalRef(user_clazz);
   env->DeleteLocalRef(desc_jstr);
   env->DeleteLocalRef(new_desc_jstr);
}
```

三、关键注意事项

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/16-100001423.png)

### 4.5、如何在JNI中调用Java对象的方法（实例方法和静态方法）？

JNI调用Java方法的核心流程与访问字段类似：“获取类（jclass）→获取方法ID（jmethodID）→调用方法”，其中，方法ID是方法的唯一标识（通过类、方法名+签名获取），区分“实例方法”（需要对象实例调用）和“静态方法”（需要类调用），核心难点是正确编写方法签名（包含参数类型和返回值类型）。

一、核心概念与接口说明

方法签名：格式为“(参数类型签名列表)返回值类型签名”，例如：

无参、返回void：()V

参数int、返回int：(I)I

参数String、返回String：(Ljava/lang/String;)Ljava/lang/String;

参数int\[\]、String，返回void：(\[ILjava/lang/String;)V

核心接口：

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/17-100001425.png)

二、具体实现示例

新增实例方法和静态方法，用于调用：

```typescript
package com.example.ndkpractice;

public class User {
   // 实例字段（略）
   // 静态字段（略）

   // 实例方法1：无参，返回String（获取用户信息）
   public String getInfo() {
       return "Name: " + name + ", Age: " + age;
   }

   // 实例方法2：有参（int），返回int（年龄加n）
   public int addAge(int n) {
       this.age += n;
       return this.age;
   }

   // 静态方法：有参（String），返回String（字符串拼接）
   public static String staticConcat(String s1, String s2) {
       return s1 + "_" + s2;
   }
}
```

场景一：调用实例方法（getInfo和addAge）

```java
// Java层声明native方法（调用User的实例方法）
public native String callInstanceMethods(User user);
// 调用
User user = new User(20, "Zhang San");
String info = callInstanceMethods(user);
// 预期结果："Name: Zhang San, Age: 25（age+5后的结果）"
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkpractice_MainActivity_callInstanceMethods(
       JNIEnv* env,
       jobject thiz,
       jobject user_obj) {

   if (user_obj == nullptr) {
       return env->NewStringUTF("");
   }

   // 步骤1：获取User类的jclass
   jclass user_clazz = env->GetObjectClass(user_obj);
   if (user_clazz == nullptr) {
       return env->NewStringUTF("");
   }

   // 步骤2：获取实例方法ID
   // 1. 获取getInfo方法ID：无参，返回String，签名"()Ljava/lang/String;"
   jmethodID get_info_method_id = env->GetMethodID(
       user_clazz,
       "getInfo",
       "()Ljava/lang/String;"
   );
   // 2. 获取addAge方法ID：参数int，返回int，签名"(I)I"
   jmethodID add_age_method_id = env->GetMethodID(
       user_clazz,
       "addAge",
       "(I)I"
   );

   if (get_info_method_id == nullptr || add_age_method_id == nullptr) {
       env->DeleteLocalRef(user_clazz);
       return env->NewStringUTF("");
   }

   // 步骤3：调用实例方法
   // 3.1 调用addAge方法（参数5，返回修改后的age）
   jint new_age = env->CallIntMethod(user_obj, add_age_method_id, 5);  // 20+5=25
   // 3.2 调用getInfo方法（无参数，返回String）
   jstring info_jstr = (jstring)env->CallObjectMethod(user_obj, get_info_method_id);

   // 步骤4：转换结果并返回
   const char* info_char = env->GetStringUTFChars(info_jstr, nullptr);
   std::string info_str(info_char);
   env->ReleaseStringUTFChars(info_jstr, info_char);

   // 步骤5：释放局部引用
   env->DeleteLocalRef(user_clazz);
   env->DeleteLocalRef(info_jstr);

   return env->NewStringUTF(info_str.c_str());
}
```

场景二：调用静态方法（staticConcat）

```java
// Java层声明native方法（调用User的静态方法）
public native String callStaticMethod();
// 调用
String result = callStaticMethod();
// 预期结果："Hello_StaticMethod"
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkpractice_MainActivity_callStaticMethod(
       JNIEnv* env,
       jobject thiz) {

   // 步骤1：查找User类（静态方法属于类，无需对象实例）
   jclass user_clazz = env->FindClass("com/example/ndkpractice/User");
   if (user_clazz == nullptr) {
       return env->NewStringUTF("");
   }

   // 步骤2：获取静态方法ID
   // staticConcat方法：参数2个String，返回String，签名"(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;"
   jmethodID static_concat_method_id = env->GetStaticMethodID(
       user_clazz,
       "staticConcat",
       "(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;"
   );
   if (static_concat_method_id == nullptr) {
       env->DeleteLocalRef(user_clazz);
       return env->NewStringUTF("");
   }

   // 步骤3：准备方法参数（2个jstring）
   jstring s1 = env->NewStringUTF("Hello");
   jstring s2 = env->NewStringUTF("StaticMethod");

   // 步骤4：调用静态方法
   jstring result_jstr = (jstring)env->CallStaticObjectMethod(
       user_clazz,
       static_concat_method_id,
       s1,  // 第一个参数
       s2   // 第二个参数
   );

   // 步骤5：转换结果
   const char* result_char = env->GetStringUTFChars(result_jstr, nullptr);
   std::string result_str(result_char);
   env->ReleaseStringUTFChars(result_jstr, result_char);

   // 步骤6：释放局部引用
   env->DeleteLocalRef(user_clazz);
   env->DeleteLocalRef(s1);
   env->DeleteLocalRef(s2);
   env->DeleteLocalRef(result_jstr);

   return env->NewStringUTF(result_str.c_str());
}
```

三、关键注意事项

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/18-100001424.png)

4.6、如何在JNI中创建一个新的Java对象？

JNI创建Java对象的核心流程是“获取类（jclass）→获取构造方法ID（jmethodID）→调用构造方法创建对象”，关键在于：构造方法的方法名固定为<init>，方法签名格式为“(参数类型签名列表)V”（返回值始终为void），通过NewObject接口调用构造方法生成对象。

一、核心接口说明

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/19-100001426.png)

二、具体实现示例

在JNI中创建User对象并返回给Java层，具体步骤如下。

Java层代码（声明native方法）：

```java
package com.example.ndkpractice;

public class MainActivity extends AppCompatActivity {
    // 加载Native库
    static {
        System.loadLibrary("ndkpractice");
    }
    // 声明native方法：在JNI中创建User对象并返回
    public native User createUserObject(int age, String name);
    // 调用示例
    public void testCreateUser() {
        User newUser = createUserObject(25, "Li Si");
        // 预期结果：newUser.age=25，newUser.name="Li Si"
        Log.d("MainActivity", "newUser: " + newUser.getAge() + ", " + newUser.getName());
    }
}
// User类定义（对应问题19）
class User {
    private int age;
    private String name;
    // 构造方法
    public User(int age, String name) {
        this.age = age;
        this.name = name;
    }
    // Getter方法
    public int getAge() {
        return age;
    }
    public String getName() {
        return name;
    }
}
```

JNI层代码（实现创建User对象逻辑）：

```cpp
#include <jni.h>
#include <android/log.h>
#define LOG_TAG "NDK-User"
#define LOGE(...) __android_log_print(ANDROID_LOG_ERROR, LOG_TAG, __VA_ARGS__)

extern "C" JNIEXPORT jobject JNICALL
Java_com_example_ndkpractice_MainActivity_createUserObject(
        JNIEnv* env,
        jobject thiz,
        jint age,          // 构造方法参数1：int
        jstring name_jstr  // 构造方法参数2：String
) {
    // 1. 校验入参（String参数为空直接返回）
    if (name_jstr == nullptr) {
        LOGE("name_jstr is null");
        return nullptr;
    }
    // 2. 获取User类的jclass（完整类名：包名+类名）
    jclass user_clazz = env->FindClass("com/example/ndkpractice/User");
    if (user_clazz == nullptr) {
        LOGE("find User class failed");
        return nullptr;
    }
    // 3. 获取构造方法ID
    // 构造方法固定名称：<init>
    // 构造方法签名：(ILjava/lang/String;)V （int + String 参数，无返回值）
    jmethodID constructor_method_id = env->GetMethodID(
            user_clazz,
            "<init>",
            "(ILjava/lang/String;)V"
    );
    if (constructor_method_id == nullptr) {
        LOGE("get constructor method ID failed");
        env->DeleteLocalRef(user_clazz); // 释放局部引用
        return nullptr;
    }
    // 4. 调用构造方法创建User对象（传递参数）
    jobject user_obj = env->NewObject(
            user_clazz,
            constructor_method_id,
            age,        // 第一个参数：int age
            name_jstr   // 第二个参数：String name（直接传jstring，无需转换）
    );
    // 5. 释放局部引用（避免内存泄漏）
    env->DeleteLocalRef(user_clazz);
    // 注意：name_jstr是Java层传入的局部引用，由Java层管理，无需在此释放
    return user_obj; // 返回创建的User对象给Java层
}
```

三、核心原理说明

构造方法名称固定为<init>：Java的构造方法没有方法名，JNI中统一用<init>标识构造方法，这是获取构造方法ID的关键。

构造方法签名格式：始终为“(参数类型签名列表)V”，返回值类型固定为V（void），因为构造方法本身没有返回值。

NewObject的作用：通过调用Java类的构造方法分配内存并初始化对象，返回的jobject对应Java层的对象实例，后续可通过该实例访问对象的字段和方法。

四、关键注意事项

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/20-100001422.png)

4.7、如何在JNI中处理异常？（例如：抛出异常、检查异常）

JNI中的异常分为两类：Java层抛出的异常（如调用Java方法时触发的空指针、数组越界）和JNI层主动抛出的异常（如参数非法、资源获取失败）。

核心处理原则是“检查异常→清除异常/处理异常”，避免异常未处理导致程序崩溃，同时需遵循Java的异常机制（异常抛出后需终止当前JNI方法流程）。

一、核心接口说明

###

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/21-100001427.png)

二、具体实现示例

场景一：检查并处理Java层抛出的异常（调用Java方法后）

调用Java方法触发异常（如空指针）时，JNI需主动检测并处理，避免程序崩溃。

Java层代码：

```typescript
package com.example.ndkpractice;

public class User {
    private String name;
    // 实例方法：参数为null时抛出NullPointerException
    public void setName(String name) {
        if (name == null) {
            throw new NullPointerException("Name cannot be null");
        }
        this.name = name;
    }
    // 可选：Getter方法（验证结果）
    public String getName() {
        return name;
    }
}
public class MainActivity extends AppCompatActivity {
    static {
        System.loadLibrary("ndkpractice"); // 加载Native库
    }
    // 声明native方法：调用User.setName（可能触发异常）
    public native void callUserSetName(User user, String name);
    // 调用示例
    public void testCallSetName() {
        User user = new User();
        callUserSetName(user, null); // 传入null触发异常
        Log.d("MainActivity", "最终名称：" + user.getName()); // 输出：Default Name
    }
}
```

JNI层代码（异常捕获与处理）：

```cpp
#include <jni.h>
#include <android/log.h>
#define LOG_TAG "NDK-Exception"
#define LOGE(...) __android_log_print(ANDROID_LOG_ERROR, LOG_TAG, __VA_ARGS__)
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)

extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkpractice_MainActivity_callUserSetName(
        JNIEnv* env,
        jobject thiz,
        jobject user_obj,    // User对象实例
        jstring name_jstr    // 要设置的名称（可能为null）
) {
    // 1. 入参校验：User对象为空直接返回
    if (user_obj == nullptr) {
        LOGE("user_obj is null");
        return;
    }
    // 2. 获取User类和setName方法ID
    jclass user_clazz = env->GetObjectClass(user_obj);
    jmethodID set_name_method_id = env->GetMethodID(
            user_clazz,
            "setName",
            "(Ljava/lang/String;)V" // 方法签名：参数String，无返回值
    );
    if (set_name_method_id == nullptr) {
        LOGE("获取setName方法ID失败");
        env->DeleteLocalRef(user_clazz);
        return;
    }
    // 3. 调用Java层setName方法（可能抛出异常）
    env->CallVoidMethod(user_obj, set_name_method_id, name_jstr);
    // 4. 检测并处理异常（核心步骤）
    if (env->ExceptionCheck() == JNI_TRUE) {
        // 4.1 打印异常栈到Logcat（调试用）
        env->ExceptionDescribe();
        // 4.2 清除异常（必须执行，否则后续JNI操作崩溃）
        env->ExceptionClear();
        LOGD("setName抛出异常，使用默认名称");
        // 4.3 降级处理：设置默认名称
        jstring default_name = env->NewStringUTF("Default Name");
        env->CallVoidMethod(user_obj, set_name_method_id, default_name);
        env->DeleteLocalRef(default_name); // 释放局部引用
    }
    // 5. 释放局部引用，避免内存泄漏
    env->DeleteLocalRef(user_clazz);
}
```

场景二：在JNI层主动抛出异常（检测到非法参数）

JNI检测到非法参数（如年龄为负）时，主动抛出Java异常，由Java层捕获处理。

Java层代码：

```java
// User类补充age字段
public class User {
    private int age;
    // Getter/Setter（可选）
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
}
public class MainActivity extends AppCompatActivity {
    // 声明native方法：设置年龄（可能抛出IllegalArgumentException）
    public native void setUserAge(User user, int age) throws IllegalArgumentException;
    // 调用示例
    public void testSetAge() {
        User user = new User();
        try {
            setUserAge(user, -5); // 非法参数：年龄为负
        } catch (IllegalArgumentException e) {
            e.printStackTrace(); // 捕获JNI抛出的异常
        }
    }
}
```

JNI层代码（主动抛出异常）：

```cpp
#include <jni.h>
#include <android/log.h>
#include <cstdio> // sprintf头文件
#define LOG_TAG "NDK-Exception"
#define LOGE(...) __android_log_print(ANDROID_LOG_ERROR, LOG_TAG, __VA_ARGS__)

extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkpractice_MainActivity_setUserAge(
        JNIEnv* env,
        jobject thiz,
        jobject user_obj,
        jint age // 要设置的年龄
) {
    // 步骤1：参数校验，非法则主动抛出异常
    if (age < 0) {
        // 1.1 获取IllegalArgumentException异常类
        jclass illegal_arg_clazz = env->FindClass("java/lang/IllegalArgumentException");
        if (illegal_arg_clazz != nullptr) {
            // 1.2 构造异常信息
            char msg[50];
            sprintf(msg, "Age cannot be negative: %d", age);
            // 1.3 抛出异常（Java层可捕获）
            env->ThrowNew(illegal_arg_clazz, msg);
            // 1.4 释放异常类的局部引用
            env->DeleteLocalRef(illegal_arg_clazz);
        }
        // 抛出异常后终止方法，避免后续无效操作
        return;
    }
    // 步骤2：参数合法，正常设置age字段
    if (user_obj != nullptr) {
        jclass user_clazz = env->GetObjectClass(user_obj);
        jfieldID age_field_id = env->GetFieldID(user_clazz, "age", "I"); // 字段签名：int类型为I
        if (age_field_id != nullptr) {
            env->SetIntField(user_obj, age_field_id, age);
            LOGD("年龄设置成功：%d", age);
        }
        env->DeleteLocalRef(user_clazz); // 释放局部引用
    }
}
```

三、关键注意事项

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/22-100001429.png)

四、核心API总结

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/23-100001430.png)

### 4.8、NDK开发实践总结

NDK开发的核心价值在于通过JNI（Java Native Interface）实现Java/Kotlin与C/C++的双向交互，覆盖字符串、数组、对象字段/方法、对象创建及异常处理等核心场景。

## 五、构建与调试

### 5.1、NDK开发中常用的构建工具是什么？（例如：ndk-build, CMake）

NDK开发的核心构建工具用于将C/C++代码编译为Android支持的.so动态库（或.a静态库），主流工具为ndk-build和CMake，两者各有适配场景，此外Android Studio还支持ndk-build与CMake的集成构建，具体对比与说明如下。

一、核心构建工具分类与定位

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/24-100001428.png)

二、核心原理说明

构建工具的核心作用：将C/C++源文件、依赖库，按照指定的CPU架构（ABI）、编译选项，编译为Android系统可识别的二进制库（.so/.a），并关联Java层代码实现跨语言调用，差异核心：ndk-build是Android专属工具，依赖Makefile语法，对Android平台特性支持更直接，CMake是跨平台工具，通过统一的配置语法适配多平台，学习成本略高但灵活性更强。

三、关键注意事项

新项目优先选择CMake：Google已将CMake作为NDK开发的默认推荐工具，Android Studio对CMake的集成度更高（如可视化配置、调试支持更完善）。

旧项目兼容：若维护基于ndk-build的旧项目，Android Studio仍支持集成，无需强制迁移。

工具版本匹配：构建工具版本需与NDK版本兼容（如NDK r26 LTS支持CMake 3.22+、ndk-build 10.0+），避免因版本不兼容导致编译错误。

### 5.2、如何使用ndk-build构建NDK项目？（涉及Android.mk, Application.mk）

使用ndk-build构建项目的核心流程是“编写配置文件（Android.mk/Application.mk）→ 配置NDK路径→ 执行ndk-build命令→ 集成.so库到Android项目”，具体步骤如下。

一、前置条件

已安装NDK（通过Android Studio的SDK Manager安装，或手动下载解压）。

配置NDK环境变量（可选）：将NDK安装目录下的ndk-build工具路径添加到系统PATH，方便直接在命令行执行。

项目目录结构（标准结构）：

```bash
app/
├── src/
│   ├── main/
│   │   ├── java/          # Java层代码
│   │   ├── jni/           # C/C++代码及配置文件
│   │   │   ├── Android.mk  # ndk-build核心配置文件（模块规则）
│   │   │   ├── Application.mk  # 全局配置文件
│   │   │   ├── native-lib.c  # C/C++源文件
│   │   └── AndroidManifest.xml
└── build.gradle
```

二、编写核心配置文件

1、Android.mk（模块构建规则）

定义单个或多个模块（.so库）的构建规则，核心配置项包括模块名、源文件路径、依赖库、编译选项等，示例如下：

```makefile
# 1. 定义当前模块的路径（必须放在文件开头，获取当前目录绝对路径）
LOCAL_PATH := $(call my-dir)
# 2. 清除之前的模块配置（避免多模块冲突）
include $(CLEAR_VARS)
# 3. 定义模块名（生成的.so库名为libndkbuilddemo.so，调用时用ndkbuilddemo）
LOCAL_MODULE := ndkbuilddemo
# 4. 指定C/C++源文件（多个文件用空格分隔，或用wildcard匹配所有.c文件）
LOCAL_SRC_FILES := native-lib.c
# 5. 配置编译选项（可选，如指定C标准、开启警告）
LOCAL_CFLAGS := -std=c99 -Wall
# 6. 链接系统库（如日志库log，用于C/C++打印日志）
LOCAL_LDLIBS := -llog
# 7. 定义模块类型：BUILD_SHARED_LIBRARY（动态库.so）、BUILD_STATIC_LIBRARY（静态库.a）
include $(BUILD_SHARED_LIBRARY)
2、Application.mk（全局构建配置）
定义全局构建参数，作用于所有模块，核心配置项包括目标ABI、NDK版本、最小SDK版本等，示例如下：
# 1. 指定要构建的CPU架构（ABI），多个用空格分隔
# 常用ABI：armeabi-v7a（32位ARM）、arm64-v8a（64位ARM）、x86、x86_64
APP_ABI := armeabi-v7a arm64-v8a
# 2. 指定NDK工具链版本（可选，默认使用最新版本）
APP_PLATFORM := android-21  # 最小支持Android 5.0（API 21）
# 3. 指定C++标准（若使用C++）
APP_STL := c++_static  # 使用静态C++标准库（推荐，避免依赖系统库）
# 4. 启用调试模式（可选，调试时开启，发布时关闭）
APP_DEBUG := true
```

三、执行ndk-build构建

1、命令行构建

打开终端，进入项目的app/src/main/jni目录（或包含Android.mk的目录）。

执行构建命令：

```bash
# 正常构建（生成.so库到jni/libs目录）
ndk-build
# 清理构建产物（删除libs和obj目录，重新构建时使用）
ndk-build clean
构建成功后，会在jni目录下生成libs（最终.so库）和obj（中间产物）目录：
├─ jni/
├── libs/
│   ├── armeabi-v7a/
│   │   └── libndkbuilddemo.so
│   └── arm64-v8a/
│       └── libndkbuilddemo.so
└── obj/...
```

2、Android Studio集成构建

通过Gradle关联ndk-build，实现一键构建，需修改app/build.gradle：

```java
android {
    compileSdk 34
    defaultConfig {
        applicationId "com.example.ndkbuilddemo"
        minSdk 21
        targetSdk 34
        versionCode 1
        versionName "1.0"
        // 关联ndk-build（指定Android.mk路径）
        externalNativeBuild {
            ndkBuild {
                path "src/main/jni/Android.mk"  // Android.mk的相对路径
            }
        }
    }
    // 配置构建类型（调试/发布）
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
    // 指定NDK版本（可选，若未配置环境变量）
    ndkVersion "26.1.10909125"
}
```

配置完成后，点击Android Studio的“Build”按钮，即可自动执行ndk-build并生成.so库。

四、关键注意事项

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/25-100001431.png)

### 5.3、如何使用CMake构建NDK项目？（涉及CMakeLists.txt）

CMake是跨平台构建工具，在Android NDK开发中，通过编写CMakeLists.txt定义构建规则，结合Android Studio的Gradle集成，可实现一键构建，核心流程是“创建CMakeLists.txt→ 配置Gradle关联CMake→ 构建生成.so库”，具体步骤如下。

一、前置条件

已安装NDK和CMake（通过Android Studio的SDK Manager安装：SDK Tools→ 勾选CMake、NDK、LLDB）。

项目目录结构（Android Studio默认结构）：

```powershell
app/
├── src/
│   ├── main/
│   │   ├── java/          # Java层代码
│   │   ├── cpp/           # C/C++代码及CMakeLists.txt
│   │   │   ├── CMakeLists.txt  # CMake核心配置文件
│   │   │   ├── native-lib.cpp  # C/C++源文件
│   │   └── AndroidManifest.xml
└── build.gradle
```

二、编写CMakeLists.txt（核心配置文件）

CMakeLists.txt使用CMake语法定义构建规则，核心配置项包括最小CMake版本、项目名称、源文件、依赖库、编译选项等，示例如下（基于C++示例）：

```bash
# 1. 指定CMake最小版本（需与Android Studio兼容，建议3.22+）
cmake_minimum_required(VERSION 3.22.1)
# 2. 定义项目名称（可自定义，无实际功能，仅用于标识项目）
project("cmakedemo")
# 3. 添加动态库模块（核心配置）
# 语法：add_library(模块名 库类型 源文件路径)
# 模块名：cmakedemo（生成libcmakedemo.so）
# 库类型：SHARED（动态库.so）、STATIC（静态库.a）
# 源文件：native-lib.cpp（多个文件用空格分隔，或用file(GLOB ...)匹配）
add_library(
        cmakedemo
        SHARED
        native-lib.cpp)
# 4. 查找系统库（如日志库log，用于C/C++打印日志）
# find_library(变量名 库名)：将找到的库路径存入变量
find_library(
        log-lib
        log)  # Android系统日志库名是log
# 5. 链接库（将自定义库与系统库/第三方库关联）
# 语法：target_link_libraries(自定义库 依赖库1 依赖库2 ...)
target_link_libraries(
        cmakedemo
        ${log-lib})  # 链接日志库
# 6. 可选：配置编译选项（如C++标准、警告级别）
set(CMAKE_CXX_STANDARD 17)  # 指定C++17标准
set(CMAKE_CXX_STANDARD_REQUIRED ON)  # 强制使用指定的C++标准
set(CMAKE_CXX_FLAGS "-Wall -Werror")  # 开启所有警告，将警告视为错误
```

三、配置Gradle关联CMake

修改app/build.gradle，让Android Studio通过Gradle调用CMake构建，核心配置如下：

```java
android {
    compileSdk 34
    defaultConfig {
        applicationId "com.example.cmakedemo"
        minSdk 21
        targetSdk 34
        versionCode 1
        versionName "1.0"
        // 关联CMake，指定CMakeLists.txt路径和构建参数
        externalNativeBuild {
            cmake {
                path "src/main/cpp/CMakeLists.txt"  // CMakeLists.txt的相对路径
                version "3.22.1"  // CMake版本（需与本地安装版本匹配）
            }
        }
        // 可选：指定要构建的ABI（默认构建所有支持的ABI）
        ndk {
            abiFilters "armeabi-v7a", "arm64-v8a"  // 仅构建32位和64位ARM架构
        }
    }
    // 配置构建类型（调试/发布）
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
            // 发布模式下的CMake配置（可选，如优化编译）
            externalNativeBuild {
                cmake {
                    cppFlags "-O3"  // 开启最高级优化（减少库体积，提升性能）
                }
            }
        }
    }
    // 指定NDK版本（确保与CMake兼容）
    ndkVersion "26.1.10909125"
    // 关联CMake构建（必须配置，否则无法识别CMake项目）
    externalNativeBuild {
        cmake {
            path "src/main/cpp/CMakeLists.txt"
        }
    }
}
```

四、执行构建与验证

1、点击Android Studio的“Sync Now”同步Gradle配置。

2、点击“Build→Make Project”执行构建，构建成功后，会在app/build/intermediates/cmake目录下生成.so库：

```bash
app/build/intermediates/cmake/
├── debug/
│   ├── obj/
│   │   ├── armeabi-v7a/
│   │   │   └── libcmakedemo.so
│   │   └── arm64-v8a/
│   │       └── libcmakedemo.so
└── release/...
```

3、Java层加载.so库并调用（与ndk-build一致）：

```cs
static {
    System.loadLibrary("cmakedemo");  // 加载libcmakedemo.so
}
public native String getHelloFromCpp();  // native方法声明
```

五、关键注意事项

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/26-100001435.png)

### 5.4、Android.mk和Application.mk文件的作用分别是什么？如何编写它们？

Android.mk和Application.mk是ndk-build构建工具的核心配置文件，两者分工明确：Android.mk定义“单个/多个模块的构建规则”（局部配置），Application.mk定义“全局构建参数”（全局配置），共同决定ndk-build的构建行为。

**一、Android.mk的作用与编写**

**核心作用：**

定义模块：指定要构建的动态库（.so）或静态库（.a）的名称、源文件、依赖库。

配置编译规则：指定C/C++标准、编译选项、头文件路径、链接选项等。

支持多模块：一个Android.mk可定义多个模块，或通过include引入其他Android.mk文件，实现模块化构建。

**完整编写示例（含多模块、第三方库依赖）：**

```makefile
# 1. 必须：获取当前目录绝对路径（放在文件开头）
LOCAL_PATH := $(call my-dir)
# 2. 模块1：构建主功能动态库（libmaincore.so）
include $(CLEAR_VARS)  # 清除之前的模块配置
LOCAL_MODULE := maincore  # 模块名→libmaincore.so
LOCAL_SRC_FILES := main.c utils.c  # 源文件（多个用空格分隔）
LOCAL_CFLAGS := -std=c99 -Wall -DDEBUG  # 编译选项：C99标准、开启警告、定义DEBUG宏
LOCAL_C_INCLUDES := $(LOCAL_PATH)/include  # 头文件路径（引入include目录下的.h文件）
LOCAL_LDLIBS := -llog  # 链接系统日志库
include $(BUILD_SHARED_LIBRARY)  # 生成动态库
# 3. 模块2：构建静态库（libutils.a），供主模块依赖
include $(CLEAR_VARS)
LOCAL_MODULE := utils  # 模块名→libutils.a
LOCAL_SRC_FILES := utils-static.c
LOCAL_CFLAGS := -std=c99
include $(BUILD_STATIC_LIBRARY)  # 生成静态库
# 4. 模块3：依赖静态库的动态库（libdemo.so）
include $(CLEAR_VARS)
LOCAL_MODULE := demo
LOCAL_SRC_FILES := demo.c
LOCAL_STATIC_LIBRARIES := utils  # 依赖静态库libutils.a
LOCAL_LDLIBS := -llog
include $(BUILD_SHARED_LIBRARY)
# 5. 可选：引入第三方库（如预编译的libthirdparty.so）
include $(CLEAR_VARS)
LOCAL_MODULE := thirdparty  # 第三方库名
LOCAL_SRC_FILES := $(LOCAL_PATH)/thirdparty/libs/$(TARGET_ARCH_ABI)/libthirdparty.so  # 第三方库路径（按ABI区分）
include $(PREBUILT_SHARED_LIBRARY)  # 标记为预编译库
# 6. 模块4：依赖第三方动态库的模块
include $(CLEAR_VARS)
LOCAL_MODULE := app
LOCAL_SRC_FILES := app.c
LOCAL_SHARED_LIBRARIES := thirdparty  # 依赖预编译的第三方动态库
LOCAL_LDLIBS := -llog
include $(BUILD_SHARED_LIBRARY)
```

**核心配置项说明：**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/27-100001434.png)

**二、Application.mk的作用与编写**

**核心作用：**

全局ABI配置：指定要构建的CPU架构（如armeabi-v7a、arm64-v8a）。

全局编译参数：指定NDK工具链版本、最小SDK版本、C++标准库、调试模式等。

作用范围：配置对所有Android.mk中的模块生效，无需在每个模块中重复配置。

**完整编写示例：**

```makefile
# 1. 核心：指定要构建的ABI（多个用空格分隔，all表示所有支持的ABI）
APP_ABI := armeabi-v7a arm64-v8a x86  # 常用3种架构
# 2. 指定最小支持的Android SDK版本（对应API级别）
APP_PLATFORM := android-21  # 最小支持Android 5.0（API 21）
# 3. 配置C++标准库（仅使用C++时需要）
# 可选值：c++_static（静态C++库，推荐）、c++_shared（动态C++库）、gnustl_static等
APP_STL := c++_static
# 4. 启用调试模式（生成带调试信息的.so库，调试时开启）
APP_DEBUG := true
# 5. 指定NDK工具链版本（可选，默认使用最新版本）
APP_TOOLCHAIN := clang  # 使用Clang编译器（默认推荐，替代GCC）
# 6. 全局编译选项（作用于所有模块）
APP_CFLAGS := -DANDROID -fPIC  # 定义ANDROID宏，生成位置无关代码
# 7. 全局C++编译选项
APP_CPPFLAGS := -std=c++17  # 指定C++17标准
# 8. 可选：指定输出目录（默认生成到jni/libs和jni/obj）
# APP_LIBS_OUT := $(LOCAL_PATH)/../libs  # 自定义.so输出目录
# APP_OBJ_OUT := $(LOCAL_PATH)/../obj  # 自定义中间产物目录
```

**核心配置项说明：**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/28-100001432.png)

**三、关键注意事项**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/29-100001436.png)

### 5.5、CMakeLists.txt在NDK项目中的作用是什么？如何配置常用选项？

CMakeLists.txt是CMake构建工具的核心配置文件，在Android NDK项目中，其核心作用是“定义跨平台的构建规则”，告知CMake如何将C/C++源文件编译为Android支持的.so/.a库，相比ndk-build的Android.mk/Application.mk，CMakeLists.txt语法更简洁，支持跨平台复用（同一配置可用于Android、iOS、PC等）。

**一、CMakeLists.txt 的核心作用**

定义项目基础信息：指定CMake最小版本、项目名称。

声明构建目标：定义要生成的动态库（SHARED）或静态库（STATIC），指定源文件路径。

配置编译环境：指定C/C++标准、编译选项、头文件路径。

管理依赖：链接系统库（如log库）、第三方库（预编译库或源码库）。

控制构建流程：指定输出目录、条件编译、多架构构建等。

**二、常用选项配置（完整示例）**

以下是Android NDK开发中CMakeLists.txt的常用配置示例，涵盖核心选项、依赖管理、编译优化等场景：

```bash
# 1. 基础配置：指定CMake最小版本（必须，需与Android Studio兼容）
cmake_minimum_required(VERSION 3.22.1)
# 2. 项目名称（可选，仅用于标识项目，无实际功能）
project("ndk-cmake-demo" LANGUAGES C CXX)  # 指定支持C和C++语言
# 3. 核心：声明动态库目标（生成libnative-lib.so）
# 语法：add_library(目标名 库类型 源文件1 源文件2 ...)
add_library(
        native-lib  # 目标名（生成的库名：libnative-lib.so）
        SHARED      # 库类型：SHARED（动态库）、STATIC（静态库）
        native-lib.cpp  # 主源文件
        src/utils.cpp   # 其他源文件（相对CMakeLists.txt的路径）
        src/logger.cpp
)
# 4. 配置头文件路径（让编译器能找到自定义.h文件）
# 语法：target_include_directories(目标名 PRIVATE/PUBLIC 头文件路径)
# PRIVATE：仅当前目标使用；PUBLIC：当前目标及依赖它的目标都可使用
target_include_directories(
        native-lib
        PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/include  # 引入include目录下的头文件
        ${CMAKE_CURRENT_SOURCE_DIR}/src      # 引入src目录下的头文件
)
# 5. 配置编译选项（C/C++通用选项）
# 语法：target_compile_options(目标名 PRIVATE 选项1 选项2 ...)
target_compile_options(
        native-lib
        PRIVATE
        -Wall        # 开启所有警告
        -Werror      # 将警告视为错误（强制修复警告）
        -fPIC        # 生成位置无关代码（动态库必须）
        -DDEBUG=1    # 定义DEBUG宏（代码中可通过
#ifdef
 DEBUG判断）
)
# 6. 配置C++标准（仅C++代码需要）
# 语法：set_target_properties(目标名 PROPERTIES CXX_STANDARD 标准版本)
set_target_properties(
        native-lib
        PROPERTIES
        CXX_STANDARD 17        # 指定C++17标准
        CXX_STANDARD_REQUIRED ON  # 强制使用指定的C++标准（不兼容则报错）
        CXX_EXTENSIONS OFF     # 禁用编译器扩展（保证跨平台兼容性）
)
# 7. 链接系统库（如Android日志库log）
# 步骤1：查找系统库（find_library(变量名 库名)）
find_library(
        log-lib  # 变量名：存储找到的日志库路径
        log      # 库名：Android系统日志库的名称是log
)
# 步骤2：链接库到目标（语法：target_link_libraries(目标名 依赖库)）
target_link_libraries(
        native-lib
        ${log-lib}  # 链接日志库
)
# 8. 链接第三方预编译动态库（如libthirdparty.so）
# 步骤1：声明第三方库为导入目标（IMPORTED）
add_library(
        thirdparty  # 第三方库目标名
        SHARED      # 库类型（与第三方库一致）
        IMPORTED    # 标记为导入库（非当前项目编译生成）
)
# 步骤2：指定第三方库的路径（按CPU架构区分）
# CMAKE_ANDROID_ARCH_ABI：CMake自动定义的变量，对应当前构建的ABI（如arm64-v8a）
set_target_properties(
        thirdparty
        PROPERTIES
        IMPORTED_LOCATION ${CMAKE_CURRENT_SOURCE_DIR}/thirdparty/libs/${CMAKE_ANDROID_ARCH_ABI}/libthirdparty.so
)
# 步骤3：链接第三方库到目标
target_link_libraries(
        native-lib
        thirdparty  # 链接第三方库
)
# 9. 链接第三方源码库（如直接引入第三方库的源码目录）
add_subdirectory(thirdparty/src)  # 引入第三方源码目录（该目录需包含CMakeLists.txt）
target_link_libraries(
        native-lib
        thirdparty-src  # 链接第三方源码库生成的目标
)
# 10. 自定义输出目录（可选，默认输出到build/intermediates/cmake）
# 设置动态库输出目录（CMAKE_LIBRARY_OUTPUT_DIRECTORY）
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/../jniLibs/${CMAKE_ANDROID_ARCH_ABI})
# 设置静态库输出目录（CMAKE_ARCHIVE_OUTPUT_DIRECTORY）
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/../libs/${CMAKE_ANDROID_ARCH_ABI})
# 11. 条件编译（根据构建类型（Debug/Release）配置不同选项）
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
        # 调试模式：关闭优化，保留调试信息
        target_compile_options(native-lib PRIVATE -O0 -g)
elseif(CMAKE_BUILD_TYPE STREQUAL "Release")
        # 发布模式：开启最高级优化，去除调试信息
        target_compile_options(native-lib PRIVATE -O3 -s)
endif()
```

**三、核心配置项详解**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/30-100001433.png)

5.6、如何在Android Studio中调试NDK代码？（例如：设置断点、查看变量）

Android Studio通过LLDB（调试器）实现NDK代码（C/C++）的调试，核心流程是“**配置调试环境→启动调试→使用调试工具（断点、变量查看等）**”，支持与Java代码联合调试，实操步骤如下：

**一、前置条件**

已安装LLDB、NDK：通过Android Studio → Settings → Appearance & Behavior → System Settings → Android SDK → SDK Tools，勾选“LLDB”“NDK”并安装。

项目已配置为调试模式：

CMake项目：在build.gradle中确保buildTypes.debug未开启优化（默认关闭），且externalNativeBuild.cmake配置正确。

ndk-build项目：在Application.mk中设置APP\_DEBUG := true（生成带调试信息的.so库）。

设备/模拟器：支持调试模式（手机开启开发者选项→USB调试；模拟器默认支持）。

**二、核心调试流程**

**设置断点：**

C/C++断点：在.cpp/.c文件的代码行左侧单击，出现红色圆点即为断点（支持条件断点：右键断点→Conditions，设置触发条件如“i == 5”）。

联合调试：可同时在Java代码（如native方法调用处）和C/C++代码（native方法实现处）设置断点，调试时会自动切换。

**启动调试：**

方式一：点击工具栏“Debug”按钮（绿色虫子图标），选择要调试的设备/模拟器，Android Studio会自动安装APP并启动调试模式。

方式二：若APP已安装，可通过“Run → Attach Debugger to Android Process”，选择目标进程附加调试。

**调试控制与变量查看：**

调试启动后，底部会出现“Debug”面板，核心功能如下。

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/31-100001439.png)

**三、常见调试问题解决**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/32-100001441.png)

### 5.7、如何解决NDK开发中常见的编译错误和链接错误？

NDK开发中的错误主要分为**“编译错误”**（C/C++代码语法/语义错误，编译阶段触发）和**“链接错误”**（库关联/符号查找错误，链接阶段触发），需根据错误信息定位原因，以下是常见错误及解决方案。

一、常见编译错误及解决

编译错误通常在“Build”面板显示“error: ...”，核心原因是代码语法错误、头文件缺失、编译选项不当等。

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/33-100001437.png)

二、常见链接错误及解决

链接错误通常显示“undefined reference to ...”“library not found for ...”，核心原因是库未找到、符号未定义、库依赖顺序错误等。

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/34-100001438.png)

**三、通用排错技巧**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/35-100001440.png)

### 5.8、如何生成和使用不同CPU架构（ABI）的.so文件？（例如：armeabi-v7a, arm64-v8a, x86, x86\_64）

ABI（Application Binary Interface，应用二进制接口）决定了.so库能否在目标CPU架构的设备上运行，Android支持的主流ABI有：armeabi-v7a（32位ARM）、arm64-v8a（64位ARM）、x86（32位x86）、x86\_64（64位x86），核心流程是**“配置要构建的ABI→生成对应.so库→将.so库集成到项目并适配”**。

**一、核心概念：主流ABI说明**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/36-100001442.png)

**注意：**armeabi已被NDK r17+废弃，不建议再构建，64位设备（arm64-v8a）可兼容32位.so库（armeabi-v7a），但会损失性能，建议优先构建对应架构的64位库。

**二、生成不同ABI的.so文件**

**核心原则：**

根据构建工具（CMake/ndk-build）的不同，配置方式略有差异，核心是指定要构建的ABI列表，生成对应架构的.so库。

**配置指定ABI构建（分工具说明）：**

**2.1、CMake项目（Android Studio默认）**

通过Gradle的ndk.abiFilters配置要构建的ABI，完整配置示例：

```javascript
android {
    defaultConfig {
        // 其他基础配置（applicationId/minSdk 等）...
        externalNativeBuild {
            cmake {
                path "src/main/cpp/CMakeLists.txt" // 你的 CMakeLists 路径
            }
        }

        // 核心：指定要构建的 ABI（多个用逗号分隔）
        ndk {
            abiFilters "armeabi-v7a", "arm64-v8a", "x86", "x86_64"
            // 若只想构建64位架构，可改为：
            // abiFilters "arm64-v8a", "x86_64"
        }
    }

    // 其他配置...
    ndkVersion "26.1.10909125" // 明确指定NDK版本（建议固定）
}
```

构建操作：点击Build → Make Project。

输出路径：app/build/intermediates/cmake/debug/obj/\[ABI\]/libxxx.so（\[ABI\] 为配置的架构名）。

**2.2、ndk-build项目**

通过Application.mk的APP\_ABI配置，完整配置示例：

```makefile
# Application.mk 文件
# 核心：指定要构建的 ABI（多个用空格分隔，all 表示所有支持的ABI）
APP_ABI := armeabi-v7a arm64-v8a x86 x86_64
# 其他辅助配置
APP_PLATFORM := android-21  # 最低支持的Android版本
APP_STL := c++_static       # C++标准库选择
```

构建操作：在 jni 目录下执行 ndk-build 命令；

输出路径：jni/libs/\[ABI\]/libxxx.so（每个 ABI 对应独立子目录）。

**三、使用不同ABI的.so文件（集成到项目）**

生成.so库后，需按规范集成到Android项目，系统会自动根据设备架构加载对应库。

**3.1、放置.so库到项目目录**

在app/src/main下创建jniLibs目录（Android Studio默认识别），按ABI分目录存放，目录结构如下：

```bash
app/
└── src/
    └── main/
        ├── jniLibs/          # 核心目录（默认识别）
        │   ├── armeabi-v7a/
        │   │   └── libnative-lib.so
        │   ├── arm64-v8a/
        │   │   └── libnative-lib.so
        │   ├── x86/
        │   │   └── libnative-lib.so
        │   └── x86_64/
        │       └── libnative-lib.so
        ├── java/             # Java 代码目录
        └── AndroidManifest.xml
```

**3.2、配置Gradle（可选，默认无需配置）**

若.so库放置在非jniLibs目录（如libs），需在build.gradle中指定路径：

```javascript
android {
    // 其他配置...
    sourceSets {
        main {
            // 指定.so库目录（相对项目根目录）
            jniLibs.srcDirs = ['libs'] // 若.so放在libs目录下
        }
    }
}
```

**3.3、加载.so库并调用**

在Java代码中通过System.loadLibrary()加载（无需指定ABI，系统自动匹配）：

```java
public class MainActivity extends AppCompatActivity {
    // 加载.so库（库名规则：libnative-lib.so → 写"native-lib"）
    static {
        System.loadLibrary("native-lib");
    }
    // 声明native方法
    public native String getHelloFromCpp();
    // 调用native方法
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        String result = getHelloFromCpp();
        Log.d("NDK", "Result: " + result);
    }
}
```

**四、优化建议：减小APK体积**

生成多个ABI的.so库会增大APK体积，可通过以下方式优化。

只保留主流ABI：优先保留arm64-v8a和armeabi-v7a（覆盖95%以上真机），删除x86/x86\_64（仅模拟器调试用，可通过AAB单独提供）。

使用Android App Bundle（AAB）：Google Play会根据用户设备架构，自动分发对应ABI的.so库，避免冗余下载。

开启编译优化：Release模式下通过-O3减小.so体积：CMake：在cmake配置中添加cppFlags "-O3"，ndk-build：在Android.mk中添加LOCAL\_CFLAGS "-O3"。

**五、总结**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/37-100001446.png)

## 六、高级主题

6.1、如何在NDK中进行多线程编程？（例如：使用pthread库）

NDK中多线程编程的核心依赖pthread库（POSIX线程标准，Android系统原生支持，无需额外引入），通过创建线程、同步线程（互斥锁、条件变量）、管理线程生命周期实现并发逻辑，相比Java线程，NDK线程更接近系统底层，性能开销更低，适用于密集型计算场景，以下是完整实操流程与原理说明。

**一、核心原理**

pthread库通过一系列标准API实现线程管理，核心机制包括：

线程创建：通过pthread\_create创建新线程，指定线程执行函数与参数。

线程同步：使用互斥锁（pthread\_mutex\_t）保证临界区资源互斥访问，避免数据竞争，使用条件变量（pthread\_cond\_t）实现线程间通信（如等待/唤醒）。

线程终止：通过pthread\_join等待线程结束（阻塞），或pthread\_exit主动终止线程，也可通过pthread\_cancel取消线程（需谨慎使用）。

**二、实操步骤（以创建多线程计算为例）**

2.1、配置CMakeLists.txt（确保链接pthread库）

```bash
Android的pthread库已集成在NDK中，只需在target_link_libraries中添加-lpthread即可：
add_library(
        native-thread
        SHARED
        thread_demo.cpp
)
# 链接pthread库（Android系统原生支持）
target_link_libraries(
        native-thread
        ${log-lib}
        -lpthread  # 链接pthread库
)
```

2.2、编写多线程代码

示例：创建2个线程并行计算，通过互斥锁保护共享变量，计算完成后汇总结果。

```cpp
#include <jni.h>
#include <string>
#include <pthread.h>
#include <android/log.h>
#define LOG_TAG "NDK-Thread"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)

// 共享数据结构（线程间共享的计算任务与结果）
typedef struct {
    int start;          // 计算起始值
    int end;            // 计算结束值
    long long result;   // 线程计算结果
    pthread_mutex_t* mutex;  // 互斥锁（保护全局结果汇总）
    long long* total;   // 全局汇总结果
} ThreadData;
// 线程执行函数（必须是void* (*)(void*)类型）
void* calculateTask(void* arg) {
    ThreadData* data = (ThreadData*)arg;
    long long sum = 0;
    // 线程计算逻辑：累加start到end的所有整数
    for (int i = data->start; i <= data->end; i++) {
        sum += i;
    }
    data->result = sum;
    LOGD("线程计算完成：start=%d, end=%d, result=%lld", data->start, data->end, sum);
    // 互斥锁保护全局结果汇总（临界区）
    pthread_mutex_lock(data->mutex);
    *(data->total) += sum;
    pthread_mutex_unlock(data->mutex);
    // 释放线程数据内存
    free(data);
    pthread_exit(NULL);  // 终止线程
    return NULL;
}
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_startMultiThreadCalculation(JNIEnv* env, jobject thiz) {
    // 1. 初始化互斥锁
    pthread_mutex_t mutex;
    if (pthread_mutex_init(&mutex, NULL) != 0) {
        LOGD("互斥锁初始化失败");
        return env->NewStringUTF("互斥锁初始化失败");
    }
    // 2. 初始化全局汇总结果
    long long total = 0;
    // 3. 创建2个线程，分别计算1-50000000和50000001-100000000
    pthread_t thread1, thread2;
    // 线程1数据
    ThreadData* data1 = (ThreadData*)malloc(sizeof(ThreadData));
    data1->start = 1;
    data1->end = 50000000;
    data1->mutex = &mutex;
    data1->total = &total;
    // 线程2数据
    ThreadData* data2 = (ThreadData*)malloc(sizeof(ThreadData));
    data2->start = 50000001;
    data2->end = 100000000;
    data2->mutex = &mutex;
    data2->total = &total;
    // 4. 启动线程
    if (pthread_create(&thread1, NULL, calculateTask, data1) != 0) {
        LOGD("线程1创建失败");
        return env->NewStringUTF("线程1创建失败");
    }
    if (pthread_create(&thread2, NULL, calculateTask, data2) != 0) {
        LOGD("线程2创建失败");
        return env->NewStringUTF("线程2创建失败");
    }
    // 5. 等待线程结束（阻塞主线程）
    pthread_join(thread1, NULL);
    pthread_join(thread2, NULL);
    // 6. 销毁互斥锁
    pthread_mutex_destroy(&mutex);
    // 7. 返回结果
    char result[100];
    sprintf(result, "多线程计算完成，1-100000000的和为：%lld", total);
    return env->NewStringUTF(result);
}
```

**三、关键注意事项**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/38-100001445.png)

6.2、如何在NDK中处理文件I/O操作？

NDK中的文件I/O操作基于标准C/C++文件操作API（如fopen、fread、fwrite）和POSIX文件API（如open、read、write），同时需注意Android系统的文件权限机制（如沙箱目录、外部存储权限），核心流程是**“确定文件路径→打开文件→读写操作→关闭文件”**，以下是详细说明。

**一、核心知识点**

**1.1、Android文件路径（NDK可访问的合法路径）**

应用私有目录（沙箱目录，无需权限）：内部存储私有目录：/data/data/<包名>/files/（通过Java层getFilesDir()获取路径后传递给NDK）。

内部存储缓存目录：/data/data/<包名>/cache/（通过Java层getCacheDir()获取）。

外部存储（需权限，Android 6.0+需动态申请）：外部存储私有目录：/storage/emulated/0/Android/data/<包名>/files/（Java层getExternalFilesDir(null)获取）。

外部存储公共目录：/storage/emulated/0/Documents/等（需申请READ\_EXTERNAL\_STORAGE/WRITE\_EXTERNAL\_STORAGE权限）。

注意：NDK无法直接获取Android系统目录路径，需通过JNI从Java层传递路径字符串。

**1.2、两种文件I/O API对比**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/39-100001443.png)

**二、实操案例**

**2.1、标准C/C++ API实现文件读写（文本文件）**

示例：从Java层获取应用私有目录路径，在NDK中写入文本内容并读取验证。

```cpp
#include <jni.h>
#include <string>
#include <cstdio>
#include <android/log.h>
#define LOG_TAG "NDK-FileIO"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)
// 写入文本文件
void writeTextFile(const char* filePath, const char* content) {
    // 打开文件："w"表示写入模式（若文件存在则覆盖，不存在则创建）
    FILE* file = fopen(filePath, "w");
    if (file == NULL) {
        LOGD("文件打开失败：%s", filePath);
        return;
    }
    // 写入内容
    fwrite(content, sizeof(char), strlen(content), file);
    LOGD("文件写入成功，内容：%s", content);
    // 关闭文件（必须关闭，避免资源泄露）
    fclose(file);
}
// 读取文本文件
char* readTextFile(const char* filePath) {
    FILE* file = fopen(filePath, "r");
    if (file == NULL) {
        LOGD("文件打开失败：%s", filePath);
        return NULL;
    }
    // 计算文件大小
    fseek(file, 0, SEEK_END);  // 移动到文件末尾
    long fileSize = ftell(file);  // 获取文件大小
    fseek(file, 0, SEEK_SET);  // 移动回文件开头
    // 分配内存存储文件内容（+1用于存储字符串结束符'\0'）
    char* content = (char*)malloc(fileSize + 1);
    if (content == NULL) {
        LOGD("内存分配失败");
        fclose(file);
        return NULL;
    }
    // 读取文件内容
    fread(content, sizeof(char), fileSize, file);
    content[fileSize] = '\0';  // 添加字符串结束符
    LOGD("文件读取成功，大小：%ld字节，内容：%s", fileSize, content);
    fclose(file);
    return content;
}

extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_ndkFileIOOperation(JNIEnv* env, jobject thiz, jstring jFilePath) {
    // 1. 将Java字符串（文件路径）转换为C字符串
    const char* filePath = env->GetStringUTFChars(jFilePath, NULL);
    if (filePath == NULL) {
        return env->NewStringUTF("文件路径转换失败");
    }
    // 2. 写入文件内容
    const char* content = "NDK File I/O 操作示例：这是写入的文本内容";
    writeTextFile(filePath, content);
    // 3. 读取文件内容
    char* readContent = readTextFile(filePath);
    if (readContent == NULL) {
        env->ReleaseStringUTFChars(jFilePath, filePath);
        return env->NewStringUTF("文件读取失败");
    }
    // 4. 释放资源
    env->ReleaseStringUTFChars(jFilePath, filePath);
    jstring result = env->NewStringUTF(readContent);
    free(readContent);  // 释放读取内容的内存
    return result;
}
```

**2.2、POSIX API实现文件读写（二进制文件）**

示例：写入二进制数据（结构体）并读取：

```cpp
#include <jni.h>
#include <string>
#include <unistd.h>
#include <fcntl.h>
#include <android/log.h>
#define LOG_TAG "NDK-FileIO-POSIX"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)
// 定义二进制数据结构体
typedef struct {
    int id;
    char name[20];
    float score;
} Student;
// 写入二进制文件（POSIX API）
void writeBinaryFile(const char* filePath) {
    // 打开文件：O_WRONLY（只写）| O_CREAT（创建）| O_TRUNC（覆盖），权限644
    int fd = open(filePath, O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) {
        LOGD("文件打开失败：%s", filePath);
        return;
    }
    // 准备二进制数据
    Student student = {101, "Zhang San", 95.5};
    // 写入数据（无缓冲区，直接写入）
    ssize_t writeSize = write(fd, &student, sizeof(Student));
    if (writeSize == sizeof(Student)) {
        LOGD("二进制文件写入成功：id=%d, name=%s, score=%.1f", student.id, student.name, student.score);
    } else {
        LOGD("二进制文件写入失败");
    }
    // 关闭文件描述符
    close(fd);
}
// 读取二进制文件（POSIX API）
void readBinaryFile(const char* filePath) {
    int fd = open(filePath, O_RDONLY);  // 只读模式打开
    if (fd == -1) {
        LOGD("文件打开失败：%s", filePath);
        return;
    }
    Student student;
    ssize_t readSize = read(fd, &student, sizeof(Student));
    if (readSize == sizeof(Student)) {
        LOGD("二进制文件读取成功：id=%d, name=%s, score=%.1f", student.id, student.name, student.score);
    } else {
        LOGD("二进制文件读取失败");
    }
    close(fd);
}
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_ndkPosixFileIO(JNIEnv* env, jobject thiz, jstring jFilePath) {
    const char* filePath = env->GetStringUTFChars(jFilePath, NULL);
    if (filePath == NULL) {
        return env->NewStringUTF("文件路径转换失败");
    }
    writeBinaryFile(filePath);
    readBinaryFile(filePath);
    env->ReleaseStringUTFChars(jFilePath, filePath);
    return env->NewStringUTF("POSIX API 二进制文件操作完成");
}
```

**三、关键注意事项**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/40-100001444.png)

### 6.3、如何在NDK中使用Android提供的系统API？（例如：日志输出 \_\_android\_log\_print）

Android系统为NDK提供了一系列原生系统API，封装在NDK的android/头文件中，涵盖日志输出、资产管理、传感器、图形图像等功能，使用这些API的核心步骤是**“引入对应头文件→链接系统库→调用API”**，以下以最常用的日志输出为例，详细说明使用方法与原理。

**一、核心原理**

Android NDK的系统API本质是Android系统底层服务的原生接口，通过NDK工具链编译后，链接到Android系统库（如日志库liblog.so），实现与系统服务的交互，例如，日志输出API\_\_android\_log\_print最终会将日志发送到Android的日志系统（logd守护进程），可通过logcat命令查看。

**二、实操案例：日志输出API使用**

**2.1、配置CMakeLists.txt（链接日志库）**

Android日志功能封装在liblog.so系统库中，需在CMakeLists.txt中通过find\_library查找库，并通过target\_link\_libraries链接：

```perl
cmake_minimum_required(VERSION 3.22.1)
project("ndk-android-api")
add_library(
        native-android-api
        SHARED
        android_api_demo.cpp
)
# 1. 查找Android日志库（liblog.so）
find_library(
        log-lib  # 变量名：存储找到的日志库路径
        log      # 系统库名（无需写lib前缀和.so后缀）
)
# 2. 链接日志库到目标库
target_link_libraries(
        native-android-api
        ${log-lib}  # 链接日志库，使__android_log_print可用
)
```

**2.2、编写日志输出代码**

在C/C++代码中引入android/log.h头文件，使用\_\_android\_log\_print函数输出日志，同时可封装日志宏简化使用：

```cpp
#include <jni.h>
#include <string>
// 引入Android日志头文件
#include <android/log.h>
// 封装日志宏（简化调用，指定日志标签和级别）
#define LOG_TAG "NDK-Android-API"
// 调试级日志（ANDROID_LOG_DEBUG）
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)
// 信息级日志（ANDROID_LOG_INFO）
#define LOGI(...) __android_log_print(ANDROID_LOG_INFO, LOG_TAG, __VA_ARGS__)
// 错误级日志（ANDROID_LOG_ERROR）
#define LOGE(...) __android_log_print(ANDROID_LOG_ERROR, LOG_TAG, __VA_ARGS__)

extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_useAndroidLogApi(JNIEnv* env, jobject thiz) {
    // 输出不同级别的日志
    LOGD("这是调试级日志：NDK调用Android日志API");
    LOGI("这是信息级日志：当前调用的JNI方法是useAndroidLogApi");
    LOGE("这是错误级日志：模拟一个错误场景（示例）");
    // 日志中输出变量值（支持格式化，类似printf）
    int a = 100;
    float b = 3.14f;
    const char* str = "日志格式化输出示例";
    LOGD("变量值：a=%d, b=%.2f, str=%s", a, b, str);
    return env->NewStringUTF("NDK Android日志API使用完成，可通过logcat查看日志");
}
```

**2.3、查看日志**

通过Android Studio的Logcat面板查看日志，筛选条件设置为日志标签NDK-Android-API，即可看到输出的日志内容，也可通过命令行执行adb logcat -s NDK-Android-API查看。

**三、其他常用Android系统API示例**

3.1、资产管理API（读取APK中的assets文件）

Android的资产管理API（AAssetManager）用于读取APK中assets目录下的文件，需通过Java层传递AssetManager对象到NDK：

```cpp
#include <jni.h>
#include <string>
#include <android/log.h>
// 引入资产管理头文件
#include <android/asset_manager.h>
#include <android/asset_manager_jni.h>
#define LOG_TAG "NDK-Asset"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)

extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_readAssetsFile(JNIEnv* env, jobject thiz, jobject jAssetManager) {
    // 1. 将Java的AssetManager转换为NDK的AAssetManager
    AAssetManager* assetManager = AAssetManager_fromJava(env, jAssetManager);
    if (assetManager == NULL) {
        LOGD("AAssetManager转换失败");
        return env->NewStringUTF("AAssetManager转换失败");
    }
    // 2. 打开assets目录下的文件（"test.txt"）
    // 打开模式：AASSET_MODE_BUFFER（读取到缓冲区）、AASSET_MODE_STREAMING（流式读取）
    AAsset* asset = AAssetManager_open(assetManager, "test.txt", AASSET_MODE_BUFFER);
    if (asset == NULL) {
        LOGD("打开assets文件失败");
        return env->NewStringUTF("打开assets文件失败");
    }
    // 3. 读取文件内容
    const char* content = (const char*)AAsset_getBuffer(asset);
    off_t fileSize = AAsset_getLength(asset);
    LOGD("读取assets文件成功，大小：%lld字节，内容：%s", (long long)fileSize, content);
    // 4. 关闭资源
    AAsset_close(asset);
    return env->NewStringUTF(content);
}
```

**配置说明：**无需额外链接系统库（AAssetManager相关功能已集成在NDK核心库中）。

**四、关键注意事项**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/41-100001451.png)

### 6.4、如何在NDK中集成第三方C/C++库？（例如：OpenCV, FFmpeg）

NDK集成第三方C/C++库的核心是“**获取适配Android的库文件（.so/.a）→ 配置CMakeLists.txt关联库文件、头文件→ 调用库接口**”，第三方库分为“预编译库”（已编译好的.so/.a文件）和“源码库”（需通过CMake一起编译），以下以OpenCV（预编译库）和FFmpeg（源码库）为例，详细说明集成流程。

**一、核心知识点**

**第三方库类型：**

预编译库：已针对Android不同ABI编译好的动态库（.so）或静态库（.a），集成简单，无需编译源码，缺点是灵活性低，无法定制功能。

源码库：提供完整C/C++源码，需通过CMake配置后与项目一起编译，优点是可定制功能（如裁剪模块），适配性好，缺点是编译复杂，耗时较长。

**集成核心步骤：**

1、准备库文件：获取对应ABI的库文件（.so/.a）和头文件（.h）。

2、 配置CMakeLists.txt：指定头文件路径（让编译器找到库的头文件）。

3、声明第三方库（动态库用IMPORTED标记，静态库直接关联）。

4、链接第三方库到项目目标库。

5、调用库接口：在NDK代码中引入头文件，调用第三方库的函数。

**实操案例一：集成OpenCV预编译库（动态库.so）**

OpenCV是开源计算机视觉库，提供Android预编译库，集成步骤如下。

**准备OpenCV库文件：**

下载OpenCV Android SDK：从OpenCV官网（https://opencv.org/releases/）下载对应版本的Android SDK，解压后得到sdk/native/目录。

提取所需文件：头文件：sdk/native/jni/include/（所有ABI共用）。

动态库：sdk/native/libs/\[ABI\]/libopencv\_java4.so（按需提取armeabi-v7a、arm64-v8a等ABI）。

项目中放置文件：在app/src/main/cpp/目录下创建thirdparty/opencv/目录，结构如下：

```makefile
cpp/
└── thirdparty/
    └── opencv/
        ├── include/          # OpenCV头文件
        │   └── opencv2/
        └── libs/             # OpenCV动态库
            ├── armeabi-v7a/
            │   └── libopencv_java4.so
            └── arm64-v8a/
                └── libopencv_java4.so
```

**配置CMakeLists.txt：**

```bash
cmake_minimum_required(VERSION 3.22.1)
project("ndk-opencv-demo")
# 1. 设置OpenCV头文件路径
set(OPENCV_INCLUDE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/thirdparty/opencv/include)
# 2. 设置OpenCV动态库路径（按当前构建ABI选择）
set(OPENCV_LIB_DIR ${CMAKE_CURRENT_SOURCE_DIR}/thirdparty/opencv/libs/${CMAKE_ANDROID_ARCH_ABI})
# 3. 声明项目目标库
add_library(
        native-opencv
        SHARED
        opencv_demo.cpp
)
# 4. 引入OpenCV头文件
target_include_directories(
        native-opencv
        PRIVATE
        ${OPENCV_INCLUDE_DIR}
)
# 5. 声明OpenCV动态库（导入预编译库）
add_library(
        opencv_java4  # 库名（与.so文件名一致，去掉lib前缀）
        SHARED
        IMPORTED  # 标记为导入库（非当前项目编译）
)
# 6. 指定OpenCV动态库的路径
set_target_properties(
        opencv_java4
        PROPERTIES
        IMPORTED_LOCATION ${OPENCV_LIB_DIR}/libopencv_java4.so
)
# 7. 链接OpenCV库和系统库
find_library(
        log-lib
        log
)
target_link_libraries(
        native-opencv
        opencv_java4  # 链接OpenCV预编译库
        ${log-lib}    # 链接日志库
)
```

**调用OpenCV接口（示例：图像灰度化）：**

```cpp
#include <jni.h>
#include <string>
#include <android/log.h>
// 引入OpenCV头文件
#include <opencv2/core/core.hpp>
#include <opencv2/imgproc/imgproc.hpp>
#define LOG_TAG "NDK-OpenCV"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)
using namespace cv;

extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_opencvGrayScale(JNIEnv* env, jobject thiz,
                                                     jlong jSrcMatAddr, jlong jDstMatAddr) {
    // 将Java层传递的Mat地址转换为OpenCV的Mat对象
    Mat* srcMat = (Mat*)jSrcMatAddr;
    Mat* dstMat = (Mat*)jDstMatAddr;
    // 调用OpenCV接口进行灰度化转换（BGR转GRAY）
    cvtColor(*srcMat, *dstMat, COLOR_BGR2GRAY);
    LOGD("OpenCV灰度化处理完成");
}
```

说明：Java层需通过OpenCV Android SDK的Mat对象存储图像数据，并将对象地址传递给NDK。

**实操案例二：集成FFmpeg源码库**

FFmpeg是开源音视频处理库，通常需集成源码库（可定制裁剪），集成步骤如下。

准备FFmpeg源码：

下载FFmpeg源码：从FFmpeg官网（https://ffmpeg.org/download.html）下载源码包（如ffmpeg-6.1.tar.gz），解压后得到源码目录。

裁剪与配置：通过FFmpeg的configure脚本配置编译参数（如指定Android NDK工具链、裁剪不需要的模块），生成Makefile。

编译源码：执行make命令编译生成对应ABI的静态库（.a）（FFmpeg通常编译为静态库集成，避免动态库依赖问题）。

项目中放置文件：在app/src/main/cpp/thirdparty/ffmpeg/目录下放置编译后的头文件和静态库，结构如下：

```makefile
cpp/
└── thirdparty/
    └── ffmpeg/
        ├── include/          # FFmpeg头文件
        │   └── libavcodec/
        │   ├── libavformat/
        │   └── ...
        └── libs/             # FFmpeg静态库
            ├── armeabi-v7a/
            │   ├── libavcodec.a
            │   ├── libavformat.a
            │   └── ...
            └── arm64-v8a/
                └── ...
```

**配置CMakeLists.txt：**

```bash
cmake_minimum_required(VERSION 3.22.1)
project("ndk-ffmpeg-demo")
# 1. 设置FFmpeg头文件和库文件路径
set(FFMPEG_INCLUDE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/thirdparty/ffmpeg/include)
set(FFMPEG_LIB_DIR ${CMAKE_CURRENT_SOURCE_DIR}/thirdparty/ffmpeg/libs/${CMAKE_ANDROID_ARCH_ABI})
# 2. 声明项目目标库
add_library(
        native-ffmpeg
        SHARED
        ffmpeg_demo.cpp
)
# 3. 引入FFmpeg头文件
target_include_directories(
        native-ffmpeg
        PRIVATE
        ${FFMPEG_INCLUDE_DIR}
)
# 4. 链接FFmpeg静态库（FFmpeg由多个静态库组成，需全部链接）
target_link_libraries(
        native-ffmpeg
        # FFmpeg核心静态库
        ${FFMPEG_LIB_DIR}/libavcodec.a
        ${FFMPEG_LIB_DIR}/libavformat.a
        ${FFMPEG_LIB_DIR}/libavutil.a
        ${FFMPEG_LIB_DIR}/libswscale.a
        ${FFMPEG_LIB_DIR}/libswresample.a
        # Android系统库（FFmpeg依赖）
        -lz  # zlib库（压缩相关）
        -landroid  # Android系统库
        ${log-lib}  # 日志库
)
```

**调用FFmpeg接口（示例：获取FFmpeg版本）：**

```cpp
#include <jni.h>
#include <string>
#include <android/log.h>
// 引入FFmpeg头文件
#include <libavutil/version.h>
#include <libavcodec/avcodec.h>
#define LOG_TAG "NDK-FFmpeg"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)

extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_getFFmpegVersion(JNIEnv* env, jobject thiz) {
    // 调用FFmpeg接口获取版本信息
    const char* version = av_version_info();
    LOGD("FFmpeg版本：%s", version);
    // 获取FFmpeg编译配置信息
    const char* config = avcodec_configuration();
    LOGD("FFmpeg编译配置：%s", config);
    return env->NewStringUTF(version);
}
```

**说明：**FFmpeg源码编译时需指定--enable-shared=no生成静态库，集成时需链接所有依赖的静态库（如libavcodec.a、libavformat.a等）。

**四、关键注意事项**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/42-100001450.png)

6.5、如何优化NDK程序的性能？（例如：减少JNI调用次数、使用合适的数据结构、利用编译器优化选项）

NDK程序性能优化的核心目标是**“降低跨层开销、提升代码执行效率、减少资源占用”**，需从JNI交互、编译器配置、代码实现、资源管理等多维度入手，以下是结合技术原理的详细优化策略与实操方案。

**一、减少JNI调用开销（跨层交互优化）**

JNI调用存在固定开销（参数转换、线程状态切换、JVM上下文切换），频繁调用会显著降低性能，这是NDK优化的核心切入点。

**1.1、批量处理数据，减少调用频次**

避免单次传递少量数据的循环调用，改为“批量传递+批量处理”，例如：将1000次单个int值传递，改为一次传递int数组到NDK，在C/C++中完成循环处理。

```cpp
#include <jni.h>
#include <android/log.h>
#define LOG_TAG "NDK-Optimize"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)

// 优化后：批量处理int数组
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_batchProcess(JNIEnv* env, jobject thiz, jintArray jArray) {
    // 1. 获取数组指针（避免重复调用）
    jint* arr = env->GetIntArrayElements(jArray, NULL);
    if (arr == NULL) return;
    jsize length = env->GetArrayLength(jArray);
    // 2. NDK内批量处理（仅1次JNI调用，替代1000次单次调用）
    for (int i = 0; i < length; i++) {
        arr[i] = arr[i] * 2 + 5; // 业务逻辑示例
    }
    // 3. 释放资源（0表示提交修改）
    env->ReleaseIntArrayElements(jArray, arr, 0);
}
```

**1.2、缓存JNI关键ID（方法ID/字段ID）**

GetMethodID、GetFieldID等获取Java元素ID的操作开销较大，需在JNI\_OnLoad（库加载时，仅执行一次）中缓存，避免每次调用时重复获取。

```cpp
#include <jni.h>
// 全局变量缓存ID
jmethodID g_updateProgressId = NULL;
jclass g_MainActivityClass = NULL;
// JNI库加载时调用（仅一次）
JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM* vm, void* reserved) {
    JNIEnv* env = NULL;
    if (vm->GetEnv((void**)&env, JNI_VERSION_1_6) != JNI_OK) {
        return JNI_ERR;
    }
    // 1. 查找类并创建全局引用（避免被GC回收）
    jclass clazz = env->FindClass("com/example/ndkdemo/MainActivity");
    g_MainActivityClass = (jclass)env->NewGlobalRef(clazz);
    env->DeleteLocalRef(clazz);
    // 2. 缓存方法ID（方法签名：(I)V 表示参数int，返回void）
    g_updateProgressId = env->GetMethodID(g_MainActivityClass, "updateProgress", "(I)V");
    return JNI_VERSION_1_6;
}
// JNI库卸载时释放资源
JNIEXPORT void JNICALL JNI_OnUnload(JavaVM* vm, void* reserved) {
    JNIEnv* env = NULL;
    if (vm->GetEnv((void**)&env, JNI_VERSION_1_6) != JNI_OK) {
        return;
    }
    env->DeleteGlobalRef(g_MainActivityClass);
}
// 优化后：使用缓存的方法ID调用Java方法
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_doTask(JNIEnv* env, jobject thiz) {
    for (int i = 0; i < 100; i++) {
        // 直接使用缓存的ID，无需重复获取
        env->CallVoidMethod(thiz, g_updateProgressId, i);
    }
}
```

**二、利用编译器优化选项**

通过CMake/ndk-build配置编译器优化参数，让编译器对代码进行自动优化（冗余消除、循环优化、指令重排等），零代码修改即可提升性能。

**2.1、配置优化级别（核心选项）**

编译器通过 -O系列选项控制优化级别，NDK推荐配置：

O0：无优化（默认，调试模式用，保留代码结构）。

O1：基础优化（消除冗余代码，性能提升明显，不影响调试）。

O2：中度优化（推荐Release模式，增加循环展开、指令重排）。

O3：高级优化（最大化性能，增加函数内联、向量优化，可能增大库体积）。

Os：体积优化（在O2基础上压缩体积，适合APK瘦身场景）。

CMake配置示例（Release模式启用O3优化）：

```makefile
if(CMAKE_BUILD_TYPE STREQUAL "Release")
    # 开启O3优化，去除调试信息（-s）
    target_compile_options(native-lib PRIVATE -O3 -s)
    # 启用链接时优化（进一步提升性能）
    target_link_options(native-lib PRIVATE -flto)
endif()
```

**2.2、架构指令集优化**

针对目标CPU架构启用扩展指令集（如ARM的NEON、x86的SSE），利用硬件特性提升计算效率（适合图像处理、矩阵运算等场景）。

```makefile
# 针对ARM架构启用NEON指令集
if(CMAKE_ANDROID_ARCH_ABI STREQUAL "armeabi-v7a" OR CMAKE_ANDROID_ARCH_ABI STREQUAL "arm64-v8a")
    target_compile_options(native-lib PRIVATE -mfpu=neon -mfloat-abi=softfp)
    # 启用NEON优化宏
    target_compile_definitions(native-lib PRIVATE __ARM_NEON__)
endif()
```

**三、代码层优化（数据结构与算法）**

选择合适的数据结构和算法，减少不必要的计算和内存操作，是性能优化的根本。

**3.1、优先使用高效数据结构**

频繁查找场景：用unordered\_map（哈希表，O(1)查找）替代map（红黑树，O(log n)查找）。

有序遍历场景：用vector（连续内存，缓存友好）替代list（链表，内存碎片多）。

避免频繁扩容：提前预估容器大小（如 vector.reserve(1000)），减少动态扩容的内存拷贝开销。

**3.2、减少内存拷贝与临时对象**

使用引用（&）或指针传递大对象，避免值传递导致的完整拷贝。

C++中用emplace\_back替代push\_back，直接在容器内构造对象，避免临时对象产生。

复用缓冲区：对于频繁读写的场景（如网络通信、文件I/O），复用固定大小的缓冲区，避免每次创建新缓冲区。

**四、其他优化策略**

异步化处理：将耗时操作（如文件读写、网络请求）放在NDK线程中执行，避免阻塞Java主线程。

减少锁竞争：多线程场景中，用细粒度锁（如局部锁）替代全局锁，或用无锁数据结构（如原子变量std::atomic）。

避免浮点运算：嵌入式设备中整数运算比浮点运算快，可通过“放大整数+移位”替代浮点计算（如0.1f \* x改为x / 10）。

6.6、NDK开发中如何进行内存管理？如何避免内存泄漏？

NDK内存管理的核心是“**区分内存分配区域（栈/堆/JVM堆）、严格遵循‘分配-释放’成对原则**”，NDK内存泄漏的主要原因是“**堆内存未释放、全局引用未回收、资源句柄未关闭**”，以下是详细的管理方案与防泄漏技巧。

**一、NDK内存分配的三大区域**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/43-100001447.png)

**二、核心内存管理规范**

**2.1、C/C++堆内存：严格“分配-释放”成对**

最常见的内存泄漏场景是“malloc/new分配后未free/delete”，需遵循如下。

分配与释放对应：malloc ↔ free、new ↔ delete、new\[\] ↔ delete\[\]（不可混用，如new分配用free释放会导致内存泄漏）。

避免野指针：释放内存后将指针置为NULL（如 free(p); p = NULL;），防止重复释放或访问已释放内存。

使用智能指针（C++11+）：用 std::unique\_ptr、std::shared\_ptr 自动管理内存，避免手动释放（推荐在C++代码中使用）。

```objectivec
#include <jni.h>
#include <memory> // 智能指针头文件

// 1. 手动管理内存（需严格成对）
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_manualMemManage(JNIEnv* env, jobject thiz) {
    char* buf = (char*)malloc(1024); // 分配堆内存
    if (buf == NULL) {
        return env->NewStringUTF("内存分配失败");
    }
    // 业务逻辑：复制字符串
    strcpy(buf, "手动内存管理示例");
    jstring result = env->NewStringUTF(buf);
    free(buf); // 必须释放，否则内存泄漏
    buf = NULL; // 置空避免野指针
    return result;
}
// 2. 智能指针自动管理内存（推荐）
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_smartMemManage(JNIEnv* env, jobject thiz) {
    // unique_ptr：独占所有权，自动释放内存
    std::unique_ptr<char[]> buf(new char[1024]);
    strcpy(buf.get(), "智能指针内存管理示例"); // get()获取原始指针
    // 无需手动释放，unique_ptr析构时自动delete[]
    return env->NewStringUTF(buf.get());
}
```

**2.2、JNI引用管理：区分局部/全局引用**

JNI引用是连接C/C++与Java对象的桥梁，管理不当会导致JVM对象无法被GC回收，进而引发内存泄漏。

局部引用（Local Reference）：产生：FindClass、NewObject、GetObjectField等JNI函数默认返回局部引用。

生命周期：当前JNI方法调用期间有效，方法返回后自动回收。

注意：避免在循环中创建大量局部引用（如循环调用 NewStringUTF），可通过DeleteLocalRef手动提前释放。

全局引用（Global Reference）：产生：通过NewGlobalRef手动创建（用于跨JNI方法引用Java对象）。

生命周期：手动创建后，直到调用DeleteGlobalRef才释放。

注意：必须在不使用时手动释放，否则Java对象永久无法被GC回收（常见泄漏点）。

```cpp
#include <jni.h>
jobject g_globalObj = NULL; // 全局引用

extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_createGlobalRef(JNIEnv* env, jobject thiz) {
    // 1. 创建局部引用
    jclass clazz = env->FindClass("com/example/ndkdemo/DataBean");
    jobject localObj = env->NewObject(clazz, env->GetMethodID(clazz, "<init>", "()V"));
    // 2. 创建全局引用（跨方法使用）
    g_globalObj = env->NewGlobalRef(localObj);
    // 3. 提前释放局部引用
    env->DeleteLocalRef(clazz);
    env->DeleteLocalRef(localObj);
}
extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_deleteGlobalRef(JNIEnv* env, jobject thiz) {
    // 4. 不使用时必须释放全局引用
    if (g_globalObj != NULL) {
        env->DeleteGlobalRef(g_globalObj);
        g_globalObj = NULL;
    }
}
```

**2.3、资源句柄管理：关闭也是释放**

NDK中的文件描述符、数据库连接、网络套接字等“资源句柄”本质也是内存资源，需手动关闭。

文件操作：fopen → fclose、open → close。

资产管理：AAssetManager\_open → AAsset\_close。

网络/数据库：socket → close、数据库连接 → sqlite3\_close。

```cpp
#include <jni.h>
#include <cstdio>
#include <android/log.h>
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, "NDK-Mem", __VA_ARGS__)

extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_fileHandleManage(JNIEnv* env, jobject thiz, jstring jPath) {
    const char* path = env->GetStringUTFChars(jPath, NULL);
    if (path == NULL) return;
    // 打开文件（获取句柄）
    FILE* file = fopen(path, "r");
    if (file != NULL) {
        char buf[128];
        fread(buf, sizeof(char), 128, file);
        LOGD("读取文件内容：%s", buf);
        fclose(file); // 必须关闭，否则句柄泄漏（占用系统资源）
    }
    env->ReleaseStringUTFChars(jPath, path); // 释放JNI字符串引用
}
```

**三、内存泄漏检测与排查**

**3.1、工具检测**

Android Studio Profiler：通过“Memory”面板查看内存占用趋势，检测是否存在持续增长（泄漏特征），支持查看Native内存分配详情（需开启Native内存跟踪）。

Valgrind（Android NDK版）：强大的C/C++内存检测工具，可定位具体的内存泄漏位置（如“未释放的malloc分配”），适合复杂项目。

AddressSanitizer（ASAN）：NDK r16+支持，编译时添加-fsanitize=address选项，运行时自动检测内存泄漏、缓冲区溢出等问题，直接输出错误堆栈。

**3.2、代码层排查技巧**

标记追踪法：在关键内存分配/释放处添加日志（如LOGD("malloc: %p", p);），运行后通过日志分析是否存在“分配后未释放”。

排查全局引用：梳理所有NewGlobalRef调用，确保每个都有对应的DeleteGlobalRef。

简化测试：将项目拆分为最小化测试用例，逐步排除无泄漏模块，定位泄漏代码块。

### 6.7、如何处理NDK中的Unicode字符串？

NDK中字符串处理的核心矛盾是“Java的Unicode（UTF-16）编码”与“C/C++的多编码（UTF-8/GBK等）”不兼容，需通过JNI提供的字符串转换函数，实现两种编码的安全转换，避免乱码或内存问题，以下是详细处理方案。

**一、核心概念：编码差异**

Java字符串：内部采用UTF-16编码（16位字符，char类型占2字节），对应JNI中的jstring类型。

C/C++字符串：默认是多字节编码（如UTF-8、GBK），对应char\*（多字节字符串）或wchar\_t\*（宽字符字符串，Windows占2字节，Linux/Android占4字节，不通用）。

关键原则：NDK中处理字符串必须显式进行编码转换，不可直接将jstring强制转换为char\*。

**二、核心转换函数（JNI提供）**

JNI提供了4个核心函数实现jstring与char\*的转换，覆盖“UTF-16 ↔ UTF-8”“UTF-16 ↔ 本地编码”场景：

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/44-100001448.png)

**三、实操场景：常见字符串处理案例**

**场景一：**Java传递字符串到NDK（jstring → char\*）

最常用场景，通过GetStringUTFChars将Java的UTF-16字符串转换为NDK的UTF-8字符串：

```cpp
#include <jni.h>
#include <string.h>
#include <android/log.h>
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, "NDK-String", __VA_ARGS__)

extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_processStringFromJava(JNIEnv* env, jobject thiz, jstring jStr) {
    if (jStr == NULL) {
        LOGD("传入的字符串为NULL");
        return;
    }
    // 1. 转换jstring → char*（UTF-8）
    // isCopy：输出参数，标识返回的char*是原字符串副本还是直接指针（通常忽略，传NULL）
    const char* cStr = env->GetStringUTFChars(jStr, NULL);
    if (cStr == NULL) {
        LOGD("字符串转换失败");
        return;
    }
    // 2. 处理字符串（业务逻辑）
    LOGD("接收Java字符串：%s，长度：%zu", cStr, strlen(cStr));
    // 示例：拼接字符串
    char buf[256];
    snprintf(buf, sizeof(buf), "NDK处理后：%s", cStr);
    LOGD("拼接结果：%s", buf);
    // 3. 释放内存（必须调用，否则内存泄漏）
    env->ReleaseStringUTFChars(jStr, cStr);
}
```

**场景二：**NDK返回字符串到Java（char\* → jstring）

通过NewStringUTF将NDK的UTF-8字符串转换为Java的UTF-16字符串：

```cpp
#include <jni.h>
#include <string.h>

extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_returnStringToJava(JNIEnv* env, jobject thiz) {
    // 1. NDK中的UTF-8字符串（确保编码正确）
    const char* cStr = "Hello from NDK（中文测试）";
    // 2. 转换char* → jstring（UTF-16）
    jstring jStr = env->NewStringUTF(cStr);
    return jStr; // JVM自动管理jStr的内存
}
```

**场景三：**处理中文/特殊字符（避免乱码）

乱码的核心原因是“编码不匹配”（如将GBK编码的char\*传入NewStringUTF），解决方案：统一编码为UTF-8：NDK中所有字符串处理均使用UTF-8编码。

特殊场景转换：若需处理GBK编码（如读取旧文件），需通过第三方库（如iconv）实现GBK ↔ UTF-8转换。

iconv库集成示例（转换GBK到UTF-8）：

```cpp
#include <jni.h>
#include <iconv.h> // 需集成iconv库

// GBK → UTF-8转换函数
int gbkToUtf8(const char* gbkStr, char* utf8Buf, int bufSize) {
    iconv_t cd = iconv_open("UTF-8", "GBK");
    if (cd == (iconv_t)-1) return -1;
    const char* in = gbkStr;
    size_t inLen = strlen(gbkStr);
    size_t outLen = bufSize;
    // 执行转换
    int ret = iconv(cd, &in, &inLen, &utf8Buf, &outLen);
    iconv_close(cd);
    return ret;
}

extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_processGbkString(JNIEnv* env, jobject thiz, jstring jGbkStr) {
    const char* gbkStr = env->GetStringUTFChars(jGbkStr, NULL);
    if (gbkStr == NULL) return NULL;
    char utf8Buf[256];
    if (gbkToUtf8(gbkStr, utf8Buf, sizeof(utf8Buf)) == 0) {
        env->ReleaseStringUTFChars(jGbkStr, gbkStr);
        return env->NewStringUTF(utf8Buf);
    }
    env->ReleaseStringUTFChars(jGbkStr, gbkStr);
    return env->NewStringUTF("转换失败");
}
```

**场景四：**处理超长字符串（避免缓冲区溢出）

当字符串长度不确定时，需先获取字符串长度，再动态分配缓冲区：

```cpp
#include <jni.h>
#include <malloc.h>
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_ndkdemo_MainActivity_processLongString(JNIEnv* env, jobject thiz, jstring jLongStr) {
    if (jLongStr == NULL) return NULL;
    // 1. 获取字符串长度（UTF-8编码的字节数）
    jsize utf8Len = env->GetStringUTFLength(jLongStr);
    // 2. 动态分配缓冲区（+1用于存储字符串结束符'\0'）
    char* cStr = (char*)malloc(utf8Len + 1);
    if (cStr == NULL) return NULL;
    // 3. 复制字符串（替代GetStringUTFChars，手动管理缓冲区）
    env->GetStringUTFRegion(jLongStr, 0, env->GetStringLength(jLongStr), cStr);
    cStr[utf8Len] = '\0'; // 添加结束符
    // 4. 处理超长字符串（示例：统计长度）
    char resultBuf[64];
    snprintf(resultBuf, sizeof(resultBuf), "超长字符串长度：%d字节", utf8Len);
    // 5. 释放缓冲区
    free(cStr);
    return env->NewStringUTF(resultBuf);
}
```

**四、关键注意事项**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/45-100001449.png)

### 6.8、如何在NDK中实现Java与C/C++之间的复杂对象传递和交互？

Java与NDK复杂对象交互的核心是“**通过JNI反射机制，在C/C++中操作Java对象的字段和方法**”，复杂对象包括JavaBean、集合（List/Map）、数组等，需遵循“**获取类→获取字段/方法ID→操作字段/调用方法**”的流程，以下是详细实操方案。

**一、核心原理：JNI反射机制**

JNI提供了一系列反射相关函数，允许C/C++代码“反向”访问Java类的成员（字段、方法），核心流程如下。

1、获取Java类：通过FindClass（根据类名）或GetObjectClass（根据对象实例）获取 jclass。

2、获取字段/方法ID：通过GetFieldID/GetMethodID（非静态）、GetStaticFieldID/GetStaticMethodID（静态）获取ID。

3、操作字段/调用方法：通过GetXXXField/SetXXXField操作字段，CallXXXMethod调用方法（XXX表示数据类型）。

**关键：**Java字段/方法的“签名”是反射的核心，需通过javap -s 类名命令生成（如Ljava/lang/String；表示String类型）。

**二、实操场景：复杂对象交互案例**

**场景一：JavaBean对象传递与操作**

示例：Java层传递User对象到NDK，C/C++修改对象字段后返回。

**步骤一：**定义JavaBean（User.java）

```typescript
package com.example.ndkdemo;

public class User {
    private String name;
    private int age;
    private boolean isStudent;
    // 构造方法
    public User() {}
    public User(String name, int age, boolean isStudent) {
        this.name = name;
        this.age = age;
        this.isStudent = isStudent;
    }
    // Getter/Setter
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
    public boolean isStudent() { return isStudent; }
    public void setStudent(boolean student) { isStudent = student; }
    // 普通方法
    public String getInfo() {
        return "Name: " + name + ", Age: " + age + ", Student: " + isStudent;
    }
}
```

**步骤二：**NDK中操作User对象

```cpp
#include <jni.h>
#include <android/log.h>
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, "NDK-Object", __VA_ARGS__)

extern "C" JNIEXPORT jobject JNICALL
Java_com_example_ndkdemo_MainActivity_processUserObject(JNIEnv* env, jobject thiz, jobject jUser) {
    if (jUser == NULL) {
        LOGD("User对象为NULL");
        return NULL;
    }
    // 1. 获取User类（通过对象实例）
    jclass userClass = env->GetObjectClass(jUser);
    if (userClass == NULL) {
        LOGD("获取User类失败");
        return NULL;
    }
    // 2. 获取字段ID（私有字段也可访问，需正确的签名）
    // 字段签名：name（String）→ Ljava/lang/String;; age（int）→ I; isStudent（boolean）→ Z
    jfieldID nameFieldId = env->GetFieldID(userClass, "name", "Ljava/lang/String;");
    jfieldID ageFieldId = env->GetFieldID(userClass, "age", "I");
    jfieldID isStudentFieldId = env->GetFieldID(userClass, "isStudent", "Z");
    // 3. 读取User对象的字段值
    jstring jName = (jstring)env->GetObjectField(jUser, nameFieldId);
    jint jAge = env->GetIntField(jUser, ageFieldId);
    jboolean jIsStudent = env->GetBooleanField(jUser, isStudentFieldId);
    // 转换jstring→char*（UTF-8）
    const char* name = env->GetStringUTFChars(jName, NULL);
    LOGD("读取User字段：name=%s, age=%d, isStudent=%d", name, jAge, jIsStudent);
    env->ReleaseStringUTFChars(jName, name);
    // 4. 修改User对象的字段值
    env->SetIntField(jUser, ageFieldId, jAge + 1); // 年龄+1
    env->SetObjectField(jUser, nameFieldId, env->NewStringUTF("NDK-Modified-" + std::string(name))); // 修改姓名
    // 5. 调用User对象的普通方法（getInfo()）
    jmethodID getInfoMethodId = env->GetMethodID(userClass, "getInfo", "()Ljava/lang/String;");
    jstring jInfo = (jstring)env->CallObjectMethod(jUser, getInfoMethodId);
    const char* info = env->GetStringUTFChars(jInfo, NULL);
    LOGD("调用getInfo()返回：%s", info);
    env->ReleaseStringUTFChars(jInfo, info);
    // 6. 释放局部引用
    env->DeleteLocalRef(userClass);
    env->DeleteLocalRef(jName);
    env->DeleteLocalRef(jInfo);
    return jUser; // 返回修改后的对象
}
```

**场景二：NDK中创建Java对象并返回**

示例：C/C++中通过反射创建User对象，设置字段后返回给Java层。

```cpp
#include <jni.h>

extern "C" JNIEXPORT jobject JNICALL
Java_com_example_ndkdemo_MainActivity_createUserObject(JNIEnv* env, jobject thiz) {
    // 1. 获取User类（根据完整类名：包名+类名）
    jclass userClass = env->FindClass("com/example/ndkdemo/User");
    if (userClass == NULL) {
        return NULL;
    }
    // 2. 获取构造方法ID（无参构造：签名()V；有参构造需对应参数签名）
    // 有参构造签名：(Ljava/lang/String;IZ)V（String+int+boolean）
    jmethodID constructorId = env->GetMethodID(userClass, "<init>", "(Ljava/lang/String;IZ)V");
    if (constructorId == NULL) {
        env->DeleteLocalRef(userClass);
        return NULL;
    }
    // 3. 创建User对象（调用有参构造）
    jstring jName = env->NewStringUTF("Tom");
    jint jAge = 20;
    jboolean jIsStudent = JNI_TRUE;
    jobject jUser = env->NewObject(userClass, constructorId, jName, jAge, jIsStudent);
    // 4. 释放局部引用
    env->DeleteLocalRef(userClass);
    env->DeleteLocalRef(jName);
    return jUser;
}
```

**场景三：**集合对象（List）的传递与操作

示例：Java层传递List<User>到NDK，C/C++遍历集合、修改元素。

```cpp
#include <jni.h>
#include <android/log.h>
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, "NDK-List", __VA_ARGS__)

extern "C" JNIEXPORT void JNICALL
Java_com_example_ndkdemo_MainActivity_processUserList(JNIEnv* env, jobject thiz, jobject jList) {
    if (jList == NULL) return;
    // 1. 获取List类和相关方法ID
    jclass listClass = env->GetObjectClass(jList);
    jmethodID sizeMethodId = env->GetMethodID(listClass, "size", "()I"); // List.size()
    jmethodID getMethodId = env->GetMethodID(listClass, "get", "(I)Ljava/lang/Object;"); // List.get(int)
    // 2. 获取List大小并遍历
    jint size = env->CallIntMethod(jList, sizeMethodId);
    LOGD("List大小：%d", size);
    for (int i = 0; i < size; i++) {
        // 3. 获取List中的User对象
        jobject jUser = env->CallObjectMethod(jList, getMethodId, i);
        if (jUser == NULL) continue;
        // 4. 操作User对象（同场景1：获取字段、修改等）
        jclass userClass = env->GetObjectClass(jUser);
        jfieldID nameFieldId = env->GetFieldID(userClass, "name", "Ljava/lang/String;");
        jstring jName = (jstring)env->GetObjectField(jUser, nameFieldId);
        const char* name = env->GetStringUTFChars(jName, NULL);
        LOGD("List元素%d：name=%s", i, name);
        env->ReleaseStringUTFChars(jName, name);
        // 5. 释放局部引用
        env->DeleteLocalRef(userClass);
        env->DeleteLocalRef(jUser);
        env->DeleteLocalRef(jName);
    }
    env->DeleteLocalRef(listClass);
}
```

**三、关键注意事项**

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/46-100001455.png)

### 6.9、NDK开发中常见的安全问题有哪些？如何防范？（例如：缓冲区溢出、代码注入）

NDK开发基于C/C++，相比Java开发更容易面临底层安全问题（如缓冲区溢出、代码注入），且这些问题通常直接威胁应用安全（如数据泄露、恶意代码执行），以下是NDK中最常见的安全问题及针对性防范方案。

一、常见安全问题及危害

![图片](assets/33-xitonghuazhangwo-android-ndk-kaifa-congjichure/47-100001453.png)

二、针对性防范方案

**2.1、防范缓冲区溢出（最关键）**

缓冲区溢出是NDK最常见的高危安全问题，核心防范思路是“**严格检查输入长度，使用安全的字符串操作函数**”。

1、替换不安全函数：用strncpy（指定长度）替代strcpy（无长度检查）。

2、用snprintf（指定缓冲区大小）替代sprintf。

3、用fgets（指定读取长度）替代gets（已被C11标准废弃）。

4、C++中优先使用std::string（自动管理长度，无溢出风险）。

严格长度检查：写入缓冲区前，先计算输入数据长度，确保不超过缓冲区容量。

启用编译器防护：通过编译器选项开启缓冲区溢出防护（如-fstack-protector-strong），编译时检测潜在溢出风险。

```cpp
#include <jni.h>
#include <string.h>
// 不安全示例（strcpy无长度检查，可能溢出）
void unsafeExample(char* input) {
    char buf[16];
    strcpy(buf, input); // 若input长度>15，会导致缓冲区溢出
}
// 安全示例（用strncpy+长度检查）
void safeExample(char* input) {
    char buf[16];
    size_t inputLen = strlen(input);
    // 检查输入长度（buf容量16，留1字节存'\0'，最大可复制15字节）
    if (inputLen > sizeof(buf) - 1) {
        // 处理超长输入（截断或返回错误）
        inputLen = sizeof(buf) - 1;
    }
    // 安全复制（指定最大复制长度）
    strncpy(buf, input, inputLen);
    buf[inputLen] = '\0'; // 确保字符串以'\0'结束（strncpy不保证）
}
```

**2.2、防范代码注入**

核心思路是“**过滤外部输入，避免直接拼接可执行代码**”。

1、系统命令注入防范：避免用system、popen等函数执行拼接外部输入的命令。

2、若必须执行系统命令，使用execve（指定命令参数数组）替代拼接字符串，或对输入进行严格过滤（如只允许字母、数字）。

3、SQL注入防范（若NDK操作SQLite）：使用预处理语句（sqlite3\_prepare\_v2）替代直接拼接SQL字符串。

4、对输入的SQL特殊字符（如'、"、;）进行转义。

6.10、如何将现有的C/C++项目移植到Android NDK环境中？

将现有C/C++项目移植到Android NDK环境的核心目标是“**让原生代码适配Android系统架构与运行环境**”，核心流程可概括为：**移植前评估→环境与构建配置→代码适配→依赖库处理→构建调试→优化验证**，以下是分步骤实操指南，覆盖通用场景与关键难点。

**一、移植前评估（避免盲目适配）**

移植前需先明确项目特性与Android NDK的兼容性，减少后续返工。

核心功能评估：梳理项目核心模块（如算法、工具类、业务逻辑），判断是否依赖特定操作系统API（如Windows的Win32 API、Linux的pthread扩展），这类API在Android（基于Linux内核）中可能不兼容，需提前标记适配点。

依赖库评估：列出项目依赖的第三方库（如OpenSSL、Boost、FFmpeg），优先确认是否有现成的Android NDK预编译版本（减少重复编译），若没有，需同步规划第三方库的移植。

架构适配评估：确定目标Android设备的ABI（如arm64-v8a、armeabi-v7a、x86\_64），确保移植后的代码支持对应架构（Android主流ABI为arm64-v8a，需优先适配）。

构建工具评估：现有项目若使用CMake、Makefile构建，可直接复用部分配置，若使用Visual Studio等IDE专属构建工具，需重新编写NDK兼容的构建脚本（CMake为Google官方推荐，优先选择）。

**二、基础环境搭建与项目结构配置**

核心是搭建Android NDK开发环境，并将现有C/C++代码整合到Android项目结构中。

**2.1、搭建NDK开发环境**

安装工具链：通过Android Studio → Settings → Android SDK → SDK Tools，勾选“NDK”“CMake”“LLDB”（调试用）并安装，也可手动下载NDK压缩包，配置NDK\_ROOT环境变量。

确认环境：打开终端，执行ndk-build --version或cmake --version，验证工具链是否正常工作。

**2.2、整合项目结构（以Android Studio为例）**

Android NDK项目需遵循固定的目录结构，将现有C/C++代码按规则放置：

```powershell
Android项目根目录/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── cpp/                # 存放现有C/C++代码（核心目录）
│   │   │   │   ├── 原项目核心代码/  # 如src/、include/目录直接复制至此
│   │   │   │   ├── CMakeLists.txt  # NDK构建配置文件（关键）
│   │   │   ├── java/               # Java层代码（用于调用C/C++接口）
│   │   │   └── jniLibs/            # 第三方预编译库（.so文件，按ABI分类）
│   │   └── cpp/
│   │       └── CMakeLists.txt      # 项目级构建配置（可选）
└── local.properties                # 配置NDK路径（自动生成，可手动修改）
```

操作要点：

1、将现有C/C++项目的src（源文件）、include（头文件）目录直接复制到main/cpp下，保持原有子目录结构（减少代码路径修改）。

2、若现有项目有多个源文件，无需手动罗列，可通过CMake的file(GLOB ...)命令批量引入（后续构建配置会详细说明）。

**三、核心：编写NDK构建配置文件**

现有C/C++项目的构建脚本（如Makefile）无法直接用于NDK，需编写CMakeLists.txt（推荐）或Android.mk+Application.mk（传统方式），以下以CMake为例，覆盖核心配置场景。

**3.1、基础CMakeLists.txt配置（main/cpp/CMakeLists.txt）**

```bash
# 1. 指定CMake最小版本（需与Android Studio兼容，如3.22.1）
cmake_minimum_required(VERSION 3.22.1)
# 2. 项目名称（可选，仅标识）
project("cpp-migration-demo" LANGUAGES C CXX)
# 3. 批量引入现有C/C++源文件（避免手动罗列）
# GLOB_RECURSE：递归查找所有.c/.cpp文件
file(GLOB_RECURSE CPP_SOURCES
     ${CMAKE_CURRENT_SOURCE_DIR}/src/*.c
     ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp
)
# 4. 声明构建目标：将源文件编译为动态库（.so）
# 注：Android优先使用动态库；若需静态库，将SHARED改为STATIC
add_library(
        native-migrate  # 目标库名（最终生成libnative-migrate.so）
        SHARED
        ${CPP_SOURCES}  # 引入所有源文件
)
# 5. 指定头文件路径（让编译器找到include目录下的头文件）
target_include_directories(
        native-migrate
        PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/include  # 现有项目的头文件目录
)
# 6. 配置编译选项（适配Android环境）
target_compile_options(
        native-migrate
        PRIVATE
        -Wall                # 开启所有警告（便于发现适配问题）
        -fPIC                # 生成位置无关代码（动态库必需）
        -DANDROID            # 定义ANDROID宏（代码中可通过
#ifdef
 ANDROID区分环境）
        -std=c++17           # 匹配现有项目的C++标准（关键：避免语法兼容问题）
)
# 7. 链接Android系统库（如日志库，可选）
find_library(
        log-lib  # 变量名：存储日志库路径
        log      # Android系统日志库
)
target_link_libraries(
        native-migrate
        ${log-lib}  # 链接日志库，便于调试（可调用__android_log_print）
)
# 8. 链接第三方依赖库（若现有项目依赖其他库）
# 示例：链接预编译的OpenSSL动态库（放置在jniLibs下）
add_library(
        ssl
        SHARED
        IMPORTED  # 标记为导入库（非当前项目编译）
)
# 按ABI指定第三方库路径
set_target_properties(
        ssl
        PROPERTIES
        IMPORTED_LOCATION ${CMAKE_CURRENT_SOURCE_DIR}/../jniLibs/${CMAKE_ANDROID_ARCH_ABI}/libssl.so
)
# 链接到目标库
target_link_libraries(
        native-migrate
        ssl
)
```

**3.2、关联构建配置到Android项目（build.gradle）**

在app模块的build.gradle中配置externalNativeBuild，关联CMakeLists.txt：

```java
android {
    compileSdk 34
    defaultConfig {
        applicationId "com.example.cppmigration"
        minSdk 24
        targetSdk 34
        versionCode 1
        versionName "1.0"
        // 配置NDK相关参数
        externalNativeBuild {
            cmake {
                // 指定C++标准（需与CMakeLists.txt一致）
                cppFlags "-std=c++17"
                // 指定目标ABI（可同时指定多个，用逗号分隔）
                abiFilters "arm64-v8a", "armeabi-v7a"
            }
        }
    }
    // 关联CMake构建配置
    externalNativeBuild {
        cmake {
            // 指定CMakeLists.txt的路径
            path file("src/main/cpp/CMakeLists.txt")
            // 指定构建目录（默认在build/intermediates，可选）
            buildDir file("build/cmake")
        }
    }
    // 配置jniLibs目录（存放第三方预编译库）
    sourceSets {
        main {
            jniLibs.srcDirs = ['src/main/jniLibs']
        }
    }
}
```

**四、代码适配（移植的核心难点）**

现有C/C++代码可能依赖非Android环境的API或特性，需针对性修改，核心适配点如下。

**4.1、操作系统API适配**

文件系统API：

替换Windows特有API（如CreateFile、WriteFile）为标准C/C++API（fopen、fwrite）或POSIX API（open、write）。

Android沙箱限制：无法直接访问任意文件路径，需通过Java层传递合法路径（如getFilesDir().getAbsolutePath()）到C/C++层，避免硬编码路径。

线程/并发API：

替换Windows线程API（CreateThread）为POSIX线程（pthread\_create），NDK已内置pthread库，直接链接即可（无需额外配置）。

C++11及以上可直接使用std::thread，需确保CMake配置中指定了对应的C++标准（如-std=c++17）。

日志/调试API：

替换printf、cout或Windows日志API（OutputDebugString）为Android日志API（\_\_android\_log\_print），需先链接log库（见构建配置部分）。

封装日志宏简化适配：#define LOGD(...) \_\_android\_log\_print(ANDROID\_LOG\_DEBUG, "MigrationDemo", \_\_VA\_ARGS\_\_)。

**4.2、数据类型与编译器特性适配**

固定宽度数据类型：避免使用int、long等平台相关类型（不同架构宽度可能不同），替换为stdint.h中的固定宽度类型（如int32\_t、uint64\_t）。

编译器扩展：若现有代码使用GCC/Clang扩展语法（如\_\_attribute\_\_），需确认NDK编译器（基于Clang）支持，若使用MSVC扩展（如\_\_declspec），需替换为标准语法或跨编译器兼容写法。

字节序适配：Android设备多为小端字节序，若现有代码依赖大端字节序（如网络通信），需通过htonl、ntohl等函数进行字节序转换（NDK已内置相关函数）。

**4.3、第三方依赖库适配**

优先使用预编译库：从第三方库官网或开源仓库（如GitHub）查找Android NDK预编译版本（按ABI分类），直接放置在jniLibs目录，通过CMake导入链接（见构建配置示例）。

源码编译第三方库：若无预编译版本，需将第三方库源码整合到项目中，编写对应的CMakeLists.txt，与主项目一起编译（参考“NDK集成第三方C/C++库”相关流程）。

移除无效依赖：若第三方库依赖Android不支持的模块（如图形界面模块），可通过编译选项裁剪（如FFmpeg通过configure脚本关闭不需要的编码器）。

**五、构建与调试（验证移植效果）**

完成配置与适配后，通过构建与调试定位问题，确保移植后的代码正常运行。

**5.1、构建项目**

点击Android Studio工具栏的“Make Project”按钮，或执行终端命令./gradlew assembleDebug，触发NDK构建。

构建成功后，在app/build/intermediates/cmake/debug/obj目录下生成对应ABI的.so库，若构建失败，查看Build窗口的错误日志（重点关注“未定义引用”“头文件未找到”等问题，对应修复构建配置或代码）。

**5.2、调试移植后的代码**

设置断点：在移植后的C/C++代码行左侧单击设置断点（支持条件断点、日志断点）。

启动调试：连接Android设备/模拟器，点击“Debug”按钮，选择对应的设备，LLDB调试器会自动启动。

调试操作：

查看变量：通过Debug窗口的“Variables”面板查看C/C++变量值、内存地址。

单步调试：使用“Step Over”（F8）、“Step Into”（F7）等按钮逐行调试，定位代码逻辑问题。

日志调试：通过\_\_android\_log\_print输出日志，在Logcat面板筛选日志标签查看。

**六、移植后优化与验证**

移植成功后，需进行优化与全场景验证，确保适配Android环境。

**性能优化：**

开启编译器优化：在Release模式下配置-O3优化选项，减小库体积并提升性能。

ABI裁剪：仅保留目标设备的ABI（如只保留arm64-v8a），减少APK体积。

内存优化：修复移植过程中引入的内存泄漏（使用Android Studio Profiler的Native内存跟踪功能）。

兼容性验证：在不同Android版本（如Android 10、Android 14）、不同架构的设备上测试，确保功能正常（重点验证文件操作、网络通信、多线程等核心模块）。

安全性验证：检查移植后的代码是否存在缓冲区溢出、敏感数据泄露等问题（开启-fstack-protector-strong等安全编译选项，使用AddressSanitizer检测内存安全问题）。

**七、常见问题与解决方案**

**问题一：**头文件未找到

原因：CMakeLists.txt中未正确配置target\_include\_directories，或头文件路径错误。

解决方案：检查头文件路径，确保${CMAKE\_CURRENT\_SOURCE\_DIR}等变量使用正确，通过message(${CMAKE\_CURRENT\_SOURCE\_DIR})打印路径调试。

**问题二：**未定义引用（undefined reference）

原因：源文件未添加到add\_library中，或依赖库未正确链接。

解决方案：检查CPP\_SOURCES是否包含所有源文件，确认依赖库的导入和链接配置正确。

**问题三：**运行时崩溃（SIGSEGV）

原因：内存访问错误（如野指针、缓冲区溢出），或使用了Android不支持的API。

解决方案：通过LLDB调试定位崩溃位置，检查内存操作代码；替换无效API为Android兼容API。

**问题四：**第三方库链接失败

原因：第三方库ABI与项目构建ABI不匹配，或库文件损坏。

解决方案：确认第三方库的ABI与abiFilters配置一致，重新下载或编译第三方库。

**总结：**现有C/C++项目移植到NDK的核心是“**适配Android系统特性+正确配置构建脚本**”，移植前充分评估、移植中重点解决API与依赖适配问题、移植后严格验证优化，可确保移植效果稳定可靠，对于复杂项目，建议分模块逐步移植、逐个验证，降低移植难度。

## 七：Android NDK开发总结

本文围绕Android NDK开发，以六大核心模块为脉络，通过多个关键问答完成了从基础认知到高级实践的全链路知识拆解，从NDK的核心定义、应用场景等基础认知，到环境搭建、项目配置的实操指南，再到JNI交互的核心原理、开发实践的关键步骤，最后延伸至构建调试技巧与多线程、第三方库集成等高级主题，形成了一套逻辑连贯、层层递进的学习体系。

学习NDK开发的核心在于“**理解底层逻辑+强化实战落地**”，本文的问答体系恰好兼顾了理论拆解与实践导向，帮助开发者避开认知误区，理清技术脉络，需要强调的是，NDK开发并非孤立的技术，而是与Android上层开发、C/C++编程深度融合的综合能力，后续学习中需注重理论与项目实践的结合，通过多场景实操巩固知识点，才能真正将知识转化为解决实际问题的能力，相信通过本文的系统引导，开发者能够突破NDK学习的入门壁垒，逐步掌握底层开发核心技能，为Android应用的性能优化、功能拓展与技术升级提供有力支撑。
