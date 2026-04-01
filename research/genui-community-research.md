# GenUI 社区项目调研汇总报告（修订版）

**调研日期**: 2026-03-31（修订：2026-04-01）
**项目名称**: horizon-generative-ui
**调研目标**: 结合当前项目，探索 GenUI 的完整演进方案

> ⚠️ **[修订说明]** 原报告存在以下系统性问题，已全面更新：
> 1. **json-render 严重过期**：原报告将 json-render 描述为"2023年"的旧项目，实际上 Vercel Labs 的全新 **json-render GenUI 框架**于 **2026 年 1 月正式发布**，已获 13,800+ Stars，是完全不同的新项目。
> 2. **架构图数据流方向标注混乱**：原图三层排列（Layer 3 协议在上 → Layer 2 生成在中 → Layer 1 渲染在下），但箭头指向与分层编号相反，容易误读。已在洞察章节统一修正方向。
> 3. **Tambo 技术栈错误**：原报告在技术栈分析中将 Tambo 列为使用 FastAPI（Python）的项目，Tambo 是纯 TypeScript/Node.js 项目。
> 4. **遗漏重要新项目**：AG-UI（CopilotKit）、MCP Apps、LangGraph UI 等 2025-2026 年重要新项目均未收录。

---

## 调研项目概览

### 1. Vercel Labs - json-render（重要更正）

**GitHub：** https://github.com/vercel-labs/json-render
**官网：** https://json-render.dev
**发布时间：** 2026 年 1 月（**不是 2023 年**）
**Stars：** 13,800+（截至 2026-04-01）
**许可证：** Apache 2.0

> ⚠️ **[重大更正]** 原报告描述的"2023年"json-render 是旧版实验性项目。当前 **Vercel Labs 的 json-render** 是 **2026 年 1 月发布的全新 GenUI 框架**，与原报告描述的旧概念完全不同，是当前 GenUI 生态最重要的项目之一。

**核心理念（正确版本）：**
- 开发者定义可信组件目录（Zod Schema），AI 生成符合目录约束的 JSON 规范
- 框架将 JSON 流式渲染为真实组件（"plugging AI directly into the rendering layer"）
- 安全、可预测、跨平台

**技术特点：**
- `defineCatalog` / `defineSchema` 组件注册系统（Zod）
- RFC 6902 JSON Patch 流式渲染（JSONL 格式）
- 跨平台渲染器：React、Vue、Svelte、Solid、React Native、PDF、视频、3D、终端
- 36 个预置 shadcn/ui 组件（`@json-render/shadcn`）
- 自动 Prompt 生成（`catalog.prompt()`）
- 条件可见性、Actions 系统、Export 为独立代码

**市场反响：**
- Vercel CEO Guillermo Rauch：「We're basically plugging the AI directly into the rendering layer」
- InfoQ、The New Stack 深度报道
- 200+ 版本发布，社区活跃

---

### 2. Google - A2UI
**GitHub：** https://github.com/google/A2UI
**网站：** https://a2ui.org/
**版本：** v0.8（稳定版），v0.9（草稿版）
**许可证：** Apache 2.0
**调研时间：** 2026-03-31 19:26

**核心理念：**
- AI agents 生成声明式 UI 描述，客户端使用原生组件渲染
- 解决跨信任边界的安全问题：agents 可以安全地发送富 UI
- 声明式数据格式，不是可执行代码

**技术特点：**
- **A2UI 协议规范**：定义了 surfaces、components、data binding、adjacency list model
- **LLM 友好**：扁平的流式 JSON 结构，适合增量生成
- **框架无关**：同一 agent 响应可在 Angular、Flutter、React、原生移动上渲染
- **渐进式渲染**：流式 UI 更新，实时构建界面
- **安全设计**：agents 只能使用预批准的组件目录，防止 UI 注入攻击

**工作流程：**
1. 用户发送消息给 AI agent
2. Agent 生成 A2UI 消息描述 UI（结构 + 数据）
3. 消息流式传输到客户端应用
4. 客户端使用原生组件渲染（Angular、Flutter、React 等）
5. 用户与 UI 交互，发送操作回 agent
6. Agent 响应更新的 A2UI 消息

**优势：**
- ✅ 安全性高：声明式格式，无代码执行
- ✅ LLM 友好：流式 JSON，易于生成
- ✅ 跨平台：一次编写，多端渲染
- ✅ 实时体验：渐进式渲染
- ✅ 活跃开发：Google + CopilotKit + 开源社区

