原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483843&idx=1&sn=bb4238e074802c77c1e473b6d3532528&chksm=c3d6b486f4a13d901d5f6f899a94d90d4d22f60b32e4caca70f7bce7fb454f01b014567a56bb

# Android权限管理3 - 权限安装

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-17 18:30

![封面图](Android权限管理3_-_权限安装_img_02.jpg)


## 背景说明

APK 安装时的权限处理负责将 AndroidManifest.xml 中声明的权限信息提取、验证、注册到系统中，为后续的权限检查和授权决策提供数据基础。

## 解决的问题

1. **权限定义注册**：APK 中可通过 `<permission>` 标签定义新权限。安装时必须将这些定义注册到系统全局权限表中。
2. **权限声明记录**：APK 中通过 `<uses-permission>` 声明的权限需要记录，供后续授权流程使用。
3. **权限冲突检测**：多个 APK 可能定义同名权限，需检测冲突并按规则裁决。
4. **签名权限验证**：signature 级别权限需要验证签名一致性。
5. **权限状态初始化**：新安装的包需要初始化其权限授予状态。

## 核心职责

| 职责 | 说明 |
| --- | --- |
| 权限定义解析 | 从 AndroidManifest.xml 解析 `<permission>`、`<permission-tree>`、`<permission-group>` 标签 |
| 权限声明解析 | 从 AndroidManifest.xml 解析 `<uses-permission>` 标签 |
| 权限注册 | 将权限定义写入系统全局权限表 |
| 权限冲突裁决 | 当多个包定义同名权限时，按系统 > 签名优先级裁决 |
| 权限状态初始化 | 为新安装包初始化权限授予/拒绝状态 |

## 上游模块

| 模块 | 说明 |
| --- | --- |
| PackageInstaller / ADB / App Store | 触发安装的外部入口 |
| PackageManagerService | 安装流程的主调度器 |
| PackageParser2 | APK 清单文件解析 |

## 下游模块

| 模块 | 说明 |
| --- | --- |
| PermissionManagerService (PermissionService) | 权限状态存储和查询 |
| AppOpsManager | AppOp 权限的执行 |
| ActivityManagerService | 进程启动时的权限检查 |
| Settings.apk / PermissionController | 用户可见的权限管理 UI |

## 关键设计决策

1. **以新系统为主的权限架构**：Android 16 以新权限系统（`PermissionService` / `AccessCheckingService` / `AppIdPermissionPolicy`）为唯一主数据源。`writeLegacyPermissionsTEMP()` 从新系统读取权限定义，转换为旧格式后填入 `packages.xml` 以保持向后兼容。旧系统（`LegacyPermissionManagerService` / `PermissionRegistry`）仅提供读取兼容 API。`writeLegacyPermissionStateTEMP()` 已是空方法，权限授予状态不再写入旧系统。
2. **权限定义优先级**：系统应用可以覆盖非系统应用的同名权限定义；系统应用之间不能互相覆盖。
3. **权限树机制**：`<permission-tree>` 定义了权限命名空间，只有对应包的动态权限才能添加到该命名空间下。
4. **拆分权限**：运行时权限拆分（如 LOCATION → ACCESS_FINE_LOCATION + ACCESS_BACKGROUND_LOCATION）通过 `SplitPermissionInfo` 机制处理。

## 总体架构

![权限安装总体架构](Android权限管理3_-_权限安装_img_01.svg)

权限安装总体架构

## 核心组件表

