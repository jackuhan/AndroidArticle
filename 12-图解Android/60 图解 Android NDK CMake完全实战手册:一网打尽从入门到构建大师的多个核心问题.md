# Android NDK CMake完全实战手册：一网打尽从入门到构建大师的多个核心问题

> 原文链接：https://mp.weixin.qq.com/s/R5BDnMaDzGVTy3LZ8JltTw
> 公众号：图解Android开发
> 发布时间：2026-08-05

---

在Android NDK开发中，CMake已成为管理原生代码编译的首选构建系统，从简单的源文件组织，到复杂的跨平台依赖与多ABI适配，几乎每一项本地开发任务都离不开CMakeLists.txt的正确配置，然而，许多开发者对CMake的掌握停留在“复制粘贴”阶段：遇到编译错误无从排查，想开启优化却不知如何下手，面对第三方库的集成更是一头雾水。

这篇指南将从实际工程痛点出发，由浅入深地梳理Android NDK开发中CMake必须面对的典型问题，我们将从最基本的项目结构讲起，逐步深入到编译选项传递、NDK工具链集成、调试优化技巧以及高级构建策略，无论你是刚接触JNI开发，还是正为复杂原生模块的维护而头疼，这份系统化的问题清单和解析都将帮助你建立清晰、稳固的CMake知识体系，让构建过程从“玄学”变回“科学”。

**Android NDK官方：使用CMake构建原生库**

```ruby
https://developer.android.com/ndk/guides/cmake?hl=zh-cn
```

**CMake官方教程：**

```ruby
https://cmake.org/cmake/help/latest/guide/tutorial/index.html
```

## 知识点汇总：

![图片](assets/60-android-ndk-cmake-wanquanshizhanshouce-yiwangd/01-100002749.png)

一、CMake入门与基本结构

### 1.1、什么是CMake？它在Android NDK开发中扮演什么角色？

一、CMake的本质

CMake是一个跨平台的构建系统生成器，它自身不直接调用编译器或链接器，而是读取项目描述文件CMakeLists.txt，生成特定于本地构建工具的输入文件（例如Unix Makefile、Ninja构建文件、Visual Studio解决方案等），随后由这些底层的构建系统完成真正的编译和链接任务。

二、在Android NDK中的角色

自Android Studio 2.2起，CMake取代了传统的ndk-build，成为官方推荐的C/C++构建方案，它在NDK开发中承担了三个关键职责：

2.1、跨平台抽象与交叉编译管理

CMake通过NDK内置的Android工具链文件（android.toolchain.cmake）自动设置交叉编译器（LLVM/Clang）、系统根目录、目标ABI、API级别等参数，开发者无需手动编写复杂的-target或--sysroot选项，只需关注源码和依赖即可。

2.2、与Gradle深度集成

Android Gradle插件会在构建过程中自动调用CMake，将原生库的编译产物（.so）和Java/Kotlin代码统一打包进APK，这使得Native模块和上层应用的生命周期管理、变体构建（Debug/Release、Product Flavor）完全同步。

2.3、高效的增量与并行构建

CMake默认生成Ninja构建文件，Ninja专为速度而生，能精确追踪文件依赖，实现极速的增量编译，同时具备出色的并行任务调度能力，显著缩短大型原生库的构建时间。

三、CMake工作流图解

![图片](assets/60-android-ndk-cmake-wanquanshizhanshouce-yiwangd/02-100002751.png)

### 1.2、CMakeLists.txt文件的作用是什么？一般放置在项目的哪个位置？

一、作用

CMakeLists.txt是CMake的项目配置脚本，采用声明式语法描述：

1、项目名称、所需CMake最低版本

2、需要构建的库或可执行文件目标（通过add\_library、add\_executable）

3、源文件列表、头文件搜索路径

4、依赖的其他库（系统库或第三方库）

5、编译选项、宏定义、链接标志等

它为整个原生构建定义了蓝图，决定了最终产物的结构和内容。

二、标准位置

在Android工程中，通常将CMakeLists.txt放在与C/C++源码接近的位置，最常见的是：

```css
app/
  └── src/
       └── main/
            └── cpp/
                 ├── native-lib.cpp
                 └── CMakeLists.txt
```

如果项目较简单，也可直接放在app/目录下，实际路径由模块的build.gradle中的externalNativeBuild { cmake { path ... } }指定，因此可自由调整，将CMake脚本与源代码放在同一目录或父目录，便于维护相对路径引用，也符合模块化组织的思想，大型项目还可以通过add\_subdirectory引入子目录中的CMakeLists.txt，形成层次化结构。

三、执行流程图

![图片](assets/60-android-ndk-cmake-wanquanshizhanshouce-yiwangd/03-100002750.png)

### 1.3、如何编写一个最小的CMakeLists.txt？cmake\_minimum\_required与project命令怎么用？

一、最小实例

```apache
cmake_minimum_required(VERSION 3.18.1)
project("mylib")
add_library(mylib SHARED mylib.cpp)
```

这个三行脚本已经可以构建出一个名为libmylib.so的动态库。

二、命令深度解析

```xml
cmake_minimum_required(VERSION <min>...<max>)
```

作用：声明此项目需要的最低CMake版本，如果当前系统安装的CMake低于该版本，会立即报错终止，避免因特性缺失导致怪异失败。

技术原理：该命令会隐式执行cmake\_policy(VERSION <min>)，将相关CMake策略（Policy）行为锁定到指定版本，策略控制了CMake的向后兼容性，例如旧版本中某些行为的默认值在新版本中已改变，锁定策略后能确保跨版本构建的一致性，例如，策略CMP0048控制project()命令是否自动设置版本变量，高版本CMake开启这些策略能获得更现代的行为。

建议：Android NDK开发推荐设置与NDK自带的CMake版本匹配的最低版本（可通过SDK Manager查看），通常写3.18.1或3.22.1即可。

project(<PROJECT-NAME> \[LANGUAGES\])

作用：定义项目名称，并可选指定启用语言（C、CXX等），若不指定语言，默认为C和CXX。

技术原理：执行后会设置一系列全局变量，如PROJECT\_NAME、PROJECT\_SOURCE\_DIR、PROJECT\_BINARY\_DIR，同时，它会自动探测并初始化编译器，确保后续的add\_library等命令能正常工作，例如，在NDK交叉编译环境中，该步骤会确认Clang编译器和相关工具链是否可用。

使用：通常直接写project("MyNativeLib")即可。

三、CMakeLists执行图解

![图片](assets/60-android-ndk-cmake-wanquanshizhanshouce-yiwangd/04-100002753.png)

### 1.4、如何在Android Studio项目的build.gradle中配置CMake构建参数？

所有CMake相关配置都写在模块的build.gradle（或build.gradle.kts）中，位于android块下，核心分为两部分：指定CMakeLists.txt路径和版本，以及传递构建参数。

一、典型配置示例

```javascript
android {
    ...
    // 定义CMake项目入口和版本
    externalNativeBuild {
        cmake {
            path file('src/main/cpp/CMakeLists.txt')
            version '3.22.1'
        }
    }
    defaultConfig {
        // 针对所有构建变体的CMake参数
        externalNativeBuild {
            cmake {
                cppFlags '-std=c++17 -fexceptions -frtti'
                arguments '-DANDROID_STL=c++_shared',
                          '-DANDROID_PLATFORM=android-24',
                          '-DANDROID_CPP_FEATURES=rtti exceptions'
            }
        }
    }
    // 也可以为特定构建类型或Product Flavor分别设置
    buildTypes {
        release {
            externalNativeBuild {
                cmake {
                    arguments '-DCMAKE_BUILD_TYPE=Release',
                              '-DANDROID_OPTIMIZATION=release'
                }
            }
        }
    }
}
```

二、关键配置项解析

![图片](assets/60-android-ndk-cmake-wanquanshizhanshouce-yiwangd/05-100002752.png)

三、底层原理

在Gradle触发构建时，会为每个ABI和构建变体组合启动一次CMake配置与生成步骤，实际执行的命令类似于：

```apache
cmake \
  -H<CMakeLists.txt所在目录> \
  -B<构建输出目录> \
  -DCMAKE_TOOLCHAIN_FILE=<NDK路径>/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-24 \
  -DCMAKE_BUILD_TYPE=Debug \
  -DANDROID_STL=c++_shared \
  -GNinja \
  <arguments中传入的其他参数>
```

Gradle将arguments中的内容直接追加到上述命令中，因此可以灵活控制任何Make变量。

### 1.5、构建过程中，CMake生成的中间文件和最终产物默认放在哪里？

Android Gradle插件为CMake设定了专用的输出目录结构，完全自动化管理，开发者通常无需干预，但了解这些位置对调试十分有帮助。

一、中间构建文件（CMake配置和对象文件）

```xml
app/.cxx/cmake/<variant>/<abi>/
```

例如：

```swift
app/.cxx/cmake/debug/arm64-v8a/
```

该目录下包含：

```objectivec
CMakeCache.txt：存储所有CMake变量和检测结果，调试时可查看
build.ninja：Ninja构建规则
CMakeFiles/：存放自动生成的依赖信息、标志文件
```

中间目标文件（.o）通常散布在CMakeFiles/<target>.dir/下

.cxx是Gradle用来集中管理所有外部原生构建（CMake和ndk-build）的专用缓存目录，设计为可随时删除（Clean后重建）。

二、最终编译产物（.so文件）

在构建完成后，.so库会被输出到Gradle的build目录内：

```bash
app/build/intermediates/cmake/<variant>/obj/<abi>/libmylib.so
```

例如：

```swift
app/build/intermediates/cmake/debug/obj/arm64-v8a/libmylib.so
```

这些.so文件随后会被Android Gradle插件收集，复制到最终的APK内部lib/<abi>/目录下。

三、技术原理与设计考虑

1、CMake本身允许通过CMAKE\_LIBRARY\_OUTPUT\_DIRECTORY等变量控制输出位置，但Android Gradle插件会覆盖这些变量，将所有产物强制输出到上述intermediates路径，这样做的好处是统一管理、避免污染源码目录，并与Gradle的增量构建、缓存和清理机制无缝配合。

2、如果确实需要将.so拷贝到其他位置（如jniLibs），可通过build.gradle的sourceSets或手动任务实现，但直接依赖intermediates目录即可满足打包需求。

二、源文件、目标与依赖管理

### 2.1、如何通过add\_library或add\_executable创建静态库、动态库及可执行文件？

一、CMake定义构建目标的基石

```css
add_library(<name> [STATIC | SHARED | MODULE] [EXCLUDE_FROM_ALL] <source1> ...)
```

1、用于创建库文件（.a、.so等）。

2、name为逻辑目标名，不必与最终文件名一致（最终文件名由CMake按平台惯例自动添加lib前缀和相应后缀）。

3、若不显式指定STATIC/SHARED/MODULE，可由全局变量BUILD\_SHARED\_LIBS控制默认行为（ON为动态库，OFF为静态库），Android NDK构建中通常显式指定以避免歧义。

add\_executable(<name> \[WIN32|MACOSX\_BUNDLE\] <source1> ...)

1、用于创建可执行文件，Android NDK开发中虽较少直接生成可执行文件（更多是生成.so被Java加载），但编写测试、命令行工具或通过system()调用的二进制时非常有用。

二、NDK上下文示例

```powershell
add_library(native-lib SHARED native-lib.cpp)   # 动态库
add_library(myutils STATIC utils.cpp)           # 静态库
add_executable(dumper dumper.cpp)               # 可执行文件
```

1、动态库native-lib最终输出libnative-lib.so，静态库myutils输出libmyutils.a。

2、可执行文件dumper输出dumper（Android上无后缀，但通常会被strip并放入APK的lib/<abi>之外的特定目录，需要手动处理打包）。

三、底层原理