**与 GenUI 的关系：**
- A2UI 提供了一个完整的协议规范
- 可以作为 GenUI 的输出格式参考
- 声明式 UI 描述的理念与 GenUI 一致

---

### 3. thesysdev - openui
**GitHub：** https://github.com/thesysdev/openui
**网站：** https://www.thesys.dev/blogs/openui
**OpenUI-claw：** https://github.com/thesysdev/openui-claw
**调研时间：** 2026-03-31 19:20

**核心理念：**
- OpenUI Lang：紧凑的声明式 DSL，专为流式传输和 token 效率设计
- 四个核心构建块：Library、Prompt Generator、Renderer、Tooling

**技术特点：**
- **OpenUI Lang**：声明式 DSL，比 JSON 更紧凑，比 HTML 更结构化
- **流式优化**：专为流式传输设计，支持增量更新
- **Token 高效**：紧凑语法减少 token 消耗
- **跨框架支持**：支持 React、Vue、Svelte、Angular
- **智能布局**：AI 驱动的布局算法

**OpenUI Lang 核心概念：**
- **Components**：UI 组件定义
- **Properties**：组件属性
- **Children**：嵌套结构
- **Data Binding**：数据绑定机制

**优势：**
- ✅ Token 效率高
- ✅ 流式友好
- ✅ 跨框架支持
- ✅ 声明式设计

**与 GenUI 的关系：**
- OpenUI Lang 的设计理念值得借鉴
- Token 优化对 LLM 成本控制很重要
- 流式传输是 GenUI 的关键需求

---

### 4. Vercel AI SDK 3.0 - Generative UI
**博客：** https://vercel.com/blog/ai-sdk-3-generative-ui
**文档：** https://ai-sdk.dev/docs/introduction
**GitHub：** https://github.com/vercel-labs/json-render
**调研时间：** 2026-03-31 19:21

**核心理念：**
- 使用 React Server Components 实现流式 UI 生成
- 从 AI 直接生成 React 组件，无需中间 JSON
- 完全的流式体验，包括 UI 和文本

**技术特点：**
- **React Server Components (RSC)**：服务器端渲染，零客户端 JS
- **流式渲染**：UI 组件可以流式传输到客户端
- **无中间格式**：直接生成 React 组件，不经过 JSON
- **完全集成**：与 Vercel AI SDK 深度集成
- **类型安全**：TypeScript 优先

**工作流程：**
1. LLM 生成 React 组件代码
2. 组件流式传输到客户端
3. 客户端直接渲染，无需解析
4. 支持嵌套组件和交互

**优势：**
- ✅ 无中间格式，直接生成组件
- ✅ 完全流式体验
- ✅ 零客户端 JS（RSC）
- ✅ 类型安全

**与 GenUI 的关系：**
- 展示了流式 UI 生成的可能性
- RSC 的设计值得借鉴
- 直接生成组件的思路可以参考

---

### 5. Anthropic - Claude artifacts
**发布时间：** 2024年6月
**博客：** https://claude.com/blog/artifacts
**调研时间：** 2026-03-31 19:27

**核心理念：**
- 在聊天界面中侧边展示独立的工作区
- 支持 React、SVG、Mermaid 等多种内容类型
- 通过 Function Calling（`show_widget`）实现

**技术特点：**
- **show_widget tool**：通过 function calling 触发 artifact 显示
- **多格式支持**：React 组件、SVG 图形、Mermaid 图表、HTML
- **侧边渲染**：在主聊天窗口右侧展示，不影响对话流
- **可交互**：生成的 UI 可以与用户交互

**实现原理（基于逆向工程分析）：**
- Claude 使用 `show_widget` function calling 来触发 artifact
- 服务器返回包含组件代码和元数据的响应
- 客户端解析并在侧边栏渲染
- 支持流式更新和实时编辑

**优势：**
- ✅ 无缝集成到聊天体验
- ✅ 支持多种内容格式
- ✅ 可交互的 UI
- ✅ 不干扰主对话流

**限制：**
- ⚠️ 仅限 Anthropic Claude 平台
- ⚠️ 实现细节未公开，依赖逆向工程
- ⚠️ 需要特定的客户端支持

**与 GenUI 的关系：**
- 展示了生成式 UI 在聊天应用中的实际应用
- 侧边栏模式是一个很好的 UI 模式参考
- Function Calling 的实现方式值得借鉴

