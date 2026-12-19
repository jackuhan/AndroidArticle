原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483858&idx=1&sn=2d8fa1a3fd915b15d74b9d8b94d8ccd9&chksm=c3d6b497f4a13d8104f4586f9da52b7c14e8ba6441ad7c47c29408c4de5dfd84c8cc6a2ada0e

# Android权限管理5 - 权限检查

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-20 21:00

![封面图](Android权限管理5_-_权限检查_img_02.jpg)


## 背景说明

**权限检查（Permission Check）** 是 Android 权限系统中调用频率最高的子系统。它回答一个核心问题："某个进程/包/UID 是否拥有某项权限？" 与权限安装（"权限注册到系统"）和权限授权（"权限授予给某个包"）不同，权限检查是 **纯读取操作**——不修改任何状态，不写任何磁盘，不持有任何锁。

## 为什么需要权限检查？

| 问题 | 说明 |
| --- | --- |
| **访问控制** | Android 是权限分离的多任务操作系统。任何受保护的资源（摄像头、通讯录、位置）在被访问前必须验证调用方是否持有对应权限。 |
| **API 边界保护** | Framework API 在暴露给 App 之前必须进行权限校验。例如 `getInstalledPackages()` 需要 `GET_PACKAGES` 权限。 |
| **组件保护** | Activity/Service/BroadcastReceiver/ContentProvider 的访问控制通过权限检查实现。未授权 App 不能启动受保护的组件。 |
| **数据通道保护** | ContentProvider CRUD 操作、startDataDelivery 等数据通道在读写前需要权限校验。 |
| **多设备隔离** | Android 16 引入 device-aware permission，同一权限在不同设备（默认设备 vs AR 眼镜）上有独立授权状态，检查时必须区分设备。 |

## 核心职责

1. **UID 权限检查** — 给定 UID + 权限名，判断该 UID 是否持有该权限
2. **包权限检查** — 给定包名 + 权限名，判断该包在指定用户下是否持有该权限
3. **组件权限检查** — 除了权限检查，还判断 owningUid / exported 等组件级安全规则
4. **权限缓存** — 客户端 `PropertyInvalidatedCache` 缓存检查结果，减少 Binder IPC
5. **Fuller Permission 继承** — `ACCESS_COARSE_LOCATION` 自动继承 `ACCESS_FINE_LOCATION` 的授予状态
6. **即时应用限制** — Instant App 只能使用标记为 `isInstant` 的权限
7. **已放弃权限检测** — App 可通过 `renouncedPermissions` 声明放弃某些权限
8. **多设备权限** — Device-aware permission 按设备 ID 独立检查

## 上游模块

| 上游模块 | 典型调用 | 说明 |
| --- | --- | --- |
| **App 进程** (`ContextImpl`) | `checkSelfPermission()` | App 检查自身权限 |
| **System Services** (AMS/WMS/PMS) | `checkComponentPermission()` | 组件访问控制 |
| **ContentProvider** | `checkPermissionForDataDelivery()` | 数据通道权限验证 |
| **Binder 调用** | `checkCallingPermission()` | 验证 Binder 调用方身份 |
| **Settings/PermissionController** | `checkPermission()` | UI 展示权限状态 |
| **AppOps** | `checkPermission()` / `isAppOpGranted()` | AppOp 操作前验证 |

## 下游模块（被调用）

| 下游模块 | 说明 |
| --- | --- |
| **PermissionService** (`checkUidPermission` / `checkPermission`) | 新系统权限检查入口，最终裁决 |
| **AppIdPermissionPolicy** (`getPermissionFlags`) | 读 `state.userStates` 三级 IndexedMap 获取 flag |
| **DevicePermissionPolicy** (`getPermissionFlags`) | 多设备场景的 flag 读取 |
| **PermissionFlags** (`isPermissionGranted`) | flags 位掩码判定：GRANTED 还是 DENIED |
| **SystemConfig** (`systemPermissions`) | 系统 UID 的静态权限映射 |
| **ActivityManagerService** | 旧路径：缓存层通过 AMS 中转进入新系统 |

## 与授权/安装阶段的关键区别

| 维度 | 安装（Install） | 授权（Grant） | **检查（Check）** |
| --- | --- | --- | --- |
| 操作类型 | 写入 | 写入 | **只读** |
| 是否持锁 | `synchronized(lock)` 在 install 路径 | `synchronized(stateLock)` | **无锁** |
| 使用 API | `mutateState{}` | `mutateState{}` | `getState{}` |
| 持久化 | `access.abx` + `runtime-permissions.xml` | `access.abx` | **不写盘** |
| 调用频率 | 低（安装/卸载时） | 中（用户操作） | **极高（每次 API 调用）** |
| 缓存策略 | 无客户端缓存 | 无客户端缓存 | **2048 条 PropertyInvalidatedCache** |
| 返回结果 | N/A | N/A | **GRANTED(0) / DENIED(-1)** |

