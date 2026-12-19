# NDK开发通关指南：以ndk-samples为例，打通从基础到进阶的技术链路

> 原文链接：https://mp.weixin.qq.com/s/tAqQIFu5DY2ySCxTY4vkHA
> 公众号：图解Android开发
> 发布时间：2026-01-14

---

在Android应用开发领域，随着对应用性能、底层硬件交互、跨平台代码复用等需求的不断提升，Android NDK（Native Development Kit）逐渐成为中高级开发者必备的核心技术之一，相较于仅依赖SDK的Java/Kotlin层开发，NDK能让开发者通过C/C++语言触及Android系统底层能力，解决高性能计算、音视频处理、硬件驱动调用等SDK难以攻克的场景难题，而谷歌官方开源的android/ndk-samples项目，作为NDK技术实践的标杆范例，囊括了从基础JNI通信到高级图形渲染、音视频处理的全场景示例，是开发者入门和深耕NDK技术的最佳学习蓝本，为了帮助开发者从0到1、由浅入深地掌握该项目背后的NDK核心技术，本文将围绕基础认知、环境搭建、核心原理、实战应用、进阶优化、工程实践六大维度的关键问题，系统拆解项目技术脉络，厘清NDK开发的底层逻辑与实践路径，为开发者搭建完整的NDK技术知识体系。

项目代码：https://github.com/android/ndk-samples

**部分项目运行：（gles3jni、native-audio、hello-vulkan）**

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/01-100001398.png)

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/02-100001399.png)

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/03-100001400.png)

## 知识点汇总：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/04-100001611.png)

一、基础认知类

### 1.1、什么是Android NDK？它和SDK的核心区别是什么？

一、Android NDK的定义

Android NDK（Native Development Kit）是谷歌官方提供的一套开发工具集，核心目标是让开发者能够使用C/C++/Assembly（汇编）等原生代码编写Android应用的部分模块，通过交叉编译生成适配Android不同CPU架构（如arm64-v8a、x86\_64等）的.so（共享对象）库文件，供Java/Kotlin层调用。

从ndk-samples项目来看，所有示例的核心都是编写C/C++代码，通过NDK工具链编译成so库，最终在Android应用中运行，比如hello-jni示例中，native-lib.cpp的代码会被编译为libnative-lib.so，供Java层调用。

二、NDK与SDK的核心区别

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/05-100001222.png)

举个ndk-samples中的例子：camera2-ndk示例通过NDK直接调用Android底层的Camera2 HAL（硬件抽象层）接口，实现相机帧数据的原生处理，而如果用SDK开发相机功能，只能调用android.hardware.camera2封装后的Java API，无法直接操作帧数据的底层内存。

### 1.2、android/ndk-samples这个开源项目的核心定位和价值是什么？

核心定位：

该项目是谷歌官方维护的NDK开发标杆示例集，是面向Android开发者（从入门到进阶）的“NDK实战手册”，它并非完整的应用项目，而是将NDK的核心能力拆解为多个独立、可直接运行的最小demo，覆盖从基础JNI通信到高级硬件交互的全场景。

核心价值：

官方权威的学习范本：避免开发者使用非标准的JNI/NDK写法（比如手动修改Android.mk的错误姿势），所有示例均遵循谷歌最新的NDK最佳实践（如优先使用CMake而非Android.mk、适配最新NDK版本），例如hello-jni示例是JNI开发的“最小可用模板”，新手可直接复用其工程结构和代码规范。

全场景覆盖核心能力：从基础的“Java调用Native方法”（hello-jni），到进阶的“纯Native层开发Activity”（native-activity）、“音频底层处理”（audio-effects）、“图形渲染”（opengl-es），再到高级的“Native主动调用JVM”（jni-invocation），覆盖NDK开发的核心场景。

适配性与兼容性参考：项目会同步跟进NDK版本迭代（如适配Android 14的NDK API），并包含不同Android版本的兼容性处理示例（比如camera2-ndk中对不同API Level的相机接口适配），解决开发者“版本兼容踩坑”的问题。

可直接复用的代码模板：示例中的核心代码（如JNI数据类型转换、Native层日志打印、so库加载）可直接复制到实际项目中，减少重复开发，例如native-lib.cpp中的\_\_android\_log\_print日志打印逻辑，是NDK开发的通用模板。

### 1.3、NDK开发主要解决Android应用开发中的哪些场景问题？

NDK开发的核心是弥补SDK在“底层、高性能、跨平台”方面的不足，结合ndk-samples的示例场景，具体解决以下问题：

一、高性能计算/低延迟场景

SDK开发的Java代码运行在ART虚拟机中，存在GC（垃圾回收）、解释执行等开销，无法满足高实时性需求，示例：audio-effects示例通过NDK调用AAudio/OpenSL ES API实现音频实时特效处理（如混响、降噪），C/C++代码的低延迟特性可保证音频处理无卡顿，opengl-es示例通过NDK实现图形渲染，帧率远高于纯SDK的OpenGL ES调用。

二、底层硬件直接交互

SDK封装的硬件API（如相机、传感器）是“黑盒”，无法直接操作硬件驱动或底层数据，示例：camera2-ndk示例绕过SDK的Java层封装，直接调用Camera2 NDK API获取相机原始帧数据，可实现自定义的帧处理（如实时图像算法），sensors示例通过NDK直接访问传感器驱动，获取更高精度的传感器数据。

三、跨平台代码复用

C/C++代码是跨平台的核心载体，可直接在Android、iOS、Linux等平台编译运行，避免重复开发，示例：opengl-es示例中的C/C++渲染代码，只需少量修改编译脚本，即可直接移植到iOS平台，hello-jni中的核心计算逻辑（如字符串拼接），可复用在其他C/C++项目中。

四、集成现有C/C++开源库

大量成熟的开源库（如FFmpeg、OpenCV、TensorFlow Lite）仅提供C/C++接口，NDK是Android集成这些库的唯一方式，示例：ndk-samples中的tensorflow-lite示例演示了如何将TensorFlow Lite的C++库集成到Android项目中，实现本地AI推理。

五、纯Native层应用开发

部分场景（如游戏引擎、系统工具）无需Java层，可直接用NDK开发纯C/C++的Android应用，示例：native-activity示例完全基于NDK的NativeActivity API开发，无任何Java代码，直接在Native层处理生命周期、事件响应，适合游戏引擎（如Unity）的底层开发。

六、安全敏感场景

Java代码编译后的dex文件易被反编译，而C/C++编译后的so库反编译难度极高，适合存储核心算法、加密逻辑，示例：ndk-samples中的crypto示例演示了如何用NDK实现AES加密，核心加密逻辑在so库中，远高于Java层加密的安全性。

### 1.4、该项目中包含的示例分别对应哪些NDK核心能力？

ndk-samples的示例按“基础→进阶→高级”分层，每个示例对应NDK的核心能力，以下是核心示例与能力的对应关系：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/06-100001224.png)

例如hello-jni的核心代码：

```cpp
// Native层方法，对应Java层的nativeStringFromJNI
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_hellojni_MainActivity_stringFromJNI(
        JNIEnv* env,
        jobject /* this */) {
    std::string hello = "Hello from C++";
    // JNI核心能力：C++字符串转换为Java String对象
    return env->NewStringUTF(hello.c_str());
}
```

这段代码直接体现了“JNI数据类型映射”“Java与Native方法绑定”的核心能力。

### 1.5、为什么Android开发中需要用到C/C++代码？NDK的优势体现在哪里？

一、需要C/C++代码的核心原因

性能瓶颈：Java/Kotlin运行在虚拟机中，存在GC停顿、解释执行等开销，在实时音视频、3D渲染、AI推理等场景下无法满足性能要求，而C/C++是编译型语言，直接运行在CPU上，无虚拟机开销。

生态复用：大量成熟的底层库（如FFmpeg、OpenCV、TensorFlow Lite）仅提供C/C++接口，无法通过SDK直接调用。

底层访问：Android基于Linux内核，C/C++可直接访问Linux系统调用、硬件驱动，而SDK无法突破框架层限制。

跨平台需求：移动端应用通常需要适配Android和iOS，C/C++代码可跨平台复用，降低开发成本。

二、NDK的核心优势（结合ndk-samples示例）

极致性能：opengl-es示例中，Native层的OpenGL ES渲染帧率可达60fps以上，而纯SDK实现的渲染帧率通常低于40fps，audio-effects示例的音频处理延迟可控制在10ms内，远低于SDK的50ms+延迟。

底层能力解锁：camera2-ndk示例可获取相机的原始YUV帧数据，而SDK只能获取封装后的Image对象，无法直接操作底层内存，native-activity示例可直接调用Linux的输入子系统，实现更精准的触控事件处理。

跨平台复用：opengl-es示例中的C/C++渲染代码，只需修改编译脚本（从Android CMake改为iOS Xcode），即可在iOS上运行，无需重写核心逻辑。

安全性更高：C/C++编译后的so库反编译后仅能得到汇编代码，难以还原逻辑，而Java代码反编译后可直接得到近乎源码的代码（如hello-jni的Java层代码反编译后可直接看到调用逻辑，但so库反编译后无法直接还原C++字符串拼接逻辑）。

生态兼容性：NDK提供了完整的Android系统库封装（如liblog.so、libandroid.so），hello-jni中使用的\_\_android\_log\_print就是通过NDK调用系统日志库，保证与Android系统的兼容性。

### 1.6、JNI（Java Native Interface）和NDK的关系是什么？

JNI的定义：JNI（Java Native Interface）是一套跨语言通信的通用规范，定义了Java与C/C++等原生代码之间的交互规则（如方法签名、数据类型映射、内存管理、异常处理），它并非Android专属，可用于所有Java程序（如桌面Java应用）。

JNI与NDK的核心关系：

一、JNI是“通信规则”，NDK是Android平台下的“工具+实现”

NDK是Android专属的开发工具集，它遵循JNI规范，并提供了Android平台下实现JNI通信的所有必要组件：

编译工具链：将C/C++代码编译为Android可运行的so库。

Android专属JNI API：如AndroidBitmap\_lockPixels（操作Android位图）、ANativeWindow（操作Native窗口）。

系统库封装：如libjni.so（JNI核心库）、libandroid.so（Android Native API）。

例如ndk-samples的hello-jni中，JNIEXPORT/JNICALL宏是NDK对JNI规范的具体实现，而env->NewStringUTF是JNI规范定义的核心方法。

二、NDK开发的核心是JNI通信

所有NDK示例的核心逻辑都是基于JNI规范实现的：

Java调用Native：hello-jni中Java层的native String stringFromJNI()方法，通过JNI绑定到C++的Java\_com\_example\_hellojni\_MainActivity\_stringFromJNI方法。

Native调用Java：hello-jni扩展示例中，Native层通过env->CallObjectMethod调用Java层的方法，遵循JNI的方法调用规范。

三、JNI是通用规范，NDK是Android平台的“JNI增强版”

JNI仅定义了基础的跨语言交互规则，而NDK在JNI基础上扩展了Android专属能力，比如native-activity中使用的ANativeActivity结构体，是NDK对JNI的扩展，用于实现Native层Activity管理，这是标准JNI规范中没有的。

**1.7、项目整体架构图与分析**

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/07-100001221.jpeg)

文件/文件夹可分为**配置类、构建类、示例模块类、文档类**四大类，各部分作用如下（结合项目是“NDK示例集合”的定位）。

**一、隐藏配置类（根目录下带.的文件夹/文件）**

这些是项目的环境、工具配置文件，无需手动修改：

```perl
.github：GitHub平台的配置（如CI/CD工作流、Issue模板），用于项目的自动化构建/管理。
.google：谷歌内部工具的配置文件（如代码检查、权限管理）。
.gradle：Android Studio/Gradle的构建缓存目录，存储构建过程中生成的临时文件。
.idea：Android Studio的IDE配置目录（如代码风格、运行配置），自动生成。
.clang-format：C/C++代码的格式化规则配置，保证Native代码风格统一。
.gitignore：Git版本控制的忽略规则，指定无需提交的文件（如构建产物、缓存）。
.pre-commit-config.yaml：Git预提交钩子的配置，用于提交代码前自动检查（如代码格式、语法）。
```

**二、构建类（构建相关的文件夹/文件）**

这些是项目编译、构建的核心支撑：

```objectivec
build：构建产物目录，存储各示例模块编译后的APK、so库、中间文件。
build-logic：统一构建逻辑的复用模块，存放各示例模块共享的Gradle插件、构建脚本（避免每个模块重复写配置）。
cmake：CMake相关的示例/配置模板，存放CMake编译脚本的最佳实践（如跨平台配置、第三方库集成）。
gradle：Gradle包装器（Wrapper）的文件目录，包含Gradle的版本信息。
gradlew/gradlew.bat：跨平台的Gradle命令行脚本（Linux/macOS用gradlew，Windows用gradlew.bat），用于命令行编译项目。
build.gradle（根目录）：根工程的Gradle配置文件，统一管理各模块的依赖版本（如AGP、NDK、CMake版本）。
gradle.properties：Gradle的全局属性配置（如JVM内存、构建参数）。
settings.gradle：Gradle的项目模块配置文件，指定项目包含哪些示例模块（如include ':hello-jni'）。
```

**三、示例模块类（核心：各NDK功能的示例文件夹）**

这是项目的核心，每个文件夹对应一个独立的NDK功能示例，覆盖不同的NDK技术场景：