add\_library和add\_executable本质上是向CMake的“构建图”注册了一个逻辑目标，同时记录其类型、源文件列表，真正生成构建规则（如Ninja或Make规则）是在generate阶段，CMake根据目标类型自动推导编译步骤和输出文件名。

### 2.2、STATIC、SHARED、MODULE三种库类型有何区别？在Android上分别产生什么文件？

![图片](assets/60-android-ndk-cmake-wanquanshizhanshouce-yiwangd/06-100002758.png)

技术原理补充：

1、SHARED和MODULE生成的都是.so文件，但CMake在内部处理依赖时有所区别：如果一个库是SHARED，当另一个目标通过target\_link\_libraries链接它时，CMake会将依赖关系传递给最终的可执行文件或上层库，由链接器在运行时加载该共享库，而MODULE类型的库不会传播这种链接依赖，可避免不必要的NEEDED条目。

2、在Android上，SHARED库打包进APK后，会被自动提取到设备/data/app/<package>/lib/下，并由Java的System.loadLibrary调用触发加载。

### 2.3、如何添加C/C++源文件？使用file(GLOB ...)收集源文件有哪些注意事项？

一、直接列出源文件

```bash
add_library(myapp SHARED
    main.cpp
    utils/calc.cpp
    utils/logger.cpp
)
```

这是最明确、推荐的方式，CMake能精确知道源文件列表，增量构建时若文件增删，CMake会自动重新运行配置阶段。

二、使用file(GLOB ...)收集

```apache
file(GLOB MY_SOURCES "src/.cpp" "src/.c")
add_library(myapp SHARED ${MY_SOURCES})
```

1、GLOB在配置阶段将指定模式展开为文件列表，并赋给变量。

2、CMake官方不推荐使用GLOB，因为如果后续新增或删除源码文件，CMakeLists.txt本身没有修改，构建系统可能不会自动重跑CMake配置，导致编译缺失新文件或残存旧文件引用，引发链接错误，唯一的补救是手动重新触发CMake（如touch CMakeLists.txt或Gradle Sync）。

3、替代方案：使用GLOB\_RECURSE可递归子目录，但相同风险仍然存在，更高版本CMake（3.12+）提供了CONFIGURE\_DEPENDS选项：file(GLOB MY\_SOURCES CONFIGURE\_DEPENDS ...)，它让构建系统在每次构建时检查文件列表变化，一旦改变则重新运行CMake，代价是极轻微的性能开销，此选项在NDK开发中可安全使用。

### 2.4、target\_include\_directories的PRIVATE、PUBLIC、INTERFACE是如何影响头文件传播的？

这一组关键字定义了头文件包含路径的使用要求（Usage Requirements），其传播模型是基于目标依赖图的。

![图片](assets/60-android-ndk-cmake-wanquanshizhanshouce-yiwangd/07-100002755.png)

一、示例

```cs
add_library(utils STATIC utils.cpp utils.h)
target_include_directories(utils
    PUBLIC include        # utils.h 在此目录，任何使用者自动获得该路径
    PRIVATE internal      # 仅 utils.cpp 内可见
)
add_library(app SHARED app.cpp)
target_link_libraries(app PRIVATE utils)
#app可看到include
/，但看不到internal/
```

二、NDK中的典型用法

1、对于NDK系统库（如liblog），用find\_library(log-lib log) 后，链接时使用target\_link\_libraries(myapp PRIVATE ${log-lib})，包含路径由NDK工具链文件全局设置，一般不需要显式加INTERFACE。

2、对于自己封装的native模块，通过PUBLIC暴露核心头文件，避免下游随意依赖实现内部符号。

3、技术原理：CMake在生成构建规则时，会遍历目标依赖图，根据每个目标的INTERFACE\_INCLUDE\_DIRECTORIES属性收集所有可达的PUBLIC和INTERFACE路径，最终附加到编译命令的-I参数中。

### 2.5、怎样链接其他库？target\_link\_libraries的顺序重要吗？

一、基本用法

```xml
target_link_libraries(<target>
    <PRIVATE|PUBLIC|INTERFACE> <item1>
    ...
)
```

可链接的目标包括：其他add\_library生成的目标、add\_executable生成的可执行文件、find\_library返回的变量、IMPORTED库、甚至是直接的链接标志（需谨慎）。

关键字PRIVATE/PUBLIC/INTERFACE控制链接依赖的传播，语义同头文件传递：

PRIVATE：仅当前目标需要该依赖，不暴露给上层。

PUBLIC：当前目标及所有依赖者都需要该依赖。

INTERFACE：仅依赖者需要，当前目标自身不链接（header-only库常用）。

二、顺序的极端重要性

在类Unix系统（包括Android的linker）上，链接器通常采用从左到右的单遍扫描，如果一个库依赖于另一个库的符号，被依赖的库必须放在依赖项的右边，CMake的target\_link\_libraries按参数顺序生成链接行，因此：

```css
# 假设b依赖a
add_library(a STATIC a.cpp)
add_library(b STATIC b.cpp)
target_link_libraries(b PRIVATE a)  # b -> a，正确顺序
add_executable(main main.cpp)
target_link_libraries(main PRIVATE b a)  # main链接b和a，若main直接用a的符号也应放在右边
```

若写反为target\_link\_libraries(b PRIVATE a)本质上是正确的，但如果main链接顺序为target\_link\_libraries(main PRIVATE a b)且main使用了b中符号，而b又依赖a，链接器可能在处理a时找不到b需要的符号，因此，通常建议把最底层的库放在最后面。

三、Android NDK特殊注意

当使用c++\_shared作为STL时，很多NDK库互相依赖（如android库依赖log库），但NDK工具链文件通常会自动处理常见的系统库依赖，对于自定义库，严格按依赖顺序排列可避免“未定义引用”错误，此外，Gradle传递的arguments可能会调整链接标志，但基本原则不变。

### 2.6、如何将预编译的.so或.a库导入CMake？add\_library(... IMPORTED)和set\_target\_properties怎样配合？

一、预编译库（无源码或第三方只提供二进制）通过创建IMPORTED目标集成

步骤一：创建IMPORTED目标并指定类型

```apache
add_library(ext_lib SHARED IMPORTED)
# 或者 STATIC IMPORTED
```

步骤二：设置其物理文件位置（IMPORTED\_LOCATION）以及头文件路径等属性

```bash
set_target_properties(ext_lib PROPERTIES
    IMPORTED_LOCATION ${CMAKE_SOURCE_DIR}/libs/${ANDROID_ABI}/libexternal.so
    # 如果需要头文件，单独设置接口包含目录
    INTERFACE_INCLUDE_DIRECTORIES ${CMAKE_SOURCE_DIR}/include
)
```

对于静态库则是IMPORTED\_LOCATION指向.a文件。

多ABI场景：通常使用路径中的 ${ANDROID\_ABI} 变量指向不同架构文件夹：

```bash
set_target_properties(ext_lib PROPERTIES
    IMPORTED_LOCATION ${CMAKE_SOURCE_DIR}/prebuilt/${ANDROID_ABI}/libexternal.so
)
```

步骤三：像普通目标一样链接

```
target_link_libraries(myapp PRIVATE ext_lib)
```

二、补充属性

如果需要调试版本或发布版本分离，可设置IMPORTED\_LOCATION\_DEBUG和IMPORTED\_LOCATION\_RELEASE（根据CMAKE\_BUILD\_TYPE自动选择），对于仅头文件库，应使用INTERFACE库：

add\_library(header\_only INTERFACE)

target\_include\_directories(header\_only INTERFACE include/)

三、技术原理

IMPORTED目标本质上是CMake内部的一个“外壳”，告诉构建系统“这个目标对应的文件已经在磁盘上，不需要编译，只需在链接时传入”，set\_target\_properties则是精确设定这个外壳的各种属性，其中IMPORTED\_LOCATION是链接器命令行中的实际文件路径。

### 2.7、多个子目录如何组织？add\_subdirectory怎样传递变量与依赖关系？

一、目录结构示例

```powershell
app/
  CMakeLists.txt           # 顶层
  src/
    main/
      cpp/
        CMakeLists.txt     # 原生主入口
        native-lib.cpp
  libs/
    utils/
      CMakeLists.txt       # 工具库
      utils.cpp
```

二、顶层CMakeLists.txt

```bash
cmake_minimum_required(VERSION 3.18.1)
project("MyApp")
add_subdirectory(libs/utils)   # 处理 utils 库
add_subdirectory(src/main/cpp) # 处理主模块
```

三、add\_subdirectory的行为

1、它告诉CMake立即进入指定子目录并处理其中的CMakeLists.txt，将子目录中定义的目标引入当前作用域。

2、子目录中创建的目标（如utils）在父目录可见，可以直接被父目录或兄弟目录通过target\_link\_libraries引用，无需额外导出。

四、传递变量

1、父子传递：父目录设置的变量（set(MY\_VAR VALUE)）在子目录中是可见的，除非子目录显式用set()覆盖，注意普通变量作用域是目录局部的，但子目录会继承父目录的变量值（拷贝），如果希望改变能反向传播到父目录，需要用set(... PARENT\_SCOPE)，但这更多用于函数中。

2、兄弟目录间共享：更推荐通过目标属性（如INTERFACE\_INCLUDE\_DIRECTORIES、INTERFACE\_LINK\_LIBRARIES）而非变量，因为依赖关系已由CMake隐式管理，一旦子目录定义了库目标，其他子目录只要target\_link\_libraries该目标，就会自动获得其头文件路径、编译选项等使用要求。

3、全局变量：若确实需要跨目录传递配置参数，可在顶层用set(VAR VALUE CACHE INTERNAL "desc")存储为缓存变量，所有子目录可见，但注意缓存变量会持久化到CMakeCache.txt，可能造成预期外的状态残留。

五、依赖关系的正确做法

```swift
# libs/utils/CMakeLists.txt
add_library(utils STATIC utils.cpp)
target_include_directories(utils PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
# src/main/cpp/CMakeLists.txt
add_library(native-lib SHARED native-lib.cpp)
target_link_libraries(native-lib PRIVATE utils)
```

无需额外传递头文件路径，因为utils目标通过PUBLIC已经暴露了include目录，native-lib链接它后自动继承。

六、NDK子目录注意事项

1、每个子目录可能都需要访问NDK库（如log），此时可直接在子目录内调用find\_library，不会产生冗余。

2、如果项目体量大，建议将公共系统库查找放在顶层，然后各子目录链接该变量（变量作用域在父子间继承）。

## 三、编译选项、宏定义与传播控制

### 3.1、target\_compile\_definitions和add\_definitions有什么区别？如何使用它们设置预处理器宏？

这两个命令都用于定义预处理器宏（相当于-D编译选项），但它们的适用范围和粒度截然不同。

一、add\_definitions

作用范围：目录级别，会对当前CMakeLists.txt及所有子目录中的所有目标生效（除非被清除）。

用法：add\_definitions(-DENABLE\_LOG -DVERSION=2)，也可以接受编译器标志（如-Wall），但现代CMake推荐用target\_compile\_options处理编译选项。

缺点：全局污染，不具有目标传播控制，违背现代CMake的“面向目标”设计理念，导致项目变大时难以追踪宏的来源，且难以针对不同目标差异化设置。

二、target\_compile\_definitions

作用范围：目标级别，精确控制某个目标的宏定义，并支持PRIVATE、PUBLIC、INTERFACE传播语义。

用法：

```bash
target_compile_definitions(mylib
   PRIVATE DEBUG_INTERNAL=1            # 仅 mylib 自己的源文件可见
   PUBLIC  ENABLE_LOGGING              # mylib 及其所有使用者都可见
   INTERFACE EXTERNAL_API_MARK=1       # 仅使用 mylib 的目标可见
)
```