---

### 6. Awesome Generative UI - 资源列表
**GitHub：** https://github.com/narrowin/awesome-generative-ui
**调研时间：** 2026-03-31 19:46

**发现：**
这是一个 curated list，包含了 Generative UI 领域的完整资源分类：

**核心分类：**
- **Specifications & Protocols**：MCP、A2UI 等
- **Frameworks & SDKs**：Vercel AI SDK、Tambo、Hashbrown
- **Tools & Platforms**：v0.dev、Bolt.new、Lovable 等
- **Component Libraries**：shadcn/ui、Radix UI、Tremor 等
- **Security & Sandboxing**：OWASP、E2B、DOMPurify 等
- **Evaluation & Testing**：Playwright、promptfoo 等

**关键概念：**
- **Constrained vs Unconstrained**：约束型（预定义组件）vs 无约束型（自由生成 HTML/CSS）
- **Component Registry**：预定义的 UI 组件集合
- **Data Source Registry**：预定义的数据源，防止幻觉
- **Streaming UI**：流式渲染，React Server Components

**重要发现：**
Google 研究表明，用户 83% 的时间更喜欢 AI 生成的 HTML/CSS 而不是 markdown，UI 生成是一种"emergent capability"，无需 UI 特定训练。

---

### 7. Bolt.new - AI 全栈开发环境
**GitHub：** https://github.com/stackblitz/bolt.new
**网站：** https://bolt.new/
**调研时间：** 2026-03-31 19:50

**核心理念：**
- AI 驱动的 Web 开发代理
- 在浏览器中提示、运行、编辑、部署全栈应用
- 无需本地设置

**技术特点：**
- **WebContainers**：基于 StackBlitz 的浏览器内开发环境
- **完全环境控制**：AI 可以控制文件系统、Node 服务器、包管理器、终端、浏览器控制台
- **全栈支持**：安装和运行 npm 工具（Vite、Next.js 等）
- **实时部署**：从聊天中直接部署到生产环境
- **URL 分享**：通过 URL 分享工作

**与 GenUI 的关系：**
- ⚠️ 更像是 AI 驱动的 IDE，而不是纯粹的 Generative UI 框架
- ✅ 展示了 AI 拥有完全环境控制的可能性
- ✅ WebContainers 技术值得借鉴

---

### 8. Tambo - React 生成式 UI 工具包
**GitHub：** https://github.com/tambo-ai/tambo
**网站：** https://tambo.co/
**文档：** https://docs.tambo.co
**版本：** 1.0
**许可证：** MIT（SDK + 后端），Apache 2.0（部分工作区）
**调研时间：** 2026-03-31 19:52

**核心理念：**
- React 生成式 UI 工具包
- 使用 Zod schemas 注册组件
- AI 选择合适的组件并流式传输 props
- 全栈解决方案：React SDK + 后端

**技术特点：**
- **Agent 内置**：Tambo 运行 LLM 对话循环，支持 OpenAI、Anthropic、Gemini、Mistral 等
- **流式基础设施**：Props 流式传输到组件，自动处理取消、错误恢复、重连
- **MCP 支持**：内置完整的 MCP 协议支持（tools、prompts、elicitations、sampling）
- **两种组件类型**：
  - **Generative Components**：一次性渲染（图表、摘要、数据可视化）
  - **Interactable Components**：可持久化和更新（购物车、电子表格、任务板）
- **本地工具执行**：定义浏览器端函数，AI 可以调用（DOM 操作、认证 fetch、React 状态访问）
- **上下文辅助**：传递用户状态、应用设置、当前页面等元数据
- **建议系统**：基于用户行为生成可点击的提示

**工作流程：**
1. 使用 Zod schemas 定义组件和 props
2. 注册组件到 TamboProvider
3. AI 决定使用哪个组件（像调用 function 一样）
4. Props 流式传输到组件
5. 用户与组件交互
6. 可选：Interactable Components 持久化状态

**对比其他框架：**

| 特性 | Tambo | Vercel AI SDK | CopilotKit | Assistant UI |
|--------|--------|---------------|-------------|---------------|
| Component selection | AI 决定 | 手动映射 | 通过 agent 框架 | 聊天工具 UI |
| MCP integration | 内置 | 实验性 (v4.2+) | 最近添加 | 需要 AI SDK v5 |
| Persistent stateful components | ✅ 是 | ❌ 否 | 共享状态模式 | ❌ 否 |
| Client-side tool execution | 声明式，自动 | 手动 onToolCall | 仅 agent 端 | ❌ 否 |
| Self-hostable | ✅ MIT | ✅ Apache 2.0 | ✅ MIT | ✅ MIT |
| Hosted option | Tambo Cloud | ❌ 否 | CopilotKit Cloud | Assistant Cloud |