```apache
audio-echo：音频回声效果的NDK示例（基于AAudio/OpenSL ES）。
base：基础工具类示例，存放各示例共享的Native/Java工具代码（如日志封装、数据转换）。
bitmap-plasma：Bitmap图像处理的NDK示例（Native层操作Android Bitmap）。
camera：相机相关的NDK示例（如Camera2 NDK API调用、帧数据处理）。
endless-tunnel：3D图形渲染的NDK示例（基于OpenGL ES实现“无尽隧道”效果）。
exceptions：Native层异常处理的示例（C++异常捕获、Java异常传递）。
gles3jni：OpenGL ES 3.0的JNI示例（展示Native层的3D图形渲染）。
hello-gl2：OpenGL ES 2.0的基础示例（入门级图形渲染）。
hello-jni：基础JNI通信示例（Java调用Native方法的最小模板）。
hello-jniCallback：JNI双向通信示例（Native调用Java方法/属性）。
hello-obo：低延迟音频库Oboe的示例（Oboe是AAudio/OpenSL ES的封装库）。
hello-vulkan：Vulkan图形API的NDK示例（高性能跨平台图形渲染）。
native-activity：纯Native层Activity示例（无Java代码，用C/C++实现Activity生命周期）。
native-audio：Native层音频处理示例（基于OpenSL ES）。
native-codec：Native层媒体编解码示例（基于MediaCodec的NDK API）。
native-media：Native层媒体处理示例（如音视频播放、录制）。
native-midi：Native层MIDI音频的示例。
nn-samples：神经网络（NN）相关的NDK示例（如TensorFlow Lite的Native集成）。
orderfile：Native代码编译优化的示例（用Orderfile优化so库的加载性能）。
prefab：Android Prefab的示例（Native库的分发/集成工具）。
san-angeles：3D游戏场景的NDK示例（基于OpenGL ES的复杂图形渲染）。
sanitizers：Native层内存安全检测的示例（如ASAN检测内存泄漏、越界访问）。
sensor-graph：传感器相关的NDK示例（Native层访问Android传感器数据）。
teapots：OpenGL ES的经典“茶壶模型”渲染示例。
unit-test：NDK单元测试的示例（基于GTest/JUnit）。
vectorization：Native层向量优化的示例（用SIMD指令提升计算性能）。
```

**四、文档类（项目说明文档）**

这些是项目的说明、指南文档：

```apache
docs：项目的详细文档目录，存放各示例的技术说明、最佳实践。
ARCHITECTURE.md：项目架构说明文档，介绍项目的目录结构、模块划分逻辑。
CONTRIBUTING.md：贡献指南，指导开发者如何向项目提交代码（如代码规范、PR流程）。
LICENSE：项目的开源许可证（通常是Apache License 2.0），规定代码的使用权限。
README.md：项目的总说明文档，包含项目定位、环境要求、编译方法、核心示例介绍。
REFERENCE.md：参考文档，列出项目用到的NDK技术、官方文档链接。
```

**总结：**整个项目的结构逻辑是：以“示例模块”为核心，用“构建类文件”统一支撑编译，用“配置类文件”保证规范，用“文档类文件”辅助学习，是一个“**模块化、标准化、易扩展**”的NDK技术示例集合。

**1.8、NDK调用原理图**

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/08-100001220.png)

### 1.9、NDK基础认知总结

1、NDK是Android原生开发工具集，核心是通过C/C++访问底层能力，与SDK的核心差异在于运行层级、开发语言和能力边界。

2、ndk-samples是官方NDK实战范本，覆盖从基础JNI到高级硬件交互的全场景，是学习NDK的核心参考。

3、NDK主要解决高性能、底层硬件交互、跨平台复用等SDK无法覆盖的场景。

4、项目中每个示例对应一项NDK核心能力，从基础通信到高级渲染/硬件调用分层设计。

5、C/C++的性能和跨平台特性是Android开发中使用它的核心原因，NDK则放大了这些优势。

6、JNI是跨语言通信规范，NDK是Android平台下遵循JNI规范的工具集，NDK开发的核心是JNI通信。

二、环境搭建与工程配置类

### 2.1、编译运行android/ndk-samples项目需要哪些基础环境？

android/ndk-samples作为谷歌官方NDK示例项目，对环境有明确的版本兼容要求，核心环境可分为核心开发工具、NDK/CMake版本、系统环境三类，以下是具体要求（均基于项目最新分支的适配标准）：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/09-100001228.png)

验证环境兼容性：克隆项目后，若AS提示“NDK version not found”或“CMake version mismatch”，说明核心工具版本不满足要求，需按上述标准升级。

### 2.2、如何在Android Studio中配置NDK开发环境？

针对ndk-samples项目的NDK环境配置，分为自动配置（推荐）和手动配置两种方式，步骤如下：

方式一：自动配置（AS内置SDK Manager）

这是项目推荐的配置方式，可自动匹配项目所需的NDK/CMake版本：

1、打开Android Studio，点击顶部菜单栏 File > Settings  > Android SDK（macOS为 Android Studio > Settings > Android SDK）。

2、切换到SDK Tools标签页，勾选以下选项：

2.1、NDK (Side by side)：自动下载适配AS的稳定版NDK。

2.2、CMake：自动下载项目所需的CMake版本。

2.3、LLDB：用于调试Native代码（可选，但建议勾选）。

3、点击Apply，AS会自动下载并安装对应版本的工具，安装完成后点击OK。

4、打开ndk-samples项目，AS会自动检测并关联已安装的NDK/CMake，若项目有版本要求，会提示“Download missing components”，点击确认即可自动补齐。

方式二：手动配置（指定特定NDK版本）

若需适配项目指定的NDK版本（如r25c），可手动下载配置：

1、前往\[NDK官方下载页\](https://developer.android.com/ndk/downloads)，下载对应系统的NDK r25c压缩包。

2、解压到本地目录（如~/Android/Sdk/ndk/25.2.9519653/）。

3、打开项目根目录的local.properties文件，添加以下配置（指定NDK路径）：

```swift
sdk.dir=/Users/你的用户名/Library/Android/sdk
ndk.dir=/Users/你的用户名/Library/Android/sdk/ndk/25.2.9519653
```

4、打开Module级build.gradle，指定NDK版本：

```javascript
android {
   ndkVersion "25.2.9519653" // 与解压的NDK版本一致
}
```

5、同步项目（Sync Project with Gradle Files），AS会加载指定版本的NDK。

验证配置是否成功：打开ndk-samples/hello-jni模块，点击Build > Make Module 'hello-jni'，若编译成功并在build/intermediates/cmake/debug/obj目录下生成libnative-lib.so文件，说明NDK环境配置完成。

### 2.3、该项目中build.gradle（Module级别）里和NDK相关的核心配置项有哪些？分别起什么作用？

ndk-samples中所有示例的Module级build.gradle均遵循统一的NDK配置规范，核心配置项集中在android块下，以下是关键配置项及作用（以hello-jni的build.gradle为例）。

核心配置项完整示例：

```javascript
android {
    compileSdk 33 // 编译SDK版本，需与NDK API级别兼容
    defaultConfig {
        applicationId "com.example.hellojni"
        minSdk 21 // 最低兼容版本，决定NDK可调用的API范围
        targetSdk 33
        versionCode 1
        versionName "1.0"
        // 1. NDK核心配置：指定ABI架构、调试符号等
        ndk {
            // 只编译指定的ABI架构，减小so库体积
            abiFilters 'arm64-v8a', 'x86_64'
            // 可选：指定NDK调试符号生成方式（debug模式生成，release模式剥离）
            debugSymbolLevel 'FULL'
        }
        // 2. 关联CMake编译脚本
        externalNativeBuild {
            cmake {
                // 指定CMake编译参数（如定义宏、设置C++标准）
                arguments "-DANDROID_PLATFORM=android-21",
                          "-DANDROID_STL=c++_shared", // 指定C++标准库
                          "-DCMAKE_CXX_STANDARD=17"
                // 指定C++编译特性
                cppFlags "-std=c++17", "-Wall"
            }
        }
    }
    // 3. 指定NDK版本（关键：避免版本兼容问题）
    ndkVersion "25.2.9519653"
    // 4. 配置CMake脚本路径
    externalNativeBuild {
        cmake {
            // 指定CMakeLists.txt的位置（相对路径）
            path file('src/main/cpp/CMakeLists.txt')
            // 可选：指定CMake版本
            version "3.22.1"
        }
    }
}
```

各配置项核心作用：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/10-100001229.png)

关键注意点：ANDROID\_PLATFORM的值需≥minSdk，否则会导致低版本设备运行时找不到NDK API（如hello-jni中android-21对应minSdk 21）。

### 2.4、CMakeLists.txt在NDK项目中的核心作用是什么？该项目中CMake配置的基本结构是怎样的？

CMakeLists.txt的核心作用：

CMake是跨平台的编译构建工具，在ndk-samples中，CMakeLists.txt是NDK编译的“核心脚本”，替代了传统的Android.mk，核心作用包括：

定义编译规则：指定要编译的C/C++源码文件、头文件路径。

配置编译参数：设置C++标准、宏定义、编译选项。

链接系统/第三方库：关联Android系统库（如log库、android库）或第三方C/C++库。

输出配置：指定编译后的so库名称、输出路径、ABI架构。

跨平台兼容：一套脚本可适配Android、Linux、macOS等系统，这也是ndk-samples放弃Android.mk的核心原因。

ndk-samples中CMakeLists.txt的基本结构（以hello-jni为例）：

项目中所有示例的CMake配置遵循统一结构，分为基础配置、库编译、链接配置三大块，完整示例如下：

```bash
# 1. 基础配置：指定CMake最低版本、项目名称
cmake_minimum_required(VERSION 3.22.1) # 与build.gradle中指定的CMake版本一致
project("hellojni") # 项目名称，可自定义
# 2. 核心：编译Native库（生成so文件）
add_library( # 库名称（最终生成libnative-lib.so）
        native-lib
        # 库类型：SHARED（动态库/so库），STATIC（静态库/a库）
        SHARED
        # 要编译的C/C++源码文件（可多个）
        native-lib.cpp )
# 3. 配置头文件路径（可选，若有自定义头文件）
include_directories(
        ${CMAKE_SOURCE_DIR}/include # 自定义头文件目录
)
# 4. 链接系统/第三方库
find_library( # 查找Android系统日志库
        log-lib
        log ) # 日志库名称（对应liblog.so）
# 将日志库链接到native-lib库
target_link_libraries(
        native-lib
        # 链接日志库，使Native代码可使用__android_log_print
        ${log-lib}
        # 可选：链接其他系统库（如android库、EGL库）
        android )
```

结构拆解：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/11-100001227.png)

扩展示例：opengl-es的CMakeLists.txt会额外链接OpenGL ES库：

```apache
find_library( GLES-lib GLESv3 )
target_link_libraries( opengl-es-lib ${log-lib} ${GLES-lib} EGL android )
```

### 2.5、如何解决NDK版本不兼容导致的项目编译失败问题？

ndk-samples编译失败的核心原因之一是NDK版本不兼容（如项目要求r25，却使用r26），以下是常见问题、原因及解决方案：

问题一：编译报错“error: undefined reference to 'AAudio\_createStream'”

原因：NDK版本过低（如r21不支持AAudio API）或ANDROID\_PLATFORM版本低于API 28。

解决方案：

1、升级NDK到r25+（AAudio在r23+稳定）。

2、在build.gradle中指定ANDROID\_PLATFORM=android-28：

```javascript
externalNativeBuild {
    cmake {
        arguments "-DANDROID_PLATFORM=android-28"
     }
}
```

问题二：报错“CMake Error: CMake was unable to find a build program corresponding to "Ninja"”

原因：NDK与CMake版本不匹配（如NDK r26要求CMake 3.24+，却使用3.22）。

解决方案：

1、在build.gradle中指定兼容的CMake版本

```nginx
externalNativeBuild {
      cmake {
          version "3.24.1"
     }
}
```

2、通过AS的SDK Manager升级CMake到3.24+。

问题三：报错“NDK version 26.0.10792818 is incompatible with AGP version 7.0.0”

原因：AGP（Android Gradle Plugin）与NDK版本不兼容（如AGP 7.x不支持NDK r26）。

解决方案：

1、升级AGP到8.0+（匹配NDK r26）：修改项目根目录build.gradle

```nginx
dependencies {
     classpath "com.android.tools.build:gradle:8.0.2"
}
```

2、或降级NDK到r25c（兼容AGP 7.x），并在build.gradle指定：

```nginx
android {
     ndkVersion "25.2.9519653"
}
```

问题四：低版本NDK编译报错“error: use of undeclared identifier 'ANativeWindow\_lock'”

原因：NDK版本过低，缺失ANativeWindow相关API。

解决方案：

1、在CMakeLists.txt中添加宏定义，适配旧版本NDK

add\_definitions(-DANDROID\_API\_LEVEL=21)

2、或直接升级NDK到r23+。

通用解决方案（避免版本兼容问题）：

锁定NDK版本：在所有Module的build.gradle中显式指定ndkVersion，避免AS自动使用最新版本。

统一CMake版本：项目根目录gradle.properties中添加android.useCMakeVersion=3.22.1，全局统一CMake版本。

参考项目README：ndk-samples的根目录README会标注“Recommended NDK Version”，严格按该版本配置。

清理缓存：编译前执行Build > Clean Project，删除旧的编译缓存（避免残留旧版本NDK的编译产物）。

### 2.6、该项目中不同示例的编译脚本（CMake/Android.mk）有哪些差异？

ndk-samples以CMake为主要编译工具（90%+示例使用CMakeLists.txt），仅少数历史示例保留Android.mk（如hello-jni的旧分支），以下是两种脚本的核心差异，以及不同示例CMake脚本的差异：

CMakeLists.txt vs Android.mk（核心差异）：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/12-100001225.png)

示例对比：实现相同的“编译native-lib.so”功能

CMakeLists.txt（简洁）：

```java
add_library(native-lib SHARED native-lib.cpp)
target_link_libraries(native-lib log)
```

Android.mk（繁琐）：

```makefile
LOCAL_PATH := $(call my-dir)
include $(CLEAR_VARS)
LOCAL_MODULE := native-lib
LOCAL_SRC_FILES := native-lib.cpp
LOCAL_LDLIBS := -llog
include $(BUILD_SHARED_LIBRARY)
```

不同示例的CMakeLists.txt差异（项目内部）：

尽管核心结构统一，但不同示例的CMake脚本会根据功能需求扩展，差异主要体现在依赖库、编译参数、源码数量上：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/13-100001226.png)