推荐：现代CMake的最佳实践是完全弃用add\_definitions，改用target\_compile\_definitions，因为它能明确表达依赖关系中的“使用要求”。

三、NDK场景示例

在调试版和发布版中切换日志宏：

```ruby
# 根据构建类型设置宏
target_compile_definitions(native-lib PRIVATE
    $<$<CONFIG:Debug>:DEBUG=1>
    $<$<CONFIG:Release>:NDEBUG>
)
```

这里使用了生成器表达式$<$<CONFIG:Debug>:DEBUG=1>，它在CMake生成阶段求值，当构建类型为Debug时添加-DDEBUG=1，Release时添加-DNDEBUG，这种方式完全在CMake脚本内完成，不需要在Gradle中手动区分。

四、技术原理

target\_compile\_definitions实际上是操作目标的COMPILE\_DEFINITIONS和INTERFACE\_COMPILE\_DEFINITIONS属性，CMake生成构建规则时会将这些属性转换为对应的-D标志，并以正确的顺序附加到编译命令中，而add\_definitions是设置目录级别的COMPILE\_DEFINITIONS属性，作用域无差别，不符合模块化思想。

### 3.2、如何为目标指定编译选项（如-Os、-Wall）？target\_compile\_options的正确用法是怎样的？

编译选项（编译器标志）同样应使用面向目标的方式设置。

一、基本语法

```xml
target_compile_options(<target>
    <PRIVATE|PUBLIC|INTERFACE> <option1> ...
)
```

其中<option>可以是任何合法的编译器标志，包括以 -、/ 开头的标志，以及生成器表达式。

二、NDK典型场景：优化与警告

```ruby
target_compile_options(native-lib PRIVATE
    -Wall
    -Wextra
    -Werror          # 警告即错误
    $<$<CONFIG:Release>:-Os>  # Release下优化体积
    $<$<CONFIG:Debug>:-O0 -g> # Debug下无优化，带调试符号
)
```

注意：NDK自带的工具链文件已经设置了一些默认标志（如目标API级别对应的-march、-target等），通过target\_compile\_options添加的选项会追加到这些默认标志之后，因此可以覆盖或补充，但一般不会覆盖系统必要选项，若要移除某个默认标志（例如NDK默认添加的某个选项），可以使用生成器表达式配合SHELL: 前缀或通过修改CMAKE\_CXX\_FLAGS变量，但更推荐在极少数情况下谨慎操作，或直接通过Gradle的cppFlags控制。

三、编译选项的传播

选项同样遵循PRIVATE/PUBLIC/INTERFACE传播规则：

```apache
# mylib 使用 -Wall，使用者不继承
target_compile_options(mylib PRIVATE -Wall)
# header-only库强制使用者以-std=c++17编译
add_library(header_utils INTERFACE)
target_compile_options(header_utils INTERFACE -std=c++17)
```

四、技术原理

target\_compile\_options操作的是目标的COMPILE\_OPTIONS和INTERFACE\_COMPILE\_OPTIONS属性，最终附加到编译命令中，与target\_compile\_definitions一样，它属于目标的“使用要求”系统，确保依赖者能自动继承必要的选项，旧式CMAKE\_CXX\_FLAGS全局变量应尽量避免，因为它无法区分目标，且会导致所有目标的编译选项混杂，不易维护。

### 3.3、如何设置C++标准？CMAKE\_CXX\_STANDARD与target\_compile\_features如何选择？

一、设置C++标准主要有三种方式，它们各有侧重

方式一：设置全局变量

```swift
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)   # 若编译器不支持则报错
set(CMAKE_CXX_EXTENSIONS OFF)         # 禁用GNU扩展
```

作用于整个项目及子目录中所有 C++目标，简单粗暴，但无法为不同目标指定不同标准。

方式二：为目标设置属性

```
set_target_properties(mylib PROPERTIES
    CXX_STANDARD 17
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)
```

比全局变量更精确，可为每个库量身定制。

方式三：使用target\_compile\_features（推荐）

```apache
target_compile_features(mylib PUBLIC cxx_std_17)
# 或者精细指定特性，如cxx_range_for, cxx_auto_type等
```

1、这是现代CMake推崇的做法，cxx\_std\_17是一个元特性，要求编译器支持C++17，如果编译器版本不够，CMake会报错，如果编译器默认标准低于C++17，它会自动添加-std=c++17（或等效标志）。

2、传播性：通过PUBLIC，任何使用mylib的目标都会自动要求C++17编译，这保证了API兼容性（比如头文件中使用了C++17特性）。

3、细粒度特性：也可以指定具体特性如cxx\_lambdas、cxx\_constexpr等，但通常使用cxx\_std\_XX更简洁。

二、Android NDK中的选择

1、NDK使用LLVM/Clang，支持较新的C++标准，推荐使用target\_compile\_features并声明cxx\_std\_17或cxx\_std\_20，让构建系统自动处理编译器标志。

2、注意：NDK的默认C++标准库是libc++，某些C++20特性可能需要较新的NDK版本（如NDK r25+对std::format的支持），若使用ANDROID\_STL=c++\_shared，需要确保最低API级别满足库的要求（例如libc++\_shared.so随API级别动态链接），但CMake的target\_compile\_features不直接处理STL版本，通常需要配合Gradle参数或target\_link\_libraries链接合适的STL。

### 3.4、怎样添加链接器标志？target\_link\_options和LINK\_FLAGS属性的应用场景有何不同？

一、target\_link\_options（CMake 3.13+）

1、为目标添加链接阶段专用的选项，如-Wl,--gc-sections、-Wl,-z,relro、-Wl,--build-id=sha1等。

2、也支持PRIVATE/PUBLIC/INTERFACE传播语义。

3、示例：

```css
target_link_options(mylib PRIVATE -Wl,--gc-sections)
```

它会附加到链接命令的尾部（或合适位置）。

二、LINK\_FLAGS属性

是通过set\_target\_properties或set\_property设置的旧式目标属性，例如：

```javascript
set_target_properties(mylib PROPERTIES LINK_FLAGS "-Wl,--build-id=sha1")
```

缺点：不能利用PRIVATE/PUBLIC/INTERFACE进行传播控制，设置时需注意不能覆盖其他可能已有的标志（如果用set\_property直接覆盖整个属性值），通常需要配合get\_target\_property先读取再拼接，比较繁琐。

三、应用场景区分

1、推荐使用target\_link\_options，因为它是面向目标、支持传播的现代命令，与整体设计一致，当你的项目CMake版本 >= 3.13（NDK自带版本已满足），应优先使用。

2、某些极早期的CMake版本可能不支持target\_link\_options，此时退而使用LINK\_FLAGS，另外，如果某些标志需要作为“全局默认”而非目标特定，仍可设置CMAKE\_SHARED\_LINKER\_FLAGS等全局变量，但优先级低于目标属性。

四、NDK相关实例

链接器优化体积和安全性：

```python
target_link_options(native-lib PRIVATE
    -Wl,--gc-sections          # 去掉未使用代码段
    -Wl,--strip-all            # 剥离符号（也可用Gradle控制）
    -Wl,-z,relro -Wl,-z,now    # 完全RELRO安全措施
)
```

注意，NDK工具链默认已启用部分安全选项（如NX bit、PIE），这些额外设置通常用于加固，是否需要-Wl,--strip-all应谨慎，因为可能影响调试，通常交给Gradle打包步骤处理。

### 3.5、如何理解CMake中PUBLIC、PRIVATE、INTERFACE在include路径、编译定义和链接库上的传播规则？

这三个关键字是CMake目标“使用要求（Usage Requirements）”体系的核心，决定了某个构建特性（头文件路径、预处理器宏、编译选项、链接库等）如何沿着依赖链传播，它们的使用规则在所有支持它们的命令（target\_include\_directories、target\_compile\_definitions、target\_compile\_options、target\_link\_libraries、target\_sources（部分））中完全一致。

![图片](assets/60-android-ndk-cmake-wanquanshizhanshouce-yiwangd/08-100002754.png)

一、系统化的传播模型

假设库B依赖于库A（target\_link\_libraries(B PRIVATE A)或PUBLIC视情况），则A的使用要求会按如下方式传播：

A的PRIVATE要求：永远不传播给B（仅A内部使用）。

A的INTERFACE要求：传播给B的INTERFACE使用要求（即B的使用者会间接继承这些要求，但B自身也受其影响，因为B链接了A）。

A的PUBLIC要求：既作用于A自身，又作为INTERFACE要求传播给B。

更具体地，若B使用PRIVATE链接A，则B自身会获得A的INTERFACE和PUBLIC部分（用于编译B的源文件），但B的依赖者（链接B的C）不会再看到A的这些要求，若B使用PUBLIC链接A，则A的INTERFACE要求会进一步穿透B传递给链接B的下游目标C。

二、示例图示

```makefile
A:  INTERFACE include/  (A是header-only)
    PRIVATE   debug_macros
B:  PUBLIC include/       (B有自己的公共头文件)
    PRIVATE  internal_impl
C:  链接B (PUBLIC或PRIVATE? 影响A的穿透)
```

若B用PUBLIC链接A，则C在链接B时会自动获得A的INTERFACE include路径。

若B用PRIVATE链接A，则C只会获得B自身的PUBLIC部分，不会看到A的头文件，因为A是B的私有实现细节。

三、为什么这很重要

在NDK项目中，良好的传播控制可以：

1、避免符号污染：内部使用的宏不会意外泄露到使用者代码中引发冲突。

2、精确控制头文件可见性：防止下游代码直接包含实现内部头文件。

3、减少不必要的重编译：如果内部依赖的头文件变化，只有直接依赖的库会重编，而非整个项目。

4、简化链接命令：使用者无需重复声明已经由库传递来的系统库依赖（如log、android）。

### 3.6、可以为单个源文件设置特别的编译选项吗？set\_source\_files\_properties该怎么用？

完全可以， 有时我们需要对某个特定的.c或.cpp文件施以特殊的编译标志，而其他文件仍使用目标默认选项，这在处理性能关键代码、兼容性文件或第三方代码时非常实用。

一、方法：set\_source\_files\_properties

```bash
set_source_files_properties(
    src/critical_loop.cpp
    PROPERTIES COMPILE_FLAGS "-O3 -ffast-math"
)
```

这个命令为指定的源文件设置属性COMPILE\_FLAGS，在编译该文件时，这些标志会追加到目标级别的编译选项之后（因此优先级更高或作为补充），也可以在属性中包含生成器表达式，以实现构建类型相关：

```makefile
set_source_files_properties(
    debug_helper.cpp
    PROPERTIES COMPILE_FLAGS "$<$<CONFIG:Debug>:-DDEEP_DEBUG>"
)
```

更现代的面向目标方式：target\_sources结合COMPILE\_OPTIONS，CMake 3.11+允许使用target\_sources带INTERFACE/PUBLIC/PRIVATE为每个源文件单独指定选项（通过FILE\_SET），但语法较复杂，对于简单的单文件标志修改，set\_source\_files\_properties仍然是直接且惯用的方法。

二、NDK应用场景

2.1、NEON优化文件：某个.cpp文件需要启用NEON内联函数，为它添加特定标志：

```javascript
set_source_files_properties(
     neon_impl.cpp
     PROPERTIES COMPILE_FLAGS "-mfpu=neon"
)
```

注意，NDK工具链默认已为arm64-v8a和armeabi-v7a启用NEON（对于v7a可能还需-mfloat-abi=softfp），但显式添加可确保该文件获得增强指令集，更好的方式是直接用target\_compile\_options针对整个支持NEON的目标，或者针对该源文件设置。

2.2、禁用特定文件的警告：第三方代码产生大量警告，希望单独关闭：

```bash
set_source_files_properties(
     third_party/old_parser.c
     PROPERTIES COMPILE_FLAGS "-Wno-everything"
)
```

