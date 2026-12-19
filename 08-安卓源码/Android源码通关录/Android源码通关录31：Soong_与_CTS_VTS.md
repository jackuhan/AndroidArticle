原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247485057&idx=1&sn=5b9ddb91ee8a62038fc973eb4c382815&chksm=fb64de6fcc1357799799507b20492b0220e02f976439dbe74b8a8a7c7ff8c3a43a755ec19aa2

# Android源码通关录31：Soong 与 CTS/VTS

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-12-03 13:51

![封面图](Android源码通关录31：Soong_与_CTS_VTS_img_05.jpg)

改了 AOSP 的一行代码，m 没报错，设备行为就一定变了吗？还需要确认：改动有没有进入当前产品的构建图，目标产物有没有装进镜像，设备运行的是否就是它，以及测试究竟检查了哪个接口。

**Soong 把模块、依赖和产品条件变成构建动作，Ninja 执行这些动作；CTS/VTS 则在各自约定的环境里检验接口行为。** 编译成功、服务注册、用例通过和产品兼容性结论，需要分别取证。本章用上一章的 Vehicle HAL 作贯穿对象：从 Android.bp 追到 Native 服务、init 配置与 VINTF 声明，再把应用侧 CTS、HAL 侧 VTS 和实现单测接到同一功能上。

这是一条从源码到交付证据的工程路线，不是一次 Java 请求到驱动的运行时调用。Java、Native、HAL 和 Kernel 都有自己的构建与验证契约；把它们装进一张依赖图，仍不能省去运行版本的核对。

## 31.1 先分清模块、产品与测试目标

平时在 Android Studio 里，Gradle 模块、Build Variant 和 APK 是熟悉的入口。AOSP 中可以先找三个对应对象：Android.bp 定义模块，lunch 选择产品、release 配置和 variant，m 模块名 请求构建目标。它们并非一一对应的替换关系：Soong 还要处理 platform/vendor、host/device、ABI、APEX、接口版本和产品变量等维度。

例如，这棵源码中的默认 AIDL VHAL 模块叫：

```
android.hardware.automotive.vehicle@V4-default-service
```

这是 **Soong 模块名**，不是 Binder 服务名。它的输出可执行文件位于所选产品的 vendor 安装位置；运行时注册的实例名则是：

```
android.hardware.automotive.vehicle.IVehicle/default
```

再看另外两个名称：VtsHalAutomotiveVehicle_TargetTest 是 HAL 契约测试模块，CtsCarTestCases 是应用侧兼容性测试 APK 模块。测试源码存在，不意味着当前普通手机镜像可以执行车机用例。Car CTS 配置明确要求 automotive feature，VHAL VTS 还会根据实际 HAL 实例构造测试参数。 VHAL 构建模块 · Car CTS 模块

开始阅读工程文件时，先把这四项记在同一份记录里：模块名、产品配置、预期安装位置、测试模块名。后面每条证据都回指它们，避免“另一个模块编译成功”替这次改动过关。

## 31.2 整体架构连接构建系统与测试系统

![Soong与CTS/VTS工程体系架构，区分宿主构建图、产品产物、设备运行层和测试编排](Android源码通关录31：Soong_与_CTS_VTS_img_01.png)

上半部分在 Linux 构建宿主运行。envsetup 与 lunch 建立环境；soong_ui 协调构建阶段，soong_build 读取 Blueprint 模块描述，完成依赖、变体与构建动作生成。Ninja 根据生成的规则调用 Java、C/C++、Rust、AIDL、打包和安装工具。部分产品构建仍会通过 Kati 处理 Make 描述，这些结果也要进入最终构建图，不能把整棵 AOSP 理解成已经只剩一种文件。

下半部分按 Android 的运行职责组织应用、Framework、Native 服务、HAL、Kernel 和设备后端。**这些运行层是产物的消费者，不是 Soong 的子进程层级。** Java 测试 APK 会通过应用 API 进入 Framework；HAL 测试通常直接访问 HAL 契约；Kernel 测试面对内核、模块或设备接口。图中连接测试与运行层的箭头表示测试入口，不暗示所有测试都从 Java 一路穿到底层。

右侧的 Tradefed 是宿主测试编排系统，负责取得构建信息和设备、执行准备步骤、运行测试、清理以及收集结果。CTS/VTS 是建立在相应套件配置与判据上的测试集合。一次 atest 是开发期运行入口，不能只凭它的命令名或退出码宣称获得整个产品的 CTS/VTS 认证结论。

## 31.3 全章时序从输入版本走到失败报告

![全章时序图，从固定源码与产品配置，经Soong生成和Ninja执行，到服务验证及CTS/VTS结果收集](Android源码通关录31：Soong_与_CTS_VTS_img_02.png)

图里先保存输入身份，再生成构建图和产物。构建成功之后才进入部署与运行核对；测试准备成功后才运行用例，并在通过或失败之后执行对应清理与报告。镜像部署是需要单独选择和授权的操作，不能由一条教材命令自动替所有产品完成。

理解这张图的关键，是把每次交接的对象说清：Android.bp 交出模块描述，Soong 交出构建规则，Ninja 交出文件，产品装配交出镜像或测试包，Tradefed 交出执行结果与日志。某一站返回成功，不能替下一站提前宣布成功。

## 31.4 Android.bp 怎样变成一张可执行的图

### m 是入口，Soong 先分析而不是直接编译所有文件

当前版本的 m 已是 build/soong/bin/m 脚本。它找到工作树顶层后，调用：

```
# build/soong/bin/m 的核心原文。
_wrap_build "$TOP/build/soong/soong_ui.bash" --build-mode --all-modules --dir="$(pwd)" "$@"
```

不要用旧版本的“m 一定是 envsetup 中的 shell 函数”来推断本机行为。对当前 shell 执行 type m，再读它实际指向的脚本，才知道命令从哪里进入。这里的 --dir 保留调用位置，目标参数沿 "$@" 继续传递。 当前 m 脚本

soong_ui 决定是否需要重做 Soong 分析，以及后续执行哪些阶段。soong_build 通过 Blueprint 上下文读取模块并生成动作：

```
// cmd/soong_build/main.go，runSoongOnlyBuild() 摘录。
ninjaDeps, err := bootstrap.RunBlueprint(cmdlineArgs.Args, stopBefore, ctx.Context, ctx.Config())
maybeQuit(err, "")
```

这个调用的输出依赖不仅包括某个 .cpp，还包括决定构建图的描述与配置。Soong 的 module type 注册器把 android_app、android_test、cc_binary 等语法交给相应实现；后续 mutator 等阶段按依赖和配置形成具体变体，GenerateAndroidBuildActions 等实现才为这些变体生成工具动作。**模块名是逻辑入口，变体是具体构建对象。** 同一个库可以同时有 host/device 或不同 ABI 的输出，找到一个同名 .so 还不能确认它被哪一方使用。 Blueprint 分析入口 · Java 模块类型 · cc_binary 类型

### Ninja 执行的是已生成的依赖与命令

Soong 的 ui/build/soong.go 将分析工作与实际构建执行区分开。后续 runNinjaForBuild() 把当前目标参数交给 runNinja()：

```
// ui/build/ninja.go，原文。
func runNinjaForBuild(ctx Context, config Config) {
    runNinja(ctx, config, config.NinjaArgs())
}
```

runNinja() 准备受限环境、状态通道和工具参数，最后运行命令并处理失败。Ninja 根据规则中的输入、输出及依赖决定哪些动作需要执行，随后才调用编译器、链接器或打包器。它不理解“这个 Java API 为什么应当符合 Android 契约”，这些含义由构建配置与测试共同负责。

因此排障先看失败阶段：描述文件解析、依赖/变体解析、代码生成、编译、链接、打包、安装布局，分别有不同输入。链接失败就先查本变体的符号与库，不要一开始就清空整个输出目录；清空缓存可能让旧问题暂时换一种表现，却丢掉增量依赖线索。 Soong 阶段说明 · Ninja 的执行组织

## 31.5 一份 VHAL 实现怎样变成可运行服务