核心规律：示例的功能越复杂（如相机、音频、图形渲染），CMake脚本的依赖库越多、编译参数越精细，但其基础结构（add\_library/target\_link\_libraries）始终不变，这也是ndk-samples的配置规范。

### 2.7、NDK环境搭建与工程配置总结

1、编译ndk-samples需满足：AS 2022.3+、NDK r25+、CMake 3.22+、JDK 17，系统为Windows 10+/macOS 12+/Ubuntu 20.04+。

2、AS中配置NDK优先用自动方式（SDK Manager），手动配置需指定ndk.dir和ndkVersion。

3、Module级build.gradle的核心NDK配置项包括ndkVersion、abiFilters、externalNativeBuild，分别控制版本、ABI架构、CMake关联。

4、CMakeLists.txt是NDK编译的核心脚本，结构为“基础配置→库编译→链接配置”，核心指令是add\_library和target\_link\_libraries。

5、解决NDK版本不兼容的核心是“锁定版本+适配AGP/CMake+清理缓存”。

6、项目中CMake替代了Android.mk（更简洁、跨平台），不同示例的CMake差异仅在依赖库和编译参数，基础结构统一。

三、核心技术原理类

### 3.1、JNI层的方法签名规则是什么？该项目中是如何体现的？

一、JNI方法签名的核心规则

JNI方法签名是Java方法在Native层的唯一标识，用于解决Java方法重载、类型匹配问题，规则可拆解为3部分：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/14-100001230.png)

二、在ndk-samples中的体现（以hello-jni为例）

hello-jni是项目中体现JNI签名最典型的示例，核心代码对应关系如下：

Java层方法（MainActivity.java）：

```cs
// 声明Native方法：无参数，返回String
public native String stringFromJNI();
// 重载方法：int参数，返回int
public native int addNumbers(int a);
##### Native层实现（native-lib.cpp）
```

cpp层方法：

```cs
// 对应stringFromJNI()：签名为()Ljava/lang/String;
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_hellojni_MainActivity_stringFromJNI(
        JNIEnv* env, jobject /* this */) {
    return env->NewStringUTF("Hello from C++");
}
// 对应addNumbers(int)：签名为(I)I
extern "C" JNIEXPORT jint JNICALL
Java_com_example_hellojni_MainActivity_addNumbers(
        JNIEnv* env, jobject /* this */, jint a) {
    return a + 100;
}
```

关键验证：

若修改Native方法名（如少写\_MainActivity）或参数类型（如将jint改为jlong），编译时会报UnsatisfiedLinkError，本质是签名不匹配，这也是项目中所有JNI示例的核心约束（如jni-invocation示例中主动查找方法时，必须传入正确签名：env->GetMethodID(clazz, "stringFromJNI", "()Ljava/lang/String;")）。

### 3.2、Java层和Native层之间的数据类型如何映射？（如基本类型、数组、字符串、对象）

JNI定义了Java与C/C++的严格类型映射关系，ndk-samples中所有示例均遵循该规则，以下是核心类型映射及项目中的实践。

一、基本类型映射（一对一无歧义）

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/15-100001234.png)

二、字符串类型映射（需显式转换，核心在hello-jni）

Java的String是引用类型，Native层需通过JNI API转换为C/C++字符串。

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/16-100001231.png)

三、数组类型映射（以memory示例为核心）

Java数组需通过JNI API访问底层内存，分基本类型数组和对象数组。

基本类型数组（如int数组）：

```cpp
// Java层：public native int[] processIntArray(int[] arr);
extern "C" JNIEXPORT jintArray JNICALL
Java_com_example_memory_MainActivity_processIntArray(
        JNIEnv* env, jobject /* this */, jintArray arr) {
    // 1. 获取数组长度
    jsize len = env->GetArrayLength(arr);
    // 2. 获取数组元素（临界区，只读/可写）
    jint* elements = env->GetIntArrayElements(arr, nullptr);
    // 3. 处理数组（每个元素+10）
    for (int i = 0; i < len; i++) {
        elements[i] += 10;
    }
    // 4. 释放数组资源（0=提交修改，JNI_ABORT=放弃修改）
    env->ReleaseIntArrayElements(arr, elements, 0);
    return arr;
}
```

对象数组（如String数组，jni-invocation示例）：

```java
// 获取String数组元素
jobjectArray strArray = ...;
jstring str = (jstring)env->GetObjectArrayElement(strArray, 0);
```

四、对象类型映射（以native-activity为例）

Java对象（如Activity）在Native层用jobject表示，静态对象用jclass。

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/17-100001233.png)

### 3.3、Native层如何调用Java层的方法和属性？该项目中有哪些典型示例？

Native调用Java是JNI双向通信的核心，ndk-samples中hello-jni（基础）、jni-invocation（高级）是典型示例，核心步骤为：

一、通用步骤（无论调用方法/属性）

查找Java类：通过全类名获取jclass（核心API：FindClass/GetObjectClass）。

查找方法/属性ID：通过名称+签名获取jmethodID/jfieldID。

调用方法/访问属性：区分静态/实例类型，调用对应JNI API。

释放资源：避免全局引用泄漏（仅必要时使用NewGlobalRef）。

二、调用Java实例方法（hello-jni扩展示例）

Java层定义实例方法：

```typescript
public class MainActivity extends AppCompatActivity {
    private String mMessage = "Hello from Java";
    public String getMessage() { return mMessage; }
}
```

Native层调用该方法：

```cpp
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_hellojni_MainActivity_callJavaMethod(
        JNIEnv* env, jobject thiz) {
    // 1. 获取Activity类（thiz是MainActivity实例）
    jclass cls = env->GetObjectClass(thiz);
    // 2. 查找方法ID：方法名+签名（()Ljava/lang/String;）
    jmethodID mid = env->GetMethodID(cls, "getMessage", "()Ljava/lang/String;");
    // 3. 调用实例方法（参数：实例对象、方法ID、方法参数）
    jstring jMsg = (jstring)env->CallObjectMethod(thiz, mid);
    // 4. 转换为C字符串并返回
    const char* msg = env->GetStringUTFChars(jMsg, nullptr);
    std::string result = "Native call Java: " + std::string(msg);
    env->ReleaseStringUTFChars(jMsg, msg);
    // 5. 释放局部引用（可选，JVM会自动回收，但推荐显式释放）
    env->DeleteLocalRef(cls);
    return env->NewStringUTF(result.c_str());
}
```

三、调用Java静态方法（jni-invocation示例）

```java
// 调用Java静态方法：public static int getStaticValue()
jclass cls = env->FindClass("com/example/jniinvocation/JavaClass");
jmethodID mid = env->GetStaticMethodID(cls, "getStaticValue", "()I");
jint value = env->CallStaticIntMethod(cls, mid); // 调用静态方法
```

四、访问Java属性（hello-jni示例）

```java
// 访问实例属性mMessage
jfieldID fid = env->GetFieldID(cls, "mMessage", "Ljava/lang/String;");
jstring jFieldVal = (jstring)env->GetObjectField(thiz, fid); // 获取属性值
env->SetObjectField(thiz, fid, env->NewStringUTF("Modified by Native")); // 设置属性值
// 访问静态属性
jfieldID staticFid = env->GetStaticFieldID(cls, "sStaticValue", "I");
jint staticVal = env->GetStaticIntField(cls, staticFid);
```

### 3.4、NDK中常用的API（如日志、内存管理、线程）在该项目中是如何使用的？

ndk-samples覆盖了NDK核心API的使用场景，以下是高频API及项目实践。

一、日志API（\_\_android\_log\_print，所有示例通用）

NDK提供liblog.so库实现Native层日志打印，替代Java的Logcat，配置步骤如下（CMakeLists.txt）。

```cs
# 链接日志库
find_library(log-lib log)
target_link_libraries(native-lib ${log-lib})
##### 代码使用（hello-jni）
// 头文件（必须包含）
#include
 <android/log.h>
#define
 LOG_TAG "HelloJNI"
#define
 LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)
#define
 LOGE(...) __android_log_print(ANDROID_LOG_ERROR, LOG_TAG, __VA_ARGS__)
// 打印日志
LOGD("String from Native: %s", "Hello World");
LOGE("Error code: %d", -1);
```

二、内存管理API（memory示例为核心）

NDK内存管理分3类：Native堆内存、JNI引用内存、Java堆内存。

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/18-100001232.png)

三、线程API（threads示例，基于pthread）

NDK使用POSIX线程（pthread）实现Native多线程，核心步骤：

1、配置CMake（链接线程库）

```apache
target_link_libraries(threads-lib ${log-lib} pthread)
```

2、核心代码（创建/管理线程）

```cpp
#include <pthread.h>

// 线程函数（必须为void*(*)(void*)类型）
void* threadFunc(void* arg) {
    LOGD("Thread running: %ld", (long)arg);
    // 线程内调用JNI方法（需注意JNIEnv线程隔离）
    return nullptr;
}

// 创建线程
extern "C" JNIEXPORT void JNICALL
Java_com_example_threads_MainActivity_startNativeThread(
        JNIEnv* env, jobject /* this */) {
    pthread_t thread;
    // 创建线程（参数：线程对象、属性、线程函数、参数）
    int ret = pthread_create(&thread, nullptr, threadFunc, (void*)1);
    if (ret != 0) {
        LOGE("Create thread failed: %d", ret);
    }
    // 等待线程结束（可选）
    pthread_join(thread, nullptr);
}

##### 关键注意点：JNIEnv是线程局部的，子线程需通过AttachCurrentThread获取：
JavaVM* g_vm; // 全局JavaVM（从JNI_OnLoad获取）
void* threadFunc(void* arg) {
    JNIEnv* env;
    // 附加线程到JVM
    g_vm->AttachCurrentThread(&env, nullptr);
    // 调用JNI API
    env->FindClass("java/lang/String");
    // 分离线程
    g_vm->DetachCurrentThread();
    return nullptr;
}
```

### 3.5、什么是NDK中的ABI？该项目中如何配置支持多ABI架构？

一、NDK中ABI的定义：

ABI（Application Binary Interface，应用二进制接口）是Native代码与Android系统/硬件交互的底层规范，决定了so库的编译目标CPU架构、指令集、函数调用规则，Android支持的核心ABI：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/19-100001238.png)

二、ndk-samples中多ABI的配置方式

项目通过Gradle+CMake双层配置控制ABI编译，核心在build.gradle和CMakeLists.txt：

方式一：Gradle配置（Module级build.gradle，所有示例通用）

```java
android {
    defaultConfig {
        ndk {
            // 方式A：指定要编译的ABI（推荐，减小APK体积）
            abiFilters 'arm64-v8a', 'x86_64'
            // 方式B：排除不需要的ABI（等价于方式A）
            // abiExclude 'armeabi-v7a', 'x86'
        }
    }
    // 可选：拆分APK（按ABI打包，减小下载体积）
    splits {
        abi {
            enable true
            reset()
            include 'arm64-v8a', 'x86_64'
            universalApk false // 不生成包含所有ABI的通用APK
        }
    }
}
```

方式二：CMake配置（可选，补充Gradle）

```apache
# 指定目标ABI（CMake 3.20+支持）
set(CMAKE_ANDROID_ARCH_ABI arm64-v8a)
# 或批量配置（兼容多ABI）
if (${CMAKE_ANDROID_ARCH_ABI} STREQUAL "arm64-v8a")
    add_definitions(-DARM64=1) // 针对arm64添加宏定义
endif()
```

编译产物验证：编译后，so库会生成在build/intermediates/cmake/debug/obj/${ABI}/目录下，如：

```bash
arm64-v8a/libnative-lib.so
x86_64/libnative-lib.so
```

三、项目中的最佳实践

ndk-samples的README明确推荐：优先编译arm64-v8a（覆盖90%+设备），仅在需要兼容旧设备时添加armeabi-v7a，避免编译x86/x86\_64（仅用于模拟器调试），减少APK体积。

### 3.6、Native层的异常如何捕获和处理？该项目中有哪些相关实践？

Native层异常分两类：Java层异常（通过JNI传递）和C/C++层异常，ndk-samples中memory、jni-invocation示例覆盖了核心处理方式：

一、捕获Java层异常（JNI层检测）

Java层抛出的异常会传递到JNI层，需显式检测并处理，核心API：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/20-100001235.png)

项目示例（memory示例）：

```java
extern "C" JNIEXPORT void JNICALL
Java_com_example_memory_MainActivity_callJavaMethodWithException(
        JNIEnv* env, jobject thiz) {
    // 1. 调用可能抛出异常的Java方法
    jclass cls = env->GetObjectClass(thiz);
    jmethodID mid = env->GetMethodID(cls, "riskyMethod", "()V");
    env->CallVoidMethod(thiz, mid);
    // 2. 检测异常
    if (env->ExceptionCheck()) {
        // 打印异常信息（可选）
        env->ExceptionDescribe();
        // 清除异常（必须，否则后续JNI调用会失败）
        env->ExceptionClear();
        // 兜底处理
        LOGE("Java method threw exception, handled in Native");
    }
}
// Native主动抛出Java异常
extern "C" JNIEXPORT void JNICALL
Java_com_example_memory_MainActivity_throwJavaException(
        JNIEnv* env, jobject /* this */) {
    jclass exCls = env->FindClass("java/lang/IllegalArgumentException");
    env->ThrowNew(exCls, "Invalid parameter from Native");
    env->DeleteLocalRef(exCls); // 释放类引用
}
```

二、处理C/C++层异常（核心在opengl-es示例）

C++异常默认不会传递到Java层，需通过try-catch捕获并转换为Java异常：

```kotlin
extern "C" JNIEXPORT void JNICALL
Java_com_example_opengles_MainActivity_renderFrame(
        JNIEnv* env, jobject /* this */) {
    try {
        // 可能抛出C++异常的渲染逻辑
        render();
    } catch (const std::exception& e) {
        // 转换为Java异常
        jclass exCls = env->FindClass("java/lang/RuntimeException");
        env->ThrowNew(exCls, e.what());
        env->DeleteLocalRef(exCls);
    } catch (...) {
        // 捕获所有未知异常
        jclass exCls = env->FindClass("java/lang/Error");
        env->ThrowNew(exCls, "Unknown error in Native render");
        env->DeleteLocalRef(exCls);
    }
}
```

