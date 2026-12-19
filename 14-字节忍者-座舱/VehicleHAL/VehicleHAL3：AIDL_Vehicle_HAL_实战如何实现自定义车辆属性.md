原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247493585&idx=1&sn=27ec3860b6314e2548eca8a4916fa33e&chksm=c1a10cb182ce72428820df1345f6914b0a0a2272ee889168587ff56e4188930a2117c6f44a8a

# VehicleHAL3：AIDL Vehicle HAL 实战如何实现自定义车辆属性

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-11-22 07:00

![封面图](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_24.jpg)


在 Android Automotive OS 开发中，经常会遇到这样的需求：读取车内氛围灯亮度、控制方向盘加热档位、获取某个 ECU 的自定义工作状态，以及读取 OEM 自己定义的车辆传感器数据（见图 1）。

Android 已经提供了大量标准车辆属性，但不可能覆盖每家车企的全部需求。如果直接修改 Android Framework 或 CarService，不仅维护成本高，还容易影响后续系统升级。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_01.png)

图 1　为什么需要自定义车辆属性

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_02.png)

图 2　两种扩展路线的代价对比

更合理的方案是：通过 AIDL Vehicle HAL 扩展 Vendor Property，将厂商自定义车辆能力统一接入 Android 车辆属性体系。本文以「车内氛围灯亮度」为例，从属性定义、VHAL 配置、硬件读写到 App 访问，完整梳理自定义车辆属性的实现过程。

| 一、先理解自定义属性的整体链路

AAOS 并不要求每个厂商都修改 Android 标准属性定义。对于车型专属能力，可以使用 Vendor Property。整体架构如下：

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_03.png)

图 3　自定义车辆属性的整体链路

| 概念边界   Vendor Property 并不是绕过 VHAL 的另一套通信接口，而是复用现有车辆属性机制，只是属性 ID、数据定义和硬件处理逻辑由 OEM 自己维护。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_04.png)

图 4　Vendor Property 复用了什么、自定义了什么

Android 13 及以上版本的 VHAL 使用 AIDL 接口；新项目应优先采用 AIDL 实现。

| 二、设计一个 Vendor Property

假设我们需要增加一个「氛围灯亮度」属性，六个设计要素见图 5。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_05.png)

图 5　设计一个 Vendor Property 的六个要素

为什么属性 ID 是 0x21401234？Vendor Property 的 ID 由几个字段组合而成：

| 字段 | 示例值 | 含义 |
| --- | --- | --- |
| Group | 0x20000000 | VENDOR |
| Area | 0x01000000 | GLOBAL |
| Type | 0x00400000 | INT32 |
| Property ID | 0x1234 | OEM 自定义编号 |

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_06.png)

图 6　属性 ID 0x21401234 的四段位字段

四个字段按位或组合之后得到最终属性 ID：

| C/C++ · 属性 ID 宏定义 | #define VEHICLE_PROPERTY_AMBIENT_LIGHT_BRIGHTNESS \   　　0x21401234

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_07.png)

图 7　四段字段如何组合成 0x21401234

实际项目建议统一定义属性头文件，避免各个模块重复定义：

| C++ · 统一属性头文件 | namespace oem::vehicle {      constexpr int32_t AMBIENT_LIGHT_BRIGHTNESS =   　　　　0x21401234;      constexpr int32_t AMBIENT_LIGHT_MIN = 0;   constexpr int32_t AMBIENT_LIGHT_MAX = 100;      } // namespace oem::vehicle

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_08.png)

图 8　统一属性头文件与三条设计原则

设计自定义属性时需要注意三个原则：

| 01　必须使用 VehiclePropertyGroup::VENDOR，不能占用 SYSTEM 属性空间。   02　自定义编号需要在 OEM 内部统一分配，避免不同模块发生冲突。   03　如果标准 VehiclePropertyIds 已经存在满足需求的属性，应优先使用标准属性，不能随意复制标准能力。

另外，Vendor Property 的类型、Area 类型必须与实际业务匹配。对于氛围灯这种全车统一亮度的功能，使用 GLOBAL 区域即可；如果需要分别控制驾驶员侧、乘客侧，则应考虑适当的区域类型。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_09.png)

图 9　GLOBAL 还是分区：取决于业务语义

| 三、在 VHAL 中注册属性配置

定义属性 ID 只是第一步。VHAL 还必须向 CarService 提供属性配置，否则上层无法正确识别这个属性。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_10.png)

图 10　从属性 ID 到可用的自定义属性

在 AIDL VHAL 参考实现中，可以从 IVehicleHardware 的硬件适配层入手，提供属性配置和属性读写能力。属性配置的核心字段如下：

