# GenUI 待做特性完整方案

> 基于项目洞察材料（A2UI、Tambo、OpenUI、json-render、genui-community-research、genui-complete-solution）整理
> 生成日期：2026-04-01

---

## 目录

- [DSL 特性](#dsl-特性)
  - [1. 支持增量更新](#1-支持增量更新)
  - [2. 流式渲染](#2-流式渲染)
  - [3. 数据与 UI 结构分离](#3-数据与-ui-结构分离)
  - [4. 支持 Actions 派发](#4-支持-actions-派发)
  - [5. 支持局部状态](#5-支持局部状态)
  - [6. 修改语法提效](#6-修改语法提效)
- [CodeGen 特性](#codegen-特性)
  - [7. 数据预处理 — 生成 Adapter 代码](#7-数据预处理--生成-adapter-代码)
  - [8. 组件自由生成（JSX + Tailwind）](#8-组件自由生成jsx--tailwind)
- [页面级布局](#页面级布局)
  - [9. 生成 Row + Col DSL](#9-生成-row--col-dsl)

---

# DSL 特性

---

## 1. 支持增量更新

### 背景与目标

传统的生成式 UI 方案在 AI 每次响应时会重建整个组件树，导致闪烁、用户状态丢失和不必要的渲染开销。增量更新让 DSL 变更能精准、局部地应用到已渲染的 UI，是生成式 UI 流畅体验的基础。

---

### 方案 A：JSON Patch 增量协议（RFC 6902）

**参考来源：** Vercel json-render — SpecStream 格式

**方案描述**

使用 RFC 6902 JSON Patch 标准，以 JSONL（JSON Lines）格式输出，每行是一个独立的原子操作（add / replace / remove / move / copy / test）。前端实现 `SpecStreamCompiler`，推式消费流，每个 patch 到达即局部更新组件树的对应节点。

组件树以扁平化邻接表存储（而非嵌套树），每个节点有全局唯一 ID，patch 操作通过路径精确定位：

```jsonl
{"op":"add","path":"/elements/card-1","value":{"type":"Card","props":{"title":"Q4 Revenue"},"children":["chart-1"]}}
{"op":"add","path":"/elements/chart-1","value":{"type":"BarChart","props":{"data":[...]},"children":[]}}
{"op":"replace","path":"/elements/chart-1/props/data","value":[...newData]}
{"op":"remove","path":"/elements/footer-1"}
```

**落地效果**

- AI 边生成 DSL，前端边渲染，用户不等待完整响应
- 支持完整的 add / replace / remove / move / copy，表达力完整
- 每个 patch 可独立 apply，保证中间状态合法
- 内置 patch 历史可实现撤销/重做

**优点**
- RFC 6902 标准，解析器生态成熟（`fast-json-patch`、`json-patch-plus`）
- 操作语义清晰，调试友好（可直接观察 patch 序列）
- 扁平化存储使增量更新高效，无需遍历树
- 支持 test 操作实现条件更新

**缺点**
- Token 消耗较高：路径 + op + value 字段冗余，比专用 DSL 多消耗约 67% tokens（OpenUI 官方 Benchmark）
- LLM 生成路径字符串容易产生幻觉（路径写错导致 patch 失败）
- 需要前端维护扁平化状态树，有一定复杂度

---

### 方案 B：行级流式解析（前向引用 + Skeleton 占位）

**参考来源：** OpenUI Lang（Thesys）

**方案描述**

DSL 采用行导向设计，每行 `id = Component(arg1, arg2)` 到达即解析渲染。流式解析器维护一张"引用 → 组件"的映射表，遇到未定义引用时渲染 Skeleton 占位，待其定义到达后原地替换（前向引用/Hoisting）。

AI 按"自顶向下"顺序输出，先输出根节点和布局，再输出叶子组件，用户能立即看到页面骨架：

```openui
root = Root([nav, dashboard])          # 第1行到达 → 渲染骨架，nav/dashboard 为 Skeleton
nav = Navbar("Acme Corp", [link1])     # 第2行到达 → nav Skeleton 替换为真实 Navbar
dashboard = Section([kpi_row, chart])  # 第3行 → dashboard 填充
kpi_row = Grid([stat1, stat2])         # 第4行 → kpi_row 填充
stat1 = StatCard("Revenue", "$1.2M")   # 第5行 → stat1 填充
```

**落地效果**

- TTFB（首字节到首屏）极短，用户在 AI 生成第 1 行时就看到页面骨架
- 最快的感知性能，适合对延迟敏感的场景
- 行级解析器实现简单，无需维护 patch 历史

**优点**
- Token 效率最高（比 JSON Patch 节省约 40%，比完整 JSON 节省约 67%）
- 解析器逻辑简单，行到达即处理
- 前向引用天然支持 Skeleton → 实内容过渡
- JSX 风格语法符合 LLM 训练数据分布，生成质量高

**缺点**
- 不支持 replace / remove 操作，只适合"追加"模式
- 流结束后若需修改已渲染组件，需要额外机制
- 自定义解析器需要自行维护，无法复用 RFC 工具链

---

### 方案 C：WebSocket 双向事件协议

**参考来源：** Tambo / A2UI（WebSocket 传输变体）

**方案描述**

维持长连接，服务端向前端推送结构化事件（add / update / remove），前端 Map 存储组件状态，事件到达时精准更新对应 componentId。同时支持前端向服务端反向发送用户操作事件，形成完整双向交互回路：

```typescript
// 服务端推送
ws.send({ type: 'add',    componentId: 'chart-1', component: { ... } })
ws.send({ type: 'update', componentId: 'chart-1', patch: { data: [...] } })
ws.send({ type: 'remove', componentId: 'footer-1' })

// 前端状态管理
const [components, setComponents] = useState(new Map())
ws.onmessage = (event) => {
  const update = JSON.parse(event.data)
  setComponents(prev => {
    const next = new Map(prev)
    if (update.type === 'add')    next.set(update.componentId, update.component)
    if (update.type === 'update') next.set(update.componentId, { ...next.get(update.componentId), ...update.patch })
    if (update.type === 'remove') next.delete(update.componentId)
    return next
  })
}
```

**落地效果**

- 支持完整的 CRUD 操作，任何时刻都可局部更新任意组件
- 配合乐观更新，用户操作立即响应，后台同步
- 天然支持多轮交互（用户操作 → Agent 响应 → UI 更新的完整闭环）

**优点**
- 双向通信，用户操作可即时回传 Agent
- 支持任意时刻的增删改，最灵活
- 乐观更新体验最佳（先更新 UI，失败回滚）
- Tambo 已有生产验证（Zapier、Rocket Money 等使用）

**缺点**
- 基建复杂度最高：需维护连接生命周期、断线重连、消息队列
- 服务端需要维护每个连接的完整状态
- 不适合无状态 Serverless 部署架构

---

### 方案对比

| 维度 | JSON Patch (方案A) | 行级流式 (方案B) | WebSocket (方案C) |
|---|---|---|---|
| Token 效率 | ★★★☆☆ | ★★★★★ | ★★★★☆ |
| 支持 replace/remove | ✅ | ❌ | ✅ |
| 双向交互 | ❌ | ❌ | ✅ |
| 实现复杂度 | ★★★☆☆ | ★★☆☆☆ | ★★★★★ |
| 工具链成熟度 | ★★★★★ | ★★☆☆☆ | ★★★★☆ |
| 生产验证 | json-render 13.8k Stars | OpenUI Thesys 商业产品 | Tambo 11k Stars |

### 推荐路线

**分阶段落地：**
- **Phase 1**：用方案 B（行级流式）快速上线，Token 成本最低，实现最简，满足初期"追加型"UI 生成
- **Phase 2**：当需要支持"修改已渲染组件"或"用户操作触发局部刷新"时，引入方案 C（WebSocket 事件协议）
- **方案 A** 仅在需要与 json-render 生态互操作时引入，不作为默认选择

---

## 2. 流式渲染

### 背景与目标

流式渲染让用户在 AI 生成 DSL 的同时就能看到 UI 逐步呈现，而不是等待完整响应后才渲染。这是生成式 UI 感知性能的核心指标，直接影响用户对系统"响应速度"的感受。

---

### 方案 A：行级流式（Line-by-line Streaming）

**参考来源：** OpenUI Lang

**方案描述**

解析器为行导向，每接收到一行完整 DSL 语句即触发渲染更新。无需等待完整 DSL 文档，流式处理器维护一个增量状态：

```typescript
const parser = createStreamingParser(library)

for await (const chunk of llmStream) {
  const result = parser.push(chunk)  // chunk 中可能含多行
  // result.root 立即可用，包含已解析部分
  // 未定义引用自动渲染为 Skeleton
  setUIState(result)
}
```

**落地效果**

- 用户在收到第 1 行 DSL 时即看到页面骨架
- TTFB 极短，感知速度接近"实时生成"
- 适合复杂页面（多组件、多层级）的渐进式呈现

**优点**
- 感知性能最佳
- 实现简单，行到达即处理
- 自然支持"结构优先、数据填充"的渐进模式

**缺点**
- 对 DSL 语法有约束（必须行导向）
- 中间状态可能出现短暂的 Skeleton 闪烁

---

### 方案 B：元素级 Patch 流式

**参考来源：** json-render SpecStream

```json
{"op":"add","path":"/root","value":"main"}
{"op":"add","path":"/elements/main","value":{"type":"Card","props":{"title":"People Directory","description":"A list of people with their details","maxWidth":"lg"},"children":["people-list"]}}
{"op":"add","path":"/elements/people-list","value":{"type":"Stack","props":{"direction":"vertical","gap":"md"},"repeat":{"statePath":"/people","key":"key"},"children":["person-card"]}}
{"op":"add","path":"/elements/person-card","value":{"type":"Card","props":{"title":{"$item":"name"},"description":{"$item":"address"}},"children":["person-details"]}}
{"op":"add","path":"/elements/person-details","value":{"type":"Stack","props":{"direction":"vertical","gap":"sm"},"children":["age-badge","description-text"]}}
{"op":"add","path":"/elements/age-badge","value":{"type":"Badge","props":{"text":{"$template":"Age: ${/people/${$index}/age}"},"variant":"default"},"children":[]}}
{"op":"add","path":"/elements/description-text","value":{"type":"Text","props":{"text":{"$item":"description"},"variant":"body"},"children":[]}}
{"op":"add","path":"/state/people","value":[]}
{"op":"add","path":"/state/people/0","value":{"key":1,"name":"John Brown","age":32,"address":"New York No. 1 Lake Park","description":"My name is John Brown, I am 32 years old, living in New York No. 1 Lake Park."}}
{"op":"add","path":"/state/people/1","value":{"key":2,"name":"Jim Green","age":42,"address":"London No. 1 Lake Park","description":"My name is Jim Green, I am 42 years old, living in London No. 1 Lake Park."}}
{"op":"add","path":"/state/people/2","value":{"key":3,"name":"Joe Black","age":32,"address":"Sidney No. 1 Lake Park","description":"My name is Joe Black, I am 32 years old, living in Sidney No. 1 Lake Park."}}
```

**方案描述**

使用 RFC 6902 JSON Patch JSONL 格式，每个 patch 操作为一条流式消息，解析器逐行消费，每个 patch 应用后触发对应组件的局部重渲染：

```typescript
const compiler = createSpecStreamCompiler()

while (streaming) {
  const chunk = await reader.read()
  const { result, newPatches } = compiler.push(chunk)
  if (newPatches.length > 0) {
    setSpec(result)  // 仅新增 patch 触发更新
  }
}
```

**落地效果**

- 每个组件独立更新，无整树重渲染
- 支持原子操作（add/replace/remove），中间状态始终合法
- 适合需要精确控制更新顺序的场景

**优点**
- 更新粒度精准，渲染性能好
- 原子操作保证状态一致性

**缺点**
- Token 消耗较高（路径字段冗余）
- LLM 生成路径易出错

---

### 方案 C：Props 级流式（Partial Props Streaming）

**参考来源：** Tambo streaming 模式

**方案描述**

对于数据密集型组件（大表格、实时图表），支持 props 粒度的流式追加。组件注册时声明 `streaming: true`，框架在 props 到达时触发局部更新，而非等待完整 props：

```typescript
tambo.register({
  name: 'dataTable',
  component: DataTable,
  streaming: true,   // 启用 props 级流式
  schema: z.object({
    rows: z.array(z.object({ id: z.string(), name: z.string(), value: z.number() }))
  })
})

// 流式更新过程
// 第1批：渲染表头 + 前10行（loading 状态）
// 第2批：追加10行
// 第3批：追加最后5行 + 完成状态（loading=false）
```

**落地效果**

- 大表格、长列表"边加载边显示"，用户无需等待完整数据
- 图表数据点逐步渲染，适合实时监控场景
- 组件内部控制更新逻辑，与 DSL 层解耦

**优点**
- 适合数据量大的组件
- 组件自主控制追加逻辑，灵活性高

**缺点**
- 需要组件显式支持 streaming 模式
- 增加组件实现复杂度

---

### 方案 D：两阶段消息级流式

**参考来源：** A2UI 协议（updateComponents → updateDataModel）

**方案描述**

将流式响应分为两个阶段：第一阶段发送 `updateComponents`（UI 结构骨架），第二阶段发送 `updateDataModel`（数据填充）。前端在结构到达时立即渲染占位态，数据到达时填充：

```
Phase 1: updateComponents → 渲染 UI 骨架（空数据 / Skeleton）
Phase 2: updateDataModel  → 填充真实数据 → 组件重渲染
```

**落地效果**

- 页面结构立即可见，数据加载中有明确的占位态
- 适合"AI 先规划布局，再填充内容"的场景

**优点**
- 结构与数据解耦，各自独立更新
- 骨架屏体验自然

**缺点**
- 需要两次 LLM 调用或精心设计的 prompt 分阶段输出
- 实现复杂度较高

---

### 方案对比

| 维度 | 行级 (A) | 元素级Patch (B) | Props级 (C) | 两阶段 (D) |
|---|---|---|---|---|
| 首帧延迟 | 最低 | 低 | 中 | 低 |
| 适合大数据组件 | ❌ | ❌ | ✅ | ❌ |
| 实现复杂度 | 低 | 中 | 中 | 高 |
| 骨架屏支持 | ✅(前向引用) | ❌ | ❌ | ✅ |

### 推荐路线

**基础层**：实现方案 A（行级流式）作为默认渲染模式，配合前向引用的 Skeleton 机制。

**补充层**：对 DataTable、Chart 等数据密集组件，额外实现方案 C（Props 级流式追加），允许组件 schema 声明 `streaming: true`。

**不建议**：方案 D 需要两次 LLM 调用，延迟倍增；方案 B 的 Token 成本高于方案 A，仅在需要与 json-render 生态互操作时引入。

---

## 3. 数据与 UI 结构分离

### 背景与目标

"结构"（组件树、布局、组件类型）和"数据"（数值、文本、业务内容）是两类性质完全不同的信息。将它们在协议层显式解耦，可以实现：数据刷新无需重建 UI 骨架；同一个 UI 结构复用于不同数据集；AI 可以只更新数据而不重新生成整个界面。

---

### 方案 A：两阶段协议（updateComponents + updateDataModel）

**参考来源：** Google A2UI v0.8

**方案描述**

A2UI 将消息类型严格区分：
- `updateComponents`：发送 UI 组件树（结构定义，引用数据绑定路径）
- `updateDataModel`：发送数据更新（通过 JSON Pointer RFC 6901 定位路径）

组件属性中使用 JSON Pointer 声明数据绑定，运行时从 DataModel 动态解析：

```json
// updateComponents（结构，只发一次）
{
  "components": [
    { "id": "revenue-text", "type": "Text",
      "properties": { "text": "/kpi/revenue", "style": "/theme/headline" } },
    { "id": "chart-1", "type": "BarChart",
      "properties": { "data": "/sales/monthly", "title": "/chart/title" } }
  ]
}

// updateDataModel（数据，可多次更新）
{
  "updates": [
    { "path": "/kpi/revenue", "value": "$1.2M" },
    { "path": "/sales/monthly", "value": [120, 150, 180] },
    { "path": "/chart/title", "value": "月度销售趋势" }
  ]
}
```

数据刷新时只需再发一次 `updateDataModel`，UI 结构完全复用：

```json
// 第二轮数据刷新，无需重新生成 UI 结构
{ "updates": [{ "path": "/kpi/revenue", "value": "$1.5M" }] }
```

**落地效果**

- 数据刷新与 UI 结构解耦，减少 LLM 调用
- 同一结构可用于不同数据集（模板复用）
- A2UI 已在 Google Opal（数十万用户）、Gemini Enterprise 生产验证

**优点**
- 协议语义清晰，职责边界明确
- 数据刷新 Token 成本极低（无需重新生成 UI）
- JSON Pointer 是 RFC 标准，语义明确

**缺点**
- 消息顺序依赖严格：必须先 createSurface → updateComponents → updateDataModel
- 分布式环境下消息乱序处理困难
- 学习成本：开发者需理解 JSON Pointer 路径语法

---

### 方案 B：动态表达式绑定（$state 表达式系统）

**参考来源：** Vercel json-render

**方案描述**

组件 props 中使用 `$state`、`$bindState`、`$cond`、`$template`、`$computed` 等表达式，在渲染时从 StateStore 动态解析。数据更新只需调用 `store.set(path, value)`，订阅该路径的组件自动重渲染：

```json
{
  "type": "Card",
  "props": {
    "title": { "$state": "/report/title" },
    "color": {
      "$cond": { "$state": "/kpi/trend", "eq": "up" },
      "$then": "#00A36C",
      "$else": "#CC3300"
    },
    "label": {
      "$template": "本月收入：${/kpi/revenue}，环比 ${/kpi/growth}"
    }
  }
}
```

StateStore 提供 React 兼容的订阅接口：

```typescript
const store = createStateStore({ report: { title: "Q4 报告" } })
store.set("/kpi/revenue", "$1.5M")  // 触发所有绑定此路径的组件重渲染
store.set("/kpi/trend", "up")        // 触发条件表达式重新求值
```

支持双向绑定（表单场景）：

```json
{
  "type": "Input",
  "props": {
    "value": { "$bindState": "/form/email" },
    "placeholder": "请输入邮箱"
  }
}
```

**落地效果**

- 表达式系统丰富，支持条件渲染、字符串模板、计算函数
- 双向绑定天然支持表单场景
- StateStore 适配器支持接入 Redux / Zustand / Jotai

**优点**
- 表达力强（$state / $cond / $template / $computed / $bindState）
- 双向绑定无需额外代码
- 状态管理适配器支持多种主流库

**缺点**
- 运行时表达式解析有性能开销（Zod 验证 + 表达式求值）
- 表达式错误难以追踪（运行时才发现）
- 扁平化路径管理复杂，大型应用路径命名规范重要

---

### 方案 C：Hybrid State Management（AI State + User State 分层）

**参考来源：** Tambo

**方案描述**

明确区分两类数据来源并分层管理：
- **AI State**：完全由 LLM 流式生成和更新，前端只读
- **User State**：用户操作产生，前端可读写

组件渲染时 merge 两层状态，支持乐观更新（先更新 UI，失败回滚）：

```typescript
export function useHybridState(aiStream) {
  const [aiState, setAIState] = useState({})    // AI 控制
  const [userState, setUserState] = useState({}) // 用户控制
  const [optimisticState, setOptimisticState] = useState(null)

  // 监听 AI 流
  useEffect(() => {
    for (const update of aiStream) {
      setAIState(prev => ({ ...prev, ...update }))
    }
  }, [aiStream])

  // 乐观更新
  const updateOptimistically = (updates) => {
    setOptimisticState({ ...currentState, ...updates })
    syncToAI(updates).catch(() => setOptimisticState(null)) // 失败回滚
  }

  const currentState = optimisticState ?? { ...aiState, ...userState }
  return { state: currentState, setUserState, updateOptimistically }
}
```

**落地效果**

- 职责边界清晰：AI 负责业务数据，用户负责 UI 交互状态
- 乐观更新让用户操作即时响应
- 适合需要 AI 与用户协同编辑的场景

**优点**
- 状态职责清晰，可预测性强
- 乐观更新体验最佳
- 框架层统一处理，组件无需关注状态来源

**缺点**
- 需要额外 hook 封装，有一定学习成本
- merge 策略需要仔细设计（AI 数据 vs 用户数据的优先级）

---

### 推荐路线

**核心层**：方案 B（$state 表达式绑定）作为运行时数据绑定基础，实现组件 props 与 StateStore 的响应式连接。

**状态管理层**：方案 C（Hybrid State）作为状态分层框架，明确 AI State 与 User State 的边界，框架层统一处理 merge 与乐观更新。

**协议设计参考**：方案 A（A2UI 两阶段）的思路用于指导 Prompt 设计——引导 LLM 先生成 UI 结构再填充数据，即使在单次响应中也保持这个顺序。

---

## 4. 支持 Actions 派发

### 背景与目标

用户与 AI 生成的 UI 交互时（点击按钮、提交表单、选择选项），需要能向 Agent 或本地 Store 派发 Action，驱动业务逻辑或触发 AI 二次生成。Action 系统的设计直接影响安全边界、交互延迟和 AI 感知能力。

---

### 方案 A：Catalog Actions 声明式注册

**参考来源：** Vercel json-render catalog.actions

**方案描述**

在 Catalog 中预先声明所有合法 Actions，组件只能触发已注册的 Action，无法构造任意事件，形成安全边界：

```typescript
export const catalog = defineCatalog(schema, {
  components: { Card: {...}, Button: {...} },
  actions: {
    submit:       { description: "提交表单数据" },
    cancel:       { description: "取消并关闭" },
    exportPDF:    { description: "导出为 PDF" },
    filterByDate: { description: "按日期范围过滤数据", params: { start: "string", end: "string" } },
  }
})

// React 渲染器订阅
<Renderer
  response={dslOutput}
  library={catalog}
  onAction={(event) => {
    // event.name 必定是已注册的 action name
    // event.params 包含 action 携带的参数
    dispatch(event)
  }}
/>
```

AI 在 DSL 中只需引用 action name，无法构造任意代码：

```json
{ "type": "Button", "props": { "label": "导出", "action": "exportPDF" } }
```

**落地效果**

- 天然防止 UI 注入攻击（AI 无法生成任意 action）
- Action 描述自动生成到 LLM Prompt，AI 知道哪些 action 可用
- 适合企业级、跨信任边界的 GenUI 场景

**优点**
- 安全边界清晰，防注入
- AI 感知 action 列表，生成质量高
- 统一的 action 注册管理，便于审计

**缺点**
- 灵活性较低，所有 action 需提前注册
- 动态 action（运行时新增）需要协议扩展

---

### 方案 B：Component-as-Tool 工具调用回传

**参考来源：** Tambo WebSocket 回路

**方案描述**

用户操作通过 WebSocket 回传到 Agent backend，backend 将其作为新 user message 加入对话上下文，LLM 感知用户动作后决策下一步 UI 更新：

```
用户点击"刷新数据" 
  → 前端发 ws.send({ type: 'action', name: 'refresh', context: { chartId: 'chart-1' } })
  → backend 追加到对话: { role: 'user', content: '[用户操作] 刷新了图表 chart-1' }
  → LLM 决策是否更新数据、更新哪些组件
  → 发送新的 DSL 更新流
```

**落地效果**

- AI 可感知全部用户操作，形成真正的多轮对话闭环
- 适合需要 AI 理解用户行为意图的场景（如"用户反复查看某个指标→AI 主动推送相关分析"）

**优点**
- AI 获得完整上下文（UI 状态 + 用户操作历史）
- 天然支持多轮交互
- Tambo 已有大量生产案例

**缺点**
- 每次操作都走网络，延迟较高（50~200ms）
- 简单 UI 操作（展开/收起）不应触发 AI 调用，需人工区分

---

### 方案 C：本地 Reducer + 选择性上报

**参考来源：** Flux/Redux 模式 + Tambo 混合思路

**方案描述**

本地维护 `dispatch(action)` 机制，按 action 类型路由：
- **UI action**：直接本地处理（展开/收起、分页切换、Modal 开关）
- **AI action**：上报 Agent（生成新图表、重新分析、执行业务操作）

```typescript
function dispatch(action: Action) {
  if (isLocalAction(action)) {
    // 纯 UI 状态变更，本地 reducer 处理
    setLocalState(localReducer(localState, action))
  } else {
    // 需要 AI 介入，上报 Agent
    agentChannel.send({ type: 'userAction', action })
  }
}

// action 类型声明
const LOCAL_ACTIONS = ['toggle', 'paginate', 'sort', 'filter_local', 'modal_open']
const AI_ACTIONS    = ['generate_chart', 'analyze', 'export', 'submit_form']

function isLocalAction(action) {
  return LOCAL_ACTIONS.includes(action.type)
}
```

**落地效果**

- 本地 action 响应即时（<1ms），无网络往返
- 减少不必要的 AI 调用，降低成本和延迟
- 网络流量最小化

**优点**
- 本地响应即时，用户体验最佳
- AI 调用次数减少，成本可控
- 职责清晰：UI 逻辑在前端，业务逻辑在 Agent

**缺点**
- 需要维护两套 action 分类，有认知负担
- 分类边界有时模糊（"筛选"是本地 action 还是 AI action？）

---

### 方案对比

| 维度 | Catalog Actions (A) | 工具调用回传 (B) | 本地Reducer (C) |
|---|---|---|---|
| 安全性 | 最高（白名单） | 中 | 中 |
| AI 感知能力 | 强（知道可用actions） | 最强（全部操作） | 弱 |
| 响应延迟 | 中 | 高（网络往返） | 最低（本地） |
| 实现复杂度 | 低 | 中 | 中 |
| 适合场景 | 企业级/安全要求高 | 复杂多轮交互 | 纯UI操作 |

### 推荐路线

**组合方案**：方案 A + 方案 C 分层设计

1. 用方案 A（Catalog Actions）约束 AI 可生成的 action 类型（安全边界）
2. 用方案 C（本地 Reducer）处理纯 UI 交互（即时响应，无网络开销）
3. 需要 AI 感知的 action 走方案 B 回路（仅对真正需要 AI 介入的操作）

---

## 5. 支持局部状态

### 背景与目标

AI 生成的 UI 组件需要维护自己的内部交互状态（表格排序列、折叠面板展开态、分页当前页、表单输入值），而不能要求所有状态都经由全局 AI 管理。局部状态的设计直接影响组件的封装性和复用性。

---

### 方案 A：React useState 原生局部状态

**参考来源：** 任何 React 组件注册表系统

**方案描述**

组件注册表中的每个 React 组件是普通 React 函数组件，自然拥有 `useState`。DSL 只描述组件类型和初始 props，运行时状态完全由 React 管理：

```typescript
// 注册时：组件本身是普通 React 组件
const DataTableComponent = ({ columns, rows, title }) => {
  const [sortCol, setSortCol] = useState(null)    // 局部：排序列
  const [sortDir, setSortDir] = useState('asc')   // 局部：排序方向
  const [page, setPage]       = useState(0)        // 局部：当前页
  const [pageSize]            = useState(10)       // 局部：每页大小

  const sorted = useMemo(() => sortRows(rows, sortCol, sortDir), [rows, sortCol, sortDir])
  const paged  = sorted.slice(page * pageSize, (page + 1) * pageSize)

  return (
    <table>
      <thead>
        {columns.map(col => (
          <th onClick={() => { setSortCol(col); setSortDir(d => d === 'asc' ? 'desc' : 'asc') }}>
            {col} {sortCol === col ? (sortDir === 'asc' ? '↑' : '↓') : ''}
          </th>
        ))}
      </thead>
      <tbody>{paged.map(row => <tr>...</tr>)}</tbody>
      <tfoot><Pagination page={page} onChange={setPage} total={sorted.length} pageSize={pageSize} /></tfoot>
    </table>
  )
}
```

**落地效果**

- 零额外框架设计，开发者直接用熟悉的 React 模式
- 局部状态完全封装在组件内，AI 不可见、不干预
- 组件卸载时状态自动清理

**优点**
- 零学习成本，标准 React 模式
- 与 React 生态完全兼容（useMemo / useCallback / useRef 等）
- 组件复用时互不干扰

**缺点**
- AI 无法感知局部状态（无法根据排序状态调整数据）
- 组件重建（key 变化）时状态丢失
- 跨组件共享局部状态困难

---

### 方案 B：StateStore 路径托管（DSL 声明 initialState）

**参考来源：** Vercel json-render StateStore

**方案描述**

DSL 中可为组件声明 `initialState`，运行时挂载到 StateStore 的 `/components/{id}/state` 路径，组件通过 `$bindState` 读写，AI 也可通过 `updateDataModel` 操作这些状态：

```json
{
  "type": "DataTable",
  "id": "sales-table",
  "props": {
    "columns": ["月份", "销售额", "增长率"],
    "rows": { "$state": "/data/salesRows" }
  },
  "initialState": {
    "sortCol": null,
    "sortDir": "asc",
    "page": 0
  }
}
```

组件通过 `$bindState` 双向读写 StateStore：

```json
{
  "type": "Input",
  "props": {
    "value":       { "$bindState": "/components/filter-input/state/value" },
    "placeholder": "搜索..."
  }
}
```

AI 可通过 `updateDataModel` 重置局部状态：

```json
{ "path": "/components/sales-table/state/page", "value": 0 }
```

**落地效果**

- 局部状态可被 AI 读写（AI 可重置分页、调整排序等）
- 状态持久化可配置（组件卸载后保留或清除）
- 适合需要 AI 与组件状态协同的场景

**优点**
- AI 可感知和控制组件局部状态
- 状态持久化可控
- 与数据绑定系统统一，无额外 API

**缺点**
- StateStore 路径管理复杂，大型应用命名规范重要
- StateStore 成为单点，可能成为性能瓶颈
- 开发者需要理解 StateStore 路径约定

---

### 方案 C：三层状态分类框架

**参考来源：** Tambo 状态类型设计

**方案描述**

明确区分三类状态，组件注册时声明状态级别，框架路由到对应管理机制：

| 状态类型 | 说明 | 持久化 | AI 可读写 | 实现 |
|---|---|---|---|---|
| **Local State** | 组件私有交互状态（排序/展开） | ❌ | ❌ | React useState |
| **Shared State** | 跨组件共享状态（筛选条件） | ✅ | ✅ | StateStore（全局路径） |
| **AI State** | 完全由 AI 控制（业务数据） | ✅ | ✅ | AI 流式更新 |

```typescript
tambo.register({
  name: 'dataTable',
  component: DataTable,
  schema: tableSchema,
  stateConfig: {
    local:  ['sortCol', 'sortDir', 'page'],          // 纯 UI，不上报
    shared: ['filters'],                              // 多组件共享
    ai:     ['data', 'columns', 'title'],             // AI 控制的数据
  }
})
```

**落地效果**

- 状态职责清晰，可预测性强
- 框架层统一处理不同状态的生命周期和同步机制
- 适合复杂的多组件、多轮交互场景

**优点**
- 职责边界最清晰
- 框架统一管理，开发者不需要关注底层机制
- 可扩展性好

**缺点**
- 需要框架级约定，引入额外概念
- 组件注册时需要显式声明状态分类，有一定工作量

---

### 推荐路线

**分层实现**：
- **Local State**：方案 A（React useState），覆盖 90% 的纯 UI 交互状态，零成本
- **Shared/AI State**：方案 B（StateStore 路径），覆盖需要 AI 感知或跨组件共享的状态
- **框架设计**：参考方案 C 的三层分类，在组件注册接口上提供 `stateConfig` 声明，让框架自动路由

---

## 6. 修改语法提效

### 背景与目标

LLM 生成 DSL 的 Token 消耗直接影响 API 成本和流式延迟。以 60 tokens/sec 的流速为例，一个复杂 UI 场景若需要 850 tokens（JSON 格式），需要约 14 秒；若节省 67%，只需约 5 秒。语法设计是影响用户等待时间的关键变量。

---

### 方案 A：专用行语法（位置参数 DSL）

**参考来源：** OpenUI Lang（Thesys），官方 Benchmark：tiktoken GPT-5 编码器，7 个真实 UI 场景

**方案描述**

设计行导向的紧凑 DSL，使用 `id = ComponentType(arg1, arg2, arg3)` 语法，位置参数通过 Zod schema 中的 key 顺序映射到命名 props，彻底消除 `"component"`、`"props"`、`"children"` 等冗余 key：

```openui
root = Root([nav, dashboard])
nav = Navbar("Acme Corp", [link1, link2])
link1 = Link("Home", "/")
link2 = Link("Settings", "/settings")
dashboard = Section([kpi_row, chart])
kpi_row = Grid([stat1, stat2])
stat1 = StatCard("Revenue", "$1.2M", "up")
stat2 = StatCard("Users", "450k", "flat")
chart = BarChart(["Jan","Feb","Mar"], [Series("Sales",[120,150,180])])
```

等价 JSON（冗长）：

```json
{
  "component": "Root",
  "props": {
    "children": [
      { "component": "Navbar", "props": { "brand": "Acme Corp", "links": [...] } },
      { "component": "Section", "props": { "children": [
        { "component": "Grid", "props": { "children": [
          { "component": "StatCard", "props": { "label": "Revenue", "value": "$1.2M", "trend": "up" } }
        ]}}
      ]}}
    ]
  }
}
```

位置参数通过 Zod schema 的 key 顺序映射（这是 API 契约，key 顺序不可随意变更）：

```typescript
const StatCardSchema = z.object({
  label: z.string(),          // Position 0
  value: z.string(),          // Position 1
  trend: z.enum(['up','flat','down']).optional() // Position 2
})
// stat1 = StatCard("Revenue", "$1.2M", "up")
// → { label: "Revenue", value: "$1.2M", trend: "up" }
```

**落地效果**

- **Token 节省约 67%**（vs Vercel json-render JSON Patch，官方 Benchmark）
- 比 YAML 节省 61.4%，比 Thesys C1 JSON 节省 65.4%
- 流速 60 tokens/sec 场景下，复杂 UI 从 ~14s 降到 ~5s
- JSX 风格语法符合 LLM 训练数据分布，生成质量高于 JSON

**优点**
- Token 效率最高，成本和延迟最优
- 行导向，流式友好（每行即可解析渲染）
- LLM 生成质量好（训练数据中大量 JSX 代码）
- 容错解析：无效行被丢弃，有效部分继续渲染

**缺点**
- 需要自建解析器（无法复用 JSON 解析器）
- 位置参数是 API 契约，schema key 顺序变更会破坏所有已有 prompt
- 动态命名参数（如对象 prop）语法设计有一定复杂度

---

### 方案 B：JSON Patch JSONL 格式

**参考来源：** Vercel json-render SpecStream

**方案描述**

使用 RFC 6902 JSON Patch JSONL，每行一个 patch 操作，比完整 JSON 更紧凑（省去重复的树结构冗余），但比专用 DSL 仍多消耗约 67% tokens：

```jsonl
{"op":"add","path":"/root","value":"card-1"}
{"op":"add","path":"/elements/card-1","value":{"type":"Card","props":{"title":"Q4"},"children":["chart-1"]}}
{"op":"add","path":"/elements/chart-1","value":{"type":"BarChart","props":{"data":[...]},"children":[]}}
```

**优点**
- RFC 标准，工具链成熟
- 原子操作语义清晰
- 与增量更新天然结合

**缺点**
- Token 消耗居中（比专用 DSL 多 ~67%）
- 路径字符串 LLM 生成容易出错

---

### 方案 C：Key 别名压缩（渐进改造）

**参考来源：** 自研，最低成本的改造路径

**方案描述**

在现有 JSON 结构基础上，用单字母 key 替换冗余字段名：

```json
// 原始（冗长）
{ "component": "Card", "props": { "title": "Q4" }, "children": [...] }

// 压缩后
{ "c": "Card", "p": { "title": "Q4" }, "ch": [...] }
```

可节省约 20-30% tokens，无需新解析器，改造成本最低。

**优点**
- 改造成本极低
- 无需新解析器
- 可渐进迁移

**缺点**
- 节省幅度有限（20-30%）
- 可读性差，调试困难
- 不是长期方案

---

### 方案 D：YAML 格式

**参考来源：** 社区常见讨论

**方案描述**

使用 YAML 代替 JSON 描述 DSL，利用 YAML 的缩进语法减少括号和引号冗余：

```yaml
type: Card
props:
  title: Q4 Revenue
children:
  - type: BarChart
    props:
      data: [120, 150, 180]
```

**优点**
- 比 JSON 节省约 15-25%
- 可读性好

**缺点**
- 比专用 DSL 仍多消耗 61.4% tokens（OpenUI Benchmark）
- YAML 解析流式不友好（缩进依赖上下文，不能行级解析）
- LLM 生成 YAML 时缩进错误较常见

---

### 方案对比

| 维度 | 专用行语法 (A) | JSON Patch (B) | Key压缩 (C) | YAML (D) |
|---|---|---|---|---|
| Token 节省 vs JSON | ~67% | ~20-30% | ~20-30% | ~15-25% |
| 开发成本 | 高（需建解析器） | 中 | 低 | 低 |
| 流式友好 | ★★★★★ | ★★★★☆ | ★★★☆☆ | ★★☆☆☆ |
| LLM 生成质量 | 高 | 中 | 中 | 中 |
| 长期可维护性 | 高 | 高 | 低 | 中 |

### 推荐路线

- **短期**：方案 C（Key 压缩），最快落地，无需新基建
- **中长期**：方案 A（专用行语法），构建解析器，实现真正的 Token 效率最优
- **不推荐**：YAML（流式不友好）；JSON Patch 作为增量更新协议使用，而非语法优化手段

---

# CodeGen 特性

---

## 7. 数据预处理 — 生成 Adapter 代码

### 背景与目标

真实业务数据（API 响应、数据库查询结果、第三方服务数据）的格式往往与 DSL 组件接口（Zod schema）不匹配。每次在 prompt 中直接传入原始数据再让 LLM 转换，不仅消耗大量 Token，还缺乏可复用性和可测试性。Adapter 代码生成让 LLM 一次性生成转换函数，后续数据刷新直接调用，零 LLM 调用。

---

### 方案 A：Schema-Driven Adapter 代码生成

**参考来源：** Tambo / json-render Schema 设计启发；Zod 类型系统

**方案描述**

LLM 接收两侧 Schema（输入数据类型 + 目标组件 Zod schema），生成纯函数 adapter：

**输入侧 Schema（TypeScript 接口，来自 API 文档或推断）：**

```typescript
interface SalesApiResponse {
  meta: { period: string; currency: string }
  data: Array<{
    month: string
    revenue: number
    cost: number
    growth_rate: number // 小数，如 0.12 表示 12%
  }>
}
```

**目标侧 Schema（组件 Zod schema）：**

```typescript
const BarChartSchema = z.object({
  title:  z.string(),
  labels: z.array(z.string()),
  series: z.array(z.object({
    name: z.string(),
    data: z.array(z.number()),
    color: z.string().optional()
  }))
})
```

**LLM 生成 adapter（一次性）：**

```typescript
// auto-generated adapter: SalesApiResponse → BarChartProps
export function adaptSalesToBarChart(input: SalesApiResponse): BarChartProps {
  return {
    title:  `${input.meta.period} 销售概览（${input.meta.currency}）`,
    labels: input.data.map(d => d.month),
    series: [
      {
        name:  '收入',
        data:  input.data.map(d => d.revenue),
        color: '#1D9E75'
      },
      {
        name:  '成本',
        data:  input.data.map(d => d.cost),
        color: '#E24B4A'
      }
    ]
  }
}
```

后续数据刷新直接调用，无需再走 LLM：

```typescript
const chartProps = adaptSalesToBarChart(await fetchSalesData())
```

Adapter 可独立测试：

```typescript
describe('adaptSalesToBarChart', () => {
  it('should transform correctly', () => {
    const result = adaptSalesToBarChart(mockSalesData)
    expect(BarChartSchema.safeParse(result).success).toBe(true)
    expect(result.labels).toHaveLength(mockSalesData.data.length)
  })
})
```

**落地效果**

- Adapter 生成一次，数据刷新零 LLM 调用（大幅降低成本）
- 类型安全：Zod schema 约束 adapter 输出，运行时验证
- 可测试：纯函数，独立于 LLM
- 可版本化：adapter 代码可提交到 VCS，变更可追踪

**优点**
- LLM 调用次数最小化（仅生成阶段）
- 类型安全，编译时和运行时双重验证
- Adapter 可积累为资产库，复用率越来越高

**缺点**
- 需要 LLM 理解双侧 Schema，要求输入数据有明确的 TypeScript 类型
- 输入数据格式变化时需要重新生成 adapter
- 需要额外的 adapter 管理机制（存储、版本、索引）

---

### 方案 B：运行时 Prompt 内联转换

**参考来源：** 通用 GenAI 应用实践

**方案描述**

每次请求时将原始数据直接放入 prompt，LLM 在生成 DSL 的同时完成数据转换：

```
System: 你是 UI 生成助手，可用组件：[BarChart schema]
User: 展示以下销售数据：[完整的 SalesApiResponse JSON，可能几十KB]
LLM → 生成包含转换后数据的 DSL
```

**落地效果**

- 实现最简单，无需额外抽象
- 适合一次性查询、数据量小的场景

**优点**
- 零额外代码
- 最灵活（LLM 可同时处理意图理解 + 数据转换）

**缺点**
- Token 消耗极大（原始数据每次都进 prompt）
- 无法复用（每次都重新转换）
- 延迟高（大量输入 Token）
- 数据泄露风险（敏感数据进入 LLM）

---

### 方案 C：Schema 注册表 + 自动 Adapter 推断

**参考来源：** 自研（演进方案）

**方案描述**

维护两个注册表：**数据 Schema 注册表**（如 `SalesDataSchema`、`UserDataSchema`）和**组件 Schema 注册表**（BarChart、DataTable）。系统根据用户意图自动推断最优映射，必要时调用 LLM 生成 adapter：

```typescript
// 注册数据 Schema
dataRegistry.register('sales_monthly', SalesApiResponseSchema, {
  description: '月度销售数据，来自 /api/sales/monthly'
})

// 注册组件 Schema（已有）
componentRegistry.register('BarChart', BarChartSchema, { ... })

// 用户请求
user: "用销售数据画一个柱状图"

// 系统自动：
// 1. 推断：sales_monthly → BarChart
// 2. 查找缓存中已有 adapter？有则直接用，无则调用 LLM 生成
// 3. 生成后缓存
const adapter = await adapterCache.getOrGenerate('sales_monthly', 'BarChart')
const chartProps = adapter(salesData)
```

**落地效果**

- 用户体验最佳（完全透明）
- 高度自动化，重复场景零成本

**优点**
- 对用户完全透明，极致体验
- adapter 缓存命中率高，成本递减

**缺点**
- 框架复杂度高（注册表 + 推断 + 缓存）
- 早期过度设计风险
- 推断算法可能不准确

---

### 推荐路线

- **Phase 1**：方案 A，手动触发 adapter 生成。提供 CLI 或开发者工具，输入两侧 Schema，输出 adapter 代码文件
- **Phase 2**：在方案 A 基础上，增加 adapter 缓存和索引，复用已生成的 adapter
- **Phase 3**：演进为方案 C，实现自动推断

---

## 8. 组件自由生成（JSX + Tailwind）

### 背景与目标

DSL 路线适合"快速、原生风格"的常规 UI，但对于复杂数据可视化（自定义 D3 图表）、高度定制化布局、交互式模拟等场景，DSL 的表达力受限于预定义的组件目录。CodeGen 路线让 LLM 直接生成完整 React 组件代码，突破 DSL 边界。

---

### 路线 1：完整组件生成（JSX + Tailwind + 组件资产库）

**参考来源：** Vercel v0、Claude Artifacts、EviewUI 模式

**方案描述**

LLM 生成完整的 `.tsx` 组件文件（React + Tailwind CSS），注入到组件资产库。生成的组件可复用、可版本化、可被 DSL 系统引用：

**LLM 输入 prompt：**

```
用户需要一个交互式甘特图组件，展示项目任务进度。
技术栈：React 18 + TypeScript + Tailwind CSS + recharts
要求：可点击展开查看子任务、颜色编码显示优先级、鼠标悬停显示详情
```

**LLM 生成输出：**

```tsx
// components/GanttChart.tsx
import { useState, useMemo } from 'react'
import { BarChart, Bar, XAxis, YAxis, Tooltip, Cell } from 'recharts'

interface Task {
  id: string
  name: string
  start: number  // day offset
  duration: number
  priority: 'high' | 'medium' | 'low'
  children?: Task[]
}

interface GanttChartProps {
  tasks: Task[]
  startDate: string
  title?: string
}

const PRIORITY_COLORS = {
  high:   '#E24B4A',
  medium: '#EF9F27',
  low:    '#1D9E75'
}

export default function GanttChart({ tasks, startDate, title }: GanttChartProps) {
  const [expanded, setExpanded] = useState<Set<string>>(new Set())

  const flatTasks = useMemo(() => {
    // ... flatten with expand/collapse logic
  }, [tasks, expanded])

  return (
    <div className="w-full bg-white rounded-xl border border-gray-200 p-4">
      {title && <h3 className="text-sm font-medium text-gray-600 mb-4">{title}</h3>}
      <div className="overflow-x-auto">
        {/* gantt grid */}
      </div>
    </div>
  )
}
```

**执行环境（沙箱隔离）：**

生成的组件在沙箱中编译和预览，与主应用隔离：

| 沙箱方案 | 技术 | 适用 |
|---|---|---|
| Sandpack | WebContainers + esbuild | 开发时预览 |
| StackBlitz WebContainers | Node.js in browser | 完整 Node 环境 |
| iframe sandbox | 最简方案 | 只读展示 |
| React Server Components | SSR 编译 | 服务端渲染场景 |

**组件资产库管理：**

```
components/
  generated/
    GanttChart.tsx          # 生成的组件
    GanttChart.meta.json    # 组件元数据（用途、输入 schema、生成 prompt）
    GanttChart.test.tsx     # 自动生成的基础测试
  index.ts                  # 统一导出（可被 DSL 注册表引用）
```

**落地效果**

- 表达力无上限，任何 UI 均可生成
- 组件可积累为资产库，后续场景复用
- 与 React 生态完全兼容（recharts / d3 / three.js 等均可）

**优点**
- 覆盖 DSL 无法表达的场景
- 组件可版本化、测试化
- 生成质量随 LLM 能力提升自动提升

**缺点**
- 需要沙箱安全隔离（防止恶意代码）
- 首次生成延迟高（完整组件代码量大）
- 生成质量不稳定（复杂组件可能需要多次迭代）
- 需要前端构建环境（Vite / Webpack 编译 TSX）

---

### 路线 2：图表库配置对象生成（受限 CodeGen）

**参考来源：** Recharts / Vega-Lite / ECharts 声明式配置

**方案描述**

LLM 生成图表库（Recharts / ECharts / Vega-Lite）的 JSON 配置对象，而非完整组件代码。表达力比 DSL 强（支持任意图表类型），比完整 CodeGen 安全（无任意代码执行）：

**Vega-Lite 配置生成（最声明式，LLM 生成质量最高）：**

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "mark": "bar",
  "encoding": {
    "x": { "field": "month", "type": "ordinal", "axis": { "title": "月份" } },
    "y": { "field": "revenue", "type": "quantitative", "axis": { "title": "收入（万元）" } },
    "color": { "field": "category", "type": "nominal" }
  }
}
```

**ECharts 配置生成（更灵活，LLM 训练数据丰富）：**

```javascript
{
  title: { text: '月度销售趋势' },
  xAxis: { data: ['Jan', 'Feb', 'Mar'] },
  yAxis: {},
  series: [{ type: 'bar', data: [120, 150, 180] }]
}
```

**落地效果**

- 无代码执行风险（只有配置对象，无逻辑代码）
- LLM 生成质量高（Vega-Lite / ECharts 配置有大量训练数据）
- 适合数据可视化场景

**优点**
- 安全（无任意代码执行）
- 配置结构 LLM 生成质量高
- 无需沙箱隔离

**缺点**
- 仍受图表库 API 限制，跨库不统一
- 复杂交互（动态联动、自定义 tooltip）仍需回退到完整 CodeGen
- 非图表类 UI 无法覆盖

---

### 路线 3：iframe Sandbox 快速预览

**参考来源：** Claude Artifacts 机制

**方案描述**

生成 HTML/React 代码在 iframe sandbox 中执行，与主应用完全隔离。类似 Claude Artifacts 机制，无需构建流程，适合一次性展示型 UI：

```typescript
function renderInSandbox(code: string) {
  const blob = new Blob([wrapCode(code)], { type: 'text/html' })
  const url  = URL.createObjectURL(blob)
  return <iframe src={url} sandbox="allow-scripts" style={{ width: '100%', height: 400 }} />
}

function wrapCode(jsxCode: string) {
  return `
    <!DOCTYPE html>
    <html>
    <head>
      <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
      <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
      <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
      <link href="https://cdn.tailwindcss.com" rel="stylesheet">
    </head>
    <body>
      <div id="root"></div>
      <script type="text/babel">${jsxCode}</script>
    </body>
    </html>
  `
}
```

**落地效果**

- 安全隔离（sandbox 属性限制 iframe 权限）
- 无需构建流程，即时预览
- 适合快速验证、一次性展示

**优点**
- 安全隔离
- 零构建依赖
- 快速验证 CodeGen 质量

**缺点**
- 无法与主应用状态共享（隔离是双刃剑）
- 组件不可复用（无法提取到资产库）
- 性能较差（每次重建 iframe）

---

### 架构组合推荐

```
用户请求
  ↓
意图分类
  ├─ 常规 UI → DSL 路线（快速、原生风格）
  └─ 特殊 UI → CodeGen 路线
               ├─ 数据可视化 → 路线2（图表库配置）
               ├─ 快速验证  → 路线3（iframe sandbox）
               └─ 复杂定制  → 路线1（JSX+Tailwind → 资产库）
```

---

# 页面级布局

---

## 9. 生成 Row + Col DSL

### 背景与目标

页面级布局（多列卡片、左右分栏、栅格仪表盘）是企业级 UI 最常见的需求，也是 DSL 表达力的核心考验。Row + Col DSL 需要让 LLM 能准确表达布局意图，渲染层能高保真地映射为 CSS Grid/Flexbox，同时支持响应式断点。

---

### 方案 A：语义化 Row / Col 节点（Ant Design Grid 风格）

**参考来源：** A2UI Layout DSL + Ant Design Grid 设计

**方案描述**

DSL 中直接支持 `Row` / `Col` 组件类型，`Col` 接受 `span`（基于 24 格系统）、`offset`、响应式断点（`xs` / `sm` / `md` / `lg`）等 props：

```json
{
  "type": "Row",
  "props": { "gutter": [16, 16] },
  "children": [
    {
      "type": "Col",
      "props": { "span": 16, "xs": 24, "md": 16 },
      "children": [{ "type": "LineChart", "props": { "title": "月度趋势" } }]
    },
    {
      "type": "Col",
      "props": { "span": 8, "xs": 24, "md": 8 },
      "children": [
        { "type": "StatCard", "props": { "label": "总收入", "value": "$1.2M" } },
        { "type": "StatCard", "props": { "label": "用户数", "value": "450k" } }
      ]
    }
  ]
}
```

OpenUI Lang 语法版（行导向，更紧凑）：

```openui
root = Row(gutter=16, [main_col, side_col])
main_col = Col(span=16, xs=24, [trend_chart])
side_col = Col(span=8, xs=24, [revenue_stat, user_stat])
trend_chart = LineChart("月度趋势", monthly_data)
revenue_stat = StatCard("总收入", "$1.2M")
user_stat = StatCard("用户数", "450k")
```

渲染层映射：

```typescript
// Row → CSS Flexbox
<div style={{ display: 'flex', flexWrap: 'wrap', gap: `${gutter}px` }}>
  {children}
</div>

// Col → CSS Grid span
<div style={{ flex: `0 0 ${(span/24)*100}%`, maxWidth: `${(span/24)*100}%` }}>
  {children}
</div>
```

**落地效果**

- LLM 生成质量高：Ant Design Grid 24格系统在 LLM 训练数据中大量存在
- 响应式完整支持（xs/sm/md/lg 断点）
- 与业界标准对齐，开发者熟悉度高

**优点**
- LLM 训练数据丰富，生成准确率高
- 语义清晰，调试友好（可直接看 span 值理解布局）
- 24格系统精确，支持任意比例分割

**缺点**
- 24格系统对 LLM 有认知负担（需要计算 span 数值）
- 嵌套 Row/Col 结构冗长（JSON 格式下）

---

### 方案 B：约束布局 DSL（语义意图，自动计算）

**参考来源：** genui-complete-solution Layout DSL 设计

**方案描述**

使用语义化约束描述布局意图，渲染层自动映射为 CSS。LLM 只需声明意图（"左宽右窄"），无需计算 span 数值：

```json
{
  "type": "Layout",
  "props": {
    "pattern": "sidebar-main",
    "sidebar": { "width": "30%", "minWidth": 240 },
    "gap": 16,
    "responsive": { "breakpoint": "md", "stack": "vertical" }
  },
  "children": {
    "sidebar": { "type": "FilterPanel", "props": { ... } },
    "main":    { "type": "DataGrid", "props": { ... } }
  }
}
```

预定义布局模式：

```typescript
const LAYOUT_PATTERNS = {
  "sidebar-main":     { sidebar: "25%", main: "75%" },
  "equal-two":        { cols: 2, each: "50%" },
  "equal-three":      { cols: 3, each: "33.33%" },
  "golden-ratio":     { left: "61.8%", right: "38.2%" },
  "dashboard-kpi":    { rows: [{ type: "kpi-row" }, { type: "chart-row" }] },
}
```

**落地效果**

- LLM 认知成本最低（只需选择语义模式）
- 适合常见页面布局模式
- 渲染层封装复杂的 CSS 计算

**优点**
- LLM 生成负担最低
- 封装业界最佳实践布局
- 响应式行为内置

**缺点**
- 精确控制能力弱（无法表达任意比例）
- 复杂布局（多级嵌套、不规则分割）表达困难
- 预定义模式需要持续维护

---

### 方案 C：OpenUI Lang Section / Grid 语法

**参考来源：** OpenUI Lang（Thesys）

**方案描述**

布局节点与组件节点无区别，直接用预定义的 Grid / Section / Row 等布局组件，DSL 语法统一：

```openui
root = Root([nav, main_content])
main_content = Section([kpi_row, charts_row])
kpi_row = Grid(cols=4, gap=16, [stat1, stat2, stat3, stat4])
charts_row = Grid(cols=2, gap=16, [main_chart, side_chart])
stat1 = StatCard("Revenue", "$1.2M", "up")
stat2 = StatCard("Users",   "450k",  "flat")
stat3 = StatCard("Orders",  "2.8k",  "up")
stat4 = StatCard("CAC",     "$42",   "down")
main_chart = LineChart(monthly_labels, [revenue_series])
side_chart = PieChart(category_data)
```

Grid 组件参数：

```typescript
const GridSchema = z.object({
  cols:   z.number().min(1).max(12).describe("列数"),
  gap:    z.number().default(16).describe("间距 px"),
  children: z.array(z.any()).describe("子组件列表")
})
```

**落地效果**

- 语法统一，无额外学习成本
- 流式生成自顶向下（先输出页面骨架 root/sections，后输出内容组件）
- 适合仪表盘、数据报告等对称布局场景

**优点**
- 无额外语法负担
- 与组件 DSL 完全统一
- 流式感知效果好

**缺点**
- 布局能力受预置 Grid/Section 等组件限制
- 复杂非对称布局（左侧侧栏 + 右侧主内容）表达不自然

---

### 方案 D：两阶段生成（布局骨架先行 + 内容填充）

**参考来源：** genui-community-research 三阶段 Agent 设计

**方案描述**

Agent 分两步生成：
- **Phase 1**：只生成 Row/Col 布局骨架（不含具体组件内容），立即渲染 Skeleton 占位
- **Phase 2**：逐个填充各 Col 内的组件内容，Skeleton 替换为真实组件

```
Phase 1 DSL（极快生成，Token 少）：
root = Row([main_col, side_col])
main_col = Col(span=16) → 渲染为 Skeleton 占位
side_col = Col(span=8)  → 渲染为 Skeleton 占位

Phase 2 DSL（逐步填充）：
main_col.children = [LineChart(...)]   → 替换 main_col Skeleton
side_col.children = [StatCard(...), StatCard(...)] → 替换 side_col Skeleton
```

两阶段 Prompt 设计：

```
Phase 1 Prompt:
"根据用户需求，先规划页面布局结构（Row/Col），不需要生成具体内容"

Phase 2 Prompt:
"现在为每个 Col 区域生成合适的组件内容，已有布局：[Phase 1 结果]"
```

**落地效果**

- 用户立即看到页面骨架（低延迟）
- 布局规划准确率更高（专注单一任务）
- 适合复杂多 Col 页面

**优点**
- 布局质量最高（LLM 专注单一任务）
- Skeleton → 内容的过渡体验最流畅
- 布局错误早发现（Phase 1 后可用户确认）

**缺点**
- 需要两次 LLM 调用，延迟约翻倍
- Phase 2 需要将 Phase 1 结果放入 context，Token 消耗增加

---

### 方案对比

| 维度 | Row/Col 节点 (A) | 约束布局 (B) | OpenUI Grid (C) | 两阶段 (D) |
|---|---|---|---|---|
| LLM 生成质量 | 高 | 中 | 高 | 最高 |
| 布局精确度 | 高（24格） | 中 | 中 | 高 |
| 响应式支持 | 完整 | 内置 | 有限 | 完整 |
| LLM 认知负担 | 中 | 低 | 低 | 中 |
| 延迟 | 低 | 低 | 低 | 高（2x） |
| 骨架屏体验 | 需额外设计 | 需额外设计 | 需额外设计 | 天然支持 |

### 推荐路线

**核心方案**：方案 A（语义化 Row/Col 节点，24格系统）+ 方案 D（两阶段生成 Prompt 策略）

1. 实现 `Row` / `Col` 组件，参数与 Ant Design Grid 对齐（`span` / `gutter` / `xs` / `md` / `lg`）
2. Prompt 设计采用方案 D 的两阶段思路：先引导 LLM 输出布局骨架，再填充组件内容
3. 渲染层对未填充的 Col 自动显示 Skeleton，配合流式渲染实现平滑过渡
4. 对常见布局模式（侧栏+主内容、KPI 行+图表行、等分三列）预设 Prompt Few-shot 示例

**补充**：对于简单对称布局（等分 N 列），提供方案 B / C 的简化语法（如 `Grid(cols=3, [...])`）作为快捷方式。

---

*文档结束*