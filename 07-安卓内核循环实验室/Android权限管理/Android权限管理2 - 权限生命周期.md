原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483838&idx=1&sn=dbc4df5a839dd7b863a9ba589d8a60cf&chksm=c3d6b4fbf4a13dedc1b856c654bbc552cac6b3db0a06bfe8aad8b88fec3c1a2620d431f802e3

# Android权限管理2 - 权限生命周期

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-12 12:00

![封面图](Android权限管理2_-_权限生命周期_img_02.jpg)


![Android权限生命周期](Android权限管理2_-_权限生命周期_img_01.jpg)

Android权限生命周期

## 引言

Android 的权限管理并不是由某一个 Service 独立完成，而是由 **PackageManagerService、PermissionManagerService、PermissionController、AppOpsService、SensorPrivacyService** 等多个组件协同工作，共同完成从权限声明到硬件访问的整个生命周期。

从 Android16 的源码来看，一个 Runtime Permission（如 CAMERA、RECORD_AUDIO、ACCESS_FINE_LOCATION）的生命周期大致可以分为 **Install（安装）、Grant（授权）、Check（检查）和 Execute（执行）** 四个阶段，每个阶段承担不同的职责。

## ① Install —— 建立权限定义（Permission Definition）

生命周期开始于应用安装阶段。当用户安装 APK 时，系统首先解析 **AndroidManifest.xml** 中声明的 `<uses-permission>`、`<permission>` 等标签，由 **ParsingPackageUtils** 完成 Manifest 解析，并生成 `ParsedPackage`。随后 **PackageManagerService** 将解析结果交给 **PermissionManagerServiceImpl**，注册到 **PermissionRegistry** 中，形成系统的权限定义（Permission Definition）。

这一阶段解决的问题是：**Android 系统有哪些权限？某个应用声明了哪些权限？**需要注意的是，此时只是建立了权限定义，并没有产生任何授权状态。

---

## ② Grant —— 建立授权状态（Runtime Permission State）

对于危险权限（Dangerous Permission），应用第一次访问相关资源时，需要经过运行时授权。应用调用 `requestPermissions()` 后，由 **PermissionController** 弹出授权对话框，用户点击"允许"或"拒绝"后，结果通过 **PermissionManagerService** 和 **PermissionManagerServiceImpl** 更新到系统权限状态中，并最终持久化保存。

这一阶段建立的是：**某个用户（User）是否授予了某个应用某项权限。**因此，Permission Definition 与 Runtime Permission State 是两个完全不同的概念：前者描述"权限是什么"，后者描述"权限是否已授权"。

---

## ③ Check —— 多层权限检查（Permission Enforcement）

当应用真正调用 Camera、Microphone 或 Location 等系统能力时，仅仅拥有运行时权限并不足够。系统会进入权限检查阶段，由对应的系统服务（如 CameraService、AudioService、LocationManagerService）依次完成多层校验。

在 Android16 中，一次完整的权限检查通常包括以下几个方面：

- **PermissionManagerService**：检查应用是否拥有对应权限；
- **AppOpsService**：检查当前操作（Operation）是否允许执行，实现动态权限控制；
- **SensorPrivacyService**：检查全局传感器隐私开关（如摄像头、麦克风是否被系统禁用）。

只有所有检查均通过，系统才会继续执行后续流程；任何一层检查失败，请求都会被拒绝。

---

## ④ Execute —— 真正访问硬件

通过权限检查后，请求进入真正的执行阶段。以 Camera 为例，请求将从 **CameraService** 继续传递到 **Camera Provider**、**Camera HAL**，最终通过 Linux Kernel Driver 与摄像头硬件通信；录音和定位也遵循类似的调用路径，最终分别访问麦克风和 GNSS 等硬件设备。

这一阶段解决的问题是：

**权限验证通过后，如何真正完成硬件访问。**

因此，权限管理并不是访问硬件的终点，而是整个访问流程中的安全控制环节。

---

## 生命周期总结

从整体来看，Android16 权限框架遵循了一条清晰的职责链：

**Install（建立权限定义） → Grant（建立授权状态） → Check（权限与策略校验） → Execute（访问系统资源）**

其中，每个阶段都有明确的职责边界：

- **Install** 负责"权限从哪里来"；
- **Grant** 负责"权限授给谁"；
- **Check** 负责"是否允许此次访问"；
- **Execute** 负责"真正访问系统资源和硬件"。

这四个阶段共同构成了 Android16 权限管理的完整生命周期，也是后续整个系列文章的主线。接下来的内容将以这张生命周期图为导航，逐步深入分析每一个阶段背后的 Framework 源码实现、关键数据结构以及设计思想。
