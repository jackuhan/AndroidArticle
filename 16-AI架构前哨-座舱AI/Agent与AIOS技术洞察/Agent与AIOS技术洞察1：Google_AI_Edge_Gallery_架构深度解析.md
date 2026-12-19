原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247483692&idx=1&sn=4e74b981c4a5ba6d67b24a32f34e43d3&chksm=f47f3d2ec308b4383cab618b3da0db1f073bf95b410d163df07d0d381bbf682d6731f2109876

# Agent与AIOS技术洞察1：Google AI Edge Gallery 架构深度解析

公众号：AI架构前哨 | 发布时间：2026-04-19 21:30

![封面图](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_14.jpg)


# Google AI Edge Gallery 架构深度解析

> **时间**：2026 年 4 月 7 日**仓库**：google-ai-edge/gallery (18k stars, Kotlin 91%)**版本**：v1.0.11**定位**：展示端侧 ML/GenAI 能力的参考应用，100% 本地推理，零云端依赖

---

## 目录

- 1. 项目概览与核心能力
- 2. 整体技术架构

- 2.1 架构分层总览
- 2.2 工程目录结构
- 2.3 模块依赖关系图

- 3. 模型管理与部署机制

- 3.1 模型数据模型定义
- 3.2 模型 Allowlist 远程配置
- 3.3 模型下载与本地存储
- 3.4 自定义模型导入

- 4. 本地推理运行时

- 4.1 LiteRT-LM 集成架构
- 4.2 Engine + Conversation 双层模型
- 4.3 多后端加速策略 (CPU/GPU/NPU)
- 4.4 Thinking Mode 实现机制
- 4.5 推理全链路时序

- 5. Skills 系统深度解析

- 5.1 Skills 的设计理念
- 5.2 三类 Skill 实现路径
- 5.3 SKILL.md 解析机制
- 5.4 SkillManagerViewModel 核心流程
- 5.5 Skill 注入 System Prompt 的机制
- 5.6 Skill 的加载来源与生命周期

- 6. Function Calling 机制深度解析

- 6.1 两套 Function Calling 架构
- 6.2 Agent Skills Function Calling (Prompt-Driven)
- 6.3 Mobile Actions Function Calling (Native Tool API)
- 6.4 Android 系统接口调用方式
- 6.5 AgentAction 异步通信机制

- 7. 自定义任务扩展框架 (CustomTask)

- 7.1 CustomTask 抽象接口
- 7.2 已实现的 CustomTask 一览
- 7.3 Hilt 依赖注入与模块化

- 8. 关键设计模式与技术亮点

- 9. 总结：全链路架构视图

---

## 1. 项目概览与核心能力

Google AI Edge Gallery 是 Google 官方开源的**端侧 AI 应用参考实现**，以 LLM 推理为核心，展示了如何在移动设备上运行大语言模型并与系统能力对接。

**核心定位**：不是一个 SDK 或框架，而是一个**完整的生产级参考应用**，集合了模型管理、推理引擎、工具调用、技能扩展等端侧 AI 应用的全套架构模式。

### 核心功能矩阵

| 功能 | 说明 | 底层技术 |
| --- | --- | --- |
| **Agent Skills** | LLM + 可扩展技能系统，动态加载模块化能力 | Skills System + WebView + Intent |
| **AI Chat** | 多轮对话 + Thinking Mode 推理过程可视化 | LiteRT-LM Conversation API |
| **Ask Image** | 多模态视觉理解（识物、解题、图片描述） | LiteRT-LM Vision Backend |
| **Audio Scribe** | 语音实时转写和翻译 | LiteRT-LM Audio Backend |
| **Prompt Lab** | 单轮提示词调试，精细控制 temperature/topK 等参数 | LiteRT-LM 参数配置 |
| **Mobile Actions** | LLM 驱动的设备操作自动化 | FunctionGemma 270m + Native Tool API |
| **Tiny Garden** | 自然语言驱动的虚拟花园游戏 | FunctionGemma 270m |
| **Model Management** | HuggingFace 集成、下载管理、基准测试 | Allowlist + WorkManager |
| **Benchmark** | 硬件性能基准测试（延迟、吞吐量） | LiteRT-LM Benchmark |

