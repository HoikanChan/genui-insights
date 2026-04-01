# Google A2UI 项目调研报告

**调研日期**: 2026-03-31（修订：2026-04-01）
**项目地址**: https://github.com/google/A2UI
**当前版本**: v0.8（Stable）/ v0.9（Draft）
**文档地址**: https://a2ui.org
**许可证**: Apache 2.0

> ⚠️ **[修订]** 原报告版本标注"v0.9 (Draft)"有误。截至 2026-04-01，A2UI **当前稳定版本为 v0.8**，v0.9 仍为 Draft 阶段。v0.8 包含 Surfaces、组件系统、数据绑定、邻接表模型等完整功能；v0.9 新增 `createSurface` 消息类型、客户端函数、自定义目录和扩展规范。

---

## 项目概要

A2UI (Agent to UI) 是 Google 开源的协议规范，用于定义 Agent 与 UI 之间的通信标准。它提供了一种基于 JSON 的流式 UI 协议，使 Agent 能够动态生成和更新用户界面。

**核心定位**：
- 不是 UI 框架，而是通信协议规范
- 专注于 Agent → UI 的单向流式渲染
- 强调 UI 结构与应用数据的分离
- 支持增量更新和动态渲染

**项目状态**：
- 当前版本 **v0.8**（Stable，当前生产版本）
- **v0.9**（Draft 阶段）：新增 `createSurface`、客户端函数、自定义目录、扩展规范
- 官方文档站点：https://a2ui.org
- **许可证**：Apache 2.0
- **发布时间**：2025 年 12 月 15 日公开开源

**生产验证**（原报告缺失）：
- **Opal**：Google 内部 AI mini-apps 平台，支持数十万用户，是 A2UI 的核心生产用例
- **Gemini Enterprise**：企业级 Agent 自定义 UI 响应
- **Flutter GenUI SDK**：跨平台生成式 UI 框架，底层使用 A2UI

---

## 核心技术点

### 1. 四种核心消息类型

A2UI 协议定义了四种服务器到客户端的消息类型：

1. **`createSurface`**: 创建新的 UI 表面（Surface）
   - 初始化渲染上下文
   - 指定组件目录（catalogId）
   - 配置主题参数
   - 可选启用 `sendDataModel`（客户端发送完整数据模型状态）

2. **`updateComponents`**: 更新或添加组件
   - 扁平化的组件列表
   - 通过 ID 引用建立组件树（邻接表结构）
   - 支持增量更新

3. **`updateDataModel`**: 更新数据模型
   - 使用 JSON Pointer 定位数据路径
   - 支持部分更新数据
   - 触发数据绑定组件的重新渲染

4. **`deleteSurface`**: 删除 UI 表面
   - 清理整个 UI 区域
   - 释放资源

### 2. 数据绑定系统

A2UI 的数据绑定是其核心创新之一，支持三种绑定方式：

```typescript
// 1. 静态值
Literal: "Hello World"

// 2. JSON Pointer 路径绑定
Path: "/user/name"

// 3. 函数调用
FunctionCall: {
  function: "formatDate",
  arguments: { date: "/timestamp" }
}
```

**技术实现**：
- 使用 `DynamicString` / `DynamicNumber` / `DynamicBoolean` / `DynamicStringList` 类型
- JSON Pointer 遵循 RFC 6901 标准
- 函数调用支持在数据层进行转换和计算

### 3. 组件目录系统（Catalog）

A2UI 采用可替换的组件目录设计：

- **Basic Catalog**: 官方提供的标准组件（Text, Button, Row, Column, Image 等）
- **Custom Catalog**: 客户端可定义自己的组件目录
- **Catalog Agnostic**: 协议核心不绑定特定组件

**验证机制**：
- 通过 `$ref` 引用实现目录解耦
- 支持自定义组件的严格类型验证
- 要求遵循 `ComponentId` 和 `ChildList` 类型规范

### 4. 传输层解耦（重要更正）

> ⚠️ **[修订]** 原报告在"通信协议趋势"一节中将 A2UI 归类为"WebSocket（双向通信）"，这是不准确的。A2UI **协议本身不绑定任何特定传输层**，这是其核心设计原则之一。

A2UI 设计为传输层无关，官方已测试并支持的传输方式：