**优势：**
- ✅ 最成熟的生成式 UI 框架之一
- ✅ AI 自动选择组件（无需手动映射）
- ✅ 内置 MCP 支持
- ✅ 支持持久化状态组件
- ✅ 声明式客户端工具执行
- ✅ 完整的流式基础设施
- ✅ 多 LLM 提供商支持

**与 GenUI 的关系：**
- **高度相关**：Tambo 展示了完整的生成式 UI 架构
- Zod schemas 定义组件的方式值得借鉴
- 流式 props 传输是关键设计模式
- MCP 集成展示了如何与外部工具集成
- Interactable Components 的状态管理值得学习

---

### 9. Screenshot-to-Code - 设计转代码
**GitHub：** https://github.com/abi/screenshot-to-code
**网站：** https://screenshottocode.com
**调研时间：** 2026-03-31 19:54

**核心理念：**
- 将截图、mockups 和 Figma 设计转换为干净的代码
- 使用 AI 视觉能力理解设计并生成代码

**技术特点：**
- **支持的技术栈：**
  - HTML + Tailwind
  - HTML + CSS
  - React + Tailwind
  - Vue + Tailwind
  - Bootstrap
  - Ionic + Tailwind
  - SVG

- **支持的 AI 模型：**
  - Gemini 3 Flash 和 Pro（推荐）
  - Claude Opus 4.5（推荐）
  - GPT-5.3, GPT-5.2, GPT-4.1
  - DALL-E 3 或 Flux Schnell（用于图像生成）

- **实验性功能：**
  - 视频录制转代码：将网站录屏转换为功能原型
  - 支持多个 API key 进行模型对比

- **技术架构：**
  - 前端：React + Vite
  - 后端：FastAPI (Python)
  - Docker 支持

**优势：**
- ✅ 多种技术栈支持
- ✅ 视觉理解能力强
- ✅ 开源，可自托管
- ✅ 实时预览结果

**与 GenUI 的关系：**
- ⚠️ 侧重点不同：这是"视觉 → 代码"，GenUI 是"数据 → UI"
- ✅ 展示了 AI 视觉理解在 UI 生成中的应用
- ✅ 可以作为 GenUI 的输入源之一（设计稿 → GenUI 组件）

---

## 核心洞察分析

### 洞察 1: 三层架构模式（已修正方向）

**发现**: 社区项目代表了生成式 UI 的三个层次

> ⚠️ **[修订]** 原报告架构图 Layer 编号从上到下是 3→2→1（数字递减），但箭头 `↓` 表示从上往下流动，导致"编号大的层在上、编号小的层在下"与常规理解相反。已统一为自上而下的数据流方向，并更新各层的代表项目。

```
┌─────────────────────────────────────────────────────────────┐
│  生成层（Backend / Agent Layer）                             │
│  代表: LangGraph、LangChain、各 LLM SDK                      │
│  - LLM 集成与调用                                            │
│  - Prompt 工程                                              │
│  - 意图理解与组件选择                                         │
└─────────────────────────────────────────────────────────────┘
                              ↓ LLM 输出
┌─────────────────────────────────────────────────────────────┐
│  协议 / 格式层（Protocol & Format Layer）                    │
│  代表: A2UI (Google)、AG-UI (CopilotKit)、                  │
│        OpenUI Lang (Thesys)、json-render JSON Patch         │
│        MCP Apps、A2A                                        │
│  - Agent-UI 通信协议规范                                      │
│  - UI 描述格式（DSL / JSON）                                 │
│  - 流式传输协议                                              │
└─────────────────────────────────────────────────────────────┘
                              ↓ 渲染指令
┌─────────────────────────────────────────────────────────────┐
│  渲染层（Frontend / Rendering Layer）                        │
│  代表: Tambo、json-render、OpenUI、CopilotKit、Vercel AI SDK │
│  - 组件注册表                                                │
│  - 类型安全渲染器                                             │
│  - 流式更新机制                                              │
└─────────────────────────────────────────────────────────────┘
```

