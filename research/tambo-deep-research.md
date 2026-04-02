# Tambo 深度研究报告（修订版）

> 研究日期：2026-03-31  
> 研究对象：[tambo-ai/tambo](https://github.com/tambo-ai/tambo)  
> SDK 版本：`@tambo-ai/react` v1.2.x（npm 当前最新）  
> 数据来源：官方源码、官方文档、真实 SSE 抓包数据

---

## 目录

1. [项目概览](#项目概览)
2. [核心架构](#核心架构)
3. [数据格式（核心）](#数据格式核心)
4. [两种组件模式](#两种组件模式)
5. [完整请求流程](#完整请求流程)
6. [SDK API 参考](#sdk-api-参考)
7. [与其他框架对比](#与其他框架对比)
8. [设计模式总结](#设计模式总结)

---

## 项目概览

Tambo 是一个专为 React 设计的 Generative UI 框架，其核心理念是：**将 React 组件注册为 LLM 可调用的工具，让 AI 在对话中动态决定渲染哪个组件、传什么 props**。

| 属性 | 详情 |
|------|------|
| **GitHub 组织** | tambo-ai |
| **主包** | `@tambo-ai/react` |
| **技术栈** | React + NestJS + Vercel AI SDK + Drizzle + PostgreSQL |
| **许可证** | MIT |
| **仓库结构** | Turborepo monorepo |
| **部署方式** | Tambo Cloud（托管）或 Docker 自托管 |

**核心愿景**：让应用适应用户，而不是让用户适应应用。

### 仓库结构

```
tambo/
├── react-sdk/          # @tambo-ai/react，开发者使用的 SDK
├── cli/                # tambo CLI 工具
├── create-tambo-app/   # 脚手架工具
├── showcase/           # 演示应用
├── docs/               # 文档站
├── apps/
│   ├── web/            # Tambo Cloud 前端（Next.js）
│   └── api/            # Tambo Cloud 后端（NestJS）
└── packages/
    ├── backend/        # LLM 调用 + 流式处理逻辑
    ├── core/           # 纯工具库（验证、JSON、加密等）
    └── db/             # Drizzle schema + 数据库操作
```

---

## 核心架构

### 整体数据流

```
用户输入
  │
  ▼
React SDK（useTamboThreadInput）
  │  HTTP POST
  ▼
Tambo Backend（NestJS API）
  │
  ├── acquireRunLock()        防止并发 run
  ├── LLM 调用（Vercel AI SDK）
  │     └── Tool Call 流式输出（组件 props JSON）
  ├── ComponentStreamTracker  增量 JSON 解析
  │
  ▼ SSE 事件流（AG-UI 协议 + tambo.component.* 扩展）
  │
React SDK（streamReducer / eventaccumulator）
  │
  ▼
ComponentRenderer
  │  RFC 6902 JSON Patch 累积 apply
  ▼
React 组件渲染（逐 prop 更新）
```

### Provider 层级（TamboProvider 内部）

`TamboProvider` 是一个复合 Provider，内部按顺序嵌套：

```
TamboClientProvider         → API 客户端 + 认证
  TamboRegistryProvider     → 组件 & 工具注册表
    TamboContextHelpersProvider   → contextHelpers 管理
      TamboContextAttachmentProvider
        TamboInteractableProvider → Interactable 组件追踪
          TamboConfigContext
            TamboStreamProvider   → 流式状态管理
              TamboThreadInputProvider → 共享输入状态
```

---

## 数据格式（核心）

这是 Tambo 最关键的部分，也是理解整个系统的钥匙。Tambo 的数据格式分为三层叠加。

### 第一层：SSE（传输协议）

所有后端到前端的数据，均通过 **Server-Sent Events** 传输，每行格式为：

```
data: {...JSON...}\n\n
```

这是单向流（服务端 → 客户端），不是 WebSocket。

---

### 第二层：AG-UI 事件协议（外壳格式）

每条 SSE 消息都是一个符合 **AG-UI（Agent-User Interaction Protocol）** 规范的 JSON 事件。AG-UI 是 CopilotKit 主导的开放协议，tambo 在其之上扩展了组件相关事件。

标准 AG-UI 事件示例（来自真实抓包）：

```json
{"type":"RUN_STARTED","threadId":"thr_SJZfuOi.b66cd6","runId":"run_9qNB0tAE.d03e04","timestamp":1775057580427}

{"type":"THINKING_TEXT_MESSAGE_START","timestamp":1775057581413}

{"type":"THINKING_TEXT_MESSAGE_CONTENT","delta":"**Considering UI options**\n\nI","timestamp":1775057583336}

{"type":"THINKING_TEXT_MESSAGE_END","timestamp":1775057585651}

{"type":"TEXT_MESSAGE_START","messageId":"msg_dwaILMPx.e45366","role":"assistant","timestamp":1775057587032}

{"type":"TEXT_MESSAGE_CONTENT","messageId":"msg_dwaILMPx.e45366","delta":"I don't have a Table UI component","timestamp":1775057587110}

{"type":"TEXT_MESSAGE_END","messageId":"msg_dwaILMPx.e45366","timestamp":1775057588481}

{"type":"RUN_FINISHED","threadId":"thr_SJZfuOi.b66cd6","runId":"run_9qNB0tAE.d03e04","timestamp":1775057588717}
```

AG-UI 事件类型汇总：

| 事件类型 | 说明 |
|---------|------|
| `RUN_STARTED` | 一次 AI run 开始 |
| `RUN_FINISHED` | run 结束 |
| `THINKING_TEXT_MESSAGE_START/CONTENT/END` | 模型 thinking/reasoning 流式输出 |
| `TEXT_MESSAGE_START/CONTENT/END` | 普通文本消息流式输出 |
| `CUSTOM` | 扩展事件（tambo 用于组件事件） |

---

### 第三层：tambo 组件事件（CUSTOM 扩展）

tambo 通过 AG-UI 的 `type: "CUSTOM"` 字段扩展了组件生命周期事件，`name` 字段区分具体事件：

#### 事件 1：`tambo.component.start`

组件开始生成：

```json
{
  "type": "CUSTOM",
  "name": "tambo.component.start",
  "value": {
    "messageId": "msg_a2ssoCvN.0a2503",
    "componentId": "message-Ak4l9f0qngFNKc9fHQKL5",
    "componentName": "Graph"
  },
  "timestamp": 1775057585653
}
```

#### 事件 2：`tambo.component.props_delta`（最关键）

Props 增量更新，使用 **RFC 6902 JSON Patch** 格式描述变化：

```json
{
  "type": "CUSTOM",
  "name": "tambo.component.props_delta",
  "value": {
    "componentId": "message-Ak4l9f0qngFNKc9fHQKL5",
    "operations": [
      {"op": "replace", "path": "/data", "value": {"type": "bar", "labels": ["John Brown", "Jim Green"]}}
    ],
    "streamingStatus": {
      "_tambo_statusMessage": "done",
      "_tambo_completionStatusMessage": "done",
      "data": "streaming",
      "title": "started"
    }
  },
  "timestamp": 1775057585708
}
```

`operations` 字段是标准的 JSON Patch 操作数组，op 可以是 `add` / `replace` / `remove`。

`streamingStatus` 追踪每个 prop 的独立流式状态，值为 `"started" | "streaming" | "done"`，这就是 `useTamboStreamStatus` 中 `propStatus` 的数据来源。

#### 真实的 props 构建过程（来自抓包数据）

以下是一个 `Graph` 组件 props 从无到有的完整过程：

```
step 1:  {"op":"add", "path":"/_tambo_statusMessage", "value":""}
step 2:  {"op":"replace", "path":"/_tambo_statusMessage", "value":"creating a UI visualization from your table data"}
step 3:  {"op":"add", "path":"/_tambo_completionStatusMessage", "value":"created a UI visualization"}
step 4:  {"op":"add", "path":"/data", "value":{}}                              ← data 字段出现
step 5:  {"op":"replace", "path":"/data", "value":{"type":""}}
step 6:  {"op":"replace", "path":"/data", "value":{"type":"bar"}}
step 7:  {"op":"replace", "path":"/data", "value":{"type":"bar","labels":[""]}}
step 8:  {"op":"replace", "path":"/data", "value":{"type":"bar","labels":["John Brown"]}}
...
step N:  {"op":"replace", "path":"/data", "value":{"type":"bar","labels":["John Brown","Jim Green","Joe Black"],"datasets":[{"label":"Age","data":[32,42,32],"color":"#4F46E5"}]}}
         → data 字段 done
step N+1:{"op":"add", "path":"/title", "value":""}                             ← title 字段出现
step N+2:{"op":"replace", "path":"/title", "value":"Ages (from your dataset)"}
         → title 字段 done
step N+3:{"op":"add", "path":"/showLegend", "value":false}                     ← 布尔值直接 done
step N+4:{"op":"add", "path":"/variant", "value":"bordered"}
step N+5:{"op":"add", "path":"/size", "value":"default"}
step N+6:{"op":"add", "path":"/className", "value":null}
```

**关键规律**：
- 字符串 props 是逐字符流式增长的（因为 LLM 在 token-by-token 生成 JSON 字符串值）
- 对象/数组 props 整体 replace（内部也是逐步扩展）
- 布尔值、null 等原始值一次性到达
- `_tambo_*` 开头的是内部状态字段，会在最终 props 中被 strip 掉

#### 事件 3：`tambo.component.end`

组件生成完成，包含 final props 兜底：

```json
{
  "type": "CUSTOM",
  "name": "tambo.component.end",
  "value": {
    "componentId": "message-Ak4l9f0qngFNKc9fHQKL5",
    "finalProps": {
      "_tambo_statusMessage": "creating a UI visualization from your table data",
      "_tambo_completionStatusMessage": "created a UI visualization",
      "data": {
        "type": "bar",
        "labels": ["John Brown", "Jim Green", "Joe Black"],
        "datasets": [{"label": "Age", "data": [32, 42, 32], "color": "#4F46E5"}]
      },
      "title": "Ages (from your dataset)",
      "showLegend": false,
      "variant": "bordered",
      "size": "default",
      "className": null
    }
  },
  "timestamp": 1775057585830
}
```

### 数据格式总结

```
SSE（传输层）
  └── AG-UI 事件（协议层）
        ├── 标准事件：RUN_STARTED / TEXT_MESSAGE_* / RUN_FINISHED
        └── CUSTOM 扩展：
              ├── tambo.component.start      → 组件初始化
              ├── tambo.component.props_delta → RFC 6902 JSON Patch + streamingStatus
              └── tambo.component.end         → finalProps 兜底
```

### 前端如何处理这些事件

```
SSE 事件到达
  │
  ▼
streamReducer（eventaccumulator.ts）
  │  将 JSON Patch operations 逐条 apply 到本地 props 对象
  ▼
React state 更新
  │
  ▼
ComponentRenderer
  │  解析 TamboComponentContent（含部分/完整 props）
  │  查找组件注册表
  │  带 streamingStatus 渲染组件
  ▼
用户组件渲染（可通过 useTamboStreamStatus 感知每个 prop 状态）
```

---

## 两种组件模式

### Generative Components（生成式组件）

**定义**：AI 按需创建的组件实例，出现在消息流中，渲染一次。

**注册方式**（声明式数组，传入 TamboProvider）：

```typescript
import { z } from "zod";
import type { TamboComponent } from "@tambo-ai/react";

const components: TamboComponent[] = [
  {
    name: "Graph",                              // AI 识别用的名字
    description: "Displays data as charts using Recharts library",  // 关键：AI 用描述来决策
    component: Graph,                           // 真实的 React 组件
    propsSchema: z.object({                     // 字段名是 propsSchema，不是 schema
      data: z.array(z.object({
        name: z.string(),
        value: z.number()
      })),
      type: z.enum(["line", "bar", "pie"]),
    }),
  },
];

function App() {
  return (
    <TamboProvider
      apiKey={process.env.NEXT_PUBLIC_TAMBO_API_KEY}
      userKey={currentUserId}
      components={components}
    >
      <YourApp />
    </TamboProvider>
  );
}
```

**消息结构**：当 AI 选择一个组件后，该组件以 `TamboComponentContent` 的形式存在于消息的 `content` 数组中：

```typescript
interface TamboComponentContent {
  type: "component";
  id: string;           // 组件实例 ID（用作 React key）
  name: string;         // 组件名称
  props: Record<string, unknown>;   // 当前 props（流式更新中会变）
  streamingState?: "started" | "streaming" | "done";
  renderedComponent?: ReactElement | null;   // 预渲染的 React 元素
}
```

**渲染方式**：

```typescript
const { thread } = useTamboThread();

// 消息的 content 是一个 Content[] 数组，可能包含 text 和 component 块
thread.messages.map(message =>
  message.content.map((block, i) => {
    if (block.type === "text") return <p key={i}>{block.text}</p>;
    if (block.type === "component") {
      return (
        <ComponentRenderer
          key={block.id}       // 用 block.id 保证流式更新时组件不重建
          content={block}
          threadId={thread.id}
          messageId={message.id}
        />
      );
    }
  })
);
```

**流式期间的组件行为**：

```typescript
// 组件内部可以感知自己各个 prop 的流式状态
function Graph({ data, title, type }) {
  const { streamStatus, propStatus } = useTamboStreamStatus();

  return (
    <div>
      {/* title 完成前显示骨架 */}
      {propStatus["title"]?.isSuccess
        ? <h3>{title}</h3>
        : <div className="h-4 bg-gray-200 animate-pulse" />}

      {/* data 完成后才渲染图表 */}
      {propStatus["data"]?.isSuccess && <ChartLibrary data={data} type={type} />}

      {/* 整体流式期间显示加载指示 */}
      {streamStatus.isStreaming && <LoadingDots />}
    </div>
  );
}
```

---

### Interactable Components（可交互组件）

**定义**：开发者**预先放置在 UI 中**的组件，AI 可以观察其当前 props 并通过自然语言修改它们。这是与 Generative Component 的根本区别——不是 AI 按需创建的，而是开发者放置的。

**注册方式**（HOC 包装）：

```typescript
import { withTamboInteractable } from "@tambo-ai/react";

// 用 HOC 包装普通 React 组件
const InteractableNote = withTamboInteractable(Note, {
  componentName: "Note",
  description: "A note supporting title, content, and color modifications",
  propsSchema: z.object({
    title: z.string(),
    content: z.string(),
    color: z.enum(["white", "yellow", "blue", "green"]).optional(),
  }),
});

// 直接放在 JSX 里（不经过 AI 创建）
function App() {
  return (
    <TamboProvider ...>
      <Chat />
      <InteractableNote
        id="note-1"              // 必须提供 id，AI 通过 id 定位
        title="My Note"
        content="Start writing..."
      />
    </TamboProvider>
  );
}
```

**工作原理**：`withTamboInteractable` HOC 自动做两件事：
1. **Automatic Context Sending**：将组件当前 props 注入 AI 上下文，AI 能"看到"组件现在的状态
2. **Automatic Tool Registration**：自动注册 update tool，AI 可以调用它来修改组件 props

开发者**不需要**手动定义 actions 或 onAction 回调，tambo 全部自动处理。

**两种模式对比**：

| 维度 | Generative Component | Interactable Component |
|------|---------------------|----------------------|
| **谁放置** | AI（按需创建） | 开发者（预先放置） |
| **出现在哪** | 消息流中 | 固定在 UI 布局里 |
| **注册方式** | TamboComponent[] 数组 | withTamboInteractable HOC |
| **AI 能做什么** | 创建 + 传 props | 读取当前状态 + 修改 props |
| **典型场景** | 图表、分析卡片、搜索结果 | 笔记、设置面板、购物车 |

---

## 完整请求流程

### Phase 1：初始化

```
应用启动
  → TamboProvider 初始化，建立 8 层 Provider 树
  → 组件注册（TamboComponent[] → 内部 Registry Map）
  → Zod schema → JSON Schema 转换（给 LLM function calling 用）
  → 工具注册（TamboTool[]）
  → Interactable 组件注册（withTamboInteractable 自动完成）
```

### Phase 2：用户发消息

```
用户输入 → useTamboThreadInput.submit()
  → acquireRunLock()（防止同一 thread 并发 run）
  → 乐观 UI 更新（streamReducer 先派发合成事件）
  → HTTP POST → Tambo API /v1/threads/:id/runs
```

### Phase 3：后端处理

```
NestJS API 接收请求
  → ThreadsService.advanceThreadStreaming()
  → 构建 LLM prompt（对话历史 + 组件工具定义 + contextHelpers）
  → AISdkClient（Vercel AI SDK）流式调用 LLM
  → LLM 决策：
      ├── 纯文本回复 → 直接 TEXT_MESSAGE_* 事件流
      └── 调用组件工具 → ComponentStreamTracker 增量解析 JSON
```

### Phase 4：流式传输

```
后端按顺序 SSE 推送：
  RUN_STARTED
  [可选] THINKING_TEXT_MESSAGE_*（reasoning 模型）
  CUSTOM tambo.component.start
  CUSTOM tambo.component.props_delta × N   ← 每个 JSON Patch 操作一条
  CUSTOM tambo.component.end
  TEXT_MESSAGE_*（可选的文字说明）
  RUN_FINISHED
```

### Phase 5：前端渲染

```
streamReducer 接收事件
  → JSON Patch apply 到组件 props
  → React state 更新 → 重渲染
  → ComponentRenderer 按 streamingState 决定渲染策略
  → 组件内 useTamboStreamStatus 可感知 propStatus
  → component.end 到达后 streamingState = "done"
```

### Phase 6：Interactable 的更新路径

```
用户对话："更新这个笔记的内容"
  → AI 观察到 InteractableNote 的当前 props（自动注入的上下文）
  → AI 调用自动注册的 update_Note 工具
  → 后端将 props 变更推送到前端
  → withTamboInteractable HOC 更新组件 props
  → React 重渲染（用户看到笔记内容变化）
```

---

## SDK API 参考

### TamboProvider Props

| Prop | 类型 | 必须 | 说明 |
|------|------|------|------|
| `apiKey` | `string` | ✅ | Tambo API Key |
| `userKey` | `string` | ✅\* | 用户唯一标识（服务端/可信环境） |
| `userToken` | `string` | ✅\* | OAuth token（客户端/不可信环境） |
| `components` | `TamboComponent[]` | | 注册的组件列表 |
| `tools` | `TamboTool[]` | | 注册的工具列表 |
| `mcpServers` | `McpServerInfo[]` | | MCP 服务器配置 |
| `contextHelpers` | `ContextHelpers` | | 给 AI 传额外上下文的函数 |
| `tamboUrl` | `string` | | 自托管时覆盖 API 地址 |
| `initialMessages` | `InitialInputMessage[]` | | 新 thread 的初始消息种子 |

\* `userKey` 和 `userToken` 二选一，必须提供其中一个。

### TamboComponent 类型

```typescript
interface TamboComponent {
  name: string;                    // 组件名（AI 识别用）
  description: string;             // 组件描述（AI 决策用，写好很重要）
  component: ComponentType<any>;   // React 组件
  propsSchema?: SupportedSchema;   // Zod / Valibot / ArkType / JSON Schema
  loadingComponent?: ComponentType; // 流式期间的 loading 组件
  associatedTools?: TamboTool[];   // 绑定的工具（组件需要调用时）
  annotations?: ToolAnnotations;   // 行为注解
}
```

### TamboTool 类型

```typescript
interface TamboTool {
  name: string;
  description: string;
  tool: (params: any) => Promise<any>;   // 实际执行函数（在浏览器中运行）
  inputSchema: SupportedSchema;
  outputSchema?: SupportedSchema;
  annotations?: ToolAnnotations;
}
```

工具和组件是两个独立的概念。工具是 AI 可以调用来获取数据或执行操作的函数（在浏览器端运行），不负责渲染 UI。

### 核心 Hooks

| Hook | 用途 |
|------|------|
| `useTambo()` | 主 hook，提供 thread 状态、streaming 状态、thread 管理、组件注册等 |
| `useTamboThreadInput()` | 处理用户输入、提交、图片上传 |
| `useTamboThread(threadId)` | React Query hook，获取单个 thread |
| `useTamboThreadList()` | React Query hook，获取用户的 thread 列表 |
| `useTamboComponentState(key, initial)` | 组件内的持久化状态（类似 useState，但同步到服务器） |
| `useTamboStreamStatus()` | 获取组件整体 + 每个 prop 的流式状态 |
| `useTamboSuggestions()` | AI 驱动的消息建议 |
| `useTamboCurrentMessage()` | 在组件内访问触发它的消息 |
| `useTamboCurrentComponent()` | 在组件内访问自身的元数据（含 Interactable） |

### MCP 集成

Tambo 使用 HTTP transport 连接 MCP 服务器（不是 stdio）：

```typescript
import { MCPTransport } from "@tambo-ai/react/mcp";

<TamboProvider
  mcpServers={[
    {
      name: "filesystem",
      url: "http://localhost:8261/mcp",
      transport: MCPTransport.HTTP,
    }
  ]}
>
```

MCP 支持完整协议：tools、prompts、resources、elicitations、sampling。

### contextHelpers 用法

给 AI 传递额外上下文，让 AI 了解应用当前状态：

```typescript
<TamboProvider
  contextHelpers={{
    currentPage: () => ({ key: "page", value: window.location.pathname }),
    selectedItems: () => ({
      key: "selectedItems",
      value: selectedItems.map(i => i.name).join(", ")
    }),
  }}
>
```

---

## 与其他框架对比

### Tambo 在 Generative UI 生态中的定位

当前 Generative UI 领域主要有三层协议栈：

```
┌──────────────────────────────────────────────┐
│  UI 规范层（描述 AI 生成什么 UI）               │
│  A2UI（Google）/ Open-JSON-UI（OpenAI）        │
│  / json-render（Vercel）/ Tambo               │
├──────────────────────────────────────────────┤
│  运行时交互层（Agent ↔ 前端的通信协议）          │
│  AG-UI（CopilotKit）                          │
├──────────────────────────────────────────────┤
│  Agent 协调层（Agent ↔ Agent）                 │
│  A2A（Google）/ MCP（Anthropic）              │
└──────────────────────────────────────────────┘
```

Tambo 的位置：**在 AG-UI 协议之上、深度绑定 React 生态的全栈 Generative UI 框架**。

### 与主要竞品对比

| 维度 | Tambo | json-render（Vercel） | A2UI（Google） | CopilotKit |
|------|-------|----------------------|----------------|------------|
| **定位** | React 全栈框架 | JS 框架（声明式 JSON 规范） | 跨平台协议 | 运行时 + UI 工具包 |
| **渲染方式** | Tool Call → 真实 React 组件 | AI → JSON spec → Renderer | AI → JSON → 客户端原生组件 | Tool Call → 预建组件 |
| **流式** | ✅ RFC 6902 JSON Patch | ✅ JSONL RFC 6902 Patch | ⚠️ JSONL，渐进渲染滞后 | ✅ AG-UI 事件流 |
| **框架绑定** | React 专用 | JS 多框架（React/Vue/Svelte） | 框架无关 | React 为主 |
| **跨平台** | ❌ | ✅（含 React Native） | ✅（含 Flutter、Swift） | ❌ |
| **自带后端** | ✅（NestJS + PostgreSQL） | ❌ | ❌ | ✅（Node.js） |
| **MCP 支持** | ✅ 完整协议 | ✅（@json-render/mcp） | ❌ | ✅ |
| **开发者体验** | 注册即用，API 简洁 | Catalog 定义清晰 | 协议层，需自建渲染器 | 功能全但配置复杂 |

**核心差异总结**：

- **Tambo vs json-render**：两者都用 Zod schema + JSON Patch 流式，但 Tambo 将 React 组件直接注册为 LLM tool，不经过中间的 JSON spec 层；json-render 有一层 spec → 渲染的映射，更适合跨框架场景
- **Tambo vs A2UI**：A2UI 是跨平台协议（Flutter、Angular、Lit 等），Tambo 只做 React 但集成更深
- **Tambo vs CopilotKit**：CopilotKit 的 AG-UI 是 Tambo 的底层传输协议，两者不是竞争关系，CopilotKit 可以承载 Tambo 风格的组件

---

## 设计模式总结

### 1. Component-as-Tool 模式

Tambo 最核心的设计：React 组件 = LLM Tool。`propsSchema` 直接成为 LLM function calling 的参数定义，AI 通过调用 `show_<ComponentName>` 来触发渲染。

这意味着 `description` 字段极其重要——AI 完全依赖描述来决定用哪个组件。

### 2. RFC 6902 JSON Patch 流式更新

不发完整 props，只发 diff。前端 `streamReducer` 将 patch 累积 apply。这使得：
- 大型 props 对象可以渐进渲染
- 每个字段有独立的完成状态（`propStatus`）
- 流式中途的中间状态也可以安全渲染

### 3. Optimistic UI

用户提交消息后，前端 `streamReducer` 立即派发合成事件更新 UI，不等服务器响应。实际数据到来后再更新/修正。

### 4. 双向 Interactable

`withTamboInteractable` HOC 实现了"AI 可读可写的 React 组件"——AI 能看到组件当前状态（context sending），也能通过自动注册的 tool 修改它（tool registration）。两者都是 HOC 自动完成的，开发者零配置。

### 5. Content Block 消息模型

消息的 `content` 是 typed block 数组（类似 Anthropic API 的 content blocks）：

```typescript
type Content = TextContent | TamboComponentContent | TamboToolUseContent | ToolResultContent | ResourceContent;
```

这让文本和 UI 组件自然共存于同一条消息中，渲染时按 block 类型分发处理。

---

*本文档基于官方源码、官方文档（docs.tambo.co）以及真实 SSE 抓包数据整理，所有代码示例均来自官方或验证过的实际 API。*
