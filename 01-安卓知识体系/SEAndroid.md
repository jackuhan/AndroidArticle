# SEAndroid（SELinux for Android）技术分享

## 一、书籍速览

**定位**：innost 的 **SEAndroid 内部技术分享稿**（对应 `SEAndroid-for-share.pdf`），主题是 **SELinux 在 Android 上的移植与实现**，从「为什么需要 MAC」一路讲到「Android 上 sepolicy 是如何编译、加载、生效的」。

**来源与作者**：基于 **Android 4.4** 源码（`external/libselinux`、`system/sepolicy`、`external/sepolicy`、`system/core/init`、`system/core/adb` 等），参考文献含 *SELinux by Example*、NSA 的 *Configuring the SELinux Policy*、Android 官方 *Security-Enhanced Linux in Android*。

**适合谁**：做 ROM / 系统 / 车机 / 安全加固的工程师；需要看懂 `avc: denied` 日志、需要写 `te` 规则、需要排查「为什么 root 了还是没权限」的人。

**前置知识**：Linux 文件权限（DAC）、进程与 UID 概念、`adb shell`、基础的 shell。

**一句话价值判断**：**Policy 语言（TE 语法、上下文、labeling）是十年不过期的硬知识**，这份材料是中文圈里少见的把 SELinux 从「概念 → 语法 → Android 集成 → 编译加载 → 实战排查」讲完整的材料；Android 4.4 的具体代码细节已过时，但**思维框架和命令完全可用**。

**在这条主线上的位置**：主线是 **代码安全（Java Security） → 系统强制访问控制（SEAndroid） → 构建产物与流程（Gradle）**。本册处在**中间的系统层**，是 Java Security 的**下沉保障**：Java Security 保证「密钥不泄露、数据已加密」，但如果进程本身能读到其他进程的内存与文件，加密就毫无意义——**SEAndroid 用内核级 MAC 把每个进程（包括 root）锁在自己的 domain 里**，即使 App 被攻破、即使拿到 root，横向移动也被策略阻断。而 Gradle 一侧则决定了 App 最终被打成什么包、签什么名，从而决定了它落到哪个 `seinfo` 与 domain。

## 二、知识地图

### 2.1 MAC 决策链：Subject → Policy → Object

```text
        Subject（进程）                      Object（文件/端口/属性/Binder）
    u:r:untrusted_app:s0:c512,c768    <--?-->   u:object_r:app_data_file:s0
              |                                            ^
              |  发起访问 open("/data/data/x", O_RDWR)      |
              |  内核 LSM 钩子（security_ops）拦截           |
              v                                            |
    +--------------------------------------------------------------+
    |            Security Server（内核中，安全服务器）               |
    |    1. 从 Subject 进程凭证取 scontext                          |
    |    2. 从 Object（inode xattr / 端口表 / 属性表）取 tcontext    |
    |    3. 确定 object class（file / dir / binder / ...）          |
    |    4. 查 AVC（Access Vector Cache）缓存，命中直接返回          |
    |    5. 未命中 -> 查二进制 sepolicy 的 TE 规则                   |
    |       匹配到 allow 规则  -> 放行                              |
    |       无匹配             -> 拒绝 + 输出 avc: denied 审计       |
    +--------------------------------------------------------------+
              |
              v
        allow / deny 决策结果

    规则在 Policy 中的位置：
    allow  untrusted_app app_data_file:file { read write open };   <- 白名单，默认全拒
    neverallow { domain -init } kernel:security { setenforce };     <- 编译期断言，禁止放开
```

**核心原则**：**SELinux 是白名单机制——没有 `allow` 就一律拒绝**，这与 DAC 的「有权限就放行」完全相反。

### 2.2 App 从签名到 domain 的映射链（Android 特色）

```text
APK 签名证书
    |
    |  mac_permissions.xml（签名 -> seinfo）
    |      <signer signature="平台签名">
    |          <seinfo value="platform" />
    |      </signer>
    |      <signer signature="媒体签名">  -> seinfo = "media"
    |      默认（三方 App）               -> seinfo = "default"
    v
seinfo（安全标签的中间表示）
    |
    |  seapp_contexts（seinfo + uid + isSystemServer + name -> domain / type / level）
    |      user=_app seinfo=platform domain=system_app type=system_app_data_file
    |      user=_app seinfo=media    domain=platform_app ...
    |      user=_app                 domain=untrusted_app ... levelFromUid=true
    v
进程 domain（u:r:system_app:s0 / u:r:untrusted_app:s0:c512,c768）
    |
    |  zygote fork 时 setcon()，installd 给 /data/data/<pkg> 打标签
    v
进程在自己的 domain 中运行，数据目录为对应的 *_data_file type
```

`mac_permissions.xml` 是**签名 → seinfo**，`seapp_contexts` 是**seinfo → domain**，两者串起来构成 Android 特有的「基于签名的 MAC 分级」。

### 2.3 sepolicy 的编译与加载链路

```text
源码：system/sepolicy（Android 8+ 拆 public / private / vendor）
      + BOARD_SEPOLICY_DIRS（vendor 私有策略）
      + BOARD_ODM_SEPOLICY_DIRS（Android 9+ ODM 策略）
        |
        |  m4 宏展开（te_macros：domain_auto_trans / file_type_auto_trans 等）
        v
policy.conf（所有 .te + 上下文文件的合并文本）
        |
        |  checkpolicy -M -c 26 -o sepolicy policy.conf
        |    -M 启用 MLS，-c 指定 policy 版本
        v
二进制 sepolicy（/sepolicy，rootfs 中）
        |
        |  init 进程 selinux_initialize()
        |    -> selinux_android_load_policy()  加载策略
        |    -> security_setenforce(is_enforcing)  设置 Enforcing / Permissive
        |    -> restorecon("/dev") 等，给文件系统打标签
        v
内核生效；之后 zygote / installd / init 各自负责新对象的标签
```

## 三、核心干货

### 3.1 DAC vs MAC：为什么要 SELinux

| 维度 | DAC（自主访问控制） | MAC（强制访问控制） |
| --- | --- | --- |
| 依据 | 文件的 owner/group/mode + 进程 UID/GID | 安全上下文（scontext/tcontext）+ 策略规则 |
| 谁能改 | **资源所有者自己**可以 `chmod 777` | 只有策略作者（系统厂商）能改，App 无权 |
| root | **root 无视一切 DAC 检查** | **root（uid 0）也受策略约束**（除非 domain 被显式授权） |
| 粒度 | 用户级 | **进程（domain）级**，同类进程互不相同 |
| 默认策略 | 默认允许 | **默认拒绝**，白名单 |

**结论**：Android 上每个 App 已经是一个独立 UID（DAC 已隔离），DAC 的致命弱点是**一旦被提权到 root 就全线失守**，而且 DAC 无法阻止「同一个 UID 内的不同代码」互相访问。SELinux 补的正是这块——**限制 root、限制系统服务、把「能做什么」精确到单个进程 domain**。

### 3.2 安全上下文（Security Context / SContext）

格式：`user:role:type[:mls_range]`

| 示例 | 拆解 |
| --- | --- |
| `u:r:init:s0` | user=`u`、role=`r`、type=`init`、MLS=`s0`；**进程**上下文 |
| `u:object_r:rootfs:s0` | user=`u`、role=`object_r`、type=`rootfs`；**文件/对象**上下文 |
| `u:r:untrusted_app:s0:c512,c768` | 三方 App 进程，MLS 类别 c512,c768 由 uid 派生（`levelFromUid=true`） |

**要点**：

- Android 上 **`user` 恒为 `u`，`role` 进程恒为 `r`、对象恒为 `object_r`**——Android 基本**没有真正使用 RBAC**，实际起作用的是 **type**。
- **type 才是策略的真正主体**，SELinux 的主要机制因此叫 **Type Enforcement（TE）**。
- 进程上下文也常被称为 **domain**（`u:r:init:s0` 的 domain 就是 `init`）。

**查看命令**：

| 命令 | 输出 | 说明 |
| --- | --- | --- |
| `ps -Z` | `u:r:system_server:s0 system 1234 ...` | 看**进程**的 domain |
| `ls -Z` | `-rw-r--r-- ... u:object_r:system_file:s0 init.rc` | 看**文件**的 type |
| `ls -Z /data/data/` | `u:object_r:app_data_file:s0:c512,c768 com.x` | App 数据目录 |
| `id` | `uid=0(root) ... context=u:r:su:s0` | 当前 shell 的 domain |
| `getenforce` | `Enforcing` / `Permissive` | 当前模式 |
| `setenforce 0/1` | — | 临时切换（**重启失效**，且需要 `setenforce` 权限） |
| `getprop` + `selinux_check_access` | — | 属性也受 SELinux 管控 |

### 3.3 Type Enforcement：type / attribute / domain

| 概念 | 语法 | 含义 |
| --- | --- | --- |
| `type` | `type shell, domain;` | 定义一个 type `shell` 并**关联 attribute `domain`** |
| `attribute` | `attribute domain;` | type 的集合，用于**批量写规则** |
| `typeattribute` | `typeattribute system mlstrustedsubject;` | 给已有 type **追加** attribute |
| domain | attribute `domain` 的惯用名 | 进程类 type 的集合；`allow domain ...` 即对所有进程生效 |

**`attribute` 的价值**：一条 `allow domain tmpfs:file read;` 等于对所有进程放行，避免写几百条规则。Android 大量使用 `appdomain`、`system_file_type`、`dev_type`、`exec_type`、`data_file_type` 等 attribute。

**type 的集合运算**：`allow { domain -shell } property_type:property_service set;` 中的 `-` 表示**排除**。

### 3.4 TE 规则语法（最核心）

**基本格式**：`rule_name source_type target_type : object_class permission_set;`

```text
allow       netd  proc:file  write;
neverallow  netd  dev_type:blk_file  { read write };
dontaudit   untrusted_app  kernel:security  read;    # 拒绝但不打审计日志
auditallow  ...                                       # 允许且强制打日志
```

| rule_name | 作用 |
| --- | --- |
| `allow` | **允许**（白名单，这是唯一放行的规则） |
| `auditallow` | 允许，但**强制记录**审计（默认允许不记日志） |
| `dontaudit` | **拒绝但不记录**，用于压制已知的、无害的失败尝试（减少日志噪音） |
| `neverallow` | **断言：这些规则绝不允许存在**。编译期由 `checkpolicy` 检查，命中则**策略编译失败** |

**object class 与 perm set**：

| class | 典型 perm |
| --- | --- |
| `file` | `read write open getattr create unlink` |
| `dir` | `search read write add_name remove_name` |
| `lnk_file`、`chr_file`、`blk_file`、`sock_file`、`fifo_file` | 各类特殊文件 |
| `process` | `transition fork execmem signal ptrace` |
| `property_service` | `set`（Android 属性） |
| `binder` | `call transfer set_context_mgr` |
| `zygote` | `specifyids specifyrlimits specifyseinfo` |
| `keystore_key`、`keystore2_key` | 密钥相关 |

class 定义在 `security_classes`，perm 定义在 `access_vectors`，二者组合成一张「class × perm」矩阵。

### 3.5 Domain Transition（进程如何切换 domain）

场景：`init` 启动 `shell`，希望 shell 进程运行在 `init_shell` domain 而非 `init`。三要素：

```text
# 1) 声明转换规则：init 域执行 shell_exec 类型的文件时，进程 type 转为 init_shell
type_transition init shell_exec:process init_shell;

# 2) 允许源域执行该文件
allow init shell_exec:file execute;

# 3) 允许源域切换到目标域
allow init init_shell:process transition;

# 4) 目标文件必须是新 domain 的入口（entrypoint）
allow init_shell shell_exec:file entrypoint;
```

**四要素缺一不可**：`type_transition` + `execute` + `transition` + `entrypoint`。实践中直接写 `te_macros` 里的宏：

```text
domain_auto_trans(init, shell_exec, init_shell)          # 进程 domain 自动转换
file_type_auto_trans(appdomain, download_file, download_file)   # 新建文件自动打 type
```

**文件 type 转换**同理：`type_transition appdomain download_dir:file download_file;` 让 App 在 `download_dir` 里新建的文件自动获得 `download_file` 标签。

### 3.6 Labeling：给对象打标签

| 文件 | 作用 | 示例 |
| --- | --- | --- |
| `file_contexts` | **持久化文件系统**路径 → type 的正则匹配表 | `/system(/.*)?  u:object_r:system_file:s0` |
| `genfs_contexts` | **不支持 xattr 的文件系统**（proc、sysfs、vfat） | `genfscon proc /  u:object_r:proc:s0` |
| `seapp_contexts` | **App 进程与数据目录** → domain/type | `user=_app seinfo=platform domain=system_app` |
| `property_contexts` | **Android 系统属性** → type | `persist.sys.  u:object_r:system_prop:s0` |
| `service_contexts` | **Binder 服务名** → type | 用于 service manager 的 MAC |
| `keystore2_key_contexts` | Android 12+ keystore2 的密钥命名空间 | 现代 AOSP 新增 |
| `initial_sids` | **初始 SID**（内核启动早期、文件系统尚未打标签前的默认上下文） | `sid kernel u:kernel:s0` |
| `fs_use_xattr` / `fs_use_task` / `fs_use_trans` | 声明某文件系统**如何取得/保存标签** | `fs_use_xattr ext4 system_u:object_r:fs_t` |
| `portcon` | **网络端口** → type（SECMARK） | `portcon tcp 8080 u:object_r:http_port:s0` |

**`file_contexts` 正则示例**：

```text
/dev(/.*)?                  u:object_r:device:s0
/system(/.*)?               u:object_r:system_file:s0
/system/bin/app_process     u:object_r:zygote_exec:s0
/data/data(/.*)?            u:object_r:app_data_file:s0
```

**打标签的实现**：`restorecon` 命令 → `lsetfilecon()` → `lsetxattr(fd, XATTR_NAME_SELINUX, ...)`，标签以 **extended attribute** 形式存在 inode 上（所以 fat32 文件系统无法使用 SELinux）。

**`genfscon` 用于 proc**：procfs 不支持 xattr，只能按路径在策略里静态声明。

**属性检查**：`selinux_check_access(sctx, tctx, "property_service", "set", name)`——即便你是 root 的 shell，`setprop` 一个 `system_prop` 也会被拒（原书中「去掉 shell 的 setprop 权限」的小实验就是把 shell 从 `allow ... property_service set` 的集合里排除掉）。

### 3.7 RBAC 与 MLS：Android 怎么用

- **RBAC**：`user`（`u`）、`role`（`r` / `object_r`）、`constrain` 约束。**Android 基本没用**，user 与 role 被压缩成常量，`constrain` 极少。
- **MLS（多级安全）**：`sensitivity`（`s0`）与 `category`（`c0`~`c1023`），规则是 **no read up / no write down**（低不能读高、高不能往低写）。Android 用 MLS 做 **App 隔离**：`levelFromUid=true` 时，App 的 category 由 uid 派生（`c512,c768`），于是**两个三方 App 的 MLS 类别天然不同，即便它们同处 `untrusted_app` domain 也无法互相访问数据**。
- `mlsconstrain` 提供 MLS 维度的额外约束；`mlstrustedsubject` attribute 用于豁免某些高权限域。

**这块是面试的加分项**：很多人说「Android SELinux 只有 TE」，但 MLS 的 `levelFromUid` 恰恰是**隔离不同 App** 的关键补充。

### 3.8 Android 集成：init、zygote、installd 各自做什么

| 组件 | 职责 |
| --- | --- |
| **init** | `selinux_initialize()` → `selinux_android_load_policy()` 加载 `/sepolicy`（或 `/data/security/current/sepolicy`）→ `security_setenforce(is_enforcing)` → `restorecon` 给 `/dev`、`/sys` 等关键目录打标签 |
| **zygote** | fork 出 App 进程后按 `seapp_contexts` 计算 domain，调用 `setcon()` 设置进程上下文；把 `seinfo` 传给 `specifyseinfo` |
| **installd** | 安装 App 时给 `/data/data/<pkg>` 打上 `app_data_file`（带 MLS 类别）标签 |
| **keystore / keystore2** | 密钥按 `keystore2_key_contexts` 分级，与 Java Security 那册的 `AndroidKeyStore` 直接对应 |
| **adbd** | 也有自己的 domain（`adbd`），root 后的 shell 通常落在 `su` domain，权限仍受限 |

### 3.9 模式切换：Enforcing / Permissive

| | Enforcing | Permissive |
| --- | --- | --- |
| 行为 | 违规**拒绝**并打审计 | 违规**放行**但打审计 |
| 用途 | 生产环境 | **调试期收集全部 avc 日志** |
| 切换 | `setenforce 1` | `setenforce 0`（需 `setenforce` 权限，且重启失效） |
| 持久化 | 内核 cmdline / `BoardConfig` 中的 `BOARD_KERNEL_CMDLINE` 或 init 逻辑 | 同左 |

**正确调试姿势**：切到 Permissive → 复现问题 → `dmesg | grep avc` 收集全部拒绝 → 用 `audit2allow` 生成候选规则 → **人工审查**（`audit2allow` 生成的规则往往过宽，直接照抄会引入安全洞）→ 写进 `.te` → 切回 Enforcing 验证。

### 3.10 avc: denied 日志解读与 audit2allow

**一条典型日志**：

```text
<5>[  123.456] type=1400 audit(123456.789:42): avc: denied { write } for
pid=1234 comm="netd" name="ifconfig" dev="mmcblk0p1" ino=5678
scontext=u:r:netd:s0 tcontext=u:object_r:system_file:s0 tclass=file permissive=0
```

| 字段 | 含义 |
| --- | --- |
| `avc: denied { write }` | 被拒绝的权限集合 |
| `pid=1234 comm="netd"` | 发起访问的进程 |
| `scontext=u:r:netd:s0` | **源上下文**（Subject），type 为 `netd` |
| `tcontext=u:object_r:system_file:s0` | **目标上下文**（Object），type 为 `system_file` |
| `tclass=file` | object class |
| `permissive=0` | 0 表示当前是 Enforcing（真的被拒）；1 表示 Permissive（只是记录） |

**翻译成 te 规则就是**：`allow netd system_file:file write;`

**`audit2allow` 用法**：

```bash
adb shell dmesg | grep "avc: denied" > avc.txt
audit2allow -i avc.txt                 # 输出建议的 allow 规则
audit2allow -i avc.txt -p sepolicy     # 结合策略，还能提示 neverallow 冲突
```

**注意**：现代 AOSP 已不再自带 `audit2allow`，需在 host 上装 `policycoreutils-python-utils`（`apt install policycoreutils-python-utils`）。

**规则该放哪**：能不放就不放。优先顺序是 **改标签（file_contexts）> 改进程 domain > 才加 `allow`**。加 `allow` 时要**收紧到最小集合**，绝不能图省事写 `allow netd system_file:file *;`。

### 3.11 Android 各版本的 SELinux 演进（原书 + 扩展）

| 版本 | 状态（**原书内容**） |
| --- | --- |
| Android 4.3 | **首次引入 SELinux，但是 Permissive 模式**（只记录不拒绝），同时引入 `seapp_contexts`、`mac_permissions.xml` |
| Android 4.4 | **转为 Enforcing 模式**，为 `untrusted_app`、`system_app`、`platform_app`、各系统服务建立独立 domain |

**后续收紧（我的扩展）**：

| 版本 | 变化 |
| --- | --- |
| Android 5.x | 全面 Enforcing，domain 数量大幅增加，几乎每个系统服务一个 domain |
| Android 6.x | 收紧 `untrusted_app` 的 `execmem`（禁止 App 匿名可执行内存，直接打击 JIT 型漏洞利用），收紧 ioctl |
| Android 7.x | 引入更严格的 `untrusted_app_25` 等按 targetSdk 分级的 domain |
| Android 8.0 | **Treble**：sepolicy 拆分为 `plat_sepolicy` 与 `vendor_sepolicy`（见 5.1） |
| Android 9 | 引入 `odm_sepolicy`；StrongBox 对应的 keystore 策略细化 |
| Android 10+ | APEX 化 —— 各 APEX 模块自带 sepolicy 片段，策略由构建时合并 |
| Android 11+ | 更细的 `untrusted_app_27/29/30` 分级；`execmem` 全面禁止 |
| Android 12+ | keystore2 与 `keystore2_key_contexts` |

**趋势**：domain 越切越细、App 权限逐年收紧、**按 targetSdk 分级隔离**（新 App 用更严的 domain，避免老 App 因收紧而崩溃）。

## 四、精华提炼

1. **SELinux 是白名单：没有 `allow` 就一律拒绝**，这与 DAC 的「默认允许」正好相反。
2. **MAC 的最大价值是限制 root**：DAC 下 root 通行无阻，SELinux 下 root 进程也只在自己的 domain 内行动。
3. **Android 的 user/role 形同虚设**（恒为 `u` / `r` / `object_r`），真正起作用的是 **type**——所以叫 Type Enforcement。
4. **`u:r:init:s0` 四段是 user:role:type:range**，进程看 `ps -Z`，文件看 `ls -Z`。
5. **`neverallow` 是编译期断言**：它不产生任何运行时行为，只是禁止策略中出现某类规则，命中则编译失败。
6. **Domain Transition 四要素**：`type_transition` + `execute` + `transition` + `entrypoint`，缺一不可。
7. **Android 通过 MLS 的 `levelFromUid` 隔离不同 App**，即使它们同处 `untrusted_app` domain。
8. **`mac_permissions.xml` 做「签名 → seinfo」，`seapp_contexts` 做「seinfo → domain」**，这两张表是 Android 的原创。
9. **文件标签存在 inode 的 xattr 里**，`restorecon` 就是 `lsetxattr(XATTR_NAME_SELINUX, ...)`；不支持 xattr 的 fs（proc/vfat）用 `genfs_contexts`。
10. **`avc: denied` 的解读口诀**：scontext 是「谁」，tcontext 是「对谁」，tclass 是「什么类型对象」，大括号里是「想干什么」。
11. **Android 4.3 引入但 Permissive，4.4 起 Enforcing**；此后每个版本都在做 domain 细化与权限收紧。
12. **调试 SELinux 的正确姿势是 Permissive 收集、人工审查、Enforcing 验证**，绝不能无脑照抄 `audit2allow` 的输出。
13. **属性、Binder 服务、端口、密钥全都受 SELinux 管控**，不只是文件。

## 五、知识点扩展（明确区分原书与扩展）

### 5.1 扩展：Treble 之后的 sepolicy 拆分（Android 8+）

**原书内容**：Android 4.4 时代是**单块（monolithic）sepolicy**，所有 `.te` 与上下文文件合在一起编译成 `/sepolicy`。

**扩展（Android 8.0 Treble 起）**：为了让 **system 分区与 vendor 分区独立升级**，sepolicy 必须拆分：

| 分区 | 目录 | 产物 | 说明 |
| --- | --- | --- | --- |
| Platform | `system/sepolicy/public` | `plat_sepolicy` + `plat_pub_versioned` | **平台公共 API**：vendor 策略可引用的类型与规则 |
| Platform | `system/sepolicy/private` | `plat_sepolicy` | 平台私有，vendor **不得**引用 |
| Vendor | `BOARD_SEPOLICY_DIRS` | `vendor_sepolicy` | 厂商私有策略 |
| ODM | `BOARD_ODM_SEPOLICY_DIRS`（Android 9+） | `odm_sepolicy` | ODM 策略 |
| Product | `BOARD_PRODUCT_SEPOLICY_DIRS` | `product_sepolicy` | 产品分区策略 |

最终在启动时由 init 加载并**合并**成单一策略（`system/etc/selinux` 下可见多个 `.cil` 文件，用 CIL 而非老的 `policy.conf` 流程）。

**关键约束**：

- **public 是稳定 ABI**：平台升级时不能删改 `public` 里的类型，否则 vendor 策略编译不过。
- **vendor 定义的类型必须加 `vendor_` 前缀**（或有 `vendor_file_type` attribute），否则兼容性检查报错。
- 默认标签：vendor 分区文件默认打 `vendor_file` type。
- 构建产物路径：`/system/etc/selinux/plat_sepolicy.cil`、`/vendor/etc/selinux/vendor_sepolicy.cil` 等，由 init 按顺序加载合并。

### 5.2 扩展：APEX 与模块化 sepolicy（Android 10+）

**原书内容**：无（APEX 尚未出现）。

**扩展**：APEX（Android Pony EXpress）是 Android 10 引入的**模块化系统组件打包格式**（如 `com.android.art`、`com.android.conscrypt`、`com.android.media`）。每个 APEX 可以携带自己的 sepolicy 片段，在构建期被收集合并进最终策略。好处是**模块与它的安全策略一起升级**；代价是策略来源更分散，排查时需要同时看 `system/sepolicy` 与各 APEX 的 `etc/selinux` 目录。

### 5.3 扩展：现代 avc: denied 排查流程

**原书内容**：`dmesg | grep avc` + `audit2allow` 生成规则。

**扩展后的完整流程**：

1. **确认模式**：`getenforce`。若是 Enforcing 且日志里 `permissive=0`，说明确实被拒。
2. **取日志**：Android 8+ 建议 `adb shell dmesg | grep "avc: "`，或用 `logcat -b all | grep avc`；部分设备上 audit 走 `auditd`，也可用 `adb logcat -b events | grep avc_denied`。
3. **切 Permissive 收集全量**（`setenforce 0`），因为 **Enforcing 下第一个拒绝就会导致流程中断、后续拒绝不再触发**。
4. **生成候选规则**：`audit2allow -i avc.txt`（host 需装 `policycoreutils-python-utils`，AOSP 已不再自带）。
5. **人工审查**：`audit2allow` 常常给出过宽的规则（比如 `allow x y:file *`）。要判断——**是「标签错了」还是「真的需要新权限」**。优先改 `file_contexts` 或改进程 domain，最后才加 `allow`。
6. **检查 neverallow**：`audit2allow -p <sepolicy>` 会提示与 `neverallow` 冲突；这类规则**根本不可能通过编译**，必须换思路。
7. **最小授权 + 回 Enforcing 验证**：`setenforce 1` 后完整回归。

### 5.4 扩展：与 SELinux 相关的漏洞类型

| 类型 | 说明 |
| --- | --- |
| **策略过宽** | 某 domain 被授予了过多权限（如 `allow appdomain *:file *`），一旦该进程被攻破即可横向移动 |
| **标签错误** | 敏感文件被打成可被低权限 domain 读写的 type（如 `/data/` 下文件被打成 `system_file`），等价于绕过 |
| **`neverallow` 被绕过** | 通过 `allow` + `type_transition` 组合间接实现了被禁止的访问 |
| **`dontaudit` 滥用** | 大量 `dontaudit` 会掩盖真实的攻击行为，让审计失效 |
| **LSM 钩子遗漏** | 某些内核路径未接入 LSM（如部分 ioctl、某些驱动），导致该路径完全不受 SELinux 管控 |
| **绕过 SELinux 的提权** | 攻破内核本身（内核漏洞）后 SELinux 自然失效，因此 SELinux 必须与内核加固（KASLR、PAN、CFI）配合 |

**面试可提的要点**：SELinux 防的是**「合法进程做非法的事」**，它防不住内核漏洞；完整的 Android 安全模型是 **DAC（UID 隔离）+ MAC（SELinux）+ 内核加固 + 验证启动（AVB）+ 加密** 的多层叠加。

### 5.5 扩展：与 Java Security、Gradle 的连接点

- **密钥**：`AndroidKeyStore` 里的密钥在 SELinux 侧还有 `keystore2_key_contexts` 的分级（Android 12+），即**同一套密钥材料受「应用 UID + SELinux key namespace」双重约束**。
- **App 数据**：`/data/data/<pkg>` 的 `app_data_file` 标签由 `installd` 在安装时打上，App 进程 domain + MLS 类别共同保证「别人读不到」。
- **构建侧**：Gradle 的 `signingConfigs` 决定 APK 的签名证书 → 签名在 `mac_permissions.xml` 中匹配出 `seinfo` → `seapp_contexts` 决定 domain。**构建期的签名选择直接决定了运行期的 SELinux domain**，这是三份材料真正的交汇点。

## 六、关键代码/配置速查

### 6.1 一条 te 规则（含 attribute 与集合运算）

```text
# 定义 type 并关联 attribute
type my_daemon, domain;
type my_daemon_exec, exec_type, file_type;

# 允许 init 启动该 daemon 并完成 domain transition（用宏替代四要素）
domain_auto_trans(init, my_daemon_exec, my_daemon)

# 允许写自己的数据目录（用 attribute 批量授权）
allow my_daemon my_data_file:dir  { search read write add_name remove_name };
allow my_daemon my_data_file:file { create open read write getattr setattr unlink };

# 允许通过 binder 调用某个系统服务
allow my_daemon system_server:binder { call transfer };
binder_call(my_daemon, system_server)      # te_macros 中的等价写法

# 允许设置自己的系统属性
allow my_daemon my_prop:property_service set;

# 集合运算：对所有 domain 生效，但排除 shell（禁止调试 shell 改属性）
allow { domain -shell } my_prop:property_service set;

# 编译期断言：绝不允许任何非 init 域修改 SELinux 模式
neverallow { domain -init } kernel:security { setenforce };
```

### 6.2 一段 file_contexts（含正则与 MLS）

```text
# 精确匹配可执行文件（用于 domain transition 的 entrypoint）
/system/bin/my_daemon       u:object_r:my_daemon_exec:s0

# 目录及其下所有内容（正则）
/data/vendor/mydata(/.*)?   u:object_r:my_data_file:s0

# 系统分区通配
/system(/.*)?               u:object_r:system_file:s0
/system/bin/app_process     u:object_r:zygote_exec:s0

# App 数据目录（MLS 类别由 installd 动态添加）
/data/data(/.*)?            u:object_r:app_data_file:s0

# 不支持 xattr 的文件系统用 genfs_contexts（另一份文件）
# genfscon proc /net u:object_r:proc_net:s0
```

### 6.3 一条 avc: denied 日志及解读

```text
<5>[  123.456789] type=1400 audit(1700000000.123:42): avc: denied { read write }
for pid=4321 comm="my_daemon" name="config" dev="mmcblk0p1" ino=9876
scontext=u:r:my_daemon:s0 tcontext=u:object_r:system_file:s0 tclass=file permissive=0
```

**逐字段解读**：

| 字段 | 值 | 结论 |
| --- | --- | --- |
| 被拒权限 | `{ read write }` | 想读写 |
| `comm` | `my_daemon` | 进程名（仅辅助，以 scontext 为准） |
| `scontext` | `u:r:my_daemon:s0` | **源**：`my_daemon` 域 |
| `tcontext` | `u:object_r:system_file:s0` | **目标**：`system_file` 类型 |
| `tclass` | `file` | 普通文件 |
| `permissive` | `0` | **Enforcing，真的被拒了** |

**可直接翻译的规则**：`allow my_daemon system_file:file { read write };`

**但先别急着加**。正确思考顺序：

1. 目标文件为什么是 `system_file`？如果是本该属于该 daemon 的文件，**应改 `file_contexts` 给它一个专属 type**（如 `my_data_file`），而不是放行 `system_file`。
2. 是否该走另一个 domain？
3. 都不行，才加最小集合的 `allow`，且**不要用通配 `*`**。
4. 若 `audit2allow -p sepolicy` 提示与 `neverallow` 冲突，说明这条路被设计者堵死，必须换方案。

### 6.4 常用命令对照表

| 目的 | 命令 |
| --- | --- |
| 看进程 domain | `ps -Z`、`ps -AZ`（看全部进程） |
| 看文件 type | `ls -Z`、`ls -lZ` |
| 看当前 shell 上下文 | `id`（输出末尾 `context=u:r:shell:s0`） |
| 查看/切换模式 | `getenforce`、`setenforce 0`、`setenforce 1` |
| 重新打标签 | `restorecon -R /data/vendor/mydata`、`restorecon -v <file>` |
| 临时改标签（调试） | `chcon u:object_r:my_data_file:s0 <file>`（**重启后 restorecon 会还原**） |
| 收集拒绝日志 | `dmesg \| grep "avc: "`、`logcat -b all \| grep avc` |
| 生成规则建议 | `audit2allow -i avc.txt`（host 需 `policycoreutils-python-utils`） |
| 验证策略约束 | `audit2allow -i avc.txt -p sepolicy` |
| 宿主上编译策略 | `m4 -D mls_num_sens=1 -D mls_num_cats=1024 ... > policy.conf` 然后 `checkpolicy -M -c 26 -o sepolicy policy.conf`（Android 8+ 改用 CIL / `secilc`） |
| 在目标上检查某次访问是否被允许 | `selinux_check_access(sctx, tctx, class, perm, aux)`（`libselinux` API） |

### 6.5 mac_permissions.xml 与 seapp_contexts 片段

```xml
<!-- mac_permissions.xml：签名 -> seinfo -->
<policy>
    <!-- 平台签名 -> platform，最终落到 system_app domain -->
    <signer signature="@PLATFORM">
        <seinfo value="platform" />
    </signer>
    <!-- 媒体签名 -> media -->
    <signer signature="@MEDIA">
        <seinfo value="media" />
    </signer>
    <!-- release 签名组 -->
    <signer signature="@RELEASE">
        <seinfo value="release" />
    </signer>
    <!-- 其余三方 App 走 default -->
    <default>
        <seinfo value="default" />
    </default>
</policy>
```

```text
# seapp_contexts：seinfo + uid + isSystemServer -> domain / type / level
isSystemServer=true                              domain=system_server_startup
user=system seinfo=platform domain=system_app type=system_app_data_file
user=bluetooth seinfo=platform domain=bluetooth type=bluetooth_data_file
user=nfc       seinfo=release  domain=nfc        type=nfc_data_file
user=_app      seinfo=media    domain=platform_app type=platform_app_data_file
user=_app      seinfo=platform domain=system_app  type=system_app_data_file
user=_app      domain=untrusted_app type=app_data_file levelFromUid=true
user=_isolated domain=isolated_app   levelFromUid=true
```

**解读最后两行**：普通三方 App（`_app`，无 seinfo 匹配）落到 `untrusted_app`，`levelFromUid=true` 让每个 uid 派生独立的 MLS 类别 → **同 domain 也互相隔离**；`_isolated` 是隔离进程（如 `WebView` 的沙箱渲染进程），权限更严。

## 七、面试宝典

Q: SELinux 的 MAC 和 Linux 传统的 DAC 有什么区别？
A: 三点根本差异。**一是依据不同**：DAC 依据「文件 owner/group/mode + 进程 uid/gid」，MAC 依据「Subject 的 scontext + Object 的 tcontext + 策略规则」。**二是谁能改**：DAC 下资源所有者自己就能 `chmod 777` 开放一切；MAC 下策略由系统厂商集中定义，任何进程（包括 App）都无权修改。**三是对 root 的态度**：这是最关键的一点——**DAC 下 root 无视所有检查，MAC 下 root（uid 0）同样受策略约束**，只能在自己 domain 允许的范围内操作。此外 SELinux 是**默认拒绝的白名单**（没有 `allow` 就拒绝），而 DAC 是默认允许。粒度上 DAC 是用户级，SELinux 精确到**单个进程的 domain**。

Q: `u:r:init:s0` 这四段分别是什么含义？
A: 安全上下文格式是 `user:role:type[:mls_range]`。`user` 是 SELinux 用户（Android 上恒为 `u`）；`role` 是角色（进程恒为 `r`，对象恒为 `object_r`）；`type` 是**类型，也是唯一真正起作用的部分**，对进程而言就是「domain」，`init` 表示这是 init 进程的域；`s0` 是 MLS 的 sensitivity level（Android 一般用单一 sensitivity `s0`）。完整例子：`u:r:untrusted_app:s0:c512,c768`，后两个 `c` 是 MLS category，由 uid 派生。查看方式：进程用 `ps -Z`，文件用 `ls -Z`。

