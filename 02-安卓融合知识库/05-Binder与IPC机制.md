# Binder 与 Android IPC 机制


## 相关文档

- [[04-Android系统启动与进程]]
- [[06-Handler与消息机制]]
- [[07-四大组件与Context]]
- [[19-Framework源码散点与冷门机制]]
- [[11-架构-组件化-插件化-热修复]]

---

> 面向资深 Android 工程师的深度梳理。内容来自 `08-Framework源码/IPC-01~06`、`常见机制/Binder处理机制.md`、`常见机制/Binder驱动交互过程.md`、`ServiceManager的启动和工作原理.md`、`Android开发艺术探索/第2章 IPC机制.md`、`Binder面试题.md`、`Android 中的IPC面试题.md` 等源文档，并标注 `[补充]` 补充了源文档未覆盖但确信正确的内核/版本细节。

**目录**

- 一、Binder 总览：Android 为什么自造一套 IPC
- 二、Binder 驱动的核心数据结构
- 三、mmap 与"一次拷贝"的真相
- 四、Binder 通信模型与 ServiceManager
- 五、Binder 驱动协议：ioctl 与 BC_/BR_ 命令
- 六、一次 transact 的完整调用链
- 七、AIDL 生成代码深度分析
- 八、Binder 线程模型与线程池
- 九、Binder 数据大小限制与传大数据的正确做法
- 十、死亡通知：linkToDeath / unlinkToDeath
- 十一、权限验证与安全机制
- 十二、Android IPC 全家桶与选型
- 十三、Framework 里用到了哪些 IPC
- 十四、版本演进（面向资深的加分项）
- 十五、常见坑与排查手段
- 面试宝典

## 一、Binder 总览：Android 为什么自造一套 IPC

### 1.1 Binder 的"四重身份"

同一件事，在不同层次有不同说法，面试时能分层答出来就是加分项：

- **IPC 角度**：Android 特有的一种跨进程通信方式，Linux 内核里原本没有，设备节点是 `/dev/binder`（虚拟字符设备，无真实硬件）。
- **Framework 角度**：ServiceManager 连接各种 `Manager`（ActivityManager / WindowManager / PowerManager ...）与对应 `ManagerService` 的桥梁。
- **应用层角度**：客户端与服务端通信的媒介。调用 `bindService()` 时，服务端通过 `onBind()` 返回一个 Binder 对象，客户端拿到它就能调用服务端能力。
- **代码角度**：`android.os.Binder` 这个类本身，它实现了 `IBinder` 接口。

### 1.2 为什么不用 Linux 已有的 IPC

| 维度 | Binder | 共享内存 | Socket / 管道 / 消息队列 |
| --- | --- | --- | --- |
| 数据拷贝次数 | **1 次** | 0 次 | **2 次** |
| 架构 | C/S 架构，Client 与 Server 职责清晰、相互独立 | 无客户端/服务端之分，需要自己解决同步与并发 | C/S 架构，但传输效率低、开销大 |
| 性能 | 高（一次 copy + 协议精简） | 最高（无拷贝） | 低（两次拷贝 + 协议栈开销） |
| 安全性 | **UID/PID 由内核在驱动中填入并校验**，无法伪造；支持实名 + 匿名 Binder | 依赖上层协议，访问接入点完全开放 | 依赖上层协议，接入点开放，无法鉴别身份 |
| 使用复杂度 | 中（AIDL 已把复杂度收敛） | 高（同步/死锁难搞） | 中 |
| 典型缺陷 | 传输量受限（事务缓冲区有上限） | 并发控制复杂，易死锁 | 效率不适合高频小数据 |

**决胜点是安全性**：Android 是开放平台，任意 App 都可安装。传统 IPC 的 UID/PID 由数据包里"自己填"，恶意程序可以伪造；Binder 把身份识别下沉到内核驱动里完成，接收方 `Binder.getCallingUid()/getCallingPid()` 拿到的一定是真的。Android 6.0 动态权限、7.0 私有目录、8.0 后台限制、10 分区存储等一系列安全能力，底层都靠 Binder 的身份识别来落地。

### 1.3 Binder 分层架构（ASCII）

```
+-------------------------------------------------------------------------+
|  Java 层（应用 / Framework）                                              |
|  IInterface / IBinder / Binder / BinderProxy / Parcel                    |
|  AIDL 生成：IXXX.Stub（服务端） + IXXX.Stub.Proxy（客户端）                |
|  ServiceManager.java / BinderInternal.getContextObject()                 |
+-------------------------------  JNI  -----------------------------------+
|  android_util_Binder.cpp  (BinderProxy.transactNative <-> execTransact)  |
+-------------------------------  JNI  -----------------------------------+
|  Native 层（frameworks/native/libs/binder）                               |
|  BpBinder(代理端)      BBinder(实体端)       ProcessState(每进程单例)      |
|  IPCThreadState(每线程单例，负责与驱动 ioctl)                              |
|  Parcel(native) / IServiceManager / BpServiceManager                     |
+=============================  syscall 边界  ============================+
|  内核空间：Binder 驱动（drivers/android/binder.c + binder_alloc.c）        |
|  binder_proc / binder_thread / binder_node / binder_ref                  |
|  binder_buffer / binder_transaction / binder_work                        |
|  设备：/dev/binder   /dev/hwbinder   /dev/vndbinder                      |
+-------------------------------------------------------------------------+
```

要点：
- **一个进程只有一个 `ProcessState`**（负责 `open("/dev/binder")` + `mmap` + 线程池管理）。
- **一个线程只有一个 `IPCThreadState`**（负责该线程与驱动的 `ioctl(BINDER_WRITE_READ)` 读写）。
- Java 层的 `BinderProxy.transact()` → JNI → `BpBinder::transact()` → `IPCThreadState::transact()` → `ioctl` → 驱动 → 目标进程 `IPCThreadState::executeCommand()` → `BBinder::transact()` → JNI → Java `Stub.onTransact()`。

## 二、Binder 驱动的核心数据结构

理解这四个结构体，才能讲清"实名 / 匿名 Binder""引用计数""死亡通知"到底是什么。

| 结构体 | 所在 | 含义 | 关键字段 |
| --- | --- | --- | --- |
| `binder_proc` | 驱动 | 每个打开 `/dev/binder` 的进程一个 | `tsk`、`vma`（mmap 区域）、`alloc`（`binder_alloc`）、`threads` 红黑树、`nodes` 红黑树、`refs_by_desc` / `refs_by_node` 红黑树、`max_threads`（默认 15） |
| `binder_thread` | 驱动 | 进程内每个 Binder 线程一个 | `proc`、`looper` 状态位（`BINDER_LOOPER_STATE_ENTERED/REGISTERED/WAITING/...`）、`transaction_stack`、`todo` 队列、`return_error` |
| `binder_node` | 驱动 | **Binder 实体**（BBinder），属于**创建它的进程** | `proc`、`ptr`/`cookie`（指向用户态 BBinder 弱引用/对象）、`refs`（谁引用了我）、`internal_strong_refs` |
| `binder_ref` | 驱动 | **Binder 引用**，属于**使用它的进程** | `proc`、`node`（指向实体）、`desc`（句柄号，用户态 handle）、`strong`/`weak` 计数 |
| `binder_buffer` | `binder_alloc` | 事务数据缓冲区（mmap 区域里划分） | `data`、`data_size`、`offsets_size`、`transaction`、`target_node`、`async_transaction` |
| `binder_transaction` | 驱动 | 一次事务 | `from`（发起线程）、`to_proc`/`to_thread`、`buffer`、`code`、`flags`（`TF_ONE_WAY`）、`need_reply` |

**核心模型**：

```
进程 A（Client）                        内核 Binder 驱动                进程 B（Server）
+------------------+                 +---------------------+          +------------------+
| binder_proc(A)   |                 |  svclist / 全局     |          | binder_proc(B)   |
|  refs_by_desc:   |   handle=123    |  binder_node 表      |          |  nodes:          |
|   123 -> ref ----|----------------> |  node(B.xxx) <------|----------|   node(B.xxx)    |
|                  |                 |    .ptr  = BBinder@B|          |   .ptr = BBinder |
+------------------+                 +---------------------+          +------------------+
       ^                                                                        ^
       |  BpBinder(handle=123)                                    BBinder 实体对象
```

- **`node` 是实体，全局唯一**（在 Server 进程的 `binder_proc` 里），`ref` 是引用，每个引用者一份。
- 用户态看到的 `handle`（`BpBinder::mHandle`）就是 `binder_ref.desc`。
- **ServiceManager 的 handle 恒为 0**，这是驱动硬编码的"0 号引用"，相当于网络里的 DNS 根地址。

### 2.1 实名 Binder 与匿名 Binder

- **实名 Binder**：在 ServiceManager 里注册过名字的 Binder（如 `"activity"`、`"package"`、`"window"`）。Client 通过 `ServiceManager.getService(name)` 拿到 handle，任何知道名字的进程都能获取。
- **匿名 Binder**：没有在 ServiceManager 注册，只能通过**已有的 Binder 连接作为载体传过去**（`Parcel.writeStrongBinder()` / AIDL 的回调接口参数）。例如：
  - `ActivityManagerService.attachApplication(mAppThread)` 时把 `ApplicationThread` 这个匿名 Binder 传给 AMS；
  - `bindService` 后 `publishService()` 把 Service 的 Binder 传给客户端；
  - AIDL 回调接口 `IOnNewBookArrivedListener` 通过 `registerListener()` 传给服务端；
  - `Surface` 跨进程传递的本质是 `GraphicBufferProducer`（也是一个匿名 Binder）。
- 匿名 Binder 的价值：**拿到它的前提是先有一层可信通道**，天然具备访问控制能力，这也是 Binder"安全性高"的体现之一。

## 三、mmap 与"一次拷贝"的真相

### 3.1 传统 IPC 为什么是两次拷贝

以 Socket / 管道 / 消息队列为例，数据必须经由内核中转：

```
发送方用户空间 buf  --(copy_from_user)-->  内核缓冲区（管道/Socket 内核态）
                    --(copy_to_user)-->   接收方用户空间 buf
                                          总计 2 次拷贝
```

### 3.2 Binder 的一次拷贝

```
                 进程 A（Client，发送方）                    进程 B（Server，接收方）
 用户空间  [数据 buf]                                     [mmap 映射区 = B 的用户地址]
                 |                                                    ^
                 |  ① copy_from_user()                                | ③ 直接读，0 次拷贝
                 v                                                    |
 内核空间  [=============== Binder 事务缓冲区（binder_buffer）==============]
                 ^                                                    ^
                 |  这块物理内存由内核分配，同时被 mmap 映射到进程 B 的用户空间
                 |  ② 驱动把它挂到进程 B 的 todo 队列，B 的 Binder 线程被唤醒
```

关键结论，**必须讲准**：
1. `ProcessState` 构造时 `open("/dev/binder")` + `mmap(NULL, BINDER_VM_SIZE, PROT_READ, MAP_PRIVATE, fd, 0)`，在**内核空间**与**接收方进程的用户空间**之间建立映射（每个进程各自 mmap 一次，得到自己的一块 1MB-8KB 区域）。
2. 发送方发起 `BC_TRANSACTION` 时，驱动**在接收方进程的 mmap 区域里分配 `binder_buffer`**，然后 `copy_from_user()` 把发送方用户态数据拷进去 —— **这是全程唯一一次真正的数据拷贝**。
3. 因为这块 buffer 已经被映射进接收方用户空间，接收方的 Binder 线程拿到的是"自己地址空间里的指针"，**无需 `copy_to_user()`，第二次拷贝被彻底消灭**。
4. 所以准确说法是：**1 次 `copy_from_user` + 0 次 `copy_to_user`**。共享内存是 0+0，但代价是同步复杂度。

为什么不干脆做成 0 次？因为 Binder 是**面向事务（transaction）**的 C/S 模型：数据生命周期要由驱动统一分配/回收（`BC_FREE_BUFFER`），发送方与接收方不能共享可写内存，否则就退化成共享内存，失去 Binder 的"结构化 + 可校验 + 可回收"优势。

### 3.3 mmap 本身的三个阶段（`Binder面试题.md` 原文要点）

1. **用户态准备**：调用 `void *mmap(void *start, size_t length, int prot, int flags, int fd, off_t offset)`；在当前进程虚拟地址空间找一段连续空闲区；分配并初始化 `vm_area_struct`；插入进程的 vma 链表/红黑树。
2. **建立映射**：通过 fd → `struct file` → `file_operations.mmap` → 内核 `mmap` → 通过 inode 定位 → `remap_pfn_range()` 建立页表。**注意此时还没有任何数据被拷进主存**。
3. **缺页调页**：进程真正读写这段地址时触发缺页异常，内核请求调页，把内容装入主存；写脏页延迟回写，`msync()` 可强制同步。

> 工程意义：Binder 的 mmap 是"匿名映射 + 驱动自定义 `mmap` 回调"，不对应磁盘文件，只用于拿到一块"内核与用户共享"的缓冲区。

## 四、Binder 通信模型与 ServiceManager

### 4.1 四大角色

| Binder 角色 | 类比 | 职责 |
| --- | --- | --- |
| Client | 打电话的人 | 发起 `transact()`，线程被挂起等待结果 |
| Server | 接电话的人 | 提供 Binder 实体，`onTransact()` 在 Binder 线程里执行 |
| ServiceManager | 电话簿 | 管理服务注册与查询，自身也是个 Binder 服务 |
| Binder 驱动 | 通信网络 | 提供跨进程能力、内存映射、线程池管理、身份校验 |

### 4.2 "先有鸡还是先有蛋"问题

Client 和 Server 通信要用 Binder，Server 向 ServiceManager 注册也要用 Binder —— 那 ServiceManager 自己的 Binder 从哪来？

答案：**ServiceManager 是"那只预先造好的鸡"**。
- ServiceManager 进程调用 `ioctl(fd, BINDER_SET_CONTEXT_MGR[_EXT], 0)`，驱动**自动为它创建 Binder 实体**（不需要名字，也不需要注册）。
- **该实体在所有 Client 中的引用号固定为 handle = 0**，无需任何手段获取。
- 所以任何进程只要 `getStrongProxyForHandle(0)` 就能拿到 ServiceManager 的代理。系统中只暴露这一个全局 Binder 引用，其余服务全部隐藏，便于扩展与安全检查。

### 4.3 ServiceManager 启动流程（ASCII）

```
init 进程
  |  解析 servicemanager.rc
  v
service servicemanager /system/bin/servicemanager
  class core animation
  user system / group system readproc
  critical                       <- 关键服务，退出会导致系统重启
  onrestart restart zygote / surfaceflinger / media / audioserver ...
  |
  v
main() (frameworks/native/cmds/servicemanager/service_manager.c)
  |
  |-- binder_open(driver, 128*1024)
  |     |-- open("/dev/binder", O_RDWR | O_CLOEXEC)
  |     |-- ioctl(fd, BINDER_VERSION, &vers)         校验协议版本
  |     `-- mmap(NULL, 128*1024, PROT_READ, MAP_PRIVATE, fd, 0)
  |
  |-- binder_become_context_manager(bs)
  |     `-- ioctl(fd, BINDER_SET_CONTEXT_MGR, 0)     把自己变成"大总管"
  |
  `-- binder_loop(bs, svcmgr_handler)
        |-- readbuf[0] = BC_ENTER_LOOPER; binder_write()  注册为 Binder 线程
        `-- for(;;) { ioctl(fd, BINDER_WRITE_READ, &bwr); binder_parse(...) }
```

注意两个"128K"与"1M"的差别：**ServiceManager 自己只 mmap 128KB**，而普通进程（`ProcessState`）mmap 的是 `1MB - 2*PAGE_SIZE`。

### 4.4 addService / getService 完整时序（ASCII）

```
                    Server 进程                    ServiceManager                   Client 进程
   addService(name, binder)
        |
        |  ① defaultServiceManager()
        |     = new BpServiceManager(new BpBinder(0))
        |-------------------------------------------------->|
        |                                                   |
        |  ② remote()->transact(ADD_SERVICE_TRANSACTION)
        |     data: [token][name][writeStrongBinder(service)][allowIsolated][dumpPriority]
        |-------------------------------------------------->|
        |                                             svcmgr_handler()
        |                                             case SVC_MGR_ADD_SERVICE:
        |                                               do_add_service()
        |                                                 - 名字长度 <= 127
        |                                                 - svc_can_register(): SELinux 权限校验
        |                                                 - find_svc() 查重；已存在则 svcinfo_death + 覆盖
        |                                                 - 新建 svcinfo 插入全局链表 svclist
        |                                                 - binder_acquire(handle)
        |                                                 - binder_link_to_death(handle, &si->death)
        |<--------------------------------------------------|  BC_REPLY
        |
                                  ......
   Client: ServiceManager.getService(name)
        |  ③ transact(GET_SERVICE_TRANSACTION / CHECK_SERVICE_TRANSACTION)
        |------------------------------------------------------------------>|
        |                                             case SVC_MGR_GET_SERVICE:
        |                                               handle = do_find_service()
        |                                                 - find_svc() 查 svclist
        |                                                 - allow_isolated 检查
        |                                                 - svc_can_find(): SELinux 校验
        |                                               bio_put_ref(reply, handle)
        |                                                 -> flat_binder_object{
        |                                                      type = BINDER_TYPE_HANDLE,
        |                                                      handle, flags = 0x7f|ACCEPTS_FDS }
        |<------------------------------------------------------------------|  BC_REPLY
   Client 端驱动把 flat_binder_object 转换成 binder_ref
   -> BpBinder(handle) -> IXXX.Stub.asInterface(binder) -> Proxy
```

关键点：
- **ServiceManager 返回的是 handle（整数引用），不是对象**；对象转换由驱动在目标进程的 `binder_proc` 里建 `binder_ref` 完成。这就是"匿名/实名 Binder 可以跨进程传递"的实现基础。
- **服务死亡**：`do_add_service` 里 ServiceManager 对每个注册的服务都 `binder_link_to_death`，服务进程死亡后驱动发 `BR_DEAD_BINDER`，ServiceManager 的 `svcinfo_death()` 把它从 `svclist` 移除并 `BC_RELEASE`。
- `svclist` 是**单链表**，查找是 O(n)；服务名最长 127 字节。
- 系统服务与 ServiceManager 都由 init.rc 并发启动，`defaultServiceManager()` 里有一段 `while (gDefaultServiceManager == nullptr) { ... sleep(1); }` 的**自旋等待**，正是因为启动顺序不确定。
- **历史上 `do_add_service` 还有一道 uid 白名单**：早期 servicemanager.c 里维护一个 `allowed[]` 数组，只允许 `root(0)`/`shell`/`system(1000)` 等特定 uid 注册服务；非白名单 uid 调 `addService` 直接返回错误。现代 SELinux（`svc_can_register`）取代了这道硬编码校验，但"不是任何进程都能往 ServiceManager 注册全局服务"这个安全思想没变。

## 五、Binder 驱动协议：ioctl 与 BC_/BR_ 命令

### 5.1 主要 ioctl 命令

| ioctl 命令 | 作用 |
| --- | --- |
| `BINDER_VERSION` | 校验内核/用户态协议版本是否一致 |
| `BINDER_WRITE_READ` | **最核心**：读写事务数据（读与写由 `binder_write_read.read_size/write_size` 决定，都 >0 时先写后读） |
| `BINDER_SET_MAX_THREADS` | 设置该进程 Binder 线程池上限（默认 15） |
| `BINDER_SET_CONTEXT_MGR` / `BINDER_SET_CONTEXT_MGR_EXT` | 把自己注册为 ServiceManager |
| `BINDER_THREAD_EXIT` | 线程退出，通知驱动回收 `binder_thread` |
| `BINDER_FREEze` / `BINDER_GET_FROZEN_INFO` 等 | [补充] Android 11+ 冻结相关 |
| `BINDER_ENABLE_ONEWAY_SPAM_DETECTION` | [补充] Android 9+ 异步事务刷屏检测 |

`BINDER_WRITE_READ` 的参数结构体：

```c
struct binder_write_read {
    binder_size_t write_size;      /* bytes to write */
    binder_size_t write_consumed;  /* bytes consumed by driver */
    binder_uintptr_t write_buffer; /* 用户态 → 驱动：BC_XXX 命令流 */
    binder_size_t read_size;       /* bytes to read */
    binder_size_t read_consumed;   /* bytes consumed by driver */
    binder_uintptr_t read_buffer;  /* 驱动 → 用户态：BR_XXX 命令流 */
};
```

### 5.2 BC_ 与 BR_ 命令

**BC_（Binder Command）= 用户态发给驱动**；**BR_（Binder Return）= 驱动发回用户态**。

| 命令 | 方向 | 含义 |
| --- | --- | --- |
| `BC_TRANSACTION` | → 驱动 | 发起一次事务（Client → Server） |
| `BC_REPLY` | → 驱动 | 回复一次事务（Server → Client） |
| `BC_ENTER_LOOPER` | → 驱动 | 把线程注册为**主 Binder 线程**（显式进入循环，一般为进程主线程/主动 joinThreadPool） |
| `BC_REGISTER_LOOPER` | → 驱动 | 把线程注册为**由驱动触发新建的** Binder 线程（`spawnPooledThread`） |
| `BC_EXIT_LOOPER` | → 驱动 | 线程退出 Looper |
| `BC_FREE_BUFFER` | → 驱动 | 释放事务缓冲区（对应 `binder_buffer`） |
| `BC_ACQUIRE` / `BC_RELEASE` / `BC_INCREFS` / `BC_DECREFS` | → 驱动 | 强/弱引用计数操作 |
| `BC_REQUEST_DEATH_NOTIFICATION` / `BC_CLEAR_DEATH_NOTIFICATION` | → 驱动 | 注册/注销死亡通知 |
| `BC_DEAD_BINDER_DONE` | → 驱动 | 收到死亡通知后确认，驱动才会释放相关结构 |
| `BR_TRANSACTION` | ← 驱动 | 收到别人的事务请求，需要本线程执行 |
| `BR_REPLY` | ← 驱动 | 收到自己发起事务的回复 |
| `BR_SPAWN_LOOPER` | ← 驱动 | **通知用户态再起一个 Binder 线程**（线程池扩容入口） |
| `BR_DEAD_BINDER` | ← 驱动 | 所监听的 Binder 已死亡 → 触发 `binderDied()` |
| `BR_DEAD_REPLY` | ← 驱动 | 目标进程/实体已死，事务无法投递 |
| `BR_FAILED_REPLY` | ← 驱动 | 事务失败（常见：目标 buffer 满 `-ENOSPC`、非法数据等） |
| `BR_NOOP` / `BR_TRANSACTION_COMPLETE` | ← 驱动 | 无操作 / 事务已入队 |
| `BR_ERROR` / `BR_OK` | ← 驱动 | 通用错误码通道 |

### 5.3 Server 端线程循环（`Binder驱动交互过程.md` 原文）

