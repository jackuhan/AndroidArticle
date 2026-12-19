原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483833&idx=1&sn=53bdac28b387c6bc4bda06e272e25378&chksm=c3d6b4fcf4a13dea36d5cfba8f84ccb2f5374240738230c814da5fe52be835add8daa8e6c85b

# Android权限管理1 - 总体架构说明

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-10 18:24

![封面图](Android权限管理1_-_总体架构说明_img_02.jpg)


![Android权限管理总体架构](Android权限管理1_-_总体架构说明_img_01.jpg)

Android权限管理总体架构

Android 16 的权限管理采用**"声明 → 注册 → 授权 → 校验 → 执行 → 审计"**的分层设计。整个权限系统由 **Permission Framework、AppOps、PermissionController、Linux UID/GID、SELinux** 等多个模块共同组成，既保证了应用权限管理的灵活性，也保证了系统安全。

整套框架可以分为以下几个部分。

### 1. AndroidManifest.xml —— 权限声明入口

每个应用首先通过 **AndroidManifest.xml** 描述自身需要的权限，包括：

- `<uses-permission>`：声明需要使用的系统权限；
- `<permission>`：定义应用自定义权限；
- `android:permission`：为 Activity、Service、Provider 等组件设置访问保护。

这些声明在应用安装阶段由 **PackageManagerService** 解析，并注册到系统权限管理框架中。

---

### 2. PackageManagerService —— 权限安装与解析入口

**PackageManagerService（PMS）** 是应用安装与包管理的核心服务。

在应用安装过程中，它负责：

- 解析 APK Manifest；
- 解析权限声明；
- 创建 Package 对象；
- 初始化权限数据；
- 启动 PermissionManagerService。

PMS 本身并不负责具体权限判断，而是承担整个权限系统的协调者角色。

---

### 3. SystemConfig —— 系统权限配置加载器

系统启动时，PackageManagerService 会首先初始化 **SystemConfig**。

SystemConfig 会扫描多个分区下的 XML 配置，例如：

- `/system/etc/permissions/platform.xml`
- `/system_ext/etc/permissions/*.xml`
- `/vendor/etc/permissions/*.xml`
- `/product/etc/permissions/*.xml`
- `/apex/*/etc/permissions/*.xml`

这些配置定义了：

- 系统权限（Permission）；
- Linux GID 映射；
- Split Permission；
- Privileged Permission；
- Feature、Library 等系统能力。

解析完成后，这些信息会被注册到 PermissionRegistry 中。

---

### 4. PermissionRegistry —— 权限定义注册中心

**PermissionRegistry** 是权限系统的内存数据库。

它保存的是**权限定义**，而不是权限授予状态，包括：

- 所有 Permission 定义；
- Permission Tree；
- Permission Group；
- 与 AppOps 关联的权限信息。

它相当于整个权限系统的"字典"，记录了系统中有哪些权限以及它们的属性。

---

### 5. PermissionManagerService —— 权限管理 Binder 服务

PermissionManagerService 是 Android 权限框架的 Binder 服务入口（`permissionmgr`）。

Framework 层所有权限相关 API 最终都会调用它，例如：

- `checkPermission()`
- `checkUidPermission()`
- `grantRuntimePermission()`
- `revokeRuntimePermission()`

它本身主要负责 Binder 接口转发，真正的权限逻辑由 PermissionManagerServiceImpl 实现。

---

### 6. PermissionManagerServiceImpl —— 权限核心实现

PermissionManagerServiceImpl 是 Android16 权限管理的核心。

它负责：

- 权限检查；
- Runtime Permission 授权与撤销；
- 权限 Flag 管理；
- UID 对应 GID 计算；
- 权限状态更新。

同时，它还管理多个权限子模块，包括：

- Settings
- DefaultPermissionGrantPolicy
- PermissionAllowlist
- OneTimePermissionUserManager

可以认为，它是真正的权限业务处理中心。

---

### 7. Settings.java 与 packages.xml —— 权限持久化

权限状态不会保存在 PermissionRegistry 中。

Android16 使用 **Settings.java** 统一负责权限数据的持久化，并最终写入：