2.3、为特定文件启用不同语言标准：例如某个文件需要C11而项目默认C99，可设置-std=c11。

三、技术原理

CMake在生成编译规则时，会为每个源文件生成一条编译命令，该命令的选项由三部分拼接而成：全局和目录级编译标志 → 目标级别的COMPILE\_OPTIONS和COMPILE\_DEFINITIONS → 源文件级别的COMPILE\_FLAGS属性，COMPILE\_FLAGS是字符串属性，CMake简单附加，不做任何替换或去重，因此使用时要小心避免冲突标志，并注意标志的正确顺序（后面的可能覆盖前面的，但具体取决于编译器行为）。

## 四、Android NDK专项集成

### 4.1、如何通过find\_library找到NDK自带的系统库（如log、z、android）并链接？

Android NDK提供了一组仅包含头文件和导出符号的系统库（也称稳定原生API库），这些库不以独立文件形式分发，而是集成在NDK的工具链sysroot内，要使用它们，不能像常规第三方库那样通过路径指定，而应使用CMake内置的find\_library命令。

一、典型用法

```perl
find_library(log-lib log)   # 查找名为liblog.so的系统库，结果存入log-lib变量
target_link_libraries(native-lib PRIVATE ${log-lib})
```

二、技术原理

find\_library(<VAR> name)会在CMake配置阶段，根据当前工具链文件（android.toolchain.cmake）设置的搜索路径，查找库文件，对于NDK，搜索路径包含每个ABI对应的系统库目录，例如：

```bash
<NDK>/platforms/android-<api>/arch-<arch>/usr/lib/
```

找到的库会被解析为绝对路径（如<NDK>/.../liblog.so），并存到变量VAR中，后续target\_link\_libraries将使用该路径。

NDK自带的稳定库有很多，常用的包括：

```bash
log：Logcat输出（__android_log_print）
android：Android原生API（如AConfiguration、ASensorManager）
z：zlib压缩
dl：动态链接器函数（dlopen等，一般已隐式链接）
GLESv2、EGL、vulkan：图形API
OpenSLES、mediandk：音频和媒体
jnigraphics：Bitmap操作
```

三、注意事项

1、不能尝试find\_library查找不存在的库，对于像libc、libm、libdl这类基础C库，Android NDK会自动链接，无需手动指定，尽管显式链接也不会出错。

2、使用${log-lib}时注意作用域，如果多个目标都需要，可在每个目标上分别链接，或将变量定义在父作用域共享。

3、除了find\_library，旧式写法直接在target\_link\_libraries中使用-llog也能工作，但不具备跨平台可移植性，且跳过CMake的依赖检查，因此不推荐。

4.2、如何选择C++标准库？ANDROID\_STL有哪几种取值？如何在CMake里设置？

Android NDK支持多种C++标准库实现，通过ANDROID\_STL变量控制，该变量的取值决定了链接时使用哪个STL动态或静态库，以及编译时的标准头文件路径。

一、五种取值及含义

![图片](assets/60-android-ndk-cmake-wanquanshizhanshouce-yiwangd/09-100002757.png)

二、在CMake中设置的方式

有三种方式，按优先级从高到低排列：

2.1、Gradle的arguments（最外层控制）

```javascript
android {
    defaultConfig {
        externalNativeBuild {
            cmake {
                arguments "-DANDROID_STL=c++_shared"
            }
        }
    }
}
```

此方式会直接传递给CMake命令行的-DANDROID\_STL=c++\_shared，覆盖其他方式。

2.2、CMakeLists.txt中的set(ANDROID\_STL ...)（在project()之前或工具链加载前）

set(ANDROID\_STL c++\_shared CACHE STRING "")

注意必须设置为CACHE变量，因为工具链文件会读取缓存值，若仅设置为普通变量，可能不生效。

2.3、CMake工具链文件自动设置默认值

若未明确指定，android.toolchain.cmake默认选择c++\_shared（NDK r23+的默认），因此多数情况无需操心。

三、影响与原理

1、ANDROID\_STL决定了编译时的-stdlib=libc++或-stdlib=libstdc++标志（仅对Clang），以及链接时的默认库。

2、若使用c++\_shared，CMake会自动将libc++\_shared.so加入链接依赖，并且Gradle打包时会将其放入APK的lib/<ABI>/，若多个模块都使用c++\_shared，只需打包一份，这是官方推荐的做法。

3、当需要兼容性时，如同时使用多个带有C++接口的预编译库，且它们都基于c++\_shared，那么你的库也必须使用c++\_shared以避免ODR（单一定义规则）问题，若它们使用静态STL，为避免冲突，最好也统一为c++\_static，但此时各库间传递STL对象（如std::string）可能不安全，需谨慎评估。

### 4.3、构建时如何指定最小SDK版本？ANDROID\_PLATFORM变量会影响什么？

ANDROID\_PLATFORM是CMake变量，用于指定要构建的目标Android API级别（如android-24），该设置相当于指定了头文件和链接时所使用的系统API版本。

一、设置方法

1、通过Gradle：arguments "-DANDROID\_PLATFORM=android-24"，与minSdkVersion最好保持一致。

2、直接在CMakeLists.txt中设置：set(ANDROID\_PLATFORM android-24 CACHE STRING "")（必须在project()之前或通过CACHE设置，以确保工具链文件读取时已存在）。

二、影响范围

2.1、系统头文件可见性

NDK会根据ANDROID\_PLATFORM决定编译时能够使用哪些API声明，如果代码中调用了某个API且在<api-level>标头中有\_\_INTRODUCED\_IN(XX)宏，那么当ANDROID\_PLATFORM低于该版本时，相应函数声明可能被隐藏（或标记为不可用），触发编译错误或警告。

2.2、链接时的系统stub库版本

工具链会将--sysroot指向<NDK>/platforms/android-<api>/arch-<abi>/，其中liblog.so等stub库只提供指定API级别的符号，链接时若缺少高版本符号，会引发未定义引用错误。

2.3、与minSdkVersion的关系

ANDROID\_PLATFORM仅影响编译和链接阶段，而minSdkVersion（在 build.gradle 中）决定最终APK可运行的最低Android版本，通常应保持两者一致，若CMake中设置的值高于minSdkVersion，代码可能会不小心调用不兼容的低版本API，但编译不会阻止，因为在高于该值的平台上编译通过，最终在低版本设备上运行时会因缺少符号而崩溃，反之，若设置得比minSdkVersion低，则可能限制了可使用的新API。

2.4、默认值

如果不显式指定，Android Gradle插件会使用minSdkVersion作为ANDROID\_PLATFORM，这是最安全的策略，因此，通常无需手动设置，除非需要为编译期提供比最低版本更高的API头文件（例如使用\_\_builtin\_available进行运行时检测）。

### 4.4、CMake变量ANDROID\_ABI、ANDROID\_NDK、ANDROID\_TOOLCHAIN从哪里来？如何在脚本中利用它们？

这些变量是由NDK自带的CMake工具链文件（android.toolchain.cmake）在配置阶段自动定义的，开发者可以在CMakeLists.txt中直接使用它们来编写与架构或NDK路径相关的条件逻辑。

一、变量来源与值

ANDROID\_ABI：目标ABI，由Gradle根据构建变体传入。常见值：arm64-v8a、armeabi-v7a、x86\_64、x86，工具链文件通过-DANDROID\_ABI=... 接收并缓存。

```objectivec
ANDROID_NDK：指向NDK根目录的绝对路径。通常由Android Gradle插件自动检测ndk.dir或SDK中的NDK位置，并传给CMake，可以在脚本中用来寻找NDK内的工具或头文件。
ANDROID_TOOLCHAIN：指Clang工具链的路径，如<NDK>/toolchains/llvm/prebuilt/<host-tag>，该变量已在较新NDK中被弃用，通常不需要直接引用，编译器通过CMake的CMAKE_C_COMPILER等自动设定。
ANDROID_PLATFORM：如前述，表示 API级别（如 android-24）。
ANDROID_STL：C++ 标准库类型，默认或手动设置。
ANDROID_ARM_MODE、ANDROID_ARM_NEON等：armeabi-v7a特定的控制变量。
ANDROID_CPP_FEATURES：已废弃，不推荐使用，改为用target_compile_options或Gradle控制异常和RTTI。
```

二、在脚本中的利用

```bash
message(STATUS "Building for ${ANDROID_ABI} with API ${ANDROID_PLATFORM}")
# 根据ABI选择不同的预编译库路径
if(ANDROID_ABI STREQUAL "arm64-v8a")
    set(ext_lib_path ${CMAKE_SOURCE_DIR}/libs/arm64-v8a/libfoo.so)
elseif(ANDROID_ABI STREQUAL "armeabi-v7a")
    set(ext_lib_path ${CMAKE_SOURCE_DIR}/libs/armeabi-v7a/libfoo.so)
# ...
endif()
# 使用NDK内的辅助工具脚本
set(NDK_SCRIPT "${ANDROID_NDK}/build/tools/make_standalone_toolchain.py")  # 示例，虽已废弃，但思路相同
```

注意：这些变量仅在Android CMake构建时被定义，如果在桌面或普通Linux构建中打开同一个CMakeLists.txt，它们将不存在，因此需要用if(DEFINED ANDROID\_ABI)进行防护。

### 4.5、如何为不同的Android ABI编写不同的编译逻辑？if(ANDROID\_ABI STREQUAL "arm64-v8a") 可靠吗？

完全可靠，这也是推荐做法， ANDROID\_ABI在CMake配置阶段由工具链文件设置为确定的字符串值，稳定性高，可以利用该变量编写条件逻辑，为不同架构设置专属的源文件、编译标志或链接选项。

一、典型模式

```php
if(ANDROID_ABI STREQUAL "armeabi-v7a")
    # armeabi-v7a 专用
    target_compile_options(mylib PRIVATE -mfloat-abi=softfp -mfpu=neon)
    target_sources(mylib PRIVATE armeabi_v7a_stubs.c)
elseif(ANDROID_ABI STREQUAL "arm64-v8a")
    # arm64-v8a 通常已启用 NEON，无需额外标志
    target_compile_definitions(mylib PRIVATE ARM64=1)
elseif(ANDROID_ABI STREQUAL "x86_64")
    target_compile_options(mylib PRIVATE -msse4.2)
endif()
```

高级用法：利用生成器表达式

如果希望针对不同ABI设置不同的宏，也可以在target\_compile\_definitions中使用生成器表达式，但ABI不是构建类型，无法直接使用$<CONFIG:...>，需借助CMake变量在配置时解析，若确实需要，可结合条件语句和目标属性。

二、注意事项

1、当使用file(GLOB)收集源文件时，如果需要按ABI区分，最好手动列出或使用条件变量。

2、多ABI构建时，Android Gradle会分别调用CMake配置和生成步骤，每个ABI都有独立的构建目录和缓存，因此这些条件只在当次配置中执行，互不干扰。

3、除了ANDROID\_ABI，还可利用CMAKE\_SIZEOF\_VOID\_P、CMAKE\_SYSTEM\_PROCESSOR等平台变量，但ANDROID\_ABI最直观。

### 4.6、启用RTTI和C++异常的命令是什么？对NDK构建有何影响？

RTTI（运行时类型识别）和C++异常在NDK构建中默认是关闭的，因为它们在移动端会增加库体积和运行时开销，如果需要启用，必须显式配置。

一、启用方法

1.1、通过Gradle的cppFlags或arguments

```nginx
cmake {
    cppFlags "-frtti -fexceptions"
}
```

或

```javascript
arguments "-DANDROID_CPP_FEATURES=rtti exceptions"
```

（注意：ANDROID\_CPP\_FEATURES是较老式的做法，直接添加编译标志更现代）。

1.2、在CMakeLists.txt中使用target\_compile\_options