| C++ · VehiclePropConfig 示意代码 | VehiclePropConfig config = {   　　.prop = oem::vehicle::AMBIENT_LIGHT_BRIGHTNESS,      　　.access = VehiclePropertyAccess::READ_WRITE,      　　.changeMode =   　　　　VehiclePropertyChangeMode::ON_CHANGE,      　　.configString =   　　　　"OEM ambient light brightness, range 0-100",      　　.minSampleRate = 0.0f,   　　.maxSampleRate = 0.0f,   };

上面是表达配置意图的示意代码，具体初始化语法需要根据项目使用的 AIDL 生成类型和 Android 分支调整。几个关键字段的用途见图 11。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_11.png)

图 11　VehiclePropConfig 的核心字段

本例使用 ON_CHANGE，因此不需要配置连续采样频率。如果属性需要限制数值范围，可以在硬件实现和业务逻辑中进行校验，不能只依赖 UI 控件限制：

| C++ · 数值范围校验 | bool isValidBrightness(int32_t value) {   　　return value >= 0 && value <= 100;   }

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_12.png)

图 12　ON_CHANGE 与数值范围校验

| 易忽略的细节   属性配置必须在 VHAL 初始化阶段完成，初始化后属性配置列表应保持静态，不应该在车辆运行过程中随意增加或删除属性。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_13.png)

图 13　属性配置的生命周期与外置配置

Android 14 及以上版本的参考 VHAL 支持从 /vendor/etc/automotive/vhalconfig/ 加载配置，这为属性配置与代码解耦提供了参考方案。

| 四、实现属性读取与写入

属性配置完成后，真正重要的是将 Android 属性操作映射到车辆硬件。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_14.png)

图 14　把 Android 属性操作映射到车辆硬件

实际项目建议在硬件适配层封装统一接口：

| C++ · 硬件适配层接口 | class AmbientLightController {   public:   　　int32_t getBrightness();      　　bool setBrightness(int32_t value);      private:   　　int32_t mBrightness = 50;   };

这里的成员变量仅用于演示，生产环境需要通过 CAN、以太网或 ECU 驱动获取真实状态。

| 1. 读取属性

上层调用 getValues() 后，VHAL 最终需要从硬件适配层取得当前值。示意实现：

| C++ · readAmbientBrightness() | VehiclePropValue readAmbientBrightness() {   　　VehiclePropValue value{};      　　value.prop =   　　　　oem::vehicle::AMBIENT_LIGHT_BRIGHTNESS;      　　value.areaId = 0;      　　value.status = VehiclePropertyStatus::AVAILABLE;      　　value.value.int32Values = {   　　　　mAmbientLightController.getBrightness()   　　};      　　value.timestamp = elapsedRealtimeNano();      　　return value;   }

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_15.png)

图 15　读取属性：从 getValues() 到 VehiclePropValue

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_16.png)

图 16　VehiclePropValue 真正承载的数据

读取逻辑里容易被忽略的四个注意点见图 17。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_17.png)

图 17　实现读取逻辑时的四个注意点

| 2. 写入属性

当 App 调用 setValues() 时，VHAL 应当校验属性 ID、区域、数据类型和数值范围，再交给硬件控制器处理。

| C++ · writeAmbientBrightness() | bool writeAmbientBrightness(   　　　　const VehiclePropValue& value) {      　　if (value.prop !=   　　　　oem::vehicle::AMBIENT_LIGHT_BRIGHTNESS) {   　　　　return false;   　　}      　　if (value.areaId != 0) {   　　　　return false;   　　}      　　if (value.value.int32Values.size() != 1) {   　　　　return false;   　　}      　　int32_t brightness =   　　　　value.value.int32Values[0];      　　if (!isValidBrightness(brightness)) {   　　　　return false;   　　}      　　return mAmbientLightController   　　　　.setBrightness(brightness);   }

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_18.png)

图 18　写入属性：VHAL 侧的六步校验

这里的代码展示的是硬件适配层的业务逻辑，并非 IVehicleHardware 的完整 AIDL 方法签名。实际接入时，需要在所用 Android 分支的 IVehicleHardware 实现中，将属性请求分发到上述读写逻辑，并按 AIDL VHAL 规范返回成功或失败结果。

| 写入语义   对于写入操作，不能简单地把内存中的值修改成功就当作 ECU 执行成功。应该根据硬件协议的 ACK、执行结果或状态反馈确定最终结果。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_19.png)

图 19　写入成功 ≠ ECU 执行成功

| 五、Android App 如何访问自定义属性？

VHAL 注册完成后，上层可以继续使用 CarPropertyManager 访问 Vendor Property，不需要自己直接连接 CAN 总线。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_20.png)