| 组件 | 职责 | 调用者 | 输出 | 源码位置 |
| --- | --- | --- | --- | --- |
| `PackageManagerService` | 安装流程总调度，持有锁管理、Settings 引用 | ADB/PackageInstaller/App Store | 安装结果 | `frameworks/base/services/core/java/com/android/server/pm/PackageManagerService.java` |
| `InstallPackageHelper` | 安装核心逻辑：解析→扫描→调和→提交 | `PackageManagerService` | `AndroidPackage`, `PackageSetting` | `frameworks/base/services/core/java/com/android/server/pm/InstallPackageHelper.java` |
| `PackageParser2` | 解析 APK 的 AndroidManifest.xml | `InstallPackageHelper` | `ParsedPackage` | `frameworks/base/core/java/com/android/internal/pm/parsing/PackageParser2.java` |
| `ParsingPackageUtils` | 清单文件解析工具，处理 `<permission>` / `<uses-permission>` 等标签，调用 `ParsedPermissionUtils` 创建数据对象 | `PackageParser2` | 填充 `ParsingPackage` 各字段 | `frameworks/base/core/java/com/android/internal/pm/pkg/parsing/ParsingPackageUtils.java` |
| `ScanPackageUtils` | 扫描验证包（含权限合法性检查） | `InstallPackageHelper` | `ScanResult` | `frameworks/base/services/core/java/com/android/server/pm/ScanPackageUtils.java` |
| `ReconcilePackageUtils` | 调和扫描数据与已有数据的一致性 | `InstallPackageHelper` | `ReconciledPackage` | `frameworks/base/services/core/java/com/android/server/pm/ReconcilePackageUtils.java` |
| `PermissionManagerService` | 新旧权限系统桥接，提供统一接口 | `PackageManagerService` / `Installer` | 权限状态 | `frameworks/base/services/core/java/com/android/server/pm/permission/PermissionManagerService.java` |
| `LegacyPermissionManagerService` | 旧版权限管理，向后兼容 | `PermissionManagerService` | 权限注册/查询 | `frameworks/base/services/core/java/com/android/server/pm/permission/LegacyPermissionManagerService.java` |
| `PermissionRegistry` | 旧权限系统注册表（纯内存数据结构），不负责持久化 | `LegacyPermissionManagerService` | 权限查询/存储 | `frameworks/base/services/core/java/com/android/server/pm/permission/PermissionRegistry.java` |
| `PermissionService` | 新权限系统核心实现 (Kotlin) | `PermissionManagerService` | 权限注册/状态变更 | `frameworks/base/services/permission/java/com/android/server/permission/access/permission/PermissionService.kt` |
| `AccessCheckingService` | 新权限系统的状态访问/变更入口 | `PermissionService` | 状态读/写 | `frameworks/base/services/permission/java/com/android/server/permission/access/AccessCheckingService.kt` |
| `AppIdPermissionPolicy` | 权限策略中心：注册权限定义、评估权限状态、冲突裁决 | `PermissionService` | 权限注册/变更通知 | `frameworks/base/services/permission/java/com/android/server/permission/access/permission/AppIdPermissionPolicy.kt` |
| `AppIdPermissionPersistence` | 新权限持久化，写 `access.abx` (Binary XML) | `AppIdPermissionPolicy` | 持久化文件 | `frameworks/base/services/permission/java/com/android/server/permission/access/permission/AppIdPermissionPersistence.kt` |
| `Settings` | 负责将包状态序列化写入 `packages.xml`（ABX），权限定义从新系统同步 | `PackageManagerService` | `packages.xml` | `frameworks/base/services/core/java/com/android/server/pm/Settings.java` |
| `ParsingPackage` | 解析过程中的可变构建目标，通过 `addPermission()` / `addUsesPermission()` 累积权限对象 | `ParsingPackageUtils` | 组装中的包数据 | `frameworks/base/core/java/com/android/internal/pm/pkg/parsing/ParsingPackage.java` |
| `AndroidPackage` | 解析完成后的不可变只读接口，`ParsedPackage extends AndroidPackage` | `InstallPackageHelper` / `AppIdPermissionPolicy` | 只读包视图 | `frameworks/base/core/java/com/android/server/pm/pkg/AndroidPackage.java` |
| `ParsedPermissionImpl` | `<permission>` 解析后的数据对象，由 `ParsedPermissionUtils.parsePermission()` 创建 | `ParsingPackageUtils` | 权限定义对象 | `frameworks/base/core/java/com/android/internal/pm/pkg/component/ParsedPermissionImpl.java` |
| `ParsedUsesPermissionImpl` | `<uses-permission>` 解析后的数据对象 | `ParsingPackageUtils` | 权限声明对象 | `frameworks/base/core/java/com/android/internal/pm/pkg/component/ParsedUsesPermissionImpl.java` |
| `PermissionManager` | 运行时权限操作（grant/check/revoke），不参与 APK 安装流程 | App 进程 | 权限操作结果 | `frameworks/base/core/java/android/permission/PermissionManager.java` |