关键配置：CMake需开启C++异常支持（build.gradle）

```javascript
externalNativeBuild {
    cmake {
        cppFlags "-fexceptions" // 开启C++异常
    }
}
```

### 3.7、NDK开发中内存管理的核心要点是什么？该项目中如何避免内存泄漏？

一、NDK内存管理的核心要点

NDK内存泄漏是高频问题，核心原因是Native层内存未释放、JNI引用未清理、Java/Native内存交叉泄漏，核心要点如下。

区分内存归属：Native堆（malloc/free）、Java堆（JNI API管理）、JNI引用（局部/全局）需分开管理。

遵循“申请-释放”成对原则：所有JNI API获取的资源（字符串、数组、引用）必须显式释放。

全局引用慎用：全局引用（NewGlobalRef）不会被JVM GC回收，需手动释放。

线程内存隔离：子线程的JNIEnv需附加/分离，避免悬空引用。

异常安全：异常发生时仍需释放资源（如finally等价逻辑）。

二、ndk-samples中避免内存泄漏的实践

实践一：JNI资源成对释放（hello-jni字符串处理）

```cpp
// 错误示例（未释放）
const char* str = env->GetStringUTFChars(jstr, nullptr);
// 正确示例（成对释放）
const char* str = env->GetStringUTFChars(jstr, nullptr);
if (str != nullptr) {
    // 处理字符串
    env->ReleaseStringUTFChars(jstr, str); // 必须释放
}
```

实践二：数组资源释放（memory示例）

```cpp
jint* elements = env->GetIntArrayElements(arr, nullptr);
if (elements != nullptr) {
    // 处理数组
    env->ReleaseIntArrayElements(arr, elements, 0); // 0=提交修改
}
// 若处理失败，仍需释放
if (error) {
    env->ReleaseIntArrayElements(arr, elements, JNI_ABORT); // 放弃修改
}
```

实践三：全局引用手动释放（threads示例）

```cpp
// 全局引用创建
jobject globalObj = env->NewGlobalRef(obj);
// 不再使用时释放（如Activity销毁时）
extern "C" JNIEXPORT void JNICALL
Java_com_example_threads_MainActivity_releaseGlobalRef(
        JNIEnv* env, jobject /* this */) {
    if (globalObj != nullptr) {
        env->DeleteGlobalRef(globalObj);
        globalObj = nullptr;
    }
}
```

实践四：异常安全的资源释放（camera2-ndk示例）

```kotlin
extern "C" JNIEXPORT void JNICALL
Java_com_example_camera2ndk_MainActivity_processFrame(
        JNIEnv* env, jobject /* this */, jbyteArray frame) {
    jbyte* data = env->GetByteArrayElements(frame, nullptr);
    if (data == nullptr) return;
    try {
        // 处理帧数据（可能抛出异常）
        processData(data);
    } catch (...) {
        LOGE("Process frame failed");
    } finally { // C++无finally，用catch+释放模拟
        env->ReleaseByteArrayElements(frame, data, 0);
    }
}
```

实践五：避免悬空指针（opengl-es示例）

```cpp
// 错误：直接赋值导致原内存泄漏
char* buf = (char*)malloc(1024);
buf = (char*)malloc(2048); // 原1024字节内存泄漏
// 正确：先释放再赋值
char* buf = (char*)malloc(1024);
if (buf != nullptr) {
    free(buf);
    buf = nullptr; // 置空避免悬空
}
buf = (char*)malloc(2048);
```

### 3.8、NDK核心技术原理总结

1、JNI方法签名核心是(参数标识)返回值标识，项目中hello-jni通过方法名+签名绑定Java/Native方法，签名不匹配会报UnsatisfiedLinkError。

2、Java与Native数据类型映射需区分基本类型（一对一）、引用类型（需JNI API转换），字符串/数组是项目中最常用的转换场景。

3、Native调用Java需遵循“找类→找方法/属性ID→调用→释放资源”，jni-invocation示例展示了Native主动调用JVM的高级场景。

4、NDK常用API包括日志（\_\_android\_log\_print）、内存管理（malloc/free/引用API）、线程（pthread），项目中每个核心API都有对应的示例模块。

5、ABI是Native代码的硬件适配规范，项目通过build.gradle的abiFilters配置多ABI，优先推荐arm64-v8a。

6、Native异常分Java异常（JNI检测）和C++异常（try-catch转换），核心是“检测-清理-兜底”。

7、NDK内存管理的核心是“成对释放、慎用全局引用、异常安全”，项目中通过显式释放JNI资源、避免悬空指针等方式防止泄漏。

四、实战应用场景类

### 4.1、该项目中“Hello JNI”示例的核心逻辑是什么？如何实现Java调用Native简单方法？

一、核心逻辑

“Hello JNI”是ndk-samples中最基础的示例，核心目标是实现Java层与Native层的单向通信（Java调用Native），验证JNI/NDK开发的最小闭环，其核心逻辑可概括为：

1、Java层声明native方法（无实现，仅声明）。

2、Native层（C/C++）遵循JNI规则实现该方法。

3、通过CMake编译Native代码生成so库。

4、Java层加载so库并调用native方法，获取Native层返回的结果。

该示例的核心价值是展示JNI通信的“最小可用模板”，所有复杂NDK示例均基于此基础逻辑扩展。

二、Java调用Native简单方法的实现步骤（结合项目代码）

步骤一：Java层声明Native方法（MainActivity.java）

```java
package com.example.hellojni;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
import android.widget.TextView;

public class MainActivity extends AppCompatActivity {
    // 1. 加载Native库（名称与CMakeLists.txt中定义的库名一致）
    static {
        System.loadLibrary("native-lib"); // 对应libnative-lib.so
    }
    // 2. 声明Native方法（无实现，关键字native）
    public native String stringFromJNI();
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        // 3. 调用Native方法，将结果显示在UI上
        TextView tv = findViewById(R.id.sample_text);
        tv.setText(stringFromJNI());
    }
}
```

步骤二：Native层实现JNI方法（native-lib.cpp）

```cpp
#include <jni.h>
#include <string>
// 日志头文件（可选，用于调试）
#include <android/log.h>
#define LOG_TAG "HelloJNI"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)

// 核心：遵循JNI方法签名规则实现Native方法
// 方法名格式：Java_包名_类名_方法名（包名.替换为_）
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_hellojni_MainActivity_stringFromJNI(
        JNIEnv* env,        // JNI环境指针，提供JNI核心API
        jobject /* this */) // 当前Java对象（MainActivity实例）
{
    std::string hello = "Hello from C++";
    LOGD("Native method called, return: %s", hello.c_str());
    // 将C++字符串转换为Java String对象并返回
    return env->NewStringUTF(hello.c_str());
}
```

extern "C"：避免C++名称修饰（name mangling），确保JNI能找到该方法；

JNIEXPORT/JNICALL：NDK定义的宏，标记该方法为JNI导出方法；

JNIEnv\* env：JNI核心上下文，提供字符串转换、对象创建等API；

jobject：对应Java层的this（MainActivity实例）。

步骤三：配置CMake编译脚本（CMakeLists.txt）

```perl
cmake_minimum_required(VERSION 3.22.1)
project("hellojni")
# 编译Native库：名称为native-lib，类型为SHARED（动态库），源码为native-lib.cpp
add_library(
        native-lib
        SHARED
        native-lib.cpp)
# 链接Android日志库（可选，用于Native日志打印）
find_library(
        log-lib
        log)
target_link_libraries(
        native-lib
        ${log-lib})
```

步骤四：Gradle关联CMake（build.gradle）

```java
android {
    defaultConfig {
        externalNativeBuild {
            cmake {
                cppFlags "-std=c++17" // 指定C++标准
            }
        }
    }
    // 关联CMake脚本路径
    externalNativeBuild {
        cmake {
            path file("src/main/cpp/CMakeLists.txt")
            version "3.22.1"
        }
    }
}
```

步骤五：编译运行

编译后，AS会在build/intermediates/cmake/debug/obj/生成对应ABI的libnative-lib.so，运行App后，UI上会显示“Hello from C++”，完成Java调用Native的全流程。

**Java调用Native方法图解：**

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/21-100001236.png)

### 4.2、该项目中“Native Activity”示例是如何实现纯Native层的Activity开发？

一、核心原理

Android提供了NativeActivity（android.app.NativeActivity）组件，允许开发者完全基于C/C++实现Activity的生命周期、事件响应、UI绘制，无需编写任何Java代码，其核心原理是：

1、NativeActivity是Android框架层预定义的Java类，内部通过JNI回调Native层代码。

2、Native层通过ANativeActivity结构体接收生命周期回调（如onCreate、onDestroy）、输入事件（如触控、按键），结合EGL/OpenGL ES实现Native层UI绘制，无需XML布局。

二、实现步骤（结合项目代码）

步骤一：配置AndroidManifest.xml（核心，指定NativeActivity）

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.nativeactivity">
    <application
        android:label="@string/app_name"
        android:hasCode="false"> <!-- 无Java代码，设置为false -->
        <!-- 声明NativeActivity为入口组件 -->
        <activity
            android:name="android.app.NativeActivity"
            android:label="@string/app_name"
            android:configChanges="orientation|keyboardHidden">
            <meta-data
                android:name="android.app.lib_name"
                android:value="native-activity" /> <!-- 指定Native库名称 -->
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

android:hasCode="false"：告知系统应用无Java代码；

android.app.lib\_name：指定要加载的Native库（libnative-activity.so）。

步骤二：Native层实现入口函数（main.cpp）

NativeActivity会自动调用Native库中的ANativeActivity\_onCreate函数（固定入口），项目中通过android\_native\_app\_glue库简化回调处理：

```cpp
#include <android_native_app_glue.h>
#include <android/log.h>
#define LOG_TAG "NativeActivity"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)

// 处理APP命令（生命周期、输入事件等）
void handle_cmd(struct android_app* app, int32_t cmd) {
    switch (cmd) {
        case APP_CMD_CREATE: // 对应Activity onCreate
            LOGD("NativeActivity onCreate");
            break;
        case APP_CMD_DESTROY: // 对应Activity onDestroy
            LOGD("NativeActivity onDestroy");
            break;
        case APP_CMD_INPUT_EVENT: // 输入事件（触控/按键）
            AInputEvent* event = app->pending_input_event;
            if (AInputEvent_getType(event) == AINPUT_EVENT_TYPE_KEY) {
                LOGD("Key event received");
            }
            break;
        // 其他生命周期回调（如暂停、恢复、尺寸变化）
    }
}
// NativeActivity入口函数（固定名称）
void android_main(struct android_app* app) {
    // 设置命令处理回调
    app->onAppCmd = handle_cmd;
    // 事件循环（处理系统消息）
    int events;
    struct android_poll_source* source;
    while (true) {
        // 等待并处理事件
        if (ALooper_pollAll(app->destroyed ? 1 : 0, nullptr, &events, (void**)&source) >= 0) {
            if (source != nullptr) {
                source->process(app, source);
            }
            // 若Activity销毁，退出循环
            if (app->destroyed) {
                return;
            }
        }
    }
}
```

android\_native\_app\_glue：NDK提供的辅助库，封装了ANativeActivity的底层回调，简化事件循环处理。

android\_main：NativeActivity的入口函数（替代Java的main）。

handle\_cmd：处理Activity生命周期和输入事件的核心回调。

步骤三：配置CMake编译脚本（链接核心库）

```bash
cmake_minimum_required(VERSION 3.22.1)
project("nativeactivity")
# 链接android_native_app_glue库（必须）
add_library(
        android_native_app_glue
        STATIC
        ${ANDROID_NDK}/sources/android/native_app_glue/android_native_app_glue.c)
# 编译NativeActivity核心库
add_library(
        native-activity
        SHARED
        main.cpp)
# 链接依赖库（android、log、EGL等）
target_link_libraries(
        native-activity
        android_native_app_glue
        android
        log
        EGL
        GLESv2)
```

步骤四：实现Native层UI绘制（扩展，结合OpenGL ES）

项目中进一步通过EGL/OpenGL ES实现Native层绘制（如绘制三角形）：

```javascript
// 在APP_CMD_CREATE中初始化EGL上下文
void init_egl(struct android_app* app) {
    // 获取Native窗口
    ANativeWindow* window = app->window;
    // 初始化EGL显示、上下文、表面
    EGLDisplay display = eglGetDisplay(EGL_DEFAULT_DISPLAY);
    eglInitialize(display, nullptr, nullptr);
    // 配置EGL参数、创建上下文、绑定窗口
    // ...
    // 绘制三角形（OpenGL ES代码）
    draw_triangle();
}
```

三、核心特点

1、无任何Java代码，完全基于C/C++实现Activity。

2、直接访问Android底层输入系统、窗口系统，性能更高。

3、适合游戏引擎、高性能图形应用等场景（如Unity/Unreal的Android底层实现）。

### 4.3、该项目中“Audio Effects”示例如何通过NDK操作Android音频底层能力？

一、核心原理

Android音频底层提供了两套核心Native API：

OpenSL ES：跨平台音频API（兼容旧版本）。

AAudio：NDK r23+主推的低延迟音频API（专为实时音频设计）。

“Audio Effects”示例基于AAudio实现低延迟音频播放/录制，并通过Effect Framework添加音频特效（如混响、降噪、均衡器），核心逻辑是：

1、创建AAudio音频流（播放/录制）。

2、初始化音频特效器（如Reverb、NoiseSuppressor）。

3、将特效器附加到音频流。

4、启动音频流，处理音频数据回调。

5、停止流并释放资源。

二、实现步骤（结合项目代码）

步骤一：初始化AAudio并创建音频流