Q: `allow` 规则怎么写？各字段是什么？
A: 格式是 `rule_name source_type target_type : object_class permission_set;`，例如 `allow netd proc:file write;`。五个部分：`rule_name`（`allow`/`auditallow`/`dontaudit`/`neverallow`）、`source_type`（源 domain，如 `netd`）、`target_type`（目标 type，如 `proc`，也可用 attribute 或 `{a -b}` 集合运算）、`object_class`（`file`/`dir`/`process`/`binder`/`property_service` 等，定义在 `security_classes`）、`permission_set`（如 `{ read write open }`，定义在 `access_vectors`）。`allow` 是白名单里唯一放行的规则；`dontaudit` 表示拒绝但不记日志（降噪）；`neverallow` 是**编译期断言**，出现即策略编译失败，不产生任何运行时效果。

Q: Android 是从哪个版本开始启用 SELinux Enforcing 的？
A: **Android 4.3 首次引入 SELinux，但运行在 Permissive 模式**（只记录不拒绝，用于收集规则的过渡期）；**Android 4.4（KitKat）正式转为 Enforcing 模式**，为 `untrusted_app`、`system_app`、`platform_app` 以及各系统服务建立了独立 domain。此后每个版本持续收紧：Android 5 全面 Enforcing 并大幅增加 domain；Android 6 收紧 `untrusted_app` 的 `execmem`（打击 JIT 型利用）；Android 8（Treble）拆分 platform/vendor 策略；Android 9 加入 ODM 策略；Android 10+ APEX 化；Android 11+ 按 targetSdk 进一步分级。

Q: App 进程为什么都有自己的 domain？
A: Android 在 DAC 层面已经给每个 App 分配了独立 UID，但 DAC 有两大缺陷：一是**一旦进程被提权到 root 就全线失守**；二是 DAC 无法约束进程能访问哪些系统资源、能调用哪些服务。SELinux 给每类 App 分配独立 domain（`untrusted_app`、`system_app`、`platform_app`、`isolated_app` 等），即便同一个 App 被完全攻破，攻击者也被锁在该 domain 的 `allow` 集合内，**无法读写其他 App 的数据、无法直接访问系统文件与驱动**。再叠加 MLS 的 `levelFromUid=true`（每个 uid 派生独立 category），连**同处 `untrusted_app` 的不同 App 之间**也互相隔离。

Q: `mac_permissions.xml` 和 `seapp_contexts` 分别做什么？
A: 它们是 Android 特有的两级映射表，把「APK 的签名」最终翻译成「进程的 domain」。`mac_permissions.xml` 做**签名 → seinfo**：按 `<signer signature="...">` 匹配 APK 的签名证书（平台签名→`platform`、媒体→`media`、release→`release`，其余走 `<default>`→`default`）。`seapp_contexts` 做 **seinfo + user + isSystemServer → domain/type/level**：例如 `user=_app seinfo=platform domain=system_app type=system_app_data_file`，以及兜底的 `user=_app domain=untrusted_app type=app_data_file levelFromUid=true`。二者串联起来，让**「谁的签名」决定「跑在哪个域」**，这是 Android 在标准 SELinux 上的原创扩展。

Q: 什么是 Domain Transition？需要哪些条件？
A: 进程 A 启动程序 B 时，让 B 运行在**不同于 A 的 domain** 中（如 init 启动 shell，shell 落到 `init_shell`）。需要**四要素**：`type_transition init shell_exec:process init_shell;`（声明转换）、`allow init shell_exec:file execute;`（允许执行该文件）、`allow init init_shell:process transition;`（允许域切换）、`allow init_shell shell_exec:file entrypoint;`（该可执行文件是新域的合法入口）。实践中直接用 `te_macros` 的宏 `domain_auto_trans(init, shell_exec, init_shell)`。文件 type 的转换对应 `file_type_auto_trans(...)`。

Q: `neverallow` 是运行时规则吗？
A: **不是**。`neverallow` 是**编译期断言**，由 `checkpolicy`（现代为 `secilc`）在编译策略时检查：如果策略中出现了被 `neverallow` 覆盖的规则，编译直接失败。它在运行时**不产生任何判定行为**。它的价值是把「绝不能放开的权限」固化成不可绕过的约束，防止后续厂商或开发者为了省事加宽策略。典型例子：`neverallow { domain -init } kernel:security setenforce;`（除 init 外谁都不能开关 SELinux）、`neverallow netd dev_type:blk_file { read write };`（netd 绝不能读写块设备）。

Q: 文件的 SELinux 标签存在哪里？怎么改？
A: 标签保存在 **inode 的扩展属性（xattr）** 中，属性名为 `security.selinux`（`XATTR_NAME_SELINUX`）。`restorecon` 命令的实现就是 `lsetfilecon()` → `lsetxattr(fd, "security.selinux", ctx)`，它按 `file_contexts` 的正则重新给文件打标签。调试期可用 `chcon u:object_r:xxx:s0 <file>` 临时改，但重启或再次 `restorecon` 会被还原，真正生效必须改 `file_contexts`。**不支持 xattr 的文件系统**（procfs、sysfs、vfat）无法存标签，只能靠 `genfs_contexts` 里的 `genfscon` 按路径静态声明，或由 `fs_use_task`/`fs_use_trans` 动态派生。

Q: 看到 `avc: denied` 该怎么排查？
A: 七步。**一、确认模式** `getenforce`，日志里 `permissive=0` 表示真的被拒。**二、读字段**：`scontext` 是谁、`tcontext` 对谁、`tclass` 什么对象、大括号里想干什么，直接可翻译成 `allow scontext tcontext:tclass { 权限 }`。**三、切 Permissive 收集全量**（`setenforce 0`）——因为 Enforcing 下第一次拒绝就会中断流程，后续拒绝不再发生。**四、`audit2allow -i avc.txt` 生成候选规则**（注意 AOSP 已不自带，需 host 装 `policycoreutils-python-utils`）。**五、人工审查**：优先判断是不是**标签错了**（改 `file_contexts`）或**该换 domain**，最后才加 `allow`；`audit2allow` 的输出常常过宽。**六、检查 neverallow**：`audit2allow -p sepolicy` 会提示冲突，冲突说明这条路被堵死。**七、最小授权后回 Enforcing 完整回归**。

Q: Android 8 之后 sepolicy 有什么结构性变化？
A: **Treble 把 monolithic（单块）sepolicy 拆成了按分区划分的多份策略**，目的是让 system 与 vendor 独立升级。目录上：`system/sepolicy/public` 是**平台公共 API**（vendor 可引用，属于稳定 ABI，平台升级不能删改）、`system/sepolicy/private` 是平台私有（vendor 不得引用）；vendor 侧通过 `BOARD_SEPOLICY_DIRS`、Android 9+ 的 `BOARD_ODM_SEPOLICY_DIRS`、以及 `BOARD_PRODUCT_SEPOLICY_DIRS` 提供自己的策略。产物上不再是单一 `/sepolicy`，而是 `plat_sepolicy.cil`、`vendor_sepolicy.cil`、`odm_sepolicy.cil` 等多份 **CIL** 文件，由 init 依次加载合并（编译流程也从 `m4` + `checkpolicy` 转向 CIL + `secilc`）。约束上，vendor 定义的类型需带 `vendor_` 前缀或关联 `vendor_file_type` attribute，vendor 分区文件默认打 `vendor_file`。

Q: SELinux 能防住 root 提权吗？有什么它防不住的？
A: 分两类看。**它确实能防的**：进程被攻破后的**横向移动**——即使攻击者拿到 root（uid 0），其进程仍处于某个 domain（如 `su`、`adbd`、`untrusted_app`），只能做该 domain 被 `allow` 的事，无法随意读写 `/data/data/*`、无法直接访问块设备与驱动、无法关闭 SELinux（`setenforce` 被 `neverallow` 保护）。**它防不住的**：一是**内核漏洞**——攻破内核本身后 LSM 钩子形同虚设；二是**策略本身的漏洞**（过宽的 `allow`、错误的标签、滥用的 `dontaudit`）；三是**未接入 LSM 的内核路径**（某些 ioctl、第三方驱动）。因此 Android 的完整安全模型是多层叠加：**DAC（UID 隔离）+ MAC（SELinux）+ 内核加固（KASLR/PAN/CFI）+ 验证启动 AVB + 磁盘加密**，SELinux 只是其中一层。

Q: `dontaudit` 和 `auditallow` 有什么用？滥用会怎样？
A: 默认情况下 SELinux **只在拒绝时打审计日志，允许时不打**。`auditallow` 用于「允许但也要记录」，便于监控敏感但合法的操作；`dontaudit` 用于「拒绝但不记录」。二者都是**审计控制，不改变访问判定结果**。`dontaudit` 的滥用风险很大：它会**掩盖真实的攻击行为**——攻击者反复尝试越权访问却不会留下任何痕迹，使审计与入侵检测失效。因此调试期常需要临时移除 `dontaudit`（或用 `semodule -DB` 之类手段重建策略以禁用 dontaudit）来暴露被压制的拒绝。

Q: Android 上 MLS 有什么实际作用？
A: Android 只用了 SELinux MLS 的一小部分，但作用关键：**sensitivity 固定为 `s0`，真正用的是 category**。在 `seapp_contexts` 中给 App 配置 `levelFromUid=true` 后，每个 App 的 MLS 类别由其 **uid 派生**（如 `c512,c768`），再叠加 MLS 的 **no read up / no write down** 规则，使得**同处 `untrusted_app` domain 的两个不同 App 之间也无法互相访问数据**。这是对 TE 的重要补充——TE 只能区分「类」（App 都是 `untrusted_app`），MLS 才能区分「个体」。高权限域则通过 `mlstrustedsubject` attribute 豁免这些约束。

Q: 为什么 `init` 之后文件系统才有标签？早期阶段怎么办？
A: 内核启动极早期文件系统还没有标签，这时靠 **`initial_sids`**（初始 SID）提供默认上下文——例如 `sid kernel u:kernel:s0`、`sid init u:r:init:s0`，即内核对象和 init 进程在策略加载前就有一个静态定义的上下文。随后 init 在 `selinux_initialize()` 中做三件事：`selinux_android_load_policy()` 加载二进制策略、`security_setenforce(is_enforcing)` 设置模式、`restorecon` 给 `/dev`、`/sys` 等关键目录**按 `file_contexts` 重新打标签**。之后新创建的对象由各自的创建者负责：zygote 给 App 进程 `setcon()`、installd 给 `/data/data` 打标签、`type_transition` 自动给新建文件定 type。

## 八、篇幅评估与去留建议

**原文篇幅**：PDF 48 页，提取文本 1553 行 / 约 79 KB（约 5 万字符体量）。

**内容密度评估**：**高**。这是三份材料中**知识衰减最慢**的一份：SELinux 的 **TE 语法、安全上下文格式、labeling 机制、Domain Transition 四要素、`neverallow` 语义、`avc: denied` 解读**全部是**十年不过期的标准知识**，且原书覆盖了从概念到 Android 集成（init/zygote/installd）再到实战排查的完整闭环，几乎无注水章节。唯一过时的是 Android 4.4 的具体代码路径与单块 sepolicy 的编译流程，本 md 已在 5.1、5.2 用 Treble 拆分与 APEX 补齐。

**建议**：**建议保留原 PDF**。理由是它不仅提供了「结论」，还提供了从 NSA 原始设计到 Android 落地的**推导过程与源码佐证**，在需要深挖（如写 `neverallow`、设计新 domain、理解 `initial_sids` 与 `fs_use_xattr` 的差别）时，本 md 的浓缩版不足以替代原材料的细节；日常复习与面试可用本 md，遇到具体策略设计问题再回查原 PDF。

---

## 面试追问补充：SEAndroid

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：SEAndroid 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：SELinux 域、策略、最小权限与排障。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