**平台要求**：Android 12+ (minSdk=31)，arm64-v8a

---

## 2. 整体技术架构

### 2.1 架构分层总览

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_01.png)

### 2.2 工程目录结构

```
Android/src/app/src/main/java/com/google/ai/edge/gallery/
├── GalleryApp.kt                  // Compose 入口
├── GalleryApplication.kt          // Application 类
├── MainActivity.kt                // Activity 入口
├── Analytics.kt                   // 分析埋点
├── FcmMessagingService.kt         // Firebase 推送服务
│
├── common/                        // 通用工具类 / Age 验证
│
├── customtasks/                   // ★ 核心: 可扩展任务系统
│   ├── agentchat/                 // Agent Skills 任务 (技能系统)
│   │   ├── AgentChatTaskModule.kt     // Task 定义 + Hilt 注册
│   │   ├── AgentChatScreen.kt         // Compose UI
│   │   ├── AgentTools.kt             // ★ 工具函数: load_skill/run_js/run_intent
│   │   ├── SkillManagerViewModel.kt   // ★ 技能管理: SKILL.md 解析/存储/选择
│   │   ├── IntentHandler.kt          // Android Intent 分发
│   │   ├── AddSkillFromUrlDialog.kt   // 从 URL 添加技能
│   │   ├── AddSkillFromFeaturedListBottomSheet.kt
│   │   ├── AddSkillFromLocalImportDialog.kt
│   │   ├── SkillManagerBottomSheet.kt
│   │   ├── SkillTesterBottomSheet.kt
│   │   └── ...
│   ├── mobileactions/             // Mobile Actions 任务
│   │   ├── Actions.kt                // Action 类型枚举 + 数据类
│   │   ├── MobileActionsTools.kt     // ★ @Tool 注解的原生工具函数
│   │   ├── MobileActionsViewModel.kt // ★ 系统接口调用 (闪光灯/联系人/邮件等)
│   │   ├── MobileActionsTask.kt      // Task + SystemPrompt 定义
│   │   ├── MobileActionsScreen.kt
│   │   └── MobileActionsModule.kt
│   ├── tinygarden/                // Tiny Garden 迷你游戏
│   ├── common/                    // CustomTask 通用接口
│   └── examplecustomtask/         // 开发者自定义 Task 示例
│
├── data/                          // 数据层
│   ├── Model.kt                   // ★ 模型数据类 (name/url/size/runtime/configs)
│   ├── ModelAllowlist.kt          // 模型白名单远程配置
│   ├── SkillAllowlist.kt          // 技能白名单远程配置
│   ├── Tasks.kt                   // 内置任务定义
│   ├── Categories.kt              // 任务分类 (LLM 等)
│   ├── Config.kt                  // 推理参数配置 (temperature/topK/topP/maxTokens)
│   ├── Types.kt                   // RuntimeType, Accelerator 等枚举
│   ├── DataStoreRepository.kt     // 持久化存储 (ProtoBuf DataStore)
│   ├── DownloadRepository.kt      // 下载管理
│   └── Consts.kt                  // 常量
│
├── runtime/                       // 推理运行时抽象层
│   ├── LlmModelHelper.kt         // ★ 推理接口定义
│   └── ModelHelperExt.kt          // 运行时类型扩展
│
├── ui/                            // UI 层 (Jetpack Compose)
│   ├── home/                      // 首页
│   ├── llmchat/                   // ★ LLM Chat 推理核心
│   │   ├── LlmChatModelHelper.kt     // ★ LiteRT-LM 实际集成实现
│   │   ├── LlmChatScreen.kt
│   │   ├── LlmChatViewModel.kt
│   │   └── LlmChatTaskModule.kt
│   ├── llmsingleturn/             // 单轮对话 / Prompt Lab
│   ├── benchmark/                 // 性能基准测试
│   ├── modelmanager/              // 全局模型管理
│   ├── navigation/                // 导航
│   ├── common/                    // 通用 UI 组件
│   ├── icon/                      // 图标
│   └── theme/                     // 主题
│
├── di/                            // Hilt 依赖注入模块
└── worker/                        // WorkManager 后台下载
```