| 传输方式 | 说明 |
|---------|------|
| **A2A（Agent-to-Agent）** | 官方推荐，跨信任边界远程 Agent 通信 |
| **AG-UI（CopilotKit）** | 低延迟、共享状态的 Agent-UI 交互 |
| **SSE + JSON RPC** | Web 集成方案，单向流式 |
| **WebSocket** | 双向实时会话 |
| **REST** | 简单场景（无流式能力） |
| **MCP** | 作为工具输出或资源订阅 |

**传输契约要求**：
1. 可靠有序的消息传递
2. 清晰的消息帧分隔
3. 元数据支持（用于数据模型同步和能力交换）
4. 可选的双向能力（action 消息）

### 5. Prompt-First 方法（v0.9 重大转变）

v0.9 从 "structured output 优化" 转向 "prompt-first"：

**优势**：
- 更丰富的 schema 表达能力
- 模块化设计（common_types, basic_catalog, server_to_client 分离）
- 更灵活的组件目录

**代价**：
- 需要更复杂的后生成验证
- LLM 不受 schema 严格约束
- 需要健壮的错误处理和修正机制

---

## Agent-UI 交互模式

### 1. 单向流式渲染

```
Server (Agent) → [JSON Stream] → Client (Renderer)
```

**特点**：
- Agent 通过 JSON 流发送消息
- Client 逐条解析并增量构建 UI
- 支持渐进式渲染（流式输出）

### 2. 分离的 UI 结构和数据

A2UI 强调结构与数据的分离：

```
UI 结构（Components）  ←→  数据模型（Data Model）
     (静态/模板)               (动态/运行时)
```

**数据流**：
1. Agent 发送组件定义（结构）
2. Agent 发送数据模型更新（内容）
3. 组件通过数据绑定引用数据
4. 数据变化触发组件重新渲染

### 3. 增量更新机制

A2UI 支持细粒度的增量更新：

- **组件级更新**: 通过 `updateComponents` 更新特定组件
- **数据级更新**: 通过 `updateDataModel` 更新数据路径
- **局部重渲染**: 只更新受影响的部分

### 4. 用户交互处理

用户交互通过独立通道处理：

```
User Action → Client → [Action Message] → Server (Agent)
                                          ↓
                                   [New UI Stream] → Client
```

**关键特性**：
- `sendDataModel`: 客户端可发送完整数据模型状态
- Agent 获得完整的 UI 上下文（用户操作 + 当前状态）
- 支持上下文感知的智能响应

### 5. 多轮交互支持

A2UI 天然支持多轮对话：

```
Round 1: Agent → createSurface → updateComponents → updateDataModel
Round 2: User → action → Agent → updateDataModel
Round 3: User → action → Agent → updateComponents → updateDataModel
...
```

**状态管理**：
- 每个独立的 `surfaceId` 维护自己的状态
- `sendDataModel` 确保 Agent 获得完整上下文
- 支持跨轮次的渐进式 UI 演化

---

## 意图理解机制

### 1. LLM 驱动的 UI 生成

A2UI 的意图理解主要通过 LLM 实现：

**Prompt-First 方法**：
- 将 A2UI schema 直接嵌入 LLM prompt
- 要求 LLM 生成符合 schema 的 JSON
- 提供示例和 schema 描述

**优势**：
- LLM 可以理解复杂的 UI 需求
- 支持自然语言到 UI 的直接转换
- 灵活应对各种用户意图

### 2. Schema 驱动的约束

虽然 v0.9 采用 prompt-first，但仍通过 schema 约束：

- **类型系统**: 强类型约束组件属性
- **数据绑定**: 通过 `Dynamic*` 类型约束绑定方式
- **组件目录**: 限制 Agent 只能使用定义的组件

### 3. 后生成验证

由于 LLM 不受严格约束，需要后生成验证：

- **Schema 验证**: 检查生成的 JSON 是否符合 schema
- **结构验证**: 检查组件树的有效性（父-子引用）
- **错误处理**: 识别并尝试修正错误
- **重试机制**: 必要时请求 LLM 重新生成

### 4. 上下文感知的意图理解

通过 `sendDataModel` 机制：

- Agent 获得完整的 UI 状态
- 理解用户操作的历史上下文
- 支持基于状态的智能决策

---

## UI 组件生成策略

### 1. 基于目录的组件系统

A2UI 采用声明式组件系统：

```json
{
  "id": "root",
  "type": "Column",
  "properties": {
    "children": ["header",Title", "content"]
  }
}
```

**特点**：
- 组件通过 `type` 字段指定
- 属性通过 `properties` 对象定义
- 支持嵌套和引用

### 2. 邻接表结构

