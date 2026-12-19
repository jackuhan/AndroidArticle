# 《深入理解 Android 之 Xposed》
## 一、书籍速览
### 定位
- **主线位置**：位于“字节码操作（ASM）→ 编译期/加载期织入（AOP）→ 运行期方法 Hook（Xposed）”的最上层，关注不重打目标 APK 时如何改变进程内方法行为。
- **原书内容**：以 Android 4.4.4、32 位 Dalvik、非 SELinux 主线，拆解 XposedInstaller、替换版 `app_process`、`XposedBridge.jar`、`findAndHookMethod`、模块加载与资源 Hook。
- **作者/来源**：来源于“深入理解 Android”系列的 Java 虚拟机专题文章，文档信息指向 Innost，成文于 2015 年。
- **适合谁**：Android Framework/ART、插件化、动态调试、系统定制与兼容性研究人员。
- **前置知识**：Zygote/进程孵化、JNI、Dalvik/ART、反射、ClassLoader、Android 启动流程；建议先掌握 ASM 与 AOP。
- **一句话价值**：Xposed 的关键不是“反射调用”，而是把 Hook 框架提前注入 Zygote，让所有子进程继承运行时并把目标方法重定向到统一回调链。
- **内容边界**：第二至四节主要提炼原书；第五节为当下扩展；第六节代码同时提示经典 API 与现代兼容边界。
## 二、知识地图
### 从系统启动到 App Hook
```text
init
 │ 启动 app_process
 ▼
┌───────────────────────────┐
│ Xposed 版 app_process     │ 经典方案替换 /system/bin/app_process
└─────────────┬─────────────┘
              │ 创建 VM，onVmCreated / native 初始化
              ▼
┌───────────────────────────┐
│ XposedBridge.main         │
│ initNative                │ 注册 JNI/Hook 能力
│ initForZygote             │ Hook 系统关键点
│ loadModules               │ 读取模块与 xposed_init
└─────────────┬─────────────┘
              │ Zygote fork
       ┌──────┴──────────┐
       ▼                 ▼
  system_server        App 进程
       │                 │ ActivityThread.handleBindApplication
       │                 ▼
       │        IXposedHookLoadPackage.handleLoadPackage
       │                 │
       └─────────────────┴─> findAndHookMethod(...)
```
### 单次方法调用的 Hook 分派
```text
调用目标方法
    │
    ▼
ART/Dalvik 已修改的方法入口
    │ Dalvik 原书：nativeFunc → hookedMethodCallback
    ▼
XposedBridge.handleHookedMethod
    │
    ├─ 依优先级执行 beforeHookedMethod(param)
    │       └─ 可改 param.args / setResult / setThrowable / returnEarly
    ├─ 若未提前返回：invokeOriginalMethodNative(...)
    └─ 逆序执行 afterHookedMethod(param)
            └─ 可读取或覆盖结果/异常
```
### 模块接口关系
```text
assets/xposed_init
        │ 指定入口类
        ▼
┌─────────────────────────────────────────────┐
│ IXposedHookZygoteInit                       │ Zygote 初始化一次
│ IXposedHookLoadPackage                      │ 每个目标包加载时
│ IXposedHookInitPackageResources             │ 资源初始化时（经典 API）
│ IXposedHookCmdInit                          │ 命令行进程（历史接口）
└─────────────────────────────────────────────┘
        │
        ▼
XposedHelpers.findAndHookMethod / hookAllMethods
        │
        ▼
XC_MethodHook 或 XC_MethodReplacement
```
## 三、核心干货
### 1. 原书中的 Xposed 工程分工
| 工程 | 职责 |
|---|---|
| XposedInstaller | 安装/启停框架、发现和管理模块 App，需要 Root 完成系统级安装 |
| Xposed | native 与替换版 `app_process`，把框架植入 Zygote/Dalvik/ART |
| XposedBridge | Java API 与回调分派，产物为 `XposedBridge.jar` |
| XposedTools | 基于 AOSP 构建不同 SDK/架构版本的工具 |
- 原书安装流程会备份系统 `app_process` 为 `app_process.orig`，再放入 Xposed 版本，并部署 `XposedBridge.jar`。
- Xposed 不是普通“插件容器”：它改造系统进程启动根基，所以经典安装要求 Root、写系统分区并重启。
### 2. 为什么注入 Zygote 就能覆盖几乎所有 App
- Android Java 进程大多由 Zygote fork；框架在 fork 前已加载 native 库、Java bridge 与模块信息，子进程继承这些内存和能力。
- `initForZygote()` 先 Hook `ActivityThread.handleBindApplication`、system_server 启动点、`LoadedApk` 构造等关键位置。
- App 完成包信息/ClassLoader 初始化时，框架构造 `XC_LoadPackage.LoadPackageParam` 并调用模块的 `handleLoadPackage()`。
- 模块再使用目标 App 的 `lpparam.classLoader` 精确查找类并安装 Hook；不用目标 ClassLoader 是最常见的 `ClassNotFoundError` 原因。
- 同进程可能装载多个 APK，所以原书还通过 `LoadedApk` 路径补充派发。
### 3. `findAndHookMethod` 用法与参数
```java
XposedHelpers.findAndHookMethod(
    "com.example.target.UserService", // 目标类名
    lpparam.classLoader,               // 目标 App ClassLoader
    "displayName",                    // 方法名
    String.class, int.class,           // 依次列出精确参数类型
    new XC_MethodHook() { ... }         // 最后一个参数必须是回调
);
```
- 也可传 `Class<?>` 直接 Hook：`findAndHookMethod(clazz, name, parameterTypesAndCallback)`。
- 参数是可变数组：前 N 项是参数类型（`Class` 或类名字符串），最后一项是 `XC_MethodHook`。
- 查找是精确匹配；重载、基本类型与包装类型、数组、混淆名、厂商 ROM 改签名都会导致失败。
- 构造器使用 `findAndHookConstructor`/`hookAllConstructors`；全重载方法可用 `hookAllMethods`，但影响范围更大。
- Hook 前先判断 `packageName` 和必要时的 `processName`，否则回调会在无关进程反复安装。
### 4. `XC_MethodHook.MethodHookParam`
| 字段/方法 | 含义 | 使用要点 |
|---|---|---|
| `param.thisObject` | 实例方法 receiver | 静态方法为 `null` |
| `param.method` | 被 Hook 的 `Member` | 可读方法名、声明类、签名 |
| `param.args` | 参数数组 | before 中修改会传给原方法 |
| `param.getResult()` | 当前结果 | 原方法完成后或提前设值后可读 |
| `param.setResult(v)` | 覆盖结果并可提前返回 | 类型必须与目标返回兼容 |
| `param.getThrowable()` | 当前异常 | after 中可观察/替换 |
| `param.setThrowable(t)` | 令调用抛异常 | 谨慎保持 API 契约 |
| `param.hasThrowable()` | 是否异常结束 | after 中分支处理 |
- `beforeHookedMethod` 从高优先级向低优先级执行；若某回调提前返回，未执行的 before 被跳过。
- `afterHookedMethod` 对已执行的回调逆序调用，形成嵌套洋葱模型；每层都可恢复/覆盖结果或异常。
- 不要长期持有 `thisObject`、参数或 Context，模块代码与目标进程同生存期，易造成泄漏。
### 5. `XC_MethodHook` 与 `XC_MethodReplacement`
| 类型 | 行为 | 适用场景 |
|---|---|---|
| `XC_MethodHook` | 原方法前后插入逻辑，可选择提前返回 | 记录、改参数、结果后处理 |
| `XC_MethodReplacement` | 直接由 `replaceHookedMethod` 提供结果，默认不执行原方法 | 完全替换、固定返回值 |
- `XC_MethodReplacement.returnConstant(value)` 可快速固定返回。
- 需要“多数情况走原逻辑、少数情况替换”时用 `XC_MethodHook` 的 before + `setResult()` 更清晰。
### 6. `handleHookedMethod` 的核心语义
1. 从目标 `Member` 找到已注册的 callback set；同一方法可被多个模块 Hook。
2. 构造 `MethodHookParam`，填入 `method`、`thisObject`、`args`。
3. 顺序执行 before callbacks；回调可改参数或设置提前返回。
4. 未提前返回时调用 `invokeOriginalMethodNative`。
5. 捕获原方法返回值或异常写入 param。
6. 逆序执行已运行的 after callbacks；单个 after 抛错时框架尝试恢复前一状态，避免破坏整条链。
7. 最终返回结果或抛出 param 中保存的异常。
- 这套结构和 AOP 的 `@Around + proceed()` 很像，但发生在运行期方法入口，且多个模块共享一条动态回调链。
### 7. Dalvik 原书的 native Hook 原理
- `hookMethodNative` 找到 Java 反射对象对应的 Dalvik `Method`。
- 保存原方法信息，并把目标方法标记为 native，把 `nativeFunc` 改为 `hookedMethodCallback`。
- 后续 Dalvik 调用该 Java 方法时会转入 native callback，再回到 `XposedBridge.handleHookedMethod`。
- 需要执行原实现时，`invokeOriginalMethodNative` 使用备份元数据绕过 Hook。
- **原书边界**：主线只分析 32 位 Dalvik、非 SELinux；不能直接套用到现代 ART。
### 8. 模块发现与 `xposed_init`
- 模块本质上仍是 APK；经典框架通过 Manifest 元数据识别其为 Xposed module。
- `assets/xposed_init` 每行写一个入口类全限定名；该类实现一个或多个 Xposed 接口。
- `loadModules()` 读取启用列表、加载模块 APK、解析 `xposed_init`、校验接口并注册回调。
- 模块不应把 Xposed API 打包进 APK；通常以 `compileOnly/provided` 引用，避免类加载器中出现两份 API。
### 9. `IXposedHookLoadPackage` 等接口
| 接口 | 回调 | 使用位置 |
|---|---|---|
| `IXposedHookLoadPackage` | `handleLoadPackage(LoadPackageParam)` | 目标 App/system_server 包加载后安装方法 Hook |
| `IXposedHookZygoteInit` | `initZygote(StartupParam)` | 所有 fork 前的一次性初始化、模块路径获取 |
| `IXposedHookInitPackageResources` | `handleInitPackageResources(...)` | 经典 Xposed 的运行时资源替换 |
| `IXposedHookCmdInit` | `initCmdApp(StartupParam)` | 历史命令行 App 进程场景 |
- `lpparam.packageName` 是包名，`processName` 是当前进程名，`isFirstApplication` 可区分首个 Application。
- system_server 常以 `packageName == "android"` 判断；Hook 核心服务失败可能造成系统重启循环，必须先在可恢复环境测试。
### 10. 能做什么，不能做什么
| 能力 | 结论 |
|---|---|
| Hook Java 方法/构造器 | 可以；可读改参数、结果、异常 |
| Hook 系统服务/第三方 App | 可以，但取决于注入范围、类加载时机、系统版本和混淆 |
| 同一方法多个 Hook | 可以，由 callback set 排序并派发 |
| 直接 Hook 任意 native C/C++ 函数 | **标准 `findAndHookMethod` 不可以**；需另用 inline/PLT hook |
| 修改 APK 磁盘文件 | 不会；Xposed 主要做进程内修改 |
| 改资源 | 原书经典 Xposed **可以运行时替换资源**，但不是改 APK 文件；现代实现支持度需按框架版本确认 |
| Hook 未执行进程 | 不可以；必须先让框架注入并运行到安装 Hook 的时机 |
| 无视方法不存在/签名变化 | 不可以；ROM、版本、混淆变化会直接导致查找失败 |
- 因此“Xposed 不能改资源”不准确：它不能把资源永久写回 APK，但原书明确分析了 `XResources.setReplacement()` 和 `setSystemWideReplacement()`。
### 11. 原书的资源 Hook
- 框架 Hook `ResourcesManager` 等资源创建路径，用 `XResources` 扩展/替换普通 `Resources`。
- 模块经 `IXposedHookInitPackageResources` 得到资源参数，再调用 `setReplacement(package, type, name, value)`。
- 系统资源可通过 `setSystemWideReplacement()` 替换；获取字符串等调用进入 `XResources` 后先查询 replacement。
- 资源 ID、主题、layout inflate、split APK 和新 Android 资源实现都会增加兼容成本，因此现代模块不可假定经典 API 全面可用。
## 四、精华提炼
1. Xposed 能 Hook 大量 App 的根因是**先进入 Zygote，再随 fork 进入子进程**。
2. 模块只是声明 Hook 规则；真正改变方法入口的是 Xposed/ART native Hook 层。
3. `handleLoadPackage()` 的首要动作不是找类，而是先筛 `packageName/processName`。
4. `lpparam.classLoader` 决定能否看到目标 App 类，类加载器用错是第一大故障源。
5. `param.args` 改输入，`setResult` 改输出并可短路，`setThrowable` 改异常路径。
6. before 正序、after 逆序，使多个模块形成可组合但也可能互相干扰的洋葱调用链。
7. `XC_MethodReplacement` 是彻底替换；能用普通 Hook 条件短路时，不要滥用 Replacement。
8. 经典 Dalvik Hook 靠改 `Method.nativeFunc`；现代 ART 的方法结构、入口点和优化器都不同。
9. Root 不是 Java Hook 语义所必需，而是“把框架注入受保护的 Zygote/系统进程”所必需。
10. Xposed 标准 API 不直接 Hook native 函数；Java/ART Hook、inline hook、PLT hook 是三类不同层次。
11. 资源 Hook 是运行时替换映射，不等于修改 APK 资源文件。
12. 系统更新后 Hook 失效通常不是回调代码错，而是目标签名、ART 布局、内联策略或注入链发生变化。
## 五、知识点扩展（超出原书，延伸到当下）
### 1. 从原版 Xposed 到 LSPosed
> 本节为**扩展内容**；原书主体是 2015 年的 Dalvik/早期 ART 方案。
| 框架 | 注入/Hook 基础 | 时代与定位 |
|---|---|---|
| 原版 Xposed（rovo89） | 替换 `app_process`，Dalvik/ART 定制 | 官方经典版本止于 Android 8.1；Android 9 主要依赖社区方案 |
| EdXposed | Riru 注入 + YAHFA/SandHook | Android 8/9 之后的重要过渡方案，现多为历史维护状态 |
| LSPosed | Riru/Zygisk 注入 + LSPlant ART Hook | 支持作用域隔离；现代维护分支覆盖 Android 8.1～15 |
| TaiChi | App 重打包/容器化思路 | 可免 Root，但覆盖系统进程和兼容范围不同，不能等同 Zygote 级 Xposed |
- 原 LSPosed 公共仓库最终 README 明确到 Android 8.1～14，并于 2024 年归档；当前社区维护分支已覆盖 Android 15。选型要同时核对来源透明度、目标 ROM 和实际 release。
- LSPosed 只向用户勾选的作用域注入，比经典全局注入更利于稳定性与隔离，但模块仍可能因 Hook 系统服务影响整机。
### 2. Riru → Zygisk 的注入演进
> 本节为**扩展内容**。
- **经典 Xposed**：直接替换系统 `app_process`，侵入 `/system`，OTA/版本适配成本高。
- **Riru**：借助 Magisk 在 Zygote 启动阶段加载模块 native 库，为 EdXposed/早期 LSPosed 提供注入入口。
- **Zygisk**：Magisk 将 Zygote 注入能力内建化，模块在 app specialization 前后获得回调；现代 LSPosed 通常以 Zygisk module 运行。
- 演进目标是 systemless、可模块化、降低直接改系统分区的成本；但 Root、启动链和版本耦合依旧存在。
### 3. 为什么 ART 比 Dalvik 难 Hook
> 本节为**扩展内容**。
- Dalvik 的解释执行模型和 `Method` 布局相对直接，原书可通过标记 native + 改 `nativeFunc` 完成跳转。
- ART 存在 AOT/JIT、quick/interpreter/JNI 多入口、inline cache、方法内联、去优化与 GC/线程挂起协作。
- `ArtMethod` 是私有实现，字段顺序和入口点随 Android 版本/厂商改动；按固定 offset 修改会写错内存或直接崩溃。
- 方法若已被内联，调用点可能根本不再经过被 Hook 的入口；现代框架需触发 deoptimization、禁止/撤销内联或修补调用路径。
- Android 隐藏符号、符号裁剪、CFI/代码页权限、SELinux 与 ABI 差异继续提高 native 适配难度。
- LSPlant 提供 ART Java 方法 Hook/unhook、inline deoptimization，并依赖符号解析与底层 inline hook 能力屏蔽版本差异。
### 4. Java/ART Hook、inline hook、PLT hook
> 本节为**扩展内容**。
| 类型 | 改哪里 | 能拦什么 | 优缺点 |
|---|---|---|---|
| ART method hook | `ArtMethod`/解释器或 quick entry | Java/Kotlin 方法 | 语义高层，但强依赖 ART 内部实现与优化状态 |
| inline hook | 目标函数开头机器指令 | 本地函数全部直接调用路径 | 覆盖广；需改代码页、构造 trampoline、处理指令重定位 |
| PLT hook | 调用模块的 GOT/PLT 重定位项 | 经动态链接表调用的外部符号 | 稳定且无需改目标函数体；拦不到同 so 内直接调用/静态链接/已内联 |
- `xhook`、`bhook` 属于 Android ELF 的 PLT hook 思路；LSPlant 的底层依赖 inline hooker 与 ART symbol resolver。
- 选择标准：Hook Java 语义用 ART hook；拦 libc/NDK 跨 so API 优先 PLT；必须覆盖函数内直接调用时才考虑 inline hook。
### 5. 现代模块兼容策略
> 本节为**扩展内容**。
- 目标方法按“包版本/SDK/ROM”分支解析，先 `findClassIfExists`/反射枚举，再安装 Hook，避免一次失败拖垮进程。
- 不依赖字段固定 offset，不假设方法一定未内联；把版本适配集中到 compatibility layer。
- 只在必要作用域加载；不要在 Zygote callback 做重 IO，不在高频方法同步写日志。
- 用可恢复设备/模拟器验证 system_server Hook；为模块提供 fail-open 与禁用入口，避免启动循环。
- R8 混淆目标 App 后，类名/方法名不稳定；更可靠的是稳定接口、结构特征或版本化映射，但仍没有通用“永不失效”方案。
## 六、关键代码速查
### 1. 模块声明文件
```text
# app/src/main/assets/xposed_init
com.example.xposed.DemoModule
```
```xml
<meta-data android:name="xposedmodule" android:value="true" />
<meta-data android:name="xposeddescription" android:value="Demo module" />
<meta-data android:name="xposedminversion" android:value="82" />
```
### 2. 完整的 `IXposedHookLoadPackage` 示例
```java
public final class DemoModule implements IXposedHookLoadPackage {
    @Override public void handleLoadPackage(XC_LoadPackage.LoadPackageParam p) {
        if (!"com.example.target".equals(p.packageName) ||
            !"com.example.target".equals(p.processName)) return;
        XposedHelpers.findAndHookMethod("com.example.target.UserService",
            p.classLoader, "displayName", String.class, new XC_MethodHook() {
                @Override protected void beforeHookedMethod(MethodHookParam p) {
                    XposedBridge.log("arg=" + p.args[0]);
                    p.args[0] = ((String) p.args[0]).trim();
                }
                @Override protected void afterHookedMethod(MethodHookParam p) {
                    if (!p.hasThrowable()) p.setResult("[hooked] " + p.getResult());
                }
            });
    }
}
```
### 3. 条件短路与固定返回
```java
XposedHelpers.findAndHookMethod(clazz, "isFeatureEnabled", String.class,
    new XC_MethodHook() {
        @Override protected void beforeHookedMethod(MethodHookParam p) {
            if ("demo".equals(p.args[0])) p.setResult(true); // 跳过原方法
        }
    });
XposedBridge.hookAllMethods(clazz, "debugMode",
    XC_MethodReplacement.returnConstant(false));
```
### 4. 经典资源替换示例
```java
public final class ResourceModule implements IXposedHookInitPackageResources {
    @Override public void handleInitPackageResources(
            XC_InitPackageResources.InitPackageResourcesParam p) {
        if ("com.example.target".equals(p.packageName))
            p.res.setReplacement(p.packageName, "string", "app_name", "Hooked App");
    }
}
```
- 此 API 展示原版 Xposed 资源能力；LSPosed/新 Android 上是否可用要按当前框架和目标版本验证。
## 七、面试宝典
### Q: 1：Xposed 怎么做到 Hook 任意 App？
A:框架先注入 Zygote，加载 native Hook 层、`XposedBridge` 和模块；App 从 Zygote fork 后继承框架。App 建立 `LoadedApk/ClassLoader` 时触发 `IXposedHookLoadPackage`，模块再用目标 ClassLoader 查类并修改方法入口。
### Q: 2：为什么经典 Xposed 必须 Root？
A:因为它要替换/部署受保护的 `app_process`、库和 bridge，改变 Zygote 启动链；普通 App 沙箱没有写系统分区、注入其他 UID 进程或控制 Zygote 的权限。现代 Magisk/Zygisk 仍以 Root 能力完成 systemless 注入。
### Q: 3：`findAndHookMethod` 最后一个参数为什么必须是 `XC_MethodHook`？
A:前面的可变参数描述目标方法的精确参数类型，最后一个对象是命中方法后的回调。框架把该回调注册到目标 `Member` 的 callback set，实际调用时统一交给 `handleHookedMethod` 分派。
### Q: 4：before/after 的执行顺序是什么？
A:before 按优先级从高到低执行；after 对已执行 before 的回调逆序执行，类似嵌套 try/finally。提前 `setResult/setThrowable` 会阻止后续 before 和原方法，但对应已进入层的 after 仍会运行。
### Q: 5：`param.args` 和 `param.setResult()` 有什么区别？
A:改 `args` 是让原方法收到新参数；在 before 调 `setResult` 会提前返回并跳过原方法，在 after 调则覆盖原结果。返回对象必须满足目标方法的类型契约，否则调用方可能崩溃。
### Q: 6：`XC_MethodHook` 与 `XC_MethodReplacement` 如何选择？
A:需要保留原逻辑、只观察或条件改写时用 `XC_MethodHook`；原实现永远不应运行时才用 `XC_MethodReplacement`。Replacement 作用过强，通常更容易破坏状态和兼容性。
### Q: 7：Xposed 在 ART 上为什么比 Dalvik 上难？
A:ART 同时有解释、JIT、AOT、quick entry 和方法内联，`ArtMethod` 私有布局还随版本变化。即使改了入口，已内联调用点也可能绕过它，所以现代框架还要做符号解析、去优化和跨版本适配。
### Q: 8：Xposed 能直接 Hook native 方法吗？
A:`findAndHookMethod` 针对 Java/ART 方法，包括声明为 native 的 Java wrapper，但不能直接按 C 符号任意 Hook native 函数体。Native 层通常另用 PLT hook（xhook/bhook）或 inline hook。
### Q: 9：Xposed 能改资源吗？
A:经典 Xposed 可以通过 `IXposedHookInitPackageResources` 和 `XResources.setReplacement` 做运行时资源替换，也能处理系统资源；但它不修改 APK 文件。新 Android/LSPosed 上资源 API 兼容度必须单独验证。
### Q: 10：为什么模块里经常找不到目标类？
A:目标类可能尚未加载、使用了错误 ClassLoader、位于 split/dynamic feature、进程不对，或已被混淆/改名。应在正确 package/process 回调中使用 `lpparam.classLoader`，必要时等待更晚生命周期。
### Q: 11：Xposed 和 AspectJ 的区别是什么？
A:AspectJ 通常在编译期/后编译期修改自己构建的 class，结果随 APK 发布；Xposed 不改目标 APK，在运行期修改进程内方法分派，可影响系统和第三方 App，但依赖 Root/注入框架且兼容性更脆弱。
### Q: 12：Riru 与 Zygisk 的关系是什么？
A:二者都提供 Zygote 注入通道。Riru 是较早的 Magisk 模块化方案，EdXposed/早期 LSPosed 使用它；Zygisk 后来由 Magisk 内建，现代 LSPosed 多经 Zygisk 在进程 specialize 前后注入。
### Q: 13：inline hook 与 PLT hook 有什么差异？
A:inline hook 改目标函数开头机器码并跳到 trampoline，能覆盖更多调用路径但架构/重定位风险高；PLT hook 改调用模块的 GOT/PLT 项，稳定性更好，却拦不到同模块直接调用、静态链接或内联代码。
### Q: 14：Hook system_server 最大的风险是什么？
A:回调异常、死锁、耗时或错误签名会影响核心系统服务，造成 SystemUI 崩溃、zygote/system_server 重启乃至启动循环。必须缩小作用域、fail-open、避免阻塞，并保留安全模式/禁用模块的恢复路径。
## 八、篇幅评估与去留建议
- **原文篇幅**：用户标注约 1.7 万字符、30 页；提取文本为 583 行、约 30 KB，文档属性显示约 2,296 字、13,088 字符、29 页。
- **内容密度评估**：**中**。
- **去留建议**：**建议保留原 PDF**。
- **理由**：原文虽然年代较早，但对 Dalvik `Method/nativeFunc`、Zygote 初始化、模块派发和资源 Hook 有连续源码图解，仍具历史原理与源码考据价值。

---

## 面试追问补充：Xposed

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：Xposed 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：Hook 时机、进程注入、稳定性与合规边界。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