```
target_compile_options(mylib PRIVATE -frtti -fexceptions)
```

这要求目标源文件是C++并且已启用相应标准。

二、对构建的影响

体积增大：RTTI和异常处理需要额外的元数据（如类型信息表、异常表），会使.so文件变大，对于对体积敏感的应用，应仅在需要它们的模块中启用，避免全局开启。

兼容性：如果链接的预编译库使用了异常，而你的代码未启用，可能导致链接错误。此时双方必须一致。

性能：异常机制正常执行时无额外开销（零代价异常模型），但抛出和捕获异常时性能代价极高，Android平台代码中若大量使用异常可能造成卡顿，须谨慎设计。

与STL的关系：使用c++\_shared或c++\_static时，libc++已包含异常支持，但编译器需要-fexceptions才会生成异常处理代码，RTTI同理，部分NDK系统库（如log）不依赖它们，即使未开启也不会出错。

三、最佳实践

1、在库的公开头文件中谨慎抛出异常，因为可能被没有开启异常的使用者调用，导致未定义行为（通常崩溃）。

2、可以在模块的CMake脚本中针对特定目标添加标志，并利用PRIVATE防止传播给使用者。

### 4.7、使用NativeActivity或android\_native\_app\_glue时，CMake需要怎样配置？

NativeActivity允许完全用C/C++编写Activity生命周期代码，其实现基于android\_native\_app\_glue静态库（或直接包含的源文件），需要正确链接和包含头文件。

一、基本CMake配置

```bash
add_library(native-activity SHARED main.c)
# 找到 NDK 提供的 android 和 log 库
find_library(android-lib android)
find_library(log-lib log)
# 链接必需的系统库
target_link_libraries(native-activity
    PRIVATE
    ${android-lib}
    ${log-lib}
)
```

对于C++项目，可类似处理。

二、集成android\_native\_app\_glue

android\_native\_app\_glue是NDK提供的一个瘦静态库，负责事件循环和struct android\_app状态的维护，传统上需要手动编译android\_native\_app\_glue.c并链接，但新版本NDK已将其作为预构建库提供，可通过CMake直接导入。

方法一：导入预构建的android\_native\_app\_glue库（NDK r19+推荐）

```bash
find_library(android-glue android_native_app_glue)
# 或者直接使用Imported目标（如果NDK的CMake包定义了）
# 当前NDK中可以使用:
target_link_libraries(native-activity
    PRIVATE
    android
    log
    android_native_app_glue
)
```

注意：NDK的CMake包（find\_package(Android)）会自动导出一些库目标，但android\_native\_app\_glue作为静态库，在新版本中可以直接通过find\_library找到（名称就是android\_native\_app\_glue），在CMake脚本中可写为：

```bash
find_library(glue-lib android_native_app_glue)
target_link_libraries(native-activity PRIVATE ${glue-lib} android log)
```

方法二：直接编译glue源码（兼容旧方法）

将

```bash
${ANDROID_NDK}/sources/android/native_app_glue/android_native_a
```

pp\_glue.c复制到项目或直接引用：

```bash
add_library(native_app_glue STATIC
    ${ANDROID_NDK}/sources/android/native_app_glue/android_native_app_glue.c
)
target_include_directories(native_app_glue PUBLIC
    ${ANDROID_NDK}/sources/android/native_app_glue
)
target_link_libraries(native-activity PRIVATE native_app_glue android log)
```

三、注意事项

1、NativeActivity的入口点是android\_main()，而不是main()，android\_native\_app\_glue的实现会设置事件循环并调用该函数。

2、打包时，需在AndroidManifest.xml中声明NativeActivity，并确保原生库名称匹配。

3、如果使用android\_native\_app\_glue，不要忘记链接log和android库，因为glue内部使用了它们。

4、如果目标是.so而不是可执行文件，add\_library(SHARED ...) 完全正确，Android加载该原生库并直接从库中查找android\_main符号。

### 4.8、如何设置<uses-native-library>所需的高版本NDK特性（如libvulkan的链接方式）？

在较新的Android版本（API 24+）中，某些原生系统库（如Vulkan）是作为共享库存在于设备上，但它们可能未被列入默认链接的NDK stub库列表，或者需要通过清单中的<uses-native-library>标记，才能在运行时访问，从NDK的角度看，链接这类库需要注意两点：编译期的头文件与stub链接，以及运行时的可用性声明。

一、libvulkan.so的链接

Vulkan API从Android 7.0 (API 24)开始引入，NDK提供了libvulkan.so的stub，可以像其他系统库一样链接：

```apache
find_library(vulkan-lib vulkan)
target_link_libraries(myapp PRIVATE ${vulkan-lib})
```

1、这种方式编译和链接都能通过，且不需要在清单中特别声明，因为libvulkan.so在API 24及以上设备上存在，但对API < 24的设备，运行时会加载失败，因此应在AndroidManifest.xml中通过<uses-sdk android:minSdkVersion="24" />或使用<uses-native-library android:name="libvulkan.so" android:required="false" /> 结合运行时检测。

2、从Android 12 (API 31)开始，Google引入了<uses-native-library>元素，用于声明对某些原生共享库的依赖，这些库可能不被平台默认导出给应用，对于像libvulkan.so，在更早版本中已存在且可访问，因此不是强制要求，但为了更清晰的依赖说明和潜在的新限制，可以添加：<uses-native-library android:name="libvulkan.so" android:required="true" />

3、这要求应用明确声明使用该原生库，否则在API 31+设备上运行时，系统可能限制对其符号的访问（取决于库的类别）。

二、高版本NDK特性：链接器命名空间和访问控制

Android 12引入了更严格的原生库访问控制（通过<uses-native-library>和<uses-native-library>白名单），一些NDK库，如libbinder\_ndk、libneuralnetworks、libmediandk等，在最新的SDK中可能被标记为“需要声明才能使用”，对于这类库，如果仅通过find\_library链接，而不在AndroidManifest.xml中声明，应用程序在加载时可能会因为链接器命名空间限制而无法找到库，导致UnsatisfiedLinkError。

三、如何正确配置

3.1、确定库是否需要<uses-native-library>声明

查阅Google的“原生API列表”和对应API级别的文档，通常，较新的NDK API（如libneuralnetworks.so）在API 30+需要声明。

3.2、CMake链接保持不变：

```apache
find_library(nn-lib neuralnetworks)
target_link_libraries(myapp PRIVATE ${nn-lib})
```

3.3、在AndroidManifest.xml中加入

```xml
<application>
    <uses-native-library android:name="libneuralnetworks.so" android:required="false" />
</application>
```

required="false" 表示库不存在时应用仍能运行，适合可选功能并需在代码里做运行时检查。

3.4、兼容旧版本：<uses-native-library>是API 31引入的清单元素，在较低平台上会被忽略，因此加上它不会破坏对旧版本的兼容性，只要同时保持合理的minSdkVersion和运行时检查。

四、技术原理

Android动态链接器linker在加载原生库时，会根据应用的/system/etc/public.libraries.txt等配置文件决定哪些系统库是公开可访问的，从Android 12开始，<uses-native-library>提供了一种应用级别的声明机制，让linker授予应用对特定库的访问权限，如果没有声明，即使.so存在于设备上，dlopen或System.loadLibrary也可能失败，CMake的编译和链接阶段不受此限制，因为NDK stub库总是可用的。

五、调试、优化与多ABI构建

### 5.1、CMAKE\_BUILD\_TYPE在NDK构建中起什么作用？怎样区分Debug和Release配置？

一、作用

CMAKE\_BUILD\_TYPE是一个CMake变量，用于指定构建类型，它决定了编译器优化级别、调试信息生成、断言等默认标志，在Android NDK构建中，Android Gradle插件会自动为Debug和Release构建类型设置对应的CMAKE\_BUILD\_TYPE：

1、对于Debug变体，Gradle传递-DCMAKE\_BUILD\_TYPE=Debug

2、对于Release变体，Gradle传递-DCMAKE\_BUILD\_TYPE=Release

该变量会影响CMake内部的默认编译标志变量（如CMAKE\_C\_FLAGS\_DEBUG、CMAKE\_CXX\_FLAGS\_RELEASE等），这些变量通常包含：

```css
Debug：-O0 -g（无优化，包含调试信息）
Release：-O3 -DNDEBUG（最高优化，定义NDEBUG关闭断言）
```

然而，在NDK工具链中，这些内置标志会被android.toolchain.cmake部分覆盖或调整，例如优化级别可能会受ANDROID\_OPTIMIZATION等其他变量影响，但整体框架保持不变。

二、在CMake脚本中区分Debug和Release

可以利用生成器表达式或条件判断来为不同构建类型设置不同的编译选项、宏或链接库。

```ruby
# 使用生成器表达式（推荐）
target_compile_options(mylib PRIVATE
    $<$<CONFIG:Debug>:-O0 -g -DDEBUG>
    $<$<CONFIG:Release>:-O2 -DNDEBUG>
)
# 或者通过条件判断（配置阶段确定）
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_definitions(mylib PRIVATE ENABLE_ASSERTS)
endif()
```

三、技术原理

1、CMAKE\_BUILD\_TYPE是单配置生成器（如Makefiles、Ninja）的专属概念，对于多配置生成器（如Xcode、Visual Studio），应使用CMAKE\_CONFIGURATION\_TYPES和$<CONFIG:...>，Android NDK构建默认使用Ninja，属于单配置，因此CMAKE\_BUILD\_TYPE有效。

2、Gradle在触发CMake时，会根据当前构建变体自动映射并传递该变量，这意味着你无需在build.gradle中手动设置它，除非想为特定flavor强制覆盖。

3、若在build.gradle的arguments中手动设置了-DCMAKE\_BUILD\_TYPE=Release，它会覆盖Gradle的默认传递值，因此要谨慎使用，通常交给Gradle管理即可。

### 5.2、如何确保生成带调试符号的库？-g选项应该加在什么地方？

一、NDK的默认行为

在Debug模式下，NDK工具链默认会添加-g选项，生成包含调试信息的.so文件，在Release模式下，默认通常为-O2或-Os且不加-g，除非另有指定。

二、手动控制调试信息

建议通过target\_compile\_options为特定目标添加调试标志：

```apache
# 为所有构建类型添加调试符号（例如用于远程调试Release版）
target_compile_options(mylib PRIVATE -g)
```

或者只在Debug下添加（利用生成器表达式）：

```ruby
target_compile_options(mylib PRIVATE $<$<CONFIG:Debug>:-g>)
```

若要确保Release构建也包含调试符号（例如用于线上崩溃分析，配合ndk-stack或addr2line），可在Release的编译选项中添加：

```ruby
target_compile_options(mylib PRIVATE $<$<CONFIG:Release>:-g>)
```

此时构建系统仍会进行优化，但会将调试信息嵌入.so中，增加体积，更常见的做法是：Release构建不带-g，而是单独保存带调试符号的原始库（通过Gradle的debugSymbolLevel控制保留符号表）。

三、更精确的控制位置

编译阶段：-g是编译器和汇编器的选项，应添加到target\_compile\_options或CMAKE\_C\_FLAGS/CMAKE\_CXX\_FLAGS中。

链接阶段：链接器通常自动保留编译时产生的调试信息，但如果需要生成独立的调试信息文件（如.dwp），需用-gsplit-dwarf等选项。

不要依赖全局变量污染：直接在目标层面添加，避免影响其他库。

四、NDK构建后符号剥离

Android Gradle插件在打包APK时，默认会对Release构建进行符号剥离（strip），以减少体积，剥离后的调试信息会被丢弃，如果想保留未被剥离的库，可以在build.gradle中设置：

```nginx
android {
    buildTypes {
        release {
            ndk {
                debugSymbolLevel 'FULL' // 或 'SYMBOL_TABLE'
            }
        }
    }
}
```