```
/data/system/packages.xml
```

其中保存了：

- 每个应用已授予的权限；
- 权限 Flags；
- 用户状态；
- GID 信息等。

系统启动时又会重新读取 packages.xml 恢复权限状态。

---

### 8. DefaultPermissionGrantPolicy —— 默认授权策略

部分系统应用在首次启动时无需弹窗即可获得权限，例如：

- 默认拨号器；
- 默认短信；
- 默认浏览器；
- 系统输入法等。

这些默认授权策略由 **DefaultPermissionGrantPolicy** 完成，实现系统角色权限的自动授予。

---

### 9. PermissionAllowlist —— 特权权限白名单

Android 对 Privileged App 建立了专门的权限白名单。

PermissionAllowlist 管理来自：

- system
- vendor
- product
- system_ext
- apex

等多个分区的 Privileged Permission 配置。

它决定哪些系统应用允许申请 Signature/Privileged 权限。

---

### 10. OneTimePermissionUserManager —— 一次性权限管理

Android11 引入了"仅本次允许"权限。

Android16 继续由 OneTimePermissionUserManager 管理其生命周期，包括：

- 授权记录；
- 前后台监听；
- 自动撤销；
- 会话结束回收权限。

它保证一次性权限不会长期保留。

---

### 11. PermissionController —— 权限交互界面（APEX）

PermissionController 是一个独立的系统 APEX 模块。

用户看到的所有权限 UI 都来自它，例如：

- Runtime Permission 弹窗；
- 权限设置页面；
- 权限使用记录；
- 一次性权限页面。

当用户点击"允许"或"拒绝"时，它会通过 Binder 调用 PermissionManagerService 完成最终授权。

---

### 12. PermissionPolicyService —— 权限策略协调者

PermissionPolicyService 不直接负责权限授予，而是负责权限状态与系统策略的同步。

它会监听：

- Package 安装卸载；
- Runtime Permission 变化；
- Role 变化；
- AppOps 状态变化。

并负责维护权限与 AppOps 状态的一致性。

---

### 13. AppOpsService —— 权限后的第二道控制

即使某项 Runtime Permission 已经授予，系统仍可能拒绝实际操作。

这是因为 Android 引入了 **AppOpsService**。

AppOps 可以针对每项敏感操作单独设置模式，例如：

- MODE_ALLOWED
- MODE_IGNORED
- MODE_FOREGROUND
- MODE_ERRORED

Camera、Microphone、Location 等服务都会在真正执行前再次检查 AppOps，因此它常被称为**权限之后的第二道安全防线**。

---

### 14. RoleManagerService —— 默认角色管理

RoleManagerService 管理系统角色，例如：

- 默认浏览器；
- 默认拨号器；
- 默认短信；
- 默认钱包等。

角色发生变化后，它会通知 PermissionPolicyService 和 PermissionManagerService，同步更新默认权限。

---

### 15. Zygote 与 Linux 安全机制

权限不仅存在于 Framework。

应用进程由 **Zygote** fork 创建时，会注入：

- UID/GID；
- Linux Capabilities；
- SELinux Context。

这些安全属性会一直伴随应用进程。

---

### 16. Kernel —— 最终安全边界

Android 权限最终依赖 Linux 内核实现。

内核负责：

- Binder Driver 传递调用者 UID/PID；
- Linux UID/GID 权限控制；
- SELinux MAC 强制访问控制；
- Capabilities 能力控制。

Framework 的权限检查决定"是否允许调用"，而内核则负责"是否真正能够访问资源"，共同构成 Android 权限体系的最后一道安全防线。

---

### 总结

从 AndroidManifest 中的权限声明开始，到 PackageManagerService 的解析、PermissionManagerService 的授权管理、PermissionController 的用户交互、AppOps 的动态控制，再到 Linux 内核的 UID/GID 和 SELinux 强制访问控制，Android16 构建了一套层次清晰、职责分离的权限管理体系。整个流程形成了 **"声明 → 注册 → 授权 → 校验 → 执行 → 审计"** 的完整闭环，既保证了应用开发的便利性，也为系统安全提供了多层防护。