图 20　Android App 如何访问自定义属性

首先获取 CarPropertyManager，然后读取或设置氛围灯亮度：

| Java · App 侧访问 Vendor Property | Car car = Car.createCar(context);      CarPropertyManager propertyManager =   　　(CarPropertyManager) car.getCarManager(   　　　　Car.PROPERTY_SERVICE);      // 读取氛围灯亮度   int propertyId = 0x21401234;      int brightness =   　　propertyManager.getIntProperty(   　　　　propertyId,   　　　　0   　　);      // 设置氛围灯亮度   propertyManager.setIntProperty(   　　propertyId,   　　0,   　　80   );

这里的 0 是 GLOBAL 属性对应的 areaId。生产环境还需要处理：

| 属性不可用 | 访问权限不足 | 服务断开 | 写入失败

对于需要持续更新的属性，应使用 registerCallback() 订阅属性变化，而不是在 UI 线程中频繁轮询。

| 权限前提   此外，App 必须具备该 Vendor Property 对应的访问权限。不能因为属性已经在 VHAL 中注册，就认为所有应用都能读取和写入。 | 六、Vendor Property 权限如何控制？

默认情况下，Vendor Property 使用 android.car.permission.CAR_VENDOR_EXTENSION，对应的框架权限常量为 Car.PERMISSION_VENDOR_EXTENSION。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_21.png)

图 21　Vendor Property 的权限控制

如果所有自定义属性都使用同一个权限，可能无法满足不同业务模块的安全需求。例如：

| 属性 | 读取 | 写入 |
| --- | --- | --- |
| 氛围灯亮度 | 允许 | 允许 |
| 电池内部诊断数据 | 允许 | 禁止 |
| 厂商调试状态 | 限定应用 | 禁止 |

对于需要更细粒度控制的场景，可以实现特殊属性 SUPPORT_CUSTOMIZE_VENDOR_PERMISSION，通过其 configArray 为不同 Vendor Property 指定读取和写入权限。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_22.png)

图 22　SUPPORT_CUSTOMIZE_VENDOR_PERMISSION

每个属性对应三个配置项：[propId, readPermission, writePermission]，权限枚举来自 VehicleVendorPermission.aidl。

| 两层权限   配置了 VHAL 属性权限并不意味着应用自动获得权限。应用仍然需要满足 Android Car 权限检查和系统权限授予规则。 | 七、调试与验证：属性注册成功了吗？

自定义属性开发完成后，建议按照图 23 的顺序逐层验证。

![](VehicleHAL3：AIDL_Vehicle_HAL_实战如何实现自定义车辆属性_img_23.png)

图 23　验证自定义属性是否真正打通



**第一步：检查 VHAL 服务是否正常启动**
ADB · 服务检查
adb shell service list | grep vehicle
**第二步：检查属性配置**
ADB · 属性配置
adb shell dumpsys car_service
ADB · 服务检查
第二步：检查属性配置
ADB · 属性配置

在对应系统版本支持的情况下，可以查看车辆属性服务及其属性配置、访问状态。

| 第三步：检查 App 是否能读取

调用 CarPropertyManager.getIntProperty()，确认返回值与 ECU 当前状态一致。

| 第四步：验证写入链路

尝试将亮度设置为 80，检查整条链路是否真正走通：

| App | → | Car API | → | CarService | → | AIDL VHAL | → | CAN / ECU |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

最终应当观察到实际氛围灯亮度发生变化，而不只是接口返回成功。

| 第五步：验证异常场景

属性 ID 不存在、属性类型不匹配、areaId 不正确、写入超出 0～100、ECU 断线、App 没有读取或写入权限、ECU 拒绝执行命令（详见图 23）。

合规验证 对于 AIDL VHAL，还应结合 VTS 和对应平台版本的测试用例验证接口行为，不能仅凭 App 能够读写就判断实现符合规范。

| 常见问题 | 正确处理方式 |
| --- | --- |
| 标准属性已经存在，又创建 Vendor Property | 优先复用标准属性 |
| 多个模块使用相同自定义 ID | 建立统一属性编号管理 |
| 只注册属性，没有硬件读写逻辑 | 实现完整硬件适配 |
| ECU 断线仍返回正常数据 | 正确处理属性状态 |
| 写入成功就认为 ECU 执行成功 | 等待硬件反馈并处理超时 |
| 所有属性使用相同权限 | 根据业务安全级别细分权限 |
| 高频传输大量 BYTES 数据 | 控制数据大小和更新频率 |

通过 AIDL Vehicle HAL 扩展自定义车辆属性，本质上是把 OEM 自己的车辆能力纳入 Android 标准车辆属性访问体系。完整实现需要做好五件事（见图 24）。