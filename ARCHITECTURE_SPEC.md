# Archon - 远程智能编码平台 技术说明书

## 目录

1. [项目概述](#1-项目概述)
2. [技术栈与框架](#2-技术栈与框架)
3. [系统架构](#3-系统架构)
4. [核心模块详解](#4-核心模块详解)
5. [工作流引擎](#5-工作流引擎)
6. [AI 提供者层](#6-ai-提供者层)
7. [平台适配器层](#7-平台适配器层)
8. [隔离与工作树系统](#8-隔离与工作树系统)
9. [数据库层](#9-数据库层)
10. [前端架构](#10-前端架构)
11. [后端服务](#11-后端服务)
12. [配置与部署](#12-配置与部署)
13. [开发与测试](#13-开发与测试)

---

## 1. 项目概述

### 1.1 项目简介

**Archon** 是一个远程智能编码平台（Remote Agentic Coding Platform），允许用户通过 Slack、Telegram、GitHub、CLI 和 Web 等多种平台远程控制 AI 编码助手（Claude Code SDK、Codex SDK 等）。项目采用 **Bun + TypeScript + SQLite/PostgreSQL** 技术栈，是专为 AI 辅助开发从业者设计的单人开发工具。

### 1.2 核心特性

- **多平台统一接口**：支持 Slack、Telegram、GitHub、Discord、Web、CLI 等多种平台，提供一致的对话体验
- **工作流引擎**：基于 DAG（有向无环图）的工作流编排系统，支持并发执行、条件分支、循环、审批等节点类型
- **多 AI 提供者**：支持 Claude、Codex、Pi（社区版）、OpenCode 等多种 AI 代理提供者
- **Git 工作树隔离**：使用 Git worktree 实现并行开发，每个对话/任务拥有独立的工作环境
- **结构化输出**：支持 JSON Schema 约束的结构化输出，保证 AI 输出的可靠性
- **会话持久化**：支持跨运行的 AI 会话状态持久化与恢复
- **插件扩展**：支持 MCP 服务器、Skills、Hooks 等扩展机制

### 1.3 项目信息

- **版本**：0.5.0
- **包管理器**：Bun Workspaces（Monorepo）
- **语言**：TypeScript（严格模式）
- **运行时**：Bun ^1.3.0

---

## 2. 技术栈与框架

### 2.1 后端技术栈

| 类别 | 技术 | 说明 |
|------|------|------|
| 运行时 | Bun 1.3+ | 高性能 JavaScript/TypeScript 运行时 |
| 语言 | TypeScript 5.3+ | 严格类型检查 |
| Web 框架 | Hono + @hono/zod-openapi | 轻量级 Web 框架，自带 OpenAPI 支持 |
| 数据库 | SQLite / PostgreSQL | 自动检测切换，默认为 SQLite |
| 验证库 | Zod | 运行时类型验证，从 Schema 推导 TypeScript 类型 |
| 日志 | Pino | 高性能结构化日志 |
| AI SDK | Claude Agent SDK / Codex SDK / Pi / OpenCode | 多 AI 提供者支持 |

### 2.2 前端技术栈

| 类别 | 技术 | 说明 |
|------|------|------|
| 框架 | React 19 | UI 框架 |
| 构建工具 | Vite 6 | 快速开发构建工具 |
| 路由 | React Router 7 | 客户端路由 |
| 状态管理 | Zustand 5 | 轻量级状态管理 |
| 数据获取 | TanStack Query 5 | 服务端状态管理 |
| UI 组件库 | shadcn/ui + Radix UI | 无样式组件 + 可访问性 |
| 样式 | Tailwind CSS 4 | 原子化 CSS |
| 流程图 | @xyflow/react (React Flow) + dagre | DAG 可视化 |
| Markdown | react-markdown + remark/rehype | Markdown 渲染 |
| 认证 | Better Auth | 身份验证 |

### 2.3 开发工具

| 工具 | 用途 |
|------|------|
| ESLint 9 | 代码质量检查（零警告策略） |
| Prettier 3 | 代码格式化 |
| Husky 9 | Git hooks |
| lint-staged 15 | 暂存区 lint |
| bun test | 测试框架 |

---

## 3. 系统架构

### 3.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                        Platform Adapters                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────┐ │
│  │  Slack   │ │ Telegram │ │  GitHub  │ │ Discord  │ │  Web  │ │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └───┬───┘ │
└───────┼─────────────┼─────────────┼─────────────┼───────────┼─────┘
        │             │             │             │           │
        └─────────────┴──────┬──────┴─────────────┘           │
                              │                                  │
                    ┌─────────▼─────────┐                        │
                    │   Orchestrator    │                        │
                    │  (Conversation    │                        │
                    │   Management)     │                        │
                    └─────────┬─────────┘                        │
                              │                                  │
                    ┌─────────▼─────────┐              ┌─────────▼─────────┐
                    │  Workflow Engine  │              │   SSE Transport   │
                    │  (DAG Executor)   │              │   (Web Streaming) │
                    └─────────┬─────────┘              └─────────┬─────────┘
                              │                                  │
                    ┌─────────▼─────────┐                        │
                    │  AI Providers     │                        │
                    │  (Claude/Codex/…) │                        │
                    └─────────┬─────────┘                        │
                              │                                  │
                    ┌─────────▼─────────┐              ┌─────────▼─────────┐
                    │  Isolation Layer  │              │   Database Layer  │
                    │  (Git Worktrees)  │              │  (SQLite/Postgres) │
                    └───────────────────┘              └───────────────────┘
```

### 3.2 包结构（Monorepo）

项目使用 Bun Workspaces 管理，共包含 **12 个核心包**：

| 包名 | 路径 | 职责 | 依赖 |
|------|------|------|------|
| `@archon/paths` | `packages/paths/` | 路径解析、日志工厂、环境加载 | 无（最底层） |
| `@archon/git` | `packages/git/` | Git 操作封装（worktree、branch、repo） | `@archon/paths` |
| `@archon/providers` | `packages/providers/` | AI 提供者抽象与实现 | `@archon/paths` |
| `@archon/isolation` | `packages/isolation/` | 隔离环境管理（工作树解析器） | `@archon/git`, `@archon/paths` |
| `@archon/workflows` | `packages/workflows/` | 工作流引擎（DAG 执行、加载、验证） | `@archon/git`, `@archon/paths`, `@archon/providers/types` |
| `@archon/core` | `packages/core/` | 核心业务逻辑、数据库、编排器 | `@archon/providers`, `@archon/workflows`, `@archon/isolation` |
| `@archon/adapters` | `packages/adapters/` | 平台适配器（Slack/Telegram/GitHub/Discord） | `@archon/core` |
| `@archon/server` | `packages/server/` | HTTP 服务器、Web 适配器、API 路由 | `@archon/adapters`, `@archon/core` |
| `@archon/cli` | `packages/cli/` | 命令行界面 | `@archon/server`, `@archon/adapters` |
| `@archon/web` | `packages/web/` | React 前端 Web UI | - |
| `@archon/docs-web` | `packages/docs-web/` | 文档网站（Astro） | - |

### 3.3 架构分层原则

1. **依赖单向流动**：上层依赖下层，下层绝不依赖上层
2. **接口隔离**：所有主要抽象都有明确的接口（`IPlatformAdapter`、`IAgentProvider`、`IDatabase`、`IWorkflowStore`）
3. **契约层**：`@archon/providers/types` 是零 SDK 依赖的契约子路径，被 `@archon/workflows` 引用
4. **类型安全**：严格 TypeScript 配置，所有函数有完整类型注解，禁止 `any` 类型
5. **Schema 驱动**：所有数据形状用 Zod Schema 定义，类型通过 `z.infer<typeof schema>` 推导

---

## 4. 核心模块详解

### 4.1 编排器（Orchestrator）

**位置**：[packages/core/src/orchestrator/](file:///workspace/packages/core/src/orchestrator/)

**核心文件**：
- [orchestrator.ts](file:///workspace/packages/core/src/orchestrator/orchestrator.ts) - 主对话处理器
- [orchestrator-agent.ts](file:///workspace/packages/core/src/orchestrator/orchestrator-agent.ts) - AI 代理交互
- [prompt-builder.ts](file:///workspace/packages/core/src/orchestrator/prompt-builder.ts) - 系统提示构建

**职责**：
- 管理 AI 对话的完整生命周期
- 加载对话和代码库上下文
- 处理斜杠命令（deterministic，无 AI）
- 路由 AI 消息到相应提供者
- 管理会话状态（创建、恢复、迁移）
- 协调隔离环境解析
- 流式传输 AI 响应到平台

**命令处理流程**：
1. 接收平台消息
2. 解析斜杠命令（`/help`, `/status`, `/reset`, `/workflow` 等）
3. 确定性命令直接执行（命令处理器）
4. AI 消息走编排器路径
5. 解析隔离环境（工作树）
6. 调用 AI 提供者
7. 流式返回结果

### 4.2 命令处理器（Command Handler）

**位置**：[packages/core/src/handlers/command-handler.ts](file:///workspace/packages/core/src/handlers/command-handler.ts)

**支持的命令**：

| 命令 | 子命令 | 功能 |
|------|--------|------|
| `/help` | - | 显示帮助信息 |
| `/status` | - | 显示当前状态 |
| `/reset` | - | 重置会话 |
| `/workflow` | `list` | 列出可用工作流 |
| `/workflow` | `run` | 运行工作流 |
| `/workflow` | `status` | 工作流状态 |
| `/workflow` | `cancel` | 取消工作流 |
| `/workflow` | `resume` | 恢复失败的工作流 |
| `/workflow` | `abandon` | 放弃工作流 |
| `/workflow` | `approve` | 审批工作流节点 |
| `/workflow` | `reject` | 拒绝工作流节点 |
| `/workflow` | `reset-sessions` | 重置持久化会话 |
| `/register-project` | - | 注册项目 |
| `/update-project` | - | 更新项目 |
| `/remove-project` | - | 移除项目 |
| `/commands` | - | 列出命令 |
| `/init` | - | 初始化 |
| `/worktree` | - | 工作树管理 |

### 4.3 会话状态管理

**位置**：[packages/core/src/state/session-transitions.ts](file:///workspace/packages/core/src/state/session-transitions.ts)

**设计特点**：
- 会话是不可变的（immutable）
- 状态转换创建新的链接会话
- 每个转换有明确的 `TransitionTrigger` 原因
- 审计追踪：`parent_session_id` 链接到前一个会话

**转换触发器**：
- `first-message` - 第一条消息
- `plan-to-execute` - 计划转执行
- `reset-requested` - 重置请求
- 等等

---

## 5. 工作流引擎

### 5.1 概述

工作流引擎是 Archon 的核心组件，支持基于 DAG（有向无环图）的多步骤 AI 执行链。工作流使用 YAML 定义，支持多种节点类型和高级特性。

**位置**：[packages/workflows/src/](file:///workspace/packages/workflows/src/)

### 5.2 核心组件

| 组件 | 文件 | 职责 |
|------|------|------|
| 工作流加载器 | [loader.ts](file:///workspace/packages/workflows/src/loader.ts) | YAML 解析与验证 |
| 工作流执行器 | [executor.ts](file:///workspace/packages/workflows/src/executor.ts) | 工作流执行编排 |
| DAG 执行器 | [dag-executor.ts](file:///workspace/packages/workflows/src/dag-executor.ts) | DAG 拓扑执行 |
| 路由器 | [router.ts](file:///workspace/packages/workflows/src/router.ts) | AI 路由与工作流选择 |
| 工作流发现 | [workflow-discovery.ts](file:///workspace/packages/workflows/src/workflow-discovery.ts) | 文件系统工作流发现 |
| 验证器 | [validator.ts](file:///workspace/packages/workflows/src/validator.ts) | 资源验证 |
| 事件发射器 | [event-emitter.ts](file:///workspace/packages/workflows/src/event-emitter.ts) | 可观察性事件 |
| 日志 | [logger.ts](file:///workspace/packages/workflows/src/logger.ts) | JSONL 文件日志 |

### 5.3 节点类型

工作流支持以下 **7 种节点类型**：

#### 5.3.1 命令节点（Command Node）
```yaml
nodes:
  - id: analyze
    command: archon-code-review-agent
    depends_on: [setup]
```
- 执行命名命令文件（`.archon/commands/` 中的 markdown）
- 命令文件包含 AI 提示词和配置

#### 5.3.2 提示节点（Prompt Node）
```yaml
nodes:
  - id: summarize
    prompt: |
      请总结以下代码变更的要点：
      $setup.output
    depends_on: [setup]
```
- 内联提示词，直接发送给 AI
- 支持变量替换（`$nodeId.output` 等）

#### 5.3.3 Bash 节点（Bash Node）
```yaml
nodes:
  - id: build
    bash: |
      npm install
      npm run build
    depends_on: [setup]
```
- 执行 Shell 脚本
- 标准输出捕获为 `$nodeId.output`
- 无 AI 参与，纯脚本执行
- 继承项目级环境变量

#### 5.3.4 脚本节点（Script Node）
```yaml
nodes:
  - id: process-data
    script: process-data.ts
    runtime: bun
    deps:
      - lodash
    depends_on: [fetch]
```
- 执行 TypeScript/Python 脚本
- 支持运行时：`bun` 或 `uv`
- 支持依赖安装（`deps`）
- 支持超时（`timeout`）
- 标准输出捕获为节点输出

#### 5.3.5 循环节点（Loop Node）
```yaml
nodes:
  - id: fix-loop
    loop:
      prompt: |
        修复代码中的错误。
        输出 <DONE/> 表示完成。
      max_iterations: 5
    depends_on: [analyze]
```
- 迭代式 AI 提示，直到完成信号
- 支持最大迭代次数限制
- 支持 `fresh_context: true`（每轮清除历史）
- `$LOOP_PREV_OUTPUT` - 上一轮输出
- `$LOOP_USER_INPUT` - 用户审批反馈

#### 5.3.6 审批节点（Approval Node）
```yaml
nodes:
  - id: review
    approval:
      description: 请审查代码变更
      capture_response: true
    depends_on: [implement]
```
- 人工审核门控
- 暂停执行，等待用户批准或拒绝
- `capture_response: true` 存储用户评论为输出
- `$REJECTION_REASON` - 拒绝原因

#### 5.3.7 取消节点（Cancel Node）
```yaml
nodes:
  - id: early-exit
    cancel:
      when: result.output == "skip"
    depends_on: [check]
```
- 提前终止工作流
- 支持条件触发

### 5.4 DAG 执行特性

#### 5.4.1 拓扑排序与并发执行
- 节点按拓扑顺序分层执行
- 同一层的独立节点通过 `Promise.allSettled` 并发执行
- 依赖关系通过 `depends_on` 声明

#### 5.4.2 触发规则（Trigger Rule）

| 规则 | 说明 |
|------|------|
| `all_success` | 所有前置节点成功才执行（默认） |
| `one_success` | 至少一个前置节点成功就执行 |
| `none_failed_min_one_success` | 无失败且至少一个成功 |
| `all_done` | 所有前置节点完成（无论成功失败） |

#### 5.4.3 条件执行
- `when:` 字段支持条件表达式
- 条件评估器解析并执行布尔表达式
- 支持引用其他节点的输出字段

#### 5.4.4 变量替换

| 变量 | 说明 |
|------|------|
| `$1`, `$2`, `$3` | 位置参数 |
| `$ARGUMENTS` | 所有参数字符串 |
| `$ARTIFACTS_DIR` | 工作流工件目录 |
| `$WORKFLOW_ID` | 工作流运行 ID |
| `$BASE_BRANCH` | 基础分支 |
| `$DOCS_DIR` | 文档目录 |
| `$nodeId.output` | 指定节点的输出 |
| `$nodeId.output.field` | 结构化输出字段 |
| `$LOOP_USER_INPUT` | 循环用户输入 |
| `$REJECTION_REASON` | 拒绝原因 |
| `$LOOP_PREV_OUTPUT` | 上一轮循环输出 |

### 5.5 结构化输出（Structured Output）

- 使用 JSON Schema 约束 AI 输出格式
- 三层支持级别：
  - **`enforced`**：SDK/后端语法约束（Claude、Codex、OpenCode）
  - **`best-effort`**：提示增强 + 验证 + 修复（Pi、Copilot）
  - **`false`**：不支持
- 验证失败时，Pi/Copilot 最多重问 3 次
- 声明了 `output_format` 但无有效输出的节点会失败
- 字段访问是严格的：缺少字段会导致消费节点失败

### 5.6 工作流配置

**工作流级别配置**：
- `name` - 工作流名称
- `description` - 描述
- `provider` - 默认 AI 提供者
- `model` - 默认模型
- `interactive` - 是否交互式（Web UI 强制前台执行）
- `requires: [github]` - 硬依赖要求
- `worktree.enabled` - 工作树策略
- `persist_sessions` - 默认开启会话持久化
- `tags` - 标签分类

**节点级别配置**：
- `id` - 节点 ID
- `depends_on` - 依赖节点
- `when` - 条件
- `trigger_rule` - 触发规则
- `provider` / `model` - 覆盖提供者和模型
- `output_format` - 结构化输出 Schema
- `allowed_tools` / `denied_tools` - 工具限制
- `persist_session` - 节点级会话持久化
- Claude 专属：`mcp`, `hooks`, `skills`, `agents`, `effort`, `thinking`, `sandbox`, `betas`, `maxBudgetUsd`

### 5.7 工作流发现与优先级

工作流从三个位置加载，优先级从低到高：
1. **Bundled（内置）**：随包发布的默认工作流
2. **Global（全局）**：`~/.archon/workflows/`（用户级）
3. **Project（项目）**：`.archon/workflows/`（项目级，优先级最高）

同名工作流按优先级覆盖。

---

## 6. AI 提供者层

### 6.1 概述

AI 提供者层封装了不同 AI 代理 SDK 的差异，提供统一的 `IAgentProvider` 接口。

**位置**：[packages/providers/src/](file:///workspace/packages/providers/src/)

### 6.2 核心接口

**IAgentProvider 接口**（[types.ts](file:///workspace/packages/providers/src/types.ts#L532-L557)）：

```typescript
interface IAgentProvider {
  sendQuery(
    prompt: string,
    cwd: string,
    resumeSessionId?: string,
    options?: SendQueryOptions
  ): AsyncGenerator<MessageChunk>;
  
  getType(): string;
  getCapabilities(): ProviderCapabilities;
}
```

### 6.3 消息块（MessageChunk）

使用判别联合类型，保证类型安全：

| 类型 | 说明 |
|------|------|
| `assistant` | AI 文本输出 |
| `system` | 系统消息 |
| `thinking` | 思考过程 |
| `result` | 最终结果（会话ID、token使用、结构化输出等） |
| `tool` | 工具调用 |
| `tool_result` | 工具结果 |
| `task_started` | 子任务开始（Claude） |
| `task_progress` | 子任务进度（Claude） |
| `task_notification` | 子任务通知（Claude） |
| `hook_started` | Hook 开始（Claude） |
| `hook_response` | Hook 响应（Claude） |
| `rate_limit` | 速率限制 |
| `workflow_dispatch` | 工作流分派 |

### 6.4 提供者能力矩阵

| 能力 | Claude | Codex | Pi | OpenCode | Copilot |
|------|--------|-------|-----|----------|---------|
| 会话恢复 | ✅ | ✅ | ✅ | ✅ | ✅ |
| MCP 服务器 | ✅ | ❌ | ❌ | ❌ | ❌ |
| Hooks | ✅ | ❌ | ❌ | ❌ | ❌ |
| Skills | ✅ | ❌ | ✅ | ❌ | ❌ |
| 子代理（Agents） | ✅ | ❌ | ❌ | ✅ | ❌ |
| 工具限制 | ✅ | ❌ | ✅ | ❌ | ❌ |
| 结构化输出 | enforced | enforced | best-effort | enforced | best-effort |
| 环境变量注入 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 成本控制 | ✅ | ❌ | ❌ | ❌ | ❌ |
| 推理深度控制 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 沙箱 | ✅ | ❌ | ❌ | ❌ | ❌ |
| 原生工具（Native Tools） | ✅ | ❌ | ✅ | ❌ | ❌ |

### 6.5 内置提供者

#### 6.5.1 Claude Provider
- **位置**：[packages/providers/src/claude/](file:///workspace/packages/providers/src/claude/)
- **SDK**：`@anthropic-ai/claude-agent-sdk`
- **特性**：
  - 完整的 MCP、Skills、Hooks、Agents 支持
  - 结构化输出（enforced）
  - 沙箱环境
  - 成本预算控制
  - 子代理 Task 工具

#### 6.5.2 Codex Provider
- **位置**：[packages/providers/src/codex/](file:///workspace/packages/providers/src/codex/)
- **SDK**：`@openai/codex-sdk`
- **特性**：
  - 结构化输出（enforced）
  - Web 搜索模式
  - 推理努力级别

#### 6.5.3 Pi Provider（社区版）
- **位置**：[packages/providers/src/community/pi/](file:///workspace/packages/providers/src/community/pi/)
- **SDK**：`@earendil-works/pi-coding-agent`
- **特性**：
  - 支持约 20 种 LLM 后端
  - 结构化输出（best-effort，最多重试 3 次）
  - 扩展系统（需手动启用）
  - 并发限制

#### 6.5.4 OpenCode Provider（社区版）
- **位置**：待实现
- **特性**：本地嵌入式运行时

### 6.6 提供者注册机制

```typescript
// ProviderRegistration 接口
interface ProviderRegistration {
  id: string;                    // 唯一标识
  displayName: string;           // UI 显示名
  factory: () => IAgentProvider; // 工厂函数
  capabilities: ProviderCapabilities; // 能力声明
  builtIn: boolean;              // 是否内置
  credentials: ProviderCredentialCatalog; // 凭证目录
}
```

提供者在启动时注册：
```typescript
registerBuiltinProviders();
registerCommunityProviders();
```

---

## 7. 平台适配器层

### 7.1 概述

平台适配器层实现了 `IPlatformAdapter` 接口，将不同聊天/协作平台的差异抽象化。

**位置**：[packages/adapters/src/](file:///workspace/packages/adapters/src/)

### 7.2 核心接口

**IPlatformAdapter 接口**（[packages/core/src/types/index.ts](file:///workspace/packages/core/src/types/index.ts#L89-L146)）：

```typescript
interface IPlatformAdapter {
  sendMessage(conversationId: string, message: string, metadata?: MessageMetadata): Promise<void>;
  ensureThread(originalConversationId: string, messageContext?: unknown): Promise<string>;
  getStreamingMode(): 'stream' | 'batch';
  getPlatformType(): string;
  start(): Promise<void>;
  stop(): void;
  sendStructuredEvent?(conversationId: string, event: MessageChunk): Promise<void>;
  emitRetract?(conversationId: string): Promise<void>;
  sendResultFooter?(conversationId: string, info: {...}): Promise<void>;
}
```

### 7.3 支持的平台

| 平台 | 类型 | 位置 | 对话 ID 格式 | 流模式 |
|------|------|------|-------------|--------|
| Slack | 聊天 | [chat/slack/](file:///workspace/packages/adapters/src/chat/slack/) | `thread_ts` | 批量 |
| Telegram | 聊天 | [chat/telegram/](file:///workspace/packages/adapters/src/chat/telegram/) | `chat_id` | 批量 |
| GitHub | Forge | [forge/github/](file:///workspace/packages/adapters/src/forge/github/) | `owner/repo#number` | 批量 |
| Discord | 聊天 | [community/chat/discord/](file:///workspace/packages/adapters/src/community/chat/discord/) | 频道 ID | 批量 |
| Web | 网页 | [server/adapters/web/](file:///workspace/packages/server/src/adapters/web/) | 用户提供字符串 | 流式（SSE） |
| CLI | 命令行 | [cli/src/adapters/](file:///workspace/packages/cli/src/adapters/) | - | 流式 |

### 7.4 Web 适配器（SSE 流式）

**位置**：[packages/server/src/adapters/web/](file:///workspace/packages/server/src/adapters/web/)

**组件**：
- [web.ts](file:///workspace/packages/server/src/adapters/web.ts) - Web 适配器主实现
- [transport.ts](file:///workspace/packages/server/src/adapters/web/transport.ts) - SSE 传输层
- [persistence.ts](file:///workspace/packages/server/src/adapters/web/persistence.ts) - 消息持久化
- [workflow-bridge.ts](file:///workspace/packages/server/src/adapters/web/workflow-bridge.ts) - 工作流事件桥接
- [dashboard-event-poller.ts](file:///workspace/packages/server/src/adapters/web/dashboard-event-poller.ts) - 仪表盘事件轮询
- [pg-notify-listener.ts](file:///workspace/packages/server/src/adapters/web/pg-notify-listener.ts) - PostgreSQL NOTIFY 监听

**特性**：
- Server-Sent Events（SSE）实时流式传输
- 支持结构化事件（工具调用、任务进度等）
- 消息持久化与重放
- 工作流事件桥接
- PostgreSQL LISTEN/NOTIFY 实时通知（Postgres 模式下）

### 7.5 适配器授权模式

每个适配器内部处理授权：
- 从环境变量解析白名单（如 `TELEGRAM_ALLOWED_USER_IDS`）
- 在消息处理器中检查授权
- 未授权用户静默拒绝（无错误响应）
- 记录未授权尝试（用户 ID 脱敏保护隐私）

---

## 8. 隔离与工作树系统

### 8.1 概述

隔离系统使用 Git worktree 为每个工作流/对话提供独立的开发环境，支持并行开发而不互相干扰。

**位置**：[packages/isolation/src/](file:///workspace/packages/isolation/src/)

### 8.2 核心接口

**IIsolationProvider 接口**（[types.ts](file:///workspace/packages/isolation/src/types.ts#L177-L196)）：

```typescript
interface IIsolationProvider {
  readonly providerType: IsolationProviderType;
  create(request: IsolationRequest): Promise<IsolatedEnvironment>;
  destroy(envId: string, options?: DestroyOptions): Promise<DestroyResult>;
  get(envId: string): Promise<IsolatedEnvironment | null>;
  list(codebaseId: string): Promise<IsolatedEnvironment[]>;
  healthCheck(envId: string): Promise<boolean>;
}
```

### 8.3 隔离解析器（IsolationResolver）

**位置**：[resolver.ts](file:///workspace/packages/isolation/src/resolver.ts)

**解析顺序**（优先级从高到低）：
1. **现有环境引用**：对话中已有的隔离环境 ID
2. **无代码库**：跳过隔离，使用当前目录
3. **工作流复用**：相同代码库 + 相同工作流标识 → 复用
4. **关联 Issue 共享**：跨对话的关联 Issue 共享环境
5. **PR 分支采纳**：已存在的分支直接采纳
6. **创建新工作树**：以上都不满足时创建新环境

### 8.4 隔离请求类型

| 类型 | 标识符来源 | 说明 |
|------|-----------|------|
| `issue` | Issue 编号 | Issue 工作流 |
| `pr` | PR 编号 + 分支 | PR 审查工作流 |
| `review` | 审查标识 | 代码审查 |
| `thread` | 线程 ID（哈希） | 对话线程 |
| `task` | 任务标识（slugify） | 任务型工作流 |

### 8.5 Git 工作树模块

**位置**：[packages/git/src/](file:///workspace/packages/git/src/)

**核心功能**：

| 模块 | 文件 | 功能 |
|------|------|------|
| Worktree | [worktree.ts](file:///workspace/packages/git/src/worktree.ts) | 工作树创建、删除、列表、查找 |
| Branch | [branch.ts](file:///workspace/packages/git/src/branch.ts) | 分支操作、合并检测、检出 |
| Repo | [repo.ts](file:///workspace/packages/git/src/repo.ts) | 仓库克隆、同步、远程 URL |
| Exec | [exec.ts](file:///workspace/packages/git/src/exec.ts) | `execFileAsync` 包装器 |
| Types | [types.ts](file:///workspace/packages/git/src/types.ts) | 品牌类型（`RepoPath`, `BranchName` 等） |

### 8.6 工作树配置

```yaml
# .archon/config.yaml
worktree:
  baseBranch: main          # 基础分支
  copyFiles:                # 创建时复制的文件
    - .env.local
  initSubmodules: true      # 初始化子模块
  path: .worktrees          # 工作树相对路径
```

### 8.7 工作树生命周期

1. **创建**：基于基础分支创建新 worktree
2. **使用**：工作流在隔离环境中执行
3. **清理**：
   - 手动清理：`archon isolation cleanup`
   - 自动清理：过期环境自动回收
   - PR 合并后清理：`--merged` 选项

---

## 9. 数据库层

### 9.1 概述

数据库层提供统一的 `IDatabase` 接口，支持 SQLite（默认，零配置）和 PostgreSQL 两种后端。

**位置**：[packages/core/src/db/](file:///workspace/packages/core/src/db/)

### 9.2 自动检测机制

[connection.ts](file:///workspace/packages/core/src/db/connection.ts) 中的自动检测逻辑：
- 设置了 `DATABASE_URL` → 使用 PostgreSQL
- 未设置 → 使用 SQLite（`~/.archon/archon.db`）

### 9.3 数据库表结构

共 **16 张表**，全部以 `remote_agent_` 为前缀：

| 表名 | 用途 |
|------|------|
| `codebases` | 代码仓库元数据和命令（JSONB） |
| `conversations` | 平台对话追踪（标题、软删除） |
| `sessions` | AI SDK 会话（可恢复） |
| `isolation_environments` | Git 工作树隔离追踪 |
| `workflow_runs` | 工作流执行追踪与状态 |
| `workflow_events` | 步骤级工作流事件日志 |
| `messages` | 对话消息历史（工具调用元数据） |
| `codebase_env_vars` | 项目级环境变量 |
| `users` | Archon 内部身份 |
| `user_identities` | 每平台身份映射 |
| `workflow_node_sessions` | 每节点提供者会话持久化 |
| `user_github_tokens` | 每用户 GitHub 设备流令牌（加密存储） |
| `remote_agent_auth_user` | Better Auth 用户表（Postgres Only） |
| `remote_agent_auth_session` | Better Auth 会话表 |
| `remote_agent_auth_account` | Better Auth 账户表 |
| `remote_agent_auth_verification` | Better Auth 验证表 |

### 9.4 数据库迁移

- **位置**：[migrations/](file:///workspace/migrations/)
- **策略**：PostgreSQL 适配器在首次连接时运行幂等的 `000_combined.sql`
- **升级**：新增表或列自动收敛
- **编号迁移**：001 到 023 按顺序记录历史变更

### 9.5 核心数据操作模块

| 模块 | 文件 |
|------|------|
| 对话 | [conversations.ts](file:///workspace/packages/core/src/db/conversations.ts) |
| 消息 | [messages.ts](file:///workspace/packages/core/src/db/messages.ts) |
| 代码库 | [codebases.ts](file:///workspace/packages/core/src/db/codebases.ts) |
| 会话 | [sessions.ts](file:///workspace/packages/core/src/db/sessions.ts) |
| 工作流 | [workflows.ts](file:///workspace/packages/core/src/db/workflows.ts) |
| 工作流事件 | [workflow-events.ts](file:///workspace/packages/core/src/db/workflow-events.ts) |
| 用户 | [users.ts](file:///workspace/packages/core/src/db/users.ts) |
| 环境变量 | [env-vars.ts](file:///workspace/packages/core/src/db/env-vars.ts) |
| 隔离环境 | [isolation-environments.ts](file:///workspace/packages/core/src/db/isolation-environments.ts) |

### 9.6 Zod Schema 约定

- **核心行 Schema**：[packages/core/src/schemas/](file:///workspace/packages/core/src/schemas/)
  - 每个数据形状一个文件
  - `index.ts` 重新导出所有
- **类型推导**：始终使用 `z.infer<typeof schema>`，绝不手写并行接口
- **Schema 命名**：camelCase，描述性后缀（如 `workflowRunSchema`）

---

## 10. 前端架构

### 10.1 概述

Archon 提供了基于 React 的现代化 Web UI，包含聊天界面、工作流构建器、仪表盘等功能。

**位置**：[packages/web/src/](file:///workspace/packages/web/src/)

### 10.2 路由结构

[App.tsx](file:///workspace/packages/web/src/App.tsx) 中定义的路由：

| 路径 | 页面 | 说明 |
|------|------|------|
| `/` | - | 重定向到 `/console` |
| `/login` | [LoginPage](file:///workspace/packages/web/src/routes/LoginPage.tsx) | 登录页 |
| `/console/*` | [ConsoleApp](file:///workspace/packages/web/src/experiments/console/ConsoleApp.tsx) | 控制台 UI（新） |
| `/legacy/chat` | [ChatPage](file:///workspace/packages/web/src/routes/ChatPage.tsx) | 聊天页 |
| `/legacy/dashboard` | [DashboardPage](file:///workspace/packages/web/src/routes/DashboardPage.tsx) | 仪表盘 |
| `/legacy/workflows` | [WorkflowsPage](file:///workspace/packages/web/src/routes/WorkflowsPage.tsx) | 工作流列表 |
| `/legacy/workflows/builder` | [WorkflowBuilderPage](file:///workspace/packages/web/src/routes/WorkflowBuilderPage.tsx) | 工作流构建器 |
| `/legacy/workflows/runs/:runId` | [WorkflowExecutionPage](file:///workspace/packages/web/src/routes/WorkflowExecutionPage.tsx) | 工作流执行详情 |
| `/legacy/settings` | [SettingsPage](file:///workspace/packages/web/src/routes/SettingsPage.tsx) | 设置页 |

### 10.3 核心组件

#### 10.3.1 聊天组件
**位置**：[components/chat/](file:///workspace/packages/web/src/components/chat/)

| 组件 | 功能 |
|------|------|
| `ChatInterface` | 聊天界面主容器 |
| `MessageList` | 消息列表（虚拟滚动） |
| `MessageBubble` | 消息气泡 |
| `MessageInput` | 消息输入框 |
| `ToolCallCard` | 工具调用卡片 |
| `WorkflowProgressCard` | 工作流进度卡片 |
| `LockIndicator` | 对话锁指示器 |

#### 10.3.2 工作流组件
**位置**：[components/workflows/](file:///workspace/packages/web/src/components/workflows/)

| 组件 | 功能 |
|------|------|
| `WorkflowBuilder` | 工作流构建器主组件 |
| `WorkflowCanvas` | DAG 画布（基于 React Flow） |
| `DagNodeComponent` | DAG 节点组件 |
| `NodeInspector` | 节点属性检查器 |
| `NodeLibrary` / `NodePalette` | 节点库面板 |
| `WorkflowExecution` | 工作流执行视图 |
| `WorkflowDagViewer` | 执行 DAG 可视化 |
| `StepLogs` | 步骤日志查看器 |
| `ArtifactViewerModal` | 工件查看器 |
| `ValidationPanel` | 验证面板 |

#### 10.3.3 仪表盘组件
**位置**：[components/dashboard/](file:///workspace/packages/web/src/components/dashboard/)

| 组件 | 功能 |
|------|------|
| `StatusSummaryBar` | 状态摘要栏 |
| `WorkflowRunCard` | 工作流运行卡片 |
| `WorkflowHistoryTable` | 历史记录表 |

### 10.4 状态管理

#### 10.4.1 Zustand Stores
- [workflow-store.ts](file:///workspace/packages/web/src/stores/workflow-store.ts) - 工作流构建器状态

#### 10.4.2 TanStack Query
- 服务端状态管理
- 缓存、后台刷新、乐观更新

#### 10.4.3 Context
- [ProjectContext.tsx](file:///workspace/packages/web/src/contexts/ProjectContext.tsx) - 项目上下文

### 10.5 自定义 Hooks

| Hook | 位置 | 功能 |
|------|------|------|
| `useSSE` | [hooks/useSSE.ts](file:///workspace/packages/web/src/hooks/useSSE.ts) | SSE 流式连接 |
| `useDashboardSSE` | [hooks/useDashboardSSE.ts](file:///workspace/packages/web/src/hooks/useDashboardSSE.ts) | 仪表盘 SSE |
| `useAutoScroll` | [hooks/useAutoScroll.ts](file:///workspace/packages/web/src/hooks/useAutoScroll.ts) | 自动滚动 |
| `useBuilderKeyboard` | [hooks/useBuilderKeyboard.ts](file:///workspace/packages/web/src/hooks/useBuilderKeyboard.ts) | 构建器键盘快捷键 |
| `useBuilderUndo` | [hooks/useBuilderUndo.ts](file:///workspace/packages/web/src/hooks/useBuilderUndo.ts) | 构建器撤销/重做 |
| `useBuilderValidation` | [hooks/useBuilderValidation.ts](file:///workspace/packages/web/src/hooks/useBuilderValidation.ts) | 构建器验证 |
| `useProviders` | [hooks/useProviders.ts](file:///workspace/packages/web/src/hooks/useProviders.ts) | AI 提供者列表 |

### 10.6 API 客户端

- **位置**：[lib/api.ts](file:///workspace/packages/web/src/lib/api.ts)
- **类型生成**：从 OpenAPI spec 自动生成 TypeScript 类型
  ```bash
  bun --filter @archon/web generate:types
  ```
- **生成文件**：[lib/api.generated.d.ts](file:///workspace/packages/web/src/lib/api.generated.d.ts)

### 10.7 UI 组件库

基于 **shadcn/ui + Radix UI + Tailwind CSS 4**：

- 位置：[components/ui/](file:///workspace/packages/web/src/components/ui/)
- 包含：Button、Card、Dialog、Input、Tabs、Tooltip、Badge、AlertDialog 等
- 样式系统：Tailwind v4 + tw-animate-css
- 工具类：`clsx` + `tailwind-merge`（`cn` 函数）

---

## 11. 后端服务

### 11.1 概述

后端服务基于 Hono 框架构建，提供 REST API、SSE 流式传输、Webhook 处理等功能。

**位置**：[packages/server/src/](file:///workspace/packages/server/src/)

**入口**：[index.ts](file:///workspace/packages/server/src/index.ts)

### 11.2 API 路由

**主路由文件**：[routes/api.ts](file:///workspace/packages/server/src/routes/api.ts)

#### 11.2.1 工作流管理

| 方法 | 路径 | 功能 |
|------|------|------|
| GET | `/api/workflows` | 列出可用工作流 |
| POST | `/api/workflows/validate` | 验证工作流定义 |
| GET | `/api/workflows/:name` | 获取单个工作流 |
| PUT | `/api/workflows/:name` | 保存工作流 |
| DELETE | `/api/workflows/:name` | 删除工作流 |
| DELETE | `/api/workflows/:name/node-sessions` | 重置节点会话 |

#### 11.2.2 工作流运行生命周期

| 方法 | 路径 | 功能 |
|------|------|------|
| POST | `/api/workflows/runs/:runId/resume` | 恢复失败的运行 |
| POST | `/api/workflows/runs/:runId/abandon` | 放弃运行 |
| DELETE | `/api/workflows/runs/:runId` | 删除运行 |

#### 11.2.3 代码库管理

| 方法 | 路径 | 功能 |
|------|------|------|
| GET | `/api/codebases` | 列出代码库 |
| GET | `/api/codebases/:id` | 获取代码库详情 |
| POST | `/api/codebases` | 注册代码库 |
| DELETE | `/api/codebases/:id` | 删除代码库 |
| GET | `/api/codebases/:id/env` | 列出环境变量键 |
| PUT | `/api/codebases/:id/env` | 更新环境变量 |
| DELETE | `/api/codebases/:id/env/:key` | 删除环境变量 |
| GET | `/api/codebases/:id/environments` | 列出隔离环境 |

#### 11.2.4 对话与消息

| 方法 | 路径 | 功能 |
|------|------|------|
| POST | `/api/conversations` | 创建对话 |
| POST | `/api/conversations/:id/message` | 发送消息 |
| GET | `/api/conversations/:id/messages` | 获取消息列表 |

#### 11.2.5 认证与身份

| 方法 | 路径 | 功能 |
|------|------|------|
| GET | `/api/auth/status` | Web 认证可用性 |
| POST | `/api/auth/github/device/start` | GitHub 设备流开始 |
| POST | `/api/auth/github/device/poll` | GitHub 设备流轮询 |
| GET | `/api/auth/github` | GitHub 连接状态 |
| DELETE | `/api/auth/github` | 断开 GitHub |

#### 11.2.6 系统

| 方法 | 路径 | 功能 |
|------|------|------|
| GET | `/api/health` | 健康检查 |
| GET | `/api/update-check` | 更新检查 |
| GET | `/api/providers` | 列出 AI 提供者 |
| GET | `/api/commands` | 列出命令 |
| GET | `/api/openapi.json` | OpenAPI 规范 |

#### 11.2.7 工件

| 方法 | 路径 | 功能 |
|------|------|------|
| GET | `/api/runs/:runId/artifacts` | 列出工件文件 |
| GET | `/api/artifacts/:runId/*` | 提供工件文件 |

### 11.3 Webhook 端点

| 方法 | 路径 | 功能 |
|------|------|------|
| POST | `/webhooks/github` | GitHub Webhook |

- 签名验证（HMAC SHA-256）
- 立即返回 200，异步处理

### 11.4 内部端点（仅 App 模式）

| 方法 | 路径 | 功能 |
|------|------|------|
| POST | `/internal/git-credential` | Git 凭证助手 |

⚠️ **安全注意**：内部端点分发实时凭证，必须绑定到 `127.0.0.1` 或由反向代理在生产环境中拦截。

### 11.5 OpenAPI 与 Zod

- 所有 API 路由使用 Zod Schema 验证
- 通过 `@hono/zod-openapi` 自动生成 OpenAPI 3.0 规范
- 路由 Schema 位置：[routes/schemas/](file:///workspace/packages/server/src/routes/schemas/)
- 约定：`registerOpenApiRoute(createRoute({...}), handler)`

### 11.6 启动流程

1. 剥离 CWD 中的 `.env` 键（防止污染）
2. 加载环境变量（`.env` + `~/.archon/.env` + `./.archon/.env`）
3. 注册 AI 提供者
4. 初始化数据库连接
5. 启动平台适配器（Slack/Telegram/GitHub 等）
6. 启动清理调度器
7. 启动 HTTP 服务器

---

## 12. 配置与部署

### 12.1 配置文件

#### 12.1.1 环境变量
- **位置**：`.env.example` 为模板
- 用户级：`~/.archon/.env`
- 项目级：`.archon/.env`

#### 12.1.2 YAML 配置
- **全局配置**：`~/.archon/config.yaml`
- **项目配置**：`.archon/config.yaml`

**配置示例**：
```yaml
assistants:
  claude:
    model: sonnet
    settingSources:
      - project
      - user
  codex:
    model: gpt-5.3-codex
    modelReasoningEffort: medium
    webSearchMode: live

worktree:
  baseBranch: main
  initSubmodules: true

docs:
  path: docs

defaults:
  loadDefaultCommands: true
  loadDefaultWorkflows: true
```

### 12.2 配置加载顺序

优先级从高到低：
1. 工作流级别选项（YAML 中的 `model`、`modelReasoningEffort` 等）
2. 配置文件默认值（`.archon/config.yaml` 的 `assistants.*`）
3. SDK 默认值

### 12.3 Docker 部署

- **Dockerfile**：根目录
- **docker-compose.yml**：包含应用 + PostgreSQL
- **部署配置**：[deploy/](file:///workspace/deploy/) 目录
- **支持**：
  - 独立 Docker 镜像
  - Docker Compose（含 PostgreSQL）
  - Cloud-init 配置

### 12.4 端口分配

- **默认端口**：3090
- **工作树端口**：自动分配（3190-4089 范围，基于路径哈希）
- **覆盖**：`PORT=4000 bun dev`
- **确定性**：同一工作树始终获得同一端口

---

## 13. 开发与测试

### 13.1 开发命令

```bash
# 启动服务器 + Web UI（热重载）
bun run dev

# 仅启动后端
bun run dev:server

# 仅启动前端
bun run dev:web

# 重新生成前端 API 类型
bun run dev:server  # 服务器先运行
bun --filter @archon/web generate:types
```

### 13.2 测试

```bash
# 运行所有测试（按包隔离）
bun run test

# 单包测试
bun test packages/core/src/handlers/command-handler.test.ts

# Watch 模式
bun test --watch
```

**测试隔离注意事项**：
- Bun 的 `mock.module()` 是进程全局的且不可逆
- 有冲突 mock 的测试文件分到不同的 `bun test` 调用中
- **不要从仓库根目录运行 `bun test`**（会导致约 135 个 mock 污染失败）
- 始终使用 `bun run test`（按包隔离）

### 13.3 代码质量

```bash
# 类型检查
bun run type-check

# Lint
bun run lint
bun run lint:fix

# 格式化
bun run format
bun run format:check
```

**ESLint 策略**：
- 零警告（`--max-warnings 0`）
- 几乎不使用内联禁用注释
- 禁止无理由的 `any` 类型

### 13.4 预 PR 验证

```bash
bun run validate
```

检查项（7 项必须全部通过）：
1. `check:bundled` - 内置默认文件同步
2. `check:bundled-skill` - 内置技能同步
3. `check:bundled-schema` - 内置 Schema 同步
4. `type-check` - 类型检查
5. `lint` - Lint 检查
6. `format:check` - 格式检查
7. `test` - 测试

### 13.5 Git 工作流

**分支策略**：
- `main` - 发布分支，禁止直接提交
- `dev` - 开发分支，所有功能分支从 `dev` 分出并合并回 `dev`

**发布流程**：
1. 使用 `/release` 技能
2. 比较 `dev` 和 `main`
3. 生成变更日志
4. 版本号递增
5. 创建 PR 合并 `dev` 到 `main`

**版本号**：遵循语义化版本（SemVer）
- `/release` - 补丁版本
- `/release minor` - 次版本
- `/release major` - 主版本

### 13.6 内置命令与工作流

添加/编辑默认文件后：
```bash
bun run generate:bundled      # 更新内置默认
bun run generate:bundled-schema  # 更新内置 Schema
```

---

## 附录 A：核心设计原则

### A.1 工程原则

1. **KISS（保持简单）**：优先直接的控制流，而非巧妙的元编程
2. **YAGNI（你不会需要它）**：没有具体用例不添加配置/接口
3. **DRY + 三次法则**：相同模式出现至少三次后再提取共享工具
4. **SRP + ISP（单一职责 + 接口隔离）**：每个模块专注一个关注点
5. **快速失败 + 显式错误**：尽早抛出清晰的错误，绝不静默吞错

### A.2 类型安全

- 严格 TypeScript 配置
- 所有函数有完整类型注解
- 禁止无理由的 `any` 类型
- 所有主要抽象都有接口
- Zod Schema 驱动的运行时验证

### A.3 安全

- 绝不记录或暴露令牌/密钥
- Webhook 签名验证
- 内部端点保护（loopback 绑定）
- 环境变量加密存储（AES-256-GCM）
- 用户 ID 脱敏日志

---

## 附录 B：命令行快速参考

```bash
# 工作流
bun run cli workflow list                    # 列出工作流
bun run cli workflow run <name> <args>       # 运行工作流
bun run cli workflow status                  # 活动运行状态
bun run cli workflow runs                    # 最近运行列表
bun run cli workflow get <run-id>            # 运行详情
bun run cli workflow resume <run-id>         # 恢复失败运行
bun run cli workflow abandon <run-id>        # 放弃运行
bun run cli workflow cleanup [days]          # 清理旧记录

# 隔离环境
bun run cli isolation list                   # 列出活动工作树
bun run cli isolation cleanup [days]         # 清理过期环境
bun run cli isolation cleanup --merged       # 清理已合并分支

# 验证
bun run cli validate workflows               # 验证所有工作流
bun run cli validate commands                # 验证所有命令

# 其他
bun run cli doctor                           # 环境检查
bun run cli serve                            # 启动 Web UI 服务器
bun run cli version                          # 显示版本
```