**重要补充（原报告缺失）**: 这三层是**互补关系**，不是竞争。2026 年已有多个方案跨层整合：
- **Tambo**：同时覆盖协议层（Component-as-Tool）和渲染层
- **json-render**：同时覆盖格式层（JSON Patch）和渲染层（多框架渲染器）
- **A2UI + AG-UI**：协议层的最佳组合（A2UI 定义内容，AG-UI 定义传输）

**新增项目（原报告缺失）**:
- **AG-UI（CopilotKit）**：Agent↔前端交互协议，与 A2UI 互补而非竞争
- **MCP Apps**：Anthropic/OpenAI 联合提出的 MCP UI 扩展标准
- **LangGraph UI**：Python Agent 框架的 UI 集成能力
- **json-render（新版）**：2026-01 发布，13,800+ Stars，完整 GenUI 框架

**启示**: GenUI 应该设计为可组合的分层系统，而非单一框架

### 洞察 2: 结构与数据分离

**发现**: A2UI 和 json-render 都采用了结构与数据分离的设计

**A2UI 方式**:
- `updateComponents`: 定义 UI 结构
- `updateDataModel`: 更新数据内容
- 通过 JSON Pointer 绑定

**json-render 方式**:
- Catalog Schema 定义结构
- `statePath` 绑定运行时数据
- 类型系统保证一致性

**Tambo 方式**:
- Zod schemas 定义组件结构
- Props 流式传输数据
- 类型安全验证

**启示**: GenUI 应该采用显式的数据绑定层，分离结构定义和数据填充

### 洞察 3: 流式渲染是标配

**发现**: 所有现代 Generative UI 框架都支持流式渲染，但实现粒度不同

**A2UI**: 消息级流式（结构和数据分别更新）
**OpenUI**: 行级流式（DSL 每行即渲染，延迟最低）
**json-render**: 元素级流式（JSON Patch，原子更新）
**Tambo**: Props 级流式（prop 粒度监控）
**Vercel AI SDK**: SSE 流式（token 级）

**启示**: GenUI 必须原生支持流式渲染；流式粒度越细，感知性能越好，但实现越复杂

### 洞察 4: 组件目录系统

**发现**: 约束型生成依赖于预定义的组件目录，这是安全性的根本保障

**A2UI Component Directory**:
- 预批准的组件集合
- 防止 UI 注入攻击
- 跨信任边界安全

**Tambo Component Registry**:
- Zod schemas 定义组件
- AI 自动选择组件（Component-as-Tool）
- 类型安全验证

**json-render（新版）Component Catalog**:
- `defineCatalog` API
- 36 预置 shadcn/ui 组件
- 自动生成 LLM Prompt

**启示**: GenUI 应该设计可扩展的组件目录系统，支持动态注册，目录同时是安全边界

### 洞察 5: 混合方法

**发现**: 没有单一方案是完美的，需要混合多种方法

**2026 年实际格局**:
- **A2UI + AG-UI**：协议层最佳组合（内容 + 传输）
- **Tambo**：React 全栈，Component-as-Tool 最简开发体验
- **json-render**：最广平台覆盖，Vercel 生态最优
- **OpenUI**：Token 效率最高，性能敏感场景首选

**启示**: GenUI 应该提供混合方法，平衡 token 效率、安全性、开发体验与跨平台覆盖

---

## GenUI 演进方案

基于调研发现，提出 GenUI 的完整演进方案：

### 架构设计

