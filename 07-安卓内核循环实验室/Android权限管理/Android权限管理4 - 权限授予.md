原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483849&idx=1&sn=1af4fa8d7dade0e13962de40d1e46bba&chksm=c3d6b48cf4a13d9a1911f421b6d526e38490a0b92c7911dd59660557c9988b4b34413254dc51

# Android权限管理4 - 权限授予

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-19 21:30

![封面图](Android权限管理4_-_权限授予_img_02.jpg)


## 背景说明

APK 安装时完成了权限**定义**的注册（permissions）和权限**状态**的初始化（user-permissions）。安装后，用户或系统需要动态地改变权限的授予状态——这就是权限授权（Grant）和撤销（Revoke）阶段。

## 解决的问题

1. **用户主动授权**：用户通过 Settings UI 对 runtime 权限（dangerous 级别）点击 "允许" 或 "拒绝"
2. **系统自动授权**：系统根据策略自动授予/撤销权限（如 pre-grant、auto-revoke）
3. **一次性权限**：Android 11+ 的 "仅本次允许" 机制，App 切换到后台后自动撤销
4. **受限权限**：`FLAG_HARD_RESTRICTED` / `FLAG_SOFT_RESTRICTED` 权限的额外授权控制
5. **权限状态持久化**：授予/撤销后，权限状态必须同步写入新系统（access.abx）和旧系统兼容文件（packages.xml、runtime-permissions.xml）
6. **角色权限**：RoleManager 通过角色分配间接授权（如 Browser、SMS 角色）
7. **AppOp 联动**：部分运行时权限同时控制 AppOp，grant/revoke 需要同步 AppOp 模式

## 核心职责

| 职责 | 说明 |
| --- | --- |
| 运行时权限授予 | 将指定包/用户的某个 runtime 权限设置为 GRANTED |
| 运行时权限撤销 | 将指定包/用户的某个 runtime 权限设置为 DENIED |
| 一次性权限管理 | 设置 FLAG_ONE_TIME 标志，App 切后台后自动撤销 |
| 受限权限豁免 | 管理 INSTALLER_EXEMPT / UPGRADE_EXEMPT 等豁免标志 |
| 权限状态评估 | 评估每个包/用户的权限最终授予状态（考虑签名、系统权限等） |
| 权限状态持久化 | 将变更写入 access.abx + packages.xml + runtime-permissions.xml |
| AppOp 同步 | 同步更新与权限关联的 AppOp 模式 |
| 权限授予回调 | 通知 Role、CompanionDevice 等观察者权限状态已变更 |

## 上游模块

| 模块 | 说明 |
| --- | --- |
| PermissionController (Settings) | 用户在 Settings UI 操作触发 grant/revoke |
| RoleManager | 角色分配触发关联权限授予 |
| PackageInstaller | 安装时 pre-grant 权限（通过 onPackageInstalled） |
| App 自身 | `requestPermissions()` 弹出系统授权对话框 |
| AutoRevoke 机制 | 系统定期检查未使用的权限并自动撤销 |
| CompanionDeviceManager | 配对设备时授予关联权限 |

## 下游模块

| 模块 | 说明 | AppOpsManager |
| --- | --- | --- |
| 权限关联的 AppOp 模式同步更新 | ActivityManagerService | 进程启动时权限检查（读取授予状态） |
| NotificationManagerService | 权限撤销后的通知提示 | PermissionController (Settings) |
| 授权后更新 UI 状态 | App 进程 | 通过 `checkSelfPermission()` 读取最新授予状态 |

## 关键设计决策

1. **新系统为主 + 旧系统兼容输出**：授权状态变更以新系统（SystemState/UserState → access.abx）为主数据源，旧系统文件（packages.xml、runtime-permissions.xml）由 Settings 从自身数据独立写入。`writeLegacyPermissionStateTEMP()` 已是空方法，不再从新系统同步权限状态到旧系统。
2. **mutateState 原子写入**：grant/revoke 操作通过 `AccessCheckingService.mutateState{}` 闭包批量更新 UserState.appIdPermissionFlags，退出时自动触发持久化。
3. **FLAG_PERMISSION_GRANTED 位掩码**：每个权限在每个用户/包的授予状态是一个 32-bit 整数，其中 `FLAG_PERMISSION_GRANTED` (1<<0) 是最核心的标志位。其他标志位控制 USER_SET、USER_FIXED、ONE_TIME 等语义。
4. **受限权限多层豁免**：HARD_RESTRICTED 权限默认拒绝，需要通过豁免标志（INSTALLER_EXEMPT、UPGRADE_EXEMPT、ROLE_EXEMPT 等）才能授予。
5. **一次性权限自动撤销**：带有 `FLAG_ONE_TIME` 的授予状态在 App 进入后台一定时间后自动清除。
6. **签名/系统权限不可动态改变**：`signature` 和 `internal` 级别权限不受 grantRuntimePermission/revokeRuntimePermission 影响——它们的状态由包签名和系统属性决定。