这样Gradle会保留未strip的.so到特定目录，但若你没有在编译时加入-g，即使保留也无法获得调试信息，所以编译期的-g是基础。

### 5.3、如何输出compile\_commands.json供IDE或静态分析工具使用？

compile\_commands.json是一个JSON格式的编译数据库，记录了每个源文件的完整编译命令，常用于clangd、ccls、CodeChecker等工具提供代码补全、静态分析，CMake原生支持生成该文件。

一、启用方法

在调用CMake时添加以下变量设置：

```apache
cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON <source-dir>
```

或者在CMakeLists.txt中全局设置：

```swift
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

当该变量为ON时，CMake在生成阶段（Generate step）结束后，会在构建目录（binary directory）的根目录下生成compile\_commands.json文件。

二、Android NDK构建中的注意事项

构建目录位置：Android Gradle插件为每个构建变体和ABI创建单独的构建目录，例如：

```swift
app/.cxx/cmake/debug/arm64-v8a/
```

当你在CMakeLists.txt中设置CMAKE\_EXPORT\_COMPILE\_COMMANDS=ON后，会在该目录下生成compile\_commands.json，对于多个ABI，每个ABI目录下都会有一个。

与IDE的集成：通常IDE（如VS Code的CMake Tools插件、CLion）会期望compile\_commands.json位于项目根目录或构建目录，你可以通过软链接或拷贝方式，将具体ABI的文件链接到源码根目录，以便工具找到，例如：

```bash
ln -s app/.cxx/cmake/debug/arm64-v8a/compile_commands.json compile_commands.json
```

无需修改build.gradle：只要CMake变量生效，文件就会自动生成，可以在build.gradle的arguments中传递：

```javascript
arguments "-DCMAKE_EXPORT_COMPILE_COMMANDS=ON"
```

这样每次Gradle同步或构建时都会生成。

三、技术原理

CMAKE\_EXPORT\_COMPILE\_COMMANDS指示CMake在生成构建系统（如Ninja）后，额外输出一个编译数据库，该数据库由CMake内部收集的所有目标的编译规则聚合而成，对于Ninja生成器，它会解析Ninja规则，对于Makefile，解析相应的规则，最终生成标准格式的JSON，无需依赖外部工具。

### 5.4、怎样打开LTO（链接时优化）或ThinLTO？需要NDK什么版本？

一、LTO/ThinLTO简介

链接时优化（Link Time Optimization）允许编译器在链接阶段看到整个程序的中间表示，进行跨模块的内联、死代码消除等优化，能有效减小体积并提升性能，ThinLTO是LTO的可扩展变体，通过并行化设计减少全LTO的高内存和时间开销。

二、在CMake中启用LTO

CMake提供了统一的方式来启用IPO（Interprocedural Optimization，LTO是其中一种）：

```apache
# 方式一：通过全局变量（对所有目标生效）
set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)
# 方式二：为目标属性设置（推荐）
set_target_properties(mylib PROPERTIES INTERPROCEDURAL_OPTIMIZATION ON)
```

当启用时，CMake会自动为编译和链接添加相应的标志，对于Clang/LLVM，这通常是-flto或-flto=thin。

三、选择ThinLTO还是Full LTO

Full LTO：编译时生成LLVM位码，链接时对整个程序进行优化，非常耗内存和耗时。

ThinLTO：编译时生成包含摘要的位码，链接时并行优化，伸缩性好，Android推荐使用。

若要让CMake使用ThinLTO，可额外设置链接选项：

```
target_link_options(mylib PRIVATE -flto=thin)
target_compile_options(mylib PRIVATE -flto=thin)
```

但在较新版本的NDK（r23+）中，设置INTERPROCEDURAL\_OPTIMIZATION属性后，工具链可能默认启用ThinLTO，具体取决于CMake版本和NDK工具链的集成，安全起见，可同时设置ThinLTO标志。

四、NDK版本要求

1、LTO支持需要NDK r14及以上（Clang编译器支持），但早期的LTO在Android上可能存在bug。

2、ThinLTO需要NDK r19及以上（当时Clang的ThinLTO开始稳定），从NDK r21开始，Google官方推荐使用ThinLTO。

3、启用LTO后，需要注意：

3.1、链接时间显著增加，Release构建可使用，Debug构建不宜开启。

3.2、某些LTO优化可能引入兼容性问题，尤其是使用了\_\_attribute\_\_((visibility(...)))或自定义链接脚本时，需充分测试。

3.3、如果项目使用了-fno-rtti或异常，LTO可能会因类型信息缺失而警告或出错，可酌情调整。

五、完整示例

```apache
if(CMAKE_BUILD_TYPE STREQUAL "Release")
    set_target_properties(mylib PROPERTIES INTERPROCEDURAL_OPTIMIZATION ON)
    target_compile_options(mylib PRIVATE -flto=thin)
    target_link_options(mylib PRIVATE -flto=thin)
endif()
```

通过条件只对Release开启，避免影响调试效率。

### 5.5、如何启用NEON优化？怎样为特定.c/.cpp文件添加-mfpu=neon这类编译标志？

一、NEON与ABI的关系

arm64-v8a：NEON是指令集的强制性部分，无需任何额外标志即可使用NEON内联函数和自动向量化，编译器默认已启用NEON支持。

armeabi-v7a：NEON是可选扩展，NDK构建此ABI时，默认不保证硬件支持NEON（因为存在不支持NEON的旧设备），要使用NEON，必须显式启用，且应用需确保只在支持NEON的设备上调用相关代码（通常通过CPU特性检测）。

二、全局启用NEON（针对armeabi-v7a目标）

CMake提供了一个NDK专用变量ANDROID\_ARM\_NEON，可以设置为ON：

set(ANDROID\_ARM\_NEON ON)

这等价于为所有C/C++源文件添加-mfpu=neon -mfloat-abi=softfp等标志，并确保链接NEON兼容的库，该变量应在project()之前或通过CACHE设置，也可以直接添加编译选项：

```makefile
if(ANDROID_ABI STREQUAL "armeabi-v7a")
    target_compile_options(mylib PRIVATE -mfpu=neon -mfloat-abi=softfp)
endif()
```

三、为特定文件启用NEON优化

有时只需要部分文件（如包含NEON内联函数的.c/.cpp）进行NEON编译，其余文件保持兼容性，使用set\_source\_files\_properties：

```bash
# 仅为 neon_funcs.cpp 添加 NEON 标志
set_source_files_properties(
    src/neon_funcs.cpp
    PROPERTIES COMPILE_FLAGS "-mfpu=neon -mfloat-abi=softfp"
)
```

如果该文件仅在armeabi-v7a下编译，最好配合条件：

```bash
if(ANDROID_ABI STREQUAL "armeabi-v7a")
    set_source_files_properties(src/neon_funcs.cpp PROPERTIES COMPILE_FLAGS "-mfpu=neon")
endif()
```

四、技术原理和最佳实践

1、编译器根据-mfpu=neon生成NEON指令，若硬件不支持，运行时将导致SIGILL，因此，应通过android\_getCpuFeatures()检测NEON能力，并动态派发到相应的代码路径，通常会分离不同实现文件（例如func.c和func\_neon.c），在运行时选择函数指针。

2、除内联汇编和intrinsic外，编译器自动向量化也能从NEON获益，添加-ftree-vectorize和-O2以上级别可鼓励自动向量化。

3、对于arm64-v8a无需特别设置，但为确保代码质量，仍可添加-march=armv8-a+simd（但通常已默认）。

5.6、构建产物如何按ABI分开输出？LIBRARY\_OUTPUT\_DIRECTORY和CMAKE\_LIBRARY\_OUTPUT\_DIRECTORY怎么利用？

一、CMake的输出目录变量

```objectivec
CMAKE_LIBRARY_OUTPUT_DIRECTORY：全局变量，设置所有库目标的默认输出目录。
LIBRARY_OUTPUT_DIRECTORY：目标属性，覆盖全局设置，针对特定目标。
CMAKE_ARCHIVE_OUTPUT_DIRECTORY和ARCHIVE_OUTPUT_DIRECTORY：控制静态库（.a）的输出。
```

二、Android Gradle插件的覆盖行为

在Android NDK构建中，Gradle插件会通过参数或工具链文件强制覆盖这些变量，将所有.so文件输出到固定的intermediates目录，如：

```swift
app/build/intermediates/cmake/<variant>/obj/<abi>/
```

这是为了确保打包流程正确收集，因此，如果你在CMakeLists.txt中设置这些变量，可能被Gradle覆盖而无效，除非你使用自定义构建步骤。

三、按ABI分开输出的需求场景

有时需要将构建产物（如静态库或辅助工具）输出到特定位置，并且不同ABI隔离，即便最终.so位置由Gradle管理，你仍然可以通过设置这些变量影响中间文件或静态库（如预编译的 .a）的输出。

四、实现方式

利用CMake变量ANDROID\_ABI动态指定目录：

```bash
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/libs/${ANDROID_ABI})
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/libs/${ANDROID_ABI})
```

如果用于目标属性：

```bash
set_target_properties(mylib PROPERTIES
    LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/libs/${ANDROID_ABI}
)
```

这样，在构建arm64-v8a时，.so（若未被Gradle覆盖）或静态库会输出到<build>/libs/arm64-v8a/。

五、与Gradle的协作

若你确实需要最终.so也按自定义目录放置（不推荐，会破坏APK打包），可以在CMake中设置，但必须在build.gradle中禁用自动打包或通过Gradle task拷贝文件，更常见的做法是：让Gradle处理最终位置，CMake仅控制中间产物（如静态库、工具可执行文件），对于自己管理的预编译静态库，利用输出目录变量将其集中存放以便后续使用。

### 5.7、多个ABI同时构建时，如何管理不同的预编译依赖？怎样配置ANDROID\_ABI相关条件？

一、背景

Android构建系统会分别为每个ABI执行一次CMake配置和构建，每次调用都有独立的ANDROID\_ABI和构建目录，这意味着你可以在CMake脚本中依赖ANDROID\_ABI变量来区分不同架构的依赖库路径，而不会相互干扰。

二、管理不同预编译依赖的核心方法

2.1、文件路径中使用${ANDROID\_ABI}变量

将预编译库（.so或.a）按ABI子目录存放，例如：

```
prebuilt/
    arm64-v8a/
        libexternal.so
    armeabi-v7a/
        libexternal.so
    x86_64/
        libexternal.so
```

然后使用IMPORTED目标：

```bash
add_library(external SHARED IMPORTED)
set_target_properties(external PROPERTIES
    IMPORTED_LOCATION ${CMAKE_SOURCE_DIR}/prebuilt/${ANDROID_ABI}/libexternal.so
    INTERFACE_INCLUDE_DIRECTORIES ${CMAKE_SOURCE_DIR}/prebuilt/include
)
target_link_libraries(mylib PRIVATE external)
```

这样，当构建armeabi-v7a时，自动指向对应路径，这是最推荐的方法，因为一个CMake脚本适用于所有ABI，无需条件分支。

2.2、使用条件语句为不同ABI设置不同库

如果依赖库不仅路径不同，甚至库的名称、数量或属性有差异（比如某个库仅在某ABI上存在），则可以利用if(ANDROID\_ABI STREQUAL ...)分支：

```powershell
if(ANDROID_ABI STREQUAL "arm64-v8a")
    set(EXTRA_LIBS extra64)
elseif(ANDROID_ABI STREQUAL "armeabi-v7a")
    set(EXTRA_LIBS extra32)
else()
    set(EXTRA_LIBS "")