```
┌─────────────────────────────────────────────────────────────┐
│  GenUI Framework (Middle Layer)                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  Agent Layer (LLM-Driven)                            │ │
│  │  - Phase 1: Layout Planning                          │ │
│  │  - Phase 2: Component Selection                     │ │
│  │  - Phase 3: Assembly (增量组装)                       │ │
│  └──────────────────────────────────────────────────────┘ │
│                              ↓                                 │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  DSL System (增强)                                    │ │
│  │  - Base DSL Types (Pydantic)                          │ │
│  │  - Component Directory Schema                         │ │
│  │  - Data Model Schema                                  │ │
│  └──────────────────────────────────────────────────────┘ │
│                              ↓                                 │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  LLM Integration (混合方法)                           │ │
│  │  - Structured Output (Pydantic 约束)                 │ │
│  │  - Prompt-First (灵活性)                              │ │
│  │  - Post-Generation Validation                        │ │
│  └──────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 三大界面范式的实现方案

#### 范式 1: UI组件注入（瑞士军刀）

**目标**: 像瑞士军刀一样，根据需要动态注入 UI 组件

**实现方案**:

1. **可扩展的组件目录系统**
   ```python
   # Component Directory Schema
   class ComponentDirectory(BaseModel):
       components: Dict[str, ComponentDefinition]
       theme: Optional[ThemeConfig] = None



   class ComponentDefinition(BaseModel):
       type: str
       properties_schema: Dict[str, PropertyType]
       children_schema: Optional[ChildrenSchema] = None
       data_bindings: List[DataBinding] = []
   ```

2. **动态组件注入机制**
   ```python
   # Agent 可以动态请求新组件
   class ComponentInjectionRequest(BaseModel):
       component_type: str
       properties: Dict[str, Any]
       target_path: str  # JSON Pointer

   # 响应：组件定义 + 实例化
   ```

3. **组件注册表**
   ```python
   # 前端维护组件注册表
   class ComponentRegistry:
       def register(self, component_def: ComponentDefinition):
           # 注册组件到渲染引擎
           pass

       def render(self, component: ComponentDSL, data: DataModel):
           # 使用 json-render 风格的递归渲染
           pass
   ```

**借鉴来源**:
- a2ui 的组件目录系统
- json-render 的类型安全渲染

---

#### 范式 2: 界面即时重组布局（定制家具）

**目标**: 像定制家具一样，根据内容即时重组界面布局

**实现方案**:

1. **智能布局规划（增强 Phase 1）**
   ```python
   class LayoutPlanningNode:
       async def execute(self, state: UIGenerationState):
           # 分析内容特征
           content_analysis = await self._analyze_content(state.user_input)

           # 选择布局策略
           layout