```cpp
// frameworks/native/libs/binder/IPCThreadState.cpp
void IPCThreadState::joinThreadPool(bool isMain) {
    // 主线程写 BC_ENTER_LOOPER；驱动 spawn 出来的线程写 BC_REGISTER_LOOPER
    mOut.writeInt32(isMain ? BC_ENTER_LOOPER : BC_REGISTER_LOOPER);
    status_t result;
    do {
        result = getAndExecuteCommand();      // 不断取指令、执行指令
    } while (result != -ECONNREFUSED && result != -EBADF);
    mOut.writeInt32(BC_EXIT_LOOPER);
    talkWithDriver(false);
}

status_t IPCThreadState::getAndExecuteCommand() {
    status_t result;
    int32_t cmd;
    result = talkWithDriver();                // ioctl(BINDER_WRITE_READ)
    if (result >= NO_ERROR) {
        cmd = mIn.readInt32();                // 读一个 BR_XXX
        result = executeCommand(cmd);
    }
    return result;
}

status_t IPCThreadState::executeCommand(int32_t cmd) {
    BBinder* obj;
    switch ((uint32_t)cmd) {
    case BR_TRANSACTION: {
        binder_transaction_data& tr = tr_secctx.transaction_data;
        result = mIn.read(&tr, sizeof(tr));
        Parcel buffer;
        buffer.ipcSetDataReference(...);      // 注意：这里"零拷贝"，直接引用 mmap 里的 buffer
        Parcel reply;
        if (...attemptIncStrong(this)) {
            // tr.cookie 就是 BBinder 指针，直接调到实体对象
            error = reinterpret_cast<BBinder*>(tr.cookie)
                    ->transact(tr.code, buffer, &reply, tr.flags);
        }
        sendReply(reply, 0);                  // BC_REPLY 回去
        break;
    }
    ...
    case BR_SPAWN_LOOPER:
        mProcess->spawnPooledThread(false);   // 线程池 +1
        break;
    case BR_DEAD_BINDER:
        // 回调 Java 层 DeathRecipient.binderDied()
        break;
    }
}
```

**`tr.cookie` → `BBinder*` → JNI → `JavaBBinder::onTransact()` → `Binder.execTransact()` → `Stub.onTransact()`**，这是跨进程调用落到 Java 的最后一段路。

## 六、一次 transact 的完整调用链

### 6.1 时序图（ASCII）

```
Client 线程                                                        Server Binder 线程
   |                                                                        |
   |  IBookManager.getBookList()                                            |
   |-> Stub.Proxy.getBookList()                                             |
   |     _data = Parcel.obtain(); _data.writeInterfaceToken(DESCRIPTOR)     |
   |     mRemote.transact(TRANSACTION_getBookList, _data, _reply, 0)        |
   |-> BinderProxy.transact()                                               |
   |-> android_os_BinderProxy_transact()  (JNI)                             |
   |-> BpBinder::transact(handle, code, data, reply, flags)                 |
   |     if (!mAlive) return DEAD_OBJECT;                                   |
   |-> IPCThreadState::transact()                                           |
   |     waitForResponse() 前：mOut.write BC_TRANSACTION                     |
   |-> talkWithDriver() -> ioctl(BINDER_WRITE_READ)  [线程在此阻塞 waitForResponse]
   |================================== 内核 ================================*
   |   驱动：找到 handle 对应 binder_ref -> binder_node -> target proc/thread |
   |   分配 binder_buffer，copy_from_user（唯一一次拷贝）                      |
   |   t->from = client thread; 入 target todo 队列; 唤醒目标线程              |
   *================================= 内核 =================================|
   |                                            getAndExecuteCommand()      |
   |                                            executeCommand(BR_TRANSACTION)
   |                                            reinterpret_cast<BBinder*>(tr.cookie)
   |                                            -> BBinder::transact()      |
   |                                            -> JavaBBinder::onTransact() |
   |                                            -> Binder.execTransact()    |
   |                                            -> Stub.onTransact(code,data,reply,flags)
   |                                            -> this.getBookList()       |
   |                                            reply.writeTypedList(result)|
   |                                            sendReply() -> BC_REPLY     |
   |<=================================== 内核 ==============================|
   |   waitForResponse() 收到 BR_REPLY，读出 reply                            |
   |   _reply.readException(); _reply.createTypedArrayList(...)              |
   |<- 返回结果，Client 线程继续执行                                           |
```

### 6.2 `Binder.transact()` 的同进程短路

`android.os.Binder` 基类的 `transact()` 实现是**直接调用 `onTransact()`**：

```java
public final boolean transact(int code, Parcel data, Parcel reply, int flags) throws RemoteException {
    if (data != null) data.setDataPosition(0);
    boolean r = onTransact(code, data, reply, flags);
    if (reply != null) reply.setDataPosition(0);
    return r;
}
```

而 `BinderProxy.transact()` 走 `transactNative()` 进驱动。**所以"跨不跨进程"取决于你手里拿的是 `Binder`（本地实体）还是 `BinderProxy`（远程代理）**，这正是 `asInterface()` 里 `queryLocalInterface()` 判断的意义。

### 6.3 Native 层核心对象速查

| 关键类 | 单例粒度 | 角色 |
|---|---|---|
| `ProcessState` | **进程单例** | 打开 `/dev/binder`、`mmap` 一块（约 1MB-8KB）内核共享缓冲、维护 `mHandleToObject` 表 |
| `IPCThreadState` | **线程单例（TLS）** | 真正和驱动说话：`transact`/`waitForResponse`/`talkWithDriver`/`executeCommand` |
| `BpBinder` | — | 客户端代理，`mHandle` 是驱动侧引用句柄；`transact` 转交 `IPCThreadState`；收到 `DEAD_OBJECT` 就置 `mAlive=0` |
| `BBinder` | — | 服务端实体，`onTransact(code,data,reply,flags)` 分发业务 |
| `Parcel` | — | 序列化容器，`writeStrongBinder`/`readStrongBinder` 负责 Binder 对象扁平化与还原 |
| `flat_binder_object` | — | 驱动侧描述 Binder：`type`(BINDER/WEAK_BINDER/HANDLE/FD)、`binder`、`cookie` |
| `binder_transaction_data` | — | 一次事务载体：`target.handle`/`cookie`、`code`、`flags`(TF_ONE_WAY)、`data_size`、`data.ptr.buffer`、`offsets` |

**客户端 `waitForResponse()` 的循环**：

```cpp
status_t IPCThreadState::waitForResponse(Parcel* reply, ...) {
    while (1) {
        if ((err = talkWithDriver()) < NO_ERROR) break;   // ioctl(BINDER_WRITE_READ)
        cmd = mIn.readInt32();
        switch (cmd) {
        case BR_TRANSACTION_COMPLETE: if (!reply) goto finish; break; // oneway 到此结束
        case BR_DEAD_REPLY:           err = DEAD_OBJECT; goto finish;
        case BR_FAILED_REPLY:         err = FAILED_TRANSACTION; goto finish;
        case BR_REPLY:                /* 拷贝出 reply */ goto finish;
        default:                      executeCommand(cmd); break;       // 顺带处理别的 BR_
        }
    }
}
```

**服务端 `executeCommand(BR_TRANSACTION)`**：读 `binder_transaction_data` → `buffer.ipcSetDataReference(...)`（直接引用 mmap 缓冲，零拷贝）→ `sp<BBinder> b((BBinder*)tr.cookie)` → `b->transact()` → `onTransact()`；若非 oneway 再 `sendReply()` 发 `BC_REPLY`。注意 `handle=0` 时 `tr.target.ptr` 为空，走 `the_context_object`（即 ServiceManager）。

**客户端 transact 的完整入口**（`BpBinder::transact` → `IPCThreadState::transact`，再进入上面的 `waitForResponse`）：

```cpp
status_t BpBinder::transact(uint32_t code, const Parcel& data, Parcel* reply, uint32_t flags) {
    if (mAlive) {
        status_t status = IPCThreadState::self()->transact(mHandle, code, data, reply, flags);
        if (status == DEAD_OBJECT) mAlive = 0;     // 驱动告知对端已死，标记后后续直接返回 DEAD_OBJECT
        return status;
    }
    return DEAD_OBJECT;
}

status_t IPCThreadState::transact(int32_t handle, uint32_t code,
                                  const Parcel& data, Parcel* reply, uint32_t flags) {
    writeTransactionData(BC_TRANSACTION, flags, handle, code, data, NULL);  // 写入 mOut，不立刻下发
    if ((flags & TF_ONE_WAY) == 0) {              // 同步：阻塞等 BR_REPLY
        err = (reply) ? waitForResponse(reply) : waitForResponse(nullptr);
    } else {                                      // oneway：不等回复，写完即走
        err = waitForResponse(nullptr, nullptr);
    }
    return err;
}
```

**一个纯 Native 服务进程是怎么站起来的**（以 `mediaserver` 为范式，理解 Java 服务之外的另一条路）：

```
main()                                            // main_mediaserver.cpp
  → ProcessState::self()                          // 进程单例：open /dev/binder + mmap 1MB 缓冲
  → defaultServiceManager()
      → getContextObject(NULL) → getStrongProxyForHandle(0) → BpBinder(0)
      → interface_cast<IServiceManager>           // 拿到 SM 代理
  → MediaPlayerService::instantiate()
      → defaultServiceManager()->addService("media.player", new MediaPlayerService)
          → Parcel::writeStrongBinder(flatten_binder)   // BBinder 拍平成 flat_binder_object
          → IPCThreadState::self()->transact(ADD_SERVICE_TRANSACTION)
              → writeTransactionData(BC_TRANSACTION) → waitForResponse() → ioctl
  → ProcessState::startThreadPool()               // spawnPooledThread → joinThreadPool
  → IPCThreadState::joinThreadPool()              // BC_ENTER_LOOPER → talkWithDriver 循环，开始接活
```

要点：Native 侧一个进程只 `ProcessState::self()` 一次（驱动 fd + mmap + `mHandleToObject` 表全是进程级共享），每个线程第一次用 Binder 时才 `IPCThreadState::self()`（TLS）；服务注册时传的 `new MediaPlayerService` 是 `BBinder` 子类，`flatten_binder` 把它压成 `type=BINDER` 的 `flat_binder_object` 交给驱动，客户端 `readStrongBinder` 再还原成 `BpMediaPlayerService`。这就是"Java 服务"与"Native 服务"在 Binder 眼里的唯一差别——实体一个是 `JavaBBinder`、一个是纯 `BBinder`，驱动层完全无感。

### 6.4 Java 层是 Native 层的镜像 + GcWatcher

```
Java 层                    Native 层（JNI 打通）
IBinder (接口)
 ├─ Binder      (服务端)  ──  JavaBBinder (android_util_Binder.cpp)，持有 jobject，onTransact 回调 Java
 └─ BinderProxy (客户端)  ──  BpBinder（保存在 mObject 里），transact → transactNative
Parcel                    ──  native Parcel*（同构）
```

- `BinderInternal.getContextObject()` → native `ProcessState::getContextObject(NULL)` → `BpBinder(0)` → `javaObjectForIBinder` → 包装成 `BinderProxy`，这是拿到 SM 代理的起点。
- **addService 是一条 Java→Native→Java 的往返链**：`Parcel.writeStrongBinder(javaBinder)` → 取出/创建 `JavaBBinderHolder`/`JavaBBinder` → `flatten_binder` 拍平成 `flat_binder_object` → 进驱动；服务端 `BR_TRANSACTION` → `JavaBBinder::onTransact` → JNI 回调 `Binder.execTransact()` → `onTransact()` 业务。
- **`GcWatcher`**：`BinderInternal` 内部类，专门做 Binder 对象的 GC 协调——Java 层 `BinderProxy` 被回收时，要通知 native 侧 `BpBinder` 减引用（`decRefsAndDestroy`/`mObjects` 清理），靠它在 GC 后回调，避免 native 侧泄漏。

### 6.5 JNI：Java ↔ Native 的桥（AOSP 为什么全用动态注册）

Binder 的往返链能成立，全靠 JNI 把 Java 类和 native 函数对上号。这一节讲透"为什么 `System.loadLibrary` 之后就能调 native 方法"的底层。

**静态注册 vs 动态注册（核心考点）**

| 维度 | 静态注册 | 动态注册 |
| --- | --- | --- |
| 实现方式 | `javah` 生成头文件，函数名固定为 `Java_包名_类名_方法名` | `JNI_OnLoad` 里 `env->RegisterNatives(clazz, gMethods, num)` |
| 查找时机 | **首次调用该 native 方法时**，VM 按名字去 so 里 `dlsym` 找，找不到抛 `UnsatisfiedLinkError` | **so 加载时**（`System.loadLibrary` 之后立刻）一次性注册完 |
| 首次调用开销 | 高（要查符号表） | 低（已在函数指针表） |
| 签名长度 | 函数名超长，包名含 `_` 要 `_1` 转义 | 函数名随便起，签名写在 `JNINativeMethod` 数组里 |
| Android 的选择 | 少量遗留代码 | **AOSP 主流做法** |

```cpp
// 动态注册三件套：方法表 + JNI_OnLoad 回调
static JNINativeMethod gMethods[] = {
    {"native_init", "()V",                       (void*)xxx_native_init},
    {"scanFile",    "(Ljava/lang/String;JJ)V",   (void*)xxx_scanFile},
};
jint JNI_OnLoad(JavaVM* vm, void*) {
    JNIEnv* env; vm->GetEnv((void**)&env, JNI_VERSION_1_6);
    jclass clazz = env->FindClass("android/media/MediaScanner");
    env->RegisterNatives(clazz, gMethods, NELEM(gMethods));
    return JNI_VERSION_1_6;   // 返回版本号；返回错误值会直接导致 loadLibrary 失败
}
```

**JNIEnv 与 JavaVM 的线程关系（面试常考）**：
- `JavaVM` 是**进程唯一**的，`JNIEnv` 是**线程独有**的（TLS）——不能在 A 线程拿 `JNIEnv*` 存给 B 线程用。
- native 线程要回调 Java，必须先 `vm->GetEnv(&env, ...)`；返回 `JNI_EDETACHED` 就先 `AttachCurrentThread(&env, NULL)`，用完必须 `DetachCurrentThread()`，否则局部引用表与线程资源泄漏。

**三种引用别搞混**：
| 引用 | 生命周期 | 释放 |
| --- | --- | --- |
| Local Reference | native 方法返回后 VM 自动释放；局部引用表有容量上限 | 循环里大量 `NewObject` 要手动 `DeleteLocalRef` |
| Global Reference | 跨线程跨调用持有 | `NewGlobalRef` 创建，必须 `DeleteGlobalRef` 手动释放（常用于缓存 `jclass`） |
| Weak Global Reference | 不阻止 GC | `IsSameObject(ref, NULL)` 判活，用完 `DeleteWeakGlobalRef` |

**两个坑**：
1. **JNI 的 "UTF-8" 不是标准 UTF-8**：`GetStringUTFChars` 返回的是 **Modified UTF-8**，Java 内部是 UTF-16，它把 `\0` 编码成 `0xC0 0x80`；`Get` 必须配对 `Release`。
2. **native 层抛的异常不会立刻中断 native 代码**，只是挂起；必须 `ExceptionCheck()`/`ExceptionClear()` 处理完再返回 Java，否则后续 JNI 调用行为未定义。

现代演进：Android 8+ 有 `@FastNative`/`@CriticalNative` 进一步压 JNI 调用开销；`CheckJNI` 对所有 debuggable 应用默认开启，非法 JNI 用法直接报 `JNI DETECTED ERROR`。

### 6.6 匿名 Binder

**不在 ServiceManager 注册、没有名字**的 Binder，通过已建立的 Binder 连接用 `writeStrongBinder` 传给对端（如 MediaPlayerService 的 `Client`、窗口的 `IWindow`）。好处：不占全局命名空间、天然只对持有者可见，更安全。这就是"一个服务可以有多个子 Binder 对象、Binder 引用可以嵌套传递"的由来。

**"子承父业"——一次调用返回一个新 Binder**：最经典的例子是 `MediaPlayerService.create(...)`。客户端先 `getService("media.player")` 拿到 `BpMediaPlayerService`（这是父 Binder）；调 `create()` 后，服务端在 `BnMediaPlayerService::onTransact` 的 `CREATE` 分支里 `new Client(...)`（`Client` 自己继承 `BnMediaPlayer`，是个全新的 BBinder 实体），再 `reply->writeStrongBinder(client)`；客户端 `readStrongBinder` 拿到的就是这个 `Client` 的代理。此后客户端与这个具体 `Client` 会话，而不是和单例的 MediaPlayerService 会话。**一个名字（media.player）背后可以挂任意多个子 Binder 对象**，这就是 Binder 引用可以嵌套、传递的本质。

## 七、AIDL 生成代码深度分析

### 7.1 AIDL 的本质

AIDL 只是一个**代码生成器**（位于 SDK build-tools 下的 `aidl.exe`/`aidl`），帮你生成 `Stub`/`Proxy` 这对模板类。**不用 AIDL 完全可以手写 Binder 实现 IPC**，AIDL 的价值是：把 `code ↔ 方法` 的对应关系、Parcel 序列化/反序列化、异常传递这些机械劳动自动化。类比 Retrofit 与 OkHttp 的关系：AIDL 提供友好 API，真正发起 IPC 的是 Binder。

为什么必须是"生成器"而不是"泛型模板"？因为**接口由用户定义，code 与函数的映射关系无法提前固定**。Native 层用的是模板方案（`BpXXX` / `BnXXX` 手写或 `IMPLEMENT_META_INTERFACE` 宏），Java 层用的是代码生成方案。

### 7.2 生成类职责表

| 类 / 接口 | 位置 | 职责 |
| --- | --- | --- |
| `IXXX extends IInterface` | 顶层接口 | 声明可跨进程调用的方法；`asBinder()` 返回 Binder |
| `IXXX.Default` | 静态默认实现 | 所有方法返回默认值；`Proxy` 里 `_status == false` 时兜底（Android 10+ 生成） |
| `IXXX.Stub extends Binder implements IXXX` | **服务端** | 抽象基类；构造器 `attachInterface(this, DESCRIPTOR)`；实现 `onTransact()`；提供 `asInterface()` |
| `IXXX.Stub.Proxy implements IXXX` | **客户端** | 持有 `mRemote`（即 `BinderProxy`）；把方法调用翻译成 `mRemote.transact(code, _data, _reply, flags)` |
| `DESCRIPTOR` | Stub | Binder 唯一标识（通常是接口全限定名），用于 `queryLocalInterface()` 与 `enforceInterface()` |
| `TRANSACTION_xxx` | Stub | 方法编号，从 `IBinder.FIRST_CALL_TRANSACTION + 1` 起递增 |

### 7.3 Stub 核心代码

```java
public static abstract class Stub extends android.os.Binder implements IBookManager {
    private static final java.lang.String DESCRIPTOR = "com.ztiany.androidipc.IBookManager";

    public Stub() {
        // 把 DESCRIPTOR 记下来，供 queryLocalInterface() 判断是否同进程
        this.attachInterface(this, DESCRIPTOR);
    }

    // 分进程：同进程返回 Stub 本身，跨进程返回 Proxy
    public static IBookManager asInterface(android.os.IBinder obj) {
        if (obj == null) return null;
        android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
        if (iin != null && iin instanceof IBookManager) {
            return (IBookManager) iin;                 // 同进程：直接返回本地对象
        }
        return new IBookManager.Stub.Proxy(obj);       // 跨进程：包一层代理
    }

    @Override public android.os.IBinder asBinder() { return this; }

    // 运行在【服务端的 Binder 线程池】中
    @Override
    public boolean onTransact(int code, Parcel data, Parcel reply, int flags) throws RemoteException {
        switch (code) {
        case INTERFACE_TRANSACTION:
            reply.writeString(DESCRIPTOR); return true;
        case TRANSACTION_addBook: {
            data.enforceInterface(DESCRIPTOR);          // 校验接口令牌
            Book _arg0;
            if (0 != data.readInt()) _arg0 = Book.CREATOR.createFromParcel(data);
            else _arg0 = null;
            this.addBook(_arg0);                        // 调用服务端真实实现
            reply.writeNoException();
            return true;                                // 返回 false → 客户端请求失败
        }
        case TRANSACTION_getBookList: {
            data.enforceInterface(DESCRIPTOR);
            List<Book> _result = this.getBookList();
            reply.writeNoException();
            reply.writeTypedList(_result);
            return true;
        }
        case TRANSACTION_registerListener: {
            data.enforceInterface(DESCRIPTOR);
            IOnNewBookArrivedListener _arg0 =
                IOnNewBookArrivedListener.Stub.asInterface(data.readStrongBinder());
            this.registerListener(_arg0);
            reply.writeNoException();
            return true;
        }
        }
        return super.onTransact(code, data, reply, flags);
    }

    static final int TRANSACTION_addBook    = (android.os.IBinder.FIRST_CALL_TRANSACTION + 1);
    static final int TRANSACTION_getBookList = (android.os.IBinder.FIRST_CALL_TRANSACTION + 2);
}
```

### 7.4 Proxy 核心代码

```java
private static class Proxy implements IBookManager {
    private android.os.IBinder mRemote;   // 实际是 BinderProxy
    Proxy(android.os.IBinder remote) { mRemote = remote; }
    @Override public android.os.IBinder asBinder() { return mRemote; }

    @Override
    public List<Book> getBookList() throws android.os.RemoteException {
        Parcel _data = Parcel.obtain();
        Parcel _reply = Parcel.obtain();
        List<Book> _result;
        try {
            _data.writeInterfaceToken(DESCRIPTOR);
            // 同步调用：此处线程挂起，直到服务端返回
            mRemote.transact(Stub.TRANSACTION_getBookList, _data, _reply, 0);
            _reply.readException();                                  // 服务端异常在此抛出
            _result = _reply.createTypedArrayList(Book.CREATOR);
        } finally {
            _reply.recycle();
            _data.recycle();
        }
        return _result;
    }
}
```

### 7.5 in / out / inout 与 oneway

| 标记 | 语义 | 生成代码差异 |
| --- | --- | --- |
| `in` | 客户端 → 服务端（默认） | 服务端反序列化出对象；服务端修改不影响客户端 |
| `out` | 服务端 → 客户端 | 客户端**不传**实际内容（只传空壳），服务端写回后客户端读回 |
| `inout` | 双向 | 两次序列化/反序列化，最贵 |
| `oneway` | 异步，不等待返回 | AIDL 方法前加 `oneway`；`transact` 传 `IBinder.FLAG_ONEWAY(0x1)`，驱动置 `TF_ONE_WAY` |

`oneway` 的深入点（[补充]）：
- 异步事务**不进入** `thread->transaction_stack`，而是进目标进程的 **async todo 队列**；发起方**不被挂起**，`transact()` 立即返回。
- 同一个 `BpBinder`（同一 `IBinder` 对象）上的 **oneway 调用按发起顺序被串行投递**，不会乱序，这点常被误认为"完全无序"。
- 异步事务受 `free_async_space = buffer_size / 2` 限制（约 508KB），超限驱动直接返回 `-ENOSPC`，表现为 `BR_FAILED_REPLY`。
- `oneway` 方法**不能有返回值、不能抛 RemoteException**（返回类型是 `void`）。
- Android 9+ 驱动有 oneway spam 检测，防止恶意进程刷爆目标进程的 async 队列。

## 八、Binder 线程模型与线程池

### 8.1 线程是怎么变成 Binder 线程的

**Binder 线程就是一个普通线程**，只是它执行了 `IPCThreadState::joinThreadPool()`，进入"读驱动 → 执行命令 → 再读"的死循环，才被称为 Binder 线程。

```cpp
// system_server 的入口（简化）
extern "C" status_t system_init() {
    ProcessState::self()->startThreadPool();   // 起一个线程并 BC_ENTER_LOOPER
    IPCThreadState::self()->joinThreadPool();  // 主线程自己也 join 进去
    return NO_ERROR;
}
```

### 8.2 线程池状态机（ASCII）

```
ProcessState::startThreadPool()
   |  spawnPooledThread(true)  -> new PoolThread -> IPCThreadState::joinThreadPool(true)
   |                                                 -> mOut.writeInt32(BC_ENTER_LOOPER)
   v
+--------------------------------------------------------------------------+
|  当前线程数 = 1（主线程/首个 pool 线程，state = ENTERED）                  |
|  所有线程阻塞在 ioctl(BINDER_WRITE_READ) 的 read 上（BINDER_LOOPER_STATE_WAITING）
+--------------------------------------------------------------------------+
   驱动发现：有事务进来 且 (waiting_threads == 0 或 request 多) 且
             (requested_threads + entered_threads + registered_threads < max_threads)
      |  BR_SPAWN_LOOPER
      v
IPCThreadState::executeCommand(BR_SPAWN_LOOPER)
      -> mProcess->spawnPooledThread(false)
      -> 新线程 joinThreadPool(false) -> mOut.writeInt32(BC_REGISTER_LOOPER)
      -> requested_threads++ / registered_threads++
      v
   直到 registered + entered == max_threads（默认 DEFAULT_MAX_BINDER_THREADS = 15）
      -> 不再 spawn，新事务进入 todo 队列排队
```

要点：
- **`BC_ENTER_LOOPER` vs `BC_REGISTER_LOOPER`**：前者是"我自己主动进来的"（主线程 / `startThreadPool()`），后者是"驱动让我新开的"（`spawnPooledThread` 出来的）。驱动用 `requested_threads_started` 计数防止无限扩容。
- **默认最大线程数 15**（`DEFAULT_MAX_BINDER_THREADS = 15`），加上主线程常说"一个进程最多 16 个 Binder 线程"。可由 `ProcessState::setThreadPoolMaxThreadCount(n)` 调整，系统服务（如 `system_server`）会调大。
- **`BinderInternal.setMaxThreads()`** 在 Java 层也有入口；`ProcessState::setThreadPoolMaxThreadCount()` 最终走 `ioctl(BINDER_SET_MAX_THREADS)`。
- 应用进程的 Binder 线程是**懒创建**的：只有驱动发 `BR_SPAWN_LOOPER` 才会起新线程。

### 8.3 Binder 调用与 ANR 的关系

这是面试必考的连环问题：

1. **同步 Binder 调用会挂起调用方线程**（`waitForResponse()` 阻塞）。若服务端 `onTransact()` 慢，调用方线程就一直卡着。
2. **如果这个线程是主线程**：输入事件 5s 无响应 → `Input dispatching timed out` ANR；Broadcast 10s、Service 20s 同理。
3. **服务端 `onTransact()` 跑在 Binder 线程池里**，本身不是主线程，所以服务端方法里做耗时操作不会直接 ANR —— 但会**占满 Binder 线程**。15 个线程全被占住后，后续所有请求排队，**客户端全部阻塞**，形成"雪崩式 ANR"。
4. **`onServiceConnected()` / `onServiceDisconnected()` 在主线程**，所以不能在里面直接调用服务端的耗时方法。
5. 服务端回调客户端的 listener（如 `IOnNewBookArrivedListener.onNewBookArrived`）跑在**客户端的 Binder 线程池**里，不能直接操作 UI，要 `Handler` 切线程。
6. **不要在服务端方法里再开线程做异步**：方法已在 Binder 线程中，再异步化会破坏调用方的同步语义，且容易积压。

## 九、Binder 数据大小限制与传大数据的正确做法

### 9.1 三层限制，别只背一个数字

| 层次 | 限制 | 说明 |
| --- | --- | --- |
| 进程 mmap 总量 | `BINDER_VM_SIZE = 1MB - 2 * PAGE_SIZE = 1016KB`（[补充]） | `ProcessState` 打开驱动时申请，**该进程所有并发事务共享** |
| 异步（oneway）事务 | `free_async_space = buffer_size / 2 ≈ 508KB`（[补充]） | 驱动初始化时写死为一半 |
| 同步事务 | 剩余可用 buffer；实践上单包超过 ~500KB 就易失败 | 还要扣除 `binder_transaction_data`、offsets、flat_binder_object 等元信息 |

ServiceManager 是个例外：它 `binder_open(driver, 128*1024)`，只映射 128KB。

### 9.2 超限的表现

- **Framework 层**：抛出 `android.os.TransactionTooLargeException`（本质是驱动返回 `BR_FAILED_REPLY`，JNI 层 `signalExceptionForError()` 转成异常）。
- **logcat 里**：`!!! FAILED BINDER TRANSACTION !!! (parcel size = N)`，或内核 `binder: pid:tid transaction failed 29201/-28, size X-Y line Z`（[补充] 29201 = `BR_FAILED_REPLY` 的低 16 位，-28 = `ENOSPC`）。
- **典型场景**：`startActivity()` 传大 Bundle、`onSaveInstanceState()` 存大对象、一次 `getContentResolver().query()` 返回大 Cursor、传 Bitmap。

### 9.3 传大数据的正确姿势

| 方案 | 适用 | 说明 |
| --- | --- | --- |
| **Ashmem / `SharedMemory`** | 大块二进制（Bitmap、音频帧、模型） | 只传 `fd`，数据零拷贝。`android.os.SharedMemory` (API 27+) / `MemoryFile` |
| **文件 + fd / content:// Uri** | 大文件 | 传 Uri 或 `ParcelFileDescriptor`，接收方自己读 |
| **ContentProvider 分页** | 大量结构化数据 | 用 `LIMIT/OFFSET` 或 CursorWindow 分批 |
| **降采样 / 压缩** | 图片 | 先压缩再传，或只传 URL 让对端自己加载 |

**Ashmem 要点**：
- 设备节点 `/dev/ashmem`，Android 特有的匿名共享内存机制，可以把同一块物理内存分别映射到多个进程各自的虚拟地址空间。
- Framework 里 `Parcel.writeBlob()` 在 blob 超过 `BLOB_INPLACE_LIMIT`（[补充] 约 16KB）时会自动创建 Ashmem 区域，只把 fd 写进 Parcel —— 所以**大 Bitmap 走 Intent/Binder 并不会真的拷贝整块像素**，这也是为什么有些"大图"能传过去而有些不能。
- 传 fd 依赖 `Parcel` 的 `allowFds`；`Intent` 跨进程时若 `hasFileDescriptors()` 为 true 会被 AMS 拒绝（`IllegalArgumentException: File descriptors passed in Intent`），这是 `AMS.startService()` 源码里的显式检查。
- 注意 Ashmem 区域的释放：`MemoryFile` / `SharedMemory` 用完要 `close()`，否则泄漏的是**真实物理内存**。

## 十、死亡通知：linkToDeath / unlinkToDeath

### 10.1 两种重连方式的区别（高频考点）

| 方式 | 回调线程 | 触发条件 | 用法 |
| --- | --- | --- | --- |
| `IBinder.linkToDeath(DeathRecipient, flags)` | **客户端的 Binder 线程**（处理 `BR_DEAD_BINDER` 的那个线程）| Binder 所在进程死亡 | `binderDied()` 里 `unlinkToDeath()` + 重新 `bindService()` |
| `ServiceConnection.onServiceDisconnected()` | **客户端主线程**（ActivityThread 的 `H` 分发） | 连接异常断开 | 在这里重连 |

源码里明确写了这个区别：`binderDied()` 打印线程名是 Binder 线程（如 `Binder:xxxx_2`），`onServiceDisconnected()` 打印的是 `main`。

### 10.2 标准写法

```java
private IBinder.DeathRecipient mDeathRecipient = new IBinder.DeathRecipient() {
    @Override
    public void binderDied() {                       // 运行在 Binder 线程，不要直接操作 UI
        if (mIBookManager == null) return;
        mIBookManager.asBinder().unlinkToDeath(mDeathRecipient, 0);
        mIBookManager = null;
        bindService(...);                            // 重连
    }
};

private ServiceConnection mConn = new ServiceConnection() {
    @Override public void onServiceConnected(ComponentName name, IBinder service) {
        mIBookManager = IBookManager.Stub.asInterface(service);
        try {
            service.linkToDeath(mDeathRecipient, 0);  // 可能抛 RemoteException
            mIBookManager.asBinder().isBinderAlive(); // 也可用 pingBinder() 探活
        } catch (RemoteException e) { e.printStackTrace(); }
    }
    @Override public void onServiceDisconnected(ComponentName name) { /* 主线程，也可在此重连 */ }
};
```

### 10.3 底层流程（[补充]）

```
linkToDeath()  -> BC_REQUEST_DEATH_NOTIFICATION (含 binder_ref handle)
驱动：在 binder_node 上挂 binder_ref_death，注册回调
目标进程死亡 -> binder_deferred_release() -> 遍历 death 列表 -> BR_DEAD_BINDER 发给监听方
用户态：executeCommand(BR_DEAD_BINDER) -> sendObituary() -> JNI -> DeathRecipient.binderDied()
用户态处理完 -> BC_DEAD_BINDER_DONE -> 驱动释放 binder_ref_death
unlinkToDeath() -> BC_CLEAR_DEATH_NOTIFICATION
```

相关异常：
- `RemoteException`：AIDL 方法签名强制声明，跨进程失败（如 `BR_FAILED_REPLY`）时抛出。
- `DeadObjectException`（`RemoteException` 子类）：目标 Binder 已死；`BpBinder::transact()` 里发现 `!mAlive` 直接返回 `DEAD_OBJECT`，Java 层转成该异常。
- `SecurityException`：`enforceInterface()` 校验 DESCRIPTOR 失败时抛（防止伪造调用）。
- `IBinder.pingBinder()`：轻量探活；`isBinderAlive()`：本地状态判断。

## 十一、权限验证与安全机制

### 11.1 两种验证点

**① `onBind()` 里验证 —— 验证失败直接返回 `null`，客户端根本绑不上：**

```java
@Override
public IBinder onBind(Intent intent) {
    int check = checkCallingOrSelfPermission("com.xxx.permission.ACCESS_BOOK_SERVICE");
    if (check == PackageManager.PERMISSION_DENIED) return null;
    return mBinder;
}
```

**② `onTransact()` 里验证 —— 更细粒度，可按 code 分级，返回 `false` 让调用失败：**

```java
@Override
public boolean onTransact(int code, Parcel data, Parcel reply, int flags) throws RemoteException {
    int check = checkCallingOrSelfPermission("com.xxx.permission.ACCESS_BOOK_SERVICE");
    if (check == PackageManager.PERMISSION_DENIED) return false;
    String[] packages = getPackageManager().getPackagesForUid(getCallingUid());
    if (packages != null && packages.length > 0 && !packages[0].startsWith("com.xxx")) {
        return false;
    }
    return super.onTransact(code, data, reply, flags);   // 放行到业务方法
}
```

其他手段：`<service android:permission="...">`、SELinux（`svc_can_register` / `svc_can_find`）、`Binder.getCallingUid()/getCallingPid()`、`android:exported`、UID 白名单。

### 11.2 `clearCallingIdentity()` / `restoreCallingIdentity()`

系统服务里的经典范式（源码 `AMS.startService()`）：

```java
public ComponentName startService(IApplicationThread caller, Intent service, String resolvedType) {
    if (service != null && service.hasFileDescriptors()) {
        throw new IllegalArgumentException("File descriptors passed in Intent");
    }
    synchronized (this) {
        final int callingPid = Binder.getCallingPid();
        final int callingUid = Binder.getCallingUid();
        final long origId = Binder.clearCallingIdentity();   // 抹掉调用方身份，变成"system_server 自己"
        ComponentName res = startServiceLocked(caller, service, resolvedType, callingPid, callingUid);
        Binder.restoreCallingIdentity(origId);               // 恢复
        return res;
    }
}
```

**为什么必须这么做**：Binder 调用链上 `getCallingUid()` 返回的是**直接调用方**。当系统服务代表 App 去调用另一个系统服务时，权限校验必须基于"最初那个 App"还是"系统服务自己"，取决于语义。`clearCallingIdentity()` 把本线程的调用身份清成自身 UID，`restoreCallingIdentity()` 恢复。忘记恢复会造成**权限提升漏洞**（后续所有校验都以为自己是 system）。

## 十二、Android IPC 全家桶与选型

### 12.1 序列化基础

| 方式 | 特点 | 适用 |
| --- | --- | --- |
| `Serializable` | Java 标准，实现简单，大量 I/O，开销大 | 持久化到存储、网络传输 |
| `Parcelable` | Android 专用，**内存序列化**，效率高，实现稍麻烦（AS 可自动生成） | Intent / Binder 传输 |

`describeContents()` 绝大多数返回 `0`；**仅当对象含文件描述符时返回 `1`**（`CONTENTS_FILE_DESCRIPTOR`）。序列化前后的对象**不是同一个对象**，只是内容相同 —— 这直接导致了 AIDL 里"unregister 失败"的经典坑。

### 12.2 IPC 方式对比与选型

| 方式 | 底层 | 优点 | 缺点 | 适用场景 |
| --- | --- | --- | --- | --- |
| **Bundle / Intent** | Binder | 简单易用，四大组件天然支持 | 只能传 Bundle 支持的类型，有大小限制 | 四大组件间传参 |
| **文件共享** | 文件系统 | 简单 | 不适合高并发，无法即时通信；SP 有缓存策略，多进程不可靠 | 无并发、实时性要求低的简单数据 |
| **SharedPreferences** | 文件（XML） | 简单 | 多进程读写不可靠（内存缓存） | 不推荐用于 IPC，可用 `MODE_MULTI_PROCESS`（已废弃）或换 DataStore/ContentProvider |
| **Messenger** | AIDL 封装 + Handler | 轻量，串行处理无需考虑同步，支持双向（`Message.replyTo`） | 串行无法并发；只能传 `Message`/Bundle 支持的类型；**不支持 RPC** | 低并发、一对多、消息型通信 |
| **AIDL** | Binder | 功能最强，支持一对多并发、实时、RPC、回调 | 稍复杂，要处理线程同步 | 有 RPC 需求、高并发 |
| **ContentProvider** | Binder | 数据源访问功能强大，一对多并发共享；`call()` 可扩展 | 主要是 CRUD，可理解为"受约束的 AIDL" | 一对多数据共享（通讯录、媒体库、跨 App 数据） |
| **Socket** | TCP/UDP | 可跨网络，字节流强大 | 实现繁琐，不支持直接 RPC，效率低于 Binder | 网络数据交换；**Zygote 与系统进程的通信就用 Socket** |
| **Ashmem / 共享内存** | 内存映射 | 零拷贝，性能最高 | 需自己解决同步 | 大数据（Bitmap、音视频、模型） |
| **管道 / 消息队列 / 信号量 / 信号** | Linux | —— | 管道缓冲区仅一页；消息队列两次拷贝；信号不适合数据交换 | Android 中较少用于 App IPC |
| **UNIX Domain Socket** | Socket | 单机内高效 | —— | [补充] Android 中用量仅次于 Binder，如 `installd`、`logd`、Zygote |

### 12.3 Messenger vs AIDL 的关键差异

- Messenger 底层就是 AIDL（`IMessenger`），但把请求串行化到一个 `Handler` 的 `MessageQueue` 里，因此**服务端不用考虑线程同步**。
- Messenger 无法调用服务端方法（不支持 RPC），只能"发消息"；AIDL 可以。
- Messenger 跨进程时 `Message.obj` **必须是系统 Parcelable**，自定义对象要放进 `Bundle`（`setData()`）。
- 双向通信靠 `Message.replyTo = mClientMessenger`（本质是把一个匿名 Binder 传过去）。

### 12.4 Binder 连接池（BinderPool）

问题：10 个业务模块各写一套 AIDL，不可能开 10 个 Service（Service 是重量级组件），也不适合全塞进一个 AIDL（难维护）。

方案：**只开一个 Service**，暴露一个 `IBinderPool.queryBinder(int binderCode)`，按 code 返回不同模块的 Binder 对象：

```aidl
interface IBinderPool {
    IBinder queryBinder(int binderCode);
}
```

```java
public static class BinderPoolImpl extends IBinderPool.Stub {
    @Override public IBinder queryBinder(int binderCode) throws RemoteException {
        switch (binderCode) {
            case BINDER_SECURITY_CENTER: return new SecurityCenterImpl();
            case BINDER_COMPUTE:         return new ComputeImpl();
            default: return null;
        }
    }
}
```

注意：BinderPool 内部用 `CountDownLatch` 把 `bindService()` 这个异步操作转成同步，**所以初始化要在子线程做**；BinderPool 断线重连后，业务模块需要重新 `queryBinder()` 拿新的 Binder 对象。

### 12.5 一个进程 / 一个 Service 暴露多个 Binder 接口

**同一个进程可以向 ServiceManager 注册多个名字不同的 Binder 实体**（如 surfaceflinger 进程同时注册 `surfaceflinger`、`media.camera`）；`binder_node` 以进程为单位，`binder_ref` 以句柄为单位，天然支持。

**同一个 Service 的 `onBind()` 也可以按 `Intent.getAction()` 返回不同的 Binder 实体**，关键是每个 Stub 覆写 `queryLocalInterface(descriptor)`，让 `asInterface()` 能正确识别自己属于哪个接口：

```java
public class DualService extends Service {
    private final IBookManager.Stub bookBinder = new IBookManager.Stub() {
        @Override public List<Book> getBookList() { return db.list(); }
        @Override public IBinder queryLocalInterface(String descriptor) {
            if (IBookManager.DESCRIPTOR.equals(descriptor)) return this;  // 关键分流
            return super.queryLocalInterface(descriptor);
        }
    };
    private final IUserService.Stub userBinder = new IUserService.Stub() { ... };

    @Override public IBinder onBind(Intent intent) {
        if (IBookManager.DESCRIPTOR.equals(intent.getAction())) return bookBinder;
        return userBinder;
    }
}
```

这正是"匿名 Binder 可嵌套传递、一个服务进程可有多个 Binder 实体"的应用层写法。

### 12.6 RemoteCallbackList：跨进程回调列表的正确容器

为什么不能用 `ArrayList<IOnNewBookArrivedListener>`？跨进程传 listener 是序列化/反序列化，客户端同一个对象传两次到服务端会变成**两个不同的 Java 对象**，`remove()` 按对象相等性必然失败；而且客户端进程死亡后服务端仍持有引用 → 泄漏。

`RemoteCallbackList<E extends IInterface>` 内部是 `ArrayMap<IBinder, Callback>`，**以底层 `IBinder`（跨进程唯一）为 key**，支持正常 remove、自带线程同步，且**客户端进程死亡时自动移除**。

```java
private final RemoteCallbackList<IOnNewBookArrivedListener> mListeners = new RemoteCallbackList<>();

public void registerListener(IOnNewBookArrivedListener l) { mListeners.register(l); }
public void unregisterListener(IOnNewBookArrivedListener l) { mListeners.unregister(l); }

// 遍历必须 beginBroadcast / finishBroadcast 配对（遍历期间持锁，防并发修改）
private void onNewBookArrived(Book book) throws RemoteException {
    final int N = mListeners.beginBroadcast();
    try {
        for (int i = 0; i < N; i++) {
            IOnNewBookArrivedListener l = mListeners.getBroadcastItem(i);
            if (l != null) l.onNewBookArrived(book);
        }
    } finally {
        mListeners.finishBroadcast();
    }
}
```

回调 `onNewBookArrived` 跑在**客户端进程的 Binder 线程池**里，不能直接操作 UI，需 Handler 切回主线程。

## 十三、Framework 里用到了哪些 IPC

| 场景 | 使用的 IPC | 说明 |
| --- | --- | --- |
| 四大组件启动/生命周期 | Binder | App ↔ AMS ↔ WMS ↔ PMS；`ApplicationThread` 是匿名 Binder |
| `getSystemService()` | Binder | `ServiceManager.getService(name)` → `IXXX.Stub.asInterface(b)` → Manager 包装 |
| Activity 窗口/Surface | Binder | `IWindowSession.relayout()`；**Surface 跨进程传递的本质是 `GraphicBufferProducer`（IGraphicBufferProducer，一个 Binder 对象）**，不是 buffer 本身 |
| 图形缓冲区 | **共享内存 / Ashmem + Binder 传 fd** | GraphicBuffer 走 BufferQueue，fd 通过 Binder 传 |
| ContentProvider | Binder | `IContentProvider`；`onCreate()` 在主线程，**其余 5 个方法在 Binder 线程** |
| Broadcast | Binder | `IIntentReceiver`；广播队列在 AMS |
| Zygote 进程孵化 | **Socket（LocalSocket）** | Zygote 用 Socket 而非 Binder，避免 Binder 线程池在 fork 时的死锁风险 |
| `installd` / `logd` / `lmkd` | **UNIX Domain Socket** | [补充] |
| Looper 唤醒 | **eventfd / 管道**（`epoll`） | 不是 IPC，是线程/进程内唤醒机制，常与 Binder 混为一谈，注意区分 |
| 大块像素数据 | **Ashmem** | Bitmap 共享内存、Fresco 的匿名共享内存缓存 |
| HAL / Vendor | **hwbinder / vndbinder**（Android 8+ Treble） | 与 `/dev/binder` 是三套独立设备 |

## 十四、版本演进（面向资深的加分项）

| 版本 | 变化 |
| --- | --- |
| Android 8.0（Treble） | 引入 `/dev/hwbinder`（Framework ↔ HAL，HIDL）与 `/dev/vndbinder`（Vendor ↔ Vendor），与 `/dev/binder` 物理隔离，使 framework 与 vendor 可独立升级 |
| Android 8.0+ | `BINDER_SET_CONTEXT_MGR_EXT`（带额外安全上下文的 Context Manager 注册） |
| Android 9 | 驱动增加 oneway spam 检测；`libbinder` 增加 `RpcServer`/socket 支持（后续用于 `binder RPC over socket`） |
| Android 10 | `binder_alloc` 改为**逐页（page-at-a-time）分配并映射**，不再要求一块连续的 1MB 内核虚拟地址空间，降低 vmalloc 压力与内存占用（[补充]）；同时收紧 `BINDER_SET_CONTEXT_MGR` 权限 |
| Android 11 | stable AIDL 取代 HIDL 成为 HAL 接口首选；`binderfs`（Linux 5.0+）支持多 binder 设备实例，便于容器化隔离（[补充]） |
| Android 11+ | 冻结机制（frozen binder）：进程被冻结时事务会被暂存并返回特定错误，防止后台进程拖慢前台（[补充]） |
| Android 12+ | `Binder.setProxyTransactListener()` / `setWorkSourceProvider()` 用于归因与监控，App 可感知自己发起的 Binder 调用耗时（[补充]） |

## 十五、常见坑与排查手段

### 15.1 典型坑清单

| 坑 | 现象 | 根因 / 解决 |
| --- | --- | --- |
| **注册/反注册不匹配** | `unregisterListener()` 解不掉，回调泄漏 | 跨进程传对象会反序列化成新对象，不能用普通 `List` 存。用 **`RemoteCallbackList`**（内部以 `IBinder` 为 key，客户端进程死亡自动移除，自带同步）。遍历必须 `beginBroadcast()/finishBroadcast()` 配对 |
| **主线程调远程耗时方法** | ANR | 同步 Binder 会挂起调用线程；`onServiceConnected()` 跑在主线程 |
| **服务端 Binder 线程耗尽** | 大面积卡顿/ANR，但 traces 里看不到主线程耗时 | 15 个 Binder 线程被慢调用占满；给服务端加超时/异步化，或调大 `setThreadPoolMaxThreadCount`，最根本是缩短 `onTransact()` 耗时 |
| **TransactionTooLargeException** | 传大 Bundle / 大 Bitmap 崩溃 | 见第九节；改用 Ashmem、文件 fd、分页 |
| **跨进程传对象"变了"** | 修改对象客户端看不到 | Binder 传对象是反序列化副本；要回传就用 `out`/`inout` 或返回值 |
| **AIDL 自定义 Parcelable 报找不到类** | 编译/运行报错 | 必须新建同名 `.aidl` 声明 `parcelable Book;`，且包名与 `.java` 完全一致；AIDL 里用到的类**必须显式 import，即使同包** |
| **AIDL List 用了 `CopyOnWriteArrayList` 也能跑** | 疑惑 | Binder 按 `List` 规范访问并重新生成 `ArrayList` 传给客户端，所以服务端用什么 List 实现无所谓 |
| **多进程导致单例失效** | 静态变量/单例/SP 全不可靠 | 每个进程独立虚拟机、独立内存、Application 多次创建 |
| **忘记 `restoreCallingIdentity()`** | 权限校验失效 | 见 11.2 |
| **Binder 泄漏** | `binder_ref`/`binder_node` 只增不减 | 注册了回调忘记反注册；持有 `IBinder` 静态引用；`linkToDeath` 后没 `unlinkToDeath` |
| **Ashmem/MemoryFile 未 close** | Native 内存 OOM，`dumpsys meminfo` 里看不到 Java 堆增长 | 用完必须 `close()`，或用 `try-with-resources` |

### 15.2 排查命令与数据源

```bash
adb shell ls -l /dev/binder /dev/hwbinder /dev/vndbinder   # 三套设备节点
adb shell cat /proc/binder/state                            # 旧：各 proc 的 thread/node/ref 统计
adb shell cat /dev/binderfs/binder_logs/state               # 新（Android 11+ binderfs）
adb shell cat /dev/binderfs/binder_logs/transactions        # 卡住的 transaction 栈（定位谁阻塞）
adb shell cat /dev/binderfs/binder_logs/stats               # BC_/BR_ 命令计数
adb shell dumpsys activity                                  # AMS：谁在等 Binder
adb shell ps -A -T | grep <pkg>                             # 看 Binder:N_x 线程数量
adb shell kill -3 <pid> && adb pull /data/anr/traces.txt    # 主线程是否卡在 BinderProxy.transact
adb shell dumpsys meminfo <pid>                             # 含 Binder/Ashmem 占用
```

**traces.txt 里识别 Binder 阻塞**：主线程堆栈出现

```
"main" prio=5 tid=1 Native
  | group="main" ...
  at android.os.BinderProxy.transactNative(Native method)
  at android.os.BinderProxy.transact(BinderProxy.java:...)
  at android.app.IActivityManager$Stub$Proxy.startActivity(...)
```

配合 `/dev/binderfs/binder_logs/transactions` 就能定位到对端哪个 `binder_thread` 卡住，以及它卡在哪个锁上。

**内核日志关键字**：`transaction failed 29201/-28`（buffer 满）、`binder_alloc_buf size N failed`、`binder: ... transaction failed ... no async space left`、`binder: undelivered transaction`（进程死亡导致事务未投递）。

## 面试宝典

**1. Binder 相比传统 Linux IPC 有什么优势？为什么 Android 不用共享内存？**
三层：① 性能 —— 一次数据拷贝（共享内存 0 次但最复杂，Socket/管道/消息队列 2 次）；② 稳定性 —— C/S 架构、职责清晰，共享内存需要自己解决同步与并发，容易死锁；③ **安全性（决胜点）** —— 传统 IPC 的 UID/PID 由发送方自己在数据包里填，可伪造，接入点开放；Binder 把身份识别下沉到内核驱动，`getCallingUid()/getCallingPid()` 拿到的必然真实，并支持实名/匿名 Binder 做访问控制。所以 Android 选的是"性能够好 + 安全性高 + 易用"的平衡点，而不是单纯最快的共享内存。

**2. Binder 为什么只需要一次拷贝？讲准确一点。**
接收方进程在 `ProcessState` 初始化时 `mmap` 了一块（1MB-8KB）区域，这块内存**物理上由内核分配，同时被映射进接收方进程的用户空间**。发送方发起事务时，驱动在接收方的 mmap 区域里分配 `binder_buffer`，然后 `copy_from_user()` 把发送方用户态数据拷进去 —— 这是全程唯一一次拷贝。因为这块 buffer 已在接收方用户地址空间内，接收方 Binder 线程拿到指针直接读，**不需要 `copy_to_user()`**。即：1 次 `copy_from_user` + 0 次 `copy_to_user`。不做成 0 次是因为 Binder 是事务模型，缓冲区生命周期要由驱动统一管理（`BC_FREE_BUFFER`），若可共享可写就退化成共享内存了。

**3. mmap 的原理分几个阶段？**
用户态：找空闲虚拟地址区间 → 建 `vm_area_struct` → 插入 vma 链表/红黑树。内核态：fd → `struct file` → `file_operations.mmap` → 定位 → `remap_pfn_range()` 建页表（**此时无数据搬移**）。访问时：读写触发**缺页异常** → 内核请求调页 → 数据入主存；脏页延迟回写，`msync()` 可强制同步。

**4. Binder 通信模型里的四大角色分别是什么？**
Client（调用方）、Server（服务提供方，持有 `BBinder` 实体）、ServiceManager（服务注册与查询的"电话簿"）、Binder 驱动（"通信网络"，负责跨进程投递、内存映射、线程池管理、身份校验）。Client/Server/ServiceManager 在用户空间，驱动在内核空间。

**5. "先有鸡还是先有蛋"：ServiceManager 的 Binder 从哪来？**
ServiceManager 进程启动后调用 `ioctl(fd, BINDER_SET_CONTEXT_MGR, 0)`，驱动**自动为它创建 Binder 实体**（不需要名字、不需要注册），并且**这个实体在所有 Client 中的引用号被硬编码为 handle = 0**，任何进程都可以通过 `getStrongProxyForHandle(0)` 拿到它。这就是"预先造好的那只鸡"，handle=0 相当于网络里的 DNS 根地址，必须预先约定。

**6. 讲一下 ServiceManager 的启动过程。**
`init` 解析 `servicemanager.rc`（`user system`、`critical`、`onrestart restart zygote/surfaceflinger/...`）启动 `/system/bin/servicemanager`。`main()` 做三件事：① `binder_open(driver, 128*1024)` —— `open("/dev/binder")` + 校验 `BINDER_VERSION` + `mmap` 128KB；② `binder_become_context_manager()` —— `BINDER_SET_CONTEXT_MGR`；③ `binder_loop(bs, svcmgr_handler)` —— 先写 `BC_ENTER_LOOPER` 把自己注册成 Binder 线程，然后死循环 `ioctl(BINDER_WRITE_READ)` + `binder_parse()`，无请求时阻塞在驱动里。

**7. addService 和 getService 分别发生了什么？**
`addService`：`BpServiceManager` 把 `[token][name][writeStrongBinder(service)][allowIsolated][dumpPriority]` 通过 `ADD_SERVICE_TRANSACTION` 发给 handle=0；ServiceManager 的 `svcmgr_handler` 走 `do_add_service()`：校验名字长度 ≤127、`svc_can_register()` 做 SELinux 校验、`find_svc()` 查重（已存在则 `svcinfo_death()` 后覆盖）、新建 `svcinfo` 插入全局链表 `svclist`，最后 `binder_acquire()` + `binder_link_to_death()` 监听服务死亡。
`getService`：`GET_SERVICE_TRANSACTION` / `CHECK_SERVICE_TRANSACTION` → `do_find_service()` 查 `svclist`、检查 `allow_isolated` 与 SELinux → 返回 handle → `bio_put_ref()` 写入一个 `flat_binder_object{type=BINDER_TYPE_HANDLE, handle}` → `binder_send_reply()` 回 `BC_REPLY`。客户端驱动据此在自己的 `binder_proc` 里建 `binder_ref` 并生成 `BpBinder(handle)`。

**8. `binder_proc` / `binder_thread` / `binder_node` / `binder_ref` 分别是什么关系？**
`binder_proc`：每个打开 `/dev/binder` 的进程一个，持有 `threads` / `nodes` / `refs_by_desc` / `refs_by_node` 红黑树和 `max_threads`。`binder_thread`：进程内每个 Binder 线程一个，持有 `todo` 队列、`transaction_stack`、`looper` 状态。`binder_node`：**Binder 实体**，属于创建它的进程，全局唯一，字段 `ptr`/`cookie` 指向用户态 `BBinder`。`binder_ref`：**Binder 引用**，属于使用它的进程，指向某个 `node`，`desc` 就是用户态看到的 `handle`。即"实体唯一、引用多份"。

**9. `BC_TRANSACTION` 和 `BR_TRANSACTION` 有什么区别？常见的 ioctl 命令有哪些？**
`BC_`（Binder Command）是用户态 → 驱动，`BR_`（Binder Return）是驱动 → 用户态。`BC_TRANSACTION` 是 Client 发起请求，`BR_TRANSACTION` 是驱动让 Server 线程执行请求；对应回复是 `BC_REPLY` / `BR_REPLY`。ioctl 主要有：`BINDER_VERSION`（版本校验）、`BINDER_WRITE_READ`（核心读写，由 `read_size/write_size` 决定方向，都 >0 时先写后读）、`BINDER_SET_MAX_THREADS`（线程池上限）、`BINDER_SET_CONTEXT_MGR[_EXT]`（注册 Context Manager）、`BINDER_THREAD_EXIT`。

**10. AIDL 生成的 Stub 和 Proxy 各自职责？同进程与跨进程有什么区别？**
`Stub extends Binder implements IXXX`，在**服务端**：构造器 `attachInterface(this, DESCRIPTOR)`，实现 `onTransact()` 按 `code` 分发到业务方法。`Proxy implements IXXX`，在**客户端**：持有 `mRemote`（即 `BinderProxy`），把方法调用翻译成 `mRemote.transact(code, _data, _reply, flags)`。`asInterface()` 先 `queryLocalInterface(DESCRIPTOR)`：命中说明**同进程**，直接返回 Stub 本身（此时 `Binder.transact()` 直接调 `onTransact()`，不走驱动）；未命中则包一层 Proxy 走 `BinderProxy.transactNative()` 进驱动。

**11. `onTransact()` 返回 false 会发生什么？能用来做什么？**
客户端请求失败（驱动回 `BR_FAILED_REPLY`，Java 层抛异常）。因此它是**权限验证的天然入口**：在 `onTransact()` 里先 `checkCallingOrSelfPermission()`、`getPackageManager().getPackagesForUid(getCallingUid())` 校验包名/UID，不通过直接 `return false`，业务方法根本不会被调用。另一处验证点是 `Service.onBind()`，失败返回 `null` 让客户端绑不上。

**12. 为什么 AIDL 的 `unregisterListener` 经常解不掉？怎么解决？**
因为**跨进程传递对象是序列化/反序列化过程**，客户端的同一个 listener 对象传两次到服务端会生成两个不同的 Java 对象，放进 `List` 后用 `remove()` 按对象相等性查找必然失败。但这些对象底层的 **Binder 对象是同一个**。所以用 `RemoteCallbackList`：内部 `ArrayMap<IBinder, Callback>` 以 `IBinder` 为 key，支持正常 remove，自带线程同步，且客户端进程死亡时自动移除注册。遍历必须 `beginBroadcast()` 与 `finishBroadcast()` 配对调用。

**13. Binder 线程池是怎么工作的？默认多少个线程？**
`ProcessState` 打开驱动并管理线程池，`IPCThreadState` 是每线程单例，执行 `joinThreadPool()` 进入 `getAndExecuteCommand()` 循环。线程分两类：主动进入的写 `BC_ENTER_LOOPER`（主线程 / `startThreadPool()`），驱动让新开的写 `BC_REGISTER_LOOPER`（`BR_SPAWN_LOOPER` → `spawnPooledThread()`）。默认上限 `DEFAULT_MAX_BINDER_THREADS = 15`（加主线程常说 16），可用 `setThreadPoolMaxThreadCount()` / `ioctl(BINDER_SET_MAX_THREADS)` 调整。线程是**懒创建**的，只有驱动判断"有事务且无空闲等待线程且未达上限"时才发 `BR_SPAWN_LOOPER`。

**14. Binder 调用阻塞与 ANR 是什么关系？**
同步 Binder 调用会挂起调用方线程直到服务端返回。若该线程是主线程：输入事件 5s / Broadcast 10s / Service 20s 无响应 → ANR。服务端方法跑在 Binder 线程池，本身不会直接 ANR，但**15 个 Binder 线程被慢调用占满后，所有新请求排队，所有客户端全部阻塞**，造成雪崩式 ANR，而且 traces 里主线程常常只是卡在 `BinderProxy.transactNative`，看不出真实耗时点。另外 `onServiceConnected()`/`onServiceDisconnected()` 在主线程，不能调服务端耗时方法；服务端回调客户端 listener 跑在客户端 Binder 线程，不能操作 UI。

**15. Binder 传输数据大小限制到底是多少？**
三层：① 进程 mmap 总量 `BINDER_VM_SIZE = 1MB - 2*PAGE_SIZE = 1016KB`，**该进程所有并发事务共享**；② 异步（oneway）事务受 `free_async_space = buffer_size/2 ≈ 508KB` 限制；③ 单包实践上超过约 500KB 就容易失败（还要扣元信息开销）。ServiceManager 例外，只 mmap 128KB。超限驱动回 `BR_FAILED_REPLY`，Java 层抛 `TransactionTooLargeException`，logcat 出现 `!!! FAILED BINDER TRANSACTION !!!`。注意这个限制是**每个进程**的，不是每次调用的。

**16. 要传一张大图/大块数据怎么办？**
首选 **Ashmem / `SharedMemory`**：把数据放进匿名共享内存，通过 Binder 只传一个 fd，数据本身零拷贝；用完 `close()`。备选：文件 + `content://` Uri 或 `ParcelFileDescriptor`；ContentProvider 分页；图片先降采样/压缩或只传 URL。补充一点：Framework 的 `Parcel.writeBlob()`（Bitmap 走 `writeToParcel` 会用到）在 blob 超过阈值时自动改用 Ashmem 只传 fd，所以有些大 Bitmap 能传过去；但 `Intent` 若 `hasFileDescriptors()` 为 true 会被 AMS 显式拒绝（`IllegalArgumentException`）。

**17. `linkToDeath` 与 `onServiceDisconnected` 有什么区别？**
触发上都可用于重连，但**回调线程不同**：`DeathRecipient.binderDied()` 跑在**客户端的 Binder 线程**（处理 `BR_DEAD_BINDER` 的那个线程），不能直接操作 UI；`ServiceConnection.onServiceDisconnected()` 跑在**客户端主线程**（ActivityThread 的 H 分发）。底层流程：`BC_REQUEST_DEATH_NOTIFICATION` → 驱动在 `binder_node` 挂 `binder_ref_death` → 目标进程死亡 → `BR_DEAD_BINDER` → `binderDied()` → `BC_DEAD_BINDER_DONE` 释放。相关异常：`RemoteException` 是 AIDL 强制声明的父类，`DeadObjectException` 表示 Binder 已死。

**18. `oneway` 调用和普通 AIDL 调用有什么区别？**
`oneway` 方法带 `IBinder.FLAG_ONEWAY`，驱动置 `TF_ONE_WAY`：事务进目标进程的 **async todo 队列**（不入 `transaction_stack`），**发起方不被挂起**，`transact()` 立即返回；方法必须返回 `void` 且不能抛 `RemoteException`。注意：同一个 `IBinder` 上的 oneway 调用**按发起顺序串行投递**（不是完全无序）；异步事务受 `free_async_space` 约 508KB 限制，超限直接失败；Android 9+ 驱动有 oneway spam 检测防刷。

**19. `Binder.clearCallingIdentity()` / `restoreCallingIdentity()` 是干什么的？为什么必须有？**
Binder 调用链上 `getCallingUid()/getCallingPid()` 返回的是**直接调用方**。系统服务代表 App 去调用另一个系统服务时，需要决定权限校验基于谁。`clearCallingIdentity()` 把本线程的调用身份清成"自己"（system_server），`restoreCallingIdentity(origId)` 恢复原身份。典型用法见 `AMS.startService()`。若忘记 restore，后续所有基于 calling UID 的校验都会以为是 system，造成**权限提升漏洞**。

**20. 多进程会带来哪些问题？**
静态成员与单例模式完全失效（每个进程独立虚拟机、独立内存副本）；线程同步机制完全失效（`synchronized`/锁锁的不是同一对象）；`SharedPreferences` 可靠性下降（有内存缓存策略）；`Application` 会被创建多次；`SharedUserId` 可以让同签名 App 跑在同一进程（全局进程名，不以 `:` 开头）。

**21. Messenger 和 AIDL 怎么选？**
Messenger 底层就是 AIDL（`IMessenger`），把请求串行投递到一个 `Handler` 的消息队列，因此**服务端无需考虑线程同步**，实现极简，但**不支持 RPC**（不能调服务端方法）、不能很好处理高并发、只能传 `Message`/Bundle 支持的类型；双向通信用 `Message.replyTo`。AIDL 支持一对多并发、RPC、回调，但要自己做线程同步。选 Messenger 做"低并发、消息型、无 RPC 需求"的场景，其余用 AIDL。

**22. ContentProvider 是 IPC 吗？它的方法在哪个线程执行？**
是，底层是 Binder（`IContentProvider`）。**`onCreate()` 由系统回调、运行在主线程**；`query/insert/delete/update/getType`（以及 `call`）由外界回调、**运行在 Binder 线程池**，所以要做线程同步（尤其是底层是内存 List 时）。若底层是 SQLite，多个 `SQLiteDatabase` 对象之间无法保证同步，要注意复用同一个连接或用事务。

**23. Binder 连接池（BinderPool）解决什么问题？**
多业务模块各有一套 AIDL 时，不可能为每个模块开一个 Service（Service 是重量级组件），也不该全塞进一个 AIDL。BinderPool 只开一个 Service，暴露 `IBinderPool.queryBinder(int binderCode)` 按 code 返回对应模块的 Binder 对象，客户端拿到后再 `asInterface()` 使用。注意它内部用 `CountDownLatch` 把 `bindService()` 转成同步，**初始化要在子线程**；断线重连后业务模块需重新 `queryBinder()` 取新 Binder。

**24. Surface 是怎么跨进程传递的？**
Surface **不是一个 buffer**，它只是个壳子，核心是里面的 `GraphicBufferProducer`（GBP）。跨进程传递的本质就是**传递 GBP 这个 Binder 对象**，代价极小。流程：`ViewRootImpl.performTraversals()` → `relayoutWindow()` → `mWindowSession.relayout(..., mSurface)`（IWindowSession 是 Binder）→ WMS `relayoutWindow()` → `winAnimator.createSurfaceLocked()` 得到 `SurfaceControl` → `outSurface.copyFrom(surfaceControl)`（取出里面的 GBP 在应用侧重建 Surface）。真正的图形 buffer 走 BufferQueue + 共享内存，fd 通过 Binder 传。

**25. Android 8.0 Treble 之后 Binder 有什么变化？**
引入三套互相隔离的 Binder 设备：`/dev/binder`（App/Framework 之间）、`/dev/hwbinder`（Framework ↔ HAL，HIDL）、`/dev/vndbinder`（Vendor 进程之间）。目的是让 framework 与 vendor 实现解耦、可独立升级。Android 11 起 stable AIDL 取代 HIDL 成为 HAL 接口首选。另外 Android 10 起 `binder_alloc` 改为逐页分配映射，Android 11+ 用 `binderfs` 支持多设备实例与容器化隔离。

**26. 线上遇到 Binder 相关卡顿/异常，你怎么排查？**
① `adb shell kill -3 <pid>` 取 `/data/anr/traces.txt`，看主线程是否卡在 `BinderProxy.transactNative`；② `cat /dev/binderfs/binder_logs/transactions`（Android 11+）看哪些事务未投递、卡在哪个线程；③ `cat /dev/binderfs/binder_logs/state` / `/proc/binder/state` 看各进程 node/ref/thread 数是否异常增长（泄漏）；④ `ps -A -T | grep <pkg>` 看 `Binder:N_x` 线程是否达到上限；⑤ 内核日志搜 `transaction failed 29201/-28`（buffer 满）、`no async space left`（oneway 超限）、`binder_alloc_buf size N failed`；⑥ `dumpsys meminfo` 看 Ashmem/Binder 占用。

**27. `TransactionTooLargeException` 的真因与解决？**
真因不是"Intent 有 1MB 限制"这么简单，而是**发起进程剩余的 Binder 事务缓冲区不足以容纳本次 Parcel**（总量 1016KB，异步 508KB，且被该进程所有并发事务共享）。常见触发：`startActivity()` 传大 Bundle、`onSaveInstanceState()` 存大量状态、一次性 `query()` 返回大 Cursor、传大 Bitmap。解决：① 只传 id/Uri，数据落盘或放共享内存；② 大块二进制走 Ashmem/`SharedMemory`，只传 fd；③ 分页/分批；④ `onSaveInstanceState()` 只存轻量状态，大数据走 ViewModel/持久化；⑤ 图片降采样或只传 URL。

**28. 不用 AIDL 能不能实现 IPC？怎么手写？**
能。AIDL 只是代码生成器。手写做法是：定义接口继承 `IInterface`；服务端写一个类继承 `Binder` 并实现 `onTransact(int code, Parcel data, Parcel reply, int flags)`，在里面 `data.enforceInterface(DESCRIPTOR)`、读参数、调业务方法、写 reply；客户端拿到 `IBinder` 后调 `transact(code, data, reply, 0)` 并 `reply.readException()`，自己维护 `code ↔ 方法` 的映射常量。Native 层就是这么做的（`BnXXX`/`BpXXX` + `IMPLEMENT_META_INTERFACE` 宏）。

---

## 面试追问补充：05-Binder与IPC机制

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：05-Binder与IPC机制 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：原理、边界条件、工程实践与可验证性。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

