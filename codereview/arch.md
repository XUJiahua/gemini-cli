# Gemini CLI 架构设计文档

> 本文档详细分析 Gemini CLI 项目的整体架构、核心模块、数据流和设计模式。

## 目录

- [一、整体架构模式](#一整体架构模式)
- [二、核心模块详解](#二核心模块详解)
- [三、关键数据流](#三关键数据流)
- [四、关键设计模式](#四关键设计模式)
- [五、性能优化策略](#五性能优化策略)
- [六、安全性设计](#六安全性设计)
- [七、测试策略](#七测试策略)

---

## 一、整体架构模式

Gemini CLI 采用 **分层架构 + 插件系统** 的设计模式，遵循关注点分离原则。

### 架构分层图

```
┌─────────────────────────────────────────────────────────────┐
│                      用户交互层 (CLI)                          │
│                   packages/cli/                               │
│  - Terminal UI (Ink/React)                                   │
│  - 用户输入处理                                                │
│  - 渲染和显示                                                 │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────────────────┐
│                   业务逻辑层 (Core)                            │
│                   packages/core/                              │
│  ┌────────────┬──────────────┬─────────────┬──────────────┐│
│  │ Client     │ Tool System  │ Agent System│ Services     ││
│  │ GeminiChat │ Tool Registry│ Executor    │ File/Git/... ││
│  │ Scheduler  │ Tool         │ Invocation  │ Compression  ││
│  └────────────┴──────────────┴─────────────┴──────────────┘│
└────────────────────┬────────────────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────────────────┐
│                   基础设施层                                   │
│  ┌──────────────┬──────────────┬──────────────────────────┐│
│  │ Policy Engine│ Message Bus  │ Config & Settings        ││
│  │ (权限控制)    │ (消息总线)    │ (配置管理)                ││
│  └──────────────┴──────────────┴──────────────────────────┘│
└────────────────────┬────────────────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────────────────┐
│                   外部集成层                                   │
│  - Gemini API (Google GenAI SDK)                             │
│  - MCP Servers (Model Context Protocol)                     │
│  - IDE Integration (VS Code, Zed)                           │
│  - Sandboxing (Docker/Podman/Seatbelt)                      │
└─────────────────────────────────────────────────────────────┘
```

### 包结构

```
packages/
├── cli/                    # 前端 UI 层
│   ├── src/
│   │   ├── gemini.tsx     # 主入口
│   │   ├── ui/            # React 组件
│   │   ├── config/        # CLI 配置
│   │   └── utils/         # UI 工具
│   └── package.json
│
├── core/                   # 后端逻辑层
│   ├── src/
│   │   ├── core/          # 核心逻辑
│   │   ├── tools/         # 工具系统
│   │   ├── agents/        # Agent 系统
│   │   ├── services/      # 服务层
│   │   ├── config/        # Core 配置
│   │   ├── policy/        # 策略引擎
│   │   └── mcp/           # MCP 集成
│   └── package.json
│
├── vscode-ide-companion/  # VS Code 扩展
├── a2a-server/            # A2A 服务器 (实验性)
└── test-utils/            # 测试工具
```

---

## 二、核心模块详解

### 2.1 CLI 层 (packages/cli/)

#### 主入口流程

**文件**：`packages/cli/src/gemini.tsx`

**启动流程**：

```typescript
main()
  ├── setupUnhandledRejectionHandler()     // 全局错误处理
  ├── loadSettings()                        // 加载设置
  ├── parseArguments()                      // 解析参数
  ├── validateAuthMethod()                  // 验证认证
  ├── 沙箱检查和启动
  │   ├── loadSandboxConfig()
  │   ├── start_sandbox() or relaunchAppInChildProcess()
  │   └── [在沙箱内继续执行]
  ├── loadCliConfig()                       // 加载完整配置
  ├── initializeApp()                       // 初始化应用
  ├── 分支处理
  │   ├── config.isInteractive()
  │   │   └── startInteractiveUI()         // 交互模式
  │   └── else
  │       └── runNonInteractive()          // 非交互模式
  └── cleanup and exit
```

#### UI 组件架构

**基于 Ink (React for CLI)**：

```
AppContainer (根容器)
  ├── Context Providers (多层上下文管理)
  │   ├── SettingsContext         - 设置上下文
  │   ├── ConfigContext           - 配置上下文
  │   ├── KeypressContext         - 按键事件
  │   ├── MouseContext            - 鼠标事件
  │   ├── ScrollProvider          - 滚动控制
  │   ├── SessionStatsProvider    - 会话统计
  │   └── VimModeProvider         - Vim 模式
  │
  └── App (主应用组件)
      ├── InputPrompt             - 输入提示框
      ├── History                 - 历史记录显示
      │   ├── MessageItem         - 消息项
      │   └── ToolCallGroup       - 工具调用组
      ├── StatusBar               - 状态栏
      │   ├── Model 信息
      │   ├── Token 统计
      │   └── 上下文文件数
      └── Dialogs                 - 各种对话框
          ├── ConfirmationDialog  - 工具确认
          ├── ThemeDialog         - 主题选择
          ├── AuthDialog          - 认证配置
          └── SettingsDialog      - 设置管理
```

#### 交互模式

**1. 交互式模式 (Interactive)**：

- 完整的 Terminal UI
- 实时输入输出
- 工具调用可视化
- 快捷键支持
- Vim 模式支持

**2. 非交互式模式 (Non-Interactive)**：

- 用于脚本和管道
- 支持多种输出格式：
  - 纯文本
  - JSON (`--output-format json`)
  - 流式 JSON (`--output-format stream-json`)

**关键设计原则**：

- ✅ 严格使用 React Hooks，不使用类组件
- ✅ 单向数据流
- ✅ 纯函数组件
- ✅ 避免 useEffect 中的 setState
- ✅ 通过 Context 共享全局状态
- ✅ 事件驱动架构 (`appEvents`)

---

### 2.2 Core 层 (packages/core/)

#### 2.2.1 对话管理系统

**核心类**：

##### GeminiClient (`packages/core/src/core/client.ts`)

```typescript
class GeminiClient {
  // 核心职责
  - 管理整体会话生命周期
  - 维护对话历史 (history)
  - 处理上下文压缩
  - 循环检测
  - IDE 上下文同步

  // 关键方法
  async initialize()                    // 初始化聊天
  async sendMessage(message, options)   // 发送消息
  async resetChat()                     // 重置对话
  async setTools()                      // 设置工具
  getChat(): GeminiChat                 // 获取聊天实例
  getHistory(): Content[]               // 获取历史
  setHistory(history)                   // 设置历史
}
```

**关键特性**：

- **上下文压缩**：当历史过长时自动压缩
- **循环检测**：避免工具调用死循环
- **IDE 上下文**：智能同步当前编辑文件
- **Token 追踪**：记录每次调用的 token 使用

##### GeminiChat (`packages/core/src/core/geminiChat.ts`)

```typescript
class GeminiChat {
  // 核心职责
  - 与 Gemini API 直接交互
  - 流式响应处理
  - 历史记录验证和清理
  - 重试和回退逻辑
  - 录制服务集成

  // 关键方法
  async sendMessage(message): AsyncGenerator<StreamEvent>
  setHistory(history)
  addHistory(content)
  getHistory(): Content[]
  setTools(tools)
}
```

**流式处理**：

```typescript
// 流式响应处理
for await (const event of chat.sendMessage(message)) {
  if (event.type === StreamEventType.CHUNK) {
    // 处理响应片段
    const chunk = event.value;
    // 更新 UI
  } else if (event.type === StreamEventType.RETRY) {
    // 重试信号，清除之前的输出
  }
}
```

**重试策略**：

- 自动重试无效响应
- 线性退避
- 回退到 Flash 模型（如果配置）

#### 2.2.2 工具系统 (Tool System)

这是 Gemini CLI 最强大的特性，采用完全插件化设计。

##### 架构概览

```
ToolRegistry (工具注册表)
  ├── registerTool(tool)              - 注册工具
  ├── getTool(name)                   - 获取工具
  ├── getFunctionDeclarations()       - 生成工具声明
  └── getAllTools()                   - 获取所有工具

BaseDeclarativeTool (基础工具类)
  ├── name: string                    - 工具名称
  ├── description: string             - 工具描述
  ├── parameterSchema: Schema         - 参数 schema
  ├── build(params): ToolInvocation   - 创建调用
  └── isInteractiveSafe: boolean      - 是否交互安全

BaseToolInvocation (工具调用)
  ├── params: TParams                 - 调用参数
  ├── execute(signal, updateOutput)   - 执行逻辑
  ├── getDescription()                - 获取描述
  └── cancel()                        - 取消执行
```

##### 内置工具列表

**文件操作工具**：

```typescript
// packages/core/src/tools/
read-file.ts          // 读取文件内容
  - 参数: file_path, offset?, limit?
  - 支持: 文本、图片、PDF、Jupyter Notebook

edit.ts               // 精确字符串替换编辑
  - 参数: file_path, old_string, new_string, replace_all?
  - 特性: 必须完全匹配，唯一性检查

smart-edit.ts         // 智能编辑（AI 辅助）
  - 基于 diff 算法
  - 模糊匹配

write-file.ts         // 写入文件
  - 覆盖写入
  - 必须先读取

ls.ts                 // 列出目录
  - 参数: path
  - 显示文件信息

glob.ts               // 文件模式匹配
  - 参数: pattern, path?
  - 支持 glob 语法

grep.ts               // 代码搜索
  - 基于 ripgrep
  - 支持正则表达式
  - 参数: pattern, output_mode, glob, type, etc.

read-many-files.ts    // 批量读取文件
  - 高效批量读取
```

**执行工具**：

```typescript
shell.ts              // Shell 命令执行
  - 参数: command, background?, timeout?
  - 实时输出流
  - 支持后台运行
  - Bash/Zsh/PowerShell 支持
```

**网络工具**：

```typescript
web-fetch.ts          // Web 内容获取
  - 参数: url, prompt
  - HTML → Markdown 转换
  - 15分钟缓存

web-search.ts         // Google 搜索
  - 使用 Gemini Grounding
  - 实时信息
```

**上下文管理工具**：

```typescript
memoryTool.ts         // 记忆管理
  - /memory show
  - /memory refresh
  - /memory add

write-todos.ts        // TODO 列表管理
  - 任务追踪
  - 状态管理 (pending/in_progress/completed)
```

**扩展工具**：

```typescript
mcp-tool.ts           // MCP 工具包装器
  - 动态包装 MCP 服务器工具
  - 参数转换
  - 资源和提示支持

DiscoveredTool        // 项目自定义工具
  - 通过命令发现
  - 动态注册
```

##### 工具调度器 (CoreToolScheduler)

**文件**：`packages/core/src/core/coreToolScheduler.ts`

**核心职责**：

```typescript
class CoreToolScheduler {
  // 管理工具调用的完整生命周期

  async scheduleCalls(functionCalls, config)
  async confirmAndExecute()
  async confirmToolCall(toolCall, outcome)
  cancel()

  // 回调
  onToolCallsUpdate: (toolCalls) => void
  onOutputUpdate: (callId, output) => void
  onAllComplete: (results) => Promise<void>
}
```

**工具调用状态机**：

```
validating                 // 验证工具和参数
  ↓
awaiting_approval          // 等待用户确认
  ↓
scheduled                  // 已调度
  ↓
executing                  // 执行中
  ↓
success / error / cancelled // 完成状态
```

**关键特性**：

1. **并行执行**：多个工具可以并行调用
2. **实时输出**：支持流式输出更新
3. **取消支持**：通过 AbortSignal
4. **超时控制**：可配置超时
5. **错误处理**：详细的错误类型和恢复

**工具调用流程**：

```typescript
// 1. 从 Model 响应提取 FunctionCalls
const calls = Turn.extractFunctionCalls(response);

// 2. 创建调度器
const scheduler = new CoreToolScheduler(
  calls,
  config,
  toolRegistry,
  onUpdate,
  onOutputUpdate,
  onComplete
);

// 3. 调度调用（Policy 检查）
await scheduler.scheduleCalls();

// 4. 确认并执行
const results = await scheduler.confirmAndExecute();

// 5. 转换为 FunctionResponse
const parts = results.map(r =>
  convertToFunctionResponse(r.toolName, r.callId, r.output)
);

// 6. 添加到历史
chat.addHistory({ role: 'model', parts });

// 7. 继续对话
```

#### 2.2.3 Agent 系统

**位置**：`packages/core/src/agents/`

Agent 系统允许 Gemini 自主执行多步骤任务。

##### 核心概念

```typescript
interface AgentDefinition<TOutput> {
  name: string;                        // Agent 名称
  description: string;                 // Agent 描述
  prompt: string | ((inputs) => string); // 系统提示
  toolConfig?: {
    tools: (string | Tool)[];          // 可用工具
  };
  outputSchema?: TOutput;              // 输出 schema (Zod)
  maxTurns?: number;                   // 最大轮次
  timeoutMs?: number;                  // 超时
}
```

##### AgentExecutor

**文件**：`packages/core/src/agents/executor.ts`

```typescript
class AgentExecutor<TOutput> {
  // 核心方法
  static async create(definition, config, onActivity?)
  async run(inputs: AgentInputs): Promise<OutputObject<TOutput>>

  // 内部方法
  private async executeTurn(chat, message, tools, turnCounter)
  private async tryCompressChat(chat, promptId)
  private async callModel(chat, message, tools, signal)
  private async handleFunctionCalls(calls, chat, signal)
}
```

**Agent 执行流程**：

```
1. 创建 Agent
   - 验证定义
   - 创建隔离的 ToolRegistry
   - 验证工具安全性

2. 初始化 GeminiChat
   - 独立的对话实例
   - 注入系统提示
   - 注册工具 + complete_task

3. 执行循环
   ├── 调用 Model
   ├── 解析响应
   ├── 如果有工具调用
   │   ├── 执行工具（非交互模式）
   │   └── 添加结果到历史
   ├── 检查 complete_task
   └── 继续 or 结束

4. 上下文压缩
   - 定期检查历史长度
   - 自动压缩旧内容

5. 返回结果
   - 解析 complete_task 的 output
   - 验证符合 outputSchema
   - 返回结构化结果
```

**complete_task 工具**：

```typescript
// 自动添加到每个 Agent
{
  name: 'complete_task',
  description: 'Call this when you have finished the task',
  parameters: {
    type: 'object',
    properties: {
      output: outputSchema  // 根据 Agent 定义
    }
  }
}
```

**内置 Agents**：

```typescript
// packages/core/src/agents/codebase-investigator.ts
codebaseInvestigator: AgentDefinition
  - 探索代码库结构
  - 回答架构问题
  - 可用工具: glob, grep, read-file, ls
  - 输出: 结构化的代码库信息
```

**使用示例**：

```typescript
// 注册 Agent
agentRegistry.register(myAgentDefinition);

// 调用 Agent (通过 Tool)
const result = await executeAgent('my-agent', {
  question: 'What is the architecture?'
});

// 结果是类型安全的，符合 outputSchema
console.log(result.answer);
```

##### AgentRegistry

**文件**：`packages/core/src/agents/registry.ts`

```typescript
class AgentRegistry {
  register(definition: AgentDefinition)
  get(name: string): AgentDefinition | undefined
  listAll(): AgentDefinition[]

  // 转换为工具
  toTools(): DeclarativeTool[]
}
```

**特性**：

- Agent 可以像工具一样被调用
- 支持嵌套（Agent 调用 Agent）
- 完全类型安全

#### 2.2.4 服务层

**位置**：`packages/core/src/services/`

##### FileDiscoveryService

```typescript
// 文件发现和索引
- 扫描项目文件
- 尊重 .gitignore
- 支持 .geminiignore
- 缓存机制
```

##### GitService

```typescript
// Git 操作
- 检测 Git 仓库
- 获取分支信息
- 提交历史
- Diff 操作
```

##### ShellExecutionService

```typescript
// Shell 命令执行
- PTY 集成 (伪终端)
- 实时输出流
- ANSI 代码处理
- 信号处理
```

##### ChatRecordingService

```typescript
// 对话录制
- 保存对话历史
- 检查点管理
- 导出/导入
```

##### LoopDetectionService

```typescript
// 循环检测
- 检测重复的工具调用
- 防止死循环
- 可配置阈值
```

##### ChatCompressionService

```typescript
// 上下文压缩
- 总结历史对话
- 保留关键信息
- 减少 token 使用
```

---

### 2.3 基础设施层

#### 2.3.1 Policy Engine (策略引擎)

**位置**：`packages/core/src/policy/`

**目的**：控制工具调用权限，提供安全保障。

##### 核心类

```typescript
class PolicyEngine {
  check(toolCall, serverName?): PolicyDecision

  // 决策类型
  enum PolicyDecision {
    ALLOW,      // 自动允许
    DENY,       // 自动拒绝
    ASK_USER    // 询问用户
  }
}
```

##### 策略配置

**TOML 格式** (`.gemini/policy.toml`):

```toml
# 全局设置
[settings]
auto_approve_read_only = true

# 工具策略
[[tool_policies]]
tool_name = "shell"
decision = "ask_user"

[[tool_policies]]
tool_name = "read_file"
decision = "allow"

[[tool_policies]]
tool_name = "edit"
decision = "ask_user"
filters = [
  { param = "file_path", pattern = "*.config.ts", decision = "deny" }
]

# MCP 服务器策略
[[mcp_server_policies]]
server_name = "github"
decision = "ask_user"
```

##### 策略来源优先级

```
1. 项目 policy.toml
2. 用户 policy.toml (~/.gemini/)
3. 可信文件夹设置
4. 默认策略
```

#### 2.3.2 Message Bus (消息总线)

**位置**：`packages/core/src/confirmation-bus/message-bus.ts`

**设计模式**：发布-订阅 (基于 EventEmitter)

##### 架构

```typescript
class MessageBus extends EventEmitter {
  constructor(policyEngine: PolicyEngine, debug: boolean)

  publish(message: Message): void
  subscribe<T extends Message>(type: MessageType, listener: (T) => void): void
}
```

##### 消息类型

```typescript
enum MessageBusType {
  TOOL_CONFIRMATION_REQUEST,   // 工具确认请求
  TOOL_CONFIRMATION_RESPONSE,  // 工具确认响应
  TOOL_POLICY_REJECTION,       // 策略拒绝
  // ... 其他消息类型
}
```

##### 工作流程

```
Tool 需要执行
  ↓
发布 TOOL_CONFIRMATION_REQUEST
  ↓
MessageBus.publish()
  ↓
Policy Engine 检查
  ├── ALLOW → 直接发布 RESPONSE (confirmed: true)
  ├── DENY → 发布 REJECTION + RESPONSE (confirmed: false)
  └── ASK_USER → 转发请求到 UI
        ↓
      UI 显示对话框
        ↓
      用户确认/拒绝
        ↓
      发布 RESPONSE
  ↓
Tool 收到响应，继续/取消执行
```

##### 优势

- ✅ **解耦**：Tool 和 UI 之间无直接依赖
- ✅ **灵活**：策略可以拦截和修改消息
- ✅ **可测试**：易于 mock 和测试
- ✅ **扩展**：易于添加新的消息类型

#### 2.3.3 配置系统

**位置**：
- `packages/core/src/config/config.ts` (Core Config)
- `packages/cli/src/config/settings.ts` (Settings)

##### 配置层次

```
┌─────────────────────────────────┐
│  Environment Variables          │ (最高优先级)
│  GEMINI_API_KEY, etc.           │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  Command Line Arguments         │
│  --model, --prompt, etc.        │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  Project Settings               │
│  .gemini/settings.json          │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  User Settings                  │
│  ~/.gemini/settings.json        │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  Default Settings               │
└─────────────────────────────────┘
```

##### Settings Schema

```typescript
interface MergedSettings {
  general?: {
    model?: string;
    autoUpdate?: boolean;
    debugKeystrokeLogging?: boolean;
  };

  security?: {
    auth?: {
      selectedType?: AuthType;
      useExternal?: boolean;
    };
  };

  ui?: {
    theme?: string;
    customThemes?: CustomTheme[];
    hideWindowTitle?: boolean;
    useAlternateBuffer?: boolean;
  };

  advanced?: {
    dnsResolutionOrder?: 'ipv4first' | 'verbatim';
    autoConfigureMemory?: boolean;
  };

  context?: {
    fileName?: string | string[];  // GEMINI.md 或其他
  };

  tools?: {
    allowList?: string[];
    denyList?: string[];
  };

  mcpServers?: {
    [serverName: string]: MCPServerConfig;
  };
}
```

##### Config 对象

```typescript
class Config {
  // 访问器
  getModel(): string
  getProjectRoot(): string
  getToolRegistry(): ToolRegistry
  getContentGenerator(): ContentGenerator
  getPolicyEngine(): PolicyEngine
  getMessageBus(): MessageBus
  getExtensionLoader(): ExtensionManager

  // 认证
  async refreshAuth(authType: AuthType)

  // 工具
  async initialize()

  // 状态
  isInteractive(): boolean
  getDebugMode(): boolean
  isTrustedFolder(): boolean
}
```

##### 上下文文件 (GEMINI.md)

**层次结构**：

```
~/.gemini/GEMINI.md              (全局)
  ↓
project-root/GEMINI.md           (项目根)
  ↓
current-dir/GEMINI.md            (当前目录)
  ↓
subdirs/GEMINI.md                (子目录)
```

**加载机制**：

```typescript
// packages/core/src/utils/memoryDiscovery.ts
async function loadHierarchicalGeminiMemory(config) {
  const memories: string[] = [];

  // 1. 全局
  memories.push(await load('~/.gemini/GEMINI.md'));

  // 2. 项目根到当前目录
  memories.push(...await loadAncestors());

  // 3. 子目录 (尊重 .gitignore)
  memories.push(...await loadDescendants());

  return memories.join('\n\n');
}
```

**支持导入语法**：

```markdown
# Main GEMINI.md

@./components/instructions.md
@../shared/style-guide.md
```

---

### 2.4 外部集成层

#### 2.4.1 Gemini API 集成

**SDK**：`@google/genai`

**关键特性**：

```typescript
// 1. 流式响应
const response = await generateContent({
  model: 'gemini-2.5-pro',
  contents: history,
  systemInstruction,
  tools,
  config: {
    temperature: 0,
    topP: 1,
  }
});

for await (const chunk of response.stream) {
  // 处理流式响应
}

// 2. Function Calling
tools: [{
  functionDeclarations: [
    {
      name: 'read_file',
      description: 'Reads a file',
      parameters: { /* JSON Schema */ }
    }
  ]
}]

// 3. 思考模式
config: {
  thinkingConfig: {
    includeThoughts: true,
    thinkingBudget: 'medium'
  }
}

// 4. 上下文缓存
config: {
  cachedContent: cachedContentId
}
```

**认证方式**：

1. **Login with Google (OAuth)**：
   - 个人账号免费层
   - Code Assist 许可证

2. **API Key (AIStudio)**：
   - 免费层 100 请求/天
   - 付费层

3. **Vertex AI**：
   - 企业级
   - Google Cloud 集成

#### 2.4.2 MCP (Model Context Protocol)

**位置**：`packages/core/src/mcp/`

**目的**：扩展 CLI 能力，连接外部工具和服务。

##### 架构

```
MCP Server (外部进程)
  ↓ stdio / SSE
MCP Client (packages/core/src/mcp/)
  ↓
DiscoveredMCPTool (包装器)
  ↓
Tool Registry
  ↓
可被 Gemini 调用
```

##### 配置

**settings.json**:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem"],
      "args": ["/path/to/allowed/dir"]
    }
  }
}
```

##### MCP Client

```typescript
class MCPClient {
  async connect()
  async listTools(): Promise<Tool[]>
  async callTool(name, args): Promise<ToolResult>
  async listResources(): Promise<Resource[]>
  async listPrompts(): Promise<Prompt[]>
  disconnect()
}
```

##### OAuth 支持

```typescript
// packages/core/src/mcp/oauth-provider.ts
class MCPOAuthProvider {
  async getToken(serverName): Promise<OAuthToken>
  async refreshToken(serverName): Promise<OAuthToken>
}
```

**OAuth 流程**：

```
1. MCP 服务器请求 OAuth
2. MCPOAuthProvider 启动本地服务器
3. 打开浏览器进行授权
4. 接收授权码
5. 交换 Access Token
6. 存储 Token (加密)
7. 返回给 MCP 服务器
```

#### 2.4.3 IDE 集成

**位置**：`packages/core/src/ide/`

##### 支持的 IDE

```typescript
// packages/core/src/ide/detect-ide.ts
const IDE_DEFINITIONS = {
  vscode: { /* ... */ },
  cursor: { /* ... */ },
  zed: { /* ... */ },
  windsurf: { /* ... */ },
  // ...
};
```

##### IDE 上下文

```typescript
interface IdeContext {
  activeFile?: File;           // 当前编辑文件
  visibleFiles?: File[];       // 可见文件
  workspaceRoot?: string;      // 工作区根目录
  cursorPosition?: Position;   // 光标位置
  selection?: Range;           // 选中范围
}

interface File {
  path: string;
  content: string;
  language?: string;
}
```

##### IDE Client

```typescript
// packages/core/src/ide/ide-client.ts
class IdeClient {
  async connect()
  async getContext(): Promise<IdeContext>
  async applyEdit(edit: WorkspaceEdit)
  async showMessage(message: string)
  disconnect()
}
```

##### 上下文注入

```typescript
// IDE 上下文自动添加到系统提示
const systemInstruction = `
${basePrompt}

<ide_context>
Currently editing: ${ideContext.activeFile.path}

\`\`\`${ideContext.activeFile.language}
${ideContext.activeFile.content}
\`\`\`

Cursor position: Line ${ideContext.cursorPosition.line}
</ide_context>
`;
```

#### 2.4.4 沙箱系统

**位置**：`packages/cli/src/utils/sandbox.ts`

**目的**：隔离代码执行，提供安全保障。

##### 沙箱类型

**1. macOS Seatbelt**

```bash
# 使用 sandbox-exec
sandbox-exec \
  -f /path/to/profile.sb \
  -D HOME=$HOME \
  -D PROJECT_DIR=$PWD \
  node gemini.js
```

**配置文件** (`*.sb`):

```scheme
;; permissive-open.sb
(version 1)
(allow default)
(deny file-write* (subpath "/"))
(allow file-write* (subpath (param "PROJECT_DIR")))
```

**内置 Profiles**:
- `permissive-open`
- `permissive-closed`
- `restrictive-open`
- `restrictive-closed`
- `*-proxied` (网络代理)
- 自定义 Profile

**2. 容器沙箱 (Docker/Podman)**

```dockerfile
# packages/cli/src/utils/sandbox.Dockerfile
FROM node:20-slim
WORKDIR /workspace
COPY bundle/ /app/
RUN npm install -g /app/
CMD ["gemini"]
```

**启动脚本**:

```bash
docker run \
  --rm \
  -it \
  -v "$PWD:/workspace" \
  -v "$HOME/.gemini:/root/.gemini:ro" \
  --env-file .env \
  gemini-cli-sandbox
```

**特性**：

- ✅ 跨平台 (macOS, Linux, Windows)
- ✅ 完全隔离
- ✅ 自动构建和更新
- ✅ 自定义 Dockerfile (`.gemini/sandbox.Dockerfile`)
- ✅ 网络代理支持

##### 网络代理

**配置**:

```bash
GEMINI_SANDBOX_PROXY_COMMAND="node proxy.js"
```

**代理脚本示例**:

```javascript
// 监听 :::8877
// 只允许 HTTPS 到 example.com
const allowedHosts = ['example.com'];
```

---

## 三、关键数据流

### 3.1 用户提问完整流程

```
┌─────────────────────────────────────────────────────┐
│ 1. 用户输入                                          │
│    "Read package.json and summarize the project"   │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 2. CLI InputPrompt 捕获输入                         │
│    - 快捷键处理                                      │
│    - Vim 模式支持                                    │
│    - Bracketed Paste                                │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 3. 检查斜杠命令                                      │
│    /help, /chat, /model, etc.                       │
│    ├── 是 → 执行命令，结束                           │
│    └── 否 → 继续                                     │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 4. Config.getGeminiClient()                         │
│    - 获取或创建 GeminiClient 实例                    │
│    - 确保已初始化                                    │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 5. GeminiClient.sendMessage()                       │
│    - 添加 IDE 上下文（如果有）                       │
│    - 准备系统提示和历史                              │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 6. GeminiChat.sendMessage() [流式]                  │
│    - 调用 Gemini API                                │
│    - 生成流式响应                                    │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 7. 处理响应流                                        │
│    for await (const event of stream)                │
└────────────────┬────────────────────────────────────┘
                 │
     ┌───────────┴───────────┐
     │                       │
     ▼                       ▼
┌─────────┐           ┌────────────┐
│ 文本响应 │           │ 工具调用    │
└────┬────┘           └─────┬──────┘
     │                      │
     │                      ▼
     │           ┌──────────────────────┐
     │           │ 8. CoreToolScheduler │
     │           │    - 解析调用         │
     │           │    - Policy 检查      │
     │           │    - 用户确认         │
     │           │    - 执行工具         │
     │           └─────┬────────────────┘
     │                 │
     │                 ▼
     │           ┌──────────────────────┐
     │           │ 9. 工具结果          │
     │           │    - 转换为          │
     │           │      FunctionResponse│
     │           │    - 添加到历史       │
     │           └─────┬────────────────┘
     │                 │
     └────────┬────────┘
              │
              ▼
┌─────────────────────────────────────────────────────┐
│ 10. UI 更新                                         │
│     - History 组件重新渲染                           │
│     - 显示消息和工具调用                             │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 11. 循环继续？                                       │
│     ├── 有 FunctionCall → 回到步骤 6                │
│     └── 无 FunctionCall → 对话结束                  │
└─────────────────────────────────────────────────────┘
```

### 3.2 工具调用详细流程

```
┌─────────────────────────────────────────────────────┐
│ Model 响应包含 FunctionCall                         │
│ {                                                   │
│   functionCall: {                                   │
│     name: "read_file",                              │
│     args: { file_path: "package.json" }             │
│   }                                                 │
│ }                                                   │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ Turn.extractFunctionCalls(response)                 │
│ - 提取所有 FunctionCall                             │
│ - 创建 ToolCallRequestInfo 对象                     │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ new CoreToolScheduler(requests, config, ...)        │
│ - 初始化调度器                                       │
│ - 创建空的 ToolCall 数组                            │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ scheduler.scheduleCalls()                           │
│                                                     │
│ 对每个请求:                                          │
│   1. 状态: 'validating'                             │
│   2. ToolRegistry.getTool(name)                     │
│   3. 如果工具不存在 → 状态: 'error'                  │
│   4. 创建 ToolInvocation                            │
│   5. 验证参数                                        │
│   6. PolicyEngine.check(toolCall)                   │
└────────────────┬────────────────────────────────────┘
                 │
         ┌───────┴───────┐
         │               │
         ▼               ▼
    ┌────────┐      ┌─────────┐      ┌──────────┐
    │ ALLOW  │      │  DENY   │      │ ASK_USER │
    └───┬────┘      └────┬────┘      └─────┬────┘
        │                │                  │
        │                ▼                  ▼
        │    ┌───────────────────┐  ┌──────────────────┐
        │    │ 状态: 'error'      │  │ 状态:            │
        │    │ outcome: 'rejected'│  │ 'awaiting_approval'│
        │    └───────────────────┘  └─────┬────────────┘
        │                                  │
        │                                  ▼
        │                      ┌────────────────────────┐
        │                      │ MessageBus.publish(    │
        │                      │   CONFIRMATION_REQUEST)│
        │                      └─────┬──────────────────┘
        │                            │
        │                            ▼
        │                      ┌────────────────────────┐
        │                      │ UI 显示确认对话框       │
        │                      │ - 工具名称              │
        │                      │ - 参数                 │
        │                      │ - 描述                 │
        │                      └─────┬──────────────────┘
        │                            │
        │                   ┌────────┴────────┐
        │                   │                 │
        │                   ▼                 ▼
        │            ┌──────────┐      ┌──────────┐
        │            │ 用户确认  │      │ 用户拒绝  │
        │            └────┬─────┘      └────┬─────┘
        │                 │                 │
        │                 ▼                 ▼
        │     ┌─────────────────┐  ┌─────────────────┐
        │     │ MessageBus.     │  │ MessageBus.     │
        │     │ publish(        │  │ publish(        │
        │     │   RESPONSE,     │  │   RESPONSE,     │
        │     │   confirmed:true)│  │   confirmed:false)│
        │     └────┬────────────┘  └────┬────────────┘
        │          │                    │
        │          │                    ▼
        │          │           ┌──────────────────┐
        │          │           │ 状态: 'cancelled' │
        │          │           │ outcome: 'rejected'│
        │          │           └──────────────────┘
        │          │
        └──────┬───┘
               │
               ▼
┌─────────────────────────────────────────────────────┐
│ 状态: 'scheduled'                                   │
│ outcome: 'confirmed'                                │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ scheduler.confirmAndExecute()                       │
│                                                     │
│ 对所有 scheduled 的调用:                             │
│   1. 状态: 'executing'                              │
│   2. invocation.execute(signal, updateOutput)       │
│   3. 支持实时输出更新                                │
│   4. 支持取消 (AbortSignal)                         │
└────────────────┬────────────────────────────────────┘
                 │
         ┌───────┴───────┐
         │               │
         ▼               ▼
    ┌─────────┐    ┌──────────┐
    │ 成功     │    │ 失败/取消 │
    └────┬────┘    └─────┬────┘
         │               │
         ▼               ▼
┌──────────────┐  ┌─────────────┐
│ 状态:        │  │ 状态:       │
│ 'success'    │  │ 'error' or  │
│              │  │ 'cancelled' │
└──────┬───────┘  └──────┬──────┘
       │                 │
       └────────┬────────┘
                │
                ▼
┌─────────────────────────────────────────────────────┐
│ 所有工具完成                                         │
│ onAllComplete(completedToolCalls)                   │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ convertToFunctionResponse()                         │
│ - 将 ToolResult 转换为 Gemini FunctionResponse      │
│ - 处理多种输出格式 (string, Part[], etc.)            │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ chat.addHistory({                                   │
│   role: 'model',                                    │
│   parts: [functionResponseParts]                    │
│ })                                                  │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 继续对话                                            │
│ - Model 可以使用工具结果继续回答                     │
│ - 或调用更多工具                                     │
└─────────────────────────────────────────────────────┘
```

### 3.3 上下文管理流程

```
┌─────────────────────────────────────────────────────┐
│ 启动时加载上下文                                     │
│ loadHierarchicalGeminiMemory(config)                │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 1. 加载全局上下文                                    │
│    ~/.gemini/GEMINI.md                              │
│    - 个人偏好                                        │
│    - 通用指令                                        │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 2. 加载项目根上下文                                  │
│    project-root/GEMINI.md                           │
│    - 项目描述                                        │
│    - 编码规范                                        │
│    - 架构说明                                        │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 3. 加载祖先目录上下文                                │
│    从项目根到当前目录的所有 GEMINI.md                │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 4. 加载子目录上下文                                  │
│    当前目录下的所有 GEMINI.md                        │
│    - 尊重 .gitignore                                │
│    - 尊重 .geminiignore                             │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 5. 处理导入 (@file.md)                              │
│    - 解析 @./path/to/file.md 语法                   │
│    - 递归加载导入的文件                              │
│    - 防止循环导入                                    │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 6. 合并所有上下文                                    │
│    const memory = memories.join('\n\n');            │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 7. 注入到系统提示                                    │
│    const systemInstruction = `                      │
│      ${basePrompt}                                  │
│      <memory>                                       │
│      ${memory}                                      │
│      </memory>                                      │
│    `;                                               │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ 8. 每次对话都包含此上下文                            │
│    - 作为系统提示的一部分                            │
│    - Model 可以访问所有上下文信息                    │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ /memory 命令                                        │
├─────────────────────────────────────────────────────┤
│ /memory show                                        │
│   → 显示完整的合并后的上下文                         │
│                                                     │
│ /memory refresh                                     │
│   → 重新扫描和加载所有 GEMINI.md 文件                │
│   → 更新系统提示                                     │
│                                                     │
│ /memory add <text>                                  │
│   → 追加文本到 ~/.gemini/GEMINI.md                  │
│   → 自动刷新上下文                                   │
└─────────────────────────────────────────────────────┘
```

---

## 四、关键设计模式

### 4.1 分层架构 (Layered Architecture)

**优势**：
- ✅ 清晰的职责分离
- ✅ 易于测试和维护
- ✅ 模块化和可替换性

**实现**：

```
CLI Layer (用户界面)
  ↓ 依赖
Core Layer (业务逻辑)
  ↓ 依赖
Infrastructure (基础设施)
  ↓ 依赖
External Services (外部服务)
```

**依赖规则**：
- ❌ CLI 不能直接调用 Gemini API
- ✅ CLI 通过 Config → Core → API
- ❌ Core 不依赖 CLI
- ✅ Core 通过 MessageBus 与 CLI 通信

### 4.2 插件系统 (Plugin System)

**工具系统**：

```typescript
// 定义工具
class MyTool extends BaseDeclarativeTool {
  name = 'my_tool';
  description = 'My custom tool';
  parameterSchema = { /* ... */ };

  build(params) {
    return new MyToolInvocation(params);
  }
}

// 注册工具
toolRegistry.registerTool(new MyTool());

// 自动可用
```

**扩展点**：
- 工具 (Tool)
- Agent
- MCP 服务器
- 自定义命令 (Slash Commands)
- 主题 (Themes)

### 4.3 事件驱动架构 (Event-Driven)

**Message Bus**：

```typescript
// 发布事件
messageBus.publish({
  type: MessageBusType.TOOL_CONFIRMATION_REQUEST,
  correlationId: 'abc123',
  toolCall,
  serverName
});

// 订阅事件
messageBus.subscribe(
  MessageBusType.TOOL_CONFIRMATION_RESPONSE,
  (response) => {
    if (response.confirmed) {
      // 执行工具
    } else {
      // 取消
    }
  }
);
```

**Core Events**：

```typescript
// packages/core/src/utils/events.ts
coreEvents.on(CoreEvent.MODEL_CHANGED, (payload) => {
  // 更新 UI
});

coreEvents.emit(CoreEvent.TOOL_EXECUTED, {
  toolName,
  duration,
  success
});
```

**App Events** (CLI):

```typescript
// packages/cli/src/utils/events.ts
appEvents.on(AppEvent.LogError, (message) => {
  // 显示错误
});

appEvents.emit(AppEvent.OpenDebugConsole);
```

### 4.4 策略模式 (Strategy Pattern)

**Policy Engine**：

```typescript
interface PolicyStrategy {
  check(toolCall, serverName?): PolicyDecision;
}

class TomlPolicyStrategy implements PolicyStrategy { /* ... */ }
class TrustedFolderStrategy implements PolicyStrategy { /* ... */ }
class DefaultPolicyStrategy implements PolicyStrategy { /* ... */ }

class PolicyEngine {
  private strategies: PolicyStrategy[];

  check(toolCall, serverName?) {
    for (const strategy of this.strategies) {
      const decision = strategy.check(toolCall, serverName);
      if (decision !== PolicyDecision.CONTINUE) {
        return decision;
      }
    }
    return PolicyDecision.ASK_USER;
  }
}
```

### 4.5 状态机 (State Machine)

**工具调用生命周期**：

```typescript
type ToolCallStatus =
  | 'validating'
  | 'awaiting_approval'
  | 'scheduled'
  | 'executing'
  | 'success'
  | 'error'
  | 'cancelled';

// 状态转换
validating → awaiting_approval → scheduled → executing → success
                                                        → error
                                                        → cancelled
         → error (验证失败)
```

**状态转换规则**：
- `validating` → `awaiting_approval`: Policy 返回 ASK_USER
- `awaiting_approval` → `scheduled`: 用户确认
- `awaiting_approval` → `cancelled`: 用户拒绝
- `scheduled` → `executing`: 开始执行
- `executing` → `success`: 成功完成
- `executing` → `error`: 执行失败
- `executing` → `cancelled`: 用户取消

### 4.6 流式处理 (Streaming)

**异步生成器**：

```typescript
async function* streamResponse() {
  for await (const chunk of geminiStream) {
    yield { type: 'chunk', value: chunk };
  }
}

// 使用
for await (const event of streamResponse()) {
  // 增量更新 UI
}
```

**实时输出**：

```typescript
// 工具执行时的实时输出
async execute(signal, updateOutput?) {
  const process = spawn('npm', ['test']);

  process.stdout.on('data', (chunk) => {
    updateOutput?.(chunk.toString());
  });

  await waitForExit(process);
}
```

### 4.7 依赖注入 (Dependency Injection)

**Config 对象作为容器**：

```typescript
class Config {
  private toolRegistry: ToolRegistry;
  private contentGenerator: ContentGenerator;
  private policyEngine: PolicyEngine;
  private messageBus: MessageBus;

  // 提供依赖
  getToolRegistry() { return this.toolRegistry; }
  getContentGenerator() { return this.contentGenerator; }
  getPolicyEngine() { return this.policyEngine; }
  getMessageBus() { return this.messageBus; }
}

// 使用
class MyService {
  constructor(private config: Config) {}

  async execute() {
    const tools = this.config.getToolRegistry();
    const policy = this.config.getPolicyEngine();
    // ...
  }
}
```

### 4.8 装饰器模式 (Decorator)

**内容生成器装饰**：

```typescript
// Base
ContentGenerator
  ↓ 装饰
LoggingContentGenerator (添加日志)
  ↓ 装饰
RecordingContentGenerator (添加录制)
  ↓ 装饰
FallbackContentGenerator (添加回退)
```

**实现**：

```typescript
class LoggingContentGenerator implements ContentGenerator {
  constructor(private inner: ContentGenerator) {}

  async generateContent(request) {
    console.log('Generating content...');
    const result = await this.inner.generateContent(request);
    console.log('Content generated');
    return result;
  }
}
```

---

## 五、性能优化策略

### 5.1 上下文压缩

**问题**：对话历史过长导致 token 超限

**解决方案**：

```typescript
// ChatCompressionService
async compressHistory(
  history: Content[],
  targetTokenCount: number
): Promise<{ compressed: Content[], summary: string }> {
  // 1. 计算当前 token 数
  const currentTokens = estimateTokens(history);

  // 2. 如果未超限，不压缩
  if (currentTokens <= targetTokenCount) {
    return { compressed: history, summary: '' };
  }

  // 3. 保留最近 N 轮对话
  const recentTurns = history.slice(-10);
  const toCompress = history.slice(0, -10);

  // 4. 使用 Flash 模型总结旧对话
  const summary = await summarize(toCompress);

  // 5. 返回压缩后的历史
  return {
    compressed: [
      { role: 'user', parts: [{ text: `<summary>${summary}</summary>` }] },
      ...recentTurns
    ],
    summary
  };
}
```

**触发条件**：
- 历史长度 > 阈值
- Token 数接近模型限制
- 手动触发 (`/compress`)

### 5.2 缓存机制

**1. 工具注册表缓存**：

```typescript
class ToolRegistry {
  private toolsCache: AnyDeclarativeTool[];
  private declarationsCache: FunctionDeclaration[];

  getFunctionDeclarations() {
    if (!this.declarationsCache) {
      this.declarationsCache = this.tools.map(t => t.toDeclaration());
    }
    return this.declarationsCache;
  }
}
```

**2. IDE 上下文增量更新**：

```typescript
class GeminiClient {
  private lastSentIdeContext: IdeContext | undefined;

  async sendMessage(message) {
    const currentIdeContext = ideContextStore.get();

    // 只在上下文变化时更新
    if (!deepEqual(currentIdeContext, this.lastSentIdeContext)) {
      // 注入新的 IDE 上下文
      this.lastSentIdeContext = currentIdeContext;
    }
  }
}
```

**3. Gemini API 上下文缓存**：

```typescript
// 使用 Gemini API 的缓存功能
const cachedContent = await client.cacheContent({
  model: 'gemini-2.5-pro',
  systemInstruction,
  tools
});

// 后续请求使用缓存
const response = await client.generateContent({
  cachedContent: cachedContent.name,
  contents: newMessage
});
```

**4. 文件发现缓存**：

```typescript
class FileDiscoveryService {
  private cache = new Map<string, FileInfo[]>();

  async discoverFiles(pattern: string) {
    if (this.cache.has(pattern)) {
      return this.cache.get(pattern);
    }

    const files = await scan(pattern);
    this.cache.set(pattern, files);
    return files;
  }
}
```

### 5.3 懒加载

**1. 工具按需加载**：

```typescript
class LazyTool extends BaseDeclarativeTool {
  private _impl?: ActualToolImpl;

  build(params) {
    if (!this._impl) {
      // 第一次调用时才加载
      this._impl = new ActualToolImpl();
    }
    return this._impl.build(params);
  }
}
```

**2. MCP 服务器按需连接**：

```typescript
class MCPClientManager {
  private clients = new Map<string, MCPClient>();

  async getClient(serverName: string) {
    if (!this.clients.has(serverName)) {
      // 第一次使用时才连接
      const client = new MCPClient(serverName);
      await client.connect();
      this.clients.set(serverName, client);
    }
    return this.clients.get(serverName);
  }
}
```

### 5.4 并行执行

**工具并行调用**：

```typescript
// CoreToolScheduler 自动并行执行多个工具
const scheduler = new CoreToolScheduler(toolCalls, ...);

// 所有 scheduled 的工具会并行执行
await Promise.all(
  scheduledTools.map(tool => tool.execute())
);
```

**Agent 并发运行**：

```typescript
// 多个 Agent 可以同时运行
const [result1, result2] = await Promise.all([
  executeAgent('investigator', inputs1),
  executeAgent('reviewer', inputs2)
]);
```

### 5.5 内存管理

**1. 自动配置堆大小**：

```typescript
// packages/cli/src/gemini.tsx
function getNodeMemoryArgs() {
  const totalMemoryMB = os.totalmem() / (1024 * 1024);
  const targetMaxOldSpaceSizeInMB = Math.floor(totalMemoryMB * 0.5);

  return [`--max-old-space-size=${targetMaxOldSpaceSizeInMB}`];
}

// 重启进程应用新的内存配置
await relaunchAppInChildProcess(memoryArgs, []);
```

**2. 会话清理**：

```typescript
// 清理过期的 checkpoint
async function cleanupExpiredSessions(config, settings) {
  const maxAge = settings.checkpoint?.maxAge || 30; // 天
  const checkpoints = await listCheckpoints();

  for (const checkpoint of checkpoints) {
    if (isOlderThan(checkpoint, maxAge)) {
      await deleteCheckpoint(checkpoint);
    }
  }
}
```

**3. 历史记录限制**：

```typescript
// 限制历史记录数量
const MAX_HISTORY_ITEMS = 1000;

if (history.length > MAX_HISTORY_ITEMS) {
  history = history.slice(-MAX_HISTORY_ITEMS);
}
```

### 5.6 Token 优化

**1. 智能内容选择**：

```typescript
// 只发送相关文件内容
async function getRelevantContext(query: string, files: File[]) {
  // 使用嵌入模型找到最相关的文件
  const embeddings = await embed(files.map(f => f.content));
  const queryEmbedding = await embed(query);

  const scores = embeddings.map((e, i) => ({
    file: files[i],
    score: cosineSimilarity(e, queryEmbedding)
  }));

  // 只返回最相关的前 N 个文件
  return scores
    .sort((a, b) => b.score - a.score)
    .slice(0, 5)
    .map(s => s.file);
}
```

**2. 输出截断**：

```typescript
const MAX_TOOL_OUTPUT = 50000; // 字符

function truncateToolOutput(output: string) {
  if (output.length <= MAX_TOOL_OUTPUT) {
    return output;
  }

  return output.slice(0, MAX_TOOL_OUTPUT) +
    '\n\n[Output truncated due to length]';
}
```

---

## 六、安全性设计

### 6.1 沙箱隔离

**目的**：防止恶意代码影响宿主系统

**实现**：

**macOS Seatbelt**：

```scheme
;; restrictive-closed.sb
(version 1)
(deny default)  ; 默认拒绝所有

;; 允许项目目录读写
(allow file-read* (subpath (param "PROJECT_DIR")))
(allow file-write* (subpath (param "PROJECT_DIR")))

;; 允许读取系统库
(allow file-read* (subpath "/System/Library"))
(allow file-read* (subpath "/usr/lib"))

;; 拒绝网络（除非 proxied）
(deny network*)
```

**容器沙箱**：

```dockerfile
FROM node:20-slim

# 最小权限用户
RUN useradd -m -u 1000 sandboxuser
USER sandboxuser

# 只读挂载系统
VOLUME /workspace

# 资源限制
RUN ulimit -n 1024
```

**启动配置**：

```bash
docker run \
  --rm \
  --read-only \                    # 只读根文件系统
  --tmpfs /tmp \                   # 临时文件系统
  --security-opt=no-new-privileges \
  --cap-drop=ALL \                 # 移除所有 capabilities
  --memory=2g \                    # 内存限制
  --cpus=2 \                       # CPU 限制
  --network=none \                 # 无网络（或自定义网络）
  -v "$PWD:/workspace" \
  gemini-cli-sandbox
```

### 6.2 权限控制

**Policy Engine**：

```toml
# .gemini/policy.toml

# 全局设置
[settings]
auto_approve_read_only = true    # 自动批准只读工具
deny_by_default = false          # 默认拒绝还是询问

# 工具策略
[[tool_policies]]
tool_name = "shell"
decision = "ask_user"            # 总是询问

[[tool_policies]]
tool_name = "edit"
decision = "ask_user"
filters = [
  # 拒绝编辑敏感文件
  { param = "file_path", pattern = ".env*", decision = "deny" },
  { param = "file_path", pattern = "**/secrets/**", decision = "deny" },
  { param = "file_path", pattern = "*.key", decision = "deny" },
  { param = "file_path", pattern = "*.pem", decision = "deny" }
]

[[tool_policies]]
tool_name = "read_file"
decision = "allow"
filters = [
  # 拒绝读取敏感文件
  { param = "file_path", pattern = ".env", decision = "deny" },
  { param = "file_path", pattern = "*.key", decision = "deny" }
]

# MCP 服务器策略
[[mcp_server_policies]]
server_name = "filesystem"
decision = "ask_user"

[[mcp_server_policies]]
server_name = "github"
decision = "allow"               # 信任 GitHub MCP
```

**可信文件夹**：

```typescript
// 用户可以标记文件夹为可信
await config.setTrustedFolder(projectRoot, true);

// 可信文件夹中，某些工具自动批准
if (config.isTrustedFolder()) {
  // 自动批准读取和某些编辑
}
```

### 6.3 敏感信息保护

**1. 凭据加密存储**：

```typescript
// packages/core/src/config/storage.ts
class Storage {
  async setSecure(key: string, value: string) {
    // 使用操作系统密钥链
    // macOS: Keychain
    // Linux: Secret Service / gnome-keyring
    // Windows: Credential Manager
    await keytar.setPassword('gemini-cli', key, value);
  }

  async getSecure(key: string): Promise<string | null> {
    return await keytar.getPassword('gemini-cli', key);
  }
}
```

**2. 环境变量隔离**：

```typescript
// 沙箱内的环境变量只传递必要的
const safeEnv = {
  HOME: process.env.HOME,
  PATH: process.env.PATH,
  GEMINI_API_KEY: process.env.GEMINI_API_KEY,
  // 不传递其他敏感变量
};

spawn('sandbox', [], { env: safeEnv });
```

**3. 日志脱敏**：

```typescript
function sanitizeLog(message: string) {
  // 移除 API Key
  message = message.replace(
    /AIza[0-9A-Za-z-_]{35}/g,
    'REDACTED_API_KEY'
  );

  // 移除认证 Token
  message = message.replace(
    /Bearer\s+[A-Za-z0-9-._~+/]+=*/g,
    'Bearer REDACTED_TOKEN'
  );

  // 移除文件路径中的用户名
  message = message.replace(
    /\/Users\/[^\/]+\//g,
    '/Users/[REDACTED]/'
  );

  return message;
}
```

**4. 工具输出过滤**：

```typescript
// 防止工具输出泄露敏感信息
function filterSensitiveOutput(output: string) {
  // 检测可能的 API Key
  if (/[A-Za-z0-9-_]{32,}/.test(output)) {
    console.warn('Possible API key detected in tool output');
  }

  // 检测可能的私钥
  if (/-----BEGIN.*PRIVATE KEY-----/.test(output)) {
    return '[REDACTED: Private key detected]';
  }

  return output;
}
```

### 6.4 输入验证

**参数验证**：

```typescript
// 使用 Zod schema 验证工具参数
const ReadFileParamsSchema = z.object({
  file_path: z.string()
    .min(1)
    .refine(path => !path.includes('..'), {
      message: 'Path traversal not allowed'
    })
    .refine(path => path.startsWith('/') || !path.includes('~'), {
      message: 'Absolute paths or home directory expansion not allowed'
    }),
  offset: z.number().int().nonnegative().optional(),
  limit: z.number().int().positive().optional()
});

// 在工具执行前验证
const params = ReadFileParamsSchema.parse(rawParams);
```

**路径安全**：

```typescript
function validatePath(inputPath: string, workspaceRoot: string) {
  // 解析为绝对路径
  const absolute = path.resolve(workspaceRoot, inputPath);

  // 确保在工作区内
  if (!absolute.startsWith(workspaceRoot)) {
    throw new Error('Path outside workspace');
  }

  // 检查符号链接
  const realPath = fs.realpathSync(absolute);
  if (!realPath.startsWith(workspaceRoot)) {
    throw new Error('Symlink points outside workspace');
  }

  return realPath;
}
```

### 6.5 审计日志

**记录所有工具调用**：

```typescript
// packages/core/src/telemetry/loggers.ts
export function logToolCall(
  config: Config,
  event: ToolCallEvent
) {
  const log = {
    timestamp: Date.now(),
    sessionId: config.getSessionId(),
    toolName: event.toolName,
    params: sanitizeParams(event.params),
    outcome: event.outcome,
    userId: config.getUserId()
  };

  // 写入审计日志
  auditLogger.info(log);
}
```

**可视化审计**：

```bash
# 查看工具调用历史
gemini audit --tool shell --since "1 day ago"

# 输出
2025-01-07 10:30:15 | shell | npm test | success
2025-01-07 10:31:42 | shell | git status | success
2025-01-07 10:32:10 | edit | src/index.ts | success
```

---

## 七、测试策略

### 7.1 单元测试

**框架**：Vitest

**位置**：与源文件同目录 (`*.test.ts`, `*.test.tsx`)

**覆盖率目标**：
- 核心逻辑：> 80%
- 工具系统：> 70%
- UI 组件：> 60%

**测试模式**：

```typescript
// packages/core/src/core/client.test.ts
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';

describe('GeminiClient', () => {
  let client: GeminiClient;
  let mockConfig: Config;

  beforeEach(() => {
    // 设置 mocks
    mockConfig = createMockConfig();
    client = new GeminiClient(mockConfig);
  });

  afterEach(() => {
    vi.restoreAllMocks();
  });

  it('should initialize chat on first message', async () => {
    await client.sendMessage('Hello');
    expect(client.isInitialized()).toBe(true);
  });

  it('should compress history when token limit exceeded', async () => {
    // 测试压缩逻辑
  });
});
```

**Mocking 策略**：

```typescript
// Mock 外部依赖
vi.mock('@google/genai', () => ({
  GoogleGenerativeAI: vi.fn(() => ({
    getGenerativeModel: vi.fn(() => mockModel)
  }))
}));

// Mock 文件系统
vi.mock('node:fs/promises', () => ({
  readFile: vi.fn(),
  writeFile: vi.fn(),
  stat: vi.fn()
}));

// Spy 内部方法
const compressionSpy = vi.spyOn(client, 'compressHistory');
```

### 7.2 集成测试

**框架**：Vitest + 自定义测试 harness

**位置**：`integration-tests/`

**测试目标**：端到端验证 CLI 行为

**测试结构**：

```typescript
// integration-tests/file-system.test.ts
import { describe, it, expect } from 'vitest';
import { createTestRig } from './test-utils/rig';

describe('File System Operations', () => {
  it('reads a file', async () => {
    const rig = await createTestRig();

    // 创建测试文件
    await rig.writeFile('test.txt', 'Hello, World!');

    // 运行 CLI
    const result = await rig.run('Read test.txt');

    // 验证
    expect(result.toolCalls).toHaveLength(1);
    expect(result.toolCalls[0].name).toBe('read_file');
    expect(result.output).toContain('Hello, World!');

    await rig.cleanup();
  });

  it('edits a file', async () => {
    const rig = await createTestRig();

    await rig.writeFile('code.js', 'const x = 1;');
    await rig.run('Change x to 2');

    const content = await rig.readFile('code.js');
    expect(content).toBe('const x = 2;');

    await rig.cleanup();
  });
});
```

**Test Rig**：

```typescript
class TestRig {
  private tempDir: string;
  private cliProcess?: ChildProcess;

  async run(prompt: string, options?: RunOptions) {
    // 运行打包后的 CLI
    const result = await spawn('node', [
      'bundle/gemini.js',
      '--prompt', prompt,
      '--output-format', 'json'
    ], {
      cwd: this.tempDir,
      env: { ...process.env, ...options?.env }
    });

    return JSON.parse(result.stdout);
  }

  async writeFile(path: string, content: string) {
    await fs.writeFile(
      join(this.tempDir, path),
      content
    );
  }

  async readFile(path: string) {
    return await fs.readFile(
      join(this.tempDir, path),
      'utf-8'
    );
  }

  async cleanup() {
    await fs.rm(this.tempDir, { recursive: true });
  }
}
```

**Golden File 测试**：

```typescript
// 使用预先录制的 Model 响应
it('handles tool calls correctly', async () => {
  const rig = await createTestRig({
    useGoldenResponses: true,
    goldenFile: 'tool-calls.golden.json'
  });

  const result = await rig.run('List files');

  // 验证工具调用匹配 golden file
  expect(result).toMatchSnapshot();
});

// 重新生成 golden files
// REGENERATE_MODEL_GOLDENS=true npm run test:e2e
```

**沙箱矩阵测试**：

```bash
# 测试所有沙箱环境
npm run test:integration:all

# 测试特定沙箱
npm run test:integration:sandbox:none
npm run test:integration:sandbox:docker
npm run test:integration:sandbox:podman
```

### 7.3 React 组件测试

**框架**：ink-testing-library

**示例**：

```typescript
// packages/cli/src/ui/App.test.tsx
import { describe, it, expect } from 'vitest';
import { render } from 'ink-testing-library';
import { App } from './App';

describe('App', () => {
  it('renders input prompt', () => {
    const { lastFrame } = render(<App config={mockConfig} />);

    expect(lastFrame()).toContain('> ');
  });

  it('displays history items', () => {
    const { lastFrame, rerender } = render(
      <App config={mockConfig} />
    );

    // 模拟添加历史
    act(() => {
      historyManager.addItem({
        type: 'message',
        role: 'user',
        content: 'Hello'
      });
    });

    rerender(<App config={mockConfig} />);

    expect(lastFrame()).toContain('Hello');
  });
});
```

### 7.4 性能测试

**基准测试**：

```typescript
// packages/core/src/core/client.bench.ts
import { bench, describe } from 'vitest';

describe('GeminiClient Performance', () => {
  bench('sendMessage - no compression', async () => {
    await client.sendMessage('Hello');
  });

  bench('sendMessage - with compression', async () => {
    // 添加大量历史
    for (let i = 0; i < 100; i++) {
      client.addHistory(createMockContent());
    }
    await client.sendMessage('Hello');
  });
});
```

**内存泄漏检测**：

```typescript
describe('Memory Leaks', () => {
  it('should not leak memory on repeated calls', async () => {
    const initialMemory = process.memoryUsage().heapUsed;

    for (let i = 0; i < 1000; i++) {
      await client.sendMessage('test');
      client.resetChat();
    }

    global.gc(); // 需要 --expose-gc

    const finalMemory = process.memoryUsage().heapUsed;
    const growth = finalMemory - initialMemory;

    // 内存增长不应超过 10MB
    expect(growth).toBeLessThan(10 * 1024 * 1024);
  });
});
```

### 7.5 Deflaking 策略

**为什么需要**：集成测试可能因网络、时序等原因不稳定

**Deflake 脚本**：

```bash
# 运行测试 5 次
npm run deflake -- --runs=5 --command="npm run test:e2e -- -- --test-name-pattern 'my test'"

# 输出
Run 1/5: PASS
Run 2/5: PASS
Run 3/5: FAIL
Run 4/5: PASS
Run 5/5: PASS

Success rate: 80% (4/5)
```

**Deflake 策略**：
- ✅ 新的集成测试必须 deflake 5+ 次
- ✅ 成功率 < 95% 的测试需要修复
- ✅ 使用 Golden Files 减少不确定性
- ✅ Mock 不稳定的依赖

---

## 总结

### 架构优势

1. **高度模块化**：
   - 清晰的层次划分
   - 插件化的工具系统
   - 可扩展的 Agent 系统

2. **安全可靠**：
   - 多层安全保障（沙箱 + 策略 + 审计）
   - 完善的权限控制
   - 敏感信息保护

3. **性能优秀**：
   - 流式处理和增量渲染
   - 智能缓存和压缩
   - 并行执行支持

4. **用户友好**：
   - 丰富的 Terminal UI
   - 多种交互模式
   - IDE 集成

5. **开发者友好**：
   - 完善的测试覆盖
   - 清晰的代码结构
   - 详细的文档

### 核心创新点

1. **工具系统**：完全插件化，易于扩展
2. **Agent 系统**：自主多步骤任务执行
3. **MCP 集成**：开放的工具生态
4. **沙箱隔离**：多种沙箱策略
5. **策略引擎**：灵活的权限控制

### 适用场景

- ✅ 代码生成和重构
- ✅ 代码库探索和理解
- ✅ 自动化任务执行
- ✅ 技术文档生成
- ✅ 测试和调试辅助
- ✅ DevOps 自动化

这是一个企业级、生产就绪的 AI CLI 工具，展现了现代软件工程的最佳实践！