### 2.3 模块依赖关系图

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_02.png)

---

## 3. 模型管理与部署机制

### 3.1 模型数据模型定义

`Model.kt` 是整个应用的**模型元数据核心**，定义了模型从发现到运行所需的全部信息：

```
data class Model(
    val name: String,                          // 唯一标识 (不含"/")
    val displayName: String = "",              // 显示名称
    val info: String = "",                     // 描述 (支持 Markdown)
    val configs: List<Config> = listOf(),      // 可配置参数 (temperature/topK 等)
    val learnMoreUrl: String = "",             // 详情链接
    val bestForTaskIds: List<String> = listOf(), // 最佳匹配任务
    val minDeviceMemoryInGb: Int? = null,      // 最低内存要求

    // 下载相关
    val url: String = "",                      // HuggingFace 下载 URL
    val sizeInBytes: Long = 0L,                // 文件大小
    val downloadFileName: String = "_",        // 本地文件名
    val version: String = "_",                 // 版本号
    val extraDataFiles: List<ModelDataFile> = listOf(), // 附加数据文件

    // 运行时相关
    val isLlm: Boolean = false,                // 是否为 LLM
    val runtimeType: RuntimeType = RuntimeType.UNKNOWN, // 运行时类型
    val localFileRelativeDirPathOverride: String = "",  // 本地文件路径覆盖

    // LLM 特有
    val llmPromptTemplates: List<PromptTemplate> = listOf(),
    val llmSupportImage: Boolean = false,      // 支持图片输入
    val llmSupportAudio: Boolean = false,      // 支持音频输入
    val llmSupportThinkingMode: Boolean = false, // 支持 Thinking Mode
)
```

**本地存储路径规则**：

```
{context.getExternalFilesDir}/{normalizedName}/{version}/{downloadFileName}
例如: /storage/emulated/0/Android/data/com.google.ai.edge.gallery/files/gemma-4-4b/v1/model.litertlm
```

**运行时类型枚举**：

```
enum class RuntimeType {
    UNKNOWN,
    LITERT_LM,   // LiteRT-LM 推理引擎
}
```

### 3.2 模型 Allowlist 远程配置

Gallery 采用**远程 Allowlist + 本地合并**的模型管理策略：

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_03.png)

**设计亮点**：

- 模型列表与 App 版本解耦——Google 可随时更新可用模型列表而无需发布新版 APK
- 支持 HuggingFace OAuth 认证——gated model (如 Gemma) 需要用户授权后才能下载
- 带有 `minDeviceMemoryInGb` 检查——根据设备内存自动提示是否可运行

### 3.3 模型下载与本地存储

```
用户点击下载
  → DownloadRepository 创建 WorkManager 任务
  → 后台下载 (支持断点续传: gzip-identity 请求头)
  → 下载进度回调 → UI 更新 (receivedBytes/totalBytes/bytesPerSecond/remainingMs)
  → 下载完成 → 模型状态更新为 SUCCEEDED
  → [如果是 zip] → 自动解压到 unzipDir
  → 模型就绪，可进入推理
```

**状态机**：

```
NOT_DOWNLOADED → IN_PROGRESS → [UNZIPPING] → SUCCEEDED
                      ↓
                   FAILED
                      ↓
              PARTIALLY_DOWNLOADED (可恢复)
```

### 3.4 自定义模型导入

Gallery 支持用户导入自己的模型：

1. **本地推送**：通过 `adb push` 将 `.litertlm` 文件推送到设备外部存储
2. **设置路径覆盖**：使用 `localFileRelativeDirPathOverride` 告诉 App 模型位置
3. **HuggingFace 导入**：直接输入 HuggingFace 模型 URL，App 自动识别并下载

---

## 4. 本地推理运行时

### 4.1 LiteRT-LM 集成架构

Gallery 的推理核心基于 **LiteRT-LM SDK**（Google 开源的端侧 LLM 推理框架），通过两层封装实现：

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_04.png)