```cpp
#include <aaudio/AAudio.h>
#include <android/log.h>
#define LOG_TAG "AudioEffects"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)
// AAudio流实例
AAudioStream* playback_stream;

// 创建播放流
aaudio_result_t create_playback_stream() {
    AAudioStreamBuilder* builder;
    // 1. 创建流构建器
    AAudio_createStreamBuilder(&builder);
    // 2. 设置流参数（播放、低延迟、采样率、声道数）
    AAudioStreamBuilder_setDirection(builder, AAUDIO_DIRECTION_OUTPUT);
    AAudioStreamBuilder_setPerformanceMode(builder, AAUDIO_PERFORMANCE_MODE_LOW_LATENCY);
    AAudioStreamBuilder_setSampleRate(builder, 44100);
    AAudioStreamBuilder_setChannelCount(builder, 2); // 立体声
    // 3. 设置音频数据回调（播放时填充数据）
    AAudioStreamBuilder_setDataCallback(builder, on_audio_data_callback, nullptr);
    // 4. 创建流
    aaudio_result_t result = AAudioStreamBuilder_openStream(builder, &playback_stream);
    // 5. 释放构建器
    AAudioStreamBuilder_delete(builder);
    return result;
}
```

步骤二：初始化音频特效器（以混响为例）

```cpp
#include
 <audioeffect/effect_reverb.h>
// 附加混响特效到音频流
void add_reverb_effect(AAudioStream* stream) {
    // 1. 获取音频流的ID
    int32_t stream_id = AAudioStream_getAudioSessionId(stream);
    // 2. 创建混响特效器
    effect_handle_t reverb_effect = create_effect(EFFECT_TYPE_REVERB, stream_id);
    if (reverb_effect == nullptr) {
        LOGE("Create reverb effect failed");
        return;
    }
    // 3. 设置混响参数（如房间大小、湿声比例）
    int32_t room_size = 50; // 0-100
    effect_command(reverb_effect, REVERB_PARAM_ROOM_SIZE, &room_size, sizeof(room_size));
    // 4. 启用特效器
    effect_enable(reverb_effect);
}
```

步骤三：实现音频数据回调（填充播放数据）

```cpp
// 音频数据回调（AAudio会主动调用该函数获取播放数据）
aaudio_data_callback_result_t on_audio_data_callback(
        AAudioStream* stream,
        void* userData,
        void* audioData,
        int32_t numFrames) {
    // 1. 填充音频数据（示例：生成正弦波）
    float* data = (float*)audioData;
    static float phase = 0.0f;
    const float freq = 440.0f; // A4音符
    const float sampleRate = AAudioStream_getSampleRate(stream);
    for (int i = 0; i < numFrames * 2; i += 2) {
        float sample = sin(phase);
        data[i] = sample; // 左声道
        data[i+1] = sample; // 右声道
        phase += 2 * M_PI * freq / sampleRate;
    }
    // 2. 返回继续播放
    return AAUDIO_CALLBACK_RESULT_CONTINUE;
}
```

步骤四：启动/停止音频流

```javascript
// 启动播放
void start_playback() {
    aaudio_result_t result = AAudioStream_requestStart(playback_stream);
    if (result == AAUDIO_OK) {
        LOGD("Playback started");
    }
}
// 停止播放并释放资源
void stop_playback() {
    AAudioStream_requestStop(playback_stream);
    AAudioStream_close(playback_stream);
    // 释放特效器资源
    // ...
}
```

步骤五：CMake配置（链接音频库）

```bash
add_library(
        audio-effects
        SHARED
        main.cpp)
target_link_libraries(
        audio-effects
        log
        aaudio # AAudio库
        audioeffect # 音频特效库
        OpenSLES) # 兼容旧版本
```

三、核心特点

1、直接操作音频底层流，延迟可低至10ms以内（远低于Java层AudioTrack）。

2、支持丰富的音频特效（混响、降噪、均衡器、虚拟环绕声）。

3、兼容Android 8.0+（AAudio）和旧版本（OpenSL ES）。

### 4.4、该项目中“Camera2 NDK”示例如何通过NDK调用相机硬件接口？

一、核心原理

Android Camera2 NDK API是android.hardware.camera2 Java API的Native版本，绕过Java层直接调用相机HAL（硬件抽象层），核心优势是能获取相机原始帧数据（如YUV、RAW）并进行高性能处理，其核心原理是：

1、通过ACameraManager枚举相机设备、获取相机特性。

2、通过ACameraDevice打开相机、创建捕获会话。

3、通过ACaptureRequest配置拍摄参数（分辨率、帧率、对焦）。

4、通过ANativeWindow将相机帧数据渲染到屏幕或直接处理原始数据。

二、实现步骤（结合项目代码）

步骤一：初始化CameraManager并枚举相机设备

```cpp
#include
 <camera/NdkCameraManager.h>
#include
 <android/log.h>
#define
 LOG_TAG "Camera2NDK"
#define
 LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)
// 全局相机对象
ACameraManager* camera_manager = nullptr;
ACameraDevice* camera_device = nullptr;
ACameraCaptureSession* capture_session = nullptr;
// 初始化相机管理器
void init_camera_manager() {
    // 1. 获取CameraManager实例
    camera_manager = ACameraManager_create();
    // 2. 枚举所有相机设备（前置/后置）
    ACameraIdList* camera_ids;
    ACameraManager_getCameraIdList(camera_manager, &camera_ids);
    // 3. 选择后置相机（优先）
    const char* camera_id = nullptr;
    for (int i = 0; i < camera_ids->numCameras; i++) {
        ACameraMetadata* metadata;
        ACameraManager_getCameraCharacteristics(camera_manager, camera_ids->cameraIds[i], &metadata);
        // 判断是否为后置相机
        int32_t lens_facing;
        ACameraMetadata_getConstEntry(metadata, ACAMERA_LENS_FACING, &lens_facing);
        if (lens_facing == ACAMERA_LENS_FACING_BACK) {
            camera_id = camera_ids->cameraIds[i];
            break;
        }
        ACameraMetadata_free(metadata);
    }
    ACameraManager_deleteCameraIdList(camera_ids);
    // 4. 打开相机
    ACameraManager_openCamera(camera_manager, camera_id, &camera_device_state_cb, nullptr, &camera_device);
}
```

步骤二：创建相机捕获会话（关联预览窗口）

```cpp
#include <camera/NdkCameraDevice.h>
#include <android/native_window_jni.h>
// 相机状态回调（相机打开/关闭）
void camera_device_state_cb(ACameraDevice* device, ACameraDevice_State state, void* userData) {
    if (state == ACAMERA_DEVICE_STATE_OPENED) {
        LOGD("Camera opened successfully");
        // 1. 获取Native窗口（从Java层传递的SurfaceView）
        ANativeWindow* window = ANativeWindow_fromSurface(env, surface);
        // 2. 创建输出表面列表（预览窗口）
        ACameraOutputTarget* target = ACameraOutputTarget_create(window);
        ACameraOutputTargetList* target_list = ACameraOutputTargetList_create();
        ACameraOutputTargetList_add(target_list, target);
        // 3. 创建捕获会话
        ACameraDevice_createCaptureSession(device, target_list, &capture_session_state_cb, nullptr, &capture_session);
    }
}
```

步骤三：配置捕获请求并启动预览

```javascript
// 创建预览捕获请求
void create_preview_request() {
    // 1. 创建捕获请求（预览类型）
    ACaptureRequest* request;
    ACameraDevice_createCaptureRequest(camera_device, TEMPLATE_PREVIEW, &request);
    // 2. 设置预览参数（分辨率、帧率）
    ACaptureRequest_setEntryInt32(request, ACAMERA_SCALER_STREAM_CONFIGURATION, 1920, 1080);
    ACaptureRequest_setEntryInt32(request, ACAMERA_CONTROL_AE_TARGET_FPS_RANGE, 30, 30);
    // 3. 发送重复捕获请求（持续预览）
    ACameraCaptureSession_setRepeatingRequest(capture_session, nullptr, request, &capture_callback, nullptr);
}
// 帧数据回调（处理原始帧）
void capture_callback(ACameraCaptureSession* session, ACaptureRequest* request, ACameraMetadata* result, void* userData) {
    // 获取原始帧数据（如YUV_420_888）
    // 可直接处理帧数据（如实时图像处理、编码）
    LOGD("Frame captured");
}
```

步骤四：CMake配置（链接相机库）

```bash
add_library(
        camera2-ndk
        SHARED
        camera_manager.cpp
        capture_session.cpp)
target_link_libraries(
        camera2-ndk
        log
        camera2ndk # Camera2 NDK核心库
        mediandk  # 媒体处理库
        android   # NativeWindow库
        EGL
        GLESv3)
```

三、核心特点

1、直接访问相机HAL层，获取原始帧数据（无Java层封装开销）。

2、支持高帧率预览（60fps+）和实时帧处理（如AI推理、图像增强）。

3、可配置相机底层参数（如曝光、对焦、白平衡），灵活性远超Java层API。

### 4.5、该项目中“OpenGL ES”示例如何结合NDK实现跨平台的图形渲染？

一、核心原理

OpenGL ES是跨平台的嵌入式图形API，NDK实现OpenGL ES渲染的核心逻辑是：

1、通过EGL（嵌入式图形库）创建OpenGL ES上下文，关联Android Native窗口。

2、用C/C++编写OpenGL ES渲染代码（着色器、顶点数据、绘制逻辑）。

3、渲染代码与平台无关（仅编译脚本适配Android/iOS），实现跨平台复用。

ndk-samples中的“OpenGL ES”示例实现了基础图形（三角形、纹理）渲染，核心价值是展示“一套C/C++代码适配多平台”的跨平台能力。

二、实现步骤（结合项目代码）

步骤一：初始化EGL上下文（关联Native窗口）

```cpp
#include
 <EGL/egl.h>
#include
 <GLES3/gl3.h>
#include
 <android/native_window_jni.h>
// EGL核心对象
EGLDisplay egl_display;
EGLContext egl_context;
EGLSurface egl_surface;
ANativeWindow* native_window;
// 初始化EGL
bool init_egl(ANativeWindow* window) {
    native_window = window;
    // 1. 获取默认显示
    egl_display = eglGetDisplay(EGL_DEFAULT_DISPLAY);
    eglInitialize(egl_display, nullptr, nullptr);
    // 2. 配置EGL参数（RGB888、深度缓冲区）
    const EGLint config_attrs[] = {
        EGL_RED_SIZE, 8,
        EGL_GREEN_SIZE, 8,
        EGL_BLUE_SIZE, 8,
        EGL_DEPTH_SIZE, 16,
        EGL_RENDERABLE_TYPE, EGL_OPENGL_ES3_BIT,
        EGL_NONE
    };
    EGLConfig config;
    EGLint num_configs;
    eglChooseConfig(egl_display, config_attrs, &config, 1, &num_configs);
    // 3. 创建EGL表面（关联Native窗口）
    egl_surface = eglCreateWindowSurface(egl_display, config, native_window, nullptr);
    // 4. 创建OpenGL ES 3.0上下文
    const EGLint context_attrs[] = {
        EGL_CONTEXT_CLIENT_VERSION, 3,
        EGL_NONE
    };
    egl_context = eglCreateContext(egl_display, config, EGL_NO_CONTEXT, context_attrs);
    // 5. 绑定上下文到当前线程
    eglMakeCurrent(egl_display, egl_surface, egl_surface, egl_context);
    return true;
}
```

步骤二：编写OpenGL ES着色器（跨平台核心）

```python
// 顶点着色器（GLSL，跨平台通用）
const char* vertex_shader_source = R"(

#version
 300 es
    layout (location = 0) in vec3 aPos;
    void main() {
        gl_Position = vec4(aPos.x, aPos.y, aPos.z, 1.0);
    }
)";
// 片段着色器（GLSL，跨平台通用）
const char* fragment_shader_source = R"(

#version
 300 es
    precision mediump float;
    out vec4 FragColor;
    void main() {
        FragColor = vec4(1.0, 0.5, 0.2, 1.0); // 橙色
    }
)";
// 编译着色器并创建程序
GLuint create_gl_program() {
    // 1. 编译顶点着色器
    GLuint vertex_shader = glCreateShader(GL_VERTEX_SHADER);
    glShaderSource(vertex_shader, 1, &vertex_shader_source, nullptr);
    glCompileShader(vertex_shader);
    // 2. 编译片段着色器
    GLuint fragment_shader = glCreateShader(GL_FRAGMENT_SHADER);
    glShaderSource(fragment_shader, 1, &fragment_shader_source, nullptr);
    glCompileShader(fragment_shader);
    // 3. 链接为程序
    GLuint program = glCreateProgram();
    glAttachShader(program, vertex_shader);
    glAttachShader(program, fragment_shader);
    glLinkProgram(program);
    // 4. 释放着色器（链接后无需保留）
    glDeleteShader(vertex_shader);
    glDeleteShader(fragment_shader);
    return program;
}
```

步骤三：绘制图形（三角形，跨平台逻辑）

```cs
// 顶点数据（三角形）
const float vertices[] = {
    -0.5f, -0.5f, 0.0f, // 左下
     0.5f, -0.5f, 0.0f, // 右下
     0.0f,  0.5f, 0.0f  // 顶部
};
GLuint vao, vbo;
GLuint gl_program;
// 初始化绘制资源
void init_render_resources() {
    gl_program = create_gl_program();
    // 1. 创建VAO/VBO（顶点数组/缓冲区）
    glGenVertexArrays(1, &vao);
    glGenBuffers(1, &vbo);
    glBindVertexArray(vao);
    glBindBuffer(GL_ARRAY_BUFFER, vbo);
    glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
    // 2. 配置顶点属性
    glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(float), (void*)0);
    glEnableVertexAttribArray(0);
}
// 绘制一帧
void draw_frame() {
    // 1. 清屏
    glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
    glClear(GL_COLOR_BUFFER_BIT);
    // 2. 使用程序并绘制
    glUseProgram(gl_program);
    glBindVertexArray(vao);
    glDrawArrays(GL_TRIANGLES, 0, 3); // 绘制三角形
    // 3. 交换缓冲区（显示到屏幕）
    eglSwapBuffers(egl_display, egl_surface);
}
```