endif()
# 之后为每个extra lib建立IMPORTED目标并链接
```

2.3、针对同一库名但不同文件使用IMPORTED多配置

若同一个IMPORTED目标需要对应不同ABI的不同文件（一个目标只能有一个IMPORTED\_LOCATION属性），你不能在一个配置中根据ANDROID\_ABI动态改变同一目标的IMPORTED\_LOCATION，因为目标及其属性在配置阶段就固定了，但由于每个ABI有独立的CMake配置过程，实质上它们各自拥有独立的IMPORTED目标实例，所以上面第一种方法完全有效，不会冲突。

2.4、处理仅头文件库或静态库的ABI差异

对于静态库，同样使用IMPORTED\_LOCATION，对于header-only库，不需要ABI区分。

三、注意事项与高级技巧

如果某个预编译库只提供部分ABI，可以在CMake中检测文件是否存在，若不存在则跳过或报错：

```bash
if(NOT EXISTS ${CMAKE_SOURCE_DIR}/prebuilt/${ANDROID_ABI}/libexternal.so)
    message(FATAL_ERROR "Missing prebuilt lib for ${ANDROID_ABI}")
endif()
```

1、若需要链接的系统库因ABI而异，比如libGLESv2在64位和32位无区别，但某些平台特定库（如libshim）可能只存在于32位，可以条件链接。

2、对于通过find\_library找到的系统库，NDK本身已保证在每个ABI下提供正确的版本，无需额外区分。

3、如果你的项目同时需要构建多个ABI，并且预编译依赖数量庞大，可利用CMake的接口库（INTERFACE）来封装一组依赖，然后直接链接该接口库，降低重复代码。

四、封装ABI相关依赖

```swift
add_library(deps INTERFACE)
target_link_libraries(deps INTERFACE external)  # external已按ABI定位
if(ANDROID_ABI STREQUAL "armeabi-v7a")
    find_library(some-lib some)
    target_link_libraries(deps INTERFACE ${some-lib})
endif()
target_link_libraries(mylib PRIVATE deps)
```

这样主目标不需要关心ABI细节。

六、高级构建技巧与第三方依赖

### 6.1、如何使用find\_package查找并集成第三方库（如OpenCV、protobuf）？需要提供哪些配置文件？

一、find\_package的两种模式

Module模式：查找名为Find<PackageName>.cmake的脚本，该脚本负责定位库文件并定义变量或导入目标，通常是系统或第三方提供。

Config模式：查找名为<PackageName>Config.cmake或<lowercase-package-name>-config.cmake的文件，由库自身提供，这是现代CMake的推荐方式。

二、在Android NDK中集成第三方库的典型步骤

许多常见库（OpenCV、protobuf、OpenSSL）提供了预编译的Android版本，你需要告诉CMake从哪里寻找这些包。

以OpenCV为例，官方提供Android SDK，包含OpenCV-android-sdk/sdk/native/jni/目录，其中有OpenCVConfig.cmake。

```bash
# 设置 OpenCV 包的位置
set(OpenCV_DIR ${CMAKE_SOURCE_DIR}/third_party/OpenCV-android-sdk/sdk/native/jni)
find_package(OpenCV REQUIRED)
# 之后可以链接到目标
target_link_libraries(mylib PRIVATE ${OpenCV_LIBS})  # 或使用导入目标 opencv_java4
```

对于protobuf，通常需要交叉编译或获取预编译库，若已有预编译包提供CMake配置，同样指定protobuf\_DIR：

```swift
set(protobuf_DIR ${CMAKE_SOURCE_DIR}/third_party/protobuf/lib/cmake/protobuf)
find_package(protobuf CONFIG REQUIRED)
target_link_libraries(mylib PRIVATE protobuf::libprotobuf)
```

三、核心配置项

1、<Package>\_DIR：指向包含Config.cmake的目录，告诉CMake使用Config模式并在此路径下寻找。

2、CMAKE\_FIND\_ROOT\_PATH：在交叉编译中控制查找的根路径，Android工具链会默认将其设为NDK的sysroot，这可能导致find\_package找不到主机系统中的包，可以通过设置CMAKE\_FIND\_ROOT\_PATH或CMAKE\_FIND\_ROOT\_PATH\_MODE来调整，但更简单的是直接使用绝对路径的<Package>\_DIR。

3、REQUIRED：强制要求包存在，否则配置失败。

四、技术原理

1、find\_package内部会遍历预定义的查找路径（包括CMAKE\_PREFIX\_PATH、CMAKE\_MODULE\_PATH、<Package>\_DIR等），寻找合适的配置文件。

2、Config文件通常包含add\_library(... IMPORTED)定义的目标，这些目标已设置好所有必要的INTERFACE\_INCLUDE\_DIRECTORIES、INTERFACE\_LINK\_LIBRARIES等属性，使用者只需target\_link\_libraries即可，极大简化集成。

3、如果没有Config文件，就需要自己编写Find<Package>.cmake脚本，通过find\_library、find\_path定位头文件和库，手动创建IMPORTED目标。

五、注意事项

1、确保预编译库与你构建的ABI匹配（arm64-v8a、armeabi-v7a等），find\_package本身不做ABI区分，但包配置文件内部可能根据ANDROID\_ABI选择正确的库文件，因此应选择支持多ABI的预编译包，或手动处理。

2、如果库仅以静态库（.a）提供，需要确保编译时使用-fPIC，否则链接进.so时会失败，大多数官方Android预编译库已处理。

### 6.2、 FetchContent是什么？如何在Android NDK项目里自动下载和构建依赖？

一、FetchContent的功能与原理

FetchContent是CMake 3.11+引入的模块，用于在配置阶段下载外部依赖（源代码或二进制），并将其作为子项目直接集成到当前构建中，它替代了旧式的ExternalProject（构建阶段独立下载），使依赖与主项目的配置、编译融为一体，支持自动传递编译选项、工具链等。

二、基本用法

```php
include(FetchContent)
FetchContent_Declare(
    my_dep
    GIT_REPOSITORY https://github.com/user/mylib.git
    GIT_TAG v1.2.0
)
FetchContent_MakeAvailable(my_dep)
# 依赖的目标现在已可用，直接链接
target_link_libraries(mylib PRIVATE my_dep)
```

三、在NDK交叉编译中的关键点

FetchContent\_MakeAvailable会自动调用add\_subdirectory处理下载的源码，这意味着该源码会使用当前的CMake工具链和所有变量（包括CMAKE\_TOOLCHAIN\_FILE），因此Android交叉编译环境会被自动继承，依赖库将直接被编译为对应ABI的库，这比手动管理交叉编译方便得多。

需要注意，下载的依赖项目必须自身支持CMake构建，且最好支持交叉编译（不假设主机环境），部分库可能需要设置特定的选项来适配Android，例如禁用某些平台测试、指定正确的CMAKE\_SYSTEM\_NAME等，你可以在FetchContent\_Declare之后、MakeAvailable之前通过设置CMake变量来控制依赖的构建：

set(BUILD\_SHARED\_LIBS OFF CACHE INTERNAL "")  # 强制依赖为静态库

如果依赖项目需要额外的NDK特定配置，可以在FetchContent\_Declare中使用OVERRIDE\_FIND\_PACKAGE或CMAKE\_ARGS（ExternalProject风格，但FetchContent是配置阶段导入，不能直接传递命令行参数，但可以通过变量传递）。

四、局限性

1、下载的源码会直接参与当前项目的配置，若依赖库的CMake代码有全局污染（如设置全局的CMAKE\_CXX\_FLAGS），可能会影响到你的项目，需谨慎。

2、对于大型库（如OpenCV、protobuf），其源码构建耗时，且需要大量的NDK兼容性调整，不如直接使用预编译包。

五、替代方案

1、如果只需要预编译二进制，可使用FetchContent下载解压一个预编译包，然后通过IMPORTED目标引用，而非直接构建。

2、对于需要单独构建步骤的依赖（如使用不同工具链），ExternalProject仍然适用，它会创建独立的构建，但集成复杂度更高。

### 6.3、如何编写CMake包配置文件，让自己构建的库能被find\_package发现？

要让自己的库支持find\_package(myLib)，需要提供一个CMake包配置文件，通常命名为myLibConfig.cmake或myLib-config.cmake，同时需要一个对应的版本文件（可选）myLibConfigVersion.cmake。

一、导出目标的最佳实践

现代CMake推荐使用install(TARGETS ... EXPORT ...) 和install(EXPORT ...) 命令自动生成这些配置文件，步骤如下。

1.1、在库的CMakeLists.txt中安装目标并导出

```ruby
   add_library(mylib SHARED ...)
   target_include_directories(mylib PUBLIC
       $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
       $<INSTALL_INTERFACE:include>
   )
   # 安装库文件和头文件
   install(TARGETS mylib EXPORT mylibTargets
       LIBRARY DESTINATION lib
       ARCHIVE DESTINATION lib
   )
   install(DIRECTORY include/ DESTINATION include)
   # 安装导出目标文件
   install(EXPORT mylibTargets
       FILE mylibTargets.cmake
       NAMESPACE mylib::
       DESTINATION lib/cmake/mylib
   )
```

1.2、编写包配置文件模板mylibConfig.cmake.in

```perl
   @PACKAGE_INIT@
   include("${CMAKE_CURRENT_LIST_DIR}/mylibTargets.cmake")
   check_required_components(mylib)
```

这里的@PACKAGE\_INIT@会被configure\_package\_config\_file替换为标准的包初始化代码。

1.3、在CMakeLists.txt中生成最终的Config文件

```bash
   include(CMakePackageConfigHelpers)
   configure_package_config_file(
       "${CMAKE_CURRENT_SOURCE_DIR}/cmake/mylibConfig.cmake.in"
       "${CMAKE_CURRENT_BINARY_DIR}/mylibConfig.cmake"
       INSTALL_DESTINATION lib/cmake/mylib
   )
   write_basic_package_version_file(
       "${CMAKE_CURRENT_BINARY_DIR}/mylibConfigVersion.cmake"
       VERSION 1.0.0
       COMPATIBILITY AnyNewerVersion
   )
   install(FILES
       "${CMAKE_CURRENT_BINARY_DIR}/mylibConfig.cmake"
       "${CMAKE_CURRENT_BINARY_DIR}/mylibConfigVersion.cmake"
       DESTINATION lib/cmake/mylib
   )
```

1.4、使用方只需设置mylib\_DIR指向安装目录下的lib/cmake/mylib，即可通过find\_package(mylib REQUIRED)获得导入目标mylib::mylib。

二、Android NDK中的特殊性

1、交叉编译时通常不需要在设备上安装开发包，而是在主机上指定预编译包的路径，因此可以通过CMAKE\_FIND\_ROOT\_PATH或mylib\_DIR指向存放Config.cmake的目录，该目录内应包含面向不同ABI的库文件以及头文件。

2、如果希望自己的库提供给其他NDK项目，可以用上述install机制生成安装树，然后让使用者通过mylib\_DIR指向该树。

### 6.4、如何通过add\_custom\_command或add\_custom\_target在构建前后执行脚本（如代码生成、资源拷贝）？

一、执行脚本

add\_custom\_command：定义一条规则，指定如何生成一个或多个输出文件，通常与某个目标关联（TARGET）或在所有编译前执行（PRE\_BUILD/PRE\_LINK/POST\_BUILD）。

add\_custom\_target：创建一个代表一组命令的“目标”，默认不依赖任何文件，需要显式驱动或通过依赖关系触发。

二、代码生成示例（使用protobuf生成.pb.cc/.pb.h）

```powershell
# 设置protoc编译器路径
find_program(PROTOC_PROGRAM protoc REQUIRED)
# 为每个.proto文件生成源文件
set(PROTO_FILES my_message.proto)
foreach(proto IN LISTS PROTO_FILES)
    get_filename_component(name "${proto}" NAME_WE)
    set(output_src "${CMAKE_CURRENT_BINARY_DIR}/${name}.pb.cc")
    set(output_hdr "${CMAKE_CURRENT_BINARY_DIR}/${name}.pb.h")
    add_custom_command(
        OUTPUT ${output_src} ${output_hdr}
        COMMAND ${PROTOC_PROGRAM}
            --proto_path=${CMAKE_CURRENT_SOURCE_DIR}
            --cpp_out=${CMAKE_CURRENT_BINARY_DIR}
            ${CMAKE_CURRENT_SOURCE_DIR}/${proto}
        DEPENDS ${proto}
        COMMENT "Generating ${name}.pb.cc"
    )
    list(APPEND GEN_SOURCES ${output_src})
