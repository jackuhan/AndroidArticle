# Claude Code重塑Android开发：从环境搭建到全流程自动化实战指南

> 原文链接：https://mp.weixin.qq.com/s/VZQwQbq7O8d7OLCEZSx2Fw
> 公众号：图解Android开发
> 发布时间：2026-05-03

---

在大模型技术飞速迭代的今天，AI辅助开发已经从"锦上添花"的工具变成了"不可或缺"的生产力引擎，Claude Code作为Anthropic推出的新一代AI开发助手，凭借其强大的上下文理解能力、原生的多Agent协作架构以及革命性的MCP（模型上下文协议），正在重新定义软件开发的范式，对于复杂度极高的Android开发领域而言，开发者长期面临着多模块项目管理繁琐、NDK/C++开发门槛高、性能调优耗时费力、测试覆盖率难以提升等痛点，传统的代码补全工具只能解决局部问题，而Claude Code能够深入Android开发的全生命周期，从环境初始化、代码生成、构建调试到版本发布、性能优化和团队协作，提供端到端的智能辅助。

本文基于Android开发的实际工作流，系统性地梳理了Claude Code在Android项目中落地的多个核心问题，覆盖基础配置、核心概念落地、Hooks与MCP集成、开发工作流、调试测试、性能优化以及进阶应用七大维度，无论你是正在探索AI辅助开发的个人开发者，还是希望提升团队工程效率的技术负责人，都能在本文中找到可直接落地的解决方案和最佳实践，我们将一起探索如何利用Claude Code的强大能力，将Android开发者从重复繁琐的工作中解放出来，专注于更具创造性的架构设计和产品体验优化。

## 知识点汇总：

![图片](assets/47-claude-code-zhongsu-android-kaifa-conghuanjing/01-100002250.png)

## 一、基础配置与环境搭建

### 1.1、如何在Android项目根目录初始化Claude Code配置（.claude 目录结构）？

基于shanraisshan/claude-code-best-practice项目的最佳实践，初始化步骤如下。

步骤一：安装Claude Code

确保已安装Claude Code CLI（参考项目tutorial/day0指南），可通过以下命令验证：

```css
claude --version
```

步骤二：初始化配置目录

在Android项目根目录运行：

```cs
claude init
```

这将自动生成基础.claude目录结构，若需手动创建，参考以下结构（结合项目最佳实践）：

```bash
your-android-project/
├── .claude/
│   ├── agents/          # Subagent配置（如UI测试、性能调优代理）
│   ├── commands/        # Slash Commands（如/build-debug、/install-apk）
│   ├── skills/          # 可复用技能（如Compose组件生成、权限请求模板）
│   ├── hooks/           # 事件钩子（如构建前Lint检查、构建后APK安装）
│   ├── rules/           # 项目特定规则（代码规范、Git提交规则）
│   └── settings.json    # 全局配置（权限、模型、MCP服务器等）
├── CLAUDE.md            # 项目核心指令（构建、测试、规范）
└── ...（其他Android项目文件）
```

步骤三：验证配置

启动Claude Code会话验证配置：claude，若成功识别项目结构，说明初始化完成。

### 1.2、Android项目的CLAUDE.md应包含哪些核心指令（构建命令、测试命令、代码规范）？

CLAUDE.md是Claude理解项目的“记忆核心”，需控制在200行以内，并使用<important if="...">标签限定作用域，以下是Android项目的核心内容，核心结构示例如下。

```bash
# Android项目核心指令
<important if="building or testing">
## 1. 项目概览
- 技术栈：Kotlin + Jetpack Compose + Retrofit + Room
- 模块结构：
  - app/：主应用模块（UI、用户交互）
  - lib-network/：网络层封装
  - lib-utils/：工具类库
## 2. 构建命令
- Debug 构建：./gradlew assembleDebug
- Release 构建：./gradlew assembleRelease
- 清理构建：./gradlew clean
- 安装 APK：./gradlew installDebug 或 adb install -r app/build/outputs/apk/debug/app-debug.apk
## 3. 测试命令
- 单元测试：./gradlew testDebugUnitTest
- Instrumented 测试：./gradlew connectedDebugAndroidTest
- 代码覆盖率：./gradlew jacocoTestReport
## 4. 代码规范
- 格式化：./gradlew ktlintFormat（Kotlin）
- 静态检查：./gradlew detekt 或 ./gradlew lintDebug
- 命名规则：
  - ViewModel 以 ViewModel 结尾（如 MainViewModel）
  - 布局文件用 snake_case（如 activity_main.xml）
## 5. Git 规则
- 每个文件一个提交（便于回滚）
- 提交信息格式：<type>: <subject>（type：feat、fix、docs、style、refactor、test、chore）
</important>
```

### 1.3、如何为Android项目配置settings.json以适配Gradle构建、ADB命令等场景？

settings.json是Claude Code的全局配置文件，需**配置权限、模型、MCP服务器**等，以下是Android项目的适配方案。

一、核心配置示例

```json
{
  // 1. 权限配置：允许执行 Gradle、ADB、Git 命令
  "permissions": {
    "bash": [
      "./gradlew *",
      "adb *",
      "git *"
    ],
    "edit": [
      "**/*.kt",
      "**/*.xml",
      "**/*.gradle",
      "**/*.md"
    ],
    "read": [
      "**/*"
    ]
  },
  // 2. 模型配置：Plan 用 Opus，代码用 Sonnet（参考项目建议）
  "model": {
    "plan": "claude-3-opus",
    "code": "claude-3-sonnet"
  },
  // 3. 输出样式：开启详细输出和思考模式
  "output": {
    "style": "explanatory",
    "showThinking": true
  },
  // 4. MCP 服务器配置：连接 ADB 等工具（需先安装对应 MCP 服务器）
  "mcpServers": {
    "adb": {
      "command": "mcp-adb",
      "args": []
    }
  },
  // 5. 状态行：显示上下文使用情况、模型、成本
  "statusLine": {
    "enabled": true,
    "showContextUsage": true,
    "showModel": true,
    "showCost": true
  }
}
```

二、关键说明

权限配置：通过bash数组允许执行Gradle、ADB命令，避免频繁权限提示（参考项目“避免babysit”提示）。

MCP服务器：若需集成ADB截图、Logcat抓取等功能，需先安装mcp-adb等MCP服务器（参考项目mcpServers配置）。

### 1.4、Android多模块项目中，如何设计分层的CLAUDE.md和.claude/rules/配置？

多模块项目需采用“根目录通用配置 + 模块特定配置”的分层设计（参考项目“多模块用多个CLAUDE.md”提示）。

一、分层设计方案

1.1、CLAUDE.md分层

根目录CLAUDE.md：存放全局配置（项目结构、通用命令、全局规范），控制在200行内，示例：

```bash
# 多模块项目全局配置
<important if="global">
 - 模块结构：app（主应用）、lib-network（网络层）、lib-utils（工具库）
 - 通用命令：./gradlew build（构建所有模块）、./gradlew test（所有单元测试）
 - 全局规范：Kotlin 版本 1.9.0、JDK 17
 </important>
模块目录CLAUDE.md（如app/CLAUDE.md、lib-network/CLAUDE.md）：
存放模块特定配置，用<important if="module:xxx">限定作用域，
示例（app/CLAUDE.md）：
<important if="module:app">
# app 模块配置
职责：主应用 UI（Jetpack Compose）
  - 模块命令：./gradlew app:assembleDebug、./gradlew app:connectedDebugAndroidTest
  - 模块规范：Compose 组件放在 ui.components 包下
  </important>
```

二、.claude/rules/分层

根目录 .claude/rules/：存放全局规则（如global-code-style.md、git-rules.md）。

模块目录 .claude/rules/\*\*（如app/.claude/rules/）：存放模块特定规则（如app/compose-rules.md、lib-network/retrofit-rules.md）。

目录结构示例：

```objectivec
project-root/
├── .claude/
│   ├── rules/
│   │   ├── global-code-style.md
│   │   └── git-rules.md
│   └── settings.json
├── app/
│   ├── .claude/
│   │   └── rules/
│   │       ├── compose-rules.md
│   │       └── ui-test-rules.md
│   └── CLAUDE.md
├── lib-network/
│   ├── .claude/
│   │   └── rules/
│   │       └── retrofit-rules.md
│   └── CLAUDE.md
└── CLAUDE.md
```

三、最佳实践

1、根目录CLAUDE.md保持简洁，模块特定内容下沉到模块层。

2、使用<important if="module:xxx">标签避免规则冲突（参考项目提示）。

3、定期更新各层配置，确保与项目结构同步。

## 二、核心概念（Agents/Commands/Skills）落地

### Agents（代理）：

### 2.1、如何为Android UI自动化测试创建专用Subagent？

核心设计思路：UI自动化测试Subagent需专注于Espresso/Compose Testing编写、测试执行、结果分析，通过独立上下文避免主会话污染，并预加载测试专用技能，落地步骤如下。

步骤一：创建Subagent配置文件

在项目根目录创建 .claude/agents/android-ui-test-agent.md：

```markdown
# Android UI 自动化测试 Subagent
## 角色定义
- 身份：专注于 Android UI 自动化测试的专家，熟悉 Espresso、Jetpack Compose Testing 框架
- 目标：编写稳定的 UI 测试用例、执行测试并分析失败原因、输出可执行的修复建议
## 权限配置
{
  "permissions": {
    "bash": [
      "./gradlew *connected*AndroidTest",
      "adb shell pm list packages",
      "adb logcat -d",
      "adb install -r *"
    ],
    "edit": ["**/androidTest/**/*.kt", "**/androidTest/**/*.java"],
    "read": ["**/src/main/**/*.kt", "**/build/outputs/androidTest-results/**"]
  }
}
## 预加载技能
- skills/espresso-test-skill：Espresso 测试模板生成
- skills/compose-test-skill：Compose 测试节点交互封装
- skills/adb-log-parser-skill：Logcat 崩溃日志解析
## 核心工作流
1. 接收测试需求（如“为登录页面编写 UI 测试”）
2. 分析目标页面的 UI 结构（查看 XML/Compose 代码）
3. 生成测试用例文件
4. 执行 ./gradlew connectedDebugAndroidTest
5. 若失败，解析 Logcat 或测试报告，定位问题（如控件未找到、超时）
6. 修复测试用例或提示开发代码问题
## 记忆点
- 项目测试包名：com.yourapp.androidTest
- 测试设备要求：API 28+ 模拟器/真机
- 禁用动画：执行测试前需运行 adb shell settings put global window_animation_scale 0
```

步骤二：配套技能（Skills）

在.claude/skills/espresso-test-skill/SKILL.md中定义Espresso模板：

```kotlin
# Espresso 测试生成 Skill
description: "当需要编写 Espresso UI 测试时触发"
## 模板示例
@RunWith(AndroidJUnit4::class)
class LoginScreenTest {
    @get:Rule
    val composeTestRule = createComposeRule()
    @Test
    fun loginWithValidCredentials_navigatesToHome() {
        composeTestRule.setContent {
            YourAppTheme { LoginScreen() }
        }
        // 输入用户名
        composeTestRule.onNodeWithTag("username_field")
            .performTextInput("test_user")
        // 点击登录
        composeTestRule.onNodeWithText("登录")
            .performClick()
        // 验证跳转
        composeTestRule.onNodeWithTag("home_screen")
            .assertIsDisplayed()
    }
}
## Gotchas
- 必须为 Compose 组件添加 testTag 修饰符
- 避免使用 Thread.sleep()，改用 waitUntil
```

步骤三：调用方式

在主会话中通过以下命令触发：

```css
"use subagent android-ui-test-agent to write UI tests for the checkout flow"
```

### 2.2、如何设计Android性能调优（内存、布局、ANR）的Subagent？

核心设计思路：性能调优Subagent需整合Android Profiler分析、Lint检测、日志解读能力，通过独立上下文深度分析性能数据，避免主会话噪音，落地步骤如下。

步骤一：创建Subagent配置文件

.claude/agents/android-performance-agent.md：

```bash
# Android 性能调优 Subagent
## 角色定义
- 身份：Android 性能专家，专注于内存泄漏、布局层级优化、ANR 排查
- 目标：通过工具分析定位性能瓶颈，输出可落地的优化方案
## 权限配置
{
  "permissions": {
    "bash": [
      "./gradlew lintDebug",
      "adb shell dumpsys meminfo *",
      "adb shell dumpsys gfxinfo *",
      "python3 scripts/analyze_systrace.py"
    ],
    "read": [
      "**/build/reports/lint-results-debug.html",
      "**/android/profiler_data/**"
    ]
  }
}
## 预加载技能
- skills/memory-leak-detector-skill：LeakCanary 日志分析 + 代码修复
- skills/layout-optimizer-skill：布局层级检查 + ConstraintLayout 优化建议
- skills/anr-analyzer-skill：ANR 堆栈解析 + 主线程阻塞定位
## 核心工作流
### 内存调优
1. 执行 adb shell dumpsys meminfo com.yourapp 获取内存快照
2. 分析 Java 堆、Native 堆占用
3. 检查 LeakCanary 报告（若有），定位泄漏点（如静态 Activity 引用）
4. 输出修复方案（如使用 WeakReference、清理监听器）
### 布局调优
1. 运行 ./gradlew lintDebug 检查 Overdraw、冗余布局
2. 执行 adb shell dumpsys gfxinfo com.yourapp 分析渲染性能
3. 建议优化方向（如用 ConstraintLayout 替代嵌套 LinearLayout、合并布局）
### ANR 排查
1. 提取 /data/anr/traces.txt（需 Root 或调试构建）
2. 分析主线程堆栈，定位阻塞操作（如网络请求、数据库读写）
3. 建议移至后台线程（如使用 Kotlin Coroutines + Room）
## 记忆点
- 内存警戒线：Java 堆占用超过应用最大内存 80% 需警惕
- 布局层级：目标不超过 10 层
- ANR 阈值：主线程阻塞超过 5s（Input Dispatching）
```

步骤二：配套技能示例

.claude/skills/memory-leak-detector-skill/SKILL.md：

```kotlin
# 内存泄漏检测 Skill
description: "当分析内存泄漏、LeakCanary 报告时触发"
## 常见泄漏模式与修复
1. **静态 Activity 引用**
   // 错误
   companion object {
       var currentActivity: Activity? = null
   }
   // 修复：使用 WeakReference
   companion object {
       var currentActivity: WeakReference<Activity>? = null
   }

2. **未注销的监听器**
   // 错误：onDestroy 未移除 LocationListener
   // 修复：
   override fun onDestroy() {
       super.onDestroy()
       locationManager.removeUpdates(this)
   }
```

### 2.3、如何为NDK/C++开发配置独立的Subagent环境？

核心设计思路：NDK Subagent需具备CMake/ndk-build构建、JNI桥接、Native内存调试能力，通过独立上下文管理C++工具链，避免与Kotlin/Java开发混淆，落地步骤如下。

步骤一：创建Subagent配置文件

.claude/agents/android-ndk-agent.md：

```bash
# Android NDK/C++ 开发 Subagent
## 角色定义
- 身份：NDK 开发专家，熟悉 JNI、CMake、Native 内存调试
- 目标：编写高效的 C++ 代码、实现 JNI 桥接、排查 Native 崩溃
## 权限配置
{
  "permissions": {
    "bash": [
      "./gradlew externalNativeBuild*",
      "ndk-build *",
      "adb shell run-as com.yourapp gdbserver *"
    ],
    "edit": ["**/cpp/**/*.cpp", "**/cpp/**/*.h", "**/CMakeLists.txt"]
  }
}
## 预加载技能
- skills/jni-bridge-skill：JNI 函数签名生成、类型映射
- skills/cmake-config-skill：CMakeLists.txt 优化（如预编译头、模块拆分）
- skills/native-memory-sanitizer-skill：AddressSanitizer 配置与崩溃分析
## 核心工作流
### JNI 开发
1. 接收需求（如“实现 C++ 图片压缩库，通过 JNI 供 Kotlin 调用”）
2. 定义 JNI 函数签名（使用 javap -s 生成）
3. 编写 C++ 实现与 CMakeLists.txt
4. 执行 ./gradlew externalNativeBuildDebug 验证编译
5. 编写 Kotlin 侧加载代码（System.loadLibrary("image-compressor")）
### Native 崩溃排查
1. 提取 Tombstone 文件（/data/tombstones/）
2. 使用 ndk-stack 符号化堆栈：
   adb logcat | ndk-stack -sym app/build/intermediates/ndkBuild/debug/obj/local/arm64-v8a

3. 定位崩溃点（如空指针解引用、内存越界）
4. 建议修复方案（如添加边界检查、使用智能指针）
## 记忆点
- JNI 命名规范：Java_com_yourapp_MainActivity_compressImage
- 线程安全：避免在 JNI 中缓存 JNIEnv，使用 AttachCurrentThread
- 内存管理：Native 堆需手动释放，或使用 std::unique_ptr
```

步骤二：配套技能示例

.claude/skills/jni-bridge-skill/SKILL.md：

```kotlin
# JNI 桥接 Skill
description: "当需要编写 JNI 函数、实现 Kotlin-C++ 交互时触发"
## 类型映射速查
| Kotlin       | JNI 类型       | C++ 类型      |
|--------------|----------------|--------------|
| String       | jstring        | const char*  |
| ByteArray    | jbyteArray     | uint8_t*     |
| Int          | jint           | int32_t      |
## 示例：Kotlin 传递 Bitmap 给 C++
// Kotlin 侧
external fun processBitmap(bitmap: Bitmap): Bitmap
// C++ 侧
#include
 <android/bitmap.h>
extern "C" JNIEXPORT jobject JNICALL
Java_com_yourapp_MainActivity_processBitmap(
    JNIEnv* env, jobject thiz, jobject bitmap) {
    AndroidBitmapInfo info;
    AndroidBitmap_getInfo(env, bitmap, &info);
    void* pixels;
    AndroidBitmap_lockPixels(env, bitmap, &pixels);
    // 处理像素...
    AndroidBitmap_unlockPixels(env, bitmap);
    return bitmap;
}
```

### 2.4、如何利用Agent Teams实现Android多模块（App、Library、Plugin）的并行开发？

核心设计思路：基于项目中“Agent Teams + Git Worktrees + Tmux实现并行开发”的最佳实践，通过为每个模块分配独立Subagent + 工作目录，实现任务并行执行与代码隔离，落地步骤如下。

步骤一：架构设计

```ruby
project-root/
├── .claude/
│   ├── agents/
│   │   ├── app-module-agent.md      # App 模块开发代理
│   │   ├── lib-network-agent.md     # 网络库模块开发代理
│   │   └── gradle-plugin-agent.md   # Gradle 插件开发代理
│   └── teams/
│       └── android-multi-module-team.md  # 团队协调配置
├── worktrees/          # Git Worktrees 目录（各模块独立分支）
│   ├── app/
│   ├── lib-network/
│   └── gradle-plugin/
```

步骤二：创建Agent团队协调配置

.claude/teams/android-multi-module-team.md：

```markdown
# Android 多模块 Agent 团队
## 团队成员
1. **App Module Agent**（app-module-agent）
   - 工作目录：worktrees/app/
   - 职责：UI 开发、业务逻辑集成、依赖 lib-network
2. **Network Library Agent**（lib-network-agent）
   - 工作目录：worktrees/lib-network/
   - 职责：Retrofit/OkHttp 封装、API 接口定义、输出 AAR
3. **Gradle Plugin Agent**（gradle-plugin-agent）
   - 工作目录：worktrees/gradle-plugin/
   - 职责：构建脚本优化、代码生成插件、发布流程配置
## 协作规则
1. **Git Worktrees 隔离**：每个 Agent 在独立 Worktree 分支开发，避免代码冲突
2. **任务协调**：主 Agent 分配任务后，各 Subagent 通过以下命令同步状态：
   # 在各自 Worktree 中执行
   git fetch origin
   git rebase origin/main

3. **依赖更新通知**：若 lib-network 发布新版本，Network Agent 需通知 App Agent 更新 build.gradle 依赖版本
## 启动方式
使用 Tmux 分割窗口，同时启动三个 Agent：
tmux new-session -d -s android-team
tmux split-window -h -t android-team
tmux split-window -v -t android-team:0.1
# 窗口 0：App Agent
tmux send-keys -t android-team:0.0 "cd worktrees/app && claude --agent app-module-agent" C-m
# 窗口 1：Network Agent
tmux send-keys -t android-team:0.1 "cd worktrees/lib-network && claude --agent lib-network-agent" C-m
# 窗口 2：Gradle Plugin Agent
tmux send-keys -t android-team:0.2 "cd worktrees/gradle-plugin && claude --agent gradle-plugin-agent" C-m
tmux attach-session -t android-team
## 示例工作流：开发“用户登录功能”
1. 主 Agent 拆分任务：
   - Network Agent：实现 LoginApi 接口
   - App Agent：编写登录 UI + ViewModel
   - Gradle Plugin Agent：添加 API 代码生成插件
2. 并行开发：
   - Network Agent 先完成 lib-network 开发，发布到 Maven Local
   - App Agent 等待依赖可用后，集成 LoginApi
   - Gradle Plugin Agent 同步完成插件开发，供 App 模块使用
3. 合并代码：各 Agent 提交 PR 到 main 分支，通过 /code-review 审查后合并
```

步骤三：各模块Subagent简化示例

以lib-network-agent.md为例：

```markdown
# Network Library Subagent
工作目录：worktrees/lib-network/
## 职责
- 封装 Retrofit + OkHttp，提供 NetworkClient 单例
- 定义 API 接口（如 LoginApi、UserApi）
- 处理网络错误、Token 刷新
## 依赖输出
- 开发完成后执行 ./gradlew publishToMavenLocal，供 App 模块依赖
```

### Commands（命令）：

### 2.5、如何封装Android常用Slash Commands（如/build-debug、/install-apk、/run-espresso）？

核心设计思路：Commands应聚焦**“高频、标准化、可复用”**的工作流，通过简单的/命令名触发，避免重复输入长指令，每个Command是一个.claude/commands/<name>.md文件，包含执行步骤、错误处理和上下文提示。

步骤一：/build-debug：Debug构建命令

文件位置：.claude/commands/build-debug.md

```bash
# /build-debug — Android Debug 构建
description: "执行 Android 项目的 Debug 构建，支持指定模块"
## 执行步骤
1. **检查环境**
   - 确认 JDK 版本（项目要求 JDK 17）：java -version
   - 确认 Android SDK 已配置：echo $ANDROID_HOME
2. **执行构建**
   - 默认构建 app 模块：
     ./gradlew assembleDebug
   - 若用户指定模块（如 /build-debug lib-network），则构建对应模块：
     ./gradlew <module>:assembleDebug
3. **结果处理**
   - 构建成功：输出 APK 路径（app/build/outputs/apk/debug/app-debug.apk）
   - 构建失败：
     - 提取错误日志中的关键信息（如编译错误、依赖缺失）
     - 若为依赖问题，尝试 ./gradlew clean 后重新构建
     - 提示用户查看完整构建日志
## 参数
- 可选参数：<module> — 指定构建的模块名（如 lib-network、app）
## Gotchas
- 构建前确保无其他 Gradle 守护进程占用：./gradlew --stop
- 若构建速度慢，提示用户开启 Gradle 缓存（gradle.properties 中 org.gradle.caching=true）
```