## 关键设计决策

1. **读写分离** — 读操作（check）走 `getState()`，无需 `synchronized`；写操作（grant/revoke）走 `mutateState{}`，持有 `stateLock`。通过 JVM `@Volatile` 引用保证可见性。
2. **CoW 一致性** — Copy-on-Write 保证读操作永远看到完整的旧状态或完整的新状态，绝不会看到半更新状态。
3. **客户端缓存** — `PropertyInvalidatedCache` 在 App 进程侧缓存结果。缓存失效由 system_server 在状态变更时广播。
4. **两次 Binder IPC** — UID 检查路径：App → `ActivityManagerService`（Binder #1）→ `ActivityManager.checkComponentPermission()` → `IPermissionManager.checkUidPermission()`（Binder #2，system_server 内本地调用）。
5. **位掩码判定** — 32-bit flags 通过 `isPermissionGranted()` 按优先级判定（PURPOSE_REVOKED → INSTALL_GRANTED → ... → RUNTIME_GRANTED → 默认 DENIED）。
6. **Fuller Permission** — 权限继承机制：持有 `ACCESS_FINE_LOCATION` 自动满足 `ACCESS_COARSE_LOCATION`。

*基于 Android 16 (android-16.0.0_r4) 源码分析*

## 总体架构

![权限检查总体架构](Android权限管理5_-_权限检查_img_01.svg)

权限检查总体架构
- ① App 调用 `checkSelfPermission()` → 进入客户端缓存
- ② 缓存命中 → 直接返回（90%+ 的场景）
- ③ 缓存未命中 → Binder IPC 到 AMS
- ④ AMS → 内部静态检查（pid/deniedPermissions）
- ⑤ AMS → 再调回 `ActivityManager.checkComponentPermission()` → Binder IPC 到 PermissionManagerService
- ⑥ `PermissionService` → `service.getState{}`（**无锁读**）
- ⑦ 读 `@Volatile state` 引用
- ⑧-⑩ 三级 IndexedMap 取 flags
- ⑪ `PermissionFlags.isPermissionGranted(flags)` 判定

## 核心组件表

| 组件 | 层 | 职责 | 调用者 | 输出 | 源码位置 |
| --- | --- | --- | --- | --- | --- |
| `PermissionManager` (static) | Client | 客户侧入口 + 缓存 | `ContextImpl`, `Activity` | `PERMISSION_GRANTED/DENIED` | `android/permission/PermissionManager.java:1854` |
| `ActivityManagerService` | Service | 旧路径中转 + pid/denied 检查 | `PermissionManager`(缓缺失) | `PERMISSION_GRANTED/DENIED` | `am/ActivityManagerService.java:6299` |
| `ActivityManager.checkComponentPermission` (static) | Client | 组件级检查入口 | AMS, WMS, PMS | `PERMISSION_GRANTED/DENIED` | `app/ActivityManager.java:5398` |
| `PermissionManagerService` | Binder 桩 | Binder IPC 适配 + 审计 | `IPermissionManager` 调用方 | 委托给 PermissionService | `permission/PermissionManagerService.java:587` |
| `PermissionService` | 业务逻辑 | checkUidPermission / checkPermission | `PermissionManagerService` | `PERMISSION_GRANTED/DENIED` | `access/permission/PermissionService.kt:553,609` |
| `AccessCheckingService` | 状态管理 | `getState{}` 无锁读 + `mutateState{}` 持锁写 | `PermissionService` | `AccessState` 引用 | `access/AccessCheckingService.kt:303` |
| `AppIdPermissionPolicy` | 策略 | 三级 IndexedMap 读 flags | `PermissionService` | flags (Int) | `access/permission/AppIdPermissionPolicy.kt:1889` |
| `PermissionFlags` | 判定 | `isPermissionGranted(flags)` | `PermissionService` | `Boolean` | `access/permission/PermissionFlags.kt:336` |
| `SystemConfig` | 配置 | 系统 UID 静态权限映射 | `PermissionService` | `Boolean` | `server/SystemConfig.java` |

### PermissionManager (static + Cache)