步骤四：跨平台适配（核心）

代码层面：上述C/C++渲染代码无需任何修改，可直接编译到iOS平台（仅需替换EGL为iOS的EAGL）。

编译层面：Android通过CMake链接GLESv3/EGL库，iOS通过Xcode链接OpenGLES框架。

窗口层面：Android使用ANativeWindow，iOS使用CAEAGLLayer，仅需适配窗口创建逻辑。

步骤五：CMake配置（Android端）

```bash
add_library(
        opengl-es
        SHARED
        egl_init.cpp
        render.cpp)
target_link_libraries(
        opengl-es
        log
        android
        EGL
        GLESv3)
```

三、核心特点

1、渲染核心代码（GLSL、顶点绘制）完全跨平台，复用率100%。

2、Native层渲染性能远超Java层（无JNI调用开销）。

3、支持复杂图形渲染（3D模型、纹理、光影），是游戏、AR/VR应用的核心技术。

### 4.6、该项目中“JNI Invocation”示例如何实现Native层主动调用Java虚拟机？

一、核心原理

标准JNI是“Java主导调用Native”，而“JNI Invocation”示例展示的是Native主导调用Java（即Native程序主动加载JVM、创建虚拟机实例、调用Java代码），核心原理是：

1、Android系统中JVM以动态库形式存在（libjvm.so）。

2、通过JNI Invocation API加载JVM库、创建JVM实例。

3、获取JNIEnv后，按JNI规则查找Java类/方法并调用。

该场景常见于Native程序（如C/C++后台服务）需要调用Java库（如Android系统API、第三方Java SDK）的场景。

二、实现步骤（结合项目代码）

步骤一：加载JVM动态库并初始化Invocation API

```cpp
#include <jni.h>
#include <dlfcn.h>
#include <android/log.h>
#define LOG_TAG "JNIInvocation"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)
// JVM实例和JNIEnv
JavaVM* g_jvm = nullptr;
JNIEnv* g_env = nullptr;
// 加载JVM库（Android系统JVM路径：/system/lib64/libjvm.so）
bool load_jvm_library() {
    void* jvm_lib = dlopen("libjvm.so", RTLD_NOW);
    if (jvm_lib == nullptr) {
        LOGE("Load libjvm.so failed: %s", dlerror());
        return false;
    }
    // 获取JNI_CreateJavaVM函数指针（创建JVM的核心函数）
    typedef jint (*JNI_CreateJavaVM_t)(JavaVM**, JNIEnv**, void*);
    JNI_CreateJavaVM_t create_jvm = (JNI_CreateJavaVM_t)dlsym(jvm_lib, "JNI_CreateJavaVM");
    if (create_jvm == nullptr) {
        LOGE("Get JNI_CreateJavaVM failed: %s", dlerror());
        dlclose(jvm_lib);
        return false;
    }
    // 2. 配置JVM参数
    JavaVMInitArgs vm_args;
    JavaVMOption options[1];
    // 指定Java类路径（包含要调用的Java类）
    options[0].optionString = "-Djava.class.path=/data/app/com.example.jniinvocation/base.apk";
    vm_args.version = JNI_VERSION_1_6; // JVM版本
    vm_args.nOptions = 1;
    vm_args.options = options;
    vm_args.ignoreUnrecognized = JNI_TRUE;
    // 3. 创建JVM实例
    jint result = create_jvm(&g_jvm, &g_env, &vm_args);
    if (result != JNI_OK) {
        LOGE("Create JVM failed: %d", result);
        return false;
    }
    return true;
}
```

步骤二：查找Java类和方法（调用Java静态方法）

```cpp
// 调用Java类：com.example.jniinvocation.JavaClass
void call_java_static_method() {
    // 1. 查找Java类（全类名，/替换.）
    jclass java_cls = g_env->FindClass("com/example/jniinvocation/JavaClass");
    if (java_cls == nullptr) {
        LOGE("Find JavaClass failed");
        return;
    }
    // 2. 查找静态方法ID（方法名+签名）
    // Java方法：public static String getMessage()
    jmethodID method_id = g_env->GetStaticMethodID(java_cls, "getMessage", "()Ljava/lang/String;");
    if (method_id == nullptr) {
        LOGE("Find getMessage method failed");
        g_env->DeleteLocalRef(java_cls);
        return;
    }
    // 3. 调用静态方法
    jstring j_msg = (jstring)g_env->CallStaticObjectMethod(java_cls, method_id);
    // 4. 转换为C字符串并打印
    const char* msg = g_env->GetStringUTFChars(j_msg, nullptr);
    LOGD("Java static method return: %s", msg);
    // 5. 释放资源
    g_env->ReleaseStringUTFChars(j_msg, msg);
    g_env->DeleteLocalRef(j_msg);
    g_env->DeleteLocalRef(java_cls);
}
```

步骤三：调用Java实例方法

```java
// 调用Java实例方法：public String getInstanceMessage()
void call_java_instance_method() {
    // 1. 查找类
    jclass java_cls = g_env->FindClass("com/example/jniinvocation/JavaClass");
    // 2. 查找构造方法ID（<init>表示构造方法，签名为()V）
    jmethodID ctor_id = g_env->GetMethodID(java_cls, "<init>", "()V");
    // 3. 创建Java对象实例
    jobject java_obj = g_env->NewObject(java_cls, ctor_id);
    // 4. 查找实例方法ID
    jmethodID method_id = g_env->GetMethodID(java_cls, "getInstanceMessage", "()Ljava/lang/String;");
    // 5. 调用实例方法
    jstring j_msg = (jstring)g_env->CallObjectMethod(java_obj, method_id);
    // 6. 处理结果并释放资源
    const char* msg = g_env->GetStringUTFChars(j_msg, nullptr);
    LOGD("Java instance method return: %s", msg);
    // 释放资源
    g_env->ReleaseStringUTFChars(j_msg, msg);
    g_env->DeleteLocalRef(j_msg);
    g_env->DeleteLocalRef(java_obj);
    g_env->DeleteLocalRef(java_cls);
}
```

步骤四：销毁JVM并释放资源

```cpp
// 销毁JVM
void destroy_jvm() {
    if (g_jvm != nullptr) {
        g_jvm->DestroyJavaVM();
        g_jvm = nullptr;
        g_env = nullptr;
    }
}
// Native入口函数
extern "C" JNIEXPORT void JNICALL
Java_com_example_jniinvocation_MainActivity_invokeJavaFromNative(
        JNIEnv* env, jobject /* this */) {
    // 1. 加载并创建JVM
    if (!load_jvm_library()) {
        return;
    }
    // 2. 调用Java静态方法
    call_java_static_method();
    // 3. 调用Java实例方法
    call_java_instance_method();
    // 4. 销毁JVM
    destroy_jvm();
}
```

步骤五：CMake配置（链接dl库）

```bash
add_library(
        jni-invocation
        SHARED
        jvm_loader.cpp
        java_caller.cpp)
target_link_libraries(
        jni-invocation
        log
        dl) # dl库（用于动态加载libjvm.so）
```

三、核心特点

1、颠覆传统“Java调用Native”的模式，实现Native主导的跨语言调用。

2、可复用现有Java库（无需重写为C/C++）。

3、需注意JVM生命周期管理（避免内存泄漏）和线程安全（JNIEnv是线程局部的）。

### 4.7、NDK实战应用场景总结

Hello JNI：核心是Java声明native方法、Native按JNI规则实现、CMake编译so库，是JNI通信的最小模板。

Native Activity：基于ANativeActivity结构体和android\_native\_app\_glue库，纯C/C++实现Activity生命周期和UI绘制。

Audio Effects：通过AAudio/OpenSL ES操作音频底层流，附加特效器实现低延迟音频处理。

Camera2 NDK：直接调用相机HAL层API，获取原始帧数据并实现高性能预览/拍摄。

OpenGL ES：通过EGL创建GL上下文，跨平台GLSL着色器+C/C++渲染逻辑实现高性能图形绘制。

JNI Invocation：Native主动加载JVM动态库、创建虚拟机实例，实现Native主导调用Java代码。

这些示例覆盖了NDK开发的核心场景，从基础JNI通信到高级硬件交互/跨平台渲染，是Android NDK开发的权威实践范本。

五、进阶优化类

### 5.1、如何对NDK开发的Native代码进行性能分析？该项目是否有相关示例？

一、Native代码性能分析的核心工具与方法

Native代码性能分析的核心目标是定位CPU占用过高、内存泄漏、函数执行耗时过长等问题，Android官方提供了多套工具链，结合ndk-samples的使用场景，核心方法如下：

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/22-100001239.png)

**二、ndk-samples的相关示例与实践**

ndk-samples未单独提供性能分析的示例模块，但所有示例代码均遵循“可性能分析”的规范（如函数模块化、无冗余逻辑），且项目README中明确推荐使用Simpleperf和CPU Profiler分析性能，例如：分析opengl-es示例的渲染性能：用CPU Profiler可定位draw\_frame函数的耗时，优化GLSL着色器或顶点数据处理逻辑，分析audio-effects示例的音频延迟：用Simpleperf查看on\_audio\_data\_callback的执行耗时，调整音频缓冲区大小。

**三、核心分析维度**

CPU维度：关注高频调用的Native函数（如pthread\_create、glDrawArrays）的耗时占比。

内存维度：用ASAN检测malloc/free不匹配、数组越界等问题。

线程维度：分析多线程竞争（如pthread\_mutex\_lock的阻塞时间）。

### 5.2、NDK开发中如何减小so库的体积？该项目有哪些优化思路？

so库体积过大是NDK开发的常见问题，ndk-samples通过**编译配置+代码优化**双层策略减小体积，核心思路如下：

**一、核心优化方法（结合项目配置）**

**方法一：筛选ABI架构（项目核心优化）**

Android支持多种ABI，但90%+设备为arm64-v8a，项目在build.gradle中仅编译核心ABI：

```javascript
android {
    defaultConfig {
        ndk {
            // 仅编译arm64-v8a（64位）和x86_64（模拟器），排除armeabi-v7a/x86
            abiFilters 'arm64-v8a', 'x86_64'
        }
    }
}
```

效果：so库体积直接减少50%+（如hello-jni的so库从4个架构缩减为2个）。

**方法二：编译优化（CMake配置）**

```bash
# 1. 启用代码压缩（-Os）和死代码剥离
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Os -ffunction-sections -fdata-sections")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Os -ffunction-sections -fdata-sections")
# 2. 链接时剥离无用代码
target_link_libraries(native-lib
    -Wl,--gc-sections # 移除未使用的函数/数据段
    log)
# 3. 去除调试符号（Release模式）
if (CMAKE_BUILD_TYPE STREQUAL "Release")
    set(CMAKE_STRIP "${ANDROID_NDK}/toolchains/llvm/prebuilt/linux-x86_64/bin/llvm-strip")
    execute_process(COMMAND ${CMAKE_STRIP} ${CMAKE_LIBRARY_OUTPUT_DIRECTORY}/libnative-lib.so)
endif()
```

效果：hello-jni的so库体积从100KB缩减至30KB左右。

**方法三：选择轻量STL（项目默认优化）**

NDK提供多种C++标准库，项目优先使用轻量版本：

```javascript
externalNativeBuild {
    cmake {
        // 用c++_static（静态链接，体积小）代替c++_shared（动态链接，体积大）
        arguments "-DANDROID_STL=c++_static"
    }
}
```

对比：c++\_static比c++\_shared减少约20KB体积（小型示例）。

**方法四：禁用无用功能（代码级优化）**

1、避免引入无用头文件（如#include <iostream>改为#include <cstdio>）。

2、移除调试日志（Release模式下屏蔽\_\_android\_log\_print）。

**二、ndk-samples的最佳实践总结**

1、优先编译arm64-v8a，仅在兼容旧设备时添加armeabi-v7a。

2、Release模式下必须剥离调试符号、启用死代码剥离。

2、小型示例使用c++\_static，大型项目（如opengl-es）可权衡使用c++\_shared（减少重复编译）。

### 5.3、Native代码的调试方法有哪些？如何在Android Studio中调试该项目的Native代码？

**一、Native代码的核心调试方法**

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/23-100001237.png)

**二、AS中调试ndk-samples的Native代码（以hello-jni为例）**

**步骤一：**配置调试符号（关键）

确保build.gradle启用调试符号（默认Debug模式已开启）：

```javascript
android {
    defaultConfig {
        ndk {
            // 保留完整调试符号（FULL），Release模式设为NONE
            debugSymbolLevel 'FULL'
        }
    }
}
```

**步骤二：**设置Native断点

1、打开hello-jni/src/main/cpp/native-lib.cpp，在stringFromJNI函数内点击行号左侧，添加断点。

2、确保运行配置为“Debug”（顶部工具栏选择“app > Debug”）。

3、连接设备/启动模拟器，点击“Debug”按钮运行项目。

**步骤三：**调试操作（核心）

变量监视：在AS底部“Debug”面板，切换到“Variables”，查看env、hello等变量的值。

单步执行：使用“Step Over (F8)”逐行执行代码，查看NewStringUTF的执行过程。

调用栈分析：在“Frames”面板，查看Java层MainActivity.stringFromJNI()到Native层的调用链路。

表达式求值：在“Evaluate”框中输入hello.c\_str()，实时查看C++字符串值。

**步骤四：**调试多线程（以threads示例为例）

1、在threadFunc函数中设置断点。

2、运行调试后，AS会自动检测子线程，在“Threads”面板切换线程，查看不同线程的执行状态。

3、使用“Pause”按钮暂停所有线程，分析线程同步问题（如互斥锁阻塞）。

### 5.4、该项目中如何实现Native层的多线程开发？需要注意哪些线程安全问题？

**一、项目中Native多线程的实现（以threads示例为例）**

ndk-samples/threads基于POSIX线程（pthread）实现Native多线程，核心步骤如下。