步骤二：/install-apk：安装APK到设备

文件位置：.claude/commands/install-apk.md

```markdown
# /install-apk — 安装 APK 到连接设备
description: "构建并安装 Debug APK 到当前连接的 Android 设备/模拟器"
## 执行步骤
1. **检查设备连接**
   - 执行 adb devices，确认至少有一个设备连接
   - 若有多个设备，提示用户选择或使用 -s <serial> 指定
2. **构建并安装**
   - 先执行 /build-debug（复用已有 Command）
   - 安装 APK：
     adb install -r app/build/outputs/apk/debug/app-debug.apk

   - 若安装失败（如签名冲突），提示用户先卸载：
     adb uninstall com.yourapp

3. **启动应用（可选）**
   - 询问用户是否需要启动应用，若是则执行：
     bash
     adb shell am start -n com.yourapp/.MainActivity
## 参数
- 可选参数：--skip-build — 跳过构建，直接安装已有 APK
- 可选参数：--launch — 安装后自动启动应用
## Gotchas
- 若设备未启用 USB 调试，提示用户在“开发者选项”中开启
- 安装时若提示“INSTALL_FAILED_UPDATE_INCOMPATIBLE”，说明签名不一致，需先卸载旧版本
```

步骤三：/run-espresso：运行Espresso测试

文件位置：.claude/commands/run-espresso.md

```markdown
# /run-espresso — 运行 Espresso UI 测试
description: "执行连接设备上的 Espresso Instrumented 测试"
## 执行步骤
1. **前置检查**
   - 确认设备已连接且动画已禁用（避免测试 flaky）：
     adb shell settings put global window_animation_scale 0
     adb shell settings put global transition_animation_scale 0
     adb shell settings put global animator_duration_scale 0
2. **执行测试**
   - 运行所有测试：
     ./gradlew connectedDebugAndroidTest

   - 若用户指定测试类/方法（如 /run-espresso com.yourapp.LoginTest），则执行：
     ./gradlew connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.yourapp.LoginTest

3. **结果分析**
   - 测试通过：输出覆盖率报告（若启用 JaCoCo）
   - 测试失败：
     - 提取失败的测试用例和堆栈信息
     - 保存 Logcat 日志：adb logcat -d > test-failure.log
     - 提示用户查看截图（若测试中启用了截图）
## 参数
- 可选参数：<test-class> — 指定运行的测试类（如 com.yourapp.LoginTest）
- 可选参数：--no-anim-check — 跳过动画禁用检查
## Gotchas
- 测试前确保设备屏幕已解锁（避免 UI 操作被拦截）
- 若测试 flaky，提示用户使用 Orchestrator 隔离测试用例
```

### 2.6、如何设计Android版本发布流程的Command（如/bump-version、/generate-changelog）？

核心设计思路：发布流程Commands需整合版本管理、变更日志生成、Git 标签、CI 触发等环节，通过标准化步骤降低人为错误。

步骤一：/bump-version：版本号升级

文件位置：.claude/commands/bump-version.md

```markdown
# /bump-version — 升级 Android 版本号
description: "升级 build.gradle 中的 versionCode 和 versionName，支持语义化版本"
## 执行步骤
1. **确认当前版本**
   - 读取 app/build.gradle.kts（或 build.gradle）中的版本信息：
     kotlin
     android {
         defaultConfig {
             versionCode = 123
             versionName = "1.2.3"
         }
     }
2. **选择升级类型**
   - 询问用户升级类型：patch（1.2.3 → 1.2.4）、minor（1.2.3 → 1.3.0）、major（1.2.3 → 2.0.0）
   - 或直接通过参数指定（如 /bump-version minor）
3. **修改版本号**
   - versionCode：自增 +1
   - versionName：根据升级类型更新
   - 保存修改后的 build.gradle.kts
4. **提交版本变更**
   - 创建 Git 提交：
     git add app/build.gradle.kts
     git commit -m "chore: bump version to <versionName> (versionCode: <versionCode>)"
## 参数
- 必选参数：<patch|minor|major> — 版本升级类型
- 可选参数：--dry-run — 仅显示变更，不实际修改文件
## Gotchas
- 若项目使用 version.properties 管理版本，需同步修改该文件
- 提交前确保工作区干净（无未提交的变更）
```

步骤二：/generate-changelog：生成变更日志

文件位置：.claude/commands/generate-changelog.md

```markdown
# /generate-changelog — 生成版本变更日志
description: "基于 Git 提交记录生成 CHANGELOG.md，遵循 Conventional Commits 规范"
## 执行步骤
1. **确定版本范围**
   - 若用户未指定，默认从上次 tag 到当前 HEAD：
     git log $(git describe --tags --abbrev=0)..HEAD --oneline

   - 若指定版本（如 /generate-changelog 1.2.0..1.3.0），则分析对应范围
2. **分类提交记录**
   - 按 Conventional Commits 分类：
     - feat：新功能
     - fix：Bug 修复
     - docs：文档变更
     - refactor：重构
     - test：测试相关
     - chore：构建/工具链
3. **生成 CHANGELOG.md**
   - 格式示例：
     ## [1.3.0] - 2026-04-20
     ### Features
     - 新增深色模式支持 (
#123
)
     ### Fixes
     - 修复登录页面崩溃问题 (
#124
)

   - 插入到 CHANGELOG.md 顶部
4. **提交变更日志**
   - 创建 Git 提交：
     git add CHANGELOG.md
     git commit -m "docs: update CHANGELOG for version <versionName>"
## 参数
- 可选参数：<from-tag>..<to-tag> — 指定 Git 提交范围
- 可选参数：--no-commit — 仅生成文件，不提交
## Gotchas
- 若提交信息不规范，提示用户先整理提交（或使用 git commit --amend 修改）
- 可结合 /bump-version 一起使用（先升级版本，再生成日志）
```

步骤三：/release：完整发布流程（组合 Command）

文件位置：.claude/commands/release.md

```markdown
# /release — 完整版本发布流程
description: "组合 /bump-version、/generate-changelog、打 tag、推送到远程的完整发布流"
## 执行步骤
1. **确认发布准备**
   - 检查当前分支为 main 或 release 分支
   - 确认工作区干净，无未提交变更
   - 运行 /lint-check 和 /build-debug 确保代码质量
2. **执行版本升级**
   - 调用 /bump-version <type>（用户指定升级类型）
3. **生成变更日志**
   - 调用 /generate-changelog
4. **创建 Git Tag**
   - 打版本 tag：
     git tag -a v<versionName> -m "Release version <versionName>"
5. **推送到远程**
   - 推送代码和 tag：
     git push origin main
     git push origin v<versionName>
6. **触发 CI 发布（可选）**
   - 若项目配置了 CI/CD（如 GitHub Actions），提示用户 CI 已开始构建发布版本
## 参数
- 必选参数：<patch|minor|major> — 版本升级类型
## Gotchas
- 发布前确保已通过所有测试（可调用 /run-espresso）
- 若推送失败，提示用户先拉取远程变更（git pull --rebase）
```

### 2.7、如何创建Android代码审查前的自检Command（如 /lint-check、/ktlint-format）？

核心设计思路：自检Commands需整合静态分析、格式化、自动修复能力，在代码提交/审查前发现问题，降低CI失败率。

步骤一：/ktlint-format：Kotlin代码格式化

文件位置：.claude/commands/ktlint-format.md

```markdown
# /ktlint-format — Kotlin 代码格式化与检查
description: "使用 ktlint 格式化 Kotlin 代码，自动修复风格问题"
## 执行步骤
1. **运行 ktlint 格式化**
   - 执行：
     ./gradlew ktlintFormat

   - 若项目未集成 ktlint，提示用户在 build.gradle.kts 中添加：
     plugins {
         id("org.jlleitschuh.gradle.ktlint") version "12.1.0"
     }

2. **检查格式化结果**
   - 若有自动修复的文件，列出变更：
     git status

   - 提示用户审查变更后提交
3. **若仍有错误**
   - 对于无法自动修复的问题（如命名违规），输出错误列表
   - 提供修复建议（如“将 myVariable 改为 myVariable 符合驼峰命名”）
## 参数
- 可选参数：--check-only — 仅检查不格式化（用于 CI）
- 可选参数：<module> — 仅格式化指定模块
## Gotchas
- 格式化后建议重新编译（/build-debug），确保无语法错误
- 可结合 PostToolUse Hook 自动运行（参考项目 Hooks 最佳实践）
```

步骤二：/lint-check：Android Lint静态检查

文件位置：.claude/commands/lint-check.md

```markdown
# /lint-check — Android Lint 静态检查
description: "运行 Android Lint 检查，发现代码质量、安全性、性能问题"
## 执行步骤
1. **运行 Lint**
   - 执行 Debug 变体的 Lint：
     ./gradlew lintDebug

   - 若用户指定模块（如 /lint-check lib-network），则运行：
     ./gradlew <module>:lintDebug
2. **解析报告**
   - 读取 HTML 报告：app/build/reports/lint-results-debug.html
   - 按严重程度分类输出：
     - **Error**：必须修复（如内存泄漏、安全漏洞）
     - **Warning**：建议修复（如性能问题、过时 API）
     - **Info**：可选优化
3. **自动修复（若支持）**
   - 对于可自动修复的问题（如缺失 contentDescription），尝试：
     ./gradlew lintFixDebug
4. **输出总结**
   - 显示问题数量：“共发现 5 个 Error，12 个 Warning”
   - 提示用户查看完整 HTML 报告
## 参数
- 可选参数：<module> — 仅检查指定模块
- 可选参数：--fix — 自动修复可修复的问题
- 可选参数：--severity error — 仅检查 Error 级别问题
## Gotchas
- Lint 检查可能较慢，建议在提交前或 CI 中运行
- 可在 lint.xml 中配置自定义规则（如忽略特定 Warning）
```

步骤三：/pre-review：代码审查前完整自检（组合Command）

文件位置：.claude/commands/pre-review.md

```markdown
# /pre-review — 代码审查前完整自检
description: "组合 /ktlint-format、/lint-check、单元测试的完整自检流程"
## 执行步骤
1. **代码格式化**
   - 调用 /ktlint-format
2. **静态检查**
   - 调用 /lint-check --fix
3. **运行单元测试**
   - 执行：
     ./gradlew testDebugUnitTest

   - 若测试失败，输出失败用例和堆栈
4. **构建验证**
   - 调用 /build-debug，确保代码可编译
5. **生成自检报告**
   - 总结：
     - 格式化：已修复 X 个问题
     - Lint：剩余 Y 个 Error，Z 个 Warning
     - 测试：通过 A 个，失败 B 个
   - 提示用户修复所有 Error 后再提交代码
## Gotchas
- 若自检时间过长，可在 pre-commit Hook 中仅运行快速检查（格式化 + 单元测试）
- 可结合 /code-review 命令，在自检通过后触发多 Agent PR 分析
```

Skills（技能）：

### 2.8、如何构建Jetpack Compose组件模板生成Skill？

核心设计思路：该Skill需根据用户输入（组件名、功能描述、参数列表）自动生成符合Material3设计规范、Stateful/Stateless分离、可测试（含testTag）、支持预览的Compose组件代码，落地步骤如下。

步骤一：Skill目录结构

```bash
.claude/skills/compose-component-skill/
├── SKILL.md              # 主技能文件
├── examples/             # 示例组件（供参考）
│   ├── PrimaryButton.md
│   └── UserProfileCard.md
├── templates/            # 代码模板
│   ├── StatelessComponent.kt.template
│   └── StatefulComponent.kt.template
└── references/           # 参考文档
    └── compose-material3-guidelines.md
```

步骤二：SKILL.md主文件

```kotlin
# Jetpack Compose 组件生成 Skill
description: "当需要创建新的 Jetpack Compose UI 组件时触发"
context: fork  # 在隔离子代理中运行，避免污染主上下文
agent: claude-3-sonnet  # 指定使用的模型
## 目标
生成符合以下规范的 Compose 组件：
1. **Stateful/Stateless 分离**：业务逻辑在 Stateful 组件，UI 在 Stateless 组件
2. **Material3 优先**：使用 androidx.compose.material3 组件
3. **可测试性**：为关键 UI 元素添加 testTag 修饰符
4. **支持预览**：包含 @Preview 注解的预览函数
5. **项目规范**：使用项目的颜色、字体、尺寸资源（自动读取 res/values/colors.xml）
## 使用方式
1. 告诉我组件的：
   - 名称（如 PrimaryButton、UserProfileCard）
   - 功能描述（如“一个带加载状态的主按钮”）
   - 参数列表（如 text: String、onClick: () -> Unit、isLoading: Boolean = false）
2. 我会生成：
   - Stateless 组件（纯 UI）
   - Stateful 组件（管理状态）
   - 预览函数
   - 配套测试用例（可选）
## 动态上下文注入
!cat res/values/colors.xml | grep -E "(color name|#)"  # 自动读取项目颜色资源
!cat .claude/rules/compose-coding-rules.md  # 读取项目 Compose 编码规范
## 示例输出
### 输入：
“创建一个 PrimaryButton 组件，参数：text: String, onClick: () -> Unit, isLoading: Boolean = false”
### 输出：
// Stateless 组件
@Composable
fun PrimaryButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    isLoading: Boolean = false,
    enabled: Boolean = true,
) {
    Button(
        onClick = onClick,
        modifier = modifier.testTag("primary_button"),
        enabled = enabled && !isLoading,
    ) {
        if (isLoading) {
            CircularProgressIndicator(
                modifier = Modifier.size(20.dp),
                color = MaterialTheme.colorScheme.onPrimary,
            )
            Spacer(modifier = Modifier.width(8.dp))
        }
        Text(text = text)
    }
}
// Stateful 组件（可选，若需内部状态）
@Composable
fun PrimaryButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
) {
    var isLoading by remember { mutableStateOf(false) }
    PrimaryButton(
        text = text,
        onClick = {
            isLoading = true
            onClick()
            isLoading = false
        },
        modifier = modifier,
        isLoading = isLoading,
    )
}
// 预览
@Preview(showBackground = true)
@Composable
fun PrimaryButton_Preview() {
    YourAppTheme {
        PrimaryButton(
            text = "点击我",
            onClick = {},
        )
    }
}
## Gotchas（高频失败点）
1. **不要硬编码颜色/尺寸**：始终使用 MaterialTheme.colorScheme 或项目资源，避免 Color.Red
2. **正确使用 remember**：状态变量必须用 remember 包裹，否则重组时会重置
3. **testTag 必不可少**：所有可交互组件（Button、TextField）必须添加 testTag，供 Espresso/Compose Testing 使用
4. **避免在 @Composable 中直接调用协程**：使用 LaunchedEffect 或 rememberCoroutineScope
5. **Modifier 作为最后一个参数**：遵循 Compose 惯例，方便调用者省略 trailing lambda
```

2.9、如何封装Android权限请求（Runtime Permission）的最佳实践Skill？

核心设计思路：该Skill需封装Activity Result API（避免过时的requestPermissions）、权限用途说明、“不再询问”处理、跳转到设置页等最佳实践，生成可直接复用的权限请求代码，落地步骤如下。

步骤一：Skill目录结构

```bash
.claude/skills/runtime-permission-skill/
├── SKILL.md
├── examples/
│   ├── CameraPermissionExample.md
│   └── LocationPermissionExample.md
├── scripts/
│   └── list_project_permissions.sh  # 列出项目已声明的权限
└── references/
    └── android-permissions-guide.md
```

步骤二：SKILL.md主文件

```kotlin
# Android 运行时权限请求 Skill
description: "当需要实现 Android 运行时权限（相机、位置、存储等）请求时触发"
context: fork
## 目标
生成符合以下规范的权限请求代码：
1. **使用 Activity Result API**：替代过时的 onRequestPermissionsResult
2. **权限用途说明**：在请求前向用户解释为什么需要该权限（Google Play 要求）
3. **“不再询问”处理**：当用户勾选“不再询问”并拒绝后，引导用户到设置页
4. **与 UI 解耦**：使用 rememberLauncherForActivityResult，便于在 Compose/View 中使用
## 动态上下文注入
!cat app/src/main/AndroidManifest.xml | grep -E "(uses-permission|uses-feature)"  # 读取项目已声明的权限
## 使用方式
1. 告诉我：
   - 需要的权限（如 Manifest.permission.CAMERA）
   - 权限用途说明（如“需要相机权限以扫描二维码”）
   - 使用场景（Compose 或传统 View）
2. 我会生成：
   - 权限请求 Launcher 代码
   - 权限检查逻辑
   - “不再询问”处理与设置页跳转
   - 完整的调用示例
## 示例输出（Compose 场景）
### 输入：
“实现相机权限请求，用途是‘扫描二维码’，在 Compose 中使用”
### 输出：
// 1. 权限请求管理器（可复用）
@Composable
fun rememberCameraPermissionLauncher(
    onPermissionGranted: () -> Unit,
    onPermissionDenied: (shouldShowRationale: Boolean) -> Unit,
): ActivityResultLauncher<String> {
    val context = LocalContext.current
    return rememberLauncherForActivityResult(
        contract = ActivityResultContracts.RequestPermission(),
    ) { isGranted ->
        when {
            isGranted -> onPermissionGranted()
            else -> {
                val shouldShowRationale = ActivityCompat.shouldShowRequestPermissionRationale(
                    context as Activity,
                    Manifest.permission.CAMERA,
                )
                onPermissionDenied(shouldShowRationale)
            }
        }
    }
}
// 2. 在 UI 中使用
@Composable
fun QRCodeScannerScreen(
    modifier: Modifier = Modifier,
) {
    val context = LocalContext.current
    var showRationaleDialog by remember { mutableStateOf(false) }
    var showGoToSettingsDialog by remember { mutableStateOf(false) }
    val cameraPermissionLauncher = rememberCameraPermissionLauncher(
        onPermissionGranted = {
            // 权限已授予，打开相机
            openCamera(context)
        },
        onPermissionDenied = { shouldShowRationale ->
            if (shouldShowRationale) {
                showRationaleDialog = true
            } else {
                showGoToSettingsDialog = true
            }
        },
    )
    Column(modifier = modifier.padding(16.dp)) {
        Button(
            onClick = {
                when {
                    ContextCompat.checkSelfPermission(
                        context,
                        Manifest.permission.CAMERA,
                    ) == PackageManager.PERMISSION_GRANTED -> {
                        openCamera(context)
                    }
                    else -> {
                        cameraPermissionLauncher.launch(Manifest.permission.CAMERA)
                    }
                }
            },
        ) {
            Text("扫描二维码")
        }
    }
    // 权限用途说明对话框
    if (showRationaleDialog) {
        AlertDialog(
            onDismissRequest = { showRationaleDialog = false },
            title = { Text("需要相机权限") },
            text = { Text("我们需要相机权限以扫描二维码，这是应用的核心功能。") },
            confirmButton = {
                TextButton(
                    onClick = {
                        showRationaleDialog = false
                        cameraPermissionLauncher.launch(Manifest.permission.CAMERA)
                    },
                ) {
                    Text("继续")
                }
            },
            dismissButton = {
                TextButton(onClick = { showRationaleDialog = false }) {
                    Text("取消")
                }
            },
        )
    }
    // 跳转到设置页对话框
    if (showGoToSettingsDialog) {
        AlertDialog(
            onDismissRequest = { showGoToSettingsDialog = false },
            title = { Text("权限被永久拒绝") },
            text = { Text("请在设置中开启相机权限：设置 -> 应用 -> 权限 -> 相机") },
            confirmButton = {
                TextButton(
                    onClick = {
                        showGoToSettingsDialog = false
                        val intent = Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS).apply {
                            data = Uri.fromParts("package", context.packageName, null)
                        }
                        context.startActivity(intent)
                    },
                ) {
                    Text("去设置")
                }
            },
            dismissButton = {
                TextButton(onClick = { showGoToSettingsDialog = false }) {
                    Text("取消")
                }
            },
        )
    }
}
// 辅助函数
private fun openCamera(context: Context) {
    // 打开相机的具体实现
}
## Gotchas
1. **必须在 AndroidManifest.xml 中声明权限**：即使是运行时权限，也需要先在清单文件中声明
2. **不要在 onCreate 中直接请求权限**：等待用户交互（如点击按钮）后再请求，避免用户困惑
3. **“不再询问”的判断**：使用 shouldShowRequestPermissionRationale，返回 false 且之前拒绝过，说明用户勾选了“不再询问”
4. **权限分组陷阱**：同一组的权限（如 READ_EXTERNAL_STORAGE 和 WRITE_EXTERNAL_STORAGE），请求一个会自动授予另一个，但 Android 13+ 存储权限已拆分
5. **Android 13+ 通知权限**：POST_NOTIFICATIONS 是运行时权限，必须主动请求
```

### 2.10、如何创建Retrofit/OkHttp网络层代码生成Skill？

核心设计思路：该Skill需根据API接口描述（端点、请求方法、参数、响应体）自动生成Retrofit接口定义、OkHttp客户端配置（超时、拦截器、日志）、Gson/Moshi转换器、Hilt依赖注入模块、统一错误处理的完整网络层代码，落地步骤如下。

步骤一：Skill目录结构

```cpp
.claude/skills/retrofit-network-skill/
├── SKILL.md
├── examples/
│   ├── LoginApiExample.md
│   └── UserApiExample.md
├── templates/
│   ├── RetrofitService.kt.template
│   ├── OkHttpClientModule.kt.template
│   └── NetworkResponse.kt.template
└── references/
    └── retrofit2-docs.md
```

步骤二：SKILL.md主文件