组件树通过邻接表表示：

```json
{
  "components": [
    { "id": "root", "type": "Column", ... },
    { "id": "header", "type": "Text", ... },
    { "id": "content", "type": "Row", ... }
  ]
}
```

**优势**：
- 扁平化表示，易于序列化
- 通过 ID 引用建立关系
- 支持增量更新

### 3. 模板化子组件生成

支持从数据列表生成子组件：

```json
{
  "type": "Column",
  "properties": {
    "children": {
      "type": "array",
      "template": "item",
      "path": "/items"
    }
  }
}
```

**功能**：
- 从数据模型动态生成子组件
- 支持列表渲染
- 数据驱动 UI 生成

### 4. 主题系统

支持主题配置：

```json
{
  "theme": {
    "primaryColor": "#00BFFF",
    "borderRadius": "8px"
  }
}
```

**特点**：
- 在 `createSurface` 时配置
- 目录定义主题 schema
- 全局样式控制

---

## 语义理解能力

### 1. 数据绑定的语义

A2UI 的数据绑定系统提供了语义层次：

- **JSON Pointer**: 明确的数据路径语义
- **FunctionCall**: 数据转换和计算的语义
- **Dynamic Types**: 动态值解析的语义

### 2. 组件语义

组件目录承载了 UI 语义：

- 每个组件类型有明确的用途（Text, Button, Image）
- 属性定义了组件的语义约束
- 主题系统提供了视觉语义

### 3. 交互语义

通过 action 消息传递交互语义：

```json
{
  "action": {
    "name": "submit",
    "context": {
      "formId": "loginForm",
      "values": { "username": "...", "password": "..." }
    }
  }
}
```

**特点**：
- 明确的动作类型（name）
- 丰富的上下文信息（context）
- 支持结构化的交互数据

### 4. 状态语义

通过 `sendDataModel` 传递状态语义：

- 完整的 UI 状态快照
- 支持状态感知的决策
- 跨轮次的语义连续性

---

## 可借鉴点

### 1. 清晰的结构与数据分离

**借鉴价值**: ⭐⭐⭐⭐⭐

A2UI 的结构与数据分离设计非常优雅：

- 组件定义只关注结构
- 数据模型只关注内容
- 通过数据绑定连接两者

**应用场景**:
- 任何需要动态 UI 的 Agent 系统
- 数据驱动的 UI 生成
- 模板化 UI 系统

### 2. 流式增量渲染

**借鉴价值**: ⭐⭐⭐⭐⭐

流式渲染提供了良好的用户体验：

- 支持 LLM 的流式输出
- 增量更新减少全量重渲染
- 渐进式加载提升性能

**应用场景**:
- 长时间运行的 Agent 任务
- 大型 UI 的分步构建
- 实时数据更新场景

### 3. 可扩展的组件目录系统

**借鉴价值**: ⭐⭐⭐⭐⭐

目录系统提供了极大的灵活性：

- 客户端可定义自己的组件
- 协议不绑定特定 UI 框架
- 支持渐进式功能扩展

**应用场景**:
- 需要自定义 UI 组件的场景
- 跨平台 UI 生成
- 企业级应用（限制组件范围）

### 4. 传输层解耦设计

**借鉴价值**: ⭐⭐⭐⭐

传输层解耦提供了通用性：

- 协议不依赖特定传输
- 支持多种集成方式
- 易于适配不同环境

**应用场景**:
- Web、移动端、桌面端统一协议
- 不同传输环境的适配
- 协议标准化

### 5. JSON Pointer 数据绑定

**借鉴价值**: ⭐⭐⭐⭐

JSON Pointer 提供了标准化的数据引用：

- 遵循 RFC 6901 标准
- 清晰的路径语义
- 易于实现和调试

**应用场景**:
- 任何需要数据绑定的系统
- 复杂数据结构的引用
- 跨系统的数据交互

### 6. Prompt-First 方法

**借鉴价值**: ⭐⭐⭐⭐

适合 LLM 的 prompt-first 方法：

- 充分利用 LLM 的生成能力
- 支持 rich schema 表达
- 灵活应对复杂需求

**应用场景**:
- LLM 驱动的 UI 生成
- 需要灵活 schema 的场景
- 快速原型开发

### 7. sendDataModel 机制

**借鉴价值**: ⭐⭐⭐⭐

完整上下文传递机制：

- Agent 获得完整的 UI 状态
- 支持状态感知的决策
- 多轮对话的上下文连续性

**应用场景**:
- 需要理解 UI 状态的 Agent
- 复杂的多轮交互
- 状态驱动的 UI 更新

---

## 不适用点

### 1. 单向流式限制

**问题**: A2UI 设计为单向流式（Server → Client）

**不适用场景**:
- 需要客户端主导的 UI 更新
- 实时双向数据同步
- 客户端本地状态管理

**替代方案**:
- 双向 WebSocket 协议
- 状态同步框架（如 Redux, Zustand）
- 客户端驱动的 UI 框架

### 2. 严格的消息顺序要求

**问题**: A2UI 依赖消息顺序（createSurface → updateComponents → updateDataModel）

**不适用场景**:
- 不可靠的传输环境
- 需要乱序处理能力的场景
- 分布式系统中的消息传递

**替代方案**:
- 带版本号的状态同步
- CRDT（Conflict-free Replicated Data Types）
- 事件溯源（Event Sourcing）

### 3. 复杂的后生成验证

**问题**: Prompt-first 方法需要复杂的后生成验证

**不适用场景**:
- 对性能要求极高的场景
- 需要严格 schema 约束的场景
- 无法容忍 LLM 生成错误的场景

**替代方案**:
- Structured Output（如 OpenAI 的 response_format）
- 确定性生成方法
- 编译时 schema 验证

### 4. 缺乏内置的状态管理

**问题**: A2UI 不提供内置的状态管理

**不适用场景**:
- 需要复杂状态逻辑的应用
- 需要状态持久化的场景
- 需要状态回滚/撤销的场景

**替代方案**:
- 状态管理库（Redux, Zustand, Jotai）
- 后端状态管理
- 数据库持久化

### 5. 服务器主导的 UI 生成

**问题**: A2UI 假设服务器（Agent）主导 UI 生成

**不适用场景**:
- 客户端主导的 UI 场景
- 离线优先的应用
- 客户端需要完全控制的场景

**替代方案**:
- 客户端渲染框架（React, Vue）
- 服务端渲染（SSR）
- 混合渲染策略

### 6. 缺乏内置的动画和过渡支持

**问题**: A2UI 不定义动画和过渡机制

**不适用场景**:
- 需要丰富动画效果的应用
- 需要流畅过渡的场景
- 需要复杂动画逻辑的场景

**替代方案**:
- CSS 动画库（Framer Motion, GSAP）
- UI 框架的动画系统
- Web Animations API

### 7. 学习曲线较陡

**问题**: A2UI 协议概念较多，学习曲线较陡

**不适用场景**:
- 快速原型开发
- 小型项目
- 团队技术储备不足的场景

**替代方案**:
- 简化的 UI 生成协议
- 直接使用 LLM 生成前端代码
- 现有的 UI 框架

---

## 技术架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        Agent (LLM)                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Prompt       │  │ Schema       │  │ Generation   │      │
│  │ Engineering  │→ │ Constraint   │→ │ & Validation │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    A2UI Protocol Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ createSurface│  │updateComponents│updateDataModel│      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Transport Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │     A2A      │  │   SSE+JSON   │  │  WebSocket   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Client (Renderer)                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Component    │  │  Data Model  │  │  Data        │      │
│  │   Tree       │← │   Manager    │← │  Binding     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                              │                                 │
│                              ▼                                 │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Component Catalog (Basic/Custom)         │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                          User Interaction                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Click      │  │   Input      │  │   Submit     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

---

## 数据流示例

### 场景：用户查询天气信息

**Round 1 - Agent 初始化 UI**

```json
// createSurface
{
  "surfaceId": "weather-app",
  "catalogId": "basic",
  "theme": { "primaryColor": "#00BFFF" }
}

// updateComponents
{
  "surfaceId": "weather-app",
  "components": [
    {
      "id": "root",
      "type": "Column",
      "properties": {
        "children": ["title", "input", "button", "result"]
      }
    },
    {
      "id": "title",
      "type": "Text",
      "properties": {
        "text": "Weather Query"
      }
    },
    {
      "id": "input",
      "type": "TextField",
      "properties": {
        "placeholder": "Enter city name"
      }
    },
    {
      "id": "button",
      "type": "Button",
      "properties": {
        "text": "Search",
        "onClick": { "action": "searchWeather" }
      }
    },
    {
      "id": "result",
      "type": "Text",
      "properties": {
        "text": "/weather/description"
      }
    }
  ]
}

// updateDataModel
{
  "surfaceId": "weather-app",
  "updates": [
    {
      "path": "/weather/description",
      "value": "Please enter a city name"
    }
  ]
}
```

**Round 2 - 用户输入 "Beijing" 并点击搜索**

```json
// Client sends action (if bidirectional)
{
  "action": "searchWeather",
  "dataModel": {
    "weather": {
      "description": "Please enter a city name"
    },
    "input": {
      "value": "Beijing"
    }
  }
}

// Agent responds with new data
// updateDataModel
{
  "surfaceId": "weather-app",
  "updates": [
    {
      "path": "/weather/description",
      "value": "Beijing: 25°C, Sunny"
    },
    {
      "path": "/weather/city",
      "value": "Beijing"
    },
    {
      "path": "/weather/temperature",
      "value": 25
    }
  ]
}
```

---

## 与其他方案的对比

### vs. Structured Output (OpenAI response_format)

| 维度 | A2UI | Structured Output |
|------|------|-------------------|
| Schema 表达能力 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| LLM 约束强度 | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 灵活性 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| 生成质量 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 适用场景 | 复杂 UI、动态生成 | 简单结构化数据 |

### vs. 直接生成前端代码

| 维度 | A2UI | 直接生成代码 |
|------|------|--------------|
| 安全性 | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| 可控性 | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| 灵活性 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 维护性 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| 学习曲线 | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

### vs. 传统 UI 框架

| 维度 | A2UI | 传统框架 (React/Vue) |
|------|------|----------------------|
| Agent 集成 | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| 动态生成 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| 性能 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 生态系统 | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 开发效率 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

---

## 总结与建议

### A2UI 的核心价值

1. **清晰的协议设计**: 结构与数据分离，组件目录可扩展
2. **Agent 友好**: 专为 LLM 设计的 prompt-first 方法
3. **流式渲染**: 支持 LLM 的流式输出和增量更新
4. **传输解耦**: 不依赖特定传输层，易于集成

### 适用场景推荐

✅ **强烈推荐**:
- Agent 驱动的动态 UI 生成
- 需要流式渲染的 LLM 应用
- 需要组件目录控制的企业应用
- 多轮对话式 UI 交互

✅ **可以考虑**:
- 快速原型开发
- 跨平台 UI 生成
- 需要标准化协议的场景

❌ **不推荐**:
- 需要客户端主导 UI 的场景
- 对性能要求极高的实时应用
- 需要复杂状态管理的应用
- 小型、简单的 UI 场景

### 实施建议

1. **从简单开始**: 先实现基本的 createSurface 和 updateComponents
2. **渐进式增强**: 逐步添加数据绑定、主题、自定义组件
3. **重视验证**: 实现健壮的后生成验证机制
4. **选择合适的传输**: 根据场景选择 A2A、SSE 或 WebSocket
5. **自定义组件**: 根据需求定义自己的组件目录

### 与 Lord 的项目结合点

基于 Lord 的研究方向（LUI → Agent → 动态 UI），A2UI 提供了：

1. **协议基础**: 标准化的 Agent-UI 通信协议
2. **组件系统**: 可扩展的组件目录设计
3. **数据绑定**: 结构与数据分离的设计模式
4. **流式渲染**: 支持 LLM 流式输出的渲染机制

**建议**: 将 A2UI 作为 Agent 输出的中间表示层，结合自定义组件目录实现 Lord 的动态 UI 生成愿景。

---

---

### 补充：A2UI 与 AG-UI 的区分（原报告缺失）

> ⚠️ **[新增]** 社区对 A2UI 和 AG-UI 经常混淆，需要明确区分：

| 协议 | 归属 | 层次 | 职责 |
|------|------|------|------|
| **A2UI** | Google | UI 内容规格层 | 描述 Agent 要渲染**什么** UI（what） |
| **AG-UI** | CopilotKit | 交互传输层 | 定义 Agent 和前端**如何**通信（how） |

两者是**互补关系**，不是竞争：Agent 可用 AG-UI 作为传输协议，同时用 A2UI 格式描述 UI 内容。Google 官方已与 CopilotKit 合作确保 Day-Zero 兼容性。

---

**调研完成时间**: 2026-03-31 17:53
**修订时间**: 2026-04-01
**修订内容**: 版本号（v0.9→v0.8 Stable）、传输层归类更正、生产使用情况补充、A2UI vs AG-UI 区分新增
**调研人员**: Arc (Subagent)
**报告版本**: v2.0（修订版）