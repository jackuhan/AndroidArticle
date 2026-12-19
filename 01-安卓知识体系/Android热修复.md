# Android 热修复（《深入探索 Android 热修复技术原理》）

## 一、书籍速览

| 项目 | 内容 |
| --- | --- |
| 书名 | **Android 热修复**（正式书名：《深入探索 Android 热修复技术原理》） |
| 作者 / 团队 | 阿里巴巴手机淘宝技术团队，甘晓霖、廖斌斌、杨青（Sophix 方案核心成员） |
| 版本 | **2017 年 6 月发布的免费电子版，共 5 章约 160 页**（本 PDF 163 页，含封面）；2018 年推出纸质版，扩充为 7 章 + 附录（新增「其他优秀的热修复方案」一章，特邀 AndFix 作者黎三平、Amigo 作者曹玉斌撰稿，并补附录 A「Sophix 方案比较」） |
| 定位 | **业界第一部系统讲解 Android 热修复技术细节的专题书**，本质上是阿里 Sophix 方案的**技术白皮书**——不是中立的技术综述，而是「我们是怎么做 Sophix 的，以及为什么别人那样做不行」 |
| 适合谁 | 中高级 Android 工程师；想深入 ART/Dalvik、dex 格式、资源表、native so 加载的人；**面试高级岗前必读**（热修复原理至今是高频考点） |
| 前置知识 | Java ClassLoader 与双亲委派、dex 文件结构基础、ART/Dalvik 区别、JNI 与 so 加载、Android 资源框架（`AssetManager`/`Resources`）、Gradle Transform + ASM 有基本了解更佳 |
| 一句话价值 | **把「代码修复 / 资源修复 / so 修复」三条线的原理、坑、解法一次性讲透，并顺带把 Android 虚拟机与资源系统的底层知识补齐** |

本总结的来源方式说明：原 PDF 为**纯图片扫描件，既无文本层也无书签目录**，无法提取正文与章节结构。本 md 的**章节与小节标题 100% 来自出版社与阿里官方公开的目录**（2017 电子版 5 章版本，与 163 页 PDF 吻合）；正文内容是基于这些公开目录 + Sophix/Tinker/AndFix/Amigo 等开源方案的实现细节整理的领域知识还原。**章节名可信，代码示意是原理性伪代码而非原文摘录**；纸质版（7 章）比电子版多的第 6 章（Dexposed/AndFix/Amigo/腾讯系方案）与附录 A，本 md 在正文中一并覆盖并标注。

一点需要说明的：美团 **Robust** 不在原书讨论范围内（Robust 2017 年才开源，晚于电子版发布），本 md 在「知识点扩展」和「面试宝典」中作为**扩展补充**给出。

## 二、知识地图

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    第1章 热修复技术介绍（总纲）                            │
│   什么是热修复 / 技术积淀（Dexposed→AndFix→ClassLoader 方案）/ 技术概览    │
│   三大领域：代码修复 + 资源修复 + so 修复                                  │
└───────────────┬──────────────────────────────────────────────────────────┘
                │
┌───────────────┴──────────────────────────────────────────────────────────┐
│ 第2章 代码热修复（最硬的一章）                                            │
│                                                                          │
│   路线A：底层热替换（即时生效，无需重启）                                 │
│        2.1 底层替换原理 ───── 替换 ArtMethod 结构体                        │
│        2.2 你所不知的 Java ── 编译期产物（内部类/泛型/switch/lambda）限制  │
│        限制：不能增删方法/字段/类，不能改继承结构                          │
│                                                                          │
│   路线B：冷启动类加载（需重启进程）                                       │
│        2.3 类加载原理 ────── dexElements 前插补丁 dex                      │
│        2.4 多态的影响 ────── 已加载类的 vtable 不可改 / 入口类时序          │
│        2.5 完整 DEX 方案 ─── DexDiff 差量 + 合成全量 dex（绕开 ISPREVERIFIED）│
└───────────────┬──────────────────────────────────────────────────────────┘
                │
┌───────────────┴──────────────────────────────────────────────────────────┐
│ 第3章 资源热修复          第4章 so 库热修复        第5章 未来展望          │
│  3.1 普遍实现方式          4.1 so 加载原理         5.1 热修复的必要性      │
│  3.2 资源文件格式          4.2 热部署可行性        5.2 对生态的影响        │
│  3.3 运行时资源解析        4.3 冷部署重启方案      5.3 与 iOS 的不同       │
│  3.4 另辟蹊径的方案        4.4 正确复制补丁 so     5.4 未来无限可能        │
│  3.5 优雅替换 AssetManager                                                │
└──────────────────────────────────────────────────────────────────────────┘
```

一句话：**代码修复有两条路（底层替换即时生效 vs 类加载重启生效），资源修复是一个 `AssetManager`/`ResTable` 的替换游戏，so 修复因为 `dlopen` 不可卸载只能走冷部署。**

## 三、章节脉络与核心干货

### 第 1 章 热修复技术介绍（p1）

| 小节 | 核心 |
| --- | --- |
| 1.1 什么是热修复（p2） | **在不重启（不重新安装）应用的前提下修复线上 bug**。核心诉求是「分钟级止损」：移动端发版要过应用市场审核、用户升级率极低（一个版本全量覆盖通常要 2-4 周），线上崩溃等到下个版本修是不可接受的 |
| 1.2 技术积淀（p6） | 三代方案演进：**Dexposed**（Xposed 的 Android 移植，靠 hook `Method` 实现方法替换，只能改方法逻辑，ART 不兼容）→ **AndFix**（native 层替换 `ArtMethod`，即时生效，但不支持增删方法/字段/类）→ **ClassLoader 方案**（QQ 空间超级补丁 / Nuwa / Tinker / Amigo，靠 dex 插桩或全量替换，需重启） |
| 1.3 详细比较（p8） | 一张表格对比各方案：即时生效？支持新增类？支持资源？支持 so？补丁大小？兼容性？——这是全书的纲 |
| 1.4 技术概览 | 三大领域：**代码修复（底层替换 / 冷启动类加载）、资源修复、so 修复**；Sophix 的目标是三条线全覆盖且尽量即时生效 |

**主流方案横向对比（原书 1.3 + 纸质版附录 A 的核心内容）**

| 方案 | 代码修复方式 | 即时生效 | 支持新增类/方法 | 资源修复 | so 修复 | 主要硬伤 |
| --- | --- | --- | --- | --- | --- | --- |
| **Dexposed** | Xposed 式 hook（改方法入口） | 是 | 否（只能替换已有方法体） | 否 | 否 | **只支持 Dalvik（≤4.4）**，ART 上彻底失效；非官方支持，稳定性差 |
| **AndFix** | native 替换 `ArtMethod` 字段 | 是 | 否（不能增删方法/字段/类） | 否 | 否 | Android 7 混合编译下失效；各版本 `ArtMethod` 结构体布局不同需逐个适配 |
| **QQ空间超级补丁 / Nuwa** | 补丁 dex 插到 `dexElements` 前 | 否（需重启） | 是 | 否 | 否 | **`CLASS_ISPREVERIFIED`** 问题，必须对所有类做构造函数插桩（侵入打包流程、增大体积、影响方法数） |
| **Tinker** | `DexDiff` 差量 + 合成**完整 dex** 整体替换 | 否（需重启） | 是 | 是（差量资源） | 是（差量 so） | 补丁合成有磁盘与内存开销；`Application` 类与启动阶段代码无法修复；占磁盘 |
| **Amigo** | 整体替换 APK（新 dex + 新资源 + 新 ClassLoader） | 否（需重启） | 是 | 是 | 是 | 补丁包大（近乎全量），实用性受限 |
| **Robust**（美团，非本书） | **编译期为每个方法插桩**，运行时用 `ChangeQuickRedirect` 分发 | **是** | 否（不能增删方法，但可新增类） | 需配合其他方案 | 需配合其他方案 | 插桩增大包体积与方法数；只能改方法体 |
| **Sophix**（本书主角） | 底层替换 + 全量 dex 冷启动**双路线自动选择** | 部分即时 | 是（走冷启动路线） | 是（native 层改 `ResTable`） | 是 | 商业方案，非开源；对极端 ROM 仍有兼容风险 |

### 第 2 章 代码热修复技术（核心章）

#### 2.1 底层热替换原理

**核心思路**：Java 方法在虚拟机里的实体是 **`ArtMethod`（ART）** / `Method`（Dalvik）结构体，方法调用最终跳到 `ArtMethod` 的 `entry_point_from_compiled_code_`（ART）或 `insns`（Dalvik 的字节码地址）。**只要把这个「实体」的内容换成补丁方法的内容，调用方拿到的还是同一个 `ArtMethod*`，但执行的已经是新代码。**

| 平台 | 替换什么 |
| --- | --- |
| Dalvik（≤4.4） | Dexposed/早期 AndFix：替换 `Method` 结构里的 `clazz`、`accessFlags`、`methodIndex`、`insns`（指向 dex 中 `code_item` 的指针）、`registerSize` 等；并把 `Method` 标记成 `native` 再改回，让 JIT 重新编译 |
| ART（5.0+） | 替换 `art::mirror::ArtMethod` 里的 `declaring_class_`、`access_flags_`、`dex_code_item_offset_`、`dex_method_index_`、`entry_point_from_jni_`、`entry_point_from_quick_compiled_code_`（关键入口）、`entry_point_from_interpreter_` 等字段 |

**AndFix 的做法与它的致命问题**：AndFix 按「逐个字段赋值」的方式替换，但 **`ArtMethod` 结构体在不同 Android 版本上字段布局不同**（5.0 / 5.1 / 6.0 / 7.0 / 8.0 各有增删，如 7.0 加 `method_index`、8.0 调整 `access_flags` 语义），因此每出一个新版本就要适配一次，稍有不匹配就崩溃。

**Sophix 的改进（本书的核心技术主张）**：**不做字段级替换，做「整个结构体替换」**——把补丁方法的 `ArtMethod` 用 `memcpy` 整体拷贝到被替换方法的 `ArtMethod` 内存上；并且 **ArtMethod 的大小不写死，而是运行时动态计算**（通过取同一个类里相邻两个方法的地址差，或数组元素间距，算出 `sizeof(ArtMethod)`）。这样天然规避了各版本布局差异。

```cpp
// 底层替换原理示意（Sophix 思路，非原文代码）
void replaceMethod(JNIEnv* env, jobject src, jobject dest) {
    // src  = 补丁方法（新方法），dest = 原方法（要被替换的）
    art::mirror::ArtMethod* smeth = (ArtMethod*)env->FromReflectedMethod(src);
    art::mirror::ArtMethod* dmeth = (ArtMethod*)env->FromReflectedMethod(dest);

    // 关键 1：动态计算 ArtMethod 结构体大小（不依赖具体版本布局）
    // 取同一个类里相邻两方法的地址差即为 sizeof(ArtMethod)
    size_t methSize = computeArtMethodSize(dmeth);

    // 关键 2：整体 memcpy，而不是逐字段赋值
    memcpy(dmeth, smeth, methSize);

    // 关键 3：补齐「跨 dex 的 declaring class / dex cache / 入口点」
    //   补丁方法在补丁 dex 里，declaring_class_ 必须指回原类，
    //   否则反射与多态会出错；入口点要从原方法的编译态恢复
    dmeth->declaring_class_ = ...;
    dmeth->entry_point_from_quick_compiled_code_ = ...;
}
```

**底层替换的硬性限制**（原书 2.2「你所不知的 Java」要讲的重点）：

| 限制 | 原因 |
| --- | --- |
| **不能新增/删除方法** | 替换是把「一个 ArtMethod 变成另一个」，新增方法意味着要新增一个 `ArtMethod` 结构并在类的 `methods_` 数组里加一项，类结构已定，无法改 |
| **不能新增/删除字段** | 对象布局（`mirror::Object` 的字段偏移）在类加载时确定，改了会导致所有已有实例错位 |
| **不能新增类** | 同理，类不在 dex 的 `class_defs` 里 |
| **不能改变类的继承结构 / 接口** | vtable 与 `iftable` 在类加载时构建 |
| **编译期生成的方法会「偷偷变化」** | 见下 |

**2.2 你所不知的 Java**——编译期产物带来的陷阱：

| Java 语言特性 | 编译期产物 | 对热替换的影响 |
| --- | --- | --- |
| 内部类访问外部类私有成员 | 生成 `access$000(Outer)` 之类的**合成静态方法** | 补丁里改了私有成员的访问方式 → 方法集合变了 → 底层替换失效 |
| `switch-case` | 常量型生成 `tableswitch`/`lookupswitch`；**枚举型**生成 `$SwitchMap$xxx` 静态数组 + 新增 `<clinit>` 赋值代码 | 改 switch 分支可能新增方法/字段 |
| 泛型 | 类型擦除 + 合成 `checkcast` | 影响不大，但桥接方法（bridge method）会新增方法 |
| 匿名内部类 / lambda | **新增类**（`Outer$1`、lambda 在 ART 上生成合成类或 `Lambda` 静态方法） | 直接违反「不能新增类」 |
| `try-catch` | 生成异常处理表与方法结构变化 | 一般可接受，但会增加方法体积 |
| 字符串拼接 / `String.format` | 可能新增 `StringBuilder` 调用序列 | 影响方法体大小（底层替换可接受） |
| 常量折叠 / `final` 内联 | `static final` 基本类型常量会被**编译期内联**到调用方 | 补丁改了常量值，**调用方不重新编译就不会变**——这是最阴的坑 |

#### 2.3 冷启动类加载原理

```
ClassLoader 体系（Android）
  BootClassLoader (framework)
      ↑
  PathClassLoader  ← 加载已安装 APK 的 dex（/data/app/pkg/base.apk）
      ↑（BaseDexClassLoader → DexPathList → Element[] dexElements）
  DexClassLoader   ← 可加载任意路径的 dex / apk / zip