```kotlin
# Retrofit/OkHttp 网络层生成 Skill
description: "当需要创建或扩展 Android 网络层（Retrofit/OkHttp）时触发"
context: fork
## 目标
生成符合以下规范的网络层代码：
1. **Retrofit 2.9+**：使用 Kotlin 协程支持（suspend 函数）
2. **OkHttp 配置**：统一超时、日志拦截器（HttpLoggingInterceptor）、Auth 拦截器（自动添加 Token）
3. **Moshi/Gson 转换器**：根据项目已有配置选择
4. **Hilt 集成**：生成 @Module 提供 Retrofit、OkHttp 单例
5. **统一错误处理**：封装 NetworkResult<T> 处理成功/失败/网络异常
6. **项目规范**：使用项目的 Base URL、Token 存储方式（自动读取 local.properties 或 BuildConfig）
## 动态上下文注入
!cat build.gradle.kts | grep -E "(retrofit|okhttp|moshi|gson|hilt)"  # 读取项目依赖版本
!cat gradle.properties | grep -E "(baseUrl|apiKey)"  # 读取项目配置
## 使用方式
1. 告诉我：
   - API 名称（如 LoginApi、UserApi）
   - 端点列表（如 POST /api/login、GET /api/users/{id}）
   - 请求/响应模型（如 LoginRequest、LoginResponse）
   - 是否需要 Auth Token
2. 我会生成：
   - Retrofit 接口文件（含 @GET/@POST 注解）
   - OkHttp 配置模块（含拦截器）
   - Retrofit Hilt Module
   - 统一 NetworkResult 密封类
   - 示例 Repository 调用代码
## 示例输出
### 输入：
“创建 LoginApi，包含 POST /api/login，请求体 LoginRequest(email: String, password: String)，响应体 LoginResponse(token: String, user: User)，不需要 Auth Token”
### 输出：
// 1. Retrofit 接口
interface LoginApi {
    @POST("api/login")
    suspend fun login(
        @Body request: LoginRequest,
    ): NetworkResponse<LoginResponse>
}
// 2. 请求/响应模型
data class LoginRequest(
    val email: String,
    val password: String,
)
data class LoginResponse(
    val token: String,
    val user: User,
)
data class User(
    val id: String,
    val name: String,
    val email: String,
)
// 3. 统一网络结果封装
sealed class NetworkResult<out T> {
    data class Success<out T>(val data: T) : NetworkResult<T>()
    data class Error(val code: Int, val message: String) : NetworkResult<Nothing>()
    data class Exception(val throwable: Throwable) : NetworkResult<Nothing>()
}
// 4. OkHttp 配置（Hilt Module）
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    private const val BASE_URL = "https://api.yourapp.com/"
    private const val TIMEOUT_SECONDS = 30L
    @Provides
    @Singleton
    fun provideOkHttpClient(): OkHttpClient {
        val loggingInterceptor = HttpLoggingInterceptor().apply {
            level = if (BuildConfig.DEBUG) {
                HttpLoggingInterceptor.Level.BODY
            } else {
                HttpLoggingInterceptor.Level.NONE
            }
        }
        return OkHttpClient.Builder()
            .connectTimeout(TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .readTimeout(TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .writeTimeout(TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .addInterceptor(loggingInterceptor)
            // 若需要 Auth Token，添加以下拦截器：
            // .addInterceptor { chain ->
            //     val originalRequest = chain.request()
            //     val token = getTokenFromStorage()
            //     val requestWithAuth = if (token.isNotEmpty()) {
            //         originalRequest.newBuilder()
            //             .header("Authorization", "Bearer $token")
            //             .build()
            //     } else {
            //         originalRequest
            //     }
            //     chain.proceed(requestWithAuth)
            // }
            .build()
    }
    @Provides
    @Singleton
    fun provideMoshi(): Moshi {
        return Moshi.Builder()
            .add(KotlinJsonAdapterFactory())
            .build()
    }
    @Provides
    @Singleton
    fun provideRetrofit(
        okHttpClient: OkHttpClient,
        moshi: Moshi,
    ): Retrofit {
        return Retrofit.Builder()
            .baseUrl(BASE_URL)
            .client(okHttpClient)
            .addConverterFactory(MoshiConverterFactory.create(moshi))
            .addCallAdapterFactory(NetworkResultCallAdapterFactory()) // 自定义 CallAdapter 处理 NetworkResult
            .build()
    }
    @Provides
    @Singleton
    fun provideLoginApi(retrofit: Retrofit): LoginApi {
        return retrofit.create(LoginApi::class.java)
    }
}
// 5. 示例 Repository
class LoginRepository @Inject constructor(
    private val loginApi: LoginApi,
) {
    suspend fun login(email: String, password: String): NetworkResult<LoginResponse> {
        return try {
            val request = LoginRequest(email = email, password = password)
            loginApi.login(request)
        } catch (e: IOException) {
            NetworkResult.Exception(e)
        } catch (e: Exception) {
            NetworkResult.Exception(e)
        }
    }
}
## Gotchas
1. **必须使用 suspend 函数**：Retrofit 2.6+ 原生支持 Kotlin 协程，避免使用 Call<T>
2. **不要在 Release 构建中打印完整日志**：HttpLoggingInterceptor 仅在 Debug 模式下使用 Level.BODY
3. **OkHttp 单例至关重要**：每个 OkHttpClient 实例有自己的连接池和线程池，必须用 @Singleton 提供
4. **统一错误处理**：使用自定义 CallAdapter.Factory 将 Retrofit 响应转换为 NetworkResult，避免在 Repository 中重复 try-catch
5. **Base URL 以 / 结尾**：Retrofit 要求 Base URL 以 / 结尾，否则会抛出异常
6. **处理 JSON 序列化错误**：使用 Moshi 的 @JsonClass(generateAdapter = true) 避免反射
```

### 2.11、如何设计Android单元测试（JUnit/MockK）模板Skill？

核心设计思路：该Skill需根据待测试类（ViewModel、Repository、工具类等）自动生成JUnit 5/MockK测试代码，包含依赖模拟、协程测试、LiveData/Flow测试、验证交互等最佳实践，落地步骤如下。

步骤一：Skill目录结构

```cpp
.claude/skills/android-unit-test-skill/
├── SKILL.md
├── examples/
│   ├── LoginViewModelTest.md
│   └── UserRepositoryTest.md
├── templates/
│   ├── ViewModelTest.kt.template
│   ├── RepositoryTest.kt.template
│   └── UtilClassTest.kt.template
└── references/
    ├── mockk-docs.md
    └── coroutines-test-docs.md
```

步骤二：SKILL.md主文件

```kotlin
# Android 单元测试（JUnit/MockK）生成 Skill
description: "当需要编写 Android 单元测试（ViewModel、Repository、工具类）时触发"
context: fork
## 目标
生成符合以下规范的单元测试代码：
1. **JUnit 5**：使用 @Test、@BeforeEach、@AfterEach
2. **MockK**：替代 Mockito，更适合 Kotlin（支持挂起函数、顶级函数模拟）
3. **协程测试**：使用 TestDispatcher、runTest
4. **LiveData/Flow 测试**：使用 InstantTaskExecutorRule、Flow.test()
5. **Hilt 测试支持**：若使用 Hilt，生成 @UninstallModules 替换依赖
6. **项目规范**：使用项目的测试包名、测试资源目录
## 动态上下文注入
!cat build.gradle.kts | grep -E "(junit|mockk|coroutines-test|androidx-test)"  # 读取测试依赖版本
!ls -la app/src/test/java/  # 列出现有测试类
## 使用方式
1. 告诉我：
   - 待测试类的路径（如 com.yourapp.LoginViewModel）
   - 测试场景（如“登录成功”、“登录失败网络错误”）
   - 依赖的类（如 LoginRepository、UserManager）
2. 我会：
   - 读取待测试类的源代码（若存在）
   - 生成测试类，包含所有公共方法的测试用例
   - 模拟所有依赖
   - 验证交互与状态
## 示例输出
### 输入：
“为 LoginViewModel 编写测试，依赖 LoginRepository，测试场景：登录成功、登录失败（密码错误）、网络异常”
### 输出：
// 1. 测试类
@OptIn(ExperimentalCoroutinesApi::class)
class LoginViewModelTest {
    // 规则：LiveData 立即执行
    @get:Rule
    val instantTaskExecutorRule = InstantTaskExecutorRule()
    // 测试调度器
    private val testDispatcher = StandardTestDispatcher()
    private val testScope = TestScope(testDispatcher)
    // 模拟依赖
    private val loginRepository: LoginRepository = mockk()
    // 待测试 ViewModel
    private lateinit var viewModel: LoginViewModel
    @BeforeEach
    fun setup() {
        // 初始化 ViewModel，注入模拟的 Repository
        viewModel = LoginViewModel(
            loginRepository = loginRepository,
            viewModelScope = testScope, // 注入测试 Scope（可选，若 ViewModel 支持）
        )
    }
    @AfterEach
    fun teardown() {
        // 清理，防止内存泄漏
        clearAllMocks()
    }
    // 测试场景 1：登录成功
    @Test
    fun login - when successful - updates ui state to success() = testScope.runTest {
        // Given
        val email = "test@yourapp.com"
        val password = "password123"
        val expectedUser = User(id = "1", name = "Test User", email = email)
        val expectedResponse = LoginResponse(token = "fake_token", user = expectedUser)

        // 模拟 Repository 成功返回
        coEvery { loginRepository.login(email, password) } returns
            NetworkResult.Success(expectedResponse)
        // When
        viewModel.onEmailChanged(email)
        viewModel.onPasswordChanged(password)
        viewModel.login()
        // 执行所有协程
        testDispatcher.scheduler.advanceUntilIdle()
        // Then
        // 验证 UI 状态变化
        assertThat(viewModel.uiState.value).isInstanceOf(LoginUiState.Success::class.java)
        assertThat((viewModel.uiState.value as LoginUiState.Success).user).isEqualTo(expectedUser)

        // 验证 Repository 被调用了一次
        coVerify(exactly = 1) { loginRepository.login(email, password) }
        confirmVerified(loginRepository)
    }
    // 测试场景 2：登录失败（密码错误）
    @Test
    fun login - when password wrong - updates ui state to error() = testScope.runTest {
        // Given
        val email = "test@yourapp.com"
        val password = "wrong_password"

        coEvery { loginRepository.login(email, password) } returns
            NetworkResult.Error(code = 401, message = "密码错误")
        // When
        viewModel.onEmailChanged(email)
        viewModel.onPasswordChanged(password)
        viewModel.login()
        testDispatcher.scheduler.advanceUntilIdle()
        // Then
        assertThat(viewModel.uiState.value).isInstanceOf(LoginUiState.Error::class.java)
        assertThat((viewModel.uiState.value as LoginUiState.Error).message).isEqualTo("密码错误")
    }
    // 测试场景 3：网络异常
    @Test
    fun login - when network error - updates ui state to exception() = testScope.runTest {
        // Given
        val email = "test@yourapp.com"
        val password = "password123"
        val networkException = IOException("无网络连接")

        coEvery { loginRepository.login(email, password) } returns
            NetworkResult.Exception(networkException)
        // When
        viewModel.onEmailChanged(email)
        viewModel.onPasswordChanged(password)
        viewModel.login()
        testDispatcher.scheduler.advanceUntilIdle()
        // Then
        assertThat(viewModel.uiState.value).isInstanceOf(LoginUiState.Exception::class.java)
        assertThat((viewModel.uiState.value as LoginUiState.Exception).throwable).isEqualTo(networkException)
    }
    // 测试场景 4：输入验证（邮箱为空）
    @Test
    fun login - when email empty - shows email error() {
        // When
        viewModel.onEmailChanged("")
        viewModel.login()
        // Then
        assertThat(viewModel.emailError.value).isNotNull()
        assertThat(viewModel.emailError.value).isEqualTo("请输入邮箱")
        // 验证 Repository 未被调用
        coVerify(exactly = 0) { loginRepository.login(any(), any()) }
    }
}
// 2. 辅助说明（若项目使用 Hilt）
// 若 ViewModel 使用 @Inject 构造，可使用以下方式替换依赖：
// @UninstallModules(NetworkModule::class)
// @HiltAndroidTest
// class LoginViewModelTest {
//     @get:Rule
//     val hiltRule = HiltAndroidRule(this)
//
//     @TestModule
//     @InstallIn(SingletonComponent::class)
//     object TestNetworkModule {
//         @Provides
//         fun provideLoginRepository(): LoginRepository = mockk()
//     }
// }
## Gotchas
1. **必须使用 TestDispatcher 测试协程**：避免使用 runBlocking，使用 runTest + StandardTestDispatcher
2. **InstantTaskExecutorRule 测试 LiveData**：确保 LiveData 的观察者在当前线程立即执行
3. **MockK 的 coEvery/coVerify**：模拟挂起函数必须使用 coEvery（不是 every），验证用 coVerify
4. **relaxed = true 快速模拟**：若不需要模拟所有方法，可使用 mockk(relaxed = true)，未模拟的方法会返回默认值
5. **verifyOrder 验证调用顺序**：若需要验证方法调用的先后顺序，使用 verifyOrder
6. **避免测试实现细节**：只测试公共 API 和行为，不要测试私有方法或内部状态变化
7. **使用 assertThat 替代 assertEquals**：assertThat 更灵活，可读性更好（需添加 truth 依赖）
```

### 2.12、如何为Android构建Gradle插件开发的Skill？

核心设计思路：该Skill需生成Gradle插件（Kotlin DSL）的完整结构，包括插件类、Extension配置、Task注册、Android变体处理、插件发布等，支持buildSrc或独立模块两种方式，落地步骤如下。

步骤一：Skill目录结构

```cpp
.claude/skills/gradle-plugin-skill/
├── SKILL.md
├── examples/
│   ├── CodeStatsPlugin.md
│   └── VersionBumpPlugin.md
├── templates/
│   ├── buildSrc/
│   │   ├── build.gradle.kts.template
│   │   └── src/main/kotlin/Plugin.kt.template
│   └── standalone-module/
│       ├── build.gradle.kts.template
│       └── src/main/kotlin/Plugin.kt.template
└── references/
    ├── gradle-plugin-docs.md
    └── android-variant-api-docs.md
```

步骤二：SKILL.md主文件

```kotlin
# Android Gradle 插件开发 Skill
description: "当需要为 Android 项目开发自定义 Gradle 插件时触发"
context: fork
## 目标
生成符合以下规范的 Gradle 插件代码：
1. **Kotlin DSL 优先**：使用 build.gradle.kts 和 Kotlin 编写插件（替代 Groovy）
2. **支持两种方式**：buildSrc（项目内插件）或独立模块（可发布到 Maven）
3. **Android 变体 API**：正确处理 applicationVariants/libraryVariants
4. **增量构建支持**：为自定义 Task 添加输入/输出，支持增量构建
5. **Extension 配置**：允许用户在 build.gradle.kts 中配置插件参数
6. **项目规范**：使用项目的 Gradle 版本、Android Gradle Plugin (AGP) 版本
## 动态上下文注入
!cat gradle/wrapper/gradle-wrapper.properties | grep distributionUrl  # 读取 Gradle 版本
!cat build.gradle.kts | grep -E "com.android.application|com.android.library" | head -1  # 读取 AGP 版本
## 使用方式
1. 告诉我：
   - 插件名称（如 CodeStatsPlugin、VersionBumpPlugin）
   - 插件功能（如“统计代码行数”、“自动升级版本号”）
   - 配置参数（如 codeStats { include = listOf("**/*.kt") }）
   - 选择方式：buildSrc 还是独立模块
2. 我会生成：
   - 完整的项目结构（buildSrc 或独立模块）
   - 插件主类（实现 Plugin<Project>）
   - Extension 配置类
   - 自定义 Task 类
   - Android 变体集成代码
   - 发布配置（若为独立模块）
## 示例输出（buildSrc 方式，功能：统计代码行数）
### 输入：
“创建 CodeStatsPlugin，功能：统计项目中 Kotlin/Java 代码行数，配置参数：include（文件模式列表）、exclude（排除列表），添加 Task codeStats 输出报告”
### 输出：
// 目录结构
buildSrc/
├── build.gradle.kts
└── src/main/kotlin/com/yourapp/gradle/
    ├── CodeStatsPlugin.kt
    ├── CodeStatsExtension.kt
    └── CodeStatsTask.kt
#### 1. buildSrc/build.gradle.kts
plugins {
    kotlin-dsl
}
repositories {
    google()
    mavenCentral()
}
dependencies {
    implementation(gradleApi())
    // 若需要 Android 变体 API，添加：
    // compileOnly("com.android.tools.build:gradle:8.2.0")
}
kotlin {
    jvmToolchain(17)
}
#### 2. CodeStatsExtension.kt（配置类）
package com.yourapp.gradle
abstract class CodeStatsExtension {
    // 配置参数：包含的文件模式
    abstract val include: ListProperty<String>
    // 配置参数：排除的文件模式
    abstract val exclude: ListProperty<String>
    // 配置参数：报告输出路径
    abstract val reportFile: RegularFileProperty
    init {
        // 默认值
        include.convention(listOf("**/*.kt", "**/*.java"))
        exclude.convention(listOf("**/build/**"))
        reportFile.convention(
            project.layout.buildDirectory.file("code-stats/report.txt")
        )
    }
}
#### 3. CodeStatsTask.kt（自定义 Task）
package com.yourapp.gradle
import org.gradle.api.DefaultTask
import org.gradle.api.file.RegularFileProperty
import org.gradle.api.provider.ListProperty
import org.gradle.api.tasks.*
import java.io.File
abstract class CodeStatsTask : DefaultTask() {
    // 输入：包含的文件模式（用于增量构建）
    @get:Input
    abstract val include: ListProperty<String>
    // 输入：排除的文件模式
    @get:Input
    abstract val exclude: ListProperty<String>
    // 输出：报告文件（用于增量构建）
    @get:OutputFile
    abstract val reportFile: RegularFileProperty
    @TaskAction
    fun generateReport() {
        val projectDir = project.projectDir
        val includePatterns = include.get()
        val excludePatterns = exclude.get()
        var totalLines = 0
        var totalFiles = 0
        val fileStats = mutableListOf<Pair<String, Int>>()
        // 遍历文件
        projectDir.walkTopDown()
            .filter { it.isFile }
            .filter { file ->
                includePatterns.any { pattern -> file.toRelativeString(projectDir).matchesGlob(pattern) }
            }
            .filterNot { file ->
                excludePatterns.any { pattern -> file.toRelativeString(projectDir).matchesGlob(pattern) }
            }
            .forEach { file ->
                val lines = file.readLines().size
                totalLines += lines
                totalFiles++
                fileStats.add(file.toRelativeString(projectDir) to lines)
            }
        // 生成报告
        val reportContent = buildString {
            appendLine("=== 代码统计报告 ===")
            appendLine("项目: ${project.name}")
            appendLine("统计时间: ${java.time.LocalDateTime.now()}")
            appendLine()
            appendLine("总文件数: $totalFiles")
            appendLine("总行数: $totalLines")
            appendLine()
            appendLine("文件详情:")
            fileStats.sortedByDescending { it.second }.take(10).forEach { (path, lines) ->
                appendLine("  $path: $lines 行")
            }
        }
        // 写入报告
        val outputFile = reportFile.get().asFile
        outputFile.parentFile.mkdirs()
        outputFile.writeText(reportContent)
        // 输出到控制台
        logger.lifecycle(reportContent)
    }
    // 辅助函数：简单的 Glob 匹配
    private fun String.matchesGlob(pattern: String): Boolean {
        val regex = pattern
            .replace(".", "\\.")
            .replace("*", ".*")
            .replace("?", ".")
            .toRegex()
        return regex.matches(this)
    }
}
#### 4. CodeStatsPlugin.kt（插件主类）
package com.yourapp.gradle
import org.gradle.api.Plugin
import org.gradle.api.Project
class CodeStatsPlugin : Plugin<Project> {
    override fun apply(project: Project) {
        // 1. 创建 Extension，允许用户配置
        val extension = project.extensions.create(
            "codeStats",
            CodeStatsExtension::class.java,
        )
        // 2. 注册 Task
        val codeStatsTask = project.tasks.register(
            "codeStats",
            CodeStatsTask::class.java,
        ) { task ->
            task.group = "verification"
            task.description = "统计项目代码行数"
            // 从 Extension 配置 Task
            task.include.set(extension.include)
            task.exclude.set(extension.exclude)
            task.reportFile.set(extension.reportFile)
        }
        // 3. 可选：将 Task 绑定到构建生命周期（如 check 任务依赖它）
        // project.tasks.named("check") {
        //     it.dependsOn(codeStatsTask)
        // }
        // 4. 若需要 Android 变体集成：
        // project.plugins.withId("com.android.application") {
        //     val androidExtension = project.extensions.getByType(AppExtension::class.java)
        //     androidExtension.applicationVariants.all { variant ->
        //         // 为每个变体创建 Task
        //         project.tasks.register(
        //             "codeStats${variant.name.capitalize()}",
        //             CodeStatsTask::class.java,
        //         ) { task ->
        //             task.description = "统计 ${variant.name} 变体的代码行数"
        //             // 配置变体特定的输入/输出
        //         }
        //     }
        // }
    }
}
#### 5. 在 App 模块中使用（app/build.gradle.kts）
plugins {
    id("com.android.application")
    id("kotlin-android")
    // 应用插件（buildSrc 方式无需 ID，直接 apply）
}
// 配置插件
codeStats {
    include.set(listOf("**/*.kt", "**/*.java", "**/*.xml"))
    exclude.set(listOf("**/build/**", "**/test/**"))
    reportFile.set(layout.buildDirectory.file("custom-reports/code-stats.txt"))
}
#### 6. 运行 Task
./gradlew codeStats
# 输出：build/code-stats/report.txt
## Gotchas
1. **buildSrc vs 独立模块**：
   - buildSrc：适合项目内使用，无需发布，自动应用到所有模块
   - 独立模块：适合跨项目共享，需发布到 Maven 仓库
2. **Gradle 版本兼容性**：使用 compileOnly 依赖 AGP，避免强制用户使用特定版本
3. **增量构建至关重要**：为 Task 添加 @Input/@OutputFile/@OutputDirectory，避免每次都重新执行
4. **使用 Provider API**：避免在配置阶段（apply 方法中）直接访问文件，使用 Provider/Property 延迟到执行阶段
5. **Android 变体 API 变化**：AGP 7.0+ 变体 API 变化较大，注意版本适配（使用 androidComponents.onVariants 替代旧 API）
6. **插件 ID 命名**：若发布独立模块，插件 ID 应使用反向域名（如 com.yourapp.gradle.code-stats）
7. **测试插件**：使用 Gradle TestKit 编写插件的单元测试和集成测试
```

## 三、Hooks（钩子）与MCP（模型上下文协议）集成

### 3.1、如何在Android构建前（Pre-build）通过Hook自动检查代码规范（Lint/Detekt）？

核心设计思路：利用PreToolUse Hook拦截构建命令（如/build-debug、./gradlew assembleDebug），在执行前先运行Lint/Detekt检查，若发现Error级别问题则阻止构建，确保代码质量，落地步骤如下。

步骤一：Hook目录结构

```bash
.claude/hooks/
├── pre-build-lint/
│   ├── hook.json          # Hook 定义文件
│   └── run-check.sh       # 检查脚本
└── shared/
    └── utils.sh           # 通用工具函数
```

步骤二：hook.json定义

```json
{
  "name": "pre-build-lint",
  "description": "构建前自动运行 Lint/Detekt 检查",
  "event": "PreToolUse",
  "trigger": {
    "type": "command",
    "pattern": "(./gradlew.*assemble|/build-debug|/build-release)"
  },
  "handler": {
    "type": "script",
    "path": "run-check.sh"
  },
  "failure_behavior": "block",  // 检查失败时阻止操作
  "enabled": true
}
```