### cc_binary 还声明了启动文件和接口清单

固定源码里的默认模块把 Fake 后端和 VHAL 核心库链接进同一个服务程序。以下是 cc_binary 的删节，保留与本节有关的字段；其余 defaults、header_libs 等仍应查看完整源码：

```
cc_binary {
    name: "android.hardware.automotive.vehicle@V4-default-service",
    vendor: true,
    vintf_fragments: ["vhal-default-service.xml"],
    init_rc: ["vhal-default-service.rc"],
    relative_install_path: "hw",
    srcs: ["src/VehicleService.cpp"],
    static_libs: [
        "DefaultVehicleHal",
        "FakeVehicleHardware",
        "VehicleHalUtils",
    ],
    shared_libs: [
        "libbinder_ndk",
    ],
}
```

vendor: true 决定这一模块的供应商侧构建/安装属性，relative_install_path: "hw" 使二进制位于对应分区的硬件服务子目录；init_rc 与 vintf_fragments 让启动和接口声明跟随服务模块装配。它们解决的是不同问题：init 知道怎样启动进程，VINTF 知道设备声明了哪个 HAL 实例与版本。

但**声明一个模块不等于当前产品把它放进镜像**。产品的 PRODUCT_PACKAGES、继承关系及其他产品配置仍决定最终打包。m 这个模块 可以验证它是否能生成；要核对产品是否包含它，还得看该产品安装清单和最终分区内容。 默认 VHAL 完整 Android.bp

init 配置中的服务标签和可执行路径如下：

```
service vendor.vehicle-hal-default /vendor/bin/hw/android.hardware.automotive.vehicle@V4-default-service
    class early_hal
    user vehicle_network
    group system inet
```

这里 vendor.vehicle-hal-default 是 init service 名。它既不是前面的 Soong 模块名，也不是后面的 Binder 实例名。配置了用户、组和 class，不代表 SELinux 已允许所有访问；设备域、文件标签和策略还要匹配。 启动配置

VINTF fragment 声明的是接口契约：

```
<manifest version="1.0" type="device">
    <hal format="aidl">
        <name>android.hardware.automotive.vehicle</name>
        <version>4</version>
        <fqname>IVehicle/default</fqname>
    </hal>
</manifest>
```

fragment 进入产品后还要与 Framework compatibility matrix 等约束一起核对。编译器能成功链接一个可执行文件，并不保证接口声明与目标系统版本兼容。 VINTF 声明

### 服务注册才把产物接回运行时链路

进程由 init 启动后，VehicleService.cpp 创建 Fake 硬件对象与 DefaultVehicleHal，再将它的 Binder 对象登记到服务管理器：

```
// VehicleService.cpp 的创建与注册段，删节。
std::unique_ptr<FakeVehicleHardware> hardware = std::make_unique<FakeVehicleHardware>();
std::shared_ptr<DefaultVehicleHal> vhal =
        ::ndk::SharedRefBase::make<DefaultVehicleHal>(std::move(hardware));

binder_exception_t err = AServiceManager_addService(
        vhal->asBinder().get(), "android.hardware.automotive.vehicle.IVehicle/default");
```

源文件后面检查 err != EX_NONE，注册失败就返回 1；成功后加入 Binder 线程池。上一章的 CarService 只有找到对应实例，才能把属性请求交给它。**文件存在、进程存在和实例可调用，仍是三个检查点。** 使用同一实例名还不够，功能结果仍要由属性请求及状态验证。 创建、注册与错误终点

## 31.6 代码能编译，接口还可能不兼容

### Java API 的声明、stub 与运行实现分别检查

Android Studio 的应用根据 SDK stub 编译，运行时再调用设备实现。AOSP 内同样要区分 API surface：public、system、test、module 等范围不能混用。给测试设置 platform_apis 或依赖 test stub，不会自动把内部方法变成第三方应用的公开 API。