## 总体架构

![权限授予总体架构](Android权限管理4_-_权限授予_img_01.svg)

权限授予总体架构

## 核心组件表

| 组件 | 职责 | 调用者 | 输出 | 源码位置 |
| --- | --- | --- | --- | --- |
| `PermissionManager` | 运行时权限 API（grant/revoke/check），Binder 客户端 | App / Settings | Binder 调用 | `frameworks/base/core/java/android/permission/PermissionManager.java` |
| `PermissionManagerService` | 权限管理 Binder 桩（IPermissionManager.Stub），桥接到 PermissionService | Settings / PermissionController | 权限操作结果 | `frameworks/base/services/core/java/com/android/server/pm/permission/PermissionManagerService.java` |
| `PermissionService` | 权限 grant/revoke 业务逻辑 (Kotlin)，实现 PermissionManagerServiceInterface | `PermissionManagerService` (LocalServices) | 权限状态变更 | `frameworks/base/services/permission/java/com/android/server/permission/access/permission/PermissionService.kt` |
| `AccessCheckingService` | 状态变更核心，提供 mutateState 原子更新 + onStateMutated 回调 | `PermissionService` | 状态读/写 | `frameworks/base/services/permission/java/com/android/server/permission/access/AccessCheckingService.kt` |
| `AppIdPermissionPolicy` | 权限策略中心：grant/revoke 逻辑、状态评估、标志位管理 | `AccessCheckingService` (mutateState) | 更新 UserState.appIdPermissionFlags | `frameworks/base/services/permission/java/com/android/server/permission/access/permission/AppIdPermissionPolicy.kt` |
| `AppIdAppOpPolicy` | AppOp 与权限联动：grant 时同步 setAppOpMode() | `AccessCheckingService` (mutateState) | AppOp 模式变更 | `frameworks/base/services/permission/java/com/android/server/permission/access/approps/AppIdAppOpPolicy.kt` |
| `AppIdPermissionPersistence` | 新权限持久化，写 access.abx (Binary XML) | `AppIdPermissionPolicy` | 持久化文件 | `frameworks/base/services/permission/java/com/android/server/permission/access/permission/AppIdPermissionPersistence.kt` |
| `AccessPersistence` | 持久化调度（同步/异步），AtomicFile 管理 | `AccessCheckingService` | 文件 I/O | `frameworks/base/services/permission/java/com/android/server/permission/access/AccessPersistence.kt` |
| `Settings` | 旧系统权限状态持久化，写 runtime-permissions.xml (Text XML) | `PackageManagerService` | runtime-permissions.xml | `frameworks/base/services/core/java/com/android/server/pm/Settings.java` |

**图例：** 实线箭头 `→` = 调用流（Call Flow），虚线箭头 `-.->` = 数据流（Data Flow）

### PermissionManager (Framework API)

App 和 Settings UI 运行在不同的进程中，不能直接调用 system_server 内的方法。`PermissionManager` 封装了 Binder IPC 细节，提供同步/异步的 grantRuntimePermission / revokeRuntimePermission / checkSelfPermission API。

### PermissionManagerService → PermissionService 桥接

**为什么分两层：** 同安装阶段——`PermissionManagerService` 是 Binder 层（处理 IPC 反序列化、调用者身份验证），`PermissionService` 是纯业务逻辑（在 Permission APEX 中，独立编译测试）。

### AccessCheckingService.mutateState

grant/revoke 不是单一操作——它同时涉及权限状态、AppOp 模式、状态评估、持久化。`mutateState{}` 提供一个原子闭包，所有变更批量提交：①深拷贝 ②执行所有 scheme 变更 ③persistence.write ④原子替换引用 ⑤回调。Grant 若不原子化，可能出现"权限已授予但 AppOp 未更新"的半状态。

### AppIdPermissionPolicy

**为什么不能由 PermissionService 直接实现：** 策略逻辑独立于服务生命周期。grant 不是简单的"设置一个 Flag"，它还要验证限制条件（受限权限检查、一次性权限处理、AppOp 联动），这些是纯策略逻辑，与 IPC/生命周期无关。

### AppIdAppOpPolicy

**为什么需要单独的策略：** AppOp 和 Permission 是两套独立的权限模型，但部分 runtime 权限同时控制 AppOp（如 CAMERA → OP_CAMERA）。grant 权限时必须同步设置 AppOp 为 MODE_ALLOWED，否则即使 Permission 是 GRANTED，AppOp 层可能仍拒绝访问。

### Settings.writeAllRuntimePermissionsLPr

**为什么旧系统还需要写 runtime-permissions.xml：** 旧格式仍被部分系统组件回退读取。grant 后 `AccessCheckingService.onStateMutated()` 回调触发 `Settings.writeAllRuntimePermissionsLPr()`