步骤三：run-check.sh检查脚本

```bash
#!/bin/bash
set -e
# 加载通用工具
source "$(dirname "$0")/../shared/utils.sh"
echo "🔍 预构建检查：运行 Lint/Detekt..."
# 1. 运行 Detekt（Kotlin 静态检查）
if ./gradlew detekt --no-daemon; then
    echo "✅ Detekt 检查通过"
else
    echo "❌ Detekt 发现问题，请查看：app/build/reports/detekt/detekt.html"
    exit 1  # 非零退出码阻止构建
fi
# 2. 运行 Android Lint（仅检查 Error 级别）
if ./gradlew lintDebug --no-daemon -Pandroid.lint.errorLevel=error; then
    echo "✅ Android Lint 检查通过"
else
    echo "❌ Android Lint 发现 Error 级别问题，请查看：app/build/reports/lint-results-debug.html"
    exit 1
fi
# 3. 可选：快速格式化（ktlintFormat）
echo "🔧 自动格式化 Kotlin 代码..."
./gradlew ktlintFormat --no-daemon || true  # 格式化失败不阻止构建
# 检查是否有格式化后的变更
if git status --porcelain | grep -q ".kt"; then
    echo "⚠  已自动格式化部分 Kotlin 文件，请审查后提交"
fi
echo "🎉 预构建检查全部通过，开始构建..."
exit 0  # 零退出码允许继续
```

步骤四：shared/utils.sh通用工具

```bash
#!/bin/bash
# 颜色输出
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color
log_info() {
    echo -e "${GREEN}[INFO]${NC} $1"
}
log_warn() {
    echo -e "${YELLOW}[WARN]${NC} $1"
}
log_error() {
    echo -e "${RED}[ERROR]${NC} $1"
}
步骤五：在settings.json中启用Hook
{
  "hooks": {
    "enabled": ["pre-build-lint"],
    "paths": [".claude/hooks/"]
  }
}
### Gotchas
1. **不要在 Hook 中运行耗时过长的任务**：预构建检查应控制在 1 分钟内，否则影响开发效率
2. **区分 Error/Warning**：仅 Error 级别问题阻止构建，Warning 仅提示
3. **Gradle 守护进程**：使用 --no-daemon 避免守护进程状态干扰
4. **增量检查**：可优化为仅检查变更文件（结合 git diff）
```

### 3.2、如何在Android构建后（Post-build）通过Hook自动安装APK到连接设备？

核心设计思路：利用PostToolUse Hook监听构建成功事件，自动提取APK路径，检查设备连接状态，执行adb install，并可选启动应用，落地步骤如下。

步骤一：Hook目录结构

```bash
.claude/hooks/
├── post-build-install/
│   ├── hook.json
│   └── install-apk.sh
└── pre-build-lint/  # 复用之前的
```

步骤二：hook.json定义

```json
{
  "name": "post-build-install",
  "description": "构建成功后自动安装 APK 到设备",
  "event": "PostToolUse",
  "trigger": {
    "type": "command_success",
    "pattern": "(./gradlew.*assembleDebug|/build-debug)"
  },
  "handler": {
    "type": "script",
    "path": "install-apk.sh"
  },
  "failure_behavior": "warn",  // 安装失败仅警告，不影响构建结果
  "enabled": true
}
```

步骤三：install-apk.sh安装脚本

```bash
#!/bin/bash
source "$(dirname "$0")/../shared/utils.sh"
echo "📦 构建成功，准备安装 APK..."
# 1. 查找最新的 Debug APK
APK_PATH=$(find app/build/outputs/apk/debug -name "*.apk" -type f -print0 | xargs -0 ls -t | head -1)
if [ -z "$APK_PATH" ]; then
    log_error "未找到 APK 文件"
    exit 1
fi
log_info "找到 APK: $APK_PATH"
# 2. 检查设备连接
DEVICE_COUNT=$(adb devices | grep -v "List of devices" | grep -v "^$" | wc -l)
if [ "$DEVICE_COUNT" -eq 0 ]; then
    log_warn "未连接任何 Android 设备，跳过安装"
    exit 0
fi
if [ "$DEVICE_COUNT" -gt 1 ]; then
    log_warn "连接了多个设备，请选择："
    adb devices
    exit 0
fi
# 3. 安装 APK
log_info "正在安装 APK 到设备..."
if adb install -r "$APK_PATH"; then
    log_info "✅ APK 安装成功"

    # 4. 可选：询问是否启动应用
    read -p "是否启动应用？(y/n) " -n 1 -r
    echo
    if [[ $REPLY =~ ^[Yy]$ ]]; then
        # 从 AndroidManifest.xml 读取启动 Activity
        PACKAGE_NAME=$(./gradlew -q printPackageName)  # 需自定义 Task
        LAUNCH_ACTIVITY=$(adb shell cmd package resolve-activity -c android.intent.category.LAUNCHER "$PACKAGE_NAME" | grep -A 1 "Activity" | tail -1 | awk '{print $2}')

        if [ -n "$LAUNCH_ACTIVITY" ]; then
            adb shell am start -n "$PACKAGE_NAME/$LAUNCH_ACTIVITY"
            log_info "🚀 应用已启动"
        fi
    fi
else
    log_error "❌ APK 安装失败"
    log_info "尝试卸载旧版本后重试..."
    adb uninstall "$(./gradlew -q printPackageName)" || true
    adb install -r "$APK_PATH"
fi
exit 0
```

步骤四：在app/build.gradle.kts中添加辅助Task（可选）

```markdown
// 用于 Hook 读取包名
tasks.register("printPackageName") {
    doLast {
        println(android.defaultConfig.applicationId)
    }
}
### Gotchas
1. **APK 路径变化**：多 flavor 项目需根据构建变体调整查找路径
2. **多设备处理**：连接多个设备时应提示选择，或使用 -s <serial> 指定
3. **安装失败重试**：签名冲突时先卸载旧版本
4. **权限提示**：首次安装后启动应用可能需要权限，Hook 无法自动处理
```

### 3.3、如何配置MCP Server以连接ADB并执行设备命令（如截图、Logcat抓取）？

核心设计思路：通过MCP（Model Context Protocol）连接ADB，将设备操作（截图、Logcat、安装、Shell命令）封装为Claude Code可调用的工具，实现“自然语言 → ADB命令”的自动化，落地步骤如下。

步骤一：选择/开发ADB MCP Server

推荐使用社区成熟的MCP Server，或基于Python快速开发：

社区方案：mcp-adb（若存在）或 mcp-android

自定义开发：使用@modelcontextprotocol/sdk或Python mcp库

步骤二：自定义ADB MCP Server（Python 示例）

创建mcp-servers/adb-mcp-server/：

```swift
mcp-servers/adb-mcp-server/
├── package.json
├── src/
│   └── index.ts
└── README.md
```

src/index.ts（TypeScript 示例）：

```php
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";
import { execSync, spawn } from "child_process";
import fs from "fs";
import path from "path";
const server = new Server(
  { name: "adb-mcp-server", version: "1.0.0" },
  { capabilities: { tools: {} } }
);
// 1. 列出可用工具
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: "adb_screenshot",
      description: "截取 Android 设备屏幕并保存到本地",
      inputSchema: {
        type: "object",
        properties: {
          filename: { type: "string", description: "保存文件名（可选）" },
        },
      },
    },
    {
      name: "adb_logcat",
      description: "抓取 Logcat 日志",
      inputSchema: {
        type: "object",
        properties: {
          tag: { type: "string", description: "过滤标签（如 'AndroidRuntime'）" },
          level: { type: "string", enum: ["V", "D", "I", "W", "E"], description: "日志级别" },
          lines: { type: "number", description: "获取行数（默认 1000）" },
        },
      },
    },
    {
      name: "adb_install_apk",
      description: "安装 APK 到设备",
      inputSchema: {
        type: "object",
        properties: {
          apk_path: { type: "string", description: "APK 文件路径" },
        },
        required: ["apk_path"],
      },
    },
    {
      name: "adb_shell",
      description: "执行 ADB Shell 命令",
      inputSchema: {
        type: "object",
        properties: {
          command: { type: "string", description: "Shell 命令（如 'dumpsys meminfo'）" },
        },
        required: ["command"],
      },
    },
  ],
}));
// 2. 处理工具调用
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;
  try {
    switch (name) {
      case "adb_screenshot": {
        const filename = args?.filename || screenshot-${Date.now()}.png;
        const localPath = path.join(process.cwd(), filename);

        execSync(adb shell screencap -p /sdcard/screenshot.png);
        execSync(adb pull /sdcard/screenshot.png ${localPath});
        execSync(adb shell rm /sdcard/screenshot.png);

        return {
          content: [
            { type: "text", text: ✅ 截图已保存: ${localPath} },
            { type: "image", data: fs.readFileSync(localPath, "base64"), mimeType: "image/png" },
          ],
        };
      }
      case "adb_logcat": {
        const tag = args?.tag || "";
        const level = args?.level || "V";
        const lines = args?.lines || 1000;

        let cmd = adb logcat -d -t ${lines} *:${level};
        if (tag) cmd +=  | grep ${tag};

        const output = execSync(cmd, { encoding: "utf-8" });
        const logFile = path.join(process.cwd(), logcat-${Date.now()}.txt);
        fs.writeFileSync(logFile, output);

        return {
          content: [
            { type: "text", text: 📋 Logcat 已保存: ${logFile}\n\n前 500 字符:\n${output.slice(0, 500)}... },
          ],
        };
      }
      case "adb_install_apk": {
        const apkPath = args?.apk_path as string;
        if (!fs.existsSync(apkPath)) throw new Error(APK 不存在: ${apkPath});

        execSync(adb install -r ${apkPath});
        return { content: [{ type: "text", text: "✅ APK 安装成功" }] };
      }
      case "adb_shell": {
        const command = args?.command as string;
        const output = execSync(adb shell "${command}", { encoding: "utf-8" });
        return { content: [{ type: "text", text: $ adb shell ${command}\n\n${output} }] };
      }
      default:
        throw new Error(未知工具: ${name});
    }
  } catch (error) {
    return {
      content: [{ type: "text", text: ❌ 错误: ${(error as Error).message} }],
      isError: true,
    };
  }
});
// 启动服务器
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("ADB MCP Server 已启动");
}
main().catch((error) => {
  console.error("服务器启动失败:", error);
  process.exit(1);
});
```

步骤三：在settings.json中配置MCP Server

```css
{
  "mcpServers": {
    "adb": {
      "command": "node",
      "args": ["mcp-servers/adb-mcp-server/dist/index.js"],
      "env": {
        "PATH": "/usr/local/bin:/usr/bin:/bin"
      }
    }
  }
}
```

步骤四：使用示例（自然语言调用）

在Claude Code会话中：

```javascript
> “帮我截取设备屏幕，然后抓取最近 500 行 Error 级别的 Logcat”
```

Claude Code会自动调用adb\_screenshot和adb\_logcat工具，返回截图和日志。

```markdown
### Gotchas
1. **ADB 路径**：确保 MCP Server 能访问到 adb（配置 PATH 或使用绝对路径）
2. **权限隔离**：MCP Server 运行在独立进程，需注意文件系统权限
3. **图片传输**：截图通过 base64 传输，避免过大图片（可压缩）
4. **日志过滤**：Logcat 数据量大，建议默认限制行数
```

### 3.4、如何通过MCP集成Android Studio的项目结构解析能力？

核心设计思路：开发Android Studio Project MCP Server，利用Android Studio的命令行工具（如studio）或直接解析项目文件（build.gradle.kts、AndroidManifest.xml、settings.gradle），将项目结构（模块、依赖、组件、资源）暴露给Claude Code，落地步骤如下。

步骤一：MCP Server目录结构

```swift
mcp-servers/android-studio-mcp/
├── src/
│   ├── index.ts
│   ├── parsers/
│   │   ├── GradleParser.ts
│   │   ├── ManifestParser.ts
│   │   └── ResourceParser.ts
│   └── models/
│       └── ProjectStructure.ts
└── package.json
```

步骤二：GradleParser.ts（解析Gradle配置）

```php
import * as fs from "fs";
import * as path from "path";
export interface ModuleInfo {
  name: string;
  path: string;
  type: "app" | "library" | "plugin";
  dependencies: string[];
  buildTypes: string[];
  flavors: string[];
}
export class GradleParser {
  static parse(rootDir: string): ModuleInfo[] {
    const modules: ModuleInfo[] = [];
    const settingsGradle = path.join(rootDir, "settings.gradle.kts");

    if (!fs.existsSync(settingsGradle)) return modules;
    // 1. 读取 settings.gradle.kts 获取模块列表
    const settingsContent = fs.readFileSync(settingsGradle, "utf-8");
    const moduleMatches = settingsContent.matchAll(/include\(":(.*?)"\)/g);

    for (const match of moduleMatches) {
      const moduleName = match[1];
      const modulePath = path.join(rootDir, moduleName.replace(":", "/"));
      const buildGradle = path.join(modulePath, "build.gradle.kts");

      if (fs.existsSync(buildGradle)) {
        const buildContent = fs.readFileSync(buildGradle, "utf-8");
        const type = buildContent.includes("com.android.application")
          ? "app"
          : buildContent.includes("com.android.library")
          ? "library"
          : buildContent.includes("java-gradle-plugin")
          ? "plugin"
          : "unknown";

        // 2. 解析依赖
        const depMatches = buildContent.matchAll(/implementation\("(.*?)"\)/g);
        const dependencies = Array.from(depMatches).map((m) => m[1]);

        // 3. 解析 buildTypes/flavors
        const buildTypes = ["debug", "release"]; // 简化
        const flavors: string[] = [];

        modules.push({
          name: moduleName,
          path: modulePath,
          type,
          dependencies,
          buildTypes,
          flavors,
        });
      }
    }

    return modules;
  }
}
```

步骤三：ManifestParser.ts（解析 AndroidManifest）

```typescript
import * as fs from "fs";
import * as path from "path";
import { parseStringPromise } from "xml2js";
export interface ManifestInfo {
  packageName: string;
  versionName: string;
  versionCode: number;
  activities: string[];
  services: string[];
  receivers: string[];
  permissions: string[];
}
export class ManifestParser {
  static async parse(modulePath: string): Promise<ManifestInfo | null> {
    const manifestPath = path.join(modulePath, "src/main/AndroidManifest.xml");
    if (!fs.existsSync(manifestPath)) return null;
    const xml = fs.readFileSync(manifestPath, "utf-8");
    const result = await parseStringPromise(xml);
    const manifest = result.manifest;
    return {
      packageName: manifest.$.package,
      versionName: manifest.$.versionName || "unknown",
      versionCode: parseInt(manifest.$.versionCode || "0"),
      activities: manifest.application?.[0]?.activity?.map((a: any) => a.$.name) || [],
      services: manifest.application?.[0]?.service?.map((s: any) => s.$.name) || [],
      receivers: manifest.application?.[0]?.receiver?.map((r: any) => r.$.name) || [],
      permissions: manifest["uses-permission"]?.map((p: any) => p.$.name) || [],
    };
  }
}
```

步骤四：MCP Server工具定义（index.ts片段）

```css
// 在 ListTools 中添加
{
  name: "android_parse_project",
  description: "解析 Android 项目结构（模块、依赖、组件）",
  inputSchema: {
    type: "object",
    properties: {
      root_dir: { type: "string", description: "项目根目录（可选，默认当前目录）" },
    },
  },
},
{
  name: "android_list_resources",
  description: "列出模块的资源文件（布局、字符串、 drawable）",
  inputSchema: {
    type: "object",
    properties: {
      module: { type: "string", description: "模块名（如 'app'）" },
      type: { type: "string", enum: ["layout", "string", "drawable", "all"], description: "资源类型" },
    },
    required: ["module"],
  },
}
```

步骤五：使用示例

```shell
> “解析当前项目结构，列出所有模块及其依赖，然后列出 app 模块的所有 Activity”
```

Claude Code会调用android\_parse\_project和android\_list\_activities工具，返回结构化的项目信息。

```markdown
### Gotchas
1. **Gradle DSL 兼容性**：同时支持 build.gradle（Groovy）和 build.gradle.kts（Kotlin）
2. **性能优化**：大项目解析耗时，可缓存结果
3. **Android Studio 集成**：可调用 studio --project <path> 打开特定文件
4. **版本适配**：AGP 版本变化可能导致解析失败
```

### 3.5、如何利用Hook拦截危险操作（如删除关键资源文件、修改生产环境配置）？

核心设计思路：利用PreToolUse Hook拦截文件编辑/删除操作，检查目标路径是否匹配“危险文件”模式（如res/values/strings.xml、build.gradle.kts中的release配置、google-services.json），若匹配则要求用户二次确认或直接阻止，落地步骤如下。

步骤一：Hook目录结构

```bash
.claude/hooks/
├── dangerous-operation-guard/
│   ├── hook.json
│   ├── check-operation.sh
│   └── dangerous-patterns.txt  # 危险文件模式列表
└── shared/
```

步骤二：dangerous-patterns.txt（危险模式配置）

```bash
# 关键资源文件
res/values/strings.xml
res/values/colors.xml
res/values/themes.xml
res/layout/activity_*.xml
# 生产环境配置
app/build.gradle.kts
build.gradle.kts
gradle.properties
google-services.json
local.properties
# 签名配置
keystore.properties
*.jks
*.keystore
# CI/CD 配置
.github/workflows/*.yml
.gitlab-ci.yml
# 项目核心配置
CLAUDE.md
.claude/settings.json
.claude/agents/*.md
```

步骤三：hook.json定义

```json
{
  "name": "dangerous-operation-guard",
  "description": "拦截危险文件的修改/删除操作",
  "event": "PreToolUse",
  "trigger": {
    "type": "tool",
    "tools": ["edit_file", "delete_file", "write_file"]
  },
  "handler": {
    "type": "script",
    "path": "check-operation.sh"
  },
  "failure_behavior": "block",
  "enabled": true
}
```

步骤四：check-operation.sh检查脚本

```bash
#!/bin/bash
source "$(dirname "$0")/../shared/utils.sh"
# 读取危险模式列表
DANGEROUS_PATTERNS=$(cat "$(dirname "$0")/dangerous-patterns.txt" | grep -v "^#" | grep -v "^$")
# 从 Hook 上下文中获取操作信息
# Claude Code Hook 会通过环境变量传递信息：
# - HOOK_TOOL_NAME: 工具名（edit_file/delete_file/write_file）
# - HOOK_TOOL_ARGS: JSON 格式的工具参数
FILE_PATH=$(echo "$HOOK_TOOL_ARGS" | jq -r '.path // .file // empty')
if [ -z "$FILE_PATH" ]; then
    log_warn "无法获取文件路径，跳过检查"
    exit 0
fi
log_info "检查操作: $HOOK_TOOL_NAME on $FILE_PATH"
# 1. 检查是否匹配危险模式
IS_DANGEROUS=0
while IFS= read -r pattern; do
    if echo "$FILE_PATH" | grep -qE "^$pattern$"; then
        IS_DANGEROUS=1
        break
    fi
done <<< "$DANGEROUS_PATTERNS"
if [ "$IS_DANGEROUS" -eq 0 ]; then
    log_info "✅ 文件不在危险列表中，允许操作"
    exit 0
fi
# 2. 危险操作，要求确认
log_warn "⚠  检测到危险操作！"
log_warn "文件: $FILE_PATH"
log_warn "操作: $HOOK_TOOL_NAME"
echo
echo "----------------------------------------"
echo "此文件属于关键配置/资源，修改可能导致："
echo "  - 应用崩溃或功能异常"
echo "  - 生产环境问题"
echo "  - 签名丢失"
echo "----------------------------------------"
echo
# 3. 二次确认（仅在交互式会话中）
if [ -t 0 ]; then
    read -p "确认继续此操作？(输入 'YES' 确认，其他取消) " -r
    echo
    if [[ $REPLY == "YES" ]]; then
        log_info "✅ 用户确认，允许操作"
        exit 0
    else
        log_error "❌ 操作已取消"
        exit 1
    fi
else
    # 非交互式会话（如 CI），直接阻止
    log_error "❌ 非交互式会话，自动阻止危险操作"
    exit 1
fi
步骤五：增强版：结合Git检查（可选）
在脚本中添加Git状态检查，若文件未提交则更严格：
# 检查文件是否在 Git 中已提交
if git status --porcelain "$FILE_PATH" | grep -q "^M"; then
    log_warn "⚠  文件有未提交的变更，建议先提交"
fi
```

步骤六：在settings.json中启用

```markdown
{
  "hooks": {
    "enabled": ["dangerous-operation-guard", "pre-build-lint"],
    "paths": [".claude/hooks/"]
  }
}
### Gotchas
1. **模式匹配精度**：使用精确匹配或合理的通配符，避免误拦截
2. **交互式 vs 非交互式**：CI 环境中应直接阻止，避免挂起
3. **白名单机制**：可添加 safe-patterns.txt 排除特定文件
4. **审计日志**：记录所有危险操作（即使被允许），便于追溯
5. **性能影响**：Hook 应快速执行，避免影响正常操作
```

## 四、开发工作流与Git/PR集成

### 4.1、如何将Claude Code的Research-Plan-Execute-Review-Ship工作流应用到Android功能迭代？

核心设计思路：将Android功能迭代（如“添加深色模式”、“集成支付SDK”）拆解为Research（调研）→ Plan（规划）→ Execute（执行）→ Review（审查）→ Ship（发布）五个阶段，每个阶段结合Claude Code的Agents/Commands/Skills工具链，实现标准化、可追溯的开发流程，落地步骤如下。

步骤一：Research（调研）阶段

目标：明确需求、调研技术方案、评估风险。

Claude Code工具：

```sql
Subagent：android-research-agent（专注于技术调研）
MCP：android-studio-mcp（解析项目现有结构）、web-search-mcp（搜索最新技术方案）
```

示例流程：

```shell
> “帮我调研在 Android 项目中添加深色模式的最佳实践，需要支持 Android 10+，并评估对现有代码的影响。”
```

1、android-research-agent调用android-studio-mcp解析项目：

```bash
检查当前主题配置（res/values/themes.xml）
检查 targetSdkVersion（是否 ≥ 29）
列出现有颜色资源（colors.xml）
```

2、调用web-search-mcp搜索：

```
“Android深色模式最佳实践 2026”
“Jetpack Compose深色模式适配”
```

3、输出调研报告：

```
技术方案（Force Dark vs 自定义 Night Mode）
影响范围（需修改的文件、需测试的场景）
风险评估（如第三方 SDK 兼容性）
```

步骤二：Plan（规划）阶段

目标：拆分任务、制定里程碑、定义验收标准。

Claude Code工具：

```bash
Command：/plan-feature（生成任务清单）
Skill：android-task-splitting-skill（Android 任务拆分）
```

示例流程：