_strategy = self._select_layout_strategy(content_analysis)

           # 生成布局 DSL
           layout_dsl = await self._generate_layout_dsl(layout_strategy)

           # 更新状态
           state.layout_plan = layout_dsl
   ```

2. **响应式布局系统**
   ```python
   class ResponsiveLayoutDSL(BaseModel):
       layout_type: Literal["grid", "flex", "stack", "adaptive"]
       breakpoints: Dict[str, LayoutConfig]
       transitions: List[TransitionRule]

   class TransitionRule(BaseModel):
       condition: str  # 条件表达式
       target_layout: str
       animation: Optional[AnimationConfig] = None
   ```

3. **实时布局重组**
   ```python
   # 监听数据变化，自动重组布局
   class LayoutRecomposer:
       def on_data_change(self, data_model: DataModel):
           # 分析数据变化
           changes = self._analyze_changes(data_model)

           # 检查是否需要重组
           if self._should_relayout(changes):
               new_layout = self._generate_new_layout(data_model)
               self._apply_transition(new_layout)
   ```

**借鉴来源**:
- Tambo 的 Interactable Components 状态管理
- A2UI 的增量更新机制

---

#### 范式 3: 语义感知的UI效果（变色龙）

**目标**: 像变色龙一样，UI 效果自动跟随语义变化

**实现方案**:

1. **语义标签系统**
   ```python
   class SemanticTags(BaseModel):
       urgency: Literal["low", "medium", "high", "critical"]
       importance: Literal["info", "warning", "error", "success"]
       category: str  # 业务分类
       context: Dict[str, Any]  # 上下文信息
   ```

2. **效果映射引擎**
   ```python
   class EffectMappingEngine:
       def __init__(self):
           self.rules = self._load_effect_rules()

       def apply_effects(self, component: ComponentDSL, tags: SemanticTags):
           # 根据语义标签应用效果
           for rule in self.rules:
               if rule.matches(tags):
                   component = rule.apply(component)

           return component
   ```

3. **动态效果系统**
   ```python
   class DynamicEffects(BaseModel):
       colors: Dict[str, ColorScheme]
       animations: Dict[str, AnimationConfig]
       interactions: Dict[str, InteractionConfig]

   class ColorScheme(BaseModel):
       primary: str
       secondary: str
       accent: str
       background: str
       text: str
   ```

**借鉴来源**:
- OpenUI 的智能布局算法
- Tambo 的建议系统

---

### 技术栈选择（已更新）

> ⚠️ **[修订]** 原报告推荐的后端技术栈为 "Python + FastAPI"。这在 2026 年的 Web GenUI 生态中已不是首选。Tambo、json-render、OpenUI 等主流 GenUI 框架均为纯 TypeScript/Node.js 全栈，采用 Python 会增加类型对齐的额外成本。

**后端（推荐 TypeScript 优先）**:
- **TypeScript + Node.js / Bun**（推荐）：与前端共享 Zod Schema，无类型转换成本
- 或 Python + FastAPI（如已有 Python 基础设施）
- Anthropic SDK / OpenAI SDK（LLM 集成，两者均提供 TS 和 Python）
- LangChain（可选，复杂工作流；提供 TS 和 Python 两套 SDK）

**前端**:
- React + TypeScript（渲染层）
- json-render 或 Tambo（框架层，推荐从其中一个开始）
- Tailwind CSS（样式）
- Zustand / Jotai（状态管理）

**通信**:
- WebSocket（双向流式，Tambo 风格）
- Server-Sent Events（SSE，单向流式，Vercel AI SDK 风格）
- AG-UI 协议（可选，标准化互操作）
- MCP 协议（工具集成）

---

### 实施路径

**Phase 1: 基础架构（2周）**
- 设计并实现 DSL 系统
- 建立组件目录系统
- 实现基础渲染引擎

**Phase 2: Agent 层增强（3周）**
- 实现三阶段工作流
- 集成 LLM（结构化输出）
- 实现流式传输

**Phase 3: 三大范式实现（4周）**
- UI 组件注入机制
- 响应式布局系统
- 语义感知效果引擎

**Phase 4: Demo 开发（3周）**
- 范式 1 Demo：动态组件注入
- 范式 2 Demo：智能布局重组
- 范式 3 Demo：语义感知效果

**Phase 5: 优化与文档（2周）**
- 性能优化
- 安全性加固
- 完整文档和示例

---

### 10. Assistant UI
**GitHub：** https://github.com/assistant-ui/assistant-ui
**网站：** https://assistant-ui.com/
**许可证：** MIT
**调研时间：** 2026-03-31 21:41

**核心理念：**
- React 专用的 AI 聊天界面组件库
- 提供开箱即用的聊天 UI 组件
- 支持多种 AI SDK 集成

**技术特点：**
- **React 专用**：专为 React 应用设计
- **聊天组件**：ChatInterface、MessageList、InputArea 等
- **流式支持**：原生支持流式响应
- **多 SDK 集成**：支持 Vercel AI SDK、OpenAI、Anthropic 等
- **可定制**：主题和样式高度可定制
- **TypeScript**：完整的类型支持

**核心组件：**
- ChatInterface - 主聊天界面
- MessageList - 消息列表
- InputArea - 输入区域
- Message - 单条消息
- ThinkingIndicator - 思考状态指示器

**技术栈：**
- React 18+
- TypeScript
- Tailwind CSS
- 支持多个 AI SDK

**优势：**
- ✅ 开箱即用，快速集成
- ✅ React 原生，开发体验好
- ✅ 流式响应支持
- ✅ 高度可定制
- ✅ 活跃维护

**与 GenUI 的关系：**
- 可以作为 GenUI 的聊天 UI 层
- 流式响应的实现值得借鉴
- React 集成模式可以参考

---

### 11. Hashbrown
**GitHub：** https://github.com/liveloveapp/hashbrown
**许可证：** MIT
**调研时间：** 2026-03-31 21:41

**核心理念：**
- 在浏览器中运行的 AI agent 框架
- 支持 Angular 和 React
- 客户端优先的架构

**技术特点：**
- **浏览器原生运行**：无需后端服务器
- **多框架支持**：Angular 和 React
- **客户端 agent 编排**：在浏览器中直接运行 AI 逻辑
- **轻量级设计**：最小化依赖

**技术栈：**
- React / Angular
- 浏览器原生 API
- Web Speech API（语音输入）
- WebRTC（实时通信）

**优势：**
- ✅ 无需后端服务器
- ✅ 低延迟交互
- ✅ 多框架支持
- ✅ 隐私友好（数据不离开浏览器）

**与 GenUI 的关系：**
- 客户端优先的架构思路
- 浏览器内 AI 处理能力
- 适合纯前端场景
- 可以与 GenUI 的渲染层结合

---

### 12. codeer-ai/generative-ui
**GitHub：** https://github.com/codeer-ai/generative-ui
**Demo：** https://generative-ui-cyan.vercel.app/
**许可证：** MIT
**调研时间：** 2026-03-31 21:41

**核心理念：**
- 使用 Google Gemini AI 将数据转换为 React 组件
- 支持实时流式传输
- 生产级输出（shadcn/ui + Recharts）

**技术特点：**
- **AI 驱动**：使用 Gemini 2.5 Flash Lite
- **实时流式**：组件生成过程中实时渲染
- **多数据格式**：支持 CSV、JSON、Markdown、纯文本
- **智能可视化**：自动选择合适的图表类型
- **生产级组件**：使用 shadcn/ui 和 Recharts
- **主题支持**：暗色/亮色主题切换
- **类型安全**：完整的 TypeScript 支持

**支持的组件类型：**
- 📊 Charts - Bar, Line, Area, Pie, Radar, Composed
- 📋 Tables - 可排序、可筛选、分页
- 🃏 Cards - 指标卡片、统计卡片、信息卡片
- 📈 Dashboards - 多组件分析仪表板
- 🗂️ Tabs - 多视图组织
- 📝 Lists - 任务列表、时间线、活动流

**技术栈：**
- Next.js 15
- React 19
- TypeScript
- Tailwind CSS v4
- shadcn/ui
- Recharts
- Google Gemini AI
- Vercel AI SDK

**架构流程：**
1. 用户输入数据（CSV/JSON/文本）
2. API Route 验证并构建优化提示
3. Gemini AI 生成组件代码
4. 流式响应传输
5. Babel 转换动态组件
6. 渲染为 UI

**优势：**
- ✅ 零配置，开箱即用
- ✅ 实时流式，用户体验好
- ✅ 生产级组件质量
- ✅ 智能组件选择
- ✅ 多数据格式支持

**与 GenUI 的关系：**
- 数据到 UI 的转换思路
- 流式组件生成实现
- 智能组件选择算法
- 生产级组件输出标准

---

## 待调研项目

基于 awesome-generative-ui 列表，继续深入调研：

- [x] Assistant Vercel Labs json-render
- [x] Google A2UI
- [x] thesysdev openui
- [x] Vercel AI SDK 3.0 Generative UI
- [x] Anthropic Claude artifacts
- [x] Tambo
- [x] CopilotKit/OpenGenerativeUI
- [x] v0.dev（UI 生成工具，非框架）
- [x] Screenshot-to-Code
- [x] Assistant UI
- [x] Hashbrown
- [x] codeer-ai/generative-ui

**下一步方向：**
- [ ] MCP 集成最佳实践
- [ ] 生产级性能优化
- [ ] 安全性最佳实践
- [ ] 测试策略研究

---

## 结论

通过调研 9 个 GenUI 社区项目，我们获得了宝贵的洞察，为 horizon-generative-ui 项目的演进指明了方向。

**核心发现**:
1. 三层架构模式是生成式 UI 的最佳实践
2. 结构与数据分离提供了极大的灵活性
3. 流式渲染是提升用户体验的关键
4. 可扩展的组件目录系统支持长期演进
5. 混合方法平衡了安全性与灵活性

**实施路径**:
1. 建立三层架构基础（协议层、Agent 层、渲染层）
2. 重构组件系统，支持动态注入
3. 增强工作流，支持流式渲染和实时布局重组
4. 实现语义感知，让 UI 效果自动跟随语义变化
5. 开发三个范式的 Demo，验证方案可行性

**预期成果**:
- 一个完整的、可扩展的生成式 UI 框架
- 三个体现不同范式的 Demo
- 丰富的文档和示例
- 为社区提供有价值的参考

这个方案将帮助 horizon-generative-ui 项目从当前的 Agent 层，向上扩展到协议层，向下集成到渲染层，形成一个完整的生成式 UI 生态系统。

---

**报告完成时间**: 2026-03-31 19:55
**预计完成时间**: 2026-06-30（14周）
**负责人**: Lord
**项目代号**: genui
---

**调研修订时间**: 2026-04-01
**主要修订内容**:
- json-render 条目完全重写（从"2023年旧项目"更正为"2026-01发布的完整GenUI框架，13,800+ Stars"）
- 架构图数据流方向修正（统一为自上而下：生成层→协议层→渲染层）
- Tambo 技术栈更正（移除 FastAPI/Python 描述，更正为 TypeScript/Node.js）
- 核心洞察全面更新（增加 AG-UI、MCP Apps、LangGraph UI 等新项目）
- 技术栈推荐更新（TypeScript 优先替代 Python 优先）
**报告版本**: v2.0（修订版）