**接口定义** (`LlmModelHelper.kt`)：

```
interface LlmModelHelper {
    fun initialize(context, model, supportImage, supportAudio,
                   onDone, systemInstruction, tools,
                   enableConversationConstrainedDecoding, coroutineScope)
    fun resetConversation(model, supportImage, supportAudio,
                         systemInstruction, tools,
                         enableConversationConstrainedDecoding)
    fun cleanUp(model, onDone)
    fun runInference(model, input, resultListener, cleanUpListener,
                    onError, images, audioClips, coroutineScope, extraContext)
    fun stopResponse(model)
}
```

### 4.2 Engine + Conversation 双层模型

LiteRT-LM 采用 **Engine（引擎）+ Conversation（会话）** 的双层抽象：

```
// LlmChatModelHelper.initialize() 核心逻辑：

// 第 1 步: 构建 Engine 配置
val engineConfig = EngineConfig(
    modelPath = model.getPath(context),       // .litertlm 文件路径
    backend = preferredBackend,                // CPU / GPU / NPU
    visionBackend = visionBackend,             // 视觉后端 (图片输入)
    audioBackend = Backend.CPU(),              // 音频后端 (始终 CPU)
    maxNumTokens = maxTokens,                  // 最大 token 数
    cacheDir = cacheDir,                       // 缓存目录
)

// 第 2 步: 创建 Engine (加载模型到内存)
val engine = Engine(engineConfig)
engine.initialize()

// 第 3 步: 创建 Conversation (推理会话)
val conversation = engine.createConversation(
    ConversationConfig(
        samplerConfig = SamplerConfig(topK, topP, temperature),
        systemInstruction = systemInstruction,
        tools = tools,  // 注册的 Tool 函数列表
    )
)

// 第 4 步: 保存实例到 Model 对象
model.instance = LlmModelInstance(engine, conversation)
```

**设计关键**：

- **Engine 重，Conversation 轻**——Engine 负责模型加载（耗时），Conversation 仅管理会话状态（轻量）
- **重置会话不需要重新加载模型**——`resetConversation()` 只关闭旧 Conversation，基于同一 Engine 创建新 Conversation
- **工具注册时机**——Tools 在创建 Conversation 时注入，支持 Constrained Decoding 确保 LLM 输出合法的函数调用格式

### 4.3 多后端加速策略 (CPU/GPU/NPU)

Gallery 支持用户在 UI 中切换推理加速后端：

```
val preferredBackend = when (accelerator) {
    Accelerator.CPU.label -> Backend.CPU()
    Accelerator.GPU.label -> Backend.GPU()
    Accelerator.NPU.label -> Backend.NPU(
        nativeLibraryDir = context.applicationInfo.nativeLibraryDir
    )
    else -> Backend.CPU()
}
```

| 后端 | 底层实现 | 适用场景 | 特殊行为 |
| --- | --- | --- | --- |
| **CPU** | XNNPACK | 兼容性最广 | 默认后端 |
| **GPU** | ML Drift (OpenCL/Vulkan) | 大模型推理加速 | 默认推荐 |
| **NPU** | QNN / NeuroPilot | 旗舰设备，延迟最低 | SamplerConfig 设为 null (NPU 内置) |

**NPU 特殊处理**：当后端为 NPU 时，`SamplerConfig` 传 `null`——因为 NPU 硬件上已实现 sampler，无需软件侧再做 Top-K/Top-P 采样。

### 4.4 Thinking Mode 实现机制

Thinking Mode 让用户看到 LLM 的"思考过程"（chain-of-thought），这是 Gemma 4 模型的新特性：

```
Model.kt:
  val llmSupportThinkingMode: Boolean = false  // 模型是否支持 Thinking Mode

LlmChatModelHelper.kt:
  → 启用后通过 LiteRT-LM ExperimentalFlags 控制
  → 推理响应中区分 "thinking" 和 "output" 部分
  → UI 层分别渲染: thinking 部分折叠/展开, output 正常显示
```

### 4.5 推理全链路时序

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_05.png)

---

## 5. Skills 系统深度解析