```shell
> “基于刚才的调研报告，为‘添加深色模式’生成详细的执行计划，包括任务拆分、优先级、验收标准。”
```

/plan-feature输出：

```markdown
# 深色模式功能执行计划
## 任务清单（按优先级）
1. **高优先级**
   - [ ] 创建 res/values-night/themes.xml
   - [ ] 定义深色模式颜色资源（colors-night.xml）
   - [ ] 在 Application 类中初始化 AppCompatDelegate.setDefaultNightMode()
   - [ ] 测试主页面深色模式显示
2. **中优先级**
   - [ ] 适配所有 Activity/Fragment
   - [ ] 添加“深色模式开关”到设置页面
   - [ ] 保存用户偏好到 SharedPreferences
3. **低优先级**
   - [ ] 适配第三方 SDK 页面（如广告页）
   - [ ] 添加深色模式过渡动画
## 验收标准
- Android 10+ 设备：系统深色模式开关联动应用
- Android 9- 设备：应用内开关可切换深色模式
- 所有页面无颜色冲突、文字清晰可读
- 无性能回归（启动时间、内存占用）
## 里程碑
- Day 1：完成核心适配（高优先级任务）
- Day 2：完成全页面适配 + 开关功能
- Day 3：测试 + 修复
```

步骤三：Execute（执行）阶段

目标：按计划实现功能、持续验证。

Claude Code工具：

```bash
Subagents：app-module-agent（UI适配）、settings-agent（开关功能）
Commands：/build-debug、/install-apk、/run-espresso
Skills：compose-component-skill（深色模式组件）、runtime-permission-skill（若需新权限）
Hooks：pre-build-lint（构建前检查）、post-build-install（自动安装）
```

示例流程：

1、调用app-module-agent执行高优先级任务：使用compose-component-skill生成深色模式适配的Theme组件，修改themes.xml和colors-night.xml

2、触发pre-build-lint Hook检查代码

3、调用/build-debug + post-build-install自动安装到设备

4、调用android-research-agent（复用）验证深色模式显示

5、若有问题，使用/rewind回滚误操作

步骤四：Review（审查）阶段

目标：代码审查、质量验证、多维度评估。

Claude Code工具：

```bash
Command：/code-review（多 Agent PR 分析）
Subagents：security-agent、performance-agent、compatibility-agent
MCP：adb-mcp（抓取性能数据）
```

示例流程：

```shell
> “对当前分支的‘深色模式’代码进行审查，重点检查性能影响和兼容性。”
```

/code-review触发多Agent分析：

```apache
Security Agent：检查是否添加了不必要的权限、网络请求变化
Performance Agent：调用adb-mcp抓取启动时间、内存占用，检查布局层级是否增加、Overdraw是否严重
Compatibility Agent：检查 minSdkVersion 兼容性，验证 Android 9/10/11/12/13 不同版本的表现
```

输出审查报告：

```markdown
# 代码审查报告：深色模式
✅ 通过项：
- 无新增权限，安全风险低
- 布局层级未增加，Overdraw 正常
⚠ 需改进项：
- 性能：启动时间增加 50ms（建议延迟加载非必要资源）
- 兼容性：Android 9 设备开关切换时偶发崩溃（需检查 SharedPreferences 线程安全）
❌ 阻塞项：
- 无
```

步骤五：Ship（发布）阶段

目标：合并代码、发布版本、监控线上表现。

Claude Code工具：

```bash
Commands：/bump-version、/generate-changelog、/release
Hooks：dangerous-operation-guard（保护发布配置）
MCP：git-mcp（合并分支、打 Tag）
```

示例流程：

1、调用/release minor触发完整发布流：/bump-version minor（升级版本号 1.2.0 → 1.3.0），/generate-changelog（生成变更日志），git-mcp合并到main分支、打Tag v1.3.0

2、触发CI/CD构建Release版本

3、发布到应用商店

4、后续：通过android-research-agent监控线上崩溃率（若集成BuglyMCP）

### 4.2、如何利用Git Worktrees管理Android项目的多分支并行开发？

核心设计思路：利用Git Worktrees为每个功能/模块创建独立的工作目录，结合Agent Teams为每个Worktree分配专属Subagent，实现“分支隔离、并行开发、互不干扰”，避免频繁切换分支导致的构建缓存失效和文件冲突，落地步骤如下。

步骤一：Git Worktrees目录结构设计

```powershell
android-project/          # 主仓库（main 分支）
├── .git/
├── app/
├── lib-network/
├── .claude/
│   ├── agents/
│   │   ├── app-feature-agent.md
│   │   ├── lib-feature-agent.md
│   │   └── sync-agent.md
│   └── teams/
│       └── parallel-dev-team.md
└── worktrees/             # Worktrees 目录（独立分支）
    ├── feature-dark-mode/ # 功能分支 1：深色模式
    │   ├── app/
    │   └── lib-network/
    ├── feature-payment/   # 功能分支 2：支付集成
    │   ├── app/
    │   └── lib-network/
    └── hotfix-crash/      # Hotfix 分支：紧急修复
        ├── app/
        └── lib-network/
```

步骤二：创建Git Worktrees

命令示例：

```bash
# 在主仓库目录下执行
git worktree add worktrees/feature-dark-mode -b feature/dark-mode
git worktree add worktrees/feature-payment -b feature/payment
git worktree add worktrees/hotfix-crash -b hotfix/crash
# 查看所有 Worktrees
git worktree list
# 输出：
# /path/to/android-project  1234567 [main]
# /path/to/android-project/worktrees/feature-dark-mode  89abcde [feature/dark-mode]
# /path/to/android-project/worktrees/feature-payment  0123456 [feature/payment]
```

步骤三：配置Agent Teams并行开发

.claude/teams/parallel-dev-team.md：

```markdown
# Android 并行开发 Agent 团队
## 团队成员与 Worktree 映射
1. **Dark Mode Agent**（app-feature-agent）
   - 工作目录：worktrees/feature-dark-mode/
   - 职责：深色模式 UI 适配、主题配置
   - 依赖：无（独立开发）
2. **Payment Agent**（app-feature-agent）
   - 工作目录：worktrees/feature-payment/
   - 职责：集成支付 SDK、支付流程
   - 依赖：需修改 lib-network（添加支付 API）
3. **Hotfix Agent**（hotfix-agent）
   - 工作目录：worktrees/hotfix-crash/
   - 职责：修复启动崩溃、高优先级 Bug
   - 优先级：最高（打断其他开发）
4. **Sync Agent**（sync-agent）
   - 工作目录：主仓库
   - 职责：定期同步 main 分支到各功能分支、解决合并冲突
## 协作规则
1. **每日同步**：
   - Sync Agent 每天早上执行：
     bash
     # 同步 main 到 feature-dark-mode
     cd worktrees/feature-dark-mode
     git fetch origin
     git rebase origin/main

2. **依赖变更通知**：
   - 若 Payment Agent 修改了 lib-network，需通知 Sync Agent 同步到其他分支
3. **Hotfix 优先**：
   - Hotfix 完成后，立即合并到 main，并通知所有功能分支 rebase
## 启动方式（Tmux 分屏）
tmux new-session -d -s android-parallel
tmux split-window -h -t android-parallel
tmux split-window -v -t android-parallel:0.1
# 窗口 0：Dark Mode Agent
tmux send-keys -t android-parallel:0.0 "cd worktrees/feature-dark-mode && claude --agent app-feature-agent" C-m
# 窗口 1：Payment Agent
tmux send-keys -t android-parallel:0.1 "cd worktrees/feature-payment && claude --agent app-feature-agent" C-m
# 窗口 2：Hotfix Agent
tmux send-keys -t android-parallel:0.2 "cd worktrees/hotfix-crash && claude --agent hotfix-agent" C-m
tmux attach-session -t android-parallel
```

步骤四：Android项目特定优化

Gradle缓存共享：在gradle.properties中配置共享缓存目录，避免每个Worktree重复构建。

```ini
org.gradle.caching=true
org.gradle.cache.dir=/path/to/shared/gradle-cache
```

Build目录隔离：在local.properties中为每个Worktree指定独立的build目录（可选，避免冲突）。

\# worktrees/feature-dark-mode/local.properties

```ini
build.dir=build-dark-mode
```

ADB设备分配：若有多个设备，为每个Agent分配专属设备。

\# Dark Mode Agent 使用模拟器-5554

```javascript
export ANDROID_SERIAL=emulator-5554
claude --agent app-feature-agent
```

### 4.3、如何配置/code-review功能以针对Android PR进行多Agent分析（安全性、性能、兼容性）？

核心设计思路：利用Claude Code的/code-review功能，配置三个专门的Subagent（Security Agent、Performance Agent、Compatibility Agent），从不同维度分析Android PR，结合MCP工具（ADB、Lint、Detekt）自动收集数据，输出结构化的审查报告，落地步骤如下。

步骤一：创建多Agent审查配置

目录结构：

```bash
.claude/
├── agents/
│   ├── pr-security-agent.md      # 安全性审查
│   ├── pr-performance-agent.md   # 性能审查
│   ├── pr-compatibility-agent.md # 兼容性审查
│   └── pr-summary-agent.md       # 汇总报告
└── commands/
    └── code-review-android.md    # 自定义 /code-review-android 命令
```

步骤二：PR Security Agent（安全性审查）

.claude/agents/pr-security-agent.md：

```markdown
# Android PR 安全性审查 Agent
description: "审查 Android PR 的安全性问题：权限、网络、数据存储、加密"
context: fork
model: claude-3-opus
## 审查维度
1. **权限变更**：
   - 检查 AndroidManifest.xml 是否新增权限
   - 若新增 READ_EXTERNAL_STORAGE、CAMERA 等敏感权限，要求说明用途
   - 检查是否使用 signature 级别的 protectionLevel
2. **网络安全**：
   - 检查 network_security_config.xml：
     - 是否允许明文流量（cleartextTrafficPermitted="true"）
     - 是否使用 TLS 1.2+
   - 检查 OkHttp 配置：是否忽略 SSL 证书错误
3. **数据存储**：
   - 检查 SharedPreferences 是否使用 MODE_PRIVATE
   - 检查敏感数据（Token、密码）是否加密存储（EncryptedSharedPreferences）
   - 检查 Logcat 是否打印敏感信息（如 Log.d("token", token)）
4. **加密**：
   - 检查加密算法是否使用 AES-256、RSA-2048+
   - 检查是否硬编码加密密钥
## 工具调用
- **MCP**：android-studio-mcp（解析 Manifest、网络配置）
- **Command**：./gradlew lintDebug --check Security
## 输出格式
markdown
## 安全性审查结果
✅ 安全项：
- 无新增敏感权限
- 网络配置仅允许 TLS 1.3
⚠ 警告项：
- Logcat 中发现打印 Token 的代码（LoginActivity.kt:45）
❌ 高危项：
- 无
```

步骤三：PR Performance Agent（性能审查）

.claude/agents/pr-performance-agent.md：

```markdown
# Android PR 性能审查 Agent
description: "审查 Android PR 的性能影响：启动时间、内存、布局、ANR 风险"
context: fork
model: claude-3-sonnet
## 审查维度
1. **启动时间**：
   - 调用 adb-mcp 测量启动时间（am start -W）
   - 与 main 分支对比，若增加 > 100ms 需优化
2. **内存**：
   - 调用 adb-mcp 抓取内存快照（dumpsys meminfo）
   - 检查 Java 堆、Native 堆占用变化
   - 检查是否新增内存泄漏（LeakCanary 报告）
3. **布局性能**：
   - 运行 ./gradlew lintDebug --check Overdraw,UnusedResources
   - 检查布局层级是否增加（目标 ≤ 10 层）
   - 检查 Overdraw 是否严重（目标 ≤ 2x）
4. **ANR 风险**：
   - 检查主线程是否新增网络/数据库操作
   - 检查是否使用 StrictMode 检测主线程违规
## 工具调用
- **MCP**：adb-mcp（启动时间、内存）
- **Command**：./gradlew lintDebug --check Performance
## 输出格式
markdown
## 性能审查结果
✅ 性能项：
- 启动时间与 main 分支持平（+20ms）
- 布局层级未增加
⚠ 警告项：
- 内存占用增加 5MB（建议优化图片资源）
❌ 阻塞项：
- 主线程发现数据库操作（MainActivity.kt:120），需移至 IO 线程
```

步骤四：PR Compatibility Agent（兼容性审查）

.claude/agents/pr-compatibility-agent.md：

```markdown
# Android PR 兼容性审查 Agent
description: "审查 Android PR 的版本兼容性、设备兼容性、第三方 SDK 兼容性"
context: fork
model: claude-3-sonnet
## 审查维度
1. **Android 版本兼容性**：
   - 检查 minSdkVersion、targetSdkVersion 变化
   - 检查是否使用了高于 minSdkVersion 的 API（需使用 @RequiresApi 或版本判断）
   - 验证 API 21/23/29/33 等关键版本的兼容性
2. **设备兼容性**：
   - 检查是否使用了特定厂商的 API（如小米、华为推送）
   - 检查是否正确处理刘海屏、折叠屏
3. **第三方 SDK 兼容性**：
   - 检查新增依赖的 SDK 版本（如 Retrofit、Glide）
   - 检查是否与现有 SDK 冲突（如 support 库 vs AndroidX）
4. **资源兼容性**：
   - 检查是否缺失 -ldpi/-mdpi/-hdpi 等限定符的资源
   - 检查字符串资源是否正确国际化
## 工具调用
- **MCP**：android-studio-mcp（解析 build.gradle、SDK 版本）
- **Command**：./gradlew lintDebug --check Compatibility
## 输出格式
markdown
## 兼容性审查结果
✅ 兼容项：
- 无新增高于 minSdkVersion 的 API
- 第三方 SDK 版本无冲突
⚠ 警告项：
- 折叠屏适配未测试（建议添加折叠屏测试用例）
❌ 阻塞项：
- 使用了 Android 13 的 POST_NOTIFICATIONS 权限，但未对 Android 12- 做降级处理
```

步骤五：自定义/code-review-android命令

.claude/commands/code-review-android.md：

```markdown
# /code-review-android — Android PR 多 Agent 审查
description: "触发安全性、性能、兼容性三个 Agent 进行 PR 审查，输出汇总报告"
## 执行步骤
1. **准备环境**：
   - 检查当前分支是否有未提交的变更（若有，提示先提交）
   - 与 main 分支对比，获取变更文件列表：
     bash
     git diff --name-only main...HEAD

2. **并行调用三个 Agent**：
   - 调用 pr-security-agent 审查安全性
   - 调用 pr-performance-agent 审查性能
   - 调用 pr-compatibility-agent 审查兼容性
3. **汇总报告**：
   - 调用 pr-summary-agent 合并三个 Agent 的输出
   - 给出“通过/需改进/阻塞”的最终结论
4. **后续建议**：
   - 若通过：提示可以创建 PR
   - 若需改进：列出修复优先级
   - 若阻塞：说明必须修复的问题
## 参数
- 可选参数：--skip-performance — 跳过性能审查（快速审查）
- 可选参数：--agent <name> — 仅运行指定 Agent
## 示例输出
markdown
# Android PR 审查汇总报告
## 变更文件
- app/src/main/AndroidManifest.xml
- app/src/main/kotlin/com/yourapp/LoginActivity.kt
- app/src/main/res/values-night/themes.xml
## 各维度审查结果
✅ 安全性：通过
⚠ 性能：需改进（内存+5MB）
❌ 兼容性：阻塞（通知权限未降级）
## 最终结论
❌ 审查未通过，需先修复兼容性阻塞项。
## 修复优先级
1. 高：修复 Android 12- 通知权限兼容性
2. 中：优化内存占用
3. 低：添加折叠屏测试用例
```

步骤六：在settings.json中启用

```json
{
  "commands": {
    "enabled": ["code-review-android"]
  },
  "agents": {
    "enabled": ["pr-security-agent", "pr-performance-agent", "pr-compatibility-agent", "pr-summary-agent"]
  }
}
```

### 4.4、如何在Android团队中共享和版本控制Agents/Commands/Skills？

核心设计思路：将.claude/目录完整纳入Git版本控制，通过“分支开发、Code Review、合并发布”的流程管理Agents/Commands/Skills的变更，结合CLAUDE.md定义团队规范，实现“共享、可追溯、可回滚”的团队协作，落地步骤如下。

步骤一：.claude目录的Git版本控制

目录结构（纳入 Git）：

```powershell
android-project/
├── .git/
├── .gitignore
├── .claude/                # 完整纳入 Git
│   ├── CLAUDE.md           # 团队规范（必纳入）
│   ├── agents/
│   │   ├── app-feature-agent.md
│   │   └── pr-security-agent.md
│   ├── commands/
│   │   ├── build-debug.md
│   │   └── code-review-android.md
│   ├── skills/
│   │   ├── compose-component-skill/
│   │   └── retrofit-network-skill/
│   ├── hooks/
│   │   ├── pre-build-lint/
│   │   └── dangerous-operation-guard/
│   ├── settings.json       # 基础配置（可纳入，敏感配置除外）
│   └── rules/              # 团队编码规则
│       ├── compose-coding-rules.md
│       └── git-commit-rules.md
├── app/
└── lib-network/
```

.gitignore配置（排除临时/敏感文件）：

```bash
# .claude 目录中排除的内容
.claude/memory/          # 个人记忆（不共享）
.claude/sessions/        # 会话缓存
.claude/secrets.json     # 敏感配置（API Key、密码）
.claude/local/           # 本地自定义配置
# 其他 Android 项目忽略项
build/
*.apk
*.jks
local.properties
```

步骤二：Agents/Commands/Skills的变更流程

分支开发 → Code Review → 合并发布：

2.1、创建功能分支

```javascript
git checkout -b feature/new-retrofit-skill
```

2.2、开发/修改Skill

修改 .claude/skills/retrofit-network-skill/SKILL.md，添加新的模板文件

2.3、提交变更

```sql
git add .claude/skills/retrofit-network-skill/
git commit -m "skill: 增强 Retrofit Skill，添加协程 Flow 支持"
```

2.4、创建PR

```diff
- 标题：[Skill] Retrofit Skill 增强
- 描述：新增 Flow 支持、更新 Moshi 版本
- 审查者：团队中熟悉 Retrofit 的成员
```

2.5、Code Review

```diff
- 审查 Skill 的 description（触发条件是否合理）
- 审查 Gotchas（是否覆盖常见失败点）
- 测试 Skill 是否正常工作
```

2.6、合并到main

Squash Merge合并，保持历史清晰，合并后团队成员git pull即可使用新Skill

步骤三：团队规范：CLAUDE.md

.claude/CLAUDE.md（纳入Git，团队共享）：

```markdown
# Android 团队 Claude Code 规范
## 目录结构约定
- agents/：按功能命名（如 pr-security-agent.md）
- commands/：全小写，用连字符分隔（如 build-debug.md）
- skills/：文件夹命名，包含 SKILL.md、examples/、templates/
- hooks/：按事件命名（如 pre-build-lint/）
## Agents 编写规范
1. 必须包含 description（触发条件，不是总结）
2. 必须包含 context: fork（隔离运行）
3. 必须指定 model（Opus 用于复杂任务，Sonnet 用于常规任务）
4. 必须包含 Gotchas 部分
## Commands 编写规范
1. 必须包含 description
2. 必须包含 执行步骤
3. 必须包含 参数 说明
4. 必须包含 示例输出
## Skills 编写规范
1. 必须是文件夹，包含 SKILL.md
2. description 是触发条件（如“当需要创建 Compose 组件时触发”）
3. 必须包含 Gotchas（记录至少 3 个常见失败点）
4. 推荐包含 examples/（至少 1 个示例）
5. 可嵌入 !command 动态注入上下文
## Git 提交信息规范
- 新增 Agent：agent: add <name> — 描述
- 修改 Agent：agent: update <name> — 描述
- 新增 Command：command: add <name> — 描述
- 修改 Command：command: update <name> — 描述
- 新增 Skill：skill: add <name> — 描述
- 修改 Skill：skill: update <name> — 描述
## 版本控制
- .claude/ 目录完整纳入 Git（除 memory/、secrets.json）
- 变更需通过 PR 审查，至少 1 人批准
- 每月发布一次“Agents/Commands/Skills 版本更新”，汇总变更
```

步骤四：敏感配置的处理

.claude/secrets.json（不纳入Git，团队成员单独配置）：

```json
{
  "mcpServers": {
    "bugly": {
      "apiKey": "YOUR_BUGLY_API_KEY"
    },
    "jira": {
      "token": "YOUR_JIRA_TOKEN"
    }
  }
}
```

.claude/secrets.json.example（纳入 Git，作为模板）：

```json
{
  "mcpServers": {
    "bugly": {
      "apiKey": "请填入你的 Bugly API Key"
    },
    "jira": {
      "token": "请填入你的 JIRA Token"
    }
  }
}
```

步骤五：团队培训与更新

新成员入职：

1、阅读.claude/CLAUDE.md

2、克隆项目后复制secrets.json.example为secrets.json并配置

3、运行/powerup 学习Claude Code功能

每周更新：团队同步会上分享本周新增/修改的Agents/Commands/Skills

版本标签：每季度为.claude/目录打一个Tag（如 claude-config-v1.0），便于回滚

### 4.5、如何利用/rewind功能在Android开发中回滚误操作？

核心设计思路：利用Claude Code的Git-based Checkpointing（自动检查点）和/rewind功能（或快捷键Esc Esc），在Android开发中快速回滚误操作（如误删文件、错误修改代码、错误运行命令），结合Git历史实现“细粒度回滚、可追溯、不丢失工作”，落地步骤如下。

步骤一：理解Checkpointing机制

Claude Code会在以下时机自动创建Git Checkpoint（轻量级提交，不影响正常Git历史）：

1、编辑文件后

2、运行命令后

3、调用工具后

4、手动触发（/checkpoint命令）

Checkpoint存储在Git的refs/notes/claude命名空间下，不会出现在git log中，但可通过/rewind访问。

步骤二：常见Android误操作场景与回滚方案

场景一：误删关键资源文件

误操作：

```shell
> “不小心删除了res/layout/activity_main.xml，怎么办？”
```

回滚步骤：

1、立即按Esc Esc或输入：/rewind

2、Claude Code会显示最近的Checkpoint列表：

最近的检查点：

2.1、2分钟前 — 编辑文件：app/src/main/kotlin/com/yourapp/MainActivity.kt

2.2、5分钟前 — 删除文件：res/layout/activity\_main.xml

2.3、10分钟前 — 运行命令：./gradlew build-debug

3、选择检查点2（删除文件之前）：

\> “回滚到检查点 2，恢复 activity\_main.xml”

4、Claude Code会：恢复res/layout/activity\_main.xml，保留其他文件的变更（如MainActivity.kt的修改）

5、验证文件已恢复，继续开发

场景二：错误修改代码导致编译失败

误操作：

```shell
> “修改了LoginViewModel.kt，结果构建失败，忘记改了什么，想回滚到10分钟前的状态，但保留刚才添加的strings.xml。”
```

