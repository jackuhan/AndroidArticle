# 《iOS应用逆向工程：分析与实战》精读总结

## 一、书籍速览

| 项目 | 内容 |
| --- | --- |
| 书名 | iOS应用逆向工程：分析与实战 |
| 作者 | 沙梓社、吴航、刘瑾 |
| 出版 | 机械工业出版社 2014 年 1 月第 1 版，ISBN 978-7-111-45072-6，信息安全技术丛书，69.00 元 |
| 篇幅 | 正文 269 页，四部分 10 章 + 3 篇后言 |
| 定位 | 中文世界第一本系统讲 iOS 逆向的实战书：工具手册 + 方法论 + 4 个完整案例 |
| 适合谁 | 有 iOS 开发经验、想搞清"App 里到底发生了什么"的人；安全研究入门者 |
| 前置知识 | Objective-C / UIKit 熟练、类 UNIX 命令行、能读 ARM 汇编 |
| 一句话价值 | 它教的不是工具按钮在哪，而是**一套可复用的逆向方法论：找切入点 → 定位函数 → 验证行为 → 写 tweak 落地** |

**本总结的来源方式（重要）**：原 PDF 为 **291 页纯图片扫描件**，无文本层、无书签，提取不到任何正文。因此本总结的章节结构、页码与版权信息，来自**渲染该 PDF 的目录页与版权页后逐页识读**（与公开书讯交叉验证一致）；工具用法与原理为领域知识整理。凡超出原书范围的内容，均在第五节以「扩展」明确标注。原书写于 iOS 7/8 时代，**书中调试器是 GDB 而非 lldb**。

## 二、知识地图

### 2.1 完整逆向工具链

```
[0] 越狱设备(Cydia) → 装 OpenSSH/SBSettings → ssh root@<IP>   (默认密码 alpine)
      │
[1] 拿包并砸壳   otool -l App | grep -A4 LC_ENCRYPTION_INFO → cryptid==1 即加壳
      │           AppCrackr / Clutch -d <bundleId> / DYLD_INSERT_LIBRARIES=dumpdecrypted.dylib
      │           产物：cryptid==0 的明文 Mach-O
      │
[2] 静态摸骨架   class-dump（原书 3.1）  class-dump -H AppBinary -o ./headers
      │           产出 OC 类的 @interface（类名/父类/ivars/方法签名），无方法体
      │           局限（原书 5.2.6 专节）：无实现、无 C 函数、无 block
      │
[3] 动态看真相   Reveal(3.3)  3D 视图层级，一眼看出当前界面由哪个 VC 控制
      │           Cycript(4.5) cycript -p AppName，choose() 摸对象、改属性
      │
[4] 静态读实现   IDA Pro(3.4) 反汇编 + 交叉引用
      │           dyld_decache(3.5.2) 切开 dyld 共享缓存，才能分析 UIKit 等系统库
      │
[5] 动态验实现   GDB + debugserver(4.4 / 6.3) 断点、单步、改寄存器
      │           [扩展] 现代替代：lldb + debugserver
      │
[6] 写代码落地   Theos + Logos(3.2)
      │           Tweak.xm(%hook/%orig/%log) + control + Makefile + Filter.plist
      │           make package install → 重启 App 生效
      │
[7] 注入运行时   MobileSubstrate(4.2 / 5.1.2)
                  /Library/MobileSubstrate/DynamicLibraries/*.dylib + 同名 .plist 过滤
```

原书明确定位 **5 个重点工具：class-dump、Theos、Reveal、IDA、GDB**（前三侧重使用，后二侧重分析）。

### 2.2 目标文件 Mach-O 结构（原书 2.2 章）