**图例：** 实线箭头 `→` = 调用流（Call Flow），虚线箭头 `-.->` = 数据流（Data Flow）

## 组件说明

### InstallPackageHelper

安装流程的编排者。安装不是一个简单的事务性操作——它涉及解析、扫描、签名验证、权限注册、Dex优化、数据迁移等多个步骤，且这些步骤有严格的执行顺序和错误回滚要求。`InstallPackageHelper` 将这些步骤编排成：`prepare → scan → reconcile → commit → postInstall` 的流水线。

> 为什么不能由 `PackageManagerService`直接执行？ PMS 类已超 9000 行，职责过多。Helper 模式将安装逻辑分离到独立类，便于测试和维护。

### PackageParser2

APK 格式的解析器 v2。为什么需要 v2？旧的 `PackageParser` 混合了解析逻辑和业务逻辑（如权限验证），难以维护。v2 将解析结果抽象为 interface (`ParsedPackage`)，实现了数据与逻辑的分离。

> 为什么不能由 `PackageParser2` 直接创建 `ParsedPermissionImpl`？ 实际创建在 `ParsedPermissionUtils.parsePermission()`（`ParsedPermissionUtils.java:57`），`PackageParser2` 通过 `ParsingPackageUtils` 委托调用。单一职责原则：解析器只管编排，具体标签解析由 Utils 完成。

### PermissionService (new) vs LegacyPermissionManagerService (old)

Android 在 Q/R 版本开始迁移权限系统到独立的 Permission 模块。新系统 (`PermissionService`) 将权限数据从 `settings.xml` 迁移到独立的存储，用 Kotlin 编写，使用了 IndexedMap 等高效数据结构。旧系统向后兼容。

> 为什么不能直接删除旧系统？ 权限数据已持久化在 `packages.xml` 中，涉及数百万设备。通过桥接层 (`PermissionManagerService`) 逐步迁移，旧系统保持只读兼容。

### AppIdPermissionPolicy

权限策略的中心。它定义了：

- 权限如何注册 (`addPermissions`)
- 权限冲突如何裁决 (系统应用优先)
- 权限状态如何评估 (`evaluatePermissionStateForAllPackages`)
- 隐式权限继承 (`inheritImplicitPermissionStates`)

> 为什么不能由 `PermissionService`直接实现？ 策略逻辑独立于服务生命周期管理。`PermissionService` 是接入层（处理 IPC、生命周期），`AppIdPermissionPolicy` 是纯策略逻辑，可独立测试。

### AppIdPermissionPersistence

为什么需要单独的持久化组件？持久化涉及文件 I/O、原子写入、格式版本管理。与策略逻辑耦合会使代码难以测试。分离后，策略层不感知存储格式。

### ParsingPackage → AndroidPackage (不可变对象)

为什么需要两步？解析阶段需要大量修改对象状态，不可变对象会频繁创建中间对象。安装完成后，包数据被多线程读取（权限检查、Intent 解析），不可变对象天然线程安全，无需每次加锁。

### 新旧权限系统分工

| 功能 | 旧系统 (LegacyPermission) | 新系统 (PermissionService) |
| --- | --- | --- |
| 权限定义注册 | ✅ PermissionRegistry.addPermission() | ✅ AppIdPermissionPolicy.addPermissions() |
| 权限状态存储 | ✅ LegacyPermissionState | ✅ SystemState / UserState |
| 权限检查 | ❌ (委托给新系统) | ✅ AccessCheckingService |
| 持久化 | packages.xml (权限定义从新系统同步) | access.abx (主数据源) |