Soong 的 droidstubs 等模块使用 metalava 生成/检查 API 描述和 stub。current.txt、removed.txt 等文件记录受支持的签名集合；实现变化可能不改变签名，签名兼容也不能证明行为完全相同。改 Java API 时，要同时找声明所属 surface、stub 生成目标、API 检查和调用方测试。不要为了消除检查错误直接手改生成的 .java 文件，它可能在下一轮重新生成。

Native 库还要看目标 ABI、导出符号、链接属性及依赖版本；Kernel 模块则有独立的 KMI/配置约束。KMI（Kernel Module Interface）指内核与可加载模块之间的接口。Java stub、Native ABI 与 Kernel KMI 都与兼容性有关，但各自保护不同接口，不能用一个“ABI 没变”概括全部条件。 droidstubs 与 API 检查

### Stable AIDL 固定的是跨分区接口契约

Vehicle AIDL 的模块描述包含：

```
// automotive/vehicle/aidl/Android.bp，摘录关键字段。
aidl_interface {
    name: "android.hardware.automotive.vehicle",
    vendor_available: true,
    // srcs 与 backend 配置见原文件。
    frozen: true,
    stability: "vintf",
    // versions_with_info 中列出版本 1、2、3、4。
}
```

这里的 frozen、版本信息和 VINTF 稳定性，让消费者能够明确链接某个接口版本。后端配置决定生成哪些语言绑定；本文件关闭传统 C++ backend，保留 Java、NDK 及按配置启用的 Rust 支持。**看到 C++ 服务使用 AIDL，不应直接推断它链接了 libbinder 的 C++ backend；本例使用 libbinder_ndk。** 改接口要遵守 stable AIDL 的版本演进规则，再核对服务、客户端、冻结快照、VINTF 和测试，不能只把版本号改大。

新的接口字段、枚举、parcelable 布局和默认值也要考虑旧消费者。源码里两个端点都编译成功，只能说明它们在本次构建中相互匹配；跨系统/vendor 独立升级时，还要用版本化契约解释为何可兼容。 Vehicle Stable AIDL 模块

![产物与运行身份对照，分开Soong模块、安装文件、init服务、Binder实例和测试目标](Android源码通关录31：Soong_与_CTS_VTS_img_03.png)

从左侧的源码身份开始横向对照。模块名用来请求构建，文件摘要用来识别产物内容，init 名用来查进程启动，Binder 名用来查可调用实例，测试模块和报告用来定位行为判据。这些名称有时相似，但相似不构成同一性的证明。

## 31.7 三类测试各自看见什么

### 实现单测检查内部逻辑

DefaultVehicleHalTest 在 Android.bp 中是 cc_test，依赖 VHAL 核心库、gtest/gmock 等，并进入 device-tests。测试可以向实现注入可控的 IVehicleHardware，验证请求校验、超时、订阅或客户端生命周期逻辑。可控后端适合制造失败条件，但它通过也不证明一台真实汽车的网关、总线和传感器链正常。

单测失败时应先看该用例给出的输入、假实现、预期与实际结果。若它根本没有连接产品 VHAL，就不要先排查真车 CAN 驱动。 DefaultVehicleHalTest 构建描述

### CTS 从应用契约进入 Car API

CtsCarTestCases 是 android_test。它链接测试所需的 Car stub 与工具库，打包为设备端 APK；套件配置设置 automotive feature 门槛、安装辅助包，再以 AndroidJUnitTest 运行 android.car.cts 包的 instrumentation 测试。下面两段来自同一个 AndroidTest.xml：

```
<!-- 产品能力门槛，原文。 -->
<object class="com.android.tradefed.testtype.suite.module.DeviceFeatureModuleController"
        type="module_controller">
    <option name="required-feature" value="android.hardware.type.automotive" />
</object>
```

```
<!-- 执行器入口，原文。 -->
<test class="com.android.tradefed.testtype.AndroidJUnitTest">
    <option name="package" value="android.car.cts"/>
</test>
```

能力门槛决定该模块是否适合当前设备。测试执行器的输入是已准备的 APK 和包名，输出是 instrumentation 测试事件与结果。CarPropertyManager 相关用例还会根据属性支持情况、配置与权限构造检查，不能因为一个不适用的用例被跳过，就声称验证了那个属性。