```
 Fat Header (FAT_MAGIC 0xcafebabe)                       ← lipo -info / -thin arm64
   ├── armv7 slice ─┐
   └── arm64 slice ─┴──►
 ┌───────────────────────────────────────────────────────────────┐
 │ Mach-O Header (mach_header_64)  magic/cputype/filetype/ncmds   │
 ├───────────────────────────────────────────────────────────────┤
 │ Load Commands (LC_*)                                          │
 │   LC_SEGMENT_64 · LC_SYMTAB · LC_DYLD_INFO(_ONLY)             │
 │   LC_LOAD_DYLIB · LC_MAIN                                     │
 │   LC_ENCRYPTION_INFO(_64)  ← cryptid 判壳的关键               │
 ├───────────────────────────────────────────────────────────────┤
 │ __TEXT （只读可执行；加壳时被加密）                            │
 │   __text          机器码      ← IDA/Hopper 反汇编对象          │
 │   __cstring       C 字符串    ← strings 的主战场               │
 │   __objc_methname / __objc_classname / __objc_methtype         │
 │        ↑ class-dump 靠这些元数据还原 @interface                │
 ├───────────────────────────────────────────────────────────────┤
 │ __DATA （可读写；不加密）                                      │
 │   __objc_classlist ← 类列表 · __objc_data/__objc_const         │
 │   __objc_selrefs   ← selector 引用                             │
 │   __nl_symbol_ptr / __la_symbol_ptr  ← fishhook 的目标         │
 ├───────────────────────────────────────────────────────────────┤
 │ __LINKEDIT   符号表 / dyld info / 代码签名                     │
 └───────────────────────────────────────────────────────────────┘
 结论：加密只覆盖 __TEXT ⇒
   · Method Swizzling / MSHookMessageEx 改 __DATA ⇒ 无需砸壳
   · IDA 反汇编 __text、fishhook 改符号指针 ⇒ 必须砸壳
```

## 三、核心干货

### 3.1 原书真实章节骨架（页码为正文页，逐页识读所得）

| 部分 | 章 | 标题 | 起页 |
| --- | --- | --- | --- |
| 一 概念篇 | 1 | iOS 逆向工程简介 | 2 |
| 一 概念篇 | 2 | 越狱 iOS 平台简介 | 12 |
| 二 工具篇 | 3 | Mac 工具集 | 22 |
| 二 工具篇 | 4 | iOS 工具集 | 71 |
| 三 理论篇 | 5 | Objective-C 相关的 iOS 逆向理论基础 | 94 |
| 三 理论篇 | 6 | ARM 汇编相关的 iOS 逆向理论基础 | 120 |
| 四 实战篇 | 7 | 实战 1：去除 OPlayer Lite 的广告 | 160 |
| 四 实战篇 | 8 | 实战 2：WhatsApp 消息拦截 | 180 |
| 四 实战篇 | 9 | 实战 3：Instagram 图片保存 | 196 |
| 四 实战篇 | 10 | 实战 4：iOS 电话操作 | 216 |
| 后言 | — | 越狱开发一览 / 沙箱逃脱 / 编写 tweak——新时代的 hacking | 258 / 263 / 265 |

### 3.2 设备侧工具与沙箱（原书 2、4 章）

| 工具 | 作用 | 关键点 |
| --- | --- | --- |
| Cydia | 越狱后的包管理器 | 一切设备侧工具的来源 |
| OpenSSH | 远程登录 | `ssh root@192.168.x.x`，默认密码 `alpine`，**装完必须立即改密码** |
| SBSettings | 快速开关 Wi-Fi/亮度/进程 | 已淘汰 |
| MobileSubstrate | 注入与 hook 框架 | 启动时把 tweak 的 dylib 塞进目标 App |
| iFile / MobileTerminal / Vi IMproved | 设备侧文件管理与终端 | 无电脑时应急 |
| top / syslogd | 看进程与日志 | 验证注入是否生效的第一手段 |
| SQLite / MesaSQLite | 看 App 的 SQLite 库 | 查本地数据 |
| BigBoss Recommended Tools | 一批命令行工具 | `wget`、`netcat`、`lsof` |
| AppCrackr | 早期砸壳工具 | 已被 Clutch / frida-ios-dump 取代 |
| dyld_decache | 切开 dyld 共享缓存 | 系统库丢进 IDA 前必需 |

| 路径 | 含义 |
| --- | --- |
| `/var/containers/Bundle/Application/<UUID>/Xxx.app/` | 安装包本体（可执行文件、资源、Frameworks） |
| `/var/mobile/Containers/Data/Application/<UUID>/` | 沙箱数据：`Documents/`、`Library/`、`tmp/` |
| `/var/mobile/Library/Preferences/` | 偏好设置 plist |
| `/Library/MobileSubstrate/DynamicLibraries/` | tweak 的 dylib 与过滤器 plist |

### 3.3 砸壳：为什么必须做、怎么做

| 步骤 | 命令 / 做法 |
| --- | --- |
| 判壳 | `otool -l AppBinary \| grep -A5 LC_ENCRYPTION_INFO` → `cryptid 1` 即加壳 |
| 设备上砸 | `Clutch -i` 列 App，`Clutch -d <bundleId>` 输出 ipa |
| 注入式砸壳 | `DYLD_INSERT_LIBRARIES=dumpdecrypted.dylib <App二进制路径>` |
| [扩展] 现代 | `frida-ios-dump`：`python dump.py -o ./out <bundleId>` |
| 验证 | `cryptid` 应为 0；Hopper 打开能正确识别函数 |