endforeach()
add_library(mylib SHARED mylib.cpp ${GEN_SOURCES})
target_include_directories(mylib PRIVATE ${CMAKE_CURRENT_BINARY_DIR})
```

这里add\_custom\_command的OUTPUT与编译目标关联，CMake自动在编译${GEN\_SOURCES}前执行生成命令。

三、构建前后执行脚本

```ruby
# 编译完成后拷贝资源文件
add_custom_command(
    TARGET mylib POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy
        ${CMAKE_SOURCE_DIR}/assets/config.json
        $<TARGET_FILE_DIR:mylib>/config.json
    COMMENT "Copying config.json"
)
```

POST\_BUILD在目标链接完成后运行，PRE\_BUILD在编译前，PRE\_LINK在链接前，可以使用生成器表达式$<TARGET\_FILE\_DIR:...>获取输出目录。

四、独立自定义任务（如清理临时文件）

```bash
add_custom_target(clean_extra
    COMMAND ${CMAKE_COMMAND} -E remove_directory ${CMAKE_BINARY_DIR}/tmp
    COMMENT "Cleaning extra files"
)
```

然后用make clean\_extra或与其它目标建立依赖关系执行。

五、NDK特别注意事项

1、交叉编译时，代码生成工具（如protoc）必须是主机可执行程序，不能是Android目标平台的，find\_program应找主机上的版本（CMAKE默认查找不经过交叉编译根的路径），确保主机已安装对应工具。

2、资源拷贝时，目标目录（如lib/armeabi-v7a/）由Gradle管理，构建期间直接拷贝可能被覆盖，应让Gradle处理资源打包，或通过Gradle task调用脚本。

### 6.5、如何集成ccache加速NDK编译？CMAKE\_C\_COMPILER\_LAUNCHER怎么设置？

一、ccache加速原理

ccache是一个编译缓存工具，通过编译命令和输入文件的哈希值缓存编译结果，后续相同编译可重用，极大减少重复编译时间，特别适合增量构建和切换分支场景。

二、启用ccache的方法

CMake 3.4+支持CMAKE\_C\_COMPILER\_LAUNCHER和CMAKE\_CXX\_COMPILER\_LAUNCHER变量，可以设置一个“启动器”前缀，该程序会在实际编译器之前运行。

```bash
# 在 project() 之前或通过缓存变量设置
find_program(CCACHE_PROGRAM ccache)
if(CCACHE_PROGRAM)
    set(CMAKE_C_COMPILER_LAUNCHER   ${CCACHE_PROGRAM})
    set(CMAKE_CXX_COMPILER_LAUNCHER ${CCACHE_PROGRAM})
endif()
```

更简单的方式是直接在CMakeLists.txt中：

```swift
set(CMAKE_C_COMPILER_LAUNCHER ccache)
set(CMAKE_CXX_COMPILER_LAUNCHER ccache)
```

前提是ccache在PATH中可见。

三、Android NDK中的配置

NDK使用Clang编译器，与ccache完全兼容，设置上述变量后，CMake生成的编译命令会变为：

ccache /path/to/clang++ ...

这样ccache会接管调用，缓存目录默认在~/.ccache，可通过环境变量CCACHE\_DIR自定义，建议在CI环境中持久化该目录以跨构建复用，如果通过Gradle传递参数，可以在arguments中添加：

```javascript
arguments "-DCMAKE_C_COMPILER_LAUNCHER=ccache",
          "-DCMAKE_CXX_COMPILER_LAUNCHER=ccache"
```

如果ccache未安装在默认PATH中，可在CMake中使用find\_program或指定绝对路径，并设置到CMAKE\_C\_COMPILER\_LAUNCHER。

四、注意事项

1、确保ccache版本足够新（推荐3.7+），对Clang的PCH支持更好。

2、ccache可能因缓存键包含路径而影响跨平台或跨机器共享，但对同一台机器多项目构建收益显著。

3、如果遇到缓存未命中导致的奇怪编译问题，可清空缓存或暂时禁用。

### 6.6、调试和发布版本分别链接不同的预编译库，这种需求怎么优雅实现？

在很多场景中，需要根据构建类型（Debug/Release）链接不同版本的预编译库，例如Release库经过strip和优化，而Debug库包含完整符号，或者库的实现完全不同（模拟库vs真实库）。

一、方法：使用IMPORTED目标的多配置属性

CMake的IMPORTED目标支持按构建类型设置不同文件：IMPORTED\_LOCATION\_<CONFIG>，结合生成器表达式，可实现自动选择。

```bash
add_library(external SHARED IMPORTED)
set_target_properties(external PROPERTIES
    INTERFACE_INCLUDE_DIRECTORIES ${CMAKE_SOURCE_DIR}/include
    # 设置通用位置（作为 fallback）
    IMPORTED_LOCATION ${CMAKE_SOURCE_DIR}/prebuilt/generic/libexternal.so
    # 按配置指定
    IMPORTED_LOCATION_DEBUG   ${CMAKE_SOURCE_DIR}/prebuilt/debug/libexternal.so
    IMPORTED_LOCATION_RELEASE ${CMAKE_SOURCE_DIR}/prebuilt/release/libexternal.so
    IMPORTED_LOCATION_RELWITHDEBINFO ${CMAKE_SOURCE_DIR}/prebuilt/relwithdebinfo/libexternal.so
)
```

这样，当构建类型为Debug时，链接器会使用debug/libexternal.so，Release时使用release/libexternal.so。

二、技巧：利用生成器表达式处理路径

如果不想列出所有配置，可使用生成器表达式动态构造路径：

```bash
set_target_properties(external PROPERTIES
    IMPORTED_LOCATION ${CMAKE_SOURCE_DIR}/prebuilt/$<LOWER_CASE:$<CONFIG>>/libexternal.so
)
```

注意：IMPORTED\_LOCATION不支持生成器表达式作为值的部分，因为属性值在生成阶段才能完全求值，某些旧版本CMake可能不支持，推荐使用显式的\_<CONFIG>后缀属性以确保兼容性。

三、静态库的处理

对于静态库（.a），使用IMPORTED\_LOCATION\_<CONFIG>同样适用。

四、结合多ABI

当同时存在多ABI和多配置时，路径组合为：

```bash
set_target_properties(external PROPERTIES
    IMPORTED_LOCATION_DEBUG   ${CMAKE_SOURCE_DIR}/prebuilt/${ANDROID_ABI}/debug/libexternal.so
    IMPORTED_LOCATION_RELEASE ${CMAKE_SOURCE_DIR}/prebuilt/${ANDROID_ABI}/release/libexternal.so
)
```

五、注意事项

1、如果使用了IMPORTED\_LOCATION\_<CONFIG>，则普通的IMPORTED\_LOCATION会被作为不支持配置的构建类型的回退，最好二者至少设置一个。

2、确保预编译库目录结构清晰，且命名一致，便于自动化。

### 6.7、升级NDK版本后CMake构建失败，常见的兼容性问题和排查思路有哪些？

一、常见兼容性问题

1.1、废弃的C++ STL选项

从NDK r18开始，移除了gnustl系列STL，如果旧项目的ANDROID\_STL设置为gnustl\_shared或gnustl\_static，构建会失败，改为c++\_shared或c++\_static，并注意NDK r23+默认是c++\_shared。

1.2、工具链默认行为更改

NDK r23默认使用LLVM的lld链接器，而旧版使用bfd或gold，lld对符号可见性处理更严格，可能导致未定义引用错误，可通过-DANDROID\_LD=lld或-fuse-ld=gold调整（但gold在r23+已移除）。

NDK r21默认开启-Wl,--gc-sections和PIE (位置无关可执行文件)，某些旧项目可能因没有正确标记函数为used而被误删。

NDK r25默认将C++标准提升到C++17，可能导致代码中使用了C++14兼容但C++17不兼容的特性的警告或错误。

1.3、API级别移除或变更

某些系统库或符号在低API上不被支持，但旧NDK可能放宽了限制，升级后，如果ANDROID\_PLATFORM较低，编译时可能看到符号未声明，需要提升minSdkVersion或使用\_\_attribute\_\_((availability(android,introduced=XX)))进行运行时检测。

1.4、Android.mk/Application.mk与CMake集成变化

如果同时混合使用ndk-build和CMake，新NDK可能调整ndk-build行为，但纯CMake受影响较小。

1.5、find\_library找不到库

某些系统库（如libjnigraphics）在较新NDK中依然可用，但库名或路径可能有微调，极少数库被移除或合并，需查阅NDK发行说明。

1.6、libc++\_shared.so版本冲突

NDK自带的libc++\_shared.so版本与APK中可能自带的版本冲突，升级后ABI可能变化，导致运行时STL不匹配，应确保APK内只打包一份来自新NDK的libc++\_shared.so。

1.7、CMake策略变更

新NDK绑定的CMake版本更高，可能有策略警告或错误，可暂时通过cmake\_policy(SET CMPXXXX NEW/OLD) 调整，但应遵循新策略。

二、排查思路

1、查看构建日志：首先关注首个错误信息，通常未定义符号、找不到文件、deprecated选项等会直接说明。

2、对比NDK发行说明：Google官方提供每个NDK版本的changelog（https://developer.android.com/ndk/downloads/revision\_history），其中列出了行为变更、移除项、已知问题。

3、简化重现：创建一个最小的CMake项目，仅包含出错的目标，验证是否为项目配置问题还是NDK普遍问题。

4、CMakeCache.txt分析：检查CMAKE\_C\_COMPILER、CMAKE\_CXX\_COMPILER、ANDROID\_STL等关键变量是否正确。

5、工具链文件检查：查看android.toolchain.cmake是否被正确加载（通过message输出CMAKE\_TOOLCHAIN\_FILE），确保没有自定义工具链覆盖了NDK的。

6、符号未定义/链接错误：使用nm或readelf检查预编译库的符号表，确认是否与新版链接器兼容，必要时重新编译预编译库。

7、运行时崩溃：升级后若编译通过但运行崩溃，可能是动态链接库版本不一致（如libc++\_shared.so），检查APK内的库是否全部使用新NDK构建，或启用RTLD\_DEEPBIND等选项进行隔离。

## 七、总结

到此为止，我们从六个维度完整拆解了Android NDK下CMake的核心知识，回顾全文，我们首先建立了CMake的基础概念与最小工程骨架，然后厘清了库目标、源文件与头文件依赖的传播规则，随后深入编译选项、宏定义与链接控制的细节，理解了PUBLIC/PRIVATE/INTERFACE的精髓，在NDK专项集成部分，我们掌握了系统库链接、STL选择、ABI判断及NativeActivity的配置要点，接着探讨了调试符号、优化选项、多ABI输出等构建调优技巧，最后，我们还解锁了find\_package、FetchContent以及预编译库管理等高级场景的玩法，掌握了这些问题所覆盖的实践，你将能够自信地编写、调试和优化任何Android原生项目的CMake脚本，从容应对版本升级与架构变化，建议将本文作为速查手册，在实际编码中反复印证，最终形成自己的构建最佳实践，构建系统虽默默无闻，却是一个健壮原生应用的基石，希望这份指南能为你打下坚实的那一块。