同一份配置还有 DeviceSetup 和 SuiteApkInstaller 等 target preparer，会设置设备状态和安装测试包，并配置恢复/清理行为。因此 CTS 不是纯只读查询，不应在自己的日常使用设备上随意跑整套。 Car CTS 套件配置 · CarPropertyManager 兼容测试

### VTS 直接检查 HAL 实例的契约

VtsHalAutomotiveVehicle_TargetTest 是 cc_test，属于 vts 等套件，使用 libvhalclient。它枚举设备上的 AIDL/HIDL HAL 实例，并为实例构造参数化测试。这比“设备上有一个叫 vehicle 的进程”更接近接口证据，但仍要看具体用例断言了什么。

读取车速的 get 用例先检查属性是否支持：

```
// VtsHalAutomotiveVehicleTargetTest.get，关键原文。
int32_t propId = toInt(VehicleProperty::PERF_VEHICLE_SPEED);
if (!checkIsSupported(propId)) {
    GTEST_SKIP() << "Property: " << propId << " is not supported, skip the test";
}
auto result = mVhalClient->getValueSync(*mVhalClient->createHalPropValue(propId));

ASSERT_TRUE(result.ok()) << StringPrintf("Failed to get value for property: %" PRId32
                                         ", error: %s",
                                         propId, result.error().message().c_str());
ASSERT_NE(result.value(), nullptr) << "Result value must not be null";
```

**这个用例的通过条件是读取成功且结果非空；属性不支持时会 skip。** 它没有用一台外部测速仪验证速度准确性，也没有证明该值来自真实总线。源码里还允许部分参数化测试没有实例，因而必须把实例枚举结果、实际执行数、skip 数和断言一起看。只看汇总“0 failed”，可能连本想验证的对象都没建立。

VTS 模块还包含写属性、订阅等用例，构建描述要求 root。运行整模块可能改变测试目标的状态，必须使用匹配且可恢复的专用设备；不能为“观察 get”就默认授权全部车辆写操作。 VTS 构建约束 · 车速 get 用例 · 实例参数化

## 31.8 Tradefed 怎样把测试变成可回查的结果

Tradefed 的 invocation 把设备、构建信息、配置和结果监听器组织起来。target preparer 建立测试前提，test runner 运行设备或宿主用例，result reporter/监听器收集事件，清理阶段再按配置恢复资源。准备阶段失败可能使测试根本没有运行；设备断连与断言失败也不该合并成一个“代码不对”。 TestInvocation 生命周期

atest 进一步帮开发者从测试名称和 TEST_MAPPING 等入口解析目标、构建及运行配置。它会使用 module-info.json 等信息定位模块与产物；源树变动后，旧模块索引可能需要刷新。它没有把所有用例自动提升为完整套件验收。按模块执行的开发测试、按 suite 配置执行的一组测试、针对某个产品版本的完整兼容性验证，应在记录中分别命名。 atest 的模块信息处理

![工程验证流程图，区分构建失败、产物版本不符、准备失败、用例跳过、断言失败与已执行通过](Android源码通关录31：Soong_与_CTS_VTS_img_04.png)

这张流程图按“是否形成了有效验证对象”逐步推进。失败时从最近一条有证据的边界向前查，不直接跳回编辑代码。读测试报告至少记录以下项目：

| 结果 | 应保留的证据 | 可以得出的结论 |
| --- | --- | --- |
| 构建失败 | 模块、变体、首个有效错误、工具命令 | 本轮目标没有完成构建 |
| 准备失败 | 设备、包/服务、preparer 错误和日志 | 测试前提尚未形成，不能当断言失败 |
| 用例 skip 或未实例化 | 所需 feature、HAL 实例、跳过条件、实际执行数 | 本轮没有覆盖该检查，不能当作通过 |
| 用例失败 | 类/方法、输入、预期、实际、trace/log | 对应断言不满足，还需区分产品行为与环境问题 |
| 用例通过 | 精确测试标识、已执行数、版本、结果文件 | 这些用例在这些条件下满足当前判据 |

失败后改代码并重跑时，旧报告仍属于旧输入。给每一轮保存 manifest 或关键 repo 提交、工作树差异、lunch 目标、产物摘要、设备 build fingerprint、测试命令与新结果目录，才能知道修复究竟覆盖了哪次失败。

## 31.9 从只读盘点到定向构建与测试准备

### 不启动构建，先取得模块关系

以下命令在现有 AOSP Linux 宿主终端执行，工作树需包含本章所读模块。rg 搜索不会构建或改设备；每个路径都可以回到前面的源码片段。

```
cd /path/to/aosp
rg -n 'name:|static_libs:|shared_libs:|init_rc:|vintf_fragments:' \
    hardware/interfaces/automotive/vehicle/aidl/impl/current/vhal/Android.bp
rg -n 'PRODUCT_PACKAGES|vehicle@V4-default-service' device \
    hardware/interfaces/automotive
rg -n 'AServiceManager_addService|FakeVehicleHardware' \
    hardware/interfaces/automotive/vehicle/aidl/impl/current/vhal/src/VehicleService.cpp
rg -n 'name:|test_suites:|require_root:' \
    hardware/interfaces/automotive/vehicle/vts/Android.bp
rg -n 'required-feature|test-file-name|AndroidJUnitTest' \
    cts/tests/tests/car/AndroidTest.xml
```

把结果整理成一行：本产品是否选中默认 VHAL → 输出在哪个分区 → init 启动哪个文件 → 注册哪个实例 → 哪些测试访问这个实例。若产品改用厂商 VHAL，换成它的模块和配置再做这条映射，不能为了符合例子强行把默认服务也加入产品，造成重复实例或错误后端。

### 已准备好构建环境，再做定向编译

下面是读者在**已经选定有效产品**后的教学步骤，本章未执行这些构建步骤。完整源树、足够资源及匹配工具链是前提。LUNCH_TARGET 填第一章已经实际确认可用的完整目标，不使用从其他 Android 分支照搬的名字。

```
cd /path/to/aosp
source build/envsetup.sh
LUNCH_TARGET=your-validated-product-release-variant
lunch "$LUNCH_TARGET" && \
    m 'android.hardware.automotive.vehicle@V4-default-service' \
      DefaultVehicleHalTest VtsHalAutomotiveVehicle_TargetTest CtsCarTestCases
```

先检查整体退出码和实际工具错误。成功后从当前 $ANDROID_PRODUCT_OUT/module-info.json 读取模块记录，查看 installed、path、class 等字段；字段和实际输出结构以当前版本为准。下面代码只读 JSON，未找到模块时明确失败，不返回一个看似有效的旧路径：

```
MODULE_INFO="$ANDROID_PRODUCT_OUT/module-info.json"
python3 - "$MODULE_INFO" <<'PY'
import json
import sys
from pathlib import Path
path = Path(sys.argv[1])
if not path.is_file():
    raise SystemExit(f"模块索引不存在：{path}")
data = json.loads(path.read_text())
names = ["android.hardware.automotive.vehicle@V4-default-service",
         "DefaultVehicleHalTest", "VtsHalAutomotiveVehicle_TargetTest", "CtsCarTestCases"]
for name in names:
    if name not in data:
        raise SystemExit(f"当前索引没有模块：{name}")
    print(name, json.dumps(data[name], ensure_ascii=False))
PY
```

模块索引也可能是旧的，所以它的作用是导航，不是新鲜度证明。再核对本轮构建日志、实际文件和内容摘要；测试 APK 还要核包名、签名、ABI 或 instrumentation 信息。生成成功后才进入设备部署，不能在编译失败后继续安装上轮留下的 APK。

### 测试运行需要另一份明确的实验条件

本章不自动给设备刷镜像、提权或运行车辆写测试。若读者已有匹配的专用可恢复 AAOS 测试设备，应先记录 serial、fingerprint、HAL 实例与部署版本，再按照对应分支 atest --help 及套件说明选择模块/方法。比如 atest DefaultVehicleHalTest 会进入构建、准备和设备测试流程；运行 VHAL VTS 整模块前，要明确它含有写入测试和 root 前提。