**为什么需要：** 客户侧缓存避免每次 `checkSelfPermission()` 都发起 Binder IPC。App 可能在一帧内调用数十次权限检查（每个 View 绑定、每个 ContentProvider 操作），没有缓存会导致系统卡顿。

**为什么不能替代：**`PropertyInvalidatedCache` 支持 system_server 推送失效，缓存命中率极高。移到 `ContextImpl` 中会破坏关注点分离。

### ActivityManagerService (旧路径中转)

**为什么需要：** Android 历史遗留——权限检查最早通过 `IActivityManager.checkPermission()` 实现。虽然 Android 12+ 有了 `IPermissionManager`，但旧 API 必须兼容。此外 AMS 中有 pid/deniedPermissions 检查逻辑（`sActiveProcessInfoSelfLocked`），这是 PermissionManagerService 不具备的。

### PermissionFlags.isPermissionGranted()

**为什么需要：** 32-bit flags 需要按优先级判定，不是简单的 `flags & GRANTED != 0`。必须检查 PURPOSE_REVOKED 优先于 INSTALL_GRANTED、RESTRICTION_REVOKED 覆盖 RUNTIME_GRANTED 等。这个判定逻辑必须集中在单一位置，避免分散导致的不一致。

**为什么不能替代：** 如果每个调用方自行解析 flags，会出现不同的判定逻辑，导致安全漏洞。集中到 `object PermissionFlags` 保证所有路径判定一致。

### AccessCheckingService.getState()

**为什么需要：** 读写分离的核心。读操作完全不需要 `synchronized`，仅通过 `@Volatile` 引用读状态。这避免了高频读操作与低频写操作之间的锁竞争。

**为什么不能替代：**`mutateState{}` 需要 deep copy + synchronized，开销远大于直接读引用。如果所有 check 都走 `mutateState{}`，并发性能会大幅下降。

---

## 两条主路径

### 路径 A：UID-based check（App 检查自身权限）

```
App: ContextImpl.checkSelfPermission("android.permission.CAMERA")
  → PermissionManager.checkPermission(perm, myPid, myUid, defaultDevice)
    → [root/system?] → GRANTED (短路)
    → sPermissionCache.query()
      → [缓存命中?] → GRANTED/DENIED (返回)
      → [缓存未命中] → IActivityManager.checkPermissionForDevice() [Binder IPC #1]
        → AMS.checkPermissionForDevice()
          → AMS.checkComponentPermission() [static]
            → pid==MY_PID? → GRANTED
            → deniedPermissions.contains(perm)? → DENIED
            → ActivityManager.checkComponentPermission() [client-side]
              → uid==root/system? → GRANTED
              → UserHandle.isIsolated(uid)? → DENIED
              → isSameApp(uid, owningUid)? → GRANTED
              → !exported? → DENIED
              → perm==null? → GRANTED
              → IPermissionManager.checkUidPermission() [Binder IPC #2]
                → PermissionService.checkUidPermission()
                  → service.getState { isPermissionGranted(...) }
```

### 路径 B：Package-name-based check（系统组件检查）

```
Caller: PermissionManager.checkPermission(permName, pkgName, deviceId)
  → sPackageNamePermissionCache.query()
    → [缓存未命中] → IPermissionManager.checkPermission() [Binder IPC]
      → PermissionManagerService.checkPermission()
        → PermissionService.checkPermission()
          → userManagerInternal.exists(userId)? 验证
          → packageManagerLocal.withFilteredSnapshot() 可见性过滤
          → service.getState { isPermissionGranted(...) }
            → isSinglePermissionGranted()
              → getPermissionFlagsWithPolicy()
                → [默认设备] AppIdPermissionPolicy.getPermissionFlags()
                → [远程设备] DevicePermissionPolicy.getPermissionFlags()
              → PermissionFlags.isPermissionGranted(flags)
            → [否?] 查 fuller permission 继承
```

---

## 读路径核心模式

```
getState(action) {                  // inline, 零开销
  val scope = GetStateScope(state)  // state 是 @Volatile
  return scope.action()             // 执行闭包, 无锁
}
                                    // JVM 保证:
                                    //   读到的是完整的状态快照
                                    //   不会有"半更新"状态
```

与 grant 路径的对比：

```
mutateState(action) {               // 写路径
  synchronized(stateLock) {         // 必须持有锁
    val newState = deepCopy(state)  // 深拷贝
    MutateStateScope(old, new).action()
    persistence.write(newState)     // 写盘
    state = newState                // 原子交换
    onStateMutated()                // 回调通知
  }
}
```

---

*基于 Android 16 (android-16.0.0_r4) 源码分析*