回滚步骤：

1、输入：/rewind --keep strings.xml

2、选择检查点：

请选择回滚目标：

```css
[x] 保留app/src/main/res/values/strings.xml
[ ] 回滚app/src/main/kotlin/com/yourapp/LoginViewModel.kt到10分钟前
```

3、确认后，Claude Code会：

回滚LoginViewModel.kt到指定检查点，保留strings.xml的新增内容。

4、运行/build-debug验证构建通过

场景三：错误运行命令（如误删build目录）

误操作：

```shell
> “不小心运行了./gradlew clean，删除了build目录，需要重新构建很久，能回滚吗？”
```

回滚步骤：

1、输入：/rewind --command

2、选择“运行./gradlew clean”之前的检查点

3、Claude Code会：尝试恢复build/目录（若Checkpoint中包含）或提示：“build/目录未纳入Checkpoint，建议重新构建，但可以回滚其他文件变更”

4\. 若build/无法恢复，可回滚代码变更到之前的状态，然后重新构建

场景四：Skill生成的代码不符合预期，想撤销

误操作：

```shell
> “用 compose-component-skill 生成了一个组件，但代码有问题，想撤销这次生成。”
```

回滚步骤：

1、按Esc Esc

2、选择“调用Skill compose-component-skill”之前的检查点

3、Claude Code会：删除Skill生成的文件，恢复被修改的文件到之前的状态

4、重新调用Skill，修正参数后生成

三、高级回滚技巧

3.1、查看Checkpoint历史

输入/rewind --list查看所有可用的Checkpoint：

Checkpoint历史（最近20个）：

```apache
1、2026-04-20 14:30 — 编辑：MainActivity.kt
2、2026-04-20 14:25 — 调用 Skill：compose-component-skill
3、2026-04-20 14:20 — 运行 Command：/build-debug
4、2026-04-20 14:15 — 删除：activity_main.xml
```

3.2、回滚到特定时间点

输入/rewind --to "10 minutes ago" 回滚到10分钟前：

```shell
> “回滚到10分钟前，保留strings.xml和colors.xml的变更”
```

3.3、手动创建Checkpoint

在重要操作前（如重构、发布），手动创建Checkpoint：

```shell
> “创建一个检查点，备注：‘重构前的状态’”
```

3.4、结合Git回滚

若误操作已提交到Git，可结合Git回滚：

1、先用/rewind回滚Claude Code会话中的变更

2、再用Git回滚提交

```apache
git reset --soft HEAD~1
```

3.4、Gotchas（注意事项）

Checkpoint保留时间：默认保留7天，可在settings.json中配置：

```json
{
   "checkpointing": {
     "retentionDays": 14
   }
}
```

大文件不纳入Checkpoint：build/、\*.apk、\*.zip等大文件默认不纳入Checkpoint，回滚时无法恢复。

Git分支切换：切换Git分支后，Checkpoint历史会切换到对应分支。

回滚后可重做：回滚后若想恢复，可输入/redo撤销回滚。

多会话Checkpoint：每个Claude Code会话有独立的Checkpoint历史，/rewind仅影响当前会话。

## 五、调试与测试辅助

### 5.1、如何让Claude Code辅助分析Android Logcat日志并定位崩溃/ANR问题？

核心设计思路：利用adb-mcp MCP Server抓取Logcat日志，结合专门的logcat-analysis-agent解析日志，识别常见崩溃模式（NullPointerException、OOM、ANR），定位到具体代码行，并给出修复建议，落地步骤如下。

一、配置adb-mcp MCP Server

确保已配置adb-mcp，支持以下工具：

```
1、adb_logcat：抓取日志
2、adb_screenshot：崩溃时截图
3、adb_shell dumpsys meminfo：内存信息
```

二、创建Logcat分析Agent

.claude/agents/logcat-analysis-agent.md：

```shell
# Android Logcat 崩溃/ANR 分析 Agent
description: "分析 Logcat 日志，定位崩溃、ANR 问题，给出修复建议"
context: fork
model: claude-3-opus
## 分析维度
1. **崩溃识别**：
   - 过滤 AndroidRuntime、FATAL EXCEPTION 标签
   - 识别异常类型：
     - NullPointerException (NPE)
     - IndexOutOfBoundsException
     - OutOfMemoryError (OOM)
     - SecurityException
     - NetworkOnMainThreadException
2. **堆栈解析**：
   - 提取堆栈跟踪中的项目代码行（排除系统库）
   - 定位到具体文件和行号（如 com.yourapp.LoginActivity.kt:45）
   - 读取对应代码文件，分析上下文
3. **ANR 分析**：
   - 过滤 ANR in 标签
   - 提取 ANR 类型（InputDispatching Timeout、Service Timeout）
   - 检查主线程堆栈，定位耗时操作
4. **内存分析**：
   - 若为 OOM，调用 adb shell dumpsys meminfo <package>
   - 检查 Java 堆、Native 堆、Bitmap 占用
## 工具调用
- **MCP**：adb-mcp（adb_logcat、adb_screenshot、adb_shell）
- **MCP**：android-studio-mcp（读取项目代码文件）
## 输出格式
markdown
## 崩溃分析报告
### 基本信息
- 异常类型：java.lang.NullPointerException
- 崩溃线程：main
- 崩溃时间：2026-04-20 14:30:00
### 堆栈跟踪（项目代码部分）
com.yourapp.LoginActivity.kt:45
  at com.yourapp.LoginActivity.initViews(LoginActivity.kt:45)
  at com.yourapp.LoginActivity.onCreate(LoginActivity.kt:25)
### 问题定位
在 LoginActivity.kt:45，userTextView 为 null 时调用了 setText()：
// 第 45 行
userTextView.setText(currentUser.name)
### 修复建议
1. 在调用 setText() 前检查 userTextView 是否为 null
2. 或确保 findViewById() 或 ViewBinding 正确初始化
3. 示例修复代码：
userTextView?.setText(currentUser.name) ?: run {
    Log.e("LoginActivity", "userTextView is null")
}
### 相关截图
[崩溃时的屏幕截图]
```

三、使用示例流程

```shell
> “应用刚崩溃了，帮我分析一下原因。”
```

1、logcat-analysis-agent调用adb-mcp：

adb logcat -d -t 1000 \*:E AndroidRuntime:V

2、过滤出FATAL EXCEPTION日志

3、解析堆栈，定位到LoginActivity.kt:45

4、调用android-studio-mcp读取该文件

5、分析代码上下文，识别NPE原因

6、调用adb\_screenshot获取崩溃时截图

7、输出结构化分析报告和修复建议

四、常见崩溃模式的预定义规则

在Agent中添加预定义规则，快速匹配常见问题：

```shell
## 预定义崩溃规则
1、NetworkOnMainThreadException：
   - 特征：主线程调用网络请求
   - 修复建议：使用 CoroutineScope(Dispatchers.IO) 或 AsyncTask
2、OutOfMemoryError：
   - 特征：Failed to allocate a 12345678 byte allocation
   - 修复建议：
     - 检查 Bitmap 加载（使用 inSampleSize）
     - 检查内存泄漏（LeakCanary）
     - 减少不必要的对象创建
3、SecurityException：
   - 特征：Permission denial
   - 修复建议：
     - 检查 AndroidManifest.xml 是否声明权限
     - 检查运行时权限请求代码
```

### 5.2、如何构建Espresso测试用例自动生成Skill？

一、核心设计思路

开发espresso-test-generator-skill，读取目标Activity/Fragment的布局文件或代码，提取UI元素（ID、testTag），自动生成Espresso测试用例（传统View系统）或Compose Testing测试用例（Jetpack Compose），包含点击、输入、滑动、验证等操作。

二、落地步骤

2.1、Skill目录结构

```cpp
.claude/skills/espresso-test-generator-skill/
├── SKILL.md
├── examples/
│   ├── LoginActivityEspressoTest.md
│   └── ProfileScreenComposeTest.md
├── templates/
│   ├── EspressoTest.kt.template
│   └── ComposeTest.kt.template
└── references/
    └── espresso-cheatsheet.md
```

2.2、SKILL.md主文件

```kotlin
# Espresso/Compose Testing测试用例生成Skill
description: "当需要为Activity/Fragment/Compose Screen生成UI测试用例时触发"
context: fork
## 目标
生成符合以下规范的测试用例：
1、传统View系统：使用Espresso
2、Jetpack Compose：使用 Compose Testing（createComposeRule）
3、可测试性：要求UI元素有android:id或testTag
4、覆盖场景：
   - 正常流程（如登录成功）
   - 异常流程（如密码错误）
   - 边界情况（如输入为空）
## 动态上下文注入
!ls -la app/src/main/res/layout/  # 列出布局文件
!cat app/src/main/AndroidManifest.xml | grep -E "activity|service"  # 列出 Activity
## 使用方式
1. 告诉我：
   - 目标组件名（如 LoginActivity、ProfileScreen）
   - 组件类型（Activity/Fragment/Compose Screen）
   - 要测试的场景（如“登录成功、登录失败、密码为空”）
2. 我会：
   - 读取布局文件（传统 View）或组件代码（Compose）
   - 提取 UI 元素（ID、testTag、文本）
   - 生成测试类和测试方法
## 示例输出（传统 View + Espresso）
### 输入：
“为 LoginActivity 生成 Espresso 测试，场景：登录成功、密码错误、邮箱为空”
### 输出：
// LoginActivityEspressoTest.kt
@RunWith(AndroidJUnit4::class)
class LoginActivityEspressoTest {
    @get:Rule
    val activityRule = ActivityScenarioRule(LoginActivity::class.java)
    // 测试场景 1：登录成功
    @Test
    fun login_withValidCredentials_goesToHomeScreen() {
        // 输入邮箱
        onView(withId(R.id.et_email))
            .perform(typeText("test@yourapp.com"), closeSoftKeyboard())

        // 输入密码
        onView(withId(R.id.et_password))
            .perform(typeText("password123"), closeSoftKeyboard())

        // 点击登录按钮
        onView(withId(R.id.btn_login))
            .perform(click())

        // 验证跳转到 HomeActivity
        onView(withId(R.id.tv_home_title))
            .check(matches(isDisplayed()))
    }
    // 测试场景 2：密码错误
    @Test
    fun login_withWrongPassword_showsError() {
        onView(withId(R.id.et_email))
            .perform(typeText("test@yourapp.com"), closeSoftKeyboard())
        onView(withId(R.id.et_password))
            .perform(typeText("wrong_password"), closeSoftKeyboard())
        onView(withId(R.id.btn_login))
            .perform(click())

        // 验证错误提示显示
        onView(withId(R.id.tv_error))
            .check(matches(withText("密码错误")))
            .check(matches(isDisplayed()))
    }
    // 测试场景 3：邮箱为空
    @Test
    fun login_withEmptyEmail_showsEmailError() {
        onView(withId(R.id.et_password))
            .perform(typeText("password123"), closeSoftKeyboard())
        onView(withId(R.id.btn_login))
            .perform(click())

        // 验证邮箱错误提示
        onView(withId(R.id.til_email))
            .check(matches(hasErrorText("请输入邮箱")))
    }
    // 测试场景 4：旋转屏幕（状态保存）
    @Test
    fun login_rotateScreen_preservesInput() {
        // 输入邮箱
        onView(withId(R.id.et_email))
            .perform(typeText("test@yourapp.com"), closeSoftKeyboard())

        // 旋转屏幕
        activityRule.scenario.onActivity { activity ->
            activity.requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_LANDSCAPE
        }
        Thread.sleep(1000) // 等待旋转完成

        // 验证输入仍在
        onView(withId(R.id.et_email))
            .check(matches(withText("test@yourapp.com")))
    }
}
## 示例输出（Jetpack Compose）
### 输入：
“为 ProfileScreen 生成 Compose Testing 测试，场景：显示用户信息、点击编辑按钮”
### 输出：
// ProfileScreenComposeTest.kt
@RunWith(AndroidJUnit4::class)
class ProfileScreenComposeTest {
    @get:Rule
    val composeTestRule = createComposeRule()
    @Before
    fun setup() {
        composeTestRule.setContent {
            YourAppTheme {
                ProfileScreen(
                    user = testUser,
                    onEditClick = {}
                )
            }
        }
    }
    @Test
    fun profileScreen_displaysUserInfo() {
        // 验证用户名显示
        composeTestRule
            .onNodeWithTag("profile_name")
            .assertTextEquals("Test User")
            .assertIsDisplayed()

        // 验证邮箱显示
        composeTestRule
            .onNodeWithTag("profile_email")
            .assertTextEquals("test@yourapp.com")
            .assertIsDisplayed()
    }
    @Test
    fun profileScreen_clickEditButton_triggersCallback() {
        var editClicked = false
        composeTestRule.setContent {
            YourAppTheme {
                ProfileScreen(
                    user = testUser,
                    onEditClick = { editClicked = true }
                )
            }
        }

        // 点击编辑按钮
        composeTestRule
            .onNodeWithTag("profile_edit_button")
            .performClick()

        // 验证回调被触发
        assert(editClicked)
    }
    companion object {
        val testUser = User(
            id = "1",
            name = "Test User",
            email = "test@yourapp.com"
        )
    }
}
## Gotchas
1、必须有ID或testTag：
  传统View：要求android:id，否则Espresso无法定位。
  Compose：要求 Modifier.testTag("tag")，否则测试不稳定。
2、关闭软键盘：输入文本后记得closeSoftKeyboard()，否则后续点击可能失败。
3、等待异步操作：网络请求等异步操作需使用IdlingResource或waitUntil。
4、避免硬编码文本：优先使用withId()或withTag()，而非withText()（国际化时文本会变）。
5、测试状态保存：添加旋转屏幕测试，验证ViewModel或rememberSaveable正确保存状态。
```

### 5.3、如何通过MCP集成Chrome DevTools调试Android WebView？

一、核心设计思路

开发或使用chrome-devtools-mcp MCP Server，通过Chrome DevTools Protocol (CDP)连接到Android WebView，实现inspect页面元素、执行JavaScript、获取Network日志、查看Console输出、截图等功能，辅助调试WebView中的问题。

二、落地步骤

2.1、启用Android WebView调试

在应用代码中启用WebView调试（仅Debug构建）：

```javascript
// Application 类或 WebView 初始化处
if (BuildConfig.DEBUG) {
    WebView.setWebContentsDebuggingEnabled(true)
}
```

2.2、配置chrome-devtools-mcp MCP Server

目录结构：

```php
mcp-servers/chrome-devtools-mcp/
├── src/
│   └── index.ts
└── package.json
src/index.ts（TypeScript 示例）：
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";
import { connect } from "puppeteer-core";
import { execSync } from "child_process";
const server = new Server(
  { name: "chrome-devtools-mcp", version: "1.0.0" },
  { capabilities: { tools: {} } }
);
// 1. 列出可用工具
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: "webview_list",
      description: "列出设备上可调试的 WebView",
      inputSchema: { type: "object", properties: {} },
    },
    {
      name: "webview_inspect",
      description: "Inspect 指定 WebView，获取页面内容",
      inputSchema: {
        type: "object",
        properties: {
          webview_id: { type: "string", description: "WebView ID（从 webview_list 获取）" },
        },
        required: ["webview_id"],
      },
    },
    {
      name: "webview_exec_js",
      description: "在 WebView 中执行 JavaScript",
      inputSchema: {
        type: "object",
        properties: {
          webview_id: { type: "string" },
          script: { type: "string", description: "要执行的 JS 代码" },
        },
        required: ["webview_id", "script"],
      },
    },
    {
      name: "webview_network_logs",
      description: "获取 WebView 的 Network 请求日志",
      inputSchema: {
        type: "object",
        properties: {
          webview_id: { type: "string" },
        },
        required: ["webview_id"],
      },
    },
    {
      name: "webview_console_logs",
      description: "获取 WebView 的 Console 输出",
      inputSchema: {
        type: "object",
        properties: {
          webview_id: { type: "string" },
        },
        required: ["webview_id"],
      },
    },
  ],
}));

// 2. 处理工具调用
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;
  try {
    switch (name) {
      case "webview_list": {
        // 使用 adb forward 端口，列出可调试的 WebView
        const output = execSync("adb forward tcp:9222 localabstract:chrome_devtools_remote", { encoding: "utf-8" });
        const response = await fetch("http://localhost:9222/json/list");
        const webviews = await response.json();

        return {
          content: [
            {
              type: "text",
              text: 可调试的 WebView：\n${webviews.map((w: any) => - ${w.id}: ${w.title} (${w.url})).join("\n")},
            },
          ],
        };
      }
      case "webview_inspect": {
        const webviewId = args?.webview_id as string;
        const browser = await connect({
          browserURL: "http://localhost:9222",
          defaultViewport: null,
        });
        const pages = await browser.pages();
        const page = pages.find((p) => p.target()._targetId === webviewId) || pages[0];

        const content = await page.content();
        const screenshot = await page.screenshot({ encoding: "base64" });

        await browser.close();

        return {
          content: [
            { type: "text", text: 页面 HTML（前 2000 字符）：\n${content.slice(0, 2000)}... },
            { type: "image", data: screenshot, mimeType: "image/png" },
          ],
        };
      }
      case "webview_exec_js": {
        const webviewId = args?.webview_id as string;
        const script = args?.script as string;

        const browser = await connect({ browserURL: "http://localhost:9222" });
        const pages = await browser.pages();
        const page = pages.find((p) => p.target()._targetId === webviewId) || pages[0];

        const result = await page.evaluate(script);

        await browser.close();

        return {
          content: [{ type: "text", text: JS 执行结果：\n${JSON.stringify(result, null, 2)} }],
        };
      }
      case "webview_network_logs": {
        const webviewId = args?.webview_id as string;
        const browser = await connect({ browserURL: "http://localhost:9222" });
        const pages = await browser.pages();
        const page = pages.find((p) => p.target()._targetId === webviewId) || pages[0];

        const requests: any[] = [];
        page.on("request", (req) => {
          requests.push({
            url: req.url(),
            method: req.method(),
            headers: req.headers(),
          });
        });

        // 等待 2 秒收集请求
        await new Promise((r) => setTimeout(r, 2000));

        await browser.close();

        return {
          content: [{ type: "text", text: Network 请求：\n${JSON.stringify(requests, null, 2)} }],
        };
      }
      default:
        throw new Error(未知工具: ${name});
    }
  } catch (error) {
    return {
      content: [{ type: "text", text: ❌ 错误: ${(error as Error).message} }],
      isError: true,
    };
  }
});
// 启动服务器
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("Chrome DevTools MCP Server 已启动");
}
main().catch((error) => {
  console.error("服务器启动失败:", error);
  process.exit(1);
});
三、在settings.json中配置
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "node",
      "args": ["mcp-servers/chrome-devtools-mcp/dist/index.js"]
    },
    "adb": {
      "command": "node",
      "args": ["mcp-servers/adb-mcp-server/dist/index.js"]
    }
  }
}
```

四、使用示例流程

```shell
> “WebView中的页面加载失败了，帮我看看Network请求和Console日志。”
```

4.1、调用webview\_list列出可调试的WebView：

可调试的WebView：

```javascript
12345: Login Page (https://yourapp.com/login)
67890: Profile Page (https://yourapp.com/profile)
```

4.2、选择12345，调用webview\_network\_logs：

Network请求：

```nginx
GET https://yourapp.com/api/config → 404 Not Found
POST https://yourapp.com/api/login → 200 OK
```

4.3、调用webview\_console\_logs：

Console日志：

```cs
[ERROR] Failed to load config: 404
[WARN] Deprecated API used
```

4.4、调用webview\_exec\_js执行调试代码：

```javascript
// 检查全局变量
JSON.stringify(window.appConfig)
```

4.5、分析问题：/api/config接口404导致页面初始化失败，给出修复建议。

### 5.4、如何利用/doctor诊断Android开发环境问题（SDK版本、Gradle同步、ADB连接）？

一、核心设计思路

开发/doctor-android自定义Command，系统性检查Android开发环境的各个维度（JDK、Android SDK、Gradle、ADB、local.properties、依赖下载），输出结构化诊断报告和修复建议。

二、落地步骤

2.1、创建/doctor-android Command

.claude/commands/doctor-android.md：

```bash
# /doctor-android — Android 开发环境诊断
description: "系统性检查Android开发环境：JDK、SDK、Gradle、ADB、依赖等"
## 检查维度
1. **JDK 检查**
   - 检查 JAVA_HOME 环境变量
   - 检查 Java 版本（要求 JDK 17 或 21）
   - 检查 java、javac 命令是否可用
2. **Android SDK 检查**
   - 检查 ANDROID_HOME 或 ANDROID_SDK_ROOT 环境变量
   - 检查 SDK 目录结构（platforms/、build-tools/、platform-tools/）
   - 检查已安装的 compileSdkVersion（与项目 build.gradle.kts 对比）
   - 检查已安装的 buildToolsVersion
3. **Gradle 检查**
   - 检查 Gradle Wrapper 是否存在（gradlew、gradlew.bat）
   - 检查 gradle-wrapper.properties 中的 Gradle 版本
   - 检查项目 build.gradle.kts 中的 AGP 版本（Android Gradle Plugin）
   - 尝试运行 ./gradlew tasks --dry-run 验证 Gradle 同步
4. **ADB 检查**
   - 检查 adb 命令是否可用
   - 检查设备连接状态（adb devices）
   - 检查 ADB 版本
5. **项目配置检查**
   - 检查 local.properties 是否存在
   - 检查 local.properties 中的 sdk.dir 是否正确
   - 检查 gradle.properties 中的配置（如 org.gradle.jvmargs）
   - 检查 settings.gradle.kts 中的仓库配置（Maven Central、Google）
6. **依赖下载检查**
   - 检查 Gradle 缓存目录（~/.gradle/caches/）
   - 尝试下载一个小依赖（如 kotlin-stdlib）验证网络
## 执行步骤
1. 依次执行上述 6 个维度的检查
2. 每个检查项输出：
   - ✅ 通过：绿色
   - ⚠ 警告：黄色（不影响开发，但建议优化）
   - ❌ 失败：红色（必须修复）
3. 最后输出汇总报告和修复建议
## 参数
- 可选参数：--quick — 快速检查（跳过依赖下载、Gradle 同步）
- 可选参数：--fix — 自动修复可修复的问题（如创建 local.properties）
## 示例输出
# Android 开发环境诊断报告
## 检查时间：2026-04-20 14:30:00
## 1. JDK 检查
✅ JAVA_HOME 已设置：/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home
✅ Java 版本：17.0.10（符合要求）
✅ javac 可用
## 2. Android SDK 检查
✅ ANDROID_HOME 已设置：/Users/you/Library/Android/sdk
✅ SDK 目录结构完整
⚠ compileSdkVersion 34 已安装，但项目要求 35
   → 建议：打开 SDK Manager 安装 Android 15 (API 35)
✅ build-tools 34.0.0 已安装
## 3. Gradle 检查
✅ Gradle Wrapper 存在
✅ Gradle 版本：8.7（与 gradle-wrapper.properties 一致）
✅ AGP 版本：8.2.2（兼容 Gradle 8.7）
❌ Gradle 同步失败：
   → 错误：Could not resolve org.jetbrains.kotlin:kotlin-stdlib:2.0.0
   → 原因：网络连接失败，无法访问 Maven Central
   → 建议：检查网络连接，或配置镜像源（如阿里云 Maven）
## 4. ADB 检查
✅ adb 可用：Android Debug Bridge version 1.0.41
⚠ 未连接任何设备
   → 建议：启动模拟器或连接真机
## 5. 项目配置检查
✅ local.properties 存在
✅ sdk.dir 正确：/Users/you/Library/Android/sdk
✅ gradle.properties 配置合理
✅ 仓库配置包含 Google 和 Maven Central
## 6. 依赖下载检查
❌ 依赖下载失败（同 Gradle 检查错误）
## 汇总
✅ 通过：4 项
⚠ 警告：2 项
❌ 失败：2 项
## 修复优先级
1. **高**：修复 Gradle 同步问题（配置 Maven 镜像）
2. **高**：安装 compileSdkVersion 35
3. **中**：连接 Android 设备/模拟器
## 自动修复（--fix）
是否自动修复以下问题？
- 创建缺失的 local.properties（是/否）
- 配置阿里云 Maven 镜像（是/否）
#### （2）实现检查逻辑的辅助脚本
**.claude/commands/doctor-android-helper.sh**：
#!/bin/bash
source "$(dirname "$0")/../shared/utils.sh"
# 1. JDK 检查
check_jdk() {
    log_info "检查 JDK..."
    if [ -z "$JAVA_HOME" ]; then
        log_error "JAVA_HOME 未设置"
        return 1
    fi

    JAVA_VERSION=$(java -version 2>&1 | head -1 | cut -d'"' -f2 | cut -d'.' -f1)
    if [ "$JAVA_VERSION" -ne 17 ] && [ "$JAVA_VERSION" -ne 21 ]; then
        log_error "Java 版本不兼容：$JAVA_VERSION（要求 17 或 21）"
        return 1
    fi

    log_success "JDK 检查通过"
    return 0
}
# 2. Android SDK 检查
check_android_sdk() {
    log_info "检查 Android SDK..."
    if [ -z "$ANDROID_HOME" ] && [ -z "$ANDROID_SDK_ROOT" ]; then
        log_error "ANDROID_HOME 或 ANDROID_SDK_ROOT 未设置"
        return 1
    fi

    SDK_DIR=${ANDROID_HOME:-$ANDROID_SDK_ROOT}
    if [ ! -d "$SDK_DIR/platforms" ] || [ ! -d "$SDK_DIR/build-tools" ]; then
        log_error "SDK 目录结构不完整：$SDK_DIR"
        return 1
    fi

    log_success "Android SDK 检查通过"
    return 0
}
# 3. ADB 检查
check_adb() {
    log_info "检查 ADB..."
    if ! command -v adb &> /dev/null; then
        log_error "adb 命令未找到"
        return 1
    fi

    DEVICE_COUNT=$(adb devices | grep -v "List of devices" | grep -v "^$" | wc -l)
    if [ "$DEVICE_COUNT" -eq 0 ]; then
        log_warn "未连接任何 Android 设备"
    fi

    log_success "ADB 检查通过"
    return 0
}
# 主函数
main() {
    echo "========================================"
    echo "  Android 开发环境诊断"
    echo "========================================"
    echo

    check_jdk
    check_android_sdk
    check_adb
    # ... 其他检查

    echo
    echo "========================================"
    echo "  诊断完成"
    echo "========================================"
}
```

三、使用示例

```shell
> “运行 Android 环境诊断，看看有什么问题。”
```

1、/doctor-android 调用辅助脚本执行检查

2、输出结构化诊断报告

3、若有可自动修复的问题，询问用户是否执行 --fix

4、修复后重新运行诊断验证

## 六、性能优化与项目质量

### 6.1、如何创建Android布局优化（减少层级、过度绘制）的Skill？

一、核心设计思路

开发android-layout-optimization-skill，读取布局文件（res/layout/\*.xml），识别常见性能问题（嵌套层级过深、过度使用LinearLayout + weight、冗余ViewGroup、Overdraw风险），自动生成优化建议（如替换为ConstraintLayout、使用<merge>/<ViewStub>、移除背景），并提供“优化前/优化后”的对比代码。

二、落地步骤

2.1、Skill目录结构

```swift
.claude/skills/android-layout-optimization-skill/
├── SKILL.md
├── examples/
│   ├── nested_linearlayout_to_constraintlayout.md
│   └── overdraw_fix_example.md
├── templates/
│   └── optimized_layout.xml.template
└── references/
    ├── constraintlayout_cheatsheet.md
    └── overdraw_guide.md
```

2.2、SKILL.md主文件

```xml
# Android 布局优化 Skill
description: "当需要优化 Android 布局文件（减少层级、降低 Overdraw）时触发"
context: fork
## 优化目标
1. **减少布局层级**：目标 ≤ 10 层（从根视图到最深子视图）
2. **降低 Overdraw**：目标 ≤ 2x（无透明背景重叠）
3. **替换低效布局**：
   - 嵌套 LinearLayout + layout_weight → ConstraintLayout
   - 冗余 FrameLayout → <merge> 标签
   - 延迟加载视图 → ViewStub
## 动态上下文注入
!ls -la app/src/main/res/layout/  # 列出所有布局文件
!cat app/src/main/AndroidManifest.xml | grep -E "activity|fragment"  # 列出页面
## 检查清单（自动执行）
1. **层级检查**：
   - 解析 XML，计算视图树深度
   - 若 > 10 层，标记为高优先级优化
2. **布局类型检查**：
   - 识别嵌套 LinearLayout（≥ 3 层）
   - 识别 LinearLayout + layout_weight（性能开销大）
   - 识别只有一个子视图的 ViewGroup（可移除或用 <merge>）
3. **Overdraw 检查**：
   - 识别根视图有背景，且子视图也有背景（可移除根背景）
   - 识别 CardView 内又套了带背景的布局（可优化）
   - 识别 TextView 有背景且文字颜色与背景冲突（可调整）
4. **其他优化**：
   - 识别可替换为 AppCompatImageView 的 ImageView
   - 识别未使用 tools:layout_editor_absoluteX/Y 的预览属性（可保留）
## 使用方式
1. 告诉我：
   - 目标布局文件名（如 activity_login.xml）
   - 或“优化所有布局文件”
2. 我会：
   - 读取布局文件
   - 执行上述检查
   - 生成优化建议和对比代码
## 示例输出
### 输入：
“优化 activity_profile.xml，这个布局感觉有点卡。”
### 输出：
## 布局优化报告：activity_profile.xml
### 优化前分析
- 布局层级：14 层（目标 ≤ 10 层）❌
- 嵌套 LinearLayout：4 层 ❌
- Overdraw 风险：3x（根背景 + CardView 背景 + 子布局背景）❌
### 问题定位
1. **嵌套 LinearLayout + weight**（第 20-45 行）：
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:orientation="horizontal">

        <!-- 更多嵌套... -->
    </LinearLayout>
</LinearLayout>
2. Overdraw 问题（第 5 行）：
<ScrollView
    android:background="@color/white">  <!-- 根背景 -->

    <androidx.cardview.widget.CardView
        android:background="@color/white">  <!-- 重复背景 -->
### 优化建议
#### 1. 替换为 ConstraintLayout（减少层级到 6 层）
<!-- 优化后：activity_profile.xml -->
<androidx.constraintlayout.widget.ConstraintLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <!-- 移除根背景，减少 Overdraw -->

    <androidx.cardview.widget.CardView
        android:id="@+id/card_profile"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintTop_toTopOf="parent"
        app:cardCornerRadius="8dp">
        <!-- 保留 CardView 背景 -->

        <TextView
            android:id="@+id/tv_name"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Test User"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent" />
    </androidx.cardview.widget.CardView>
</androidx.constraintlayout.widget.ConstraintLayout>
#### 2. 使用ViewStub延迟加载不常用视图
xml
<!-- 优化前：直接包含，即使不显示也会加载 -->
<include layout="@layout/layout_rarely_used" />
<!-- 优化后：使用 ViewStub，仅在需要时 inflate -->
<ViewStub
    android:id="@+id/stub_rarely_used"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout="@layout/layout_rarely_used" />
### 优化效果预估
- 布局层级：14 层 → 6 层（减少 57%）
- Overdraw：3x → 1.5x（减少 50%）
- 预期性能提升：页面渲染速度提升 30-40%
### 验证建议
1. 使用 Android Studio 的 **Layout Inspector** 检查层级
2. 使用 **Debug GPU Overdraw** 工具验证 Overdraw 改善
3. 运行 Espresso 测试确保布局行为不变
## Gotchas
1. **ConstraintLayout版本兼容性**：
   - 确保 constraintlayout 依赖版本 ≥ 2.1.0（支持 Flow、Layer 等新特性）
2. **<merge> 标签使用限制**：
   - <merge> 必须作为根视图，且 inflate 时需指定父视图和 attachToRoot=true
3. **ViewStub 注意事项**：
   - ViewStub 只能 inflate 一次，inflate 后替换为目标布局
   - ViewStub 不支持 merge 标签作为根视图
4. **预览属性保留**：
   - 优化时保留 tools: 前缀的属性（不影响运行时，但有助于 Android Studio 预览）
5. **测试验证**：
   - 优化后必须运行 UI 测试，确保视图 ID、位置、行为不变
```

### 6.2、如何利用Claude Code分析Android Profiler数据（CPU、Memory、Network）？

一、核心设计思路

开发android-profiler-analysis-agent，结合MCP工具读取Android Profiler生成的trace文件（CPU trace、Memory dump、Network log），识别性能瓶颈（CPU热点、内存泄漏、网络请求过多/过大），输出结构化分析报告和优化建议。

二、落地步骤

2.1、配置Profiler数据读取MCP

mcp-servers/android-profiler-mcp/src/index.ts（片段）：

```css
// 工具定义
{
  name: "profiler_read_cpu_trace",
  description: "读取 CPU trace 文件（.trace），分析热点函数",
  inputSchema: {
    type: "object",
    properties: {
      trace_path: { type: "string", description: "trace 文件路径" },
      top_n: { type: "number", description: "返回前 N 个热点函数", default: 10 },
    },
    required: ["trace_path"],
  },
},
{
  name: "profiler_read_memory_dump",
  description: "读取 Memory dump 文件（.hprof），分析内存占用",
  inputSchema: {
    type: "object",
    properties: {
      hprof_path: { type: "string", description: "hprof 文件路径" },
    },
    required: ["hprof_path"],
  },
},
{
  name: "profiler_read_network_log",
  description: "读取 Network log，分析请求",
  inputSchema: {
    type: "object",
    properties: {
      log_path: { type: "string", description: "网络日志文件路径" },
    },
    required: ["log_path"],
  },
}
// 实现：调用Android SDK工具解析
// CPU trace: 使用systrace或perfetto
// Memory dump: 使用hprof-conv转换格式，然后解析
// Network log: 直接读取文本格式的日志
```

2.2、创建Profiler分析Agent

.claude/agents/android-profiler-analysis-agent.md：

```markdown
# Android Profiler 数据分析 Agent
description: "分析 Android Profiler 的 CPU、Memory、Network 数据，定位性能瓶颈"
context: fork
model: claude-3-opus
## 分析维度
1. **CPU 分析**：
   - 识别热点函数（占用 CPU 时间 ≥ 5%）
   - 识别主线程耗时操作（> 16ms，导致掉帧）
   - 识别频繁调用的小函数（可内联或合并）
   - 检查是否有 Thread.sleep()、System.currentTimeMillis() 等低效操作
2. **Memory 分析**：
   - 识别内存泄漏（Activity/Fragment 实例未释放、Bitmap 未回收）
   - 识别大对象占用（Bitmap > 1MB、String > 100KB）
   - 识别对象池未使用（频繁创建销毁同一类对象）
   - 检查 LeakCanary 报告（若有）
3. **Network 分析**：
   - 识别重复请求（同一 URL 短时间内多次调用）
   - 识别大请求（响应体 > 500KB，建议分页或压缩）
   - 识别未使用缓存（相同请求未缓存）
   - 检查 HTTP  vs HTTPS、请求头是否冗余
## 工具调用
- **MCP**：android-profiler-mcp（读取 trace/dump/log）
- **MCP**：android-studio-mcp（读取项目代码，定位热点函数上下文）
## 输出格式
markdown
## Android Profiler 分析报告
### 分析时间：2026-04-20 14:30:00
## 1. CPU 分析
### 热点函数 Top 5
| 函数名 | 占用 CPU 时间 | 调用次数 | 建议 |
|--------|----------------|----------|------|
| com.yourapp.utils.JsonParser.parse() | 18% | 1200 | 优化 JSON 解析，考虑使用 Moshi 而非 Gson |
| com.yourapp.ui.MainActivity.onScroll() | 12% | 500 | 减少滚动时的计算，使用 RecyclerView 缓存 |
| ... | ... | ... | ... |
### 主线程耗时操作
- MainActivity.kt:120：BitmapFactory.decodeResource() 耗时 45ms（> 16ms）
  → 建议：移至 IO 线程，或使用 Glide 异步加载
## 2. Memory 分析
### 内存泄漏检测
- **泄漏对象**：LoginActivity 实例（2 个未释放）
  - 泄漏路径：LoginActivity → UserManager → Activity
  - 原因：UserManager 持有 Activity 的强引用
  - 修复建议：使用 WeakReference 或生命周期感知组件（LifecycleObserver）
### 大对象占用
- 3 个 Bitmap 各占用 2.5MB（总计 7.5MB）
  → 建议：使用 inSampleSize 压缩，或回收不可见的 Bitmap
## 3. Network 分析
### 请求统计
- 总请求数：120 次（5 分钟内）
- 重复请求：/api/user/profile 调用了 15 次
  → 建议：添加内存缓存（Cache-Control: max-age=300）
- 大请求：/api/feed 响应体 800KB
  → 建议：分页加载（page_size=20）或启用 Gzip 压缩
## 优化优先级
1. **高**：修复 LoginActivity 内存泄漏
2. **高**：优化 JsonParser.parse() CPU 占用
3. **中**：添加网络请求缓存
4. **低**：压缩 Bitmap 大小
```

三、使用示例流程

```shell
> “我刚用Android Profiler抓了一个CPU trace文件，在app/build/traces/cpu_trace_20260420.trace，帮我分析一下哪里慢。”
```

1、Agent调用android-profiler-mcp的profiler\_read\_cpu\_trace工具。

2、解析trace文件，提取热点函数。

3、调用android-studio-mcp读取热点函数的代码（如JsonParser.kt）。

4、分析代码上下文，给出优化建议。

5、输出结构化分析报告。

### 6.3、如何通过Hook在构建时自动检测Android方法数超限（64K限制）？

一、核心设计思路

利用PostToolUse Hook监听构建成功事件，调用Gradle任务统计方法数，若Debug构建方法数接近64K（如 ≥ 55K）或Release构建未启用ProGuard/R8且方法数超限，发出警告或阻止构建，建议启用MultiDex或优化依赖。

二、落地步骤

2.1、Hook目录结构

```sql
.claude/hooks/post-build-method-count-check/
├── hook.json
└── check-method-count.sh
```

2.2、hook.json定义

```json
{
  "name": "post-build-method-count-check",
  "description": "构建后检查方法数，防止 64K 限制",
  "event": "PostToolUse",
  "trigger": {
    "type": "command_success",
    "pattern": "(./gradlew.*assemble|/build-debug|/build-release)"
  },
  "handler": {
    "type": "script",
    "path": "check-method-count.sh"
  },
  "failure_behavior": "warn",
  "enabled": true
}
```

2.3、check-method-count.sh检查脚本

```bash
#!/bin/bash
source "$(dirname "$0")/../shared/utils.sh"
# 1. 确定构建变体（Debug/Release）
if echo "$HOOK_TRIGGER_COMMAND" | grep -q "release"; then
    BUILD_VARIANT="release"
else
    BUILD_VARIANT="debug"
fi
log_info "检查 $BUILD_VARIANT 构建的方法数..."
# 2. 调用 Gradle 任务统计方法数（需先在项目中配置）
# 项目 build.gradle.kts 中需添加：
# android {
#     applicationVariants.all { variant ->
#         variant.outputs.all { output ->
#             tasks.register("count${variant.name.capitalize()}Methods") {
#                 doLast {
#                     def dexFile = output.outputFile
#                     // 使用 dexdump 或第三方插件统计方法数
#                 }
#             }
#         }
#     }
# }
# 或使用现成插件：com.getkeepsafe.dexcount
./gradlew "count${BUILD_VARIANT}Methods" --no-daemon > build/method-count.txt 2>&1
# 3. 解析方法数
METHOD_COUNT=$(grep -E "Total methods|methods in" build/method-count.txt | grep -oE "[0-9]+" | tail -1)
if [ -z "$METHOD_COUNT" ]; then
    log_warn "无法解析方法数，跳过检查"
    exit 0
fi
log_info "当前方法数：$METHOD_COUNT"
# 4. 检查 64K 限制
MAX_METHODS=65536
WARNING_THRESHOLD=55000  # Debug 构建超过 55K 警告
CRITICAL_THRESHOLD=60000  # Release 构建超过 60K 警告
if [ "$BUILD_VARIANT" = "debug" ]; then
    if [ "$METHOD_COUNT" -ge "$WARNING_THRESHOLD" ]; then
        log_warn "⚠  Debug 构建方法数接近 64K 限制：$METHOD_COUNT / $MAX_METHODS"
        log_warn "建议："
        log_warn "  1. 启用 MultiDex（若 minSdk < 21）"
        log_warn "  2. 移除未使用的依赖（./gradlew app:dependencies 分析）"
        log_warn "  3. 使用 'exclude group' 排除重复依赖"
    else
        log_success "✅ Debug 构建方法数正常：$METHOD_COUNT / $MAX_METHODS"
    fi
else
    # Release 构建
    # 检查是否启用了 ProGuard/R8
    if grep -q "minifyEnabled true" app/build.gradle.kts; then
        log_success "✅ Release 构建已启用 ProGuard/R8，方法数：$METHOD_COUNT"
    else
        if [ "$METHOD_COUNT" -ge "$CRITICAL_THRESHOLD" ]; then
            log_error "❌ Release 构建未启用 ProGuard/R8，且方法数接近 64K：$METHOD_COUNT"
            log_error "必须修复："
            log_error "  1. 在 app/build.gradle.kts 中启用 minifyEnabled true"
            log_error "  2. 配置 ProGuard 规则（proguard-rules.pro）"
        else
            log_warn "⚠  Release 构建未启用 ProGuard/R8，建议启用以减少方法数和 APK 大小"
        fi
    fi
fi
# 5. 保存方法数历史（用于趋势分析）
echo "$(date +%Y-%m-%d_%H:%M:%S),$BUILD_VARIANT,$METHOD_COUNT" >> build/method-count-history.csv
exit 0
#### （4）在项目中配置 DexCount 插件（可选）
**app/build.gradle.kts**：
plugins {
    id("com.android.application")
    id("com.getkeepsafe.dexcount") version "4.0.0"
}
android {
    // ...
}
dexcount {
    includeClasses = true
    includeFieldCount = true
    format = "list"
}
```

### 6.4、如何设计Android资源优化（冗余资源、图片压缩）的Command/Skill？

一、核心设计思路

开发android-resource-optimization-command和配套Skill，实现如下。

冗余资源检测：使用Lint的UnusedResources检查，列出未使用的布局、字符串、drawable、color等资源，建议删除。

图片优化：检测大图片（>100KB），建议压缩或转换为WebP格式，提供批量压缩脚本。

资源混淆：Release构建时建议启用shrinkResources移除未使用资源

二、落地步骤

2.1、Command目录结构

```swift
.claude/commands/optimize-android-resources.md
.claude/skills/android-image-compression-skill/
├── SKILL.md
└── scripts/
    └── compress-images.sh
```

2.2、optimize-android-resources.md Command

```markdown
# /optimize-android-resources — Android 资源优化
description: "检测并优化 Android 冗余资源、压缩图片"
## 功能
1. **冗余资源检测**
   - 运行 Lint UnusedResources 检查
   - 列出未使用的资源（按类型分组：layout/string/drawable/color）
   - 提供“安全删除”建议（排除通过 Resources.getIdentifier() 动态引用的资源）
2. **图片优化**
   - 扫描 res/drawable*、res/mipmap* 目录
   - 识别大图片（> 100KB）
   - 建议：
     - 转换为 WebP 格式（无损/有损）
     - 使用 tinypng API 压缩
     - 移除未使用的图片密度（如仅保留 xxhdpi）
   - 提供批量压缩脚本
3. **其他优化**
   - 检查 strings.xml 中的未翻译字符串
   - 检查 colors.xml 中的重复颜色
   - 建议启用 shrinkResources（Release 构建）
## 参数
- 可选参数：--dry-run — 仅检测，不修改文件
- 可选参数：--type <type> — 仅优化指定类型（unused/images/all）
- 可选参数：--webp-quality <quality> — WebP 压缩质量（0-100，默认 85）
## 执行步骤
1. 运行 Lint 检查冗余资源
2. 扫描图片资源
3. 生成优化报告
4. 若未指定 --dry-run，执行优化（删除冗余资源、压缩图片）
## 示例输出
markdown
## Android 资源优化报告
### 优化时间：2026-04-20 14:30:00
## 1. 冗余资源检测
### 未使用的资源（共 42 个）
#### Layout（5 个）
- res/layout/activity_old.xml
- res/layout/fragment_deprecated.xml
- ...
#### String（15 个）
- res/values/strings.xml: old_string_key
- res/values/strings.xml: unused_title
- ...
#### Drawable（22 个）
- res/drawable/ic_old_icon.png
- res/drawable-xxhdpi/bg_unused.jpg
- ...
### 安全删除建议
⚠  以下资源可能通过 getIdentifier() 动态引用，建议手动确认：
- res/values/strings.xml: dynamic_string_1
- res/drawable/ic_dynamic_icon.png
## 2. 图片优化
### 大图片列表（> 100KB，共 8 个）
| 文件 | 大小 | 建议 |
|------|------|------|
| res/drawable-xxhdpi/bg_splash.jpg | 850KB | 转换为 WebP（预计 150KB） |
| res/drawable-xxxhdpi/ic_hero.png | 320KB | 压缩为 80% 质量（预计 120KB） |
| ... | ... | ... |
### 优化预估
- 当前图片总大小：12.5MB
- 优化后预估大小：3.2MB（减少 74%）
## 3. 其他优化建议
- Release 构建启用 shrinkResources true（可自动移除未使用资源）
- 移除 res/drawable-mdpi、res/drawable-ldpi（若 minSdk ≥ 21，仅保留 xxhdpi/xxxhdpi）
- 合并 colors.xml 中的重复颜色（
#FFFFFF
 出现 5 次）
## 执行优化（--dry-run 未指定）
是否执行以下操作？
- 删除 40 个未使用资源（排除 2 个动态引用）
- 压缩 8 个大图片为 WebP
- [是/否]
```

三、图片压缩Skill辅助脚本

```bash
.claude/skills/android-image-compression-skill/scripts/compress-images.sh：
#!/bin/bash
QUALITY=${1:-85}
log_info "开始压缩图片，WebP 质量：$QUALITY"
# 1. 转换 PNG/JPG 为 WebP
for dir in res/drawable* res/mipmap*; do
    if [ -d "$dir" ]; then
        for img in "$dir"/*.png "$dir"/*.jpg "$dir"/*.jpeg; do
            if [ -f "$img" ]; then
                webp_path="${img%.*}.webp"
                if cwebp -q "$QUALITY" "$img" -o "$webp_path"; then
                    log_success "转换成功：$img → $webp_path"
                    # 可选：删除原文件
                    # rm "$img"
                else
                    log_error "转换失败：$img"
                fi
            fi
        done
    fi
done
# 2. 使用 TinyPNG API 压缩（可选，需 API Key）
# if [ -n "$TINYPNG_API_KEY" ]; then
#     for img in res/drawable*/*.png; do
#         curl -X POST --user api:$TINYPNG_API_KEY --data-binary @"$img" https://api.tinypng.com/shrink
#     done
# fi
log_success "图片压缩完成"
```

## 七、进阶应用与工具集成

### 7.1、如何将Claude Code与Android Studio通过命令行或插件集成？

一、核心设计思路

采用"官方插件为主 + CLI命令为辅 + MCP双向通信"的三层集成架构，实现Android Studio与Claude Code的深度融合：

官方插件：提供IDE内原生体验，支持代码补全、重构建议、错误修复。

CLI命令：在Android Studio终端中直接调用Claude Code的所有功能。

MCP双向通信：让Android Studio与Claude Code互相调用对方的能力。

二、落地步骤

2.1、官方JetBrains插件集成（推荐）

Claude Code官方提供了支持Android Studio的JetBrains插件，可直接从插件市场安装。

安装插件：

1、打开 Android Studio → Settings → Plugins → Marketplace

2、搜索 "Claude Code"，点击安装并重启 IDE

3、使用Anthropic账号登录（需Claude Pro/Max/Team订阅）

配置插件：

1、打开Settings → Tools → Claude Code

2、配置模型偏好：

计划模式：Claude 3 Opus

代码生成：Claude 3 Sonnet

快速问答：Claude 3 Haiku

启用 "Auto-save context" 自动同步IDE上下文到Claude Code

核心功能使用：

代码选择操作：选中代码 → 右键 → Claude Code → 选择操作（解释、重构、优化、测试）

内联建议：在代码编辑区按Alt+Enter，选择Claude Code建议

终端集成：Android Studio终端中直接输入claude启动会话，自动继承项目上下文

错误修复：编译错误时，点击错误提示旁的 "Fix with Claude Code" 按钮

2.2、CLI命令集成（轻量级）

若不想安装插件，可直接在Android Studio终端中使用Claude Code CLI：

安装CLI：

```bash
# macOS/Linux/WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
验证安装：
claude --version
# 输出：claude-code v2.1.97
Android Studio终端配置：
1、打开Android Studio → Settings → Tools → Terminal
2、将 "Shell path" 设置为你的默认shell（zsh/bash/fish）
3、勾选 "Use login shell" 确保环境变量正确加载
常用命令：
1、在当前Android项目中启动Claude Code
claude
2、直接执行命令
claude "修复MainActivity 中的NPE错误"
3、运行自定义Command
claude /doctor-android
4、启动远程控制会话（可在浏览器中继续）
claude /remote-control
```

2.3、MCP双向集成（高级）

通过MCP（Model Context Protocol）实现Android Studio与Claude Code的互相调用：

Android Studio → Claude Code：

配置Android Studio的 "External Tools"，将常用Claude Code命令添加为菜单选项

示例：添加 "Run Android Resource Optimization" 外部工具

```powershell
Program: claude
Arguments: /optimize-android-resources
Working directory: $ProjectFileDir$
```

Claude Code → Android Studio：

开发android-studio-mcp MCP Server，提供以下工具：

```php
android_studio_open_file(file: string, line: number)：在Android Studio中打开指定文件并跳转到行号
android_studio_run_configuration(name: string)：运行指定的运行配置（如 "app"、"Unit Tests"）
android_studio_get_current_file()：获取当前打开的文件内容
android_studio_get_selected_text()：获取当前选中的文本
```

示例MCP工具实现（TypeScript）：

```cs
{
    name: "android_studio_open_file",
    description: "在 Android Studio 中打开指定文件",
    parameters: {
      type: "object",
      properties: {
        file: { type: "string", description: "文件路径" },
        line: { type: "number", description: "行号", default: 1 }
      },
      required: ["file"]
    },
     handler: async (args) => {
       const { file, line } = args;
       // 调用 Android Studio 命令行工具打开文件
       execSync(studio --line ${line} "${file}");
       return { content: [{ type: "text", text: 已在 Android Studio 中打开 ${file}:${line} }] };
   }
}
```

### 7.2、如何利用Voice Dictation进行Android代码的语音输入？

一、核心设计思路

利用Claude Code原生的/voice语音输入功能，结合自定义快捷键和Android开发术语优化，实现"动口不动手"的代码输入、注释编写、调试指令下达，提升开发效率10倍以上。

二、落地步骤

2.1、启用并配置语音输入

基础启用：

在Claude Code会话中输入：

```bash
/voice
```

按住空格键开始说话，松开自动发送。

2.2、自定义快捷键（推荐）

默认的空格键可能与终端快捷键冲突，建议修改为更方便的组合键：

```bash
/keybindings
```

这会打开 ~/.claude/keybindings.json文件，添加以下配置：

```json
{
   "voice.toggle": "meta+k",  // Mac: Cmd+K, Windows/Linux: Ctrl+K
   "voice.cancel": "escape"
}
```

保存后生效，现在按Cmd+K即可开始/停止录音。

三、语言配置

3.1、Claude Code支持20种语言，包括中文：

```bash
/config set voice.language zh-CN
```

系统会自动优化对中文编程术语的识别（如"空指针异常"、"协程"、"Jetpack Compose"）。

3.2、Android开发常用语音指令

![图片](assets/47-claude-code-zhongsu-android-kaifa-conghuanjing/02-100002251.png)

3.3、最佳实践

分段输入：长代码分多次输入，每次输入一个逻辑块（如"先定义变量，再写循环，最后返回结果"）

清晰术语：使用标准Android开发术语（如"ViewModel"而非"视图模型"，"LiveData"而非"实时数据"）

上下文提示：先说明当前上下文（如"在 MainActivity 的 onCreate 方法中"），再下达指令

验证修正：语音输入后快速检查代码，如有错误用语音修正（如"把第三行的text改成textView"）

结合Commands：直接用语音调用自定义Command（如"运行 Android 环境诊断"）

3.4、高级技巧

语音注释：用语音编写详细的方法注释和类注释，比打字快得多

调试指令：运行应用时，用语音下达调试指令（如"截取当前屏幕"、"打印变量user的值"）

代码重构：选中代码后，用语音下达重构指令（如"提取这个方法为一个工具类"）

### 7.3、如何使用/schedule或/loop实现Android项目的夜间自动化构建与测试？

一、核心设计思路

采用"本地/loop短期监控 + 云端Routines长期调度"的混合方案：

/loop：本地循环执行，最多3天，适合短期任务（如每小时运行单元测试）

/schedule（已升级为Routines）：云端定时执行，无需开电脑，适合长期任务（如每天凌晨2点夜间构建）

二、落地步骤

2.1、本地/loop短期自动化

/loop命令会在本地创建一个定时任务，按指定频率执行指令，直到手动停止或达到最大次数：

基本语法：

```xml
/loop <频率> <指令>
```

频率支持：1m（1分钟）、30m（30分钟）、1h（1小时）、1d（1天）

2.2、Android开发常用场景

```bash
# 每 30 分钟运行一次单元测试，失败的用例尝试自动修复
/loop 30m ./gradlew testDebugUnitTest，失败的用例尝试修复并重新运行
# 每小时检查一次代码风格，自动格式化
/loop 1h ./gradlew ktlintFormat，然后提交格式化后的代码
# 每天晚上 8 点生成当日开发报告
/loop 1d 生成今日开发报告，包括提交记录、修改文件、剩余任务
```

2.3、管理本地循环任务

```bash
# 列出所有运行中的循环任务
/loop list
# 停止指定循环任务
/loop stop <任务ID>
# 停止所有循环任务
/loop stop all
```

三、云端Routines长期自动化（推荐）

/schedule命令已升级为Routines功能，任务运行在Anthropic云端，无需保持电脑开机，支持定时触发、API 触发和GitHub事件触发：

3.1、创建夜间构建Routine

```bash
/schedule "每天凌晨 2 点执行 Android 夜间构建与测试"
```

Claude Code 会自动创建一个 Routine，并在云端按计划执行。

3.2、夜间构建完整流程配置

在Routine配置页面（浏览器中打开），设置以下执行步骤：

```markdown
## 夜间构建与测试流程
1. 拉取 main 分支最新代码
2. 运行 ./gradlew clean assembleDebug
3. 运行单元测试：./gradlew testDebugUnitTest
4. 运行集成测试：./gradlew connectedDebugAndroidTest（需连接云设备）
5. 运行 Lint 检查：./gradlew lintDebug
6. 生成构建报告和测试报告
7. 若有失败，发送 Slack 通知到
#android
-ci 频道
8. 保存所有报告到 build/reports/ 目录
```

3.3、失败通知配置

集成 Slack MCP，实现构建失败自动通知：

```bash
# 安装 Slack MCP 插件
/plugin install slack-mcp

# 配置 Slack Webhook
/config set slack.webhook "https://hooks.slack.com/services/XXX/YYY/ZZZ"
在Routine中添加失败处理逻辑：
若构建或测试失败：
- 收集错误信息和失败用例
- 调用Slack MCP发送通知：
🚨 夜间构建失败
分支：main
失败步骤：单元测试
失败用例：LoginActivityTest.testLoginSuccess
错误信息：NullPointerException at line 45
```

3.4、管理云端Routines

```bash
# 列出所有 Routines
/routines list
# 暂停指定 Routine
/routines pause <routine-id>
# 恢复指定 Routine
/routines resume <routine-id>
# 删除指定 Routine
/routines delete <routine-id>
```

四、结合Agent Teams并行测试

利用Agent Teams功能，在夜间构建时并行测试多个设备和API版本：

```markdown
## 并行测试配置
1、创建3个测试 Agent：
- API 21 测试 Agent：运行在 Android 5.0 模拟器
- API 29 测试 Agent：运行在 Android 10 模拟器
- API 34 测试 Agent：运行在 Android 14 模拟器
2、三个 Agent 同时运行相同的测试套件
3、汇总所有测试结果，生成兼容性报告
```

### 7.4、如何利用Agent SDK构建Android专用的AI辅助工具库？

一、核心设计思路

使用Claude Code Agent SDK（Python/TypeScript）构建Android专用工具库，封装ADB、Gradle、Android SDK等命令行工具，提供结构化API，然后打包为MCP Server或Claude Code插件，供团队共享使用。

二、落地步骤

2.1、环境准备

安装Agent SDK：

```bash
# TypeScript 版本（推荐）
npm install @anthropic-ai/agent-sdk
# Python 版本
pip install anthropic-agent-sdk
初始化项目：
mkdir android-agent-tools
cd android-agent-tools
npm init -y
```

2.2、创建Android专用工具

以下是几个核心Android工具的实现示例（TypeScript）：

ADB工具封装：

```javascript
   // src/tools/adb.ts
   import { execSync } from 'child_process';
   import { Tool } from '@anthropic-ai/agent-sdk';
   export const adbDevicesTool: Tool = {
     name: 'adb_devices',
     description: '列出所有连接的 Android 设备',
     parameters: {},
     handler: async () => {
       const output = execSync('adb devices', { encoding: 'utf-8' });
       const devices = output
         .split('\n')
         .slice(1)
         .filter(line => line.trim() !== '')
         .map(line => {
           const [id, status] = line.split('\t');
           return { id, status };
         });
       return {
         content: [{
           type: 'text',
           text: 连接的设备：\n${devices.map(d => - ${d.id} (${d.status})).join('\n')}
         }]
       };
     }
   };
   export const adbInstallApkTool: Tool = {
     name: 'adb_install_apk',
     description: '安装 APK 到指定设备',
     parameters: {
       type: 'object',
       properties: {
         apk_path: { type: 'string', description: 'APK 文件路径' },
         device_id: { type: 'string', description: '设备 ID（可选，默认第一个设备）' }
       },
       required: ['apk_path']
     },
     handler: async (args) => {
       const { apk_path, device_id } = args;
       const deviceArg = device_id ? -s ${device_id} : '';
       execSync(adb ${deviceArg} install -r ${apk_path});
       return {
         content: [{ type: 'text', text: APK 安装成功：${apk_path} }]
       };
     }
   };
```

Gradle工具封装：

```go
  // src/tools/gradle.ts
   import { execSync } from 'child_process';
   import { Tool } from '@anthropic-ai/agent-sdk';
   export const gradleBuildTool: Tool = {
     name: 'gradle_build',
     description: '构建 Android 项目',
     parameters: {
       type: 'object',
       properties: {
         variant: { type: 'string', description: '构建变体（debug/release）', default: 'debug' }
       }
     },
     handler: async (args) => {
       const { variant } = args;
       try {
         execSync(./gradlew assemble${variant.charAt(0).toUpperCase() + variant.slice(1)}, {
           encoding: 'utf-8',
           stdio: 'inherit'
         });
         return {
           content: [{ type: 'text', text: 构建成功：${variant} 变体 }]
         };
       } catch (error) {
         return {
           content: [{ type: 'text', text: 构建失败：${error.message} }],
           isError: true
         };
       }
     }
   };
```

布局优化工具封装：

```javascript
  // src/tools/layout-optimizer.ts
   import { readFileSync, writeFileSync } from 'fs';
   import { Tool } from '@anthropic-ai/agent-sdk';
   import { parseStringPromise, Builder } from 'xml2js';
   export const optimizeLayoutTool: Tool = {
     name: 'optimize_layout',
     description: '优化 Android 布局文件，减少层级和过度绘制',
     parameters: {
       type: 'object',
       properties: {
         layout_path: { type: 'string', description: '布局文件路径' }
       },
       required: ['layout_path']
     },
     handler: async (args) => {
       const { layout_path } = args;
       const xml = readFileSync(layout_path, 'utf-8');
       const doc = await parseStringPromise(xml);

       // 优化逻辑：
       // 1. 移除只有一个子视图的 ViewGroup
       // 2. 替换嵌套 LinearLayout 为 ConstraintLayout
       // 3. 移除重复的背景属性

       const builder = new Builder();
       const optimizedXml = builder.buildObject(doc);
       writeFileSync(layout_path, optimizedXml);

       return {
         content: [{ type: 'text', text: 布局优化完成：${layout_path} }]
       };
     }
   };
```

三、打包为MCP Server

将所有工具打包为 MCP Server，供Claude Code调用：

```javascript
// src/index.ts
import { MCPServer } from '@anthropic-ai/agent-sdk';
import { adbDevicesTool, adbInstallApkTool } from './tools/adb';
import { gradleBuildTool } from './tools/gradle';
import { optimizeLayoutTool } from './tools/layout-optimizer';
const server = new MCPServer({
  name: 'android-tools-mcp',
  version: '1.0.0',
  description: 'Android 开发专用工具集'
});
// 注册所有工具
server.registerTool(adbDevicesTool);
server.registerTool(adbInstallApkTool);
server.registerTool(gradleBuildTool);
server.registerTool(optimizeLayoutTool);
// 启动服务器
server.start();
```

四、在Claude Code中配置使用

在~/.claude/settings.json中添加MCP Server配置：

```json
{
  "mcpServers": {
    "android-tools": {
      "command": "node",
      "args": ["/path/to/android-agent-tools/dist/index.js"]
    }
  }
}
```

重启Claude Code后，即可使用所有Android专用工具：

```bash
# 列出连接的设备
使用 adb_devices 工具列出所有设备
# 构建 debug 版本
使用 gradle_build 工具构建 debug 变体
# 优化布局文件
使用 optimize_layout 工具优化 res/layout/activity_main.xml
```

五、发布为Claude Code插件（团队共享）

将工具库打包为Claude Code插件，通过团队插件市场共享：

5.1、创建plugin.json配置文件

```json
{
  "name": "android-developer-tools",
  "version": "1.0.0",
  "description": "Android开发专用AI工具集",
  "author": "Your Team",
  "mcpServers": [
    {
      "name": "android-tools-mcp",
      "command": "node",
      "args": ["dist/index.js"]
    }
  ],
  "commands": [
    {
      "name": "build-android",
      "description": "构建 Android 项目",
      "script": "gradle_build"
    }
  ]
}
```

5.2、推送到团队Git仓库，然后在Claude Code中添加团队插件市场：

```bash
/plugin marketplace add "https://github.com/your-team/claude-plugins.git"
/plugin install android-developer-tools
```

### 7.5、如何在Android项目中应用/ultraplan进行云端计划与协作？

一、核心设计思路

利用Claude Code /ultraplan功能，将复杂的Android功能规划从本地终端转移到云端，使用Opus 4.6模型进行深度分析，生成可交互的网页版计划，支持团队成员内联评论、任务分配，最终可选择云端执行或传回本地执行。

二、落地步骤

2.1、创建Android功能Ultraplan

基本语法：

```bash
/ultraplan <功能描述>
```

Android功能示例：

```bash
/ultraplan为Android应用添加深色模式功能，要求支持Android 10+，包含系统开关联动和应用内开关，适配所有页面
```

2.2、云端规划过程

1、Claude Code会在Anthropic云端启动一个专用规划会话，使用Opus 4.6模型

2、最多可获得30分钟的专用计算时间，全面分析你的代码库

3、本地终端保持可用，你可以继续做其他工作

4、规划完成后，会生成一个浏览器链接，类似：

2.3、Ultraplan生成完成

查看和编辑计划：https://claude.ai/ultraplan/abc123def456

2.4、Ultraplan网页版功能

在浏览器中打开链接，你会看到一个功能丰富的计划页面，包含以下部分：

功能概述：功能目标、技术方案、影响范围、风险评估

任务拆分：按优先级和阶段拆分的详细任务清单

代码变更：需要修改的文件列表和大致变更内容

测试计划：单元测试、集成测试、UI 测试的覆盖范围

时间预估：每个任务的预计完成时间和总工期

三、团队协作与评论

3.1、邀请团队成员

点击页面右上角的 "Share" 按钮

输入团队成员的邮箱地址，设置权限（查看/编辑/评论）

团队成员会收到邮件邀请，点击链接即可访问计划

3.2、内联评论

选中任意文本，点击 "Add comment" 按钮添加评论

支持 @提及团队成员，成员会收到通知

评论可以标记为 "Resolved" 或 "Unresolved"

3.3、任务分配

点击任务旁的 "Assign" 按钮，分配给团队成员

任务状态可设置为 "To Do"、"In Progress"、"Done"

页面会实时显示任务进度

四、执行Ultraplan

计划确认后，有两种执行方式：

4.1、传回本地执行（推荐）

适合需要访问本地开发环境（如本地数据库、模拟器）的场景：

```javascript
  /ultraplan import https://claude.ai/ultraplan/abc123def456
```

Claude Code会将云端计划导入本地会话，然后按计划逐步执行。

4.2、云端直接执行

适合纯代码变更、无需本地依赖的场景：

1、在Ultraplan网页中点击 "Execute in Cloud" 按钮

2、授权Claude Code访问你的GitHub仓库

3、Claude Code会在云端创建一个新分支，按计划修改代码

4、执行完成后，自动创建一个Draft PR，供你审查合并

五、与Git和PR集成

5.1、关联PR

在Ultraplan页面中点击 "Link PR" 按钮

输入PR链接，将计划与PR关联

PR 状态会实时同步到Ultraplan页面

5.2、PR描述自动生成

Ultraplan会自动生成详细的PR描述，包括：

1、功能概述

2、变更文件列表

3、测试结果

4、相关任务链接

5、你可以直接复制到PR描述中

**六、Android项目Ultraplan最佳实践**

明确需求边界：在功能描述中明确需求范围，避免规划过于宽泛

指定技术栈：明确要求使用的技术（如"使用Jetpack Compose实现"、"使用Kotlin协程"）

考虑兼容性：明确支持的最低Android版本和设备类型

包含测试要求：明确测试覆盖范围和验收标准

定期同步：执行过程中定期同步进度到 Ultraplan，保持计划与实际一致

八、Claude Code重塑Android开发总结

Claude Code为Android开发带来了前所未有的效率提升，它不仅仅是一个代码生成工具，更是一个能够理解Android生态、融入开发流程、支持团队协作的智能开发平台，通过本文的系统性梳理，我们可以看到Claude Code在Android开发全流程中的巨大价值。

1、在基础层面，通过合理配置.claude目录结构、CLAUDE.md和settings.json，我们可以让Claude Code快速理解Android项目的架构和规范，为后续的智能辅助奠定基础。

2、在核心能力层面，Agents、Commands和Skills三大支柱让我们能够将Android开发中的最佳实践固化为可复用的智能组件，从Jetpack Compose组件生成到Retrofit网络层封装，从单元测试模板到Gradle插件开发，都能实现一键式自动化，Hooks与MCP协议的引入更是Claude Code的杀手锏，它打破了AI与开发工具之间的壁垒，让Claude Code能够直接与ADB、Android Studio、Chrome DevTools等工具进行交互，实现构建前自动检查、构建后自动安装、Logcat日志智能分析、Profiler数据解读等高级功能。

3、在团队协作层面，Claude Code支持Agents/Commands/Skills的版本控制和共享，配合多Agent团队和PR自动审查能力，能够显著提升团队的开发效率和代码质量。

当然，Claude Code在Android开发中的应用还处于快速发展阶段，还有更多的可能性等待我们去探索，随着MCP生态的不断丰富和Agent SDK的持续完善，未来我们将看到更多针对Android开发的专用AI工具和解决方案，作为开发者，我们应该积极拥抱这一技术变革，将AI作为自己的"智能副驾"，不断提升自己的核心竞争力，希望本文能够为你在Android项目中落地Claude Code提供清晰的路线图和实用的参考，现在就开始动手，在你的Android项目中初始化Claude Code配置，体验AI驱动的开发新范式吧！
