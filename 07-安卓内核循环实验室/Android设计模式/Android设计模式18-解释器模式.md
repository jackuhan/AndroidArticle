原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484055&idx=1&sn=997fde6ae797bc3a5751617b1a742a0f&chksm=c3d6b7d2f4a13ec44ca4a62d9faaf8ec5937278a4dbd8ba1f5e6071d39f15ba1fb0be196ce25

# Android设计模式18-解释器模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-04 07:00

![封面图](Android设计模式18-解释器模式_img_03.jpg)


## 生活故事引入

当你拿到一张五线谱时，上面画满了 `𝄞`、`♩`、`♪` 等各种符号。对于不懂音乐的人来说，它们只是一堆无意义的点线；但对于乐手来说，这些符号构成了一套**专属的语法规则**。

乐手在脑海中对每个音符进行“翻译”：看到高音谱号上的 `♩`（四分音符），就按规则将其解释为“以当前节奏弹奏中央 C 音阶 1 拍”。

这种“给特定的规则、文本或语法配一个专属翻译官（解释器），专门用来解析和执行这些规则”**的设计，就是**解释器模式（Interpreter Pattern）。

## 一张图秒懂模式

![](Android设计模式18-解释器模式_img_01.jpg)

| 角色 | 职责 | 古代文书类比 | Android PackageParser 类比 |
| --- | --- | --- | --- |
| **AbstractExpression（抽象表达式）** | 定义所有表达式的统一解释接口 | “翻译”这个动作的规范 | `PackageParser`    中的解析方法签名 |
| **TerminalExpression（终结符表达式）** | 最小的语法单元，不可再拆分 | 单个梵文单词 | 单个 XML 标签（如 `<activity>`） |
| **NonterminalExpression（非终结符表达式）** | 包含其他表达式的复合结构 | 梵文句子（由多个单词组成） | 整个 `<application>` 块（包含多个组件） |
| **Context（上下文）** | 存储解释过程中需要的全局信息 | 梵文词典（查词义） | `PackageParser.Package` 对象（存储解析结果） |
| **Client（客户端）** | 构建语法树，发起解释请求 | 需要翻译经书的人 | `PackageManagerService`（调用 PackageParser） |

## Android Framework 真实案例

每一个 Android 应用在打包时，根目录下都会包含一个 `AndroidManifest.xml` 清单文件。这个文件定义了一套 Android 专属的 **DSL（领域专用语言）** 语法规范：

- 根节点必须是 `<manifest>`；
- 里面包含 `<uses-permission>`、`<application>`；
- `<application>` 内部包含 `<activity>`、`<service>`、`<provider>`；
- `<activity>` 内部可嵌套 `<intent-filter>` 等。

系统服务 `PackageManagerService`(PMS) 在安装或启动 App 时，需要读取并理解这个 XML 文件中的声明。Android 通过 `**PackageParser**`（新版本演进为 `ParsingPackageUtils`）充当解释器，将 XML 中的语法标记逐一翻译为 Java 内存中的 `Package`、`Activity`、`Service` 等数据模型结构。

## Framework 源码解析

### 1. 传统源码实现方法（未引入解释器模式）

假设 Android 没有引入解释器模式，而是由 `PackageManagerService` 直接用朴素的 DOM/SAX 解析器硬编码读取 XML：

```
// 传统硬编码方式：在业务逻辑中直接嵌套巨型逻辑解析 XML
public class PackageManagerService {

    public void installPackage(File apkFile) {
        XmlPullParser parser = getXmlPullParser(apkFile);
        int type;

        // 杂乱无章的大循环与多层嵌套 if-else
        while ((type = parser.next()) != XmlPullParser.END_DOCUMENT) {
            String tagName = parser.getName();
            if ("manifest".equals(tagName)) {
                String pkgName = parser.getAttributeValue(null, "package");
                // 手动处理 packageName...
            } else if ("application".equals(tagName)) {
                // 手动循环解析 application...
                while (...) {
                    if ("activity".equals(tagName)) {
                        // 又嵌套一层循环解析 activity 及其 intent-filter...
                    }
                }
            }
        }
    }
}
```

- **痛点分析**：

- **语法规则与业务逻辑严重绞缠**：PMS 既要管 APK 的安装、卸载、权限校验，又要管 XML 语法的逐字解析，严重违背**单一职责原则（SRP）**。
- **语法扩展极其艰难**：每当 Android 系统升级并引入新的 XML 标签（例如 Android 11 引入的 `<queries>` 标签），都必须修改 PMS 的核心代码，破坏**开闭原则（OCP）**。

### 2. 设计模式源码实现（Android 框架解释器模式解耦）

Android 将 XML 语法规则的解释过程完全独立为 `PackageParser` 解释器类。系统将 XML 语法树的每个节点解构为对应的“解释方法”（相当于解释器模式中的抽象表达式/非终结符表达式）。

#### 步骤 ①：顶层入口解释器 `parsePackage`（根语法）

```
// android/content/pm/PackageParser.java (解释器主类)
public class PackageParser {

    // 解释根节点 <manifest> 语法
    public Package parsePackage(File packageFile, int flags) throws PackageParserException {
        XmlResourceParser parser = null;
        try {
            parser = getApkElementParser(packageFile);
            // 触发递归解释
            return parseBaseApk(packageFile, parser, flags);
        } finally {
            IoUtils.closeQuietly(parser);
        }
    }

    private Package parseBaseApk(File apkFile, XmlResourceParser parser, int flags) {
        // 解析 <manifest> 属性...

        // 解释子语法树
        return parseBaseApkCommon(pkg, parser, flags);
    }
}
```

#### 步骤 ②：分支节点解释器（非终结符与终结符表达式）

```
// PackageParser 内部为每一种 XML 语法元素定义了独立的解释函数

// 1. 解释 <application> 标签（非终结符，内部包含子标签）
private boolean parseBaseApplication(Package owner, Resources res, XmlResourceParser parser, ...) {
    int innerDepth = parser.getDepth();
    int type;
    while ((type = parser.next()) != XmlPullParser.END_DOCUMENT 
           && (type != XmlPullParser.END_TAG || parser.getDepth() > innerDepth)) {

        String tagName = parser.getName();

        // 分发给下一级具体的语法解释器
        if (tagName.equals("activity")) {
            Activity a = parseActivity(owner, res, parser, ...);
            owner.activities.add(a);
        } else if (tagName.equals("service")) {
            Service s = parseService(owner, res, parser, ...);
            owner.services.add(s);
        } else if (tagName.equals("provider")) {
            Provider p = parseProvider(owner, res, parser, ...);
            owner.providers.add(p);
        }
    }
    return true;
}

// 2. 解释 <activity> 标签
private Activity parseActivity(Package owner, Resources res, XmlResourceParser parser, ...) {
    Activity a = new Activity(...);
    // 解释 <activity> 自身的属性 (android:name, android:exported 等)

    // 继续向下递归解释子标签 <intent-filter>
    parseActivityTags(a, owner, res, parser, ...);
    return a;
}

// 3. 解释 <intent-filter> 标签
private boolean parseIntentFilter(Package owner, Activity a, Resources res, XmlResourceParser parser) {
    ActivityIntentInfo filter = new ActivityIntentInfo(a);
    // 解释 <action>, <category>, <data> 终止符节点并填入 filter 对象
    a.intents.add(filter);
    return true;
}
```

### 3. 客户端调用方法

在 `PackageManagerService` 中，解释 XML 清单文件的代码被简化为高层级的调用：

#### Kotlin / Java 调用代码：

```
// PackageManagerService 中的调用逻辑
val parser = PackageParser()
val apkFile = File("/data/app/example.apk")

try {
    // 1. 传入 APK 文件，触发解释器对 Manifest 语法树的解析
    val pkg: PackageParser.Package? = parser.parsePackage(apkFile, 0)

    // 2. 直接获得解释器翻译好的结构化模型对象
    val packageName = pkg?.packageName
    val activitiesList = pkg?.activities

    // 3. 执行系统注册逻辑...
} catch (e: PackageParserException) {
    // 语法解释异常处理
}
```

> `parseBaseApplication` 是在 `parseBaseApkCommon` 方法内部被调用的。具体来说，当 `parseBaseApkCommon` 循环遍历 `AndroidManifest.xml` 中 `<manifest>` 标签下的所有子标签时，如果遇到标签名恰好是 `"application"`，就会立即调用 `parseBaseApplication`。

这个例子演示了 **解释器模式（Interpreter Pattern）** 在 Android Framework 中的经典应用。Android 系统将 `AndroidManifest.xml` 视作一种特定的“领域专用语言（DSL）”，通过 `PackageParser` 将复杂的 XML 语法树递归“解释”翻译为内存中的结构化数据模型 `Package`。

**核心角色与代码映射**

- **上下文对象（Context）**：`PackageParser.parsePackage()`

- 负责打开并持有 `XmlResourceParser` 流，维护当前的解析深度与流状态，为整个语法树的解析提供运行环境。

- **非终结符表达式（Non-terminal Expression）**：`parseBaseApplication()` 与 `parseActivity()`

- 负责解释包含子标签的复合节点。例如 `<application>` 内部可以嵌套 `<activity>`、`<service>`、`<provider>`，它们不直接生成最终叶子数据，而是根据 `tagName` 进一步递归分发给下一级解释器。

- **终结符表达式（Terminal Expression）**：`parseIntentFilter()` 及属性解析（如 `android:name`）

- 位于语法树的叶子节点（如 `<action>`、`<category>`、`<data>`），不再包含更深层的嵌套，直接将节点属性“解释”为内存中的具体值并填充到 `ActivityIntentInfo` 模型中。

- **客户端（Client）**：`PackageManagerService` (PMS)

- 应用安装或系统启动时，PMS 作为高层调用方，无需关心 XML 的节点遍历与递归分支，直接调用 `parsePackage()` 即可拿到翻译好的 `Package` 结构模型。

## 调用流程图

![deepseek_mermaid_20260903_4d4db3 (1)](Android设计模式18-解释器模式_img_02.jpg)

deepseek_mermaid_20260903_4d4db3 (1)

## 为什么这样设计

1. **语法与执行解耦**：`PackageParser` 专门负责“理解与翻译 `AndroidManifest.xml` 的语法”，而 PMS 专注于“管理应用生命周期与权限分配”。
2. **极佳的易扩展性**：如果系统需要新增一种 XML 语法配置（例如新加入 `<attribution>` 或 `<queries>` 标签），只需在 `PackageParser` 中增加一个 `parseQueries()` 解释方法即可，原有解析链路与外部 PMS 业务无须改动。
3. **构建抽象语法树（AST）**：解释器将声明式的 XML 文件，转换成了内存中多级嵌套的 Java 对象树，方便后续对组件属性进行高效的随机访问与校验。

## Android 中的更多应用

- `LayoutInflater`布局填充器：`LayoutInflater` 解析 `res/layout/*.xml` 布局文件时，也是典型的解释器。它解释 `<LinearLayout>`、`<TextView>` 等标签语法，将其翻译为具体的 Java View 对象并构建 View 树。
- `Html.fromHtml()`：解释 HTML 文本标签语法（如 `<b>`, `<i>`, `<font color="...">`），并将其翻译解释为 Android 文本样式对象（如 `StyleSpan`, `ForegroundColorSpan`）。
- **DataBinding / ViewBinding**：解析布局文件中 `@={viewModel.userName}` 的表达式语法，并编译生成对应的绑定代码。
- **正则匹配 **`Pattern`** / `Matcher`：Java 标准库对正则表达式语法的解析与求值，是解释器模式最标准的实现。

## 一分钟识别该设计模式

当你阅读源码或设计架构时，满足以下 3 个特征即可判定为**解释器模式**：

1. **存在定义好的文法/语法规则**：例如 XML 标签规范、自定义公式字符串（如 `"a + b - c"`）、正则表达式等；
2. **递归解析结构**：源码中存在类似于 `parseXxx()` 递归调用的函数族，用于逐层拆解语法树的节点；
3. **节点翻译**：将文法中的符号/节点映射并转换为上下文环境中的具体对象或执行结果。

## 一句话总结

为特定的语法规则打造专属的翻译机制，将声明式的文法配置转译为可执行的对象网络——解释器模式是 DSL 与语法解析的基石。