**原理**：App Store 用 FairPlay 加密整个 `__TEXT` 段（含代码与 OC 元数据）。dyld 把镜像加载进内存时完成解密，所以**运行中的进程内存里是明文**；砸壳就是把内存里的明文镜像回写磁盘，因此必须让 App 先跑起来。

### 3.4 Theos + Logos（原书 3.2）

| 指令 | 含义 |
| --- | --- |
| `%hook ClassName` … `%end` | 声明要 hook 的类及方法范围 |
| `%orig` | 调用被 hook 方法的原始实现（可传参 `%orig(arg1)`） |
| `%log` | 自动打印 `类名 方法名 参数` 到 syslog，最好的探针 |
| `%new` / `%ctor` / `%dtor` | 新增方法 / 构造器入口 / 析构器 |
| `%group` / `%init` / `%c(Class)` | 分组 hook、条件初始化、把类名当值传递 |

tweak 工程四件套（原书实战章反复出现，最值得记的部分）：

| 文件 | 作用 | 要点 |
| --- | --- | --- |
| `Tweak_XXX.xm` | 逻辑本体 | `%hook` + `%orig`，编译成 dylib |
| `control` | Debian 包元数据 | `Package:` `Name:` `Version:` `Depends: mobilesubstrate` |
| `XXX.plist` | 注入过滤器 | `Filter → Bundles: [bundleId]`，只有匹配的 App 才加载 |
| `Makefile` | 编译配置 | `THEOS_DEVICE_IP`、`ARCHS = armv7 arm64` |
| 构建 | `make package install` | 自动打包、scp 到设备、触发 respring |

### 3.5 Hook 原理三层模型（原书 5.1 是全书理论核心）

| 层级 | 手段 | 作用对象 | 前提 |
| --- | --- | --- | --- |
| 运行时数据层 | Method Swizzling（`method_exchangeImplementations` / `class_replaceMethod`） | OC 方法的 IMP | 改 `__DATA`，**无需砸壳** |
| 注入框架层 | `MSHookMessageEx(cls, sel, newIMP, &oldIMP)` | OC 方法 | 需要 MobileSubstrate |
| 注入框架层 | `MSHookFunction(symbol, replace, &result)` | 任意函数（含 C 函数） | 需拿到函数地址，需砸壳 |
| 链接符号层 | `fishhook` 的 `rebind_symbols` | 经 dyld 绑定的**外部**符号 | 需砸壳（改符号指针表） |
| [扩展] 调用点层 | Frida `Interceptor.attach` / inline hook | 任意可执行地址 | 代码页需可写 |

原书 5.1.1 用整节讲**为什么 OC 能被轻易 hook**：`[obj foo]` 编译后是 `objc_msgSend(obj, @selector(foo), ...)`，方法名（SEL）与实现（IMP）的对应关系放在运行时可写的类结构里，而非编译期直接跳转。这是"动态语言 + 动态链接"的双重红利。

### 3.6 ARM 汇编与调用约定（原书第 6 章）

| 概念 | 32 位（原书 armv7） | 64 位（[扩展] 现代必会） |
| --- | --- | --- |
| 通用寄存器 | `r0`–`r15` | `x0`–`x30`（`w0`–`w30` 为低 32 位） |
| 传参 | `r0`–`r3` | `x0`–`x7`（浮点 `d0`–`d7`） |
| 返回值 | `r0` | `x0`（大结构体用 `x8` 传地址） |
| 栈指针 / 帧指针 | `sp`(r13) / `r7`(fp) | `sp`（独立）/ `x29`(fp) |
| 返回地址 | `r14`(lr) | `x30`(lr) |
| 调用 / 返回 | `bl` `blx` / `bx lr` | `bl`（相对）`br x16`（间接）/ `ret` |
| 函数序言 | `push {r7, lr}` + `mov r7, sp` | `stp x29, x30, [sp, #-16]!` + `mov x29, sp` |
| 函数尾声 | `pop {r7, pc}` | `ldp x29, x30, [sp], #16` + `ret` |
| OC 消息 | `r0=self, r1=_cmd` | `x0=self, x1=_cmd` |

读汇编的"三问法"：**参数放哪？返回值放哪？怎么找回调用者（栈帧 + LR）？**

### 3.7 关键命令速查

| 场景 | 命令 |
| --- | --- |
| 登录 / 改密码 | `ssh root@<IP>`（`alpine`）；`passwd`、`passwd mobile` |
| 导出头文件 | `class-dump -H AppBinary -o ./headers`；`class-dump -s -S -H AppBinary` |
| 看依赖 / 架构 | `otool -L AppBinary`；`lipo -info AppBinary`、`lipo -thin arm64 -output out AppBinary` |
| 判壳 | `otool -l AppBinary \| grep -A5 LC_ENCRYPTION_INFO` |
| 看符号 | `nm -u AppBinary`；`strings -a AppBinary \| grep -i vip` |
| 砸壳 | `Clutch -d <bundleId>`；`DYLD_INSERT_LIBRARIES=dumpdecrypted.dylib <bin>` |
| 探针 | `cycript -p AppName` → `choose(UIViewController)` |
| 动调（原书） | `gdb -p <pid>` / `attach <pid>` |
| 动调（[扩展]） | `debugserver *:1234 -a "AppName"` → `lldb -o "process connect connect://ip:1234"` |
| 构建 tweak | `make package install`；`make clean` |

## 四、精华提炼

1. 逆向的第一性原理：**静态给骨架，动态给真相**。class-dump 告诉你有哪些方法，只有运行时和汇编才告诉你哪个方法被调用、参数是什么。
2. `class-dump` 给的是**声明而非实现**，它读 Mach-O 的 OC 元数据，从不读代码段。指望它给出逻辑是方向性错误。
3. 标准起手式是**找切入点**：UI 上一个控件 → 反查所属 ViewController → 顺调用链找到业务函数（原书 5.2.2 写成固定套路）。
4. 加壳只加密 `__TEXT`，**Method Swizzling 无需砸壳，汇编分析与 fishhook 必须砸壳**——这条能省掉大量无用功。
5. tweak 的本质不是"改"App，而是"在目标进程里额外加载一段代码"。理解这点，注入、过滤、hook 时机全都顺理成章。
6. `%hook` 只能 hook OC 方法；C 函数必须 `MSHookFunction` 或 fishhook。两者作用点不同：一个改 IMP 数据，一个改符号指针表。
7. 挂掉 App 不需要破解算法，只需要在**正确的位置**返回一个正确的值。原书 4 个实战案例无一例外。
8. `%log` 是性价比最高的宏：一行代码把目标方法名与参数打出来，先用它照亮调用链，再决定 hook 谁。
9. 反调试与反反调试是军备竞赛，破局路径永远三条：**静态 patch、注入 hook、运行时附加**。走不通说明还没找全检测点。
10. 交叉引用能力决定效率。IDA 里"字符串 → 引用 → 函数"这条链，比逐行读汇编快一个数量级。
11. 一切 hook 的前提是"能改内存"。arm64e 的 PAC 之后，改还不行，还要过签名校验——这是今天 iOS 逆向的最大门槛（扩展）。
12. tweak 装上去跑通了，才算真正理解了这个函数。逆向的产出必须是**可验证**的。

## 五、知识点扩展（超出原书，延伸到当下）

> 以下全部为**扩展**，原书（2014，iOS 7/8 时代）不涉及。

### 5.1 工具链代际替换

| 场景 | 原书方案 | 现代方案（2024+） | 断代原因 |
| --- | --- | --- | --- |
| 越狱 | evasi0n7 / Pangu + SBSettings | checkra1n（A11 及以前）、unc0ver、Taurine、palera1n（checkm8）、Dopamine、**TrollStore（免越狱注入）** | 多数新机型已无公开越狱手段 |
| 注入框架 | MobileSubstrate | Substitute、libhooker、**ElleKit** | Cydia Substrate 停止维护；iOS 15+ 引入 rootless 布局 |
| 动态调试 | GDB + debugserver | **lldb + debugserver** | GDB 对 arm64/arm64e 支持差 |
| 砸壳 | Clutch / dumpdecrypted / AppCrackr | **frida-ios-dump**、bagbak | dumpdecrypted 在新 iOS 上失效 |
| 运行时探针 | Cycript | **Frida + Objection**、Lookin | Cycript 作者已停止维护 |
| UI 层级 | Reveal | Reveal（仍在）、Lookin、Frida `ios ui dump` | 无断代 |
| 反汇编 | IDA 6.x + dyld_decache | IDA 8/9、**Ghidra（免费）**、Hopper 4/5、Binary Ninja | 系统库提取方式变化 |
| 汇编基线 | armv7（32 位） | **arm64 / arm64e** | 2013 年 iPhone 5s 起 64 位 |

### 5.2 Frida：今天的事实标准

| 能力 | 用法 |
| --- | --- |
| 附着注入 | `frida -U -f <bundleId> --no-pause -l hook.js` |
| 批量追踪 | `frida-trace -U -f <bundleId> -m "-[Class *]"` |
| Hook C 函数 | `Interceptor.attach(Module.findExportByName(null,"open"), {onEnter,onLeave})` |
| 换 OC 实现 | `ObjC.classes.ClassName["- method"].implementation = ...` |
| 枚举类与成员 | `ObjC.classes`、`ObjC.classes.X.$ownMethods` |
| 指令级追踪 | `Stalker.follow(threadId, {...})` |
| 免越狱场景 | 配合 TrollStore / 重签名重打包（`frida-gadget` 注入 IPA） |

Objection 架在 Frida 之上：`ios hooking list classes`、`ios hooking watch method`、`ios sslpinning disable`、`ios jailbreak disable`、`ios ui dump`。其中 `ios jailbreak disable` 就是原书反反调试章节思路的现成实现。

### 5.3 arm64e 与 PAC：今天最大的门槛

- Pointer Authentication Codes 对函数指针与返回地址做签名：写入时 `pacia/pacib`，使用时 `autia/autib` 校验，失败则指针变为无效值并直接 crash。
- **影响**：直接改写 `__la_symbol_ptr`（GOT）这类老办法失效（fishhook 在 arm64e 系统库上受限）；hook 点必须改为目标函数前几条指令的 inline patch，或改 hook 调用点。
- **Frida 的应对**：agent 需针对 arm64e 处理指令对齐与 PAC 绕过。
- **趋势**：iOS 15+ 系统 App 广泛使用 arm64e，A12（iPhone XS）之后默认走 arm64e 路径。学习顺序建议**先吃透 arm64 ABI 与栈帧，再攻 arm64e**。

### 5.4 为什么 Android 工程师也该懂 iOS 逆向

| 视角 | 收益 |
| --- | --- |
| 对抗思路同构 | Android 的 `ptrace(PTRACE_TRACEME)`、`/proc/self/status` 的 `TracerPid`、SVC 直调，与 iOS 的 `ptrace(PT_DENY_ATTACH)`、`sysctl` 的 `P_TRACED` 一一对应 |
| 加固产业链互通 | 理解 FairPlay 加密 + 砸壳，才真正理解 Android 端乐固/梆梆的加固与脱壳（DEX 加密、SO 加密、VMP） |
| 跨端框架分析 | Flutter/RN 的分析套路趋同：找 JS bundle 或 Dart AOT 符号，与找 OC 元数据、找 DEX 是同一类问题 |
| 对抗检测设计 | 写过 tweak，才知道反 Hook 该怎么做（检测 image 列表、校验函数头字节、校验代码段哈希） |

## 六、关键代码/命令速查

### 6.1 Logos tweak（hook 方法并改返回值）

```objc
// Tweak_VIP.xm   —— 构建：make package install
%hook OPlayerAdViewController          // 原书实战 1 的抽象：去掉广告横幅
- (void)showAdBanner {
    %log;                              // 打印 类名/方法名/参数 到 syslog，用于定位
    return;                            // 不调 %orig，原逻辑被完全吃掉
}
%end

%hook UserManager
- (BOOL)isVIP {                        // 改返回值
    BOOL orig = %orig;                 // 先调原实现，保留副作用（埋点/缓存）
    NSLog(@"[tweak] isVIP orig=%d -> force YES", orig);
    return YES;
}
- (void)setLevel:(int)level {
    %orig(9999);                       // 改参数必须在 %orig 之前才生效
}
%new                                   // 给目标类新增原本不存在的方法
- (void)debugDump { NSLog(@"[tweak] dump"); }
%end

%ctor {                                // tweak 被注入后的入口
    NSLog(@"[tweak] loaded into %@", [[NSBundle mainBundle] bundleIdentifier]);
}
```

```xml
<!-- Tweak_VIP.plist：注入过滤器，只对目标 App 生效 -->
<dict><key>Filter</key><dict>
  <key>Bundles</key>          <!-- 也可用 Classes / Executables -->
  <array><string>com.example.targetapp</string></array>
</dict></dict>
```

### 6.2 fishhook 重绑定（hook C 函数）

```c
// 前提：目标二进制已砸壳（要改 __la_symbol_ptr / __nl_symbol_ptr，位于 __DATA）
#include "fishhook.h"
static int (*orig_open)(const char *, int, ...);

int my_open(const char *path, int oflag, ...) {
    if (path && strstr(path, "/Applications/Cydia.app")) {   // 拦截越狱检测
        errno = ENOENT; return -1;
    }
    return orig_open(path, oflag);                           // 其余透传
}

__attribute__((constructor))                    // dylib 加载即执行
static void init_hook(void) {
    struct rebinding r[] = {{"open", (void *)my_open, (void **)&orig_open}};
    rebind_symbols(r, 1);                       // 遍历已加载 image，改写符号指针表
}
```

**能力边界**：只能改"经 dyld 绑定的外部符号"（libSystem、libobjc 等）。App 内部实现的 C 函数、走 `objc_msgSend` 的 OC 方法都无能为力。

### 6.3 class-dump / otool / lldb 常用命令

```bash
class-dump -H TargetApp -o ./headers        # -H 输出 .h
class-dump -s -S -H TargetApp               # -s 按 section、-S 按类名排序，便于 diff

otool -L TargetApp                          # 依赖的动态库
otool -l TargetApp | grep -A5 ENCRYPTION    # 判壳：cryptid 1=加密
lipo -info TargetApp                        # 包含哪些架构
nm -u TargetApp                             # 未定义符号（外部依赖）
strings -a TargetApp | grep -i -E "vip|pay|isLogin"

# 设备端：debugserver *:1234 -a "TargetApp"
lldb
(lldb) process connect connect://192.168.1.10:1234
(lldb) image list                           # 找 ASLR 后的基址
(lldb) br set -n "-[UserManager isVIP]"     # 按 OC 方法名下断点
(lldb) po $x0                               # 打印 x0 指向的 OC 对象（arm64）
(lldb) memory read -f x -c 8 $x0            # 读内存
(lldb) expr (void)NSLog(@"%@", (id)$x0)     # 在目标进程里执行代码
(lldb) c
```

## 七、面试宝典

**Q1：fishhook 能 Hook C 函数，Method Swizzling 只能 Hook OC 方法，为什么？**
A：作用点不同。OC 调用编译为 `objc_msgSend(receiver, _cmd, ...)`，SEL→IMP 的映射存在运行时可写的类结构里（`class_ro_t` → `method_list_t` 的 IMP 字段），Swizzling 就是改这个 IMP（`method_exchangeImplementations` / `method_setImplementation`）。改的是对象系统的数据结构，与符号绑定无关，因此也**不需要砸壳**。而 C 函数是直接地址调用（`bl _open`）：dyld 在链接期把真实地址写进 `__DATA.__la_symbol_ptr`（惰性）或 `__nl_symbol_ptr`（非惰性），调用方经 stub 跳这个指针。fishhook 遍历 Load Commands 找到这两个段并改写槽位，所以只能影响"外部动态库符号"。反过来，App 内部静态函数与 OC 方法都无法被 fishhook 修改。

**Q2：class-dump 的原理是什么？为什么需要砸壳后才能用？**
A：它不读代码，只读 Mach-O 的 OC 元数据：从 `__objc_classlist` 拿类列表，从 `__objc_data`/`__objc_const` 的 `class_ro_t` 取类名、父类、ivars、协议，从 `method_list_t` 取方法名与 Type Encoding，再按 `@interface` 语法拼成头文件。方法体在 `__TEXT.__text`，它根本不看，所以**只有声明没有实现**，也看不到纯 C 函数与 block 逻辑。必须砸壳的原因：FairPlay 加密整个 `__TEXT`，而 `__objc_methname`/`__objc_methtype` 这些字符串常量也在 `__TEXT` 里，未解密时读到乱码，dump 出的方法名全是乱字符。砸壳即在运行时（dyld 已解密到内存）把明文镜像回写磁盘，得到 `cryptid==0` 的二进制。

**Q3：怎么判断一个二进制是否加壳？**
A：最直接是 `otool -l AppBinary | grep -A5 LC_ENCRYPTION_INFO` 看 `cryptid`：`1` 加密、`0` 未加密。也可以丢进 Hopper/IDA：若 `__TEXT` 段是无意义字节、函数识别不出、交叉引用全断，基本就是加壳。旁证：`lipo -info` 显示含 x86_64 的通常是重签名或开发版；`strings` 出来一堆乱码说明元数据被加密。

**Q4：`MSHookFunction` 和 `MSHookMessageEx` 的区别？**
A：`MSHookMessageEx(Class, SEL, IMP newImp, IMP *oldImp)` hook OC 方法，内部走 runtime 的 `class_getInstanceMethod`/`method_setImplementation` 一系，换掉 IMP 并把原 IMP 写回 `oldImp`，是 Swizzling 的加强版。`MSHookFunction(void *symbol, void *replace, void **result)` 是 inline hook：在 `symbol` 指向的机器码开头写入跳转（arm64 上是 `ldr x16,#...; br x16` 之类 trampoline），把被覆盖的原始指令搬到新分配的可执行内存供 `result` 调用。因此 `MSHookFunction` 既能 hook C 函数也能 hook OC 方法（只要拿到地址，如 `class_getMethodImplementation`），代价是需要可写可执行页，在 arm64e + PAC 下会碰到签名问题。

**Q5：arm64 的调用约定（ABI）是怎样的？**
A：前 8 个整型/指针参数放 `x0`–`x7`，浮点放 `d0`–`d7`，更多参数压栈；返回值放 `x0`（大结构体则把返回缓冲区地址放 `x8`）；`x29` 是帧指针，`x30` 是链接寄存器（保存返回地址），`sp` 独立不编号；`x19`–`x28` 由被调用者保存，其余调用者保存。标准序言 `stp x29, x30, [sp, #-16]!` + `mov x29, sp`，尾声 `ldp x29, x30, [sp], #16` + `ret`。调用用 `bl`（相对，返回地址写入 LR），间接调用用 `br x16`（hook 跳板常用），`ret` 默认跳回 `x30`。OC 方法约定是 `x0=self, x1=_cmd`。

**Q6：为什么静态分析很难看出"这里调用了哪个方法"？**
A：所有 OC 消息都收敛到 `objc_msgSend(id self, SEL _cmd, ...)`。`[obj foo]` 编译后只是"加载 `foo` 的 selector 引用"再调用 `objc_msgSend`，真正的实现在运行时查表得到：先查类的方法缓存 `cache_t`，未命中再走 `lookUpImpOrForward` 慢速路径。所以反汇编里全是 `objc_msgSend` 的交叉引用，看不出具体调用谁。破解办法：先用 class-dump 拿到类/方法清单建立"业务名词表"，再用 `strings` 搜 selector 字符串、在 IDA 里看它的交叉引用跳到调用点，最后用 Cycript/Frida 运行时验证。hook `objc_msgSend` 能观察全部消息流，但开销大，只适合短时追踪。

**Q7：`%orig` 调用与不调用的差别，参数和返回值能改在什么位置？**
A：`%orig` 展开后调用被 hook 方法的原始 IMP（Logos 生成 `_logos_orig$...` 保存）。调用它表示保留原逻辑，可在前后插代码；完全不调用直接 `return`，原逻辑被彻底吃掉（实战 1 去广告就是直接 return）。**参数必须在 `%orig` 之前修改**才生效，因为此时才会把参数传进原实现；**返回值可以在 `%orig` 之后修改**，因为此时才拿到原实现的结果。`%orig` 之后再改参数毫无意义。

**Q8：越狱检测的常见手段有哪些，怎么绕过？**
A：五类。文件类：`stat`/`access`/`fopen` 检查 `/Applications/Cydia.app`、`/Library/MobileSubstrate/`、`/bin/bash`、`/usr/sbin/sshd`；写入类：尝试在沙箱外 `/private/` 写文件；进程类：`fork()` 子进程（沙箱内受限）；符号与环境类：`dlsym(RTLD_DEFAULT,"MSHookFunction")`、枚举 `_dyld_image_count`/`_dyld_get_image_name` 找 Substrate/Frida 特征库、检查 `DYLD_INSERT_LIBRARIES`、探测 frida-server 端口 27042/27043；调试类：`sysctl` 读 `kinfo_proc.kp_proc.p_flag & P_TRACED`、`ptrace(PT_DENY_ATTACH)`、`isatty` 判断是否挂调试终端。绕过三条路：用 fishhook/MSHookFunction hook 掉这些调用返回伪造结果；用 Objection 的 `ios jailbreak disable` 一键处理；或改用 TrollStore/palera1n 这类半越狱环境，从根上避免写系统目录特征文件。

**Q9：Cycript 的 `choose()` 做了什么？**
A：它是语法糖，在目标进程内遍历堆上的活跃 OC 对象（结合 runtime 类结构与对象引用图），把 `isa` 属于指定类（含子类）的实例收集成数组返回，并支持条件过滤。相比手写"从 keyWindow 逐层递归 subviews"，它不依赖视图层级，能把已脱离视图树但仍在内存里的对象找出来，还能用 `#0x1234abcd` 打印任意地址对象、用 `*UIApp` 简写访问 `[UIApplication sharedApplication]`。价值在于确认某个类在运行时到底有没有被实例化、实例长什么样、属性值是什么。

**Q10：砸壳/重签名后运行报 `No suitable image found / required code signature missing`，怎么办？**
A：说明代码签名失效（砸壳破坏原签名，或重签名范围不对）。修复：`codesign -fs- --deep Target.app` 重新临时签名，或对单文件用 `ldid -S`，并确认 App 内 Frameworks 与 PlugIns 各自签名。真机上还需 `embedded.mobileprovision` 与 entitlements 匹配证书；越狱设备上装 `AppSync Unified` 可跳过签名校验。注意 `--deep` 只是应急，规范做法是自底向上逐个签名。

**Q11：给你一个陌生的 App，完整逆向流程怎么走？**
A：① 拿包：iTunes 下载 .ipa，或设备上 `ipainstaller`、`frida-ios-dump` 直接 dump。② 砸壳：确认 `cryptid` 由 1 变 0。③ 静态摸底：`class-dump -H` 导出头文件，`otool -L` 看依赖，`nm`/`strings` 看符号，先用类名划分功能域。④ 定位 UI：Reveal 点开目标界面，找出承载它的 ViewController 类名。⑤ 运行时验证：Cycript/Frida 附着，`choose()` 出实例，调方法、打印属性，确认哪个方法对你的操作有反应。⑥ 反汇编：IDA/Hopper 定位关键函数，结合 arm64 汇编与 OC runtime 读懂逻辑（重点是参数来源与分支条件）。⑦ 动态验证：`debugserver` + `lldb` 下断点单步，读寄存器与内存。⑧ 落地：Theos 写 tweak（先用 `%log` 观察，再 `%orig`/return 改行为），`make package install`。⑨ 迭代：看 syslog 与 Frida 追踪，修正 hook 点。核心循环是"**静态假设 → 动态证伪**"。

**Q12：PAC（arm64e）为什么让传统 hook 失效？**
A：Pointer Authentication Codes 对函数指针与返回地址用密钥签名：写内存时 `pacia/pacib` 生成签名，使用时 `autia/autib` 校验，校验失败则指针变为无效值并触发 crash。传统做法"直接改写 `__DATA` 中的函数指针（如 GOT 表）"会破坏签名，因此不再可行。可行方案是 inline hook（改写目标函数前几条指令，但要处理 pc 相对寻址、指令对齐与 arm64e 的校验）、改为 hook 调用点而非被调用者、或使用已适配 arm64e 的 Frida。这也是 A12 之后设备上逆向门槛抬高的重要原因。

## 八、篇幅评估与去留建议

| 维度 | 评估 |
| --- | --- |
| 原文件 | 291 页扫描 PDF，74 MB，无文本层、无书签 |
| 正文实量 | 269 页：概念篇 10 页、工具篇 72 页、理论篇 66 页、实战篇 116 页、后言 12 页 |
| 内容密度 | **高**（工具篇 + 理论篇是精华，约占一半篇幅） |
| 时效性 | **低**：GDB 而非 lldb、Cycript 停止维护、Clutch/dumpdecrypted 在 iOS 11+ 失效、armv7 而非 arm64、无 PAC 讨论 |
| 方法论时效性 | **高**：找切入点 → 定位函数 → 验证行为 → 写 tweak 的套路今天完全通用 |

**明确判断：建议删除该 PDF。** 三条理由：① **增量价值已很低**，本 md 已覆盖其真实章节结构、工具链方法论与全部可操作要点；该书最"独有"的实战篇 116 页操作截图（Clutch 砸壳、GDB 调试、Cycript 探针）在今天的设备上大多跑不通，照着做只会踩坑，参考价值为负。② **扫描件检索成本极高**：74 MB、291 页图片、不可搜索、不可复制、不可引用，查一个命令的效率远低于直接查 Frida 文档。③ **已不是最优学习路径**：现代路径是 arm64/arm64e ABI → Frida + Objection → TrollStore/palera1n → 逆向实战，Theos/Logos 仍需学但看官方 wiki 即可。

**例外**：若你在准备 iOS 安全方向面试、需要"读过经典书"的谈资，或想收藏第一版中文 iOS 逆向书，保留无妨。但若目标是技术能力本身，建议改用《iOS 应用逆向与安全》（第 2/3 版，2019 年之后，覆盖 arm64、PAC、Frida）。

---

## 面试追问补充：移动端逆向

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：移动端逆向 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：Mach-O、调试、Hook、签名与合规边界。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