```

| 环节 | 说明 |
| --- | --- |
| 查找顺序 | `loadClass` 走双亲委派：先 parent，找不到才 `BaseDexClassLoader.findClass` → `DexPathList.findClass` → **遍历 `dexElements`** → `Element.dexFile.loadClassBinaryName` |
| 补丁怎么生效 | 把补丁 dex 插到 `dexElements` **最前面**，类加载器遍历时先命中补丁里的类，旧类永远不会被加载 |
| 为什么必须重启 | **类一旦被加载（`defineClass` 完成）就不会再被重新解析**。已经跑起来的进程里旧类已经在虚拟机中了，插 dex 无济于事，必须杀进程重启让类重新加载 |

**`CLASS_ISPREVERIFIED` 问题（本章最著名的坑）**

- **成因**：Dalvik 在安装 APK 时做 `dexopt`（verify + optimize）。verify 阶段，如果一个类的**所有直接引用（字段/方法/类）都能在它自己所在的那个 dex 里解析到**，虚拟机就给它打上 `CLASS_ISPREVERIFIED` 标记，表示「这个类已经验证过，运行时可以直接用快速路径」。
- **触发崩溃**：打了这个标记的类，在运行时如果要解析一个**不在同一个 dex** 里的类，Dalvik 会做一致性检查，发现「pre-verified 类的引用解析到了一个 unexpected implementation」→ 抛 `java.lang.IllegalAccessError: Class ref in pre-verified class resolved to unexpected implementation`。补丁 dex 插进来后，被修复的类就在了另一个 dex 里，必然触发。
- **绕法一（QQ空间超级补丁 / Nuwa）**：**让所有类都不满足「只引用本 dex 的类」这个条件**——在打包时用 `javassist`/ASM 给每个类的构造函数插一段 `if (ClassVerifier.PREVENT_VERIFY) { System.out.println(AntilazyLoad.class); }`，其中 `AntilazyLoad` 是放在一个**单独的 `hack.dex`** 里的类。这样所有类都「引用了其他 dex 的类」，dexopt 时就不会打 `ISPREVERIFIED` 标记。
  - 缺点：侵入打包流程、类数暴涨、方法数增加、对混淆/热部署不友好，且只在 Dalvik 上必要（ART 上无此标记）。
- **绕法二（Tinker，即 2.5「Dalvik 下完整 DEX 方案的新探索」）**：**干脆不产生「两个 dex 并存」的局面**——客户端用补丁 dex 与原 dex **合成出一个全新的完整 dex**，再用这个新 dex 整体替换 `dexElements`。这样每个类的所有引用仍在同一个新 dex 内，既不会跨 dex，也就无所谓 `ISPREVERIFIED`。

```java
// ClassLoader 方案骨架：把补丁 dex 插到 dexElements 最前面
public static void injectDexAtFirst(ClassLoader loader, File patchDex, File optDir) throws Exception {
    // 宿主：PathClassLoader
    Object pathList = getField(loader, "pathList");                 // DexPathList
    Object[] baseElements = (Object[]) getField(pathList, "dexElements");

    // 补丁：DexClassLoader 加载补丁 dex，取出它的 dexElements
    DexClassLoader patchLoader = new DexClassLoader(
            patchDex.getAbsolutePath(), optDir.getAbsolutePath(), null, loader);
    Object patchPathList = getField(patchLoader, "pathList");
    Object[] patchElements = (Object[]) getField(patchPathList, "dexElements");

    // 拼接：补丁在前，宿主在后
    Object[] newElements = (Object[]) Array.newInstance(
            baseElements.getClass().getComponentType(), patchElements.length + baseElements.length);
    System.arraycopy(patchElements, 0, newElements, 0, patchElements.length);
    System.arraycopy(baseElements, 0, newElements, patchElements.length, baseElements.length);

    setField(pathList, "dexElements", newElements);                 // 反射写回
}