对 CTS/VTS 套件包，使用与目标版本匹配的官方测试包及其 Tradefed 入口，保存真实结果路径。不能把随手在源码目录找到的测试二进制直接运行一次，替代 suite 的准备、参数化和报告。若当前只有普通 SDK 模拟器，完成源码和产物盘点已经有学习价值；没有 automotive feature 或 VHAL 实例时，记录“不适用/未覆盖”，不要篡改 feature 来追求一份空的绿色结果。

## 31.10 Kernel、external 与 prebuilts 怎样纳入审计

### Kernel 的构建身份要单独保存

AOSP 用户空间构建可能采用预编译内核，也可能集成匹配的 Kernel 构建产物。现代 Android Kernel 工程常使用 Kleaf/Bazel；有的设备仍保留特定版本的旧构建入口。**m 编完一个 HAL，不等于重建了运行内核或厂商驱动。** 查看产品配置选择的 kernel、vendor modules、vendor_boot 与固件来源，再保存它们各自的源码提交、配置、工具链和产物摘要。

对 GKI 与厂商模块，要核对目标 Kernel 版本、配置、KMI/符号约束、模块加载与签名策略。运行时可在已有试验设备用只读命令核对：

```
adb devices -l
SERIAL=your-test-device
adb -s "$SERIAL" shell getprop ro.build.fingerprint
adb -s "$SERIAL" shell uname -a
adb -s "$SERIAL" shell cat /proc/modules
adb -s "$SERIAL" shell service list
```

有些驱动内建于 Kernel，不会出现在 /proc/modules；shell 权限也可能限制可见信息。没有看到模块名，只能说明这个观察入口没有给出它，不能直接推出驱动没加载。内核接口测试和实际硬件验收仍需回到目标设备的配置与来源。

### 全仓范围通过消费者映射逐步审计

external 不是“可忽略的第三方代码”，prebuilts 也不是“没有源码所以不用查”。它们可能提供编译器、代码生成器、基础库、预编译 APK、固件或构建输入，分别影响前面章节。逐项目至少登记以下信息：

| 项目角色 | 要确认的内容 | 与章节的连接 |
| --- | --- | --- |
| Toolchain 与 prebuilts | 来源、版本、目标 host/ABI、选中位置、摘要 | 谁编译/链接本模块，输出是否可复现 |
| external 基础库 | 许可证、上游版本、补丁、静态/动态链接方式 | 由哪个 Java/Native/HAL 消费，如何进入产物 |
| SDK/API 工具 | stub 来源、API surface、metalava/检查目标 | 哪些应用或测试依赖这个接口范围 |
| 设备与厂商输入 | 产品继承、固件、分区、Kernel/模块来源 | 哪个后端被选中，哪些源码仍未取得 |
| 测试与开发工具 | test suite、准备条件、执行器、报告位置 | 哪个测试实际覆盖哪项运行契约 |

这份表格用于逐步审计全仓；本章尚未完成全部 repo 的 L1 登记。新项目进入 manifest 后，要找到它的职责与直接消费者，再按功能章节展开；没有消费者证据时留待确认，不凭目录名字把它强行归给某章。

## 31.11 怎样判断一次跨层改动真正被验证

回查最初那一行代码，先核对当前产品的构建动作与输出文件的内容指纹，再查设备上由谁启动和注册。最后对照实际执行的用例，确认它的断言能证明什么。答案对得上，才说明证据属于这次改动。

编译、安装、注册和行为验证各自留下结果。遇到失败时回到最后一个已确认的边界，把“没有构建”“没有部署”“没有建立测试对象”和“断言不满足”分开记录，就能让修复有明确落点，而不是靠一次全量重编猜测问题是否消失。

## 参考资料

• AOSP · Soong 构建系统

• Soong 固定源码与模块说明

• AOSP · Stable AIDL

• AOSP · VINTF

• AOSP · CTS

• AOSP · VTS

• AOSP · Trade Federation

• AOSP · Kernel 构建

• AOSP · GKI 与模块