**步骤一：**创建线程（核心代码）

```cpp
#include <pthread.h>
#include <android/log.h>
#define LOG_TAG "NativeThreads"
#define LOGD(...) __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, __VA_ARGS__)

// 全局JavaVM（用于子线程获取JNIEnv）
JavaVM* g_java_vm = nullptr;
// 线程函数（必须为void*(*)(void*)类型）
void* thread_func(void* arg) {
    JNIEnv* env = nullptr;
    // 1. 子线程附加到JVM（JNIEnv是线程局部的）
    g_java_vm->AttachCurrentThread(&env, nullptr);

    // 2. 线程业务逻辑（模拟耗时操作）
    for (int i = 0; i < 5; i++) {
        LOGD("Thread %ld running: %d", (long)arg, i);
        sleep(1);
    }

    // 3. 分离线程（释放资源）
    g_java_vm->DetachCurrentThread();
    return nullptr;
}

// 创建多个线程
extern "C" JNIEXPORT void JNICALL
Java_com_example_threads_MainActivity_startNativeThreads(
        JNIEnv* env, jobject /* this */, jint count) {
    // 保存JavaVM（全局唯一）
    env->GetJavaVM(&g_java_vm);

    // 创建count个线程
    pthread_t threads[count];
    for (long i = 0; i < count; i++) {
        int ret = pthread_create(&threads[i], nullptr, thread_func, (void*)i);
        if (ret != 0) {
            LOGE("Create thread %ld failed: %d", i, ret);
        }
    }

    // 等待所有线程结束（可选）
    for (int i = 0; i < count; i++) {
        pthread_join(threads[i], nullptr);
    }
}
```

**步骤二：**线程同步（互斥锁示例）

```cpp
// 全局互斥锁
pthread_mutex_t g_mutex;
// 共享资源
int g_shared_value = 0;
void* thread_sync_func(void* arg) {
    pthread_mutex_lock(&g_mutex); // 加锁
    g_shared_value++; // 修改共享资源
    LOGD("Thread %ld: shared_value = %d", (long)arg, g_shared_value);
    pthread_mutex_unlock(&g_mutex); // 解锁
    return nullptr;
}
// 初始化互斥锁
extern "C" JNIEXPORT void JNICALL
Java_com_example_threads_MainActivity_initMutex(JNIEnv* env, jobject /* this */) {
    pthread_mutex_init(&g_mutex, nullptr);
}
```

**二、Native多线程的核心线程安全问题（项目重点规避）**

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/24-100001241.png)

### 5.5、NDK开发中如何处理不同Android版本的API兼容性问题？该项目有哪些应对策略？

Android不同版本的NDK API支持度不同（如AAudio仅在API 28+支持），ndk-samples通过**编译时检测+运行时适配**解决兼容性问题，核心策略如下。

**一、核心兼容方案（结合项目代码）**

**方案一：**编译时指定最小API级别（Gradle配置）

```javascript
android {
    defaultConfig {
        minSdk 21 // 最低兼容Android 5.0
        externalNativeBuild {
            cmake {
                // 指定NDK API级别（≥minSdk）
                arguments "-DANDROID_PLATFORM=android-21"
            }
        }
    }
}
```

**方案二：**运行时检测API Level（代码级适配）

```cpp
#include
 <android/api-level.h>
#include
 <aaudio/AAudio.h>
// 音频API适配（AAudio/OpenSL ES）
void init_audio() {
    // 运行时检测Android版本
    if (android_get_device_api_level() >= 28) {
        // API 28+使用AAudio（低延迟）
        init_aaudio();
    } else {
        // 低版本降级使用OpenSL ES
        init_opensl_es();
    }
}
```

**方案三：**编译时宏定义（CMake/代码）

```cs
# CMake中根据API Level定义宏
if (${ANDROID_PLATFORM_LEVEL} >= 28)
    add_definitions(-DUSE_AAUDIO=1)
else()
    add_definitions(-DUSE_OPENSL_ES=1)
endif()
cpp
// 代码中根据宏选择实现
#ifdef
 USE_AAUDIO
    init_aaudio();
#else
    init_opensl_es();
#endif
```

**方案四：**使用NDK兼容性库

NDK提供android\_compat.h等封装，兼容新旧API：

```cpp
#include
 <android/compat.h>
// 使用兼容版函数，自动适配新旧API
ANativeWindow_compat_lock(window, &buffer, nullptr);
```

**二、ndk-samples的典型兼容案例**

audio-effects：AAudio（API 28+）和OpenSL ES（API 16+）双实现，运行时自动切换。

camera2-ndk：Camera2 NDK API仅在API 24+支持，低版本提示“不支持相机功能”。

opengl-es：GL ES 3.0（API 18+）和2.0（API 8+）适配，编译时指定ANDROID\_GLES\_VERSION。

**5.6、如何对NDK项目进行单元测试？该项目是否提供了测试示例？**

一、Native单元测试的核心方法

NDK项目单元测试分两类：Native层独立测试（GTest）和Java层调用Native测试（JUnit），ndk-samples提供了基础测试示例。

**方法一：Google Test（GTest）测试Native代码（项目推荐）**

**步骤一：**配置GTest（CMakeLists.txt）

```bash
# 引入GTest（NDK自带）
include(ExternalProject)
ExternalProject_Add(
        gtest
        SOURCE_DIR ${ANDROID_NDK}/sources/third_party/googletest
        CMAKE_ARGS -DCMAKE_TOOLCHAIN_FILE=${CMAKE_TOOLCHAIN_FILE}
                   -DANDROID_ABI=${ANDROID_ABI}
                   -DANDROID_PLATFORM=${ANDROID_PLATFORM}
        INSTALL_COMMAND ""
)
# 编译测试可执行文件
add_executable(native_test
        test/native_test.cpp)
# 链接GTest和被测库
target_link_libraries(native_test
        gtest
        native-lib
        log)
# 推送测试可执行文件到设备
add_custom_command(TARGET native_test POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy $<TARGET_FILE:native_test> ${CMAKE_SOURCE_DIR}/test/
        COMMAND adb push ${CMAKE_SOURCE_DIR}/test/native_test /data/local/tmp/
)
```

**步骤二****：**编写测试用例（native\_test.cpp）

```cpp
#include
 <gtest/gtest.h>
#include
 "native-lib.h"
// 测试stringFromJNI函数
TEST(HelloJNITest, StringReturn) {
    std::string result = get_hello_string(); // 被测函数
    EXPECT_EQ(result, "Hello from C++"); // 断言
}
int main(int argc, char** argv) {
    testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```

**方法二：JUnit测试（Java调用Native）**

ndk-samples/hello-jni提供了简单的JUnit测试：

```java
package com.example.hellojni;
import org.junit.Test;
import static org.junit.Assert.*;
public class NativeLibTest {
    static {
        System.loadLibrary("native-lib");
    }
    // 测试Native方法返回值
    @Test
    public void stringFromJNI_returnsCorrectString() {
        MainActivity activity = new MainActivity();
        String result = activity.stringFromJNI();
        assertEquals("Hello from C++", result);
    }
}
```

**二、ndk-samples的测试示例情况**

基础测试：hello-jni、threads等示例包含JUnit测试（在src/test目录），测试Native方法的核心功能。

高级测试：camera2-ndk、opengl-es等复杂示例提供GTest测试用例，测试相机帧处理、图形渲染等核心逻辑。

项目规范：所有测试用例遵循“单一职责”，覆盖核心函数的正常/异常场景（如参数为空、API不兼容）。

### 5.7、NDK进阶优化总结

**Native性能分析：**核心工具为AS CPU Profiler（可视化）、Simpleperf（精准）、ASAN（内存），项目无专用分析示例，但代码适配所有分析工具。

**减小so库体积：**核心策略为ABI筛选、编译优化（-Os）、剥离调试符号、选择轻量STL，项目通过abiFilters和CMake参数实现核心优化。

**Native调试：**主流方法为AS LLDB调试（断点+变量监视），需配置调试符号，多线程调试需关注JNIEnv的线程局部性。

**Native多线程：**基于pthread实现，核心安全问题为JNIEnv线程隔离、共享资源竞争，项目通过JavaVM全局保存、互斥锁规避风险。

**API兼容性：**通过编译时指定API级别、运行时检测版本、宏定义适配，项目优先使用高版本API并降级兼容低版本。

**单元测试：**支持GTest（Native独立测试）和JUnit（Java调用测试），项目提供基础JUnit示例和GTest配置模板。

六、工程实践与最佳实践类

### 6.1、该项目的目录结构设计有哪些值得借鉴的地方？

ndk-samples作为谷歌官方NDK示例项目，其目录结构遵循**模块化、标准化、易扩展**的核心设计原则，是实际NDK项目的最佳范本，值得借鉴的关键点如下：

**一、整体结构：按功能模块独立拆分，低耦合**

项目根目录以功能场景为单位拆分独立子模块（如hello-jni、camera2-ndk、opengl-es），每个模块是可独立编译运行的完整NDK示例，结构如下：

```bash
ndk-samples/
├── hello-jni/          # 基础JNI通信示例
├── native-activity/    # 纯Native Activity示例
├── audio-effects/      # 音频特效示例
├── camera2-ndk/        # 相机NDK示例
├── opengl-es/          # OpenGL ES渲染示例
├── jni-invocation/     # Native调用JVM示例
├── threads/            # Native多线程示例
├── README.md           # 全局说明（环境、编译、核心概念）
└── build.gradle        # 根工程Gradle配置（统一依赖版本）
```

**借鉴点：**实际项目中可按“功能域”拆分Native模块（如video-process/、audio-engine/），避免所有Native代码混在一个cpp目录，降低维护成本。

**二、单模块结构：遵循Android标准+Native分层**

以hello-jni为例，单模块目录严格遵循Android项目规范，同时清晰分离Native代码：

```bash
hello-jni/
├── src/
│   ├── main/
│   │   ├── java/                # Java层代码（Activity、Native方法声明）
│   │   │   └── com/example/hellojni/
│   │   ├── cpp/                 # Native层核心代码
│   │   │   ├── CMakeLists.txt   # Native编译脚本（与源码同目录）
│   │   │   └── native-lib.cpp   # Native实现代码
│   │   ├── res/                 # 资源文件（UI布局、字符串）
│   │   └── AndroidManifest.xml  # 清单文件（权限、组件声明）
│   └── test/                    # 单元测试代码（Java/Native测试）
├── build.gradle                 # 模块级Gradle配置（NDK/CMake参数）
└── proguard-rules.pro           # 混淆规则（Java层）
```

**核心借鉴点：**

1、Native代码与Java代码同模块但分目录（cpp/ vs java/），路径清晰。

2、CMakeLists.txt与Native源码同目录，无需跨路径引用，编译配置更直观。

3、测试代码独立放在test/，与业务代码分离，符合“测试驱动”规范。

**三、Native代码内部：按功能/类型分层（复杂模块）**

对于opengl-es、camera2-ndk等复杂模块，Native代码进一步细分：

```bash
opengl-es/src/main/cpp/
├── egl/            # EGL上下文封装（平台相关）
│   ├── egl_init.cpp
│   └── egl_init.h
├── render/         # 渲染核心逻辑（跨平台）
│   ├── renderer.cpp
│   └── renderer.h
├── shaders/        # GLSL着色器（纯文本/字符串）
│   └── shaders.h
└── CMakeLists.txt
```

**借鉴点：**将“平台相关代码”（如EGL、NativeWindow）与“跨平台核心逻辑”（如渲染算法）分离，便于跨平台复用和维护。

**四、配置文件：统一版本，减少冗余**

1、根工程build.gradle统一管理AGP、NDK、CMake版本，避免各模块版本不一致。

2、模块级build.gradle仅配置当前模块的特有参数（如ABI、编译参数），复用根工程的公共配置。

### 6.2、在实际项目中，如何合理划分Java层和Native层的职责？该项目有哪些参考？

NDK开发的核心原则是“扬长避短”：将Native层擅长的“高性能、底层交互、跨平台”逻辑下沉，将Java层擅长的“Android生命周期、UI交互、系统API封装”上提，ndk-samples的职责划分是典型参考，具体如下：

**一、核心职责划分原则（结合项目示例）**

![图片](assets/32-ndk-kaifatongguanzhinan-yi-ndk-samples-weili-d/25-100001240.png)

**二、项目中的典型职责划分案例**

**案例一：**hello-jni（基础分工）

Java层：声明Native方法、加载so库、UI显示（TextView）、生命周期管理。

Native层：实现字符串返回逻辑（简单计算/数据生成），无任何UI/生命周期代码。

**案例二：**camera2-ndk（复杂分工）

Java层：申请相机权限、提供SurfaceView（预览窗口）、处理Activity生命周期。

Native层：枚举相机设备、创建捕获会话、处理原始帧数据（YUV/RAW）、实时图像增强。

**案例三：**native-activity（极限分工）

Java层：仅在AndroidManifest.xml声明NativeActivity（无业务代码）。

Native层：完全接管生命周期（onCreate/onDestroy）、输入事件（触控/按键）、UI绘制（EGL/OpenGL）。

**三、实际项目的避坑点**

避免“过度Native化”：如将简单的字符串拼接、参数传递放在Native层，增加JNI调用开销。

避免“Native层处理Android特有逻辑”：如Native层直接调用Android系统API（如Toast），需通过JNI回调Java层实现。

核心逻辑封装：将Native层功能封装为“黑盒”，Java层仅通过少量接口调用（如camera2-ndk的Java层仅调用startPreview()/stopPreview()）。

### 6.3、NDK开发中如何进行代码混淆和安全加固？该项目是否涉及相关内容？

**一、Native代码的安全风险**

NDK开发的核心风险是so库被逆向分析（如IDA Pro反编译），导致核心算法/逻辑泄露，而Java层混淆（ProGuard）无法作用于Native代码，需针对性加固。

**二、Native代码混淆/加固的核心方法**

ndk-samples作为官方示例，未涉及代码混淆/加固（核心目标是展示功能，而非安全），但实际项目中可通过以下方式加固：

**方法一：**Native代码混淆（OLLVM）

原理：基于LLVM的混淆框架（OLLVM），对Native代码进行控制流平坦化、指令替换、虚假控制流等混淆，增加反编译难度。

步骤：

1、编译OLLVM编译器（适配NDK的LLVM版本）。

2、修改CMakeLists.txt，指定OLLVM作为编译器：

```swift
set(CMAKE_C_COMPILER /path/to/ollvm/bin/clang)
set(CMAKE_CXX_COMPILER /path/to/ollvm/bin/clang++)
# 添加混淆参数
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -mllvm -fla -mllvm -sub -mllvm -bcf")
```

3、编译so库，混淆后的代码反编译后难以阅读。

**方法二：**so库加壳（商业加固工具）

原理：对编译后的so库进行加密，运行时动态解密加载，防止直接反编译。

常用工具：腾讯乐固、360加固保、爱加密等，支持so库加壳、防调试、反注入。

步骤：编译so库后，通过加固工具上传APK/so库，选择“Native加固”，生成加固后的包。

**方法三：**防调试/反逆向

禁用调试器：Native层检测是否被调试（如ptrace检测），发现调试则退出：

```cpp
#include <sys/ptrace.h>
void anti_debug() {
    if (ptrace(PTRACE_TRACEME, 0, 1, 0) == -1) {
        // 检测到调试器，退出程序
        exit(1);
    }
}
```

隐藏符号表：编译时剥离so库的符号表（Release模式），避免反编译时看到函数名：

```bash
# 剥离符号表
if (CMAKE_BUILD_TYPE STREQUAL "Release")
    set(CMAKE_STRIP "${ANDROID_NDK}/toolchains/llvm/prebuilt/linux-x86_64/bin/llvm-strip")
    execute_process(COMMAND ${CMAKE_STRIP} --strip-all ${CMAKE_LIBRARY_OUTPUT_DIRECTORY}/libnative-lib.so)
endif()
```

**方法四：**JNI层安全校验

校验调用来源：Native层检测调用者的包名/签名，防止so库被其他应用盗用：

```cpp
#include
 <android/content/pm/PackageManager.h>
bool check_package_signature(JNIEnv* env, jobject context) {
    // 获取包名/签名，与预设值对比
    // ...
    return is_valid;
}
```

**三、Java层配套加固**

启用ProGuard/R8混淆：混淆Java层代码，隐藏Native方法的调用逻辑。

保护so库加载：对so库加载路径、名称进行加密，避免静态分析。

### 6.4、该项目中如何集成第三方C/C++库？有哪些关键步骤？

ndk-samples虽未直接集成第三方开源库（如FFmpeg、OpenCV），但提供了系统库集成的标准流程（如log、AAudio、GLESv3），可复用至第三方库集成，核心步骤如下（分“预编译so库”和“源码库”两类）：

**一、集成预编译第三方so库（最常用）**

预编译库是已编译好的so/a库（如OpenCV的Android版so），步骤以集成libthirdparty.so为例：

**步骤一：**导入库文件到项目

```bash
hello-jni/src/main/
├── cpp/
│   ├── CMakeLists.txt
│   └── native-lib.cpp
└── jniLibs/          # 新建jniLibs目录（Android标准路径）
    ├── arm64-v8a/
    │   └── libthirdparty.so
    └── x86_64/
        └── libthirdparty.so
```

**步骤二：**配置CMakeLists.txt（链接库）

```bash
cmake_minimum_required(VERSION 3.22.1)
project("hellojni")
# 1. 声明第三方库（导入预编译so）
add_library(thirdparty SHARED IMPORTED)
# 2. 指定第三方库的路径（按ABI匹配）
set_target_properties(thirdparty PROPERTIES
    IMPORTED_LOCATION ${CMAKE_SOURCE_DIR}/../jniLibs/${ANDROID_ABI}/libthirdparty.so
)
# 3. 指定第三方库的头文件路径
include_directories(${CMAKE_SOURCE_DIR}/include/thirdparty)
# 4. 编译自有Native库
add_library(native-lib SHARED native-lib.cpp)
# 5. 链接第三方库+系统库
target_link_libraries(native-lib
    thirdparty  # 第三方库
    log         # 系统库
)
```

**步骤三：**在Native代码中调用第三方库

```cpp
#include
 <thirdparty/thirdparty.h> // 第三方库头文件
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_hellojni_MainActivity_stringFromJNI(JNIEnv* env, jobject) {
    // 调用第三方库函数
    const char* thirdparty_result = thirdparty_func();
    return env->NewStringUTF(thirdparty_result);
}
```

**二、集成第三方源码库（自定义编译）**

若第三方库仅提供源码（如自定义算法库），步骤如下。

**步骤一：**导入源码到项目

```css
hello-jni/src/main/cpp/
├── CMakeLists.txt
├── native-lib.cpp
└── thirdparty/       # 第三方源码目录
    ├── src/
    │   ├── func1.cpp
    │   └── func2.cpp
    └── include/
        └── thirdparty.h
```

**步骤二：**配置CMakeLists.txt（编译源码）

```bash
# 1. 编译第三方源码为静态库
add_library(thirdparty STATIC
    thirdparty/src/func1.cpp
    thirdparty/src/func2.cpp
)
# 2. 指定第三方库的头文件路径
target_include_directories(thirdparty PUBLIC
    ${CMAKE_SOURCE_DIR}/thirdparty/include
)
# 3. 编译自有库并链接
add_library(native-lib SHARED native-lib.cpp)
target_link_libraries(native-lib
    thirdparty
    log
)
```

**三、关键注意事项（项目隐含的规范）**

ABI匹配：第三方库的ABI需与项目abiFilters一致（如仅编译arm64-v8a，则第三方库仅需提供该ABI）。

库类型：静态库（a）编译后合并到自有so中，动态库（so）需随APK打包。

依赖传递：若第三方库依赖其他系统库（如zlib），需在target\_link\_libraries中补充链接。

### 6.5、跨平台开发（如iOS/Android）中，如何复用NDK编写的Native代码？该项目有哪些思路？

ndk-samples的核心设计目标之一是“**跨平台代码复用**”，尤其是opengl-es、audio-effects等模块，提供了完整的跨平台复用思路，核心方法是“**抽离平台无关逻辑，封装平台相关接口**”。

**一、核心复用策略（结合项目示例）**

**策略一：**抽离纯跨平台核心逻辑（无任何平台API）

将算法、业务逻辑、数据处理等与平台无关的代码抽离为独立模块，不包含任何Android/iOS特有API，项目示例：opengl-es的renderer.cpp（渲染逻辑）、GLSL着色器代码：

```javascript
// 跨平台渲染逻辑（Android/iOS通用）
void draw_triangle() {
   glClear(GL_COLOR_BUFFER_BIT);
   glDrawArrays(GL_TRIANGLES, 0, 3);
}
```

复用方式：该代码无需修改，可直接拷贝到iOS项目中，通过Xcode编译为静态库。

**策略二：**封装平台相关接口（抽象层）

将平台特有逻辑（如日志、窗口、音频流）封装为抽象接口，不同平台实现不同的底层逻辑，项目示例：audio-effects的音频接口封装：

```cs
// 抽象音频接口（跨平台）
class AudioEngine {
public:
    virtual void start() = 0;
    virtual void stop() = 0;
    virtual ~AudioEngine() = default;
};
// Android实现（AAudio/OpenSL ES）
class AndroidAudioEngine : public AudioEngine {
public:
    void start() override { /* AAudio启动逻辑 */ }
    void stop() override { /* AAudio停止逻辑 */ }
};
// iOS实现（AudioToolbox）
// 拷贝到iOS项目中实现
class iOSAudioEngine : public AudioEngine {
public:
    void start() override { /* iOS音频启动逻辑 */ }
    void stop() override { /* iOS音频停止逻辑 */ }
};
```

复用方式：抽象接口代码跨平台复用，平台实现代码各自编写，核心逻辑（如音频数据处理）仍复用。

**策略三：**统一编译脚本（CMake跨平台配置）

ndk-samples使用CMake作为编译工具，而CMake支持Android/iOS双平台编译，可通过条件编译适配不同平台：

```php
# CMake跨平台配置
if (ANDROID)
    # Android编译参数（链接AAudio、log库）
    target_link_libraries(native-lib aaudio log)
elseif (IOS)
    # iOS编译参数（链接AudioToolbox库）
    target_link_libraries(native-lib "-framework AudioToolbox")
endif()
```

**二、项目中的跨平台复用案例**

opengl-es：核心渲染逻辑（GLSL、顶点数据、绘制函数）100%复用至iOS，仅EGL（Android）/EAGL（iOS）的上下文初始化代码不同。

threads：pthread多线程代码可直接复用至iOS（iOS支持pthread），仅JNIEnv相关逻辑需替换为iOS的Objective-C桥接。

audio-effects：音频数据处理逻辑（如混响算法）复用，仅音频流创建（AAudio vs AudioToolbox）需平台适配。

**三、实际项目的复用落地建议**

建立跨平台代码仓库：将核心逻辑放在独立仓库，Android/iOS项目通过子模块引入。

避免平台耦合：核心代码中禁止直接调用\_\_android\_log\_print、ANativeWindow等Android特有API。

统一数据结构：跨平台代码使用标准C/C++数据结构（如std::string、std::vector），避免JNI类型（如jstring）。

### 6.6、该项目的版本迭代中，NDK相关技术有哪些演进趋势？

ndk-samples的版本迭代与Android NDK的技术演进高度同步，从早期的Android.mk到现代的CMake/AAudio，反映了NDK开发的核心趋势，具体如下。

**一、编译工具：从Android.mk到CMake（主流化）**

早期版本：项目使用Android.mk/Application.mk（Makefile语法）编译Native代码，语法繁琐，跨平台差。

现版本：全面迁移至CMake，语法更简洁、跨平台支持更好，AS集成度更高。

趋势：CMake成为NDK编译的唯一推荐工具，Android.mk已被废弃（NDK r25+不再推荐）。

**二、音频API：从OpenSL ES到AAudio（低延迟化）**

早期版本：音频示例基于OpenSL ES（兼容旧版本，但延迟高）。

现版本：新增AAudio示例（NDK r23+），专注低延迟音频（延迟<10ms），适配实时音频场景。

趋势：AAudio成为Android高音质/低延迟音频的首选，OpenSL ES仅用于兼容Android 7.0以下设备。

**三、开发模式：从“Java主导”到“Native主导”（轻量化）**

早期版本：仅hello-jni等基础示例，Native层仅作为Java层的补充。

现版本：新增native-activity示例，支持纯Native层开发Activity，无需Java代码。

趋势：Native层可接管更多Android组件逻辑（如Service、BroadcastReceiver），适合游戏、高性能应用。

**四、调试/性能工具：从基础到智能化**

早期：依赖ndk-gdb命令行调试，性能分析工具简陋。

现版本：全面适配AS的CPU Profiler、Memory Profiler，支持ASAN（内存检测）、Simpleperf（精准性能分析）。

趋势：工具链与AS深度集成，调试/性能分析更可视化、精准化。

**五、API级别：从兼容低版本到聚焦高版本（现代化）**

早期版本：最低兼容Android 4.0（API 14），适配老旧API。

现版本：最低兼容Android 5.0（API 21），优先使用高版本API（如Camera2 NDK、AAudio）。

趋势：NDK逐步放弃对Android 5.0以下版本的支持，聚焦高版本API的性能/功能优化。

**六、语言特性：从C到C++17+（现代化）**

早期版本：Native代码以C为主，少量C++98。

现版本：全面使用C++17，支持std::string、std::thread、Lambda表达式等现代特性。

趋势：C++成为NDK开发的主流语言，C仅用于底层硬件交互。

**七、安全/稳定性：从功能实现到安全加固**

早期版本：仅关注功能实现，无内存安全检测。

现版本：集成ASAN（内存泄漏/越界检测）、UBSAN（未定义行为检测），代码更健壮。

趋势：NDK工具链内置更多安全检测工具，原生支持内存安全、线程安全检测。

### 6.7、NDK工程实践与最佳实践总结

目录结构：核心借鉴点是“模块化拆分、Java/Native分目录、测试代码分离、CMake与源码同目录”，降低维护成本。

职责划分：Java层负责UI/生命周期/权限，Native层负责底层硬件/高性能计算/跨平台逻辑，避免过度Native化。

安全加固：项目未涉及，但实际项目可通过OLLVM混淆、so加壳、反调试实现，Java层配合ProGuard。

第三方库集成：核心步骤是“导入库文件→配置CMake→链接库→调用API”，需注意ABI匹配和库类型。

跨平台复用：抽离平台无关核心逻辑，封装平台相关接口，通过CMake统一编译，项目中opengl-es是典型示例。

技术演进：编译工具（CMake）、音频API（AAudio）、开发模式（Native Activity）、语言特性（C++17）是核心趋势，工具链更智能、性能更优、安全性更高。

## 七、Android ndk-samples项目总结

本文以谷歌官方android/ndk-samples项目为核心载体，通过六大类分层递进的问题，完成了对NDK技术从基础认知到工程实践的全链路剖析，从厘清NDK与SDK的本质区别、明确项目核心价值的基础认知，到搭建适配项目的开发环境、解析编译脚本配置的实操环节，再到深挖JNI方法签名、数据类型映射、ABI架构适配的核心原理，以及落地Native Activity、OpenGL ES渲染等典型实战场景，最后延伸至Native代码性能优化、多版本兼容性处理、跨平台代码复用的进阶与工程实践，形成了一套闭环的NDK技术学习体系，android/ndk-samples项目不仅为NDK技术提供了标准化的实践范例，其目录结构设计、Java与Native层职责划分等思路，也为实际项目开发提供了可复用的参考范式，通过对本文问题的深度研习，开发者既能夯实NDK理论基础，又能掌握落地实操技能，从而从容应对各类NDK开发场景，实现技术能力的质的跃升。