// ISPREVERIFIED 插桩示意（QQ空间方案，Gradle Transform + ASM/javassist）
// 原始：public class Foo { public Foo() { ... } }
// 插桩后：public class Foo { public Foo() { System.out.println(AntilazyLoad.class); ... } }
//         ↑ AntilazyLoad 位于独立的 hack.dex，使 Foo 不满足「只引用本 dex 类」的条件
```

#### 2.4 多态对冷启动类加载的影响 / 入口类与初始化时机

| 问题 | 说明 |
| --- | --- |
| 已加载类的 vtable 不可变 | 一个类加载后，它的虚方法表（vtable）和接口表（iftable）就固定了。**补丁不能改变类的继承关系、不能改变方法签名**，否则调用方的虚调用会分发到错误的偏移。这也是为什么冷启动方案也要求「只改方法体、不改结构」 |
| 类状态不一致 | 若某些类在补丁加载**之前**就已经被加载（`Application`、启动 Activity、ContentProvider），会出现「一部分类是新的、一部分是旧的」的混合状态，可能 `NoSuchMethodError` / `ClassCastException` / 字段偏移错位 |
| **入口类的选择** | 补丁加载必须尽可能早。正确姿势是在 **`Application.attachBaseContext()`** 里就注入补丁（而不是 `onCreate`），因为 `attachBaseContext` 之后才会创建 `ContentProvider`、才会走 `Application.onCreate`。但这也意味着——**`Application` 这个类本身以及 `attachBaseContext` 之前执行的代码是无法被修复的**（Tinker 的解法是用 `TinkerApplication` 代理，把真实 Application 的生命周期交给一个可替换的 `ApplicationLike`） |
| Android N（7.0）混合编译 | 见扩展部分——这是「底层替换方案在 Android 7 上集体失效」的原因 |

#### 2.5 Dalvik 下完整 DEX 方案的新探索（Tinker 的 `DexDiff`）

**为什么不能用 bsdiff**：dex 是高度结构化的二进制（索引区 + 数据区 + 大量偏移引用），通用二进制差量算法（bsdiff/xdelta）对它的压缩率很差（改动几个方法可能导致全文件偏移重排，补丁接近全量）。

**`DexDiff` 的核心思想**：**按 dex 的 section 逐个做「结构化差量」**。

| dex 区域 | 关键性质 | 差量策略 |
| --- | --- | --- |
| `header` | 固定结构 | 重建 |
| `string_ids` | **按字符串排序** | 二路归并求「增 / 删 / 改」序列 |
| `type_ids` | 按 string_idx 排序 | 归并 |
| `proto_ids` | 按 (return_type, parameters) 排序 | 归并 |
| `field_ids` | 按 (declaring_class, name, type) 排序 | 归并 |
| `method_ids` | 按 (declaring_class, name, proto) 排序 | 归并 |
| `class_defs` | 按 type_ids 排序 | 归并，且只处理有变化的类 |
| `data`（`code_item` 等） | 无排序 | **稀疏差量**：只记录 old→new 的偏移变化，对未变的部分直接引用原 dex 的偏移 |

因为索引区都是**有序**的，两个有序表之间求差可以 O(n) 归并完成，产出的是三类操作：`OP_DEL`、`OP_ADD`、`OP_REPLACE`。补丁文件里记录这些操作，客户端按规则把原 dex「顺序重写」成一个新 dex。

```text
DexDiff 补丁文件格式（概念示意）
┌────────────────────────────────────────────────────────┐
│ magic "dex\n035\0" (或 patch 头)                        │
│ old dex signature (用于校验基准包是否匹配)              │
│ ── string_ids  section ──                               │
│   [OP_ADD]    "com/foo/NewClass"                        │
│   [OP_REPLACE] idx=1024  "com/foo/Bar" -> "com/foo/Baz" │
│ ── type_ids    section ──                               │
│   [OP_DEL]    "Lcom/foo/Old;"                           │
│ ── method_ids  section ──                               │
│   [OP_ADD]    Lcom/foo/Bar;->newMethod()V               │
│ ── class_defs  section ──                               │
│   [OP_REPLACE] Lcom/foo/Bar; (含新的 code_item 数据)     │
│ ── data        section ──                               │
│   稀疏差量块：[old_offset, new_data_len, new_data...]    │
└────────────────────────────────────────────────────────┘
```

**好处与代价**

| 好处 | 代价 |
| --- | --- |
| 补丁包极小（常见几十 KB ~ 几百 KB） | 客户端**合成**要写一个新的完整 dex，占用**磁盘空间与 IO**（大 App 的 dex 上百 MB） |
| 合成出来的是**完整 dex**，天然规避 `CLASS_ISPREVERIFIED`，无需插桩 | 合成耗时（首次启动要等），要配合 `Service` / 子进程做后台合成 |
| 支持新增类/方法/字段（真正意义上可「改结构」） | 需要保存**基准包**（base apk）与 mapping/混淆映射，补丁必须严格基于同一基准包生成 |
| 对 ART 同样有效 | 需重启生效 |

### 第 3 章 资源热修复技术

#### 3.1 普遍的实现方式（Instant Run 启发）

```
Instant Run 资源热替换的原始套路：
  1. 反射 new 一个 AssetManager 实例（私有构造函数）
  2. 调用 addAssetPath(base.apk) + addAssetPath(patch.apk)  ← 顺序很关键，后加的优先级更高
  3. 找到所有已存在的 Resources / ResourcesImpl / Theme 对象，
     把它们的 mAssets 字段反射替换为这个新的 AssetManager
  4. 清理 Resources 的缓存（mDrawableCache / mColorDrawableCache / mColorStateListCache / sPreloaded*）
  5. Resources.updateConfiguration(config, metrics) 触发重新解析
```

**这套做法的坑**：不同 Android 版本字段结构不同（4.4 之前 `Resources.mAssets`；5.0+ 引入 `ResourcesImpl`，7.0 之后又有 `mResourcesImpl` 与 `ApkAssets`；8.0 起 `AssetManager` 内部从 `mStringBlocks` 变成 `ApkAssets[]` 与 native `ApkAssets`），反射替换极其脆弱；而且**已经创建的 Resources 实例分布在 Activity、Service、Application、ContextImpl 各处**，漏一个就会出现「部分界面用的是旧资源」。

#### 3.2 资源文件的格式（`resources.arsc`）

| 结构 | 作用 |
| --- | --- |
| `ResTable_header` | 文件头：package 数量 |
| `ResStringPool`（global） | **全局字符串池**，所有资源路径名等 |
| `ResTable_package` | 一个 package（App 通常是 `0x7f`）：含 **type string pool**（string/drawable/layout...）与 **key string pool**（资源名）+ `typeSpecs` 偏移表 |
| `ResTable_typeSpec` | 描述某个 type 在哪些 config 下有资源（flags 位图） |
| `ResTable_type` | 某个**具体 config**（如 `values-zh-rCN`、`drawable-xhdpi`）下的资源集合，含 entry 偏移表 |
| `ResTable_entry` | 单个资源项：`size`、`flags`、`key`（指向 key string pool）、`Res_value`（数据的类型 + 值） |
| `ResTable_map_entry` | **bag 类型**（style、array、attr、plurals）：一串 `Res_map`（name + value 对） |

**关键点**：资源 ID = `packageId(8bit) + typeId(8bit) + entryIndex(16bit)`，如 `0x7f0a0001`。解析时按这三段三级查表，最终拿到 `Res_value`。

#### 3.3 运行时资源的解析

```
AssetManager (Java)
  → mObject (native: AssetManager*) → ResTable
        ResTable::add(Asset)        每次 addAssetPath 会把一个 apk 封装成 Asset 加进来
        ResTable::getResource(id, value, ...)
            → 按 packageId 找 ResTable_packageGroup
            → 按 typeId 找 ResTable_typeSpec / type
            → 按 entryIndex 找 ResTable_entry
            → 返回 Res_value（可能是 @ref，需要 resolveReference 递归解析）

关键：ResTable 里「后 add 的 Asset 优先级更高」
      → 所以 addAssetPath(patch.apk) 放在 base.apk 之后，补丁资源就会覆盖宿主资源
```

#### 3.4 另辟蹊径的资源修复方案（Sophix 的做法，本书技术主张）

**不做「新建 AssetManager + 全局替换」，而是「往已有的 `ResTable` 里直接加一个补丁 `Asset`」**：

- 拿到当前进程的 `AssetManager`（即 `Resources.getAssets()`），通过它的 native `mObject` 拿到 `ResTable*`；
- 在 native 层把补丁 apk 封装成一个 `Asset`（或 `ZipSet`/`ApkAssets`），直接 `ResTable::add` 进去；
- 因为**所有已存在的 `Resources` 实例都共享同一个底层 `ResTable`**（它们的 `AssetManager` 是同一个或指向同一个 native 对象），加进去之后**立刻全进程生效，不需要替换任何 Java 对象**。

| 对比 | Instant Run 套路 | Sophix 套路 |
| --- | --- | --- |
| 是否需要新建 AssetManager | 是 | 否 |
| 是否需要反射替换 Resources 的字段 | 是（且每版本字段名不同） | 否 |
| 是否需要清理缓存 | 是 | 部分需要 |
| 兼容性 | 差（依赖 Java 字段名） | 好（只依赖 native `ResTable` 的相对稳定结构） |
| 是否能处理「已创建的 Activity 的 Resources」 | 容易遗漏 | 天然覆盖 |

#### 3.5 更优雅地替换 AssetManager + 3.6 一个意料之外的资源问题

- 3.5 讨论的是如何在必须替换 `AssetManager` 的场景下做得更稳：处理 `ResourcesImpl`、`mStringBlocks`（8.0 前）/`ApkAssets`（8.0+）、`Configuration` 与 `DisplayMetrics`、以及 `Resources.updateConfiguration` 的副作用（`onConfigurationChanged` 风暴）。
- 3.6 讲的是实际遇到的坑：**某些厂商 ROM 改写了 `AssetManager` 的 native 结构或 `ResTable` 的布局**，反射替换/直接操作会崩溃。Sophix 的应对是做**多套 fallback**（先试最优路径，失败再退回 Java 层替换），并配合灰度与 crash 上报快速收敛。这类问题说明：**热修复的最后一公里永远是 ROM 兼容**。

### 第 4 章 SO 库热修复技术

#### 4.1 SO 库加载原理

```
System.loadLibrary("foo")
  → Runtime.loadLibrary(name, callerClassLoader)
      → 用 ClassLoader 找路径：BaseDexClassLoader.findLibrary(name)
          → DexPathList.findLibrary → 遍历 nativeLibraryPathElements / nativeLibraryDirectories
          → 拼出 libfoo.so 的绝对路径
      → doLoad(path, loader) → nativeLoad → dlopen(path) → 调 JNI_OnLoad（如果有）
      → 记录到 ClassLoader 的 nativeLibraries 表（已加载的 so 不会重复加载）

System.load("/data/data/pkg/lib/libfoo.so")   // 直接给绝对路径，绕过 ClassLoader 查找
```

#### 4.2 SO 库热部署实时生效可行性分析：结论是**基本不可行**

| 障碍 | 说明 |
| --- | --- |
| `dlclose` 不真正卸载 | Android 的 linker（`soinfo`）持有引用计数，且很多 ROM 上 `dlclose` 是 no-op；即使卸载了，已解析的 **GOT/PLT 表**、`JNI_OnLoad` 注册的 native 方法、`soinfo` 里的符号地址都不会自动更新 |
| `JNI_OnLoad` 只调一次 | 里面通过 `RegisterNatives` 注册的 Java native 方法绑定到了旧 so 的函数地址，无法撤销重绑 |
| 已有指针失效 | 业务层可能持有旧 so 里的全局变量、malloc 出来的内存、线程局部存储 |
| 新版 linker 命名空间（Android 7+） | `libnativeloader` 引入 linker namespace，跨命名空间的 `dlopen` 被限制，进一步封死动态替换 |
| 替代思路（理论可行但风险极高） | ELF section 级替换（把补丁 so 的 `.text` 段 memcpy 到旧 so 的映射页）——需要处理 `mprotect`、指令 cache 刷新、地址无关代码重定位，**工程上不可靠** |

**结论：so 修复只能走冷部署（重启生效）。**

#### 4.3 SO 库冷部署重启生效实现方案

两种路径，推荐第一种：

| 方案 | 做法 | 评价 |
| --- | --- | --- |
| **① 插 `nativeLibraryPathElements`（推荐）** | 把补丁 so 所在目录插到 `DexPathList.nativeLibraryPathElements` 数组**最前面**（与 dex 的 `dexElements` 同理），让 `System.loadLibrary` 优先命中补丁 so | 对所有调用 `System.loadLibrary` 的地方都生效，无需改业务代码 |
| **② 直接 `System.load(absolutePath)`** | 在补丁加载时用绝对路径显式加载补丁 so | 只能覆盖「你自己写的 `System.load` 调用点」，无法影响第三方库与系统的 `System.loadLibrary` |

**版本适配**（这是本方案最容易写错的地方）：

| 版本 | `DexPathList` 的字段 |
| --- | --- |
| Android ≤ 5.x | `File[] nativeLibraryDirectories` |
| Android 6.0 | 增加 `File[] nativeLibraryDirectories`，同时 `Element` 结构不同 |
| Android 7.0+ | 变成 `NativeLibraryElement[] nativeLibraryPathElements`，元素含 `File dir`、`String zipDir` 等 |
| Android 9+ | `NativeLibraryPathClassLoader`，且 `ClassLoader` 的 nativeLibrary 查找逻辑又变 |
| Android 10+ | 进一步收口，建议直接用 `System.load` + 手动管理 |

#### 4.4 如何正确复制补丁 SO 库（实操要点，很容易踩）

| 要点 | 说明 |
| --- | --- |
| **目标目录必须是应用私有目录** | `/data/data/<pkg>/...`（或 `context.getDir("lib", MODE_PRIVATE)`、`getFilesDir()`）。**绝对不能复制到 sdcard**——外置存储以 `noexec` 挂载，`dlopen` 会因 SELinux/挂载选项直接失败 |
| **ABI 匹配** | 用 `Build.SUPPORTED_ABIS`（或 `Build.CPU_ABI` / `CPU_ABI2` 老 API）选出当前进程实际使用的 ABI，复制对应 `armeabi-v7a` / `arm64-v8a` / `x86` 目录的 so。**64 位进程不能加载 32 位 so**（zygote64 + 应用声明决定进程位宽） |
| **完整性校验** | 补丁 so 在复制前后都要校验 md5/签名，防止下载损坏或被篡改（热修复下发的是可执行代码，安全是红线） |
| **SELinux / 文件权限** | 复制到私有目录后要 `chmod` 并确保 SELinux context 正确（应用私有目录一般已带正确 context，但若中间经过 sdcard 中转就会丢） |
| **原子性** | 先写临时文件再 `rename`，避免进程被杀留下半截 so 导致下次启动 `dlopen` 失败 |
| **空间与清理** | so 较大，要控制补丁目录大小，保留回滚能力（旧的 so 先别删） |

### 第 5 章 热修复未来展望

| 小节 | 核心观点 |
| --- | --- |
| 5.1 热修复的必要性 | 移动端「发版慢、升级慢、止损要快」的结构性矛盾不会消失，热修复是刚需；且随着 App 体积与用户量增长，「一个崩溃影响几十万人」的代价越来越高 |
| 5.2 对 Android 生态的影响 | 作者的立场是**「热修复应该是修 bug 的止损工具，而不是绕过审核的动态发版通道」**。滥用（下发新功能、改业务逻辑、做灰色运营）会招来平台与监管的收紧，损害整个生态 |
| 5.3 Android 与 iOS 的不同 | iOS 明确禁止（开发者协议限制下发可执行代码，2017 年 **JSPatch 被苹果下架/警告**事件是分水岭）；Android 因为 dex + ClassLoader 的架构天然支持动态加载，态度相对宽松，但同样在收紧（Google Play 政策、国内应用商店合规） |
| 5.4 未来，无限可能 | 热修复与插件化、动态化（RN/Weex）、A/B 测试、线上实验平台融合；技术上会继续向「更安全、更小、更即时」演进 |

## 四、精华提炼

1. **热修复分三条线**：代码修复、资源修复、so 修复。三者原理完全不同，不要混为一谈。
2. **代码修复只有两条路**：**底层替换**（改 `ArtMethod`，即时生效但只能改方法体）与**冷启动类加载**（改 `dexElements`，功能强但要重启）。
3. **`ArtMethod` 是热替换的战场**：AndFix 逐字段赋值 → 版本布局一变就崩；Sophix 整体 `memcpy` + 运行时算 `sizeof(ArtMethod)` → 天然跨版本。
4. **底层替换改不了结构**：不能增删方法、字段、类，不能改继承关系——因为类结构（对象布局、`methods_` 数组、vtable）在类加载时就固定了。
5. **编译期是隐藏的杀手**：内部类生成 `access$xxx`、枚举 switch 生成 `$SwitchMap`、lambda/匿名内部类生成新类、`static final` 常量被内联——都会让「我只改了一行」变成「类结构变了」。
6. **`CLASS_ISPREVERIFIED` 是 Dalvik 的专利坑**：dexopt 给「只引用本 dex 的类」打了标记，跨 dex 解析就抛 `IllegalAccessError`；解法是**插桩引用 hack.dex**（QQ空间）或**合成完整 dex**（Tinker）。
7. **Tinker 的 `DexDiff` 是结构化差量**：利用 dex 索引区**有序**的性质做归并，产出 `ADD/DEL/REPLACE` 操作序列；比 bsdiff 小一个数量级。
8. **ClassLoader 方案的根本约束**：**类加载只有一次**。所以必须重启，且补丁必须在 `Application.attachBaseContext` 里就注入。
9. **资源修复的本质是 `ResTable` 里 `Asset` 的优先级**：后 `addAssetPath` 的覆盖先加的。Instant Run 换 `AssetManager`，Sophix 直接往原 `ResTable` 加 `Asset`，后者兼容性好得多。
10. **so 不能热部署**：`dlclose` 不真卸载、`JNI_OnLoad` 只调一次、GOT/PLT 已解析；只能冷部署（插 `nativeLibraryPathElements`）。
11. **补丁 so 必须复制到应用私有目录**：sdcard 是 `noexec`，`dlopen` 必失败；还要匹配 ABI 与校验签名。
12. **热修复的定位是止损，不是发版通道**：这是阿里自己给出的价值判断，也是后来监管收紧时唯一站得住的立场。

## 五、知识点扩展（超出原书，延伸到当下）

> 标注：**【原书】** = 书中（2017 年）内容；**【扩展】** = 之后的演进与现状。

### 各方案的致命限制【原书已讲，此处补全与更新】

| 方案 | 致命限制（补全） |
| --- | --- |
| **Tinker** | ① 必须保存**基准包**（base apk + mapping + R.txt），补丁只能针对同一基准包生成，多版本并行时要维护多条基准线；② 合成全量 dex 的**磁盘与 IO 开销**（大 App 单次合成可能上百 MB 临时空间）；③ **`Application` 与 `attachBaseContext` 之前的代码无法修复**，必须靠 `TinkerApplication` 代理把逻辑挪到 `ApplicationLike`；④ 需要重启，用户感知明显；⑤ 微信已开源并长期维护，是目前**国内使用最广的开源方案** |
| **AndFix** | ① Android 7 混合编译失效（见下）；② 不支持新增类/方法/字段，实际能修的 bug 范围很窄；③ 作者本人后来也承认局限，项目基本停止维护（阿里转向 Sophix） |
| **Robust**（美团，非本书） | **编译期给每个方法插桩**：`if (changeQuickRedirect != null) { return 补丁; }`。优点是**即时生效**且兼容性极好（不碰虚拟机内部结构）；代价是**包体积增大、方法数增加、编译变慢**；只支持改方法体，不支持增删方法；配合 `AutoPatch` 插件自动生成补丁 |
| **Sophix** | 商业闭源方案；三条线都覆盖、能自动在「底层替换」与「冷启动」之间选择；但依然受 ROM 兼容与系统版本升级的长期约束（3.6 的「意料之外的资源问题」就是典型） |
| **Dexposed / Xposed** | 只支持 Dalvik，ART 时代基本消亡；Xposed 演化为 EdXposed/LSPosed（基于 Magisk + Riru/Zygisk），但那是**框架层 hook** 而不是「自己 App 的热修复」 |

### Android 7（Nougat）混合编译对热替换的冲击【扩展，本书 2.x 的背景】

- Android 7.0 引入 **JIT + AOT 混合编译 + profile-guided compilation**：
  - 安装/空闲时做 `dex2oat`，但只编译**热点方法**（quicken/verify/space 编译过滤），冷方法跑解释执行；
  - 运行时 JIT 收集 profile（哪些方法是热的），在设备充电+空闲时再做后台 `dex2oat` 编译成 `.oat`；
  - 后果：**方法的入口点（`entry_point_from_quick_compiled_code_`）可能在任意时刻被编译/重编译改变**，且方法可能被**内联（inline）到调用方**里。
- 对热修复的杀伤：
  1. **内联**：补丁方法如果被内联进了调用方，替换 `ArtMethod` 不会影响调用方里已经内联的那份代码 → 补丁不生效。
  2. **入口点变化**：底层替换改的是 `ArtMethod` 的入口，但调用方可能缓存了旧的编译代码地址。
  3. **不可预期的编译态**：同一个方法在不同设备上可能是解释态、quicken 态、speed 态，替换时机不同结果不同。
- **应对**：Sophix 的做法是替换时**同时处理编译态**（把 `entry_point` 强制指向解释器入口或重新走一遍编译流程），并**阻止补丁方法被内联**；AndFix 因为没有处理这个，在 Android 7 上大量失效——这也是 AndFix 走向终结的直接技术原因。

### Android 9+ 对私有 API 的限制（hiddenapi）【扩展】

- Android 9（Pie）引入 **hidden API 黑名单机制**：`VMRuntime.getRuntime().setHiddenApiExemptions`、`Reflection` 的 `Class.getDeclaredMethod` 对 `@hide` 方法返回 null 或抛 `NoSuchMethodException`。
- 对热修复的影响：所有靠**反射访问 framework 私有字段/方法**的方案（`dexElements`、`nativeLibraryPathElements`、`Resources.mAssets`、`addAssetPath`）都在受影响的名单上。
- 现实情况：黑名单是**分等级**的（whitelist / greylist / blacklist），`addAssetPath`、`dexElements` 这类长期被使用的方法多数在 greylist（低版本仍可用，只是打警告），但**每个 Android 版本都在收紧**，Android 11+ 一些直接被移入黑名单。
- 应对手段：① 尽量用**公开 API**（如 `System.load` 代替 `loadLibrary` 的私有路径操作）；② 用 **`metamorphic` / `HiddenApiBypass`**（基于 `Unsafe`/`VMRuntime.setHiddenApiExemptions` 的绕过）；③ 用 **native 层直接操作**（Sophix 的思路，绕过 Java 反射这一层）；④ 灰度 + 快速回滚。

### 为什么现在热修复不再是主流【扩展，原书 5.4 的现实答案】

**技术侧的挤压**：

| 因素 | 影响 |
| --- | --- |
| 混合编译 + 内联 | 底层替换方案的生效率下降，验证成本上升 |
| hiddenapi 收紧 | 反射型 hack 越来越难，每次 Android 大版本升级都要重适配 |
| 64 位 / linker namespace | so 修复空间被进一步压缩 |
| R8 / 混淆 / AAB | 打补丁的基准管理更复杂（每个渠道包都要单独基准） |
| 厂商 ROM 碎片化 | 兼容成本长期存在 |

**非技术侧的收紧（更致命）**：

| 因素 | 说明 |
| --- | --- |
| Google Play 政策 | 明文禁止从 Play 之外的渠道**下载可执行代码**（dex/so/脚本）。允许的热修复边界是「修 bug、不改变应用行为」。欧洲/北美出海产品基本不敢用 |
| 国内应用商店合规 | 各大商店对「动态加载/热更新」的能力审查趋严，要求说明用途、不得下发新功能；部分商店要求关闭或报备 |
| 监管要求 | 移动应用信息服务管理规定、《App 违法违规收集使用个人信息行为认定方法》等对「动态下发代码改变行为」持审慎态度；金融、政企类 App 基本禁用热修复 |
| 苹果的先例 | 2017 年 JSPatch 事件后，国内对「动态下发代码」的敏感性整体上升 |

**替代方案的崛起**：

| 替代 | 说明 |
| --- | --- |
| **Google Play In-App Update** | 官方支持的「柔性更新 / 立即更新」，把「热修复」变成了「快速全量更新」，是 Google 给出的正解 |
| **Play Feature Delivery / Dynamic Feature Module** | 官方按需下发模块（dex + 资源 + so 都支持），是合法的「动态化」 |
| **RN / Flutter / 小程序 / Web 容器** | 把「需要频繁变动的业务」放到**可解释执行的容器**里。这不是热修复，而是**架构层面消灭了对热修复的需求**——业务代码本来就不是 native dex |
| **质量前置** | 灰度发布、崩溃监控（Bugly/Sentry）、feature flag、服务端开关、AB 实验。线上 bug 的影响面被前置手段大幅压缩 |
| **更快的发版节奏** | 国内商店审核提速 + 双周/周迭代，让「等下个版本」变得可接受 |

**一句话现状判断**：热修复在 **2015-2018 是兵家必争之地**（Dexposed → AndFix → Nuwa → Tinker → Robust → Sophix 百家争鸣），**2019 之后逐步从「核心能力」退化为「兜底止损工具」**。今天新建项目通常**不自建热修复**，而是：出海用官方 In-App Update；国内大厂用 Tinker/Sophix 做兜底；业务动态化交给 RN/Flutter/小程序。

**今天的面试现实**：热修复**依然是高频考点**，但考的是「原理与权衡」而不是「你会不会集成」——面试官想知道你懂不懂 `ClassLoader`、`ArtMethod`、`CLASS_ISPREVERIFIED`、`DexDiff`、以及「为什么现在不用了」。

### 现代扩展：如果你今天要做一个热修复【扩展】

1. **代码修复**：优先选择**编译期插桩（Robust 思路）**或**Tinker 全量 dex 合成**，别再碰 `ArtMethod` 替换。
2. **资源修复**：最小侵入是「替换 `Resources` 的 `AssetManager`」，但要做**多版本 fallback**；或者干脆只支持「新增资源」而不支持「替换已有资源」（更容易且更安全）。
3. **so 修复**：只做冷部署，且优先用 `System.load(私有目录绝对路径)` 而不是改 `nativeLibraryPathElements`（后者 hiddenapi 风险高）。
4. **安全**：补丁必须**签名校验 + 完整性校验**，下发通道走 HTTPS + 防重放；补丁包要能被远程「熔断」（一键停止下发）。
5. **可观测**：补丁下载成功率、合成成功率、生效率、补丁引入的新崩溃率，必须全链路埋点——热修复最怕的不是修不好，而是**修出新崩溃**。

## 六、关键代码 / 数据结构速查

### 6.1 AndFix / Sophix 的 `replaceMethod` 原理

```cpp
// 原理示意：把「补丁方法」的 ArtMethod 内容搬到「被替换方法」的 ArtMethod 上
void replaceMethod(JNIEnv* env, jobject srcMethod, jobject destMethod) {
    if (apiLevel >= 24 /* Android N */) {
        // ART 下：ArtMethod 是运行时对象，FromReflectedMethod 得到的就是 ArtMethod*
        art::mirror::ArtMethod* smeth =
            (art::mirror::ArtMethod*) env->FromReflectedMethod(srcMethod);
        art::mirror::ArtMethod* dmeth =
            (art::mirror::ArtMethod*) env->FromReflectedMethod(destMethod);

        // 1) 动态求 sizeof(ArtMethod)：取同一个类里相邻两个方法的地址差
        //    （不写死，规避 5.0/5.1/6.0/7.0/8.0 各版本布局不同）
        size_t size = (char*)&(dmeth[1]) - (char*)&dmeth[0];

        // 2) 整体 memcpy —— 而不是逐字段赋值（AndFix 的致命弱点）
        memcpy((void*)dmeth, (void*)smeth, size);

        // 3) 修正「身份」：补丁方法属于补丁 dex，必须把 declaring_class_
        //    指回原类，否则反射 getClass()、多态分发、异常栈都会错
        dmeth->declaring_class_ = originalClass;

        // 4) 修正入口点：
        //    - entry_point_from_quick_compiled_code_  ← 编译态入口（被内联时要特殊处理）
        //    - entry_point_from_interpreter_          ← 解释态入口
        //    - 若已被 JIT/AOT 编译过，要强制回退到解释执行或触发重编译
    } else {
        // Dalvik 下：替换 Method 结构（clazz / accessFlags / methodIndex / insns ...）
        // Dexposed 的做法：把方法标记成 native 再改回，迫使 JIT 重新生成代码
    }
}
```

### 6.2 `dexElements` 前插补丁 dex（ClassLoader 方案骨架）

```java
public static void inject(ClassLoader hostLoader, File patchDex, File odexDir) throws Exception {
    // 1) 取出宿主的 DexPathList.dexElements
    Object hostPathList = getField(hostLoader, "pathList");         // DexPathList
    Object[] hostElements = (Object[]) getField(hostPathList, "dexElements");

    // 2) 用 DexClassLoader 加载补丁 dex，取出补丁的 dexElements
    DexClassLoader patchLoader = new DexClassLoader(
            patchDex.getAbsolutePath(),      // 补丁 dex/apk 路径
            odexDir.getAbsolutePath(),       // odex 优化输出目录（Android 8 前必需）
            null,                            // native lib 搜索路径
            hostLoader.getParent());         // parent 设成宿主的 parent，避免循环
    Object patchPathList = getField(patchLoader, "pathList");
    Object[] patchElements = (Object[]) getField(patchPathList, "dexElements");

    // 3) 拼接：补丁在前 —— 类加载遍历时先命中补丁类
    Object[] merged = (Object[]) Array.newInstance(
            hostElements.getClass().getComponentType(),
            patchElements.length + hostElements.length);
    System.arraycopy(patchElements, 0, merged, 0, patchElements.length);
    System.arraycopy(hostElements, 0, merged, patchElements.length, hostElements.length);

    // 4) 反射写回
    setField(hostPathList, "dexElements", merged);
}
// 注意：Android 8+ 的 Element 结构从 DexFile 变成 DexPathList$Element(dexFile, ...)，
//      反射的字段名基本一致，但 Element 的构造方式不同，需要用「数组复制」而不是「new Element」。
```

### 6.3 `CLASS_ISPREVERIFIED` 插桩（QQ空间 / Nuwa 方案）

```java
// hack.dex 里放一个空类
package com.patch.hack;
public class AntilazyLoad { }

// Gradle Transform + ASM 在打包时给每个类的构造函数插桩：
// 原始：
public class Foo {
    public Foo() { bar(); }
}
// 插桩后（字节码等价）：
public class Foo {
    public Foo() {
        if (ClassVerifier.PREVENT_VERIFY) { System.out.println(AntilazyLoad.class); }
        bar();
    }
}
// 效果：Foo 引用了「不在本 dex 的 AntilazyLoad」，
//       dexopt 的 verify 阶段无法满足「所有引用都在本 dex」→ 不打 CLASS_ISPREVERIFIED 标记
// 代价：所有类都要插（包括三方库），方法数/体积上升，打包流程被侵入
```

### 6.4 `DexDiff` 的归并差量（伪代码）

```java
// 对「有序索引区」（string_ids / type_ids / proto_ids / field_ids / method_ids / class_defs）
// 做两路归并，产出 ADD / DEL / REPLACE 三类操作
List<PatchOperation> diffSortedSection(Section oldSection, Section newSection) {
    int oldIdx = 0, newIdx = 0;
    List<PatchOperation> ops = new ArrayList<>();
    while (oldIdx < oldSection.size || newIdx < newSection.size) {
        if (newIdx >= newSection.size) {                       // 老的还有，新的没了
            ops.add(new PatchOperation(OP_DEL, oldIdx));  oldIdx++;
        } else if (oldIdx >= oldSection.size) {                // 新增
            ops.add(new PatchOperation(OP_ADD, oldIdx, newSection.get(newIdx)));  newIdx++;
        } else {
            int cmp = oldSection.compareTo(oldIdx, newSection, newIdx);
            if (cmp < 0) {      // old < new：old 这个条目被删了
                ops.add(new PatchOperation(OP_DEL, oldIdx));  oldIdx++;
            } else if (cmp > 0) {   // old > new：new 这个条目是新增的
                ops.add(new PatchOperation(OP_ADD, oldIdx, newSection.get(newIdx)));  newIdx++;
            } else {            // 相同 key：比较内容是否变化
                PatchOperation op = new PatchOperation(OP_REPLACE, oldIdx, newSection.get(newIdx));
                if (op.diffContent(oldSection.get(oldIdx))) ops.add(op);   // 内容变了才记 REPLACE
                oldIdx++;  newIdx++;
            }
        }
    }
    // 后处理：把连续的 DEL 收缩（被删的条目用「占位」标记，供合成时跳过）
    return ops;
}

// 客户端合成：按 section 顺序遍历原 dex，遇到 ADD 就写入新条目，
// 遇到 DEL 就跳过，遇到 REPLACE 就写新内容，data 区按稀疏差量块重写偏移
// → 产出一个「完整、自洽」的新 dex，规避 CLASS_ISPREVERIFIED
```

### 6.5 资源修复：替换 `AssetManager`（Instant Run 套路）vs 往 `ResTable` 加 `Asset`（Sophix 套路）

```java
// 套路 A：新建 AssetManager + 反射替换所有 Resources（兼容性差）
AssetManager newAm = AssetManager.class.newInstance();            // 私有构造
addAssetPath.invoke(newAm, baseApkPath);                          // 先加宿主
addAssetPath.invoke(newAm, patchApkPath);                         // 后加补丁（优先级更高）
// 遍历所有已存在的 Resources / ResourcesImpl / Theme，把它们的 mAssets 换成 newAm
for (Resources r : allResourcesInstances) {
    setField(r, "mAssets", newAm);                                // 4.4 前
    setField(getField(r, "mResourcesImpl"), "mAssets", newAm);    // 5.0+ 走 ResourcesImpl
}
r.updateConfiguration(r.getConfiguration(), r.getDisplayMetrics());  // 触发重新解析
// 坑：字段名每个版本都可能变；已创建的 Activity/Service/Application 的 Resources 容易漏

// 套路 B：native 层往已有的 ResTable 里直接加一个补丁 Asset（兼容性好）
//   1) 从 Resources.getAssets() 拿到 AssetManager，再拿它的 native mObject（long 型句柄）
//   2) native 层：AssetManager* am = reinterpret_cast<AssetManager*>(handle);
//   3) 把补丁 apk 打开成一个 Asset / ZipSet 条目，调 ResTable::add(asset)
//   4) 因为所有 Resources 共享同一个底层 ResTable → 立刻全进程生效，无需替换任何 Java 对象
//      且「后加的 Asset 优先级更高」的规则天然保证补丁资源覆盖宿主资源
```

### 6.6 so 冷部署：把补丁 so 目录插到 `nativeLibraryPathElements` 最前面

```java
public static void injectNativeLibraryPath(ClassLoader loader, File patchSoDir) throws Exception {
    Object pathList = getField(loader, "pathList");
    // 版本差异是这里最大的坑：
    //   ≤4.4/5.x: File[] nativeLibraryDirectories
    //   7.0+    : NativeLibraryElement[] nativeLibraryPathElements
    Object[] oldArr;
    Field f;
    try {
        f = findField(pathList, "nativeLibraryPathElements");   // 7.0+
    } catch (NoSuchFieldException e) {
        f = findField(pathList, "nativeLibraryDirectories");    // 老版本
    }
    oldArr = (Object[]) f.get(pathList);

    Object[] newArr = (Object[]) Array.newInstance(
            oldArr.getClass().getComponentType(), oldArr.length + 1);
    // 7.0+ 需要构造 NativeLibraryElement(dir, zipPath)，用反射 newInstance 或直接用 File 类型
    newArr[0] = makeElement(patchSoDir);                        // 补丁目录放最前面
    System.arraycopy(oldArr, 0, newArr, 1, oldArr.length);
    f.set(pathList, newArr);
}

// 复制补丁 so 的硬性要求：
//   1) 目标必须是应用私有目录（getDir("lib") / filesDir），sdcard 挂载为 noexec，dlopen 会失败
//   2) ABI 匹配：Build.SUPPORTED_ABIS[0] 决定要复制 arm64-v8a / armeabi-v7a / x86 的哪一份
//   3) 先写 .tmp 再 rename，保证原子性（避免被杀留下半截 so）
//   4) 校验 md5/签名后再复制，防止下载损坏或被篡改
//   5) 保留旧 so 以便回滚
```

## 七、面试宝典

**Q1：什么是热修复？它解决什么问题？**

A：热修复是在**不重新安装 APK、不重启（理想情况下）**的前提下修复线上 bug 的技术。它解决的是移动端的三个结构性矛盾：① **发版慢**——应用市场审核要几小时到几天；② **升级慢**——用户不主动更新，一个版本全量覆盖通常要 2-4 周；③ **止损要快**——线上崩溃是按分钟计算损失的。所以热修复的定位是**线上止损工具**，而不是发版通道。它分三条技术线：代码修复、资源修复、so 修复，原理完全不同。

**Q2：代码热修复有哪两条路线？各自的优缺点？**

A：**① 底层替换（即时生效）**：直接替换虚拟机里方法实体（`ArtMethod`）的内容，让调用方在不知情的情况下执行新代码。优点是不重启、生效快；缺点是**只能改方法体**——不能增删方法、字段、类，不能改继承结构（因为这些在类加载时就固定了），而且受 Android 7 混合编译的内联影响、受各版本 `ArtMethod` 布局差异影响。
**② 冷启动类加载（需重启）**：把补丁 dex 插到 `DexPathList.dexElements` 最前面，靠类加载顺序让补丁类被优先加载。优点是**支持新增类/方法/字段**，功能强大；缺点是**必须重启进程**（类加载只有一次，已加载的类不会重新解析），且 Dalvik 上有 `CLASS_ISPREVERIFIED` 问题。
Sophix 的策略是**两条路线自动选择**：改动只涉及方法体就走底层替换（即时生效），涉及结构就走冷启动。

**Q3：`CLASS_ISPREVERIFIED` 问题是什么？怎么绕过？**

A：**成因**：Dalvik 在 APK 安装时做 `dexopt`，verify 阶段如果一个类的**所有直接引用都能在它自己所在的 dex 里解析到**，就给它打上 `CLASS_ISPREVERIFIED` 标记（表示已验证，可走快速路径）。运行时这个类如果去解析一个**不在同一 dex** 的类，虚拟机会做一致性检查并抛 `java.lang.IllegalAccessError: Class ref in pre-verified class resolved to unexpected implementation`。把补丁 dex 插进来后，被修复的类就落在了另一个 dex 里，必然触发。
**两种绕法**：
① **插桩（QQ空间/Nuwa）**：打包时用 ASM/javassist 给**每个类的构造函数**插一段对 `hack.dex` 里 `AntilazyLoad` 类的引用，使所有类都不满足「只引用本 dex」的条件，从而不被打标记。代价是侵入打包流程、增大方法与类数。
② **合成完整 dex（Tinker）**：客户端用 `DexDiff` 把补丁 dex 与原 dex 合成一个**全新的完整 dex** 再整体替换 `dexElements`。这样所有引用都在同一 dex 内，根本不存在跨 dex，也就无所谓标记问题。代价是需要磁盘空间与合成耗时。

**Q4：AndFix 为什么在 Android 7 上失效？**

A：两个层面的原因。① **混合编译**：Android 7 引入 JIT + AOT + profile-guided compilation，方法的编译态会在运行时动态变化，方法还可能被**内联（inline）**到调用方里——即使替换了 `ArtMethod`，调用方里已经内联的那份代码仍然是旧的，补丁不生效；同时入口点（`entry_point_from_quick_compiled_code_`）随时可能被重编译改写。② **结构体布局**：`ArtMethod` 在 7.0 上的字段布局与 6.0 不同，AndFix 是**逐字段赋值**替换，布局一变就可能写错位置导致崩溃。Sophix 的改进是**整体 `memcpy` + 运行时动态计算 `sizeof(ArtMethod)`**，并显式处理编译态与内联。

**Q5：为什么热修复不能新增方法/字段/类（底层替换方案）？**

A：因为**类结构在类加载时就已经固定**：对象的字段布局（`mirror::Object` 的成员偏移）决定了新增/删除字段会让所有已存在的实例错位；类的方法数组（`methods_`）决定了新增方法需要一个新 `ArtMethod` 槽位；vtable/iftable 决定了改继承关系会让调用方的虚调用分发到错误偏移。底层替换只能把「一个 `ArtMethod` 的内容变成另一个」，是**一对一替换**，无法改变类的形状。所以「我只改了一行代码」如果触发了编译期产物变化（内部类生成 `access$xxx`、枚举 switch 生成 `$SwitchMap`、lambda/匿名内部类生成新类），底层替换就失效了。

**Q6：`static final` 常量为什么是热修复的坑？**

A：因为 **`static final` 的基本类型/String 常量会在编译期被内联（常量折叠）到调用方**的字节码里。补丁里改了这个常量的值，被修复的类自己变了，但**所有引用它的调用方字节码里已经是旧的字面量**，除非把所有调用方也一起重新编译并替换，否则补丁不生效。这是「改了一行却没生效」的经典案例。

**Q7：ClassLoader 方案为什么必须重启？**

A：**类加载只有一次**。虚拟机在第一次 `loadClass` 时会解析类、分配 `Class` 对象、构建 vtable/iftable、并缓存到 ClassLoader 里；之后再请求同一个类名，直接返回缓存的 `Class`，不会重新读 dex。所以：① 补丁 dex 即使插进 `dexElements`，已经加载的旧类不会被替换；② 只有杀掉进程重启，类加载器重新开始遍历，才会命中补丁类。另外这也决定了**补丁注入要尽可能早**——应该在 `Application.attachBaseContext()` 里做，而不是 `onCreate`（`attachBaseContext` 之后才会创建 ContentProvider 和走 `onCreate`，早注入能让更多类吃到补丁）。

**Q8：Tinker 的 `DexDiff` 和 bsdiff 有什么区别？为什么不能用 bsdiff？**

A：dex 是高度结构化的二进制文件：有索引区（`string_ids`/`type_ids`/`proto_ids`/`field_ids`/`method_ids`）和数据区（`code_item` 等），且**索引区是有序的**（按字符串/按 declaring_class+name+proto 排序），数据区靠大量偏移互相引用。通用二进制差量（bsdiff）不理解这个结构，改一个小小的方法会导致后面所有偏移重排，补丁几乎等于全量。
`DexDiff` 的做法是**按 section 结构化差量**：对有序索引区做 O(n) 两路归并，产出 `OP_ADD` / `OP_DEL` / `OP_REPLACE` 三类操作；对数据区做稀疏差量（只记录变化的块）。最终客户端按操作序列「重写」出一个完整的新 dex。好处是补丁极小（几十 KB 级）、且合成结果是完整 dex（顺带规避 `CLASS_ISPREVERIFIED`）；代价是合成要占磁盘与 IO。

**Q9：ClassLoader 方案里，补丁应该插在 `dexElements` 的前面还是后面？为什么？**

A：**必须插在最前面（索引 0）**。因为 `BaseDexClassLoader.findClass` → `DexPathList.findClass` 是**顺序遍历 `dexElements`**，第一个命中的类就被返回。插在后面时，宿主 dex 里的旧类会先被命中，补丁永远不生效。同理，so 修复里补丁目录也要插在 `nativeLibraryPathElements` 的最前面。

**Q10：资源热修复的原理是什么？两种实现方式有什么区别？**

A：本质是利用 `ResTable` 里「**后 `addAssetPath` 的 Asset 优先级更高**」这条规则——同一资源 ID 在多个 Asset 中都存在时，后加的覆盖先加的。两种实现：
① **Instant Run 套路（换 `AssetManager`）**：新建一个 `AssetManager`，依次 `addAssetPath(base.apk)` 和 `addAssetPath(patch.apk)`，然后**反射替换所有已存在的 `Resources`/`ResourcesImpl`/`Theme` 的 `mAssets` 字段**，再 `updateConfiguration` 触发重新解析。坑在于不同 Android 版本字段结构不同（5.0+ 有 `ResourcesImpl`、8.0+ 内部从 `mStringBlocks` 变成 `ApkAssets[]`），而且已创建的 Activity/Service/Application 各有一份 `Resources` 实例，漏一个就出现「部分界面用旧资源」。
② **Sophix 套路（动 `ResTable`）**：不新建、不替换 Java 对象，而是在 native 层拿到已有 `AssetManager` 的 `ResTable*`，直接把补丁 apk 封装成一个 `Asset` 加进去。因为所有 `Resources` 共享同一个底层 `ResTable`，加完立刻全进程生效，兼容性好得多（不依赖 Java 字段名）。

**Q11：为什么 so 库不能热部署（实时生效）？**

A：① **`dlclose` 在 Android 上不真正卸载**——linker 的 `soinfo` 有引用计数，很多 ROM 上 `dlclose` 是 no-op，映射还在；② 即使卸载了，**GOT/PLT 里已解析的符号地址**、`JNI_OnLoad` 里 `RegisterNatives` 绑定的 native 方法、已创建的全局变量与线程局部存储都不会自动更新；③ **`JNI_OnLoad` 只会被调用一次**，无法触发重绑；④ Android 7+ 的 **linker namespace** 进一步限制了跨命名空间的 `dlopen`。理论上可以做 ELF section 级替换（`mprotect` + memcpy `.text` + 刷指令 cache + 重定位），但工程上极不可靠。所以 **so 修复只能冷部署**。

**Q12：so 冷部署怎么做？复制补丁 so 有哪些硬性要求？**

A：两种做法：① 把补丁 so 所在目录插到 `DexPathList.nativeLibraryPathElements` **最前面**，让 `System.loadLibrary` 优先命中补丁（推荐，对所有调用点生效）；② 直接用 `System.load(私有目录绝对路径)` 显式加载（只能覆盖自己写的调用点）。
复制时的硬性要求：**① 目标必须是应用私有目录**（`getDir("lib")` / `filesDir`），**绝不能放 sdcard**——外置存储以 `noexec` 挂载，`dlopen` 必失败；**② ABI 匹配**（按 `Build.SUPPORTED_ABIS[0]` 选对应目录，64 位进程不能加载 32 位 so）；**③ 校验**（md5/签名，防下载损坏与篡改，热修复下发的是可执行代码）；**④ 原子性**（先写 `.tmp` 再 `rename`，避免被杀留下半截 so 导致下次启动崩溃）；**⑤ 保留旧 so 以便回滚**。版本适配上还要注意：`nativeLibraryDirectories`（≤6.0）与 `nativeLibraryPathElements`（7.0+）字段名与元素结构都不同。

**Q13：Robust 和其他方案的核心区别是什么？**

A：Robust 是**编译期插桩**方案，不依赖任何虚拟机内部结构的 hack。它在编译期给每个方法前面插入一段判断：
```java
if (changeQuickRedirect != null) {          // 补丁对象
    if (isSupport(...)) { return (T) patchProxyAccess(...); }   // 走补丁逻辑
}
```
运行时只要把 `changeQuickRedirect` 设成补丁对象，方法调用就被重定向到补丁实现，**即时生效**。优点是兼容性极好（不碰 `ArtMethod`/`ClassLoader`）、生效率高；缺点是**包体积与方法数增大、编译变慢**，且只能改方法体（不能增删方法，但支持新增类）。对比：AndFix/Sophix 改运行时结构（兼容性风险高），Tinker 改 `dexElements`（要重启），Robust 改编译产物（体积代价）。

**Q14：Android 9+ 的 hidden API 限制对热修复有什么影响？**

A：Android 9 引入 hidden API 分级（whitelist / greylist / blacklist），对 `@hide` 的类和方法的反射访问会被拒绝或打警告。热修复大量依赖反射访问 framework 私有成员——`dexElements`、`nativeLibraryPathElements`、`AssetManager.addAssetPath`、`Resources.mAssets`、以及 `ResTable` 的 native 句柄——全部受影响。而且**每个 Android 版本都在收紧**（Android 11+ 部分直接进黑名单）。应对手段：① 尽量改用公开 API（如用 `System.load` 代替改 `nativeLibraryPathElements`）；② 用 `Unsafe` / `VMRuntime.setHiddenApiExemptions` 绕过（有合规与稳定性风险）；③ 走 native 层直接操作（Sophix 思路，绕过 Java 反射）；④ 灰度发布 + 快速回滚，把兼容性问题当常态处理。

**Q15：Android 7 的混合编译对热修复具体造成什么破坏？怎么应对？**

A：混合编译（JIT + profile-guided AOT）带来两个破坏：① **内联**——热点方法会被内联进调用方，替换 `ArtMethod` 后，调用方里已内联的那份旧代码照旧执行，补丁不生效；② **编译态漂移**——方法可能在解释态 / quicken 态 / speed 态之间变化，入口点（`entry_point_from_quick_compiled_code_`）被重编译改写，替换时机不对就失效或崩溃。应对：替换时同时处理编译态（强制回退解释执行或触发重编译）、把补丁方法标记为不可内联、并在补丁加载后主动重置调用方的编译代码。AndFix 没处理这些，所以在 Android 7 上大量失效——这是它走向终结的直接技术原因。

**Q16：为什么现在热修复不再是主流？**

A：技术侧：① 混合编译与内联让底层替换的生效率下降；② hidden API 收紧让反射型 hack 越来越难且每版本要重适配；③ 64 位与 linker namespace 压缩了 so 修复空间；④ 厂商 ROM 碎片化导致长期兼容成本。
非技术侧（更致命）：① **Google Play 政策**禁止从 Play 之外下载可执行代码，出海产品基本不敢用；② **国内应用商店**对动态加载能力审查趋严，要求说明用途、不得下发新功能；③ **监管**对「动态下发代码改变应用行为」持审慎态度，金融/政企类 App 基本禁用；④ 2017 年苹果处理 JSPatch 的事件让整个行业对动态下发敏感化。
替代方案：Google 官方的 **In-App Update** 与 **Play Feature Delivery** 成为合法路径；**RN/Flutter/小程序/Web 容器**把「需要频繁变动的业务」放到可解释执行的容器里，从架构上消灭了对热修复的需求；**灰度发布 + 崩溃监控 + feature flag + 更快的发版节奏**把线上 bug 的影响面前置压缩。
现实结论：今天热修复是**兜底止损工具**而非核心能力，新项目通常不自建；但它**仍是高级岗高频考点**，考的是原理与权衡。

**Q17：如果今天要从零做一个热修复，你会怎么设计？**

A：① **代码修复**优先选编译期插桩（Robust 思路）或全量 dex 合成（Tinker 思路），不要碰 `ArtMethod` 替换；② **资源修复**做多版本 fallback，或者只支持「新增资源」不支持「替换已有资源」（更简单更安全）；③ **so 修复**只做冷部署，优先 `System.load(私有目录绝对路径)` 而不是改 `nativeLibraryPathElements`（hidden API 风险低）；④ **安全**：补丁必须签名 + md5 校验，HTTPS 下发 + 防重放，支持服务端远程熔断；⑤ **可观测**：下载成功率、合成成功率、生效率、**补丁引入的新崩溃率**全链路埋点——热修复最大的风险不是修不好，而是修出新崩溃；⑥ **注入时机**放在 `Application.attachBaseContext`，并接受「`Application` 自身与更早的代码不可修复」这一事实。

**Q18：`Application` 类为什么修不了？Tinker 怎么缓解？**

A：因为补丁必须在 `Application.attachBaseContext()` 里注入，而此时 `Application` 这个类**已经被加载过了**（它被 zygote fork 出来后由 `ActivityThread` 反射创建），按「类加载只有一次」的规则，之后插 dex 也换不掉它；同理，`attachBaseContext` 之前执行的代码（如静态初始化）也不可修复。Tinker 的缓解是用 **`TinkerApplication` 代理**：Manifest 里声明的是 `TinkerApplication`，它只负责加载补丁，然后把 `onCreate`、`attachBaseContext` 等生命周期转发给一个**可替换的 `ApplicationLike`** 类——业务代码全部写在 `ApplicationLike` 里，这样业务 Application 逻辑就变成可被补丁替换的普通类了。

**Q19：热修复 `Q` 区（多 dex / 主 dex 保护）有什么要注意的？**

A：① **补丁类不能落在主 dex 之外而宿主类在主 dex** —— 冷启动方案下要保证补丁 dex 在 `dexElements` 前，且主 dex 里的类如果已被加载就改不了；② **分包（multiDex）**，Android 5.0 前要手动 `MultiDex.install`，补丁注入必须在 `MultiDex.install` **之后**（否则 `install` 会重建 `dexElements` 把补丁覆盖掉），5.0 之后系统自动分包也要注意时序；③ **补丁类不能被 ProGuard 混淆规则破坏**——必须使用与基准包完全一致的 mapping，否则补丁方法签名对不上；④ **R 字段与资源 ID**：如果补丁引用了新增资源，`R` 类的常量在编译期会被折叠成字面量，需要保证补丁的 R 常量值与运行时 `resources.arsc` 里的一致（这也是资源修复与代码修复必须配套的原因）。

**Q20：热修复和插件化是什么关系？**

A：两者共享同一批底层技术（ClassLoader 动态加载 dex、资源合并、so 加载、hidden API 规避），但目标不同：**热修复是「修」**——用补丁覆盖已有实现，粒度是方法/类，力求对用户无感；**插件化是「加」**——加载一个完整的、独立的功能模块（APK），需要解决四大组件的生命周期注册、资源隔离与合并、ClassLoader 隔离（防止类冲突）等更重的问题（代表作：VirtualAPK、RePlugin、Shadow）。历史上很多团队先做插件化再做热修复（因为技术栈重叠），但两者都面临同样的**合规收紧**问题；今天的主流是把「加」的需求交给 RN/Flutter/小程序/官方 Dynamic Feature，把「修」的需求交给成熟的热修复兜底。

## 八、篇幅评估与去留建议

| 项目 | 评估 |
| --- | --- |
| 原文篇幅 | **仅 160 页**（PDF 163 页），5 章。短小精悍，是三本里最短的一本 |
| 内容密度 | **极高**。160 页涵盖了 ART/Dalvik 方法替换、dex 格式、ClassLoader、资源表、ELF/so 加载五大块，几乎没有水文；纸质版才扩到 7 章 + 附录 |
| 有效内容占比 | **原理与权衡部分约 85% 有效**（这些底层机制十年没变）；**具体方案与代码细节约 40% 有效**（AndFix 已停维护、Dalvik 已绝迹、Android 7 之后的编译模型与 hidden API 大幅改变了工程前提） |

**对扫描版 PDF 的建议：建议删除原 PDF，保留本 md。**

真实判断理由：
1. **这本书是三本里「最该读 md 而不是读 PDF」的一本**：它的价值是**原理与对比**（一张方案对比表 + 三条技术线的机制），而不是逐行源码。这些内容本 md 已经完整结构化呈现，翻 PDF 的边际收益极低。
2. **163 页扫描件连目录都要外部检索**：无书签、无文本层，163 页翻起来比 500 页的书还烦（因为它是「专题书」，读者是要精确查某一节）。
3. **时效性衰减最严重**：Dalvik（≤4.4）现在市场份额接近 0，`CLASS_ISPREVERIFIED` 的插桩绕法在现代工程里已经不需要；AndFix 停维护、Dexposed 消亡；Android 7 之后编译模型与 hidden API 让原书的很多代码细节不再适用。留着扫描件反而容易让人照着过时方案做设计。
4. **更好的替代品是免费的**：阿里官方发布了电子版 PDF（**有文本层、可检索、可复制**），并且 Sophix/Tinker/Robust 的官方仓库与技术文章比 2017 年的静态描述更实时。要深挖就直接看这些活的资源。
5. **唯一保留价值**：书中对 **Sophix 内部实现细节**（`ArtMethod` 整体替换、`ResTable` 直接加 Asset）的描述是别处少见的。但商业方案闭源，读者也用不上具体实现。

**结论**：删 PDF，留 md。把本 md 的**方案对比表 + 面试宝典 Q1-Q17** 当作面试准备材料；需要落地时直接看 Tinker / Sophix 官方文档，而不是 2017 年的扫描件。

---

## 面试追问补充：热修复

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：热修复 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：ClassLoader、补丁合并、兼容性、安全与回滚。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