### 5.1 Skills 的设计理念

Skills 是 Gallery 最有特色的架构设计——将 LLM 从"对话机器人"**升级为可扩展的 Agent**。

**核心理念**：

- **模块化能力扩展**：每个 Skill 是一个独立的"能力包"，定义了 LLM 可以使用的新工具
- **动态发现与加载**：Skill 通过 SKILL.md 文件描述，LLM 在运行时根据用户意图自动选择相关 Skill
- **沙盒执行**：端侧 LLM 不能像云端 LLM 那样执行 Python 脚本——Gallery 通过**WebView** 和**Android Intent** 两条路径解决

### 5.2 三类 Skill 实现路径

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_06.png)

### 5.3 SKILL.md 解析机制

每个 Skill 的核心是一个 `SKILL.md` 文件，包含标准化的 frontmatter + 指令：

```
---
name: my-skill
description: 技能描述 (LLM 用此判断是否触发)
metadata:
  require-secret: true
  require-secret-description: 请输入你的 API Key
  homepage: https://github.com/your-project
---

# 技能指令 (Instructions)

这里写 LLM 执行该技能时应遵循的具体步骤...
```

**解析代码** (`SkillManagerViewModel.convertSkillMdToProto()`)：

```
fun convertSkillMdToProto(mdContent: String, ...): Pair<Skill?, List<String>> {
    val parts = mdContent.split("---")          // 按 --- 分割
    // parts[0]: 空 (--- 之前)
    // parts[1]: frontmatter (name/description/metadata)
    // parts[2+]: instructions (LLM 指令)

    val header = parts[1].trim()
    // 逐行解析 name, description, metadata 字段

    val instructions = parts.drop(2).joinToString("---").trim()
    // instructions 可以包含 --- (因为只取前两个 --- 分隔符)

    return Pair(Skill.newBuilder()
        .setName(name)
        .setDescription(description)
        .setInstructions(instructions)
        .setBuiltIn(builtIn)
        .setSelected(selected)
        .setRequireSecret(requireSecret)
        .build(), errors)
}
```

### 5.4 SkillManagerViewModel 核心流程

`SkillManagerViewModel` (1140 行) 是技能系统的大脑，管理技能的**全生命周期**：

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_07.png)

**技能来源管理**：

| 来源 | 存储位置 | 加载方式 |
| --- | --- | --- |
| **Built-in** | assets/skills/ (APK 内) | 读取 assets 目录 |
| Featured (社区推荐) | GitHub Discussions | SKILL_ALLOWLIST_URL 远程拉取 |
| **URL 导入** | 远程 URL | fetch SKILL.md + scripts |
| **本地导入** | context.filesDir/skills/ | 从设备文件系统拷贝 |

### 5.5 Skill 注入 System Prompt 的机制

Skills 的核心连接点——将技能信息注入 LLM 的 System Prompt：

**System Prompt 模板** (定义在 `AgentChatTaskModule.kt`)：

```
You are an AI assistant that helps users by answering questions and completes
tasks using skills. For EVERY new task or request, you MUST execute the
following steps in exact order:

1. First, find the most relevant skill from the following list:

___SKILLS___                    ← 占位符，运行时替换

2. If a relevant skill exists, use the `load_skill` tool to read its
   instructions.

3. Follow the skill's instructions exactly to complete the task.
```

**运行时替换逻辑** (`SkillManagerViewModel.getSystemPrompt()`)：

```
fun getSystemPrompt(baseSystemPrompt: String): Contents {
    val selectedSkills = getSelectedSkillsNamesAndDescriptions()
    // 生成格式:
    // # Skill name: skill_name_1
    // ## Description: skill_description_1
    // ------
    // # Skill name: skill_name_2
    // ## Description: skill_description_2
    // ------

    val systemPrompt = baseSystemPrompt.replace("___SKILLS___", selectedSkills)
    return Contents.of(systemPrompt)
}
```

**关键设计决策**：

- System Prompt 中只注入技能的 **name 和 description**（摘要信息），不注入完整 instructions
- 完整 instructions 通过 `load_skill` 工具**按需加载**——只有当 LLM 决定使用某个技能时才加载
- 这种"两阶段加载"设计显著**节省了 context window**，避免所有技能指令同时占满上下文

### 5.6 Skill 的加载来源与生命周期

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_08.png)

---

## 6. Function Calling 机制深度解析

### 6.1 两套 Function Calling 架构

Gallery 有**两套独立的 Function Calling 机制**，分别面向不同场景：

|  | **Agent Skills (AgentTools)** | **Mobile Actions (MobileActionsTools)** |
| --- | --- | --- |
| **驱动方式** | Prompt-Driven (System Prompt 指导 LLM 输出工具调用) | Native Tool API (LiteRT-LM @Tool 注解自动生成工具描述) |
| **模型要求** | 任意 LLM (通过 Constrained Decoding 约束) | 专用微调模型 (FunctionGemma 270m) |
| **工具注册** | load_skill / run_js / run_intent 三个通用 Tool | 每个系统操作一个 @Tool 注解函数 |
| **调用机制** | LLM → AgentTools → SkillManager/WebView/IntentHandler | LLM → LiteRT-LM Tool Dispatch → MobileActionsTools callback |
| **输出处理** | 解析 JS 返回的 JSON (result/image/webview/error) | 直接执行 Android Intent |
| **适用场景** | 通用扩展 (网络 API、计算、可视化等) | 系统操作 (闪光灯、联系人、日历等) |

### 6.2 Agent Skills Function Calling (Prompt-Driven)

`AgentTools.kt` 定义了三个核心 Tool 函数，注册到 LiteRT-LM：

```
AgentTools 注册的 Tools:
├── load_skill(skillName)           → 加载技能的完整 instructions
├── run_js(skillName, scriptName, data) → 在 WebView 中执行 JS
└── run_intent(intent, parameters)  → 通过 IntentHandler 执行系统操作
```

**调用链路 (以 JS Skill 为例)**：

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_09.png)

### 6.3 Mobile Actions Function Calling (Native Tool API)

`MobileActionsTools.kt` 使用 LiteRT-LM 的 **@Tool / @ToolParam 注解系统**：

```
class MobileActionsTools(val onFunctionCalled: (Action) -> Unit): Toolset {

    @Tool(description = "Turns on the flashlight.")
    fun turnOnFlashlight(): Map<String, String> {
        onFunctionCalled(FlashlightOnAction())
        return mapOf("result" to "success")
    }

    @Tool(description = "Creates a new contact.")
    fun createContact(
        @ToolParam(description = "The first name") firstName: String,
        @ToolParam(description = "The last name") lastName: String,
        @ToolParam(description = "The phone number") phoneNumber: String,
        @ToolParam(description = "The email address") email: String,
    ): Map<String, String> {
        onFunctionCalled(CreateContactAction(firstName, lastName, phoneNumber, email))
        return mapOf("result" to "success", ...)
    }

    @Tool(description = "Sends an email.")
    fun sendEmail(
        @ToolParam(description = "Recipient email") to: String,
        @ToolParam(description = "Subject") subject: String,
        @ToolParam(description = "Body") body: String,
    ): Map<String, String> { ... }

    @Tool(description = "Shows a location on the map.")
    fun showLocationOnMap(
        @ToolParam(description = "The location") location: String
    ): Map<String, String> { ... }

    @Tool(description = "Opens the WiFi settings.")
    fun openWifiSettings(): Map<String, String> { ... }

    @Tool(description = "Creates a new calendar event.")
    fun createCalendarEvent(
        @ToolParam(description = "Date/time YYYY-MM-DDTHH:MM:SS") datetime: String,
        @ToolParam(description = "Event title") title: String,
    ): Map<String, String> { ... }
}
```

**调用链路**：

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_10.png)

### 6.4 Android 系统接口调用方式

Gallery 通过两种方式调用 Android 系统接口：

**方式 A: CameraManager 直接调用 (无 Intent)**

```
// 闪光灯控制
val cameraManager = context.getSystemService(Context.CAMERA_SERVICE) as CameraManager
for (id in cameraManager.cameraIdList) {
    val characteristics = cameraManager.getCameraCharacteristics(id)
    val isFlashAvailable = characteristics.get(FLASH_INFO_AVAILABLE) ?: false
    if (isFlashAvailable) {
        cameraManager.setTorchMode(id, isEnabled)
        break
    }
}
```

**方式 B: Android Intent 跳转 (跨应用)**

| 操作 | Android Intent |
| --- | --- |
| **发送邮件** | Intent(ACTION_SEND) + EXTRA_EMAIL / EXTRA_SUBJECT / EXTRA_TEXT |
| **创建联系人** | Intent(ContactsContract.Intents.Insert.ACTION) |
| **打开地图** | Intent(ACTION_VIEW) + "geo:0,0?q=$encodedLocation".toUri() |
| **打开 WiFi** | Intent(Settings.ACTION_WIFI_SETTINGS) |
| **创建日历事件** | Intent(ACTION_INSERT) + CalendarContract.Events.CONTENT_URI |
| **发送短信** | Intent(ACTION_VIEW) + "sms:$phone".toUri() |

**方式 C: IntentHandler (Agent Skills 的 Intent 分发)**

`IntentHandler.kt` 是 Agent Skills 系统的 Intent 路由器，通过 JSON 参数动态分发：

```
object IntentHandler {
    fun handleAction(context: Context, action: String, parameters: String): Boolean {
        when (action) {
            "send_email" -> {
                val params = moshi.adapter(SendEmailParams::class.java).fromJson(parameters)
                val intent = Intent(Intent.ACTION_SEND).apply {
                    type = "text/plain"
                    putExtra(Intent.EXTRA_EMAIL, arrayOf(params.extra_email))
                    putExtra(Intent.EXTRA_SUBJECT, params.extra_subject)
                    putExtra(Intent.EXTRA_TEXT, params.extra_text)
                }
                context.startActivity(intent)
                returntrue
            }
            "send_text_message" -> { ... }
            else -> returnfalse
        }
    }
}
```

### 6.5 AgentAction 异步通信机制

AgentTools 和 UI 层之间通过 **Channel + CompletableDeferred** 实现异步通信：

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_11.png)

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_12.png)

**关键类型**：

- `SkillProgressAgentAction`：进度更新（加载技能/调用脚本）
- `CallJsAgentAction`：请求 UI 层创建 WebView 并执行 JS，返回 `CompletableDeferred<String>`
- `AskInfoAgentAction`：请求用户输入（Secret/API Key），返回 `CompletableDeferred<String>`

---

## 7. 自定义任务扩展框架 (CustomTask)

### 7.1 CustomTask 抽象接口

Gallery 设计了可扩展的 **CustomTask** 框架，允许开发者添加新的 AI 任务类型：

```
interface CustomTask {
    val task: Task                             // 任务元数据
    fun initializeModelFn(context, coroutineScope, model, onDone)// 初始化模型
    fun cleanUpModelFn(context, coroutineScope, model, onDone)     // 清理资源
    @Composablefun MainScreen(data: Any)      // Compose UI 入口
}

dataclass Task(
    val id: String,                            // 任务唯一 ID
    val label: String,                         // 显示名称
    val category: Category,                    // 分类 (LLM 等)
    val iconVectorResourceId: Int,             // 图标
    val defaultSystemPrompt: String,           // 默认 System Prompt
    val tools: List<ToolProvider>,             // 工具列表
    val docUrl: String,                        // 文档链接
    val sourceCodeUrl: String,                 // 源码链接
    // ...
)
```

### 7.2 已实现的 CustomTask 一览

| Task | 描述 | 模型 | 特殊能力 |
| --- | --- | --- | --- |
| **AgentChatTask** | Agent Skills 交互 | 通用 LLM (Gemma 4 等) | Skills + JS + Intent |
| **MobileActionsTask** | 设备操作自动化 | FunctionGemma 270m | @Tool 注解原生调用 |
| **TinyGardenTask** | 文本花园游戏 | FunctionGemma 270m | 游戏逻辑 |
| **ExampleCustomTask** | 开发者示例 | 任意 | 模板代码 |
| LlmChatTask (内置) | 通用对话 | 任意 LLM | Chat + Thinking |
| LlmSingleTurnTask (内置) | Prompt Lab | 任意 LLM | 单轮测试 |

### 7.3 Hilt 依赖注入与模块化

每个 CustomTask 通过 **Hilt Multibinding** 注册到全局任务集合：

```
@Module
@InstallIn(SingletonComponent::class)
internal object AgentChatTaskModule {
    @Provides
    @IntoSet
    fun provideTask(task: AgentChatTask): CustomTask = task
}
```

**效果**：App 启动时，Hilt 自动收集所有 `@IntoSet` 注册的 `CustomTask`，形成完整的任务列表——添加新任务只需创建 `CustomTask` 实现 + Hilt Module，无需修改已有代码。

---

## 8. 关键设计模式与技术亮点

### 8.1 技术栈清单

| 技术 | 用途 | 说明 |
| --- | --- | --- |
| Kotlin (91%) | 主语言 | 全 Kotlin 项目 |
| **Jetpack Compose** | UI 框架 | Material3, Navigation Compose |
| **LiteRT-LM SDK** | 推理引擎 | Engine/Conversation/SamplerConfig |
| **Hilt** | 依赖注入 | CustomTask Multibinding 模块化 |
| ProtoBuf (Lite) | 数据序列化 | Skill/Settings/UserData 持久化 |
| **DataStore** | 持久化存储 | 替代 SharedPreferences |
| **WorkManager** | 后台下载 | 模型下载 + 断点续传 |
| **Moshi** | JSON 解析 | Tool 调用参数/结果序列化 |
| **WebView** | JS 执行沙盒 | JS Skill 运行环境 |
| **HuggingFace OAuth** | 模型认证 | Gated 模型下载授权 |
| **Firebase Cloud Messaging** | 推送 | 新模型/版本通知 |

### 8.2 六大设计亮点

```
1. 两阶段 Skill 加载 (节省 Context Window)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
System Prompt 仅包含 skill name + description (摘要)
LLM 按需调用 load_skill 加载完整 instructions
→ 避免所有技能指令同时占满 context window

2. WebView 作为 JS 沙盒执行环境
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
端侧 LLM 无法像云端 LLM 执行 Python
→ 利用 Android WebView 作为轻量 JS 运行时
→ 支持 fetch() / WebAssembly / CDN 库 / 完整 Web API
→ 通过 window.ai_edge_gallery_get_result() 约定返回格式

3. Constrained Decoding (约束解码)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Agent Skills 启用 enableConversationConstrainedDecoding
→ LiteRT-LM 在解码时约束输出格式
→ 确保 LLM 严格按 Tool Call 格式输出
→ 避免格式错误导致工具调用失败

4. Engine 重用 + Conversation 轻量重置
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
加载模型 (大操作) 和创建会话 (小操作) 分离
→ 切换技能/重置对话不需要重新加载模型
→ 只需 close 旧 Conversation + createConversation

5. CustomTask Multibinding (零修改扩展)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Hilt @IntoSet + CustomTask 接口
→ 新任务只需实现接口 + 注册 Module
→ 不需要修改任何已有代码
→ 符合开闭原则

6. Secret 安全传递 (不经过 LLM)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
JS Skill 需要 API Key 时:
→ 弹出原生 Android 对话框 (不在 prompt 中传递)
→ Secret 直接传给 WebView JS 函数的第二个参数
→ 存入加密 DataStore，下次自动读取
→ 避免 API Key 被 prompt 注入攻击泄露
```

---

## 9. 总结：全链路架构视图

![](Agent与AIOS技术洞察1：Google_AI_Edge_Gallery_架构深度解析_img_13.png)

---

> **核心结论**：Google AI Edge Gallery 不仅是 LiteRT-LM 的"演示 App"，更是一套**完整的端侧 Agent 架构参考实现**。其 Skills 系统的两阶段加载设计、WebView JS 沙盒执行、Constrained Decoding 工具调用、CustomTask 可扩展框架，构成了一套可复制的端侧 AI Agent 工程模式。