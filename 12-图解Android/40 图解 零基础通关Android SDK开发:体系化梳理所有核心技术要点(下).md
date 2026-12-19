# 零基础通关Android SDK开发：体系化梳理所有核心技术要点（下）

> 原文链接：https://mp.weixin.qq.com/s/aHBT-TfqsQDkmWaVa507lg
> 公众号：图解Android开发
> 发布时间：2026-03-12

---

## 知识点总结：

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/01-100001889.png)

## 九、打包与构建篇

### 9.1、Android SDK如何打包为JAR包？适用场景是什么？

JAR包仅包含编译后的Java/Kotlin字节码（.class文件），无Android专属资源（布局、图片、Manifest等），是纯逻辑层的打包格式。

一、打包方法（Gradle实现）

方案一：纯Java/Kotlin模块（推荐，默认输出JAR）

新建Module时选择「Java Library」（非Android Library），模块配置如下：

```java
// 纯Java模块的build.gradle
plugins {
    id 'java-library'
    id 'org.jetbrains.kotlin.jvm' // 若使用Kotlin
}
java {
    sourceCompatibility = JavaVersion.VERSION_1_8
    targetCompatibility = JavaVersion.VERSION_1_8
}
// 仅依赖纯Java/Kotlin库
dependencies {
    implementation 'com.google.code.gson:gson:2.10.1'
    implementation kotlin('stdlib-jdk8')
}
```

执行打包命令：

```ruby
./gradlew :module-name:build
```

JAR包输出路径：

```apache
module-name/build/libs/module-name-1.0.0.jar
```

方案二：Android Library模块提取JAR（仅字节码）

若SDK基于Android Library开发，可自定义Task提取class文件打包：

```php
// Android Library的build.gradle
android {
    // 基础配置（minSdk、compileSdk等）
}

// 自定义打包JAR的Task
task buildJar(type: Jar) {
    archiveName = "sdk-core-1.0.0.jar" // 自定义JAR名称
    // 指定编译后的class文件目录
    from fileTree(dir: 'build/intermediates/classes/debug', include: '**/*.class')
    // 排除测试相关class
    exclude '**/test/**', '**/androidTest/**'
}

// 关联编译Task：编译后自动打包
buildJar.dependsOn(compileDebugJavaWithJavac)
```

执行命令：

```ruby
./gradlew :module-name:buildJar
```

JAR包输出到：

```javascript
module-name/build/libs/
```

二、适用场景

纯逻辑SDK：无Android API依赖（如Context、View）的工具类（字符串处理、数据解析）、算法库。

跨平台场景：Java后端/Android/iOS共用的核心逻辑。

非Android依赖方：需供纯Java项目集成的SDK。

三、局限性

无法包含Android资源、四大组件、权限声明、so库，也无法调用Android专属API。

### 9.2、Android SDK如何打包为AAR包？AAR结构包含什么？

AAR（Android Archive）是Android专属打包格式，支持所有Android资源和组件，是Android SDK的主流选择。

一、打包方法（默认自动）

Android Library模块默认输出AAR包，无需额外配置，核心Gradle配置：

```java
// Android Library的build.gradle
plugins {
    id 'com.android.library'
    id 'org.jetbrains.kotlin.android'
}

android {
    namespace "com.xxx.sdk"
    compileSdk 34
    defaultConfig {
        minSdk 21
        targetSdk 34
        versionCode 1       // 版本号（整数，用于升级判断）
        versionName "1.0.0" // 版本名（字符串，展示给开发者）
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    implementation 'androidx.core:core-ktx:1.12.0'
}
```

执行打包命令：

```ruby
./gradlew :module-name:build
```

AAR包输出路径：module-name/build/outputs/aar/module-name-release.aar（正式版）、module-name-debug.aar（测试版）。

二、AAR包核心结构（解压后）

AAR是压缩包，解压后包含Android SDK的所有核心内容：

```javascript
xxx-sdk-1.0.0.aar
├── AndroidManifest.xml  // 组件、权限、Theme声明
├── classes.jar          // Java/Kotlin字节码（核心逻辑）
├── res/                 // 布局、图片、strings.xml等资源
├── jni/                 // 各CPU架构的so库（armeabi-v7a/arm64-v8a等）
├── assets/              // 本地资产文件（如html、配置）
├── libs/                // 依赖的AAR/JAR包
└── proguard.txt         // 混淆规则（给宿主使用）
```

### 9.3、JAR与AAR在SDK开发中如何选择？

核心依据是SDK是否依赖Android专属能力，对比及选择原则如下。

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/02-100001910.png)

选择原则：

选JAR：SDK仅包含纯逻辑，无Android依赖，或需跨Java平台使用。

选AAR：SDK依赖Android API、包含UI/资源/组件、需声明权限/so库（99%的Android SDK选择）。

### 9.4、如何通过Gradle配置自定义SDK输出名称、版本、路径？

通过修改Android Library的build.gradle，可灵活控制AAR/JAR的输出属性：

一、自定义版本号

```cs
android {
    defaultConfig {
        // 基础版本配置
        versionCode 2          // 升级时递增（如1→2）
        versionName "1.1.0"    // 语义化版本（主版本.次版本.补丁）

        // 可选：从外部配置文件读取版本（便于管理）
        def versionProps = new Properties()
        versionProps.load(file('version.properties').newReader())
        versionCode versionProps['VERSION_CODE'].toInteger()
        versionName versionProps['VERSION_NAME']
    }
}
```

version.properties示例：

```apache
VERSION_CODE=2
VERSION_NAME=1.1.0
```

二、自定义输出名称

```kotlin
android {
    // 自定义AAR名称
    libraryVariants.all { variant ->
        variant.outputs.each { output ->
            if (output.outputFile.name.endsWith('.aar')) {
                // 格式：sdk名称-版本-构建类型.aar
                output.outputFileName = "xxx-sdk-${defaultConfig.versionName}-${variant.buildType.name}.aar"
            }
        }
    }
}

// 自定义JAR名称（纯Java模块）
java {
    archivesBaseName = "xxx-sdk-core" // 基础名称
    version = "1.1.0"                 // 版本
}
```

三、自定义输出路径

```php
android {
    libraryVariants.all { variant ->
        variant.outputs.each { output ->
            if (output.outputFile.name.endsWith('.aar')) {
                // 输出到：项目根目录/build/sdk/版本/
                def newPath = "${rootProject.buildDir}/sdk/${defaultConfig.versionName}/${variant.buildType.name}/"
                output.outputFileName = new File(newPath, output.outputFileName).absolutePath
            }
        }
    }
}

// 自定义JAR输出路径（自定义Task）
task buildJar(type: Jar) {
    archiveName = "xxx-sdk-core-1.1.0.jar"
    destinationDirectory = file("${rootProject.buildDir}/sdk/jar/") // 输出路径
    from fileTree(dir: 'build/intermediates/classes/debug', include: '**/*.class')
}
```

### 9.5、包含so库的SDK如何打包与适配不同CPU架构？

so库是C/C++编译的原生库，需按CPU架构适配，核心步骤如下。

一、so库存放路径（SDK模块内）

将so库按架构分类放入src/main/jniLibs/（默认路径，无需额外配置）：

```javascript
sdk-module/
└── src/
    └── main/
        └── jniLibs/
            ├── armeabi-v7a/  // 32位ARM（主流安卓设备）
            │   └── libxxx-sdk.so
            ├── arm64-v8a/    // 64位ARM（高端设备）
            │   └── libxxx-sdk.so
            ├── x86/          // x86（模拟器/少数平板）
            │   └── libxxx-sdk.so
            └── x86_64/       // x86_64（64位模拟器）
                └── libxxx-sdk.so
```

二、Gradle配置so库架构

指定支持的架构，避免打包无用架构增大体积：

```javascript
android {
    defaultConfig {
        ndk {
            // 仅保留主流架构（覆盖99%设备）
            abiFilters 'armeabi-v7a', 'arm64-v8a'
        }
    }
    // 打包时排除无用架构
    packagingOptions {
        exclude 'lib/x86/*.so'
        exclude 'lib/x86_64/*.so'
        // 避免so库重复（如依赖的第三方库包含相同so）
        pickFirst 'lib/**/*.so'
    }
}
```

三、适配策略

全架构打包：包含所有架构（体积大，适配所有设备）。

主流架构打包：仅保留armeabi-v7a/arm64-v8a（体积小，推荐）。

分架构打包：为不同架构单独打包AAR（如xxx-sdk-armeabi-v7a-1.0.0.aar），让宿主按需选择。

### 9.6、如何构建多渠道、多版本、多环境的SDK？

通过Gradle的productFlavors（产品风味）、buildTypes（构建类型）、buildConfigField（环境变量）实现多维度构建。

一、多环境构建（开发/测试/生产）

定义环境变量（如接口地址），区分不同环境：

```swift
android {
    buildTypes {
        // 开发环境
        debug {
            buildConfigField "String", "BASE_URL", "\"https://dev.xxx.com/api/\""
            buildConfigField "boolean", "LOG_ENABLE", "true" // 开启日志
        }
        // 测试环境
        beta {
            initWith release // 继承release的混淆配置
            buildConfigField "String", "BASE_URL", "\"https://test.xxx.com/api/\""
            buildConfigField "boolean", "LOG_ENABLE", "false"
        }
        // 生产环境
        release {
            buildConfigField "String", "BASE_URL", "\"https://api.xxx.com/\""
            buildConfigField "boolean", "LOG_ENABLE", "false"
        }
    }
}
```

SDK中使用环境变量：

```java
// 自动生成的BuildConfig类
val baseUrl = BuildConfig.BASE_URL
val logEnable = BuildConfig.LOG_ENABLE
```

二、多版本构建（免费版/付费版）

通过productFlavors定义版本差异：

```javascript
android {
    productFlavors {
        free {
            dimension "version" // 维度（多风味时必填）
            buildConfigField "boolean", "AD_ENABLE", "true" // 开启广告
            versionNameSuffix "-free" // 版本名后缀（1.0.0-free）
        }
        paid {
            dimension "version"
            buildConfigField "boolean", "AD_ENABLE", "false" // 关闭广告
            versionNameSuffix "-paid" // 版本名后缀（1.0.0-paid）
        }
    }
}
```

三、多渠道构建（华为/小米/应用宝）

```nginx
android {
    productFlavors {
        huawei {
            dimension "channel"
            buildConfigField "String", "CHANNEL_ID", "\"huawei\""
        }
        xiaomi {
            dimension "channel"
            buildConfigField "String", "CHANNEL_ID", "\"xiaomi\""
        }
    }
    // 自定义渠道包名称
    libraryVariants.all { variant ->
        variant.outputs.each { output ->
            if (output.outputFile.name.endsWith('.aar')) {
                def newName = "xxx-sdk-${defaultConfig.versionName}-${variant.flavorName}-${variant.buildType.name}.aar"
                output.outputFileName = newName
            }
        }
    }
}
```

四、多维度组合构建

若需同时支持“版本+渠道”，通过dimension区分维度，自动组合所有变体：

```nginx
android {
    flavorDimensions "version", "channel" // 维度顺序
    productFlavors {
        free { dimension "version" }
        paid { dimension "version" }
        huawei { dimension "channel" }
        xiaomi { dimension "channel" }
    }
}
```

构建组合变体（如免费版+华为渠道+生产环境）：

```ruby
./gradlew :module-name:assembleFreeHuaweiRelease
```

### 9.7、打包与构建总结

1、JAR包适用于纯Java/Kotlin逻辑SDK，AAR包支持所有Android资源/组件，是Android SDK的主流选择。

2、自定义打包可通过Gradle修改版本号、输出名称、路径，灵活适配发布需求。

3、含so库的SDK需按架构存放至jniLibs，优先保留armeabi-v7a/arm64-v8a减小体积。

4、多渠道/版本/环境的SDK可通过productFlavors（风味）、buildTypes（构建类型）实现，支持多维度组合构建。

## 十、混淆与加固篇

### 10.1、SDK如何配置Proguard/R8混淆？

Android Studio 3.4+默认使用R8作为混淆/优化工具（兼容Proguard规则），混淆配置分为「Gradle开关配置」和「混淆规则文件配置」两步，核心目标是精简代码、混淆类名/方法名，同时保证功能正常。

步骤一：Gradle启用混淆（Android Library模块）

```java
android {
    buildTypes {
        release {
            // 核心开关：启用混淆（R8）
            minifyEnabled true
            // 可选：移除无用资源（需配合keep.xml保留必要资源）
            shrinkResources true
            // 指定混淆规则文件（默认Proguard基础规则 + 自定义规则）
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'

            // 可选：强制使用Proguard（不推荐，R8更高效）
            // android.enableR8=false（需在gradle.properties中配置）
        }
    }
}
```

步骤二：编写核心混淆规则（proguard-rules.pro）

混淆规则需兼顾「混淆效果」和「功能稳定性」，以下是SDK通用基础规则：

```perl
# 基础优化配置
-optimizationpasses 5            # 优化次数（越多混淆越彻底）
-dontusemixedcaseclassnames      # 禁止混合大小写类名（避免Windows系统问题）
-dontskipnonpubliclibraryclasses # 不跳过非公共库类（保证第三方库兼容）
-dontpreverify                   # 关闭预校验（Android无需预校验）
-verbose                         # 输出混淆日志（便于排查问题）
# 保留核心属性（避免注解/行号丢失）
-keepattributes *Annotation*   # 保留所有注解（如@Keep、@SerializedName）
-keepattributes Signature      # 保留泛型（避免Gson解析泛型异常）
-keepattributes SourceFile,LineNumberTable # 保留行号（便于崩溃日志还原）
# 保留Android核心组件（SDK若包含四大组件需保留）
-keep public class * extends android.app.Activity
-keep public class * extends android.app.Service
-keep public class * extends android.content.BroadcastReceiver
-keep public class * extends android.content.ContentProvider
# Kotlin兼容（SDK使用Kotlin必须加）
-keep class kotlin.** { *; }
-keep class kotlin.Metadata { *; }
-dontwarn kotlin.** # 忽略Kotlin相关警告
-keepclasseswithmembers class * {
    kotlin.jvm.functions.Function0<*> get*();
}
# 保留序列化类（如Gson/Parcelable解析）
-keep class * implements java.io.Serializable { *; }
-keep class * implements android.os.Parcelable {
    public static final android.os.Parcelable$Creator *;
}
# 保留JNI调用方法（native方法名不能混淆）
-keepclasseswithmembernames class * {
    native <methods>;
}
```

### 10.2、混淆时如何保证对外API不被混淆？

对外API（宿主调用的类/方法/接口）若被混淆，会导致宿主出现NoSuchClassError/NoSuchMethodError，核心是通过-keep规则精准保留对外暴露的元素，推荐两种方式。

方式一：直接保留指定类/方法（简单直接）

```cpp
# 保留SDK入口类（完整保留类名、构造方法、公有方法/字段）
-keep public class com.xxx.sdk.SdkManager {
    public <init>(android.content.Context); // 保留构造方法
    public static com.xxx.sdk.SdkManager getInstance(); // 保留单例方法
    public void init(); // 保留初始化方法
    public <fields>; // 保留所有公有字段
    public <methods>; // 保留所有公有方法
}
# 保留对外回调接口（完整保留方法签名）
-keep interface com.xxx.sdk.callback.SdkCallback {
    public void onSuccess(java.lang.String);
    public void onError(int, java.lang.String);
}
# 保留指定包下所有对外API（简化版）
-keep public class com.xxx.sdk.api.** {
    public protected *; // 保留公有/受保护的所有元素
}
```

方式二：注解标记法（推荐，便于维护）

通过自定义注解标记对外API，统一保留，避免规则分散：

1、定义保留注解（SDK内）：

```kotlin
@Retention(RetentionPolicy.RUNTIME)
@Target(AnnotationTarget.CLASS, AnnotationTarget.FUNCTION, AnnotationTarget.FIELD)
annotation class KeepApi // 标记对外API
```

2、混淆规则保留带注解的元素：

```perl
# 保留自定义注解本身
-keep @com.xxx.sdk.annotation.KeepApi class *
# 保留类中带注解的字段/方法
-keepclassmembers class * {
    @com.xxx.sdk.annotation.KeepApi <fields>;
    @com.xxx.sdk.annotation.KeepApi <methods>;
}
```

3、SDK中标记对外API：

```kotlin
@KeepApi // 保留整个类
class SdkManager(context: Context) {
    @KeepApi // 保留该方法
    fun init() {}
    @KeepApi // 保留该字段
    val version: String = "1.0.0"
}
```

### 10.3、混淆后如何保留SDK内部必要类与反射调用类？

SDK内部的反射调用类、枚举类、序列化类若被混淆，会导致运行时异常，需针对性保留。

一、反射调用的实体类

混淆规则示例：

```perl
-keep class com.xxx.sdk.model.** { *; }
```

说明：Gson/JSON解析的实体类需完整保留字段/方法，避免反射时因字段/方法名被混淆导致解析失败。

二、枚举类

混淆规则示例：

```cpp
-keepclassmembers enum * {
    public static **[] values();
    public static ** valueOf(java.lang.String);
}
```

说明：避免枚举的values()/valueOf()方法被混淆，这两个方法是枚举类的核心方法，混淆后会导致枚举实例获取失败。

三、内部类/匿名内部类

混淆规则示例：

```perl
-keep class com.xxx.sdk.core.CoreManager$* { *; }
```

说明：保留内部类（$表示内部类分隔符），内部类被混淆后会导致外部类调用内部类时出现ClassNotFoundException或NoSuchMethodError。

四、动态加载的类

混淆规则示例：

```perl
-keep class com.xxx.sdk.plugin.** { *; }
```

说明：动态加载的插件类需保留完整类名，动态加载（如DexClassLoader）依赖完整的类名，混淆后会无法定位到目标类。

五、总结

1、反射/JSON解析相关类需完整保留字段和方法，是避免解析异常的核心规则。

2、枚举类需针对性保留values()和valueOf()方法，保证枚举基础功能可用。

3、内部类需通过$分隔符精准保留，防止跨类调用异常。

4、动态加载类必须保留完整类名，否则会因类名混淆导致加载失败。

### 10.4、SDK混淆后出现类找不到、方法找不到如何解决？

混淆后异常的核心原因是「必要类/方法被混淆/移除」，需按「定位→排查→解决」三步处理。

步骤一：定位问题根源

1、查看混淆日志：build/outputs/mapping/release/mapping.txt（混淆映射文件），搜索报错的类/方法名，确认是否被混淆。

2、临时禁用混淆：将minifyEnabled=false重新打包，若问题消失，说明是混淆导致。

3、查看资源移除日志：build/outputs/logs/shrinkResources-release.txt，确认是否有用资源被误删。

步骤二：常见异常解决方案

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/03-100001911.png)

步骤三：调试技巧

保留行号：混淆规则中添加-keepattributes SourceFile,LineNumberTable，崩溃日志可显示具体行号。

禁用优化：临时添加-dontoptimize，确认是否是优化导致的问题。

分模块混淆：先混淆核心模块，再逐步扩展，缩小问题范围。

### 10.5、SDK如何做代码保护与防逆向？

混淆仅能“混淆类名”，无法防止核心逻辑被反编译，需结合「商业加固」+「自研轻量级保护」提升安全性。

方案一：商业加固工具（推荐，效果最优）

主流平台：腾讯乐固、360加固保、阿里聚安全、梆梆安全，核心能力。

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/04-100001909.png)

使用步骤：

1、打包混淆后的AAR/JAR。

2、上传至加固平台，选择加固选项（如VMP保护、反调试）。

3、下载加固后的SDK包，交付给宿主。

方案二：自研轻量级保护（补充）

适用于无需高强度保护的场景，核心手段：

字符串加密：核心字符串（接口地址、密钥）加密存储，运行时解密。

```kotlin
object EncryptUtils {
  // 简单异或加密（生产建议用AES）
  private const val KEY = 0x12
  fun encrypt(str: String): String {
     val bytes = str.toByteArray()
     bytes.forEachIndexed { i, b -> bytes[i] = (b.toInt() xor KEY).toByte() }
     return Base64.encodeToString(bytes, Base64.NO_WRAP)
  }
  fun decrypt(encrypted: String): String {
     val bytes = Base64.decode(encrypted, Base64.NO_WRAP)
     bytes.forEachIndexed { i, b -> bytes[i] = (b.toInt() xor KEY).toByte() }
     return String(bytes)
  }
}
// 使用：加密接口地址
val baseUrl = EncryptUtils.decrypt("加密后的地址")
```

反调试检测：禁止调试器附加。

```kotlin
fun isDebugging(context: Context): Boolean {
    // 检测调试器连接
    if (Debug.isDebuggerConnected()) return true
    // 检测应用是否为调试编译
    val isDebuggable = (context.applicationInfo.flags and ApplicationInfo.FLAG_DEBUGGABLE) != 0
    return isDebuggable
}
// 初始化时检测
if (isDebugging(context)) throw RuntimeException("禁止调试")
```

### 10.6、混淆映射文件mapping.txt有什么作用，如何管理？

mapping.txt是混淆工具生成的「混淆名→原名」映射文件，是混淆后问题排查的核心依据，需重点管理。

一、核心作用

崩溃日志还原：混淆后的崩溃日志显示的是a.b.c()这类混淆名，通过mapping.txt可还原为原类名（如com.xxx.sdk.core.CoreManager.init()）。

问题定位：混淆后出现类/方法找不到时，可通过mapping.txt确认是否是混淆规则遗漏。

版本追溯：每个版本的mapping.txt对应唯一的混淆结果，便于版本升级后的问题排查。

二、生成位置

```sql
sdk-module/build/outputs/mapping/release/mapping.txt
```

备注：debug构建默认不生成，需启用minifyEnabled=true

三、管理策略（核心）

版本绑定：每个SDK版本的mapping.txt必须与版本号一一对应，命名格式：mapping-xxx-sdk-1.0.0-release.txt。

安全存储：

1、存储在私有仓库/云存储（如阿里云OSS、GitLab），设置严格访问权限。

2、禁止随SDK包交付给宿主（防止逆向者还原代码）。

长期保留：至少保留所有线上版本的mapping.txt，直至版本完全下线。

崩溃日志还原：

手动还原：使用Android SDK的retrace.sh工具（位于build-tools/版本号/）：

```apache
retrace.sh -verbose mapping-xxx-sdk-1.0.0-release.txt crash-log.txt
```

自动还原：集成Crashlytics，上传mapping.txt后自动还原崩溃日志。

### 10.7、混淆与加固总结

1、混淆配置核心是「启用Gradle开关+编写精准的keep规则」，对外API和反射类必须完整保留，避免功能异常。

2、混淆后异常需通过mapping.txt定位根源，针对性补充keep规则，必要时临时禁用混淆调试。

3、代码保护需结合「商业加固（核心）+ 自研轻量级保护（补充）」，单纯混淆无法防止核心逻辑被逆向。

4、mapping.txt是混淆后问题排查的关键，需按版本安全存储、长期保留，禁止对外泄露。

## 十一、集成与接入篇

### 11.1、宿主App如何本地集成SDK（JAR/AAR）？

本地集成适用于SDK未发布到Maven仓库、需快速测试或定制化修改的场景，分JAR和AAR两种格式分别说明：

一、JAR包本地集成（纯逻辑SDK）

1、将SDK的JAR文件（如xxx-sdk-1.0.0.jar）复制到宿主App的app/libs/目录。

2、打开宿主App的module/build.gradle（通常是app/build.gradle），添加依赖：

```java
dependencies {
     // 引用libs目录下的JAR包
     implementation files('libs/xxx-sdk-1.0.0.jar')
}
```

3、点击Android Studio右上角的「Sync Now」同步Gradle，同步完成即集成成功。

二、AAR包本地集成（带资源/组件的SDK，主流）

AAR集成有两种方式，推荐「导入为Module」（便于查看资源/源码）：

方式一：直接引用AAR文件（快速）

1、将AAR文件复制到app/libs/目录。

2、配置build.gradle：

```php
android {
     // 基础配置（minSdk、compileSdk等）
}
// 第一步：添加libs目录为本地仓库
repositories {
    flatDir {
        dirs 'libs' // 指向存放AAR的目录
    }
}
dependencies {
    // 第二步：引用AAR（name为AAR文件名，不含后缀）
    implementation(name: 'xxx-sdk-1.0.0', ext: 'aar')
}
```

3、同步Gradle完成集成。

方式二：导入为Module（推荐，便于调试）

1\. 打开Android Studio，点击菜单栏「File → New → Import Module」。

2\. 在弹出的窗口中，选择AAR文件所在的目录，设置Module名称（如:xxx-sdk），点击「Finish」。

3\. 配置依赖：

```java
dependencies {
     // 引用导入的SDK Module
     implementation project(':xxx-sdk')
}
```

4、同步Gradle完成集成。

注意事项：

1、本地集成无依赖传递：若SDK依赖第三方库（如OkHttp），宿主需手动添加这些依赖。

2、AAR中的so库会自动集成，无需额外配置。

3、若AAR包含资源（如布局、图片），会自动合并到宿主的资源中。

### 11.2、宿主App如何通过Maven远程依赖集成SDK？

远程集成是生产环境的主流方式，无需手动拷贝文件，支持自动依赖传递，步骤如下。

一、前提：SDK已发布到Maven仓库

SDK需先发布到公有仓库（如MavenCentral、JitPack）或私有仓库（如Nexus、阿里云Maven），发布后会生成唯一的依赖坐标：groupId:artifactId:version（例：com.xxx:xxx-sdk:1.0.0）。

二、宿主侧集成步骤

步骤一：配置Maven仓库地址

Gradle 7.0+（主流）需在settings.gradle中配置仓库（全局生效）：

```cs
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        // 公有仓库（如JitPack）
        maven { url 'https://jitpack.io' }
        // 私有仓库（需认证）
        maven {
            url 'https://maven.xxx.com/repository/sdk/'
            credentials { // 私有仓库账号密码（可选）
                username 'your-username'
                password 'your-password'
            }
        }
    }
}
```

Gradle 7.0以下：在module/build.gradle的repositories中配置。

步骤二：添加远程依赖

在module/build.gradle中添加SDK依赖：

```javascript
dependencies {
    // 基础远程依赖（固定版本）
    implementation 'com.xxx:xxx-sdk:1.0.0'
    // 可选：版本范围（兼容1.0.0~2.0.0，不包含2.0.0）
    implementation 'com.xxx:xxx-sdk:[1.0.0,2.0.0)'
    // 可选：快照版本（开发中版本，自动更新）
    implementation 'com.xxx:xxx-sdk:1.0.0-SNAPSHOT'
}
```

步骤三：同步Gradle

点击「Sync Now」，Gradle会自动下载SDK及依赖的第三方库，完成集成。

优势：

1、自动处理依赖传递，无需手动添加SDK的第三方依赖。

2、版本更新便捷，仅需修改version即可。

3、无需管理本地文件，减少集成出错概率。

### 11.3、SDK标准接入流程应该包含哪些步骤？

标准接入流程需覆盖“准备→集成→配置→初始化→测试→上线”全链路，确保宿主开发者能标准化完成接入，减少踩坑。

步骤一：接入前准备（基础校验）

环境适配检查：确认宿主App的minSdkVersion ≥ SDK的minSdkVersion，编译SDK版本（compileSdk）兼容。

权限/合规确认：阅读SDK的接入文档，确认所需权限（如INTERNET）、隐私采集规则符合应用商店要求。

配置项获取：若SDK需AppKey/AppSecret，从开发者平台申请并记录（如支付SDK的商户号、统计SDK的AppID）。

依赖冲突预判：查看SDK的依赖清单，提前确认与宿主现有依赖是否冲突。

步骤二：集成SDK（本地/远程二选一）

按上述“本地集成”或“远程集成”步骤完成SDK的Gradle配置，确保同步无报错。

步骤三：宿主工程配置（关键）

权限声明：在宿主AndroidManifest.xml中添加SDK所需权限（例：SDK需定位则添加ACCESS\_FINE\_LOCATION）。

混淆配置：将SDK提供的混淆规则（proguard-rules.pro）复制到宿主的混淆文件中，避免SDK类被混淆。

清单配置：若SDK需全局配置（如AppKey），通过meta-data声明：

```xml
<application>
    <meta-data
        android:name="com.xxx.sdk.APP_KEY"
        android:value="your-app-key" />
</application>
```

so架构配置：若SDK包含so库，配置宿主支持的架构：

```javascript
android {
   defaultConfig {
      ndk {
          abiFilters 'armeabi-v7a', 'arm64-v8a' // 主流架构
      }
  }
}
```

步骤四：SDK初始化（核心）

初始化时机：推荐在宿主的Application.onCreate()中初始化（避免多次初始化）。

初始化代码（异步初始化，避免阻塞主线程）：

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        // SDK初始化（传入Context，配置项自动从Manifest读取）
        SdkManager.initAsync(this) { isSuccess ->
            if (isSuccess) {
                Log.d("SDK", "初始化成功")
            } else {
                Log.e("SDK", "初始化失败，检查AppKey/网络")
            }
        }
    }
}
```

注意：禁止在初始化时执行耗时操作（如网络请求），提供初始化回调告知结果。

步骤五：功能调用与全量测试

核心API调用：按文档调用SDK的核心功能（如支付、统计、定位）。

场景测试：覆盖“成功/失败/异常”场景（如无网络、权限拒绝）。

兼容性测试：在不同Android版本（如Android 10/13）、不同机型（如华为/小米）测试。

性能测试：通过Android Studio Profiler检查内存、CPU占用，确认无泄漏/卡顿。

步骤六：上线前检查（合规+稳定）

混淆验证：发布包启用混淆，确认SDK混淆规则生效。

日志关闭：关闭SDK的调试日志（避免泄露敏感信息）。

合规检查：确认隐私采集、权限使用符合应用商店规则。

灰度测试：先灰度发布，监控崩溃率、功能异常率，无问题后全量上线。

### 11.4、集成SDK后编译报错常见原因有哪些？

按报错类型分类，给出核心原因和解决方案，便于快速定位。

一、依赖冲突（最常见）

典型示例：

```bash
Program type already present: okhttp3.OkHttpClient
```

核心原因：SDK和宿主依赖同一库的不同版本，或重复依赖。

解决方案：

查看依赖树：

```ruby
./gradlew :app:dependencies --configuration releaseRuntimeClasspath
```

排除冲突依赖：

```nginx
implementation ('com.xxx:sdk:1.0.0') { exclude group: 'com.squareup.okhttp3' }
```

强制统一版本：

```apache
configurations.all { resolutionStrategy { force 'com.squareup.okhttp3:okhttp:4.12.0' } }
```

二、类/方法找不到

典型示例：

```makefile
NoSuchClassError: com.xxx.sdk.SdkManager
```

核心原因：

1、宿主未添加SDK的混淆规则，导致API被混淆。

2、本地集成时未添加SDK的第三方依赖。

3、minSdk不兼容。

解决方案：

1、复制SDK的混淆规则到宿主的proguard-rules.pro

2、手动添加缺失的依赖（如Gson、OkHttp）

3、提升宿主minSdk至SDK要求的版本

三、资源冲突

典型示例：

```bash
Duplicate resources: drawable/ic_logo
```

核心原因：SDK和宿主的资源名重复（图片、布局、字符串）

解决方案：

SDK侧：资源命名加前缀（如sdk\_ic\_logo）

宿主侧：配置资源前缀：

```nginx
android { resourcePrefix "app_" }
```

排除冲突资源：

```nginx
packagingOptions { exclude 'res/drawable/ic_logo.png' }
```

四、so库报错

典型示例：

```apache
UnsatisfiedLinkError: couldn't find "libxxx-sdk.so"
```

核心原因：

1、宿主未配置SDK支持的so架构

2、SDK未包含宿主所需架构的so库

解决方案：

1、配置宿主so架构：

```nginx
ndk { abiFilters 'armeabi-v7a', 'arm64-v8a' }
```

2、要求SDK提供全架构so库

五、清单合并报错

典型示例：

```apache
Manifest merger failed: minSdkVersion 19 < 21
```

核心原因：

1、SDK的minSdk高于宿主

2、权限/组件清单冲突

解决方案：

提升宿主minSdk或添加：

```xml
<uses-sdk tools:overrideLibrary="com.xxx.sdk" />
```

合并清单冲突：

```xml
<uses-permission tools:node="replace" />
```

六、总结

1、依赖冲突是SDK集成最常见问题，核心解决思路是“查依赖树→排冲突→强统一版本”。

2、类/方法找不到需优先排查混淆规则和依赖完整性，其次验证minSdk兼容性。

3、资源冲突可通过“SDK加前缀+宿主配前缀+排除冲突资源”解决。

4、so库报错的关键是统一架构配置，确保SDK和宿主的abiFilters匹配。

5、清单合并报错需适配minSdk版本，或用tools节点覆盖/合并冲突的清单配置。

### 11.5、如何简化SDK接入成本，做到一键接入？

核心思路是“自动化配置、封装接入逻辑、减少开发者手动操作”，推荐以下四种方案。

方案一：开发自定义Gradle插件（核心方案）

开发Gradle插件自动完成“添加依赖、配置混淆、声明权限、合并清单”，宿主仅需一行代码接入。

开发插件核心逻辑（Groovy/Kotlin）：

```cs
class XxxSdkPlugin implements Plugin<Project> {
    void apply(Project project) {
        // 1. 自动添加Maven仓库
        project.repositories { maven { url 'https://maven.xxx.com/sdk/' } }
        // 2. 自动添加SDK依赖
        project.dependencies { implementation 'com.xxx:xxx-sdk:1.0.0' }
        // 3. 自动添加混淆规则
        def proguardFile = project.file('proguard-rules.pro')
        proguardFile.append("-keep class com.xxx.sdk.** { *; }\n-dontwarn com.xxx.sdk.**")
        // 4. 自动配置so架构
        project.android.defaultConfig.ndk.abiFilters 'armeabi-v7a', 'arm64-v8a'
    }
}
```

宿主接入：仅需在build.gradle中添加插件。

```javascript
// 顶级build.gradle
plugins {
    id 'com.xxx.sdk.plugin' version '1.0.0'
}
// 模块build.gradle（仅配置AppKey）
xxxSdk {
    appKey = 'your-app-key'
}
```

方案二：提供一键接入脚本

开发Shell/Python脚本，自动完成“复制文件、修改配置、添加依赖”：

```bash
#!/bin/bash
# 一键接入SDK脚本
# 1. 复制AAR到libs目录
cp xxx-sdk-1.0.0.aar app/libs/
# 2. 自动修改build.gradle添加依赖
echo "implementation(name: 'xxx-sdk-1.0.0', ext: 'aar')" >> app/build.gradle
# 3. 自动添加混淆规则
echo "-keep class com.xxx.sdk.** { *; }" >> app/proguard-rules.pro
# 4. 自动添加权限到Manifest
sed -i '/<application/i <uses-permission android:name="android.permission.INTERNET" />' app/src/main/AndroidManifest.xml
echo "SDK一键接入完成！"
```

宿主开发者仅需执行./install\_sdk.sh即可完成所有配置。

方案三：提供标准化接入模板

制作宿主工程模板，包含：

1、已配置好依赖、混淆、权限的build.gradle。

2、已添加初始化代码的Application类。

3、核心API调用示例代码。

4、测试用例和调试工具。

宿主开发者仅需替换AppKey，即可直接编译运行，无需手动配置。

方案四：简化初始化逻辑

减少初始化参数：仅需传入Context，AppKey/配置项通过Manifest的meta-data读取，无需手动传入。

自动检测配置：初始化时自动检测权限、网络、AppKey是否正确，给出友好提示。

异步初始化：避免阻塞宿主主线程，初始化结果通过回调返回，不影响宿主启动。

11.6、集成与接入总结

1、SDK集成分本地（JAR/AAR）和远程（Maven）两种方式，远程集成是生产环境主流，支持自动依赖传递。

2、标准接入流程需覆盖“准备→集成→配置→初始化→测试→上线”，核心是做好环境校验和配置。

3、集成报错以依赖冲突最常见，可通过查看依赖树、排除/强制版本解决。

4、一键接入的核心是“自动化”，推荐开发Gradle插件或一键脚本，大幅降低宿主开发者的接入成本。

## 十二、调试、日志与监控篇

### 12.1、SDK如何设计内部日志体系，支持开关控制？

SDK的日志体系需兼顾「开发阶段调试」和「发布阶段安全」，核心是分级可控、格式统一、输出可配置，避免日志泄露敏感信息或影响性能。

一、核心设计原则

分级：按严重程度分为 VERBOSE/DEBUG/INFO/WARN/ERROR，开发阶段输出全量日志，发布阶段仅保留ERROR。

开关：支持全局日志开关、级别开关、模块开关（如支付模块/统计模块单独控制）。

格式：统一日志格式，包含「时间、模块、级别、内容、线程名」，便于定位。

安全：发布版自动关闭DEBUG/VERBOSE日志，禁止输出敏感信息（如AppKey、用户数据）。

二、代码实现（通用日志管理类）

```kotlin
object SdkLog {
    // 全局日志开关（发布版设为false）
    private var globalEnable = BuildConfig.DEBUG
    // 日志级别（DEBUG/INFO/WARN/ERROR）
    private var logLevel = if (BuildConfig.DEBUG) Log.VERBOSE else Log.ERROR
    // 模块开关（支持单独控制某模块日志）
    private val moduleEnable = mutableMapOf<String, Boolean>().apply {
        put("CORE", true)
        put("PAY", true)
        put("ANALYTICS", true)
    }
    // 日志格式：[时间] [模块] [级别] [线程] - 内容
    private fun getLogTag(module: String): String = "XxxSdk-$module"
    private fun getLogPrefix(): String = "[${System.currentTimeMillis()}] [${Thread.currentThread().name}] - "
    // 对外暴露的日志开关配置
    fun setGlobalEnable(enable: Boolean) {
        globalEnable = enable
    }
    fun setLogLevel(level: Int) {
        logLevel = level
    }
    fun setModuleEnable(module: String, enable: Boolean) {
        moduleEnable[module] = enable
    }
    // 分级日志方法
    fun v(module: String, msg: String) {
        if (globalEnable && moduleEnable[module] == true && logLevel <= Log.VERBOSE) {
            Log.v(getLogTag(module), getLogPrefix() + msg)
        }
    }
    fun d(module: String, msg: String) {
        if (globalEnable && moduleEnable[module] == true && logLevel <= Log.DEBUG) {
            Log.d(getLogTag(module), getLogPrefix() + msg)
        }
    }
    fun i(module: String, msg: String) {
        if (globalEnable && moduleEnable[module] == true && logLevel <= Log.INFO) {
            Log.i(getLogTag(module), getLogPrefix() + msg)
        }
    }
    fun w(module: String, msg: String, tr: Throwable? = null) {
        if (globalEnable && moduleEnable[module] == true && logLevel <= Log.WARN) {
            Log.w(getLogTag(module), getLogPrefix() + msg, tr)
        }
    }
    fun e(module: String, msg: String, tr: Throwable? = null) {
        if (globalEnable && moduleEnable[module] == true && logLevel <= Log.ERROR) {
            Log.e(getLogTag(module), getLogPrefix() + msg, tr)
        }
    }
}
```

三、使用示例

```php
// 开发阶段调试
SdkLog.d("CORE", "SDK初始化开始，Context: ${context.packageName}")
// 捕获异常时输出ERROR日志
try {
    // 核心逻辑
} catch (e: Exception) {
    SdkLog.e("PAY", "支付接口调用失败", e)
}
// 宿主可动态调整日志开关（排查问题时）
SdkLog.setGlobalEnable(true)
SdkLog.setLogLevel(Log.DEBUG)
SdkLog.setModuleEnable("PAY", true)
```

### 12.2、开发阶段如何调试SDK内部代码？

SDK开发阶段的调试核心是「打通SDK与宿主的调试链路」，支持断点、日志、性能分析，分两种场景。

一、SDK作为独立Module调试（推荐）

将SDK Module直接导入宿主工程，实现「实时修改、断点调试」：

工程结构配置：

```sql
宿主工程/
├── app/ (宿主App)
└── xxx-sdk/ (SDK Module，以源码形式引入)
```

调试步骤：

1、在SDK代码中添加断点（如SdkManager.init()方法）。

2、选择宿主App的运行配置，点击「Debug」按钮启动。

3、触发SDK逻辑（如初始化），断点会命中，可查看变量、执行流程。

4、使用Android Studio的「Profiler」监控SDK的内存、CPU、网络占用。

二、SDK打包后调试（已发布AAR/JAR）

若SDK已打包为AAR/JAR，需保留调试信息以便调试：

混淆时保留行号：在proguard-rules.pro中添加：

```javascript
-keepattributes SourceFile,LineNumberTable // 保留行号
-dontoptimize // 临时禁用优化（便于断点）
```

远程调试：

1、将SDK的mapping.txt和源码关联到Android Studio（File → Project Structure → Libraries → 关联源码）。

2、启动宿主App的调试模式，通过日志定位到问题代码行，添加条件断点调试。

临时日志增强：在SDK中添加「调试模式」，开启后输出详细的参数、返回值日志。

三、调试技巧

利用「临时日志」：在关键节点输出入参、出参、中间变量（如网络请求的URL/响应）。

模拟异常场景：手动抛出异常（如throw RuntimeException("测试崩溃")），验证异常捕获逻辑。

内存调试：使用「Memory Profiler」检测SDK的内存泄漏（如静态变量持有Context）。

### 12.3、宿主集成SDK后，如何快速定位问题？

宿主集成后问题定位需「提供标准化的排查流程+工具」，核心是「日志先行、分层排查」：

一、标准化排查流程

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/05-100001913.png)

二、核心定位手段

2.1、日志排查（首要）

宿主调用SdkLog.setGlobalEnable(true)开启全量日志。

在Logcat中筛选SDK的Tag（如XxxSdk-CORE），查看关键节点日志（初始化、API调用、异常）。

2.2、崩溃日志还原

若SDK混淆导致崩溃日志显示混淆名，提供mapping.txt给宿主，使用retrace.sh还原：

```
retrace.sh -verbose mapping.txt crash-log.txt
```

2.3、依赖冲突排查

执行：

```ruby
./gradlew :app:dependencies --configuration releaseRuntimeClasspath
```

查看依赖树，定位冲突库。

使用：

```ruby
./gradlew :app:checkDebugDuplicateClasses
```

检测重复类。

2.4、网络抓包

若SDK涉及网络请求，指导宿主用Charles/Fiddler抓包，查看请求参数、响应码、返回内容。

2.5、配置校验

提供「配置校验工具」，检查Manifest的meta-data（如AppKey）、权限声明、so架构配置是否正确。

三、常见问题快速定位表

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/06-100001912.png)

### 12.4、SDK如何捕获自身崩溃并上报？

SDK需独立捕获自身的崩溃（避免影响宿主），并上报关键信息到后台，核心是「自定义异常处理器+兼容宿主原有处理器」。

一、核心实现（崩溃捕获类）

```kotlin
class SdkCrashHandler : Thread.UncaughtExceptionHandler {
    // 保存宿主原有异常处理器
    private var hostHandler: Thread.UncaughtExceptionHandler? = null
    // 设备信息收集（仅收集必要信息，合规）
    private fun getDeviceInfo(context: Context): String {
        return "设备型号：${Build.MODEL}，系统版本：${Build.VERSION.RELEASE}，SDK版本：${BuildConfig.VERSION_NAME}"
    }

        // 初始化崩溃处理器
    fun init(context: Context) {
        // 保存宿主原有处理器
        hostHandler = Thread.getDefaultUncaughtExceptionHandler()
        // 设置SDK的异常处理器
        Thread.setDefaultUncaughtExceptionHandler(this)
    }

        override fun uncaughtException(t: Thread, e: Throwable) {
        try {
            // 1. 收集崩溃信息（SDK版本、设备信息、异常栈）
            val crashInfo = StringBuilder()
            crashInfo.append("=== SDK崩溃信息 ===\n")
            crashInfo.append(getDeviceInfo(SdkManager.getContext()))
            crashInfo.append("\n异常线程：${t.name}\n")
            crashInfo.append("异常栈：\n")
            val writer = StringWriter()
            e.printStackTrace(PrintWriter(writer))
            crashInfo.append(writer.toString())
            // 2. 保存崩溃日志到本地（可选）
            saveCrashLogToFile(crashInfo.toString())
            // 3. 上报崩溃信息到后台（异步）
            uploadCrashLog(crashInfo.toString())
            // 4. 交给宿主的异常处理器（避免阻断宿主崩溃流程）
            hostHandler?.uncaughtException(t, e)
        } catch (ex: Exception) {
            // 防止上报逻辑本身崩溃
            SdkLog.e("CORE", "崩溃上报失败", ex)
        }
    }

        // 保存崩溃日志到本地
    private fun saveCrashLogToFile(log: String) {
        val file = File(SdkManager.getContext().cacheDir, "sdk_crash_${System.currentTimeMillis()}.txt")
        file.writeText(log)
    }

        // 异步上报崩溃日志
    private fun uploadCrashLog(log: String) {
        SdkThreadManager.submitIoTask {
            // 调用SDK的上报接口（HTTPS）
            // ...
        }
    }
}
```

二、使用方式

在SDK初始化时启动崩溃捕获：

```kotlin
object SdkManager {
    fun init(context: Context) {
        // 初始化崩溃捕获
        SdkCrashHandler().init(context)
        // 其他初始化逻辑
    }
}
```

三、注意事项

1、仅捕获SDK相关的崩溃（避免接管宿主所有崩溃）。

2、上报的数据需脱敏（如不采集IMEI、MAC地址），符合隐私合规。

3、异步上报（避免主线程阻塞），且上报失败不影响宿主功能。

### 12.5、SDK如何做异常监控与质量统计？

异常监控需覆盖「崩溃、ANR、自定义异常」，质量统计需关注「核心指标」，核心是「轻量级、低侵入、合规」。

一、核心监控指标

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/07-100001914.png)

二、实现方案

方案一：自研轻量级统计（推荐，低侵入）

```kotlin
object SdkQualityMonitor {
    // 统计数据存储（内存+本地文件）
    private val stats = mutableMapOf<String, Long>().apply {
        put("INIT_COUNT", 0)
        put("INIT_SUCCESS", 0)
        put("PAY_API_COUNT", 0)
        put("PAY_API_SUCCESS", 0)
    }

    // 埋点方法（初始化开始）
    fun trackInitStart() {
        stats["INIT_COUNT"] = stats["INIT_COUNT"]!! + 1
        SdkLog.d("ANALYTICS", "初始化开始，计数：${stats["INIT_COUNT"]}")
    }

    // 埋点方法（初始化成功）
    fun trackInitSuccess() {
        stats["INIT_SUCCESS"] = stats["INIT_SUCCESS"]!! + 1
    }

    // 埋点方法（API调用耗时）
    fun trackApiCall(apiName: String, success: Boolean, costTime: Long) {
        val countKey = "${apiName}_COUNT"
        val successKey = "${apiName}_SUCCESS"
        val costKey = "${apiName}_COST_TIME"

        stats[countKey] = (stats[countKey] ?: 0) + 1
        if (success) stats[successKey] = (stats[successKey] ?: 0) + 1
        stats[costKey] = (stats[costKey] ?: 0) + costTime
        // 定时上报统计数据（如每小时/应用退出时）
        uploadStats()
    }

    // 上报统计数据
    private fun uploadStats() {
        SdkThreadManager.submitIoTask {
            // 组装统计数据为JSON，上报到后台
            val statsJson = Gson().toJson(stats)
            // ...
        }
    }
}
```

方案二：集成第三方监控（如Bugly/ Firebase Crashlytics）

优点：无需自研，支持崩溃分析、ANR监控、用户分群。

缺点：增加SDK体积，需注意隐私合规。

集成方式：在SDK中初始化第三方监控，仅上报SDK相关的异常。

三、数据合规

1、仅采集必要数据（如SDK版本、设备型号），禁止采集敏感信息。

2、提供**「统计开关」**，宿主可关闭非必要统计。

3、明确告知用户数据采集目的，符合应用商店隐私规则。

### 12.6、如何提供调试工具/测试Demo辅助接入？

**调试工具**和**测试Demo**是降低宿主接入成本的核心，需覆盖「配置校验、功能测试、问题排查」全场景。

一、测试Demo设计（核心）

提供完整的Demo工程，具体包含如下。

**基础配置：**已配置好SDK依赖、权限、混淆规则的工程模板。

**核心功能示例：**

1、SDK初始化（含成功/失败场景）。

2、所有API调用示例（如支付、统计、定位）。

3、异常场景模拟（如无网络、权限拒绝、参数错误）。

**日志展示页面：**实时展示SDK的Logcat日志，支持筛选级别/模块。

**配置查看页面：**展示SDK的AppKey、版本、设备信息、权限状态。

**测试用例：**一键执行所有功能的自动化测试，输出测试报告。

二、调试工具设计（可选，独立APK/Module）

提供轻量级调试工具，具体支持如下。

**日志开关：**一键开启/关闭SDK日志，调整日志级别。

**参数修改：**动态修改AppKey、服务器环境（开发/测试/生产）。

**崩溃模拟：**手动触发SDK内部崩溃，验证崩溃捕获逻辑。

**性能监控：**实时展示SDK的内存、CPU、网络占用。

**数据上报模拟：**模拟崩溃/统计数据上报，验证上报逻辑。

三、交付形式

测试Demo：提供源码（GitHub/GitLab）+ 可运行的APK。

调试工具：提供独立APK（供宿主开发者调试）+ 集成指南。

文档：配套详细的使用说明，包含**「如何复现问题、如何导出日志、如何模拟异常」**。

### 12.7、调试、日志与监控总结

1、SDK日志体系需**「分级可控、格式统一」**，开发阶段输出全量日志，发布阶段仅保留ERROR，禁止输出敏感信息。

2、开发阶段调试优先将SDK作为独立Module导入宿主，支持断点调试，打包后调试需保留行号和源码关联。

3、宿主集成后问题定位需**「日志先行、分层排查」**，提供标准化流程和工具，快速定位配置/依赖/代码问题。

4、SDK崩溃捕获需独立实现，兼容宿主原有处理器，异步上报崩溃信息，确保不影响宿主功能。

5、异常监控与质量统计需**「轻量级、低侵入、合规」**，核心关注崩溃率、初始化成功率、API调用成功率。

6、调试工具/测试Demo需覆盖**「配置校验、功能测试、问题排查」**，降低宿主开发者的接入和调试成本。

## 十三、异常与问题排查篇

### 13.1、SDK导致ClassNotFoundException如何排查？

ClassNotFoundException核心原因是**「目标类未被正确打包到APK中」**或**「类加载逻辑异常」**，排查需按“从易到难”的顺序。

**一、核心原因**

1、类未被包含在SDK的AAR/JAR中（打包遗漏）。

2、类名被混淆（宿主未添加SDK的混淆规则）。

3、SDK依赖的第三方库被宿主排除（依赖传递中断）。

4、自定义类加载器路径错误（SDK使用非默认类加载器）。

5、SDK的minSdkVersion高于宿主设备版本，导致高版本API类找不到。

**二、排查步骤**

**验证类是否存在：**解压SDK的AAR/JAR包，检查classes.jar中是否有缺失的类（如com/xxx/sdk/core/SdkCore.class），若不存在，说明SDK打包时遗漏，需重新打包。

**检查混淆规则：**

1、查看宿主的proguard-rules.pro，确认是否添加了SDK的混淆保留规则。

2、查看SDK的mapping.txt，搜索缺失类名，确认是否被混淆（如com.xxx.sdk.SdkManager被混淆为a.b.c）。

**分析依赖树：**执行Gradle命令查看依赖树，确认SDK依赖的库是否被排除：

```ruby
./gradlew :app:dependencies --configuration releaseRuntimeClasspath
```

若输出中缺失SDK的依赖库（如Gson），说明依赖传递中断。

**检查类加载器：**若SDK使用自定义类加载器（如DexClassLoader），确认加载路径、Dex文件是否正确，避免加载范围错误。

**验证API级别：**确认缺失类是否依赖高版本Android API（如Android 13的NotificationManagerCompat），且宿主设备版本低于该API级别。

**三、解决方案**

补全混淆规则：-keep class com.xxx.sdk.core.SdkCore { \*; }。

补全缺失依赖：在宿主build.gradle中手动添加SDK依赖的库（如implementation 'com.google.code.gson:gson:2.10.1'）。

修正类加载器逻辑：确保自定义类加载器能正确加载SDK的类。

适配API级别：降低SDK的minSdkVersion，或宿主提升minSdkVersion。

### 13.2、SDK导致NoSuchMethodError如何解决？

NoSuchMethodError核心原因是**「方法签名不匹配」**或**「方法被混淆/移除」**，比类找不到更隐蔽，需重点核对方法细节。

**一、核心原因**

1、方法签名不一致（参数类型、返回值、是否静态）。

2、方法名被混淆（宿主漏加方法的混淆规则）。

3、依赖版本冲突（如SDK用OkHttp 4.x的方法，宿主用3.x）。

4、方法仅存在于SDK的高版本，宿主集成了低版本SDK。

**二、排查步骤**

**1、核对方法签名**

对比宿主调用的方法与SDK提供的方法：

错误调用：sdkManager.init(String appKey)（参数为String）。

正确方法：sdkManager.init(Context context, String appKey)（多Context参数）。

重点检查：参数类型（如int vs long）、返回值（如void vs boolean）、是否静态。

**2、检查混淆规则**

确认混淆规则是否保留了方法签名：

```perl
# 错误：仅保留类，未保留方法
-keep class com.xxx.sdk.SdkManager { *; }
# 正确：精准保留方法
-keepclassmembers class com.xxx.sdk.SdkManager {
    public void init(android.content.Context, java.lang.String);
}
```

**3、分析依赖版本冲突**

若方法属于第三方库（如OkHttpClient.newBuilder().connectTimeout(10, TimeUnit.SECONDS)），确认SDK和宿主的库版本是否兼容。

**4、验证SDK版本**

确认宿主集成的SDK版本是否包含该方法（如SDK 1.0无initAsync方法，1.1才新增）。

**三、解决方案**

修正方法调用：严格按照SDK文档的方法签名调用。

补全方法混淆规则：精准保留方法（而非仅保留类）。

统一依赖版本：用resolutionStrategy强制指定库版本：

```python
configurations.all {
    resolutionStrategy { force 'com.squareup.okhttp3:okhttp:4.12.0' }
}
```

升级SDK版本：集成包含该方法的SDK版本。

### 13.3、so库加载失败、架构不兼容如何处理？

so库问题是Native层最常见的异常，核心是**「架构不匹配」**或**「so库缺失/损坏」**。

**一、核心原因**

1、宿主abiFilters配置的架构，SDK未提供对应so库。

2、so库缺失依赖的其他so库（如libxxx-sdk.so依赖libssl.so）。

3、so库文件损坏（打包时未正确编译）。

4、32/64位冲突（宿主是64位进程，SDK仅提供32位so）。

5、so库存放路径错误（非jniLibs目录）。

**二、排查步骤**

1、检查so库存放路径

解压SDK的AAR，确认jni目录下的架构目录（如armeabi-v7a/arm64-v8a）是否包含对应so库。

2、核对宿主abiFilters

查看宿主build.gradle的ndk配置：

```javascript
android {
    defaultConfig {
        ndk {
            abiFilters 'armeabi-v7a', 'x86' // 若SDK仅提供arm64-v8a，则冲突
        }
    }
}
```

3、检查so库依赖

使用nm/objdump工具（Android NDK自带）查看so库的依赖：

```nginx
objdump -x libxxx-sdk.so | grep NEEDED
```

若输出中包含缺失的so库（如libssl.so），说明依赖缺失。

4、验证32/64位

查看宿主APK的lib目录，若存在arm64-v8a目录但无对应so库，说明64位冲突。

**三、解决方案**

统一架构配置：宿主abiFilters仅保留SDK支持的架构（如armeabi-v7a, arm64-v8a）。

补充缺失so库：SDK侧编译并打包所有依赖的so库。

修复损坏so库：重新编译Native代码，确保so库完整。

适配32/64位：SDK提供全架构so库，或宿主强制以32位运行。

```javascript
android {
   defaultConfig {
       ndk {
           abiFilters 'armeabi-v7a' // 仅32位
       }
   }
}
```

**处理重复so：**用packagingOptions保留正确的so库。

```nginx
packagingOptions {
    pickFirst 'lib/armeabi-v7a/libxxx-sdk.so'
}
```

### 13.4、资源找不到、资源冲突如何定位？

资源问题分为**「找不到（ResourceNotFoundException）」**和**「冲突（Duplicate resources）」**，核心是「资源名/路径错误」或「命名重复」。

**一、资源找不到（ResourceNotFoundException）**

**核心原因：**

1、资源名拼写错误（如R.layout.sdk\_pay写成R.layout.sdk\_pays）。

2、资源未打包进SDK的AAR（如res/layout/sdk\_pay.xml遗漏）。

3、宿主开启shrinkResources，移除了SDK的无用资源（误判）。

4、资源限定符不匹配（如drawable-xxhdpi，设备是mdpi且无兜底资源）。

**排查步骤：**

1、解压SDK的AAR，检查res目录是否有缺失的资源。

2、查看宿主的shrinkResources日志（build/outputs/logs/shrinkResources-release.txt），确认资源是否被误删。

3、核对资源名：确保宿主调用的资源名与SDK中的完全一致（区分大小写）。

4、检查资源限定符：补充缺失的兜底资源（如drawable目录下的默认资源）。

**解决方案：**

1、修正资源名拼写。

2、SDK重新打包，确保资源包含在AAR中。

3、宿主配置res/raw/keep.xml保留SDK资源。

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@layout/sdk_*,@drawable/sdk_*,@string/sdk_*"/>
```

**二、资源冲突（Duplicate resources）**

**核心原因：**

SDK和宿主的资源名重复（如ic\_logo.png、strings.xml中的app\_name）。

**排查步骤：**

1、查看编译日志，找到冲突的资源名（如Error: Duplicate resources: ... res/drawable/ic\_logo.png）。

2、检查SDK和宿主的资源文件，确认重复的资源。

**解决方案：**

SDK侧：资源命名加前缀（如sdk\_ic\_logo、sdk\_app\_name），从根源避免冲突。

宿主侧：用tools:node合并资源（替换/移除冲突资源）。

```xml
<!-- 替换SDK的app_name为宿主的 -->
<string name="app_name" tools:node="replace">我的App</string>
```

配置packagingOptions排除冲突资源：

```javascript
packagingOptions {
    exclude 'res/drawable/ic_logo.png' // 排除SDK的冲突资源
}
```

宿主设置资源前缀：android { resourcePrefix "app\_" }，强制宿主资源以app\_开头。

### 13.5、SDK初始化失败的常见原因与排查思路？

SDK初始化失败是接入阶段的高频问题，核心是**「配置/环境/依赖不满足」**，需按流程逐一排查。

**一、常见原因**

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/08-100001915.png)

**二、标准化排查思路**

**1、开启调试日志（首要）**

调用SDK的日志开关（如SdkLog.setGlobalEnable(true)），查看初始化阶段的ERROR/WARN日志，日志通常会明确提示失败原因（如AppKey is empty）。

**2、检查核心配置**

核对AppKey/AppSecret是否正确（从开发者平台复制，避免空格/大小写错误）。

检查Manifest的meta-data配置：

```xml
<meta-data android:name="com.xxx.sdk.APP_KEY" android:value="xxx" />
```

确认name与SDK要求一致，value非空。

**3、验证权限**

用代码检查必要权限是否声明/授权：

```java
// 检查是否声明权限
val hasPermission = ContextCompat.checkSelfPermission(context, Manifest.permission.INTERNET) == PackageManager.PERMISSION_GRANTED
```

**4、排查网络问题**

1、测试设备网络是否可用。

2、用Charles/Fiddler抓包，查看初始化接口的请求/响应（如返回401说明AppKey错误）。

3、检查是否有代理/防火墙拦截SDK的网络请求。

**5、检查依赖完整性**

执行：

```ruby
./gradlew :app:dependencies
```

确认初始化依赖的库（如OkHttp）已集成。

**6、验证Context**

确认传入的Context非空，且是ApplicationContext（避免内存泄漏，且多进程兼容）。

**7、检查进程**

打印当前进程名，确认是否在主进程：

```java
val processName = ApplicationInfo.getProcessName(context)
val mainProcess = context.packageName
if (processName != mainProcess) {
    Log.e("SDK", "非主进程初始化，SDK不支持")
}
```

**8、简化初始化**

移除宿主其他逻辑，仅保留SDK初始化代码，排除其他代码干扰，若Demo中初始化成功，说明是宿主环境问题。

**三、解决方案**

1、修正配置项：核对AppKey，补全meta-data配置。

2、声明/授权权限：在Manifest中添加权限，引导用户授权。

3、修复网络问题：确保网络可用，接口可访问。

4、补全依赖：添加初始化必需的库。

5、传入正确Context：使用context.applicationContext。

6、适配版本：统一AndroidX/Support库，调整minSdk。

7、仅在主进程初始化：通过进程名判断，非主进程跳过初始化。

8、调整初始化时机：确保在Application.onCreate()中执行。

### 13.6、依赖冲突导致编译失败如何解决？

依赖冲突是编译阶段最常见的问题，核心是**「同一库的不同版本重复依赖」**，解决关键是**「找到冲突→统一版本」**。

**一、排查步骤**

**1、定位冲突库**

查看编译错误日志，找到冲突的类/库名（如Program type already present: okhttp3.OkHttpClient）。

**2、生成依赖树**

执行命令生成依赖树，找到冲突库的不同版本：

./gradlew :app:dependencies --configuration releaseRuntimeClasspath

示例输出（OkHttp冲突）：

```sql
+--- com.xxx:sdk:1.0.0
|    \--- com.squareup.okhttp3:okhttp:3.14.9
\--- com.xxx:other-sdk:2.0.0
     \--- com.squareup.okhttp3:okhttp:4.12.0
```

**3、确认冲突版本**

明确SDK依赖的版本和宿主/其他库依赖的版本。

**二、核心解决方案**

**1、排除冲突依赖**

在冲突的依赖中排除重复的库，保留一个版本。

```cs
implementation ('com.xxx:sdk:1.0.0') {
    // 排除SDK的OkHttp依赖，使用宿主的4.12.0版本
    exclude group: 'com.squareup.okhttp3', module: 'okhttp'
}
```

**2、强制统一版本（推荐）**

在宿主build.gradle中强制所有依赖使用指定版本。

```javascript
configurations.all {
    resolutionStrategy {
        // 强制OkHttp使用4.12.0版本
        force 'com.squareup.okhttp3:okhttp:4.12.0'
        force 'com.squareup.okhttp3:logging-interceptor:4.12.0' // 关联库也要统一
    }
}
```

**3、使用BOM统一版本**

对Google官方库（AndroidX/Jetpack），用BOM（物料清单）统一版本。

```java
dependencies {
    // 引入AndroidX BOM，统一所有AndroidX库版本
    implementation platform('androidx.compose:compose-bom:2024.02.02')
    // 依赖无需指定版本，由BOM管理
    implementation 'androidx.core:core-ktx'
}
```

**4、可视化解决（新手友好）**

打开Android Studio → File → Project Structure → Dependencies，在「Conflicts」标签下可直接看到冲突库，点击「Select Version」选择统一版本。

### 13.7、异常与问题排查总结

**类/方法找不到：**核心是「混淆/依赖/签名」问题，需补全混淆规则、统一依赖版本、核对方法签名。

**so库问题：**核心是「架构匹配」，需统一abiFilters、补充缺失so库、适配32/64位。

**资源问题：**核心是「命名/打包」，需加前缀避免冲突、配置keep.xml保留资源。

**初始化失败：**核心是「配置/环境」，需先开日志定位原因，再核对配置、权限、网络。

**依赖冲突：**核心是「版本统一」，优先用resolutionStrategy强制版本，或排除冲突依赖。

**所有异常排查的核心原则：**日志先行、分层定位、对比验证（Demo vs 宿主），先通过日志缩小范围，再逐一验证配置、依赖、环境，最后针对性解决。

## 十四、版本管理与发布篇

### 14.1、SDK版本号如何规范定义（语义化版本）？

SDK版本号需遵循**语义化版本**（Semantic Versioning，SemVer）规范，核心是通过版本号**直观体现变更类型和兼容性**，适配Android SDK的发布特性。

**一、核心格式**

```css
MAJOR.MINOR.PATCH[-预发布标签][+构建信息]
MAJOR（主版本号）：整数，从1开始，代表不兼容的API变更（如删除核心方法、修改方法签名、重构底层逻辑）。
MINOR（次版本号）：整数，代表向后兼容的功能性新增（如新增API、扩展参数、优化逻辑）。
PATCH（补丁号）：整数，代表向后兼容的问题修复（如bug修复、性能优化，无功能新增）。
预发布标签（可选）：如-alpha.1、-beta.2、-rc.1，代表非稳定版本。
构建信息（可选）：如+20240305、+git123456，用于标记构建批次/哈希。
```

**二、Android SDK补充规则**

版本代码（versionCode）：整数，用于应用商店/宿主判断版本升级，需严格递增，推荐映射规则：

```apache
versionCode = MAJOR * 10000 + MINOR * 100 + PATCH
```

示例：1.2.3 → 10203，1.3.0-beta.1 → 103001（预发布版在补丁位后加序号）

禁止随意跳过版本：如1.2.3后直接到1.5.0，需按次版本递增，便于追溯变更。

**三、升级示例**

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/09-100001916.png)

### 14.2、如何管理SDK的测试版、预览版、正式版？

不同阶段的版本需区分命名、管控访问范围，并通过Git分支/标签实现版本追溯，核心是**「分阶段发布、逐步验证」**。

**一、版本类型规范**

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/10-100001917.png)

**二、Git分支/标签管理（核心）**

通过分支隔离不同阶段的代码，标签标记具体版本，避免代码混乱。

仓库分支结构：

```bash
main/master → 仅存放正式版（GA）代码，禁止直接提交
├─ develop → 开发分支，用于Alpha/Beta版，包含未发布的新功能
│  └─ feature/pay-api → 功能分支（开发完成后合并到develop）
└─ release-1.2.0 → 发布分支，从develop创建，用于RC/正式版，仅修复bug，不新增功能
```

标签（Tag）：为每个版本打标签，如v1.2.0、v1.2.0-beta.1，便于追溯和回滚。

发布流程：

```sql
Alpha：develop分支 → 编译 → 发布到私有仓库（仅内部访问）。
Beta：develop分支测试通过 → 发布到私有仓库（开放给合作方）。
RC：从develop创建release分支 → 修复bug → 发布到私有/公共仓库（灰度）。
GA：release分支合并到main → 打Tag → 发布正式版到公共/私有仓库。
```

### 14.3、如何发布SDK到私有Maven仓库？

私有Maven仓库（如Nexus、阿里云Maven、GitLab Maven）是企业内部SDK分发的主流方式，以Nexus为例，分四步完成发布。

**步骤一：**准备私有仓库信息

获取仓库地址：

发布仓库（正式版）：

```bash
http://localhost:8081/repository/maven-releases/
```

快照仓库（Alpha/Beta）：

```bash
http://localhost:8081/repository/maven-snapshots/
```

获取发布账号密码（需有deploy权限）；

确认仓库支持maven-publish插件（主流仓库均支持）。

**步骤二：**配置SDK的build.gradle

```javascript
plugins {
    id 'com.android.library'
    id 'kotlin-android'
    id 'maven-publish' // 核心发布插件
}

android {
    namespace "com.xxx.sdk"
    compileSdk 34
    defaultConfig {
        minSdk 21
        targetSdk 34
        versionCode 10203 // 对应1.2.3
        versionName "1.2.3" // 语义化版本号
    }
}

// 配置发布信息（核心）
afterEvaluate {
    publishing {
        publications {
            release(MavenPublication) {
                // 关联Android Library的release组件
                from components.release
                // Maven坐标（必填：groupId:artifactId:version）
                groupId = 'com.xxx' // 企业/组织ID，如公司域名反写
                artifactId = 'xxx-sdk' // SDK名称
                version = android.defaultConfig.versionName // 版本号
                // 可选：完善POM信息（依赖、开发者、许可证）
                pom {
                    name = 'XXX Android SDK'
                    description = 'Android SDK for XXX Service'
                    url = 'https://git.xxx.com/xxx/xxx-sdk'
                    licenses {
                        license {
                            name = 'Apache License 2.0'
                            url = 'http://www.apache.org/licenses/LICENSE-2.0.txt'
                        }
                    }
                    developers {
                        developer {
                            id = 'android-dev'
                            name = 'Android Developer'
                            email = 'dev@xxx.com'
                        }
                    }
                }
            }
        }

        // 配置私有仓库地址和凭证
        repositories {
            maven {
                url = uri('http://localhost:8081/repository/maven-releases/')
                // 快照版替换为：url = uri('http://localhost:8081/repository/maven-snapshots/')
                credentials {
                    // 避免硬编码，从gradle.properties读取
                    username = project.findProperty("nexusUsername") ?: "admin"
                    password = project.findProperty("nexusPassword") ?: "admin123"
                }
            }
        }
    }
}
```

**步骤三：**安全配置账号密码

在项目根目录的gradle.properties中配置仓库凭证（避免硬编码）：

```ini
nexusUsername=your-nexus-username
nexusPassword=your-nexus-password
```

**步骤四：**执行发布命令

```bash
# 发布正式版到releases仓库
./gradlew publishReleasePublicationToMavenRepository
# 发布快照版（版本号需带-SNAPSHOT，如1.2.3-SNAPSHOT）
./gradlew publishReleasePublicationToMavenRepository
```

**验证发布：**登录Nexus后台，在Staging Repositories或maven-releases仓库中查看是否有com/xxx/xxx-sdk/1.2.3/目录，包含xxx-sdk-1.2.3.aar等文件。

### 14.4、如何发布SDK到公共Maven仓库？

公共Maven仓库主流为Maven Central（Sonatype）（最权威）、JitPack，以下是Maven Central的发布步骤。

**步骤一：**Sonatype账号与GroupID验证（前置）

1、注册Sonatype账号：

```javascript
https://issues.sonatype.org/
```

2、创建Issue，申请GroupID（如com.xxx，需验证域名/仓库所有权：如GitHub仓库需添加Sonatype验证文件）。

3、验证通过后，获取发布仓库地址：

```ruby
https://s01.oss.sonatype.org/service/local/staging/deploy/maven2/
```

**步骤二：**GPG签名配置（Maven Central强制要求）

1、安装GPG（Windows/Mac/Linux），生成密钥对

```nginx
gpg --gen-key # 按提示输入姓名、邮箱、密码
```

2、发布公钥到密钥服务器（供验证）

```perl
gpg --keyserver hkp://keyserver.ubuntu.com --send-keys 你的密钥ID
```

3、导出GPG私钥（用于Gradle签名）

```css
gpg --armor --export-secret-keys 你的密钥ID > gpg-key.txt
```

**步骤三：**配置SDK的build.gradle（添加签名）

```javascript
plugins {
    id 'com.android.library'
    id 'kotlin-android'
    id 'maven-publish'
    id 'signing' // GPG签名插件
}

android {
    // 基础配置（同私有仓库）
}

// GPG签名配置
signing {
    sign publishing.publications.release
    // 从环境变量/gradle.properties读取GPG密钥（避免硬编码）
    def signingKey = project.findProperty("signingKey") ?: System.getenv("SIGNING_KEY")
    def signingPassword = project.findProperty("signingPassword") ?: System.getenv("SIGNING_PASSWORD")
    useInMemoryPgpKeys(signingKey, signingPassword)
}

publishing {
    publications {
        release(MavenPublication) {
            from components.release
            groupId = 'com.xxx'
            artifactId = 'xxx-sdk'
            version = '1.2.3'
            // 完善POM信息（Maven Central强制要求）
            pom {
                name = 'XXX Android SDK'
                description = 'Android SDK for XXX Service'
                url = 'https://github.com/xxx/xxx-sdk'
                licenses {
                    license {
                        name = 'Apache-2.0'
                        url = 'https://www.apache.org/licenses/LICENSE-2.0.txt'
                        distribution = 'repo'
                    }
                }
                developers {
                    developer {
                        id = 'android-dev'
                        name = 'Android Developer'
                        email = 'dev@xxx.com'
                    }
                }
                scm {
                    connection = 'scm:git:git@github.com:xxx/xxx-sdk.git'
                    developerConnection = 'scm:git:git@github.com:xxx/xxx-sdk.git'
                    url = 'https://github.com/xxx/xxx-sdk'
                }
            }
        }
    }

        // 配置Maven Central仓库
    repositories {
        maven {
            url = uri('https://s01.oss.sonatype.org/service/local/staging/deploy/maven2/')
            credentials {
                username = project.findProperty("sonatypeUsername") ?: System.getenv("SONATYPE_USERNAME")
                password = project.findProperty("sonatypePassword") ?: System.getenv("SONATYPE_PASSWORD")
            }
        }
    }
}
```

**步骤四：**发布并同步到Maven Central

1、执行发布命令：

```bash
./gradlew publishReleasePublicationToMavenRepository。
```

2、登录Sonatype Nexus后台（https://s01.oss.sonatype.org/）。

3、在Staging Repositories中找到发布的制品，先「Close」（验证），再「Release」（发布）。

4、等待同步（1-2小时），即可在Maven Central（https://search.maven.org/）查询到SDK。

### 14.5、SDK升级迭代时如何保证兼容旧版本？

兼容性是SDK升级的核心，需从**「API设计、降级策略、测试、文档」**多维度保障，核心原则：**向后兼容优先，不兼容变更仅在主版本升级时发生**。

**一、API兼容性设计**

禁止删除/修改旧API：除非主版本升级（如2.0.0），否则旧API需保留且行为不变。

废弃API需留过渡期：用@Deprecated标记，提供替代API，并保留至少一个版本周期。

```kotlin
@Deprecated(
    message = "该方法已废弃，请使用initAsync(Context)替代",
    replaceWith = ReplaceWith("SdkManager.initAsync(context)"),
    level = DeprecationLevel.WARNING
)
fun init(context: Context) {
    // 内部调用新方法，保证旧逻辑可用，避免宿主修改代码
    initAsync(context) { /* 空回调 */ }
}
```

重载而非修改方法：新增参数时提供重载方法，而非修改原有签名。

```kotlin
// 旧方法（保留）
fun pay(amount: Double) { /* ... */ }
// 新增重载方法（兼容旧调用）
fun pay(amount: Double, orderId: String) { /* ... */ }
```

**二、版本检测与降级策略**

提供版本查询API：fun getVersionName(): String，便于宿主检测SDK版本。

内部兼容层：对底层依赖变更（如OkHttp 3→4），封装兼容层，对外API不变。

服务端兼容：若SDK依赖服务端接口，服务端需兼容旧版本SDK的请求参数（至少保留一个主版本）。

**三、测试与灰度保障**

维护全量测试用例：覆盖所有旧API，确保升级后旧功能正常。

灰度发布：先发布Beta版给部分用户，收集兼容性反馈。

降级开关：提供全局降级开关，若新功能异常，可切回旧逻辑。

### 14.6、如何编写SDK版本更新日志（Changelog）？

更新日志（Changelog）需清晰、规范，便于开发者快速了解变更内容和影响，核心遵循**「Keep a Changelog」**规范。

**一、规范格式（示例）**

```markdown
# Changelog
All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
## [1.3.0] - 2024-03-05
### Added
- 新增支付回调接口 SdkCallback.onPayResult(PayResult)
- 新增日志级别动态调整API SdkLog.setLogLevel(Int)
### Changed
- 优化初始化逻辑，启动耗时减少约30%
### Deprecated
- 废弃SdkManager.init(Context)，推荐使用 SdkManager.initAsync(Context)
### Fixed
- 修复Android 14下初始化崩溃的问题
- 修复支付金额精度丢失的bug
## [1.2.4] - 2024-02-20
### Fixed
- 修复无网络时初始化卡死的问题
- 修复so库在x86架构下加载失败的问题
## [1.2.0-beta.1] - 2024-02-10
### Added
- 新增微信支付渠道
### Fixed
- 修复支付宝支付回调丢失的问题
```

**二、核心要素**

版本+日期：按时间倒序排列，每个版本标注语义化版本号和发布日期。

变更类型分类（必选）：

```
Added：新增功能/API；
Changed：功能/API的兼容性行为变更；
Deprecated：废弃的功能/API；
Removed：移除的功能/API（仅主版本）；
Fixed：修复的bug；
Security：安全相关修复；
```

明确影响：说明变更是否需要宿主修改代码，是否兼容旧版本。

示例代码：对新增/变更的API，提供简单示例，降低接入成本。

**三、管理策略**

随代码维护：Changelog.md放在SDK仓库根目录，每次提交变更时同步更新。

关联Git Tag：每个版本的Tag对应Changelog中的条目，便于追溯。

发布同步：将Changelog同步到Maven仓库、开发者文档、发布公告中。

### 14.7、版本管理与发布总结

1、语义化版本遵循「MAJOR.MINOR.PATCH」格式，主版本对应不兼容变更，次版本对应功能新增，补丁版对应bug修复，预发布标签区分测试阶段。

2、测试版/正式版通过Git分支（main/develop/release）和Tag管理，分阶段发布、逐步验证。

3、发布到私有Maven仓库需配置maven-publish插件和仓库凭证，发布到Maven Central还需GPG签名和Sonatype验证。

4、版本升级兼容需保留旧API、标记废弃API、提供重载方法，仅主版本允许不兼容变更。

5、变更日志按类型分类，明确版本、日期、变更内容和影响，便于开发者快速适配。

## 十五、工程化与文档篇

### 15.1、SDK项目工程结构如何规范搭建？

规范的工程结构需兼顾**「模块化、可维护、易扩展」**，遵循Android官方最佳实践，同时适配SDK的开发特性（核心逻辑与测试/示例分离）。

**一、整体工程结构（推荐）**

```bash
xxx-sdk-project/ (根目录)
├── build.gradle (项目级Gradle配置，统一依赖版本)
├── settings.gradle (模块配置，包含SDK核心/示例/测试)
├── gradle.properties (全局配置：minSdk、compileSdk、版本号)
├── gradlew/gradlew.bat (Gradle wrapper，统一构建环境)
├── .gitignore (Git忽略规则，排除build、.idea等)
├── README.md (项目说明：功能、架构、开发规范)
├── CHANGELOG.md (版本更新日志)
├── proguard-rules.pro (全局混淆规则)
├── xxx-sdk-core/ (SDK核心模块，Android Library)
│   ├── src/
│   │   ├── main/
│   │   │   ├── AndroidManifest.xml (组件、权限声明)
│   │   │   ├── java/com/xxx/sdk/ (核心代码)
│   │   │   │   ├── api/ (对外暴露的API类，如SdkManager)
│   │   │   │   ├── core/ (内部核心逻辑，如初始化、网络)
│   │   │   │   ├── model/ (数据模型，如请求/响应实体)
│   │   │   │   ├── callback/ (回调接口)
│   │   │   │   ├── utils/ (工具类，如日志、加密)
│   │   │   │   └── constant/ (常量类，如错误码、配置键)
│   │   │   ├── res/ (SDK资源：布局、图片、字符串，加前缀sdk_)
│   │   │   ├── jniLibs/ (so库，按架构分类)
│   │   │   └── assets/ (本地资产文件)
│   │   └── test/ (单元测试，测试核心工具类/逻辑)
│   │   └── androidTest/ (安卓集成测试，测试API调用)
│   └── build.gradle (模块级配置：依赖、混淆、打包)
├── xxx-sdk-demo/ (示例Demo模块，Android Application)
│   ├── src/main/ (Demo代码：初始化、API调用示例、调试页面)
│   └── build.gradle (Demo依赖SDK核心模块)
└── scripts/ (辅助脚本：打包、发布、代码检查)
```

**二、核心规范**

**模块化拆分：**核心逻辑（core）与示例（demo）分离，core模块仅保留SDK必要代码，demo用于测试和示例。

**代码分层：**遵循「对外API层→核心逻辑层→工具层」，对外API（api/目录）仅暴露必要类/方法，内部逻辑（core/目录）私有化。

**资源命名：**所有资源加sdk\_前缀（如sdk\_pay\_layout.xml、sdk\_ic\_logo.png），避免与宿主冲突。

**配置集中管理：**版本号、minSdk、依赖版本统一放在根目录gradle.properties，便于统一修改。

```ini
SDK_MIN_SDK_VERSION=21
SDK_COMPILE_SDK_VERSION=34
SDK_VERSION_CODE=10300
SDK_VERSION_NAME=1.3.0
```

**依赖管理：**核心模块仅依赖必要库（如AndroidX core-ktx、OkHttp），避免引入冗余依赖增大体积。

### 15.2、如何编写完善的SDK接入文档与API文档？

文档是SDK的**“使用说明书”**，接入文档面向**「集成开发者」**（步骤化），API文档面向「开发/调试者」（细节化），需兼顾清晰性和实用性。

**一、接入文档（核心：步骤化、无歧义）**

**目标：**让开发者一小时内完成集成并调用核心功能，结构如下。

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/11-100001920.png)

**示例片段（核心功能调用）：**

支付功能调用：

接口说明：发起支付请求，支持支付宝/微信支付，异步返回支付结果。

调用示例：

```kotlin
// 1. 构建支付参数
val payParam = PayParam.Builder()
    .setAmount(0.01) // 支付金额（元）
    .setOrderId("ORDER_123456") // 商户订单号
    .setPayType(PayType.ALIPAY) // 支付方式
    .build()

// 2. 调用支付接口
SdkManager.pay(payParam, object : PayCallback {
    override fun onSuccess(orderId: String) {
        // 支付成功
        Log.d("SDK", "支付成功：$orderId")
    }
    override fun onError(code: Int, msg: String) {
        // 支付失败
        Log.e("SDK", "支付失败：$code - $msg")
    }
})
```

注意事项：

1、订单号需保证唯一，避免重复支付。

2、支付结果需以服务端回调为准，客户端回调仅作参考。

**二、API文档（核心：细节化、可检索）**

目标：清晰说明每个类/方法的用途、参数、返回值、异常、示例，推荐用「Dokka」（Kotlin官方文档工具）自动生成，支持HTML/Markdown格式。

**步骤一：**添加代码注释（规范）

```kotlin
/**
* SDK核心管理类，提供初始化、支付、版本查询等核心API
* @author Android Dev
* @since 1.0.0
*/
object SdkManager {

    /**
     * 初始化SDK（异步，不阻塞主线程）
     * @param context 应用上下文，推荐使用ApplicationContext
     * @param callback 初始化结果回调，非空
     * @throws IllegalArgumentException 当context为null时抛出
     */
    fun initAsync(context: Context, callback: InitCallback) {
        if (context == null) {
            throw IllegalArgumentException("Context cannot be null")
        }
        // 初始化逻辑
    }
}
```

**步骤二：**配置Dokka生成文档

在core模块的build.gradle中添加：

```cs
plugins {
    id 'org.jetbrains.dokka' version '1.9.0' // 适配Gradle版本
}

dokkaHtml {
    outputDirectory.set(file("$buildDir/dokka")) // 输出目录
    dokkaSourceSets {
        named("main") {
            displayName.set("XXX SDK API")
            moduleName.set("xxx-sdk-core")
            // 包含的源码目录
            sourceRoots.setFrom(file("src/main/java"))
            // 排除测试代码
            excludeNonPublic = false
        }
    }
}
```

**步骤三：**生成文档

执行命令：

```bash
./gradlew dokkaHtml
```

生成的HTML文档位于core/build/dokka，可直接部署到网页或嵌入接入文档。

### 15.3、如何编写SDK常见问题（FAQ）文档？

FAQ需解决开发者集成/使用中90%的高频问题，核心是**「分类清晰、检索便捷、解决方案可落地」**，结构如下。

**一、分类框架**

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/12-100001918.png)

**二、问题编写规范**

每个问题包含「现象+原因+解决方案+验证方法」，示例如下。

\# XXX SDK FAQ（1.3.0版本）

**2.1、集成类问题**

Q1：集成后编译报“Program type already present: okhttp3.OkHttpClient”？

现象：Gradle编译失败，提示OkHttp类重复。

原因：SDK和宿主依赖OkHttp的不同版本，导致依赖冲突。

解决方案：

查看依赖树：

```ruby
./gradlew :app:dependencies --configuration releaseRuntimeClasspath；
```

在宿主build.gradle中强制统一版本：

```python
configurations.all {
       resolutionStrategy { force 'com.squareup.okhttp3:okhttp:4.12.0' }
}
```

验证方法：重新同步Gradle，编译通过且运行无ClassNotFoundException。

**2.2、初始化类问题**

Q2：初始化回调onError(1001, "AppKey invalid")？

现象：初始化失败，错误码1001，提示AppKey无效。

原因：1. AppKey拼写错误；2. AppKey未在开发者平台激活；3. 包名与AppKey绑定的包名不一致。

解决方案：

1、核对开发者平台的AppKey，确保无空格/大小写错误。

2、检查Manifest中的包名与平台绑定的包名一致。

3、登录开发者平台确认AppKey已激活。

验证方法：重新初始化，回调onSuccess。

**三、管理策略**

随版本更新：每次发布新版本，同步更新FAQ，补充新版本的新问题。

关键词索引：在文档开头添加「问题索引」，按关键词关联问题（如“OkHttp”→Q1，“AppKey”→Q2）。

持续迭代：收集开发者反馈，将高频问题补充到FAQ中。

### 15.4、如何搭建SDK示例Demo工程？

Demo工程是开发者快速上手的**“参考模板”**，需包含**「完整配置、核心功能示例、调试工具」**，可直接运行，结构如下。

**一、Demo工程结构**

```swift
xxx-sdk-demo/
├── src/main/
│   ├── AndroidManifest.xml (配置权限、Application、meta-data)
│   ├── java/com/xxx/sdk/demo/
│   │   ├── MyApp.kt (Application，初始化SDK)
│   │   ├── MainActivity.kt (主页面，功能入口)
│   │   ├── feature/ (功能示例页面：支付、统计、定位)
│   │   ├── debug/ (调试工具：日志展示、配置查看、崩溃模拟)
│   │   └── utils/ (Demo工具类：Toast、日志打印)
│   └── res/ (Demo资源：布局、字符串、图片)
└── build.gradle (依赖SDK核心模块、配置so架构等)
```

**二、核心功能实现**

**2.1、初始化示例（MyApp.kt）**

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        // 开启SDK调试日志
        SdkLog.setGlobalEnable(true)
        // 初始化SDK
        SdkManager.initAsync(this, object : InitCallback {
            override fun onSuccess() {
                Toast.makeText(this@MyApp, "SDK初始化成功", Toast.LENGTH_SHORT).show()
            }
            override fun onError(code: Int, msg: String) {
                Toast.makeText(this@MyApp, "初始化失败：$code - $msg", Toast.LENGTH_SHORT).show()
            }
        })
    }
}
```

**2.2、功能示例页面（PayActivity.kt）**

```kotlin
class PayActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_pay)
        // 支付按钮点击事件
        btn_pay.setOnClickListener {
            val payParam = PayParam.Builder()
                .setAmount(0.01)
                .setOrderId("DEMO_${System.currentTimeMillis()}")
                .setPayType(PayType.ALIPAY)
                .build()
            SdkManager.pay(payParam, object : PayCallback {
                override fun onSuccess(orderId: String) {
                    runOnUiThread {
                        tv_result.text = "支付成功：$orderId"
                    }
                }
                override fun onError(code: Int, msg: String) {
                    runOnUiThread {
                        tv_result.text = "支付失败：$code - $msg"
                    }
                }
            })
        }
    }
}
```

**2.3、调试工具（LogActivity.kt）**

```kotlin
// 实时展示SDK日志
class LogActivity : AppCompatActivity() {
    private val logAdapter = ArrayAdapter<String>(this, android.R.layout.simple_list_item_1)
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_log)
        list_log.adapter = logAdapter
        // 监听SDK日志，实时展示
        SdkLog.setLogListener { tag, msg ->
            runOnUiThread {
                logAdapter.add("[$tag] $msg")
                // 滚动到最后一行
                list_log.setSelection(logAdapter.count - 1)
            }
        }
    }
}
```

**三、交付形式**

提供源码：将Demo工程放入SDK仓库，与核心代码同步维护。

提供可运行APK：编译Release版APK，供开发者直接安装测试。

配套说明：在Demo工程的README.md中说明**“如何运行、各页面功能、如何模拟异常”**。

### 15.5、团队协作开发SDK有哪些规范？

团队协作需从**「代码、版本、流程」**多维度制定规范，避免混乱，提升效率，核心规范如下。

**一、代码规范**

**命名规范：**

类名：大驼峰（PascalCase），如SdkManager、PayParam。

方法/变量：小驼峰（camelCase），如initAsync、payAmount。

常量：全大写+下划线，如ERROR\_CODE\_APPKEY\_INVALID。

资源名：小写+下划线，加sdk\_前缀，如sdk\_pay\_btn.xml。

**注释规范：**

对外API必须加KDoc/Javadoc注释（包含用途、参数、返回值、异常）。

复杂逻辑加行内注释，说明“为什么这么做”（而非“做了什么”）。

废弃API加@Deprecated注释，说明替代方案。

**格式规范：**

使用4个空格缩进，禁止Tab。

每行代码不超过120字符。

用Android Studio的「Reformat Code」统一格式（快捷键Ctrl+Alt+L）。

**代码质量：**

禁止使用System.out.println，统一使用SDK日志类。

禁止硬编码（常量统一放在constant目录）。

避免内存泄漏（如静态变量不持有Activity Context）。

**二、版本控制规范（Git Flow）**

**分支策略：**

```apache
main/master：仅存放正式版代码，禁止直接提交。
develop：开发分支，存放待发布的功能代码。
feature/xxx：功能分支（如feature/pay-api），从develop创建，完成后合并回develop。
release/x.y.z：发布分支（如release/1.3.0），从develop创建，仅修复bug，不新增功能。
hotfix/x.y.z：紧急修复分支（如hotfix/1.2.4），从main创建，修复后合并回main和develop。
```

**提交规范（Conventional Commits）：**

提交信息格式：类型(模块): 描述，示例：

```makefile
feat(pay): 新增微信支付渠道。
fix(core): 修复Android 14初始化崩溃。
docs(api): 更新支付接口文档。
refactor(core): 重构网络请求逻辑。
```

标签规范：每个正式版/测试版打Tag，如v1.3.0、v1.3.0-beta.1。

**三、流程规范**

**代码审查（CR）：**

功能分支合并到develop前，必须提交MR/PR，至少1名同事审查通过。

审查重点：代码规范、逻辑正确性、兼容性、性能。

**测试规范：**

新增功能必须编写单元测试（覆盖率≥70%）。

发布前必须执行全量测试（单元测试+集成测试+兼容性测试）。

**发布规范：**

发布前更新CHANGELOG.md。

正式版发布后打Tag，同步更新文档。

测试版仅发布到私有仓库，正式版发布到公共/私有仓库。

15.6、工程化与文档总结

**工程结构：**核心逻辑与示例分离，按「API层→核心层→工具层」分层，资源加前缀避免冲突。

**文档体系：**接入文档步骤化（面向集成者），API文档细节化（用Dokka自动生成），FAQ分类清晰（现象+原因+解决方案）。

**Demo工程：**包含完整配置、核心功能示例、调试工具，可直接运行，降低接入成本。

**团队协作：**代码规范（命名/注释/格式）+ Git Flow分支策略 + 提交规范 + 代码审查，保障代码质量和协作效率。

工程化与文档的核心目标是**「降低维护成本、降低接入成本」**，规范需落地到日常开发中，而非仅停留在文档层面。

## 十六、进阶与兼容性篇

### 16.1、SDK如何兼容不同Android系统版本？

Android系统版本碎片化是SDK兼容的核心痛点，需遵循**「高版本适配、低版本兼容、功能降级」**原则，从API、权限、行为三个维度保障兼容。

**一、核心兼容策略**

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/13-100001919.png)

**二、实践示例**

**示例一：**动态权限申请（兼容Android 6.0+）

```kotlin
object SdkPermissionManager {
    // 检查并申请权限
    fun requestPermission(context: Context, permission: String, callback: PermissionCallback) {
        // 低版本（<23）权限已在Manifest声明，直接返回授权成功
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.M) {
            callback.onGranted()
            return
        }
        // 高版本动态检查权限
        if (ContextCompat.checkSelfPermission(context, permission) == PackageManager.PERMISSION_GRANTED) {
            callback.onGranted()
        } else {
            // 引导宿主申请权限（SDK不直接调用requestPermissions，避免依赖Activity）
            callback.onDeniedNeedRequest()
        }
    }

    interface PermissionCallback {
        fun onGranted()
        fun onDeniedNeedRequest()
        fun onDeniedPermanent() // 永久拒绝
    }
}
```

**示例二：**反射调用高版本API（如Android 33的通知API）

```kotlin
fun createNotificationChannel(context: Context) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        // Android 8.0+必须创建通知渠道
        val channel = NotificationChannel(
            "SDK_CHANNEL",
            "SDK通知",
            NotificationManager.IMPORTANCE_DEFAULT
        )
        val nm = context.getSystemService(NotificationManager::class.java)
        nm.createNotificationChannel(channel)

        // 反射调用Android 33的新API（避免编译依赖高版本）
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            try {
                val method = NotificationManager::class.java.getMethod(
                    "setNotificationChannelImportance",
                    String::class.java,
                    Int::class.java
                )
                method.invoke(nm, "SDK_CHANNEL", NotificationManager.IMPORTANCE_HIGH)
            } catch (e: Exception) {
                SdkLog.e("CORE", "调用高版本通知API失败", e)
            }
        }
    }
}
```

### 16.2、SDK如何支持多进程环境？

Android多进程下SDK易出现**「静态变量不共享、Context异常、初始化多次、资源冲突」**等问题，核心解决方案是**「进程隔离、按需初始化、跨进程数据共享」**：

**一、核心问题与解决思路**

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/14-100001924.png)

**二、实践示例**

**示例一：**进程判断与初始化控制

```kotlin
object SdkProcessUtils {
    // 获取当前进程名
    fun getCurrentProcessName(context: Context): String? {
        return try {
            val pid = android.os.Process.myPid()
            val am = context.getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager
            for (process in am.runningAppProcesses) {
                if (process.pid == pid) {
                    return process.processName
                }
            }
            null
        } catch (e: Exception) {
            null
        }
    }

        // 判断是否为主进程
    fun isMainProcess(context: Context): Boolean {
        val mainProcess = context.packageName
        val currentProcess = getCurrentProcessName(context)
        return mainProcess == currentProcess
    }
}

// SDK初始化时控制进程
object SdkManager {
    fun init(context: Context) {
        val appContext = context.applicationContext
        // 主进程初始化核心逻辑（网络、鉴权、数据库）
        if (SdkProcessUtils.isMainProcess(appContext)) {
            initCore(appContext)
        } else {
            // 其他进程仅初始化轻量逻辑（如日志、IPC客户端）
            initLight(appContext)
        }
    }

    private fun initCore(context: Context) { /* 核心初始化 */ }
    private fun initLight(context: Context) { /* 轻量初始化 */ }
}
```

**示例二：**跨进程数据共享（ContentProvider）

```kotlin
// 自定义ContentProvider，用于跨进程共享SDK配置
class SdkProvider : ContentProvider() {
    private lateinit var mmkv: MMKV // 基于MMKV实现数据存储
    override fun onCreate(): Boolean {
        mmkv = MMKV.mmkvWithID("sdk_config", MMKV.MULTI_PROCESS_MODE)
        return true
    }

    // 对外提供获取配置的方法
    fun getConfig(key: String): String? {
        return mmkv.getString(key, null)
    }

    // 对外提供设置配置的方法
    fun setConfig(key: String, value: String) {
        mmkv.putString(key, value)
    }

    // 实现ContentProvider的抽象方法（按需重写）
    override fun query(uri: Uri, projection: Array<String>?, selection: String?, selectionArgs: Array<String>?, sortOrder: String?): Cursor? {
        // 实现查询逻辑（供其他进程调用）
        return null
    }

   // 其他抽象方法（insert/update/delete/getType）按需实现
}
```

在Manifest中声明Provider（需保证authorities唯一）：

```powershell
<provider
    android:name=".SdkProvider"
    android:authorities="${applicationId}.sdk.provider"
    android:process=":sdk_process"
    android:exported="false"/>
```

### 16.3、如何实现SDK按需模块化、功能裁剪？

为降低SDK体积、适配不同宿主需求，需将SDK拆分为**「核心模块+可选模块」**，支持宿主按需引入，核心是**「组件化拆分、Gradle配置控制、代码/资源裁剪」**。

**一、模块化拆分策略**

将SDK拆分为独立模块，模块间低耦合：

```perl
xxx-sdk/
├── sdk-core/ (核心模块：初始化、日志、IPC，必选)
├── sdk-pay/ (支付模块：可选)
├── sdk-analytics/ (统计模块：可选)
├── sdk-push/ (推送模块：可选)
```

**二、Gradle配置控制（宿主按需引入）**

```javascript
// 宿主build.gradle
dependencies {
    // 必选核心模块
    implementation 'com.xxx:sdk-core:1.3.0'
    // 可选模块：按需引入
    // implementation 'com.xxx:sdk-pay:1.3.0'
    // implementation 'com.xxx:sdk-analytics:1.3.0'
}
```

**三、SDK侧裁剪控制（编译期/运行期）**

**示例一：**Gradle条件编译（裁剪模块代码）

在SDK的build.gradle中配置功能开关：

```javascript
android {
    buildTypes {
        release {
            // 配置功能开关，编译期移除未启用的代码
            buildConfigField "boolean", "ENABLE_PAY", "true"
            buildConfigField "boolean", "ENABLE_ANALYTICS", "false"
        }
    }
}
```

代码中根据开关裁剪逻辑：

```javascript
if (BuildConfig.ENABLE_PAY) {
    // 支付模块逻辑
    initPayModule()
}
```

**示例二：**Proguard资源裁剪

在SDK的keep.xml中仅保留启用模块的资源，未启用模块的资源被自动移除。

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@layout/sdk_core_*,@drawable/sdk_core_*"
    tools:discard="@layout/sdk_pay_*,@drawable/sdk_pay_*"/>
```

### 16.4、SDK如何适配平板、折叠屏等设备？

平板/折叠屏的核心适配点是**「屏幕尺寸/密度适配、折叠状态感知、多窗口适配」**，需兼顾布局兼容性和交互合理性。

**一、基础屏幕适配（平板/通用大屏）**

避免固定px尺寸，统一使用dp/sp。

使用ConstraintLayout替代固定布局，支持自适应。

利用尺寸限定符（sw600dp/sw720dp）适配平板布局：

```powershell
res/
├── layout/ (手机布局)
├── layout-sw600dp/ (平板布局，屏幕宽度≥600dp)
├── drawable-mdpi/
├── drawable-xhdpi/
```

禁用绝对布局（AbsoluteLayout），避免屏幕适配失效。

**二、折叠屏适配（核心：状态感知）**

依赖Jetpack WindowManager库感知折叠状态，适配折叠/展开场景。

**步骤一：**引入依赖

```nginx
implementation "androidx.window:window:1.2.0"
implementation "androidx.window:window-java:1.2.0"
```

**步骤二：**监听折叠状态

```kotlin
class SdkFoldScreenManager {

    fun listenFoldState(context: Context, callback: FoldStateCallback) {
        val windowInfoRepo = WindowInfoRepository.Companion.get(context)
        windowInfoRepo.windowLayoutInfo.collect { layoutInfo ->
            // 遍历折叠特征
            for (feature in layoutInfo.displayFeatures) {
                if (feature is FoldingFeature) {
                    when (feature.state) {
                        FoldingFeature.State.FLAT -> {
                            // 折叠屏展开状态
                            callback.onUnfolded()
                        }
                        FoldingFeature.State.HALF_OPENED -> {
                            // 折叠屏半开状态（如折叠手机）
                            callback.onHalfFolded()
                        }
                        FoldingFeature.State.FOLDED -> {
                            // 折叠屏折叠状态
                            callback.onFolded()
                        }
                    }
                }
            }
        }
    }

        interface FoldStateCallback {
        fun onFolded() // 折叠
        fun onUnfolded() // 展开
        fun onHalfFolded() // 半开
    }
}
```

**三、多窗口适配**

避免依赖屏幕全屏尺寸，使用getWindowManager().getCurrentWindowMetrics()获取当前窗口尺寸。

SDK的弹窗/悬浮窗适配多窗口模式，避免位置偏移。

```kotlin
fun showSdkDialog(context: Context) {
   val dialog = AlertDialog.Builder(context).setTitle("SDK提示").setMessage("内容").create()
   // 适配多窗口，避免弹窗超出窗口范围
   dialog.window?.setLayout(
       ViewGroup.LayoutParams.MATCH_PARENT,
       ViewGroup.LayoutParams.WRAP_CONTENT
   )
   dialog.show()
}
```

### 16.5、SDK如何与Flutter/React Native跨平台框架集成？

跨平台集成核心是**「封装原生桥接层，暴露统一API给跨平台侧，处理异步回调」**。

**一、与Flutter集成（MethodChannel/EventChannel）**

**步骤一：**Android侧封装桥接层

```kotlin
class SdkFlutterPlugin : FlutterPlugin, MethodCallHandler {
    private lateinit var context: Context
    private lateinit var channel: MethodChannel

    override fun onAttachedToEngine(binding: FlutterPlugin.FlutterPluginBinding) {
        context = binding.applicationContext
        // 创建MethodChannel，命名需唯一
        channel = MethodChannel(binding.binaryMessenger, "com.xxx.sdk/flutter")
        channel.setMethodCallHandler(this)
    }

    override fun onMethodCall(call: MethodCall, result: MethodChannel.Result) {
        // 处理Flutter调用的方法
        when (call.method) {
            "initSdk" -> {
                val appKey = call.argument<String>("appKey") ?: ""
                // 调用SDK初始化
                SdkManager.init(context)
                result.success(true)
            }
            "pay" -> {
                val amount = call.argument<Double>("amount") ?: 0.0
                // 调用SDK支付接口（异步）
                SdkManager.pay(PayParam.Builder().setAmount(amount).build(), object : PayCallback {
                    override fun onSuccess(orderId: String) {
                        result.success(orderId)
                    }
                    override fun onError(code: Int, msg: String) {
                        result.error(code.toString(), msg, null)
                    }
                })
            }
            else -> result.notImplemented()
        }
    }

    override fun onDetachedFromEngine(binding: FlutterPlugin.FlutterPluginBinding) {
        channel.setMethodCallHandler(null)
    }

    // 注册插件
    companion object {
        @JvmStatic
        fun registerWith(registrar: Registrar) {
            val channel = MethodChannel(registrar.messenger(), "com.xxx.sdk/flutter")
            channel.setMethodCallHandler(SdkFlutterPlugin())
        }
    }
}
```

**步骤二：**Flutter侧调用

import 'package:flutter/services.dart';

```cs
class XxxSdk {
  static const MethodChannel _channel = MethodChannel('com.xxx.sdk/flutter');

  // 初始化SDK
  static Future<bool> initSdk(String appKey) async {
    return await _channel.invokeMethod('initSdk', {'appKey': appKey});
  }

    // 支付
  static Future<String> pay(double amount) async {
    return await _channel.invokeMethod('pay', {'amount': amount});
  }
}

// 调用示例
XxxSdk.initSdk("your_app_key").then((success) {
  if (success) {
    XxxSdk.pay(0.01).then((orderId) {
      print("支付成功：$orderId");
    }).catchError((e) {
      print("支付失败：$e");
    });
  }
});
```

**二、与React Native集成（Native Module）**

**步骤一：**Android侧封装Native Module

```kotlin
class SdkRNModule(reactContext: ReactApplicationContext) : ReactContextBaseJavaModule(reactContext) {
    override fun getName(): String = "XxxSdkModule"

    // 暴露给RN的方法（异步）
    @ReactMethod
    fun initSdk(appKey: String, promise: Promise) {
        val context = reactApplicationContext
        try {
            SdkManager.init(context)
            promise.resolve(true)
        } catch (e: Exception) {
            promise.reject("INIT_FAILED", e.message)
        }
    }

    // 支付方法
    @ReactMethod
    fun pay(amount: Double, promise: Promise) {
        val param = PayParam.Builder().setAmount(amount).build()
        SdkManager.pay(param, object : PayCallback {
            override fun onSuccess(orderId: String) {
                promise.resolve(orderId)
            }
            override fun onError(code: Int, msg: String) {
                promise.reject(code.toString(), msg)
            }
        })
    }

    // 注册Module
    companion object {
        @JvmStatic
        fun registerNatives(reactContext: ReactApplicationContext) {
            NativeModulesRegistry.registerModule(reactContext, SdkRNModule::class.java)
        }
    }
}
```

**步骤二：**RN侧调用

```javascript
import { NativeModules } from 'react-native';
const { XxxSdkModule } = NativeModules;
// 初始化SDK
XxxSdkModule.initSdk("your_app_key")
  .then((success) => {
    // 支付
    XxxSdkModule.pay(0.01)
      .then((orderId) => console.log("支付成功：", orderId))
      .catch((e) => console.log("支付失败：", e));
  })
  .catch((e) => console.log("初始化失败：", e));
```

### 16.6、如何实现SDK动态化/插件化加载？

SDK动态化加载可实现「按需加载功能、热修复、版本独立更新」，核心是**「动态加载Dex/AAR、插件化框架、类加载隔离」**。

**一、核心场景与方案**

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/15-100001921.png)

**二、轻量动态化示例（DexClassLoader加载插件）**

**步骤一：**打包插件Dex（SDK功能模块）

将支付模块编译为Dex文件（pay-plugin.dex），放入宿主assets目录。

**步骤二：**动态加载Dex并调用方法

```kotlin
object SdkPluginManager {
    private lateinit var classLoader: DexClassLoader

    // 初始化插件加载器
    fun initPlugin(context: Context) {
        // 1. 将assets中的Dex复制到本地目录（DexClassLoader需访问本地文件）
        val dexFile = File(context.filesDir, "pay-plugin.dex")
        if (!dexFile.exists()) {
            context.assets.open("pay-plugin.dex").copyTo(dexFile.outputStream())
        }
        // 2. 创建DexClassLoader
        val optimizedDir = context.cacheDir // 优化后的Dex存储目录
        classLoader = DexClassLoader(
            dexFile.absolutePath,
            optimizedDir.absolutePath,
            null, // 依赖的So库路径（无则为null）
            context.classLoader // 父类加载器
        )
    }

    // 调用插件方法
    fun callPluginMethod() {
        try {
            // 加载插件类
            val pluginClass = classLoader.loadClass("com.xxx.sdk.pay.PayPlugin")
            // 创建实例
            val pluginInstance = pluginClass.newInstance()
            // 调用方法
            val method = pluginClass.getMethod("pay", Double::class.java)
            method.invoke(pluginInstance, 0.01)
        } catch (e: Exception) {
            SdkLog.e("PLUGIN", "调用插件方法失败", e)
        }
    }
}
```

**三、插件化注意事项**

类加载隔离：避免插件与宿主类冲突（使用不同的ClassLoader）。

资源加载：通过AssetManager加载插件资源（需手动添加资源路径）。

生命周期：插件无独立生命周期，需依赖宿主生命周期回调。

权限：插件的权限需在宿主Manifest中声明（插件无法独立申请权限）。

### 16.7、商业化SDK如何做鉴权、授权与防破解？

商业化SDK需保障**「仅授权用户可用、防止破解/二次打包、防止滥用」**，核心是**「多层鉴权、防篡改、反逆向、行为风控」**。

**一、多层鉴权机制**

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/16-100001922.png)

**示例一：**APK签名校验（防二次打包）

```kotlin
object SdkSignVerify {
    // 授权的APK签名MD5（从开发者平台获取）
    private const val AUTHORIZED_SIGN_MD5 = "xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx"

    // 校验宿主签名
    fun verifySign(context: Context): Boolean {
        try {
            val packageInfo = context.packageManager.getPackageInfo(
                context.packageName,
                PackageManager.GET_SIGNATURES
            )
            val signature = packageInfo.signatures[0]
            val md5 = getSignatureMd5(signature)
            return md5.equals(AUTHORIZED_SIGN_MD5, ignoreCase = true)
        } catch (e: Exception) {
            return false
        }
    }

    // 获取签名MD5
    private fun getSignatureMd5(signature: Signature): String {
        val md5 = MessageDigest.getInstance("MD5")
        val bytes = md5.digest(signature.toByteArray())
        return bytes.joinToString(":") { "%02x".format(it) }
    }
}

// SDK初始化时校验签名
object SdkManager {
    fun init(context: Context) {
        if (!SdkSignVerify.verifySign(context)) {
            throw RuntimeException("未授权的应用，禁止使用SDK")
        }
        // 其他初始化逻辑
    }
}
```

**示例二：**设备指纹生成（设备绑定）

```kotlin
object SdkDeviceUtils {
    // 生成设备指纹（多维度信息哈希，避免单一标识失效）
    fun getDeviceFingerprint(context: Context): String {
        val sb = StringBuilder()
        // 1. 硬件信息（主板、制造商、型号）
        sb.append(Build.BOARD).append(Build.MANUFACTURER).append(Build.MODEL)
        // 2. Android ID（非唯一，但可作为补充）
        val androidId = Settings.Secure.getString(context.contentResolver, Settings.Secure.ANDROID_ID)
        sb.append(androidId ?: "")
        // 3. 包名（绑定应用）
        sb.append(context.packageName)
        // 4. 哈希处理（MD5/SHA256）
        return DigestUtils.md5Hex(sb.toString()) // 使用commons-codec库
    }
}
```

**二、授权控制**

时间授权：SDK初始化时请求服务端获取授权有效期，过期后禁止使用。

功能授权：服务端返回授权功能列表（如仅允许基础功能，付费解锁高级功能）。

次数授权：限制核心API调用次数（如免费版每日100次调用）。

**三、防破解措施**

![图片](assets/40-lingjichutongguan-android-sdk-kaifa-tixihuashu/17-100001923.png)

示例：反调试检测

```kotlin
object SdkAntiDebug {
    // 检测调试器连接
    fun isDebuggerAttached(): Boolean {
        return Debug.isDebuggerConnected() || android.os.Debug.waitingForDebugger()
    }

    // 检测Xposed/Frida注入
    fun isXposedInjected(): Boolean {
        try {
            // 检测Xposed核心类
            Class.forName("de.robv.android.xposed.XposedHelpers")
            return true
        } catch (e: ClassNotFoundException) {
            return false
        }
    }

    // 检测模拟器
    fun isEmulator(): Boolean {
        return Build.MODEL.contains("模拟器") || Build.MANUFACTURER.contains("Genymotion")
    }

    // 执行防调试检测
    fun checkAntiDebug() {
        if (isDebuggerAttached() || isXposedInjected() || isEmulator()) {
            // 触发防护逻辑（如退出SDK、清空敏感数据）
            throw RuntimeException("检测到非法调试，SDK退出")
        }
    }
}
```

### 16.8、进阶与兼容性总结

**系统版本兼容：**核心是版本判断+API兼容+权限适配，高版本API用反射调用，低版本做功能降级。

**多进程支持：**进程判断+主进程核心初始化+跨进程数据共享（ContentProvider/MMKV）。

**模块化裁剪：**拆分核心/可选模块，Gradle控制依赖，Proguard裁剪代码/资源。

**跨设备适配：**平板用尺寸限定符，折叠屏用WindowManager感知状态，适配多窗口。

**跨平台集成：**Flutter用MethodChannel，RN用Native Module，封装统一桥接层。

**动态化加载：**轻量场景用DexClassLoader，复杂场景用插件化框架，注意类加载隔离。

**商业化鉴权防破解：**多层鉴权（应用/设备/签名/服务端）+ 代码加固 + 反调试 + 完整性校验，核心依赖服务端校验。

这些进阶技术的核心目标是提升SDK的**「兼容性、灵活性、安全性」**，需根据业务场景选择合适的方案，避免过度设计。

## 十七、零基础通关Android SDK开发总结

本文通过分层分类、循序渐进的问答结构，完整构建了Android SDK开发的全维度知识框架，从最基础的**概念认知**与**场景定位**，到**架构设计**、**API封装**等核心开发准则，再到**Context管控、资源冲突、线程内存、隐私合规**等实战细节，最终延伸至**打包发布、工程化落地**与**高级特性适配**，完整覆盖了Android SDK开发从设计到落地、从开发到维护的全生命周期。

整套知识体系既明确了SDK开发与普通业务开发、组件开发的核心差异，也聚焦了SDK开发独有的痛点与规范，解决了**开发、调试、集成、发布、迭代**中的各类常见问题，掌握以上核心知识点，不仅能独立完成高质量Android SDK的开发与交付，更能遵循行业标准打造出**低侵入、高兼容、易接入、稳运行、合规范**的专业级SDK，全面提升移动端工程化开发能力，成为具备核心竞争力的Android开发工程师。
