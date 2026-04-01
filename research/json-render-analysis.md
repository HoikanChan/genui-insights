# json-render 项目调研报告（修订版）

**项目地址**: https://github.com/vercel-labs/json-render
**官网**: https://json-render.dev
**调研时间**: 2026-03-31（修订：2026-04-01）
**调研者**: Arc (Frontend & AI crossover specialist)
**许可证**: Apache 2.0 | **维护方**: Vercel Labs

> ⚠️ **[修订说明]** 原报告内容准确，补充以下重要背景信息：
> 1. **项目最新动态**：json-render 于 **2026 年 1 月**正式发布，截至 2026-04-01 已积累 **13,800+ Stars**、**200+ 版本发布**，是当前 GenUI 领域增长最快的项目之一。
> 2. **框架支持扩展**：已支持 React、Vue、Svelte、Solid（Web），React Native（移动端），以及 PDF/视频（Remotion）/OG 图片/3D 场景（React Three Fiber）/终端（Ink）等特殊渲染目标。
> 3. **预置组件**：内置 36 个 shadcn/ui 组件（`@json-render/shadcn`）。
> 4. **Token 效率说明**：json-render 使用 JSON Patch（RFC 6902）格式，这是 OpenUI 官方 Benchmark 中的"Vercel JSON-Render"基准方，比 OpenUI Lang 多使用约 67.1% tokens。这不代表 json-render 性能差，只是与专用 DSL 相比的自然差距。

---

## 项目概要

json-render 是 Vercel Labs 推出的一个**声明式 UI 渲染系统**，核心思想是：**通过 JSON Schema 定义 UI 结构，让 AI 生成符合规范的 JSON Spec，然后自动渲染为真实组件**。

### 核心价值主张

- **AI-First**: 专为 AI 生成 UI 设计，提供强类型约束和自动提示生成
- **Framework Agnostic**: 核心逻辑与框架解耦，支持 React、React Native、PDF 等多平台
- **Streaming First**: 原生支持流式渲染，AI 边生成边更新 UI
- **State Management**: 内置状态管理，支持双向绑定和动态表达式
- **Type Safety**: 基于 Zod 的完整类型系统，从 Schema 到 Catalog 到 Spec 全链路类型安全

### 项目结构（已更新）

```
packages/
├── core/          # 核心库（Schema、Catalog、Spec、Stream、Validation）
├── react/         # React 渲染器（Web）
├── react-native/  # React Native 渲染器（移动端）
├── vue/           # Vue 渲染器
├── svelte/        # Svelte 渲染器
├── solid/         # Solid 渲染器
├── react-pdf/     # PDF 渲染器
├── remotion/      # 视频渲染器（Remotion）
├── r3f/           # 3D 场景渲染器（React Three Fiber）
├── og/            # OG 图片渲染器
├── ink/           # 终端渲染器（Ink）
├── shadcn/        # 36 个预置 shadcn/ui 组件
├── cli/           # CLI 工具
├── server/        # 服务端工具
└── adapters/      # 状态管理适配器（Redux、Zustand、Jotai）
```

> ⚠️ **[更正]** 原报告项目结构中未列出 Vue、Svelte、Solid、Remotion、R3F、OG、Ink 等渲染器，这些在 2026 年 1 月正式发布时已全部包含。

---

## 核心技术点

### 1. Schema 定义系统

json-render 使用 `defineSchema` 定义完整的 UI 规范：

```typescript
export const schema = defineSchema((s) => ({
  spec: s.object({
    root: s.object({
      type: s.ref("catalog.components"), 
      props: s.propsOf("catalog.components"),
      children: s.array(s.string()),
    }),
  }),
  catalog: s.object({
    components: s.map({
      props: s.zod(),
      description: s.string(),
    }),
    actions: s.map({
      description: s.string(),
    }),
  }),
}));
```

**关键设计**:
- `s.ref()`: 允许跨引用，实现组件类型约束
- `s.propsOf()`: 自动从组件定义推导 props 类型
- 支持自定义 `promptTemplate` 生成 AI 系统提示

### 2. Catalog 组件目录

Catalog 是组件注册表，定义了所有可用组件：

```typescript
export const catalog = defineCatalog(schema, {
  components: {
    Card: {
      props: z.object({
        title: z.string(),
        subtitle: z.string().nullable(),
      }),
      description: "A card container with title",
    },
    Button: {
      props: z.object({
        label: z.string(),
        variant: z.enum(["primary", "secondary"]).nullable(),
      }),
      description: "A clickable button",
    },
  },
  actions: {
    submit: { description: "Submit the form" },
    cancel: { description: "Cancel and close" },
  },
});
```

**关键特性**:
- **类型安全**: Zod schema 确保组件 props 类型正确
- **AI 提示**: description 字段用于生成 AI 系统提示
- **自动提示生成**: `catalog.prompt()` 自动生成完整的 AI 系统提示词

### 3. SpecStream 流式格式

json-render 定义了 **SpecStream** 格式，使用 JSONL (JSON Lines) + RFC 6902 JSON Patch 实现流式更新：

```
{"op":"add","path":"/root","value":"card-1"}
{"op":"add","path":"/elements/card-1","value":{"type":"Card","props":{"title":"Hello"},"children":["btn-1"]}}
{"op":"add","path":"/elements/btn-1","value":{"type":"Button","props":{"label":"Click"},"children":[]}}
```

**优势**:
- **增量更新**: 每行是一个 patch，可以独立应用
- **RFC 6902 标准**: 支持所有 6 种操作（add、remove、replace、move、copy、test）
- **流式友好**: AI 可以逐行输出，UI 实时更新

**流式编译器**:

```typescript
const compiler = createSpecStreamCompiler<MySpec>();

while (streaming) {
  const chunk = await reader.read();
  const { result, newPatches } = compiler.push(chunk);

  if (newPatches.length > 0) {
    setSpec(result);  // 更新 UI
  }
}
```

### 4. 动态表达式系统

json-render 支持丰富的动态表达式，在渲染时解析：

#### 4.1 状态读取 (`$state`)

```json
{
  "color": { "$state": "/theme/primary" },
  "label": { "$state": "/user/name" }
}
```

#### 4.2 双向绑定 (`$bindState`)

```json
{
  "type": "Input",
  "props": {
    "value": { "$bindState": "/form/email" },
    "placeholder": "Email"
  }
}
```

#### 4.3 条件表达式 (`$cond`)

```json
{
  "color": {
    "$cond": { "$state": "/activeTab", "eq": "home" },
    "$then": "#007AFF",
    "$else": "#8E8E93"
  }
}
```

#### 4.4 数组项访问 (`$item`, `$index`)

```json
{
  "title": { "$item": "title" },
  "index": { "$index": true }
}
```

#### 4.5 字符串模板 (`$template`)

```json
{
  "label": {
    "$template": "Hello, ${/user/name}! You have ${/inbox/count} messages."
  }
}
```

#### 4.6 计算函数 (`$computed`)

```json
{
  "text": {
    "$computed": "fullName",
    "args": {
      "first": { "$state": "/form/firstName" },
      "last": { "$state": "/form/lastName" }
    }
  }
}
```

### 5. 状态管理系统

json-render 内置了框架无关的状态管理：

```typescript
const store = createStateStore({ count: 0 });

store.get("/count");  // 0
store.set("/count", 1);  // 更新并通知订阅者
store.getSnapshot();  // { count: 1 }

// 订阅变化（兼容 React useSyncExternalStore）
const unsubscribe = store.subscribe(() => {
  console.log("state changed:", store.getSnapshot());
});
```

**外部状态管理适配器**:

支持通过 `createStoreAdapter` 接入 Redux、Zustand、Jotai 等外部状态管理：

```typescript
const store = createStoreAdapter({
  getSnapshot: () => myLib.getState(),
  setSnapshot: (next) => myLib.setState(next),
  subscribe: (listener) => myLib.subscribe(listener),
});
```

### 6. 验证系统

内置完整的验证系统：

```typescript
// 内置验证函数
check.required()
check.email()
check.matches("/confirmPassword")
check.equalTo("/min")
check.lessThan("/max")
check.requiredIf("/enableField")

// 运行验证
const issues = runValidationCheck(spec, validationRules);
```

### 7. 可见性控制

```typescript
// 内置可见性条件
visibility.always  // true
visibility.never  // false
visibility.when("/path")  // { $state: "/path" }
visibility.unless("/path")  // { $state: "/path", not: true }
visibility.eq("/path", val)  // { $state: "/path", eq: val }
visibility.neq("/path", val)  // { $state: "/path", neq: val }
```

---

## 设计模式

### 1. **Schema-First 设计**

json-render 采用 Schema-First 架构，所有 UI 结构都通过 Schema 定义：

- **优势**: 类型安全、IDE 支持、自动文档生成
- **适用**: AI 生成场景（AI 可以根据 Schema 生成符合规范的 JSON）

### 2. **声明式渲染**

Spec 是描述性的，不包含实现细节：

```json
{
  "type": "Card",
  "props": { "title": "Hello" },
  "children": ["btn-1"]
}
```

渲染器负责将声明转换为实际组件。

### 3. **组件注册表模式**

Catalog 充当组件注册表，将字符串类型映射到实际组件：

```typescript
{
  "Card": { props: z.object({...}), description: "..." },
  "Button": { props: z.object({...}), description: "..." }
}
```

### 4. **流式处理模式**

SpecStream 使用增量更新模式，适合流式 AI 输出：

- **增量**: 每次只传输变化部分
- **可组合**: 多个 patch 可以组合成最终状态
- **可回滚**: 支持撤销/重做（记录 patch 历史）

### 5. **表达式求值模式**

props 支持动态表达式，在渲染时求值：

- **延迟求值**: 表达式在渲染时解析，而非定义时
- **上下文感知**: 表达式可以访问 state、item、index 等上下文
- **可组合**: 表达式可以嵌套

### 6. **适配器模式**

状态管理使用适配器模式，支持多种状态库：

```
StateStore (interface)
├── InMemoryStore (内置)
├── ReduxAdapter (适配器)
├── ZustandAdapter (适配器)
└── JotaiAdapter (适配器)
```

### 7. **策略模式**

提示词生成使用策略模式：

```typescript
defineSchema(builder, {
  promptTemplate: myCustomPromptTemplate,  // 自定义策略
  defaultRules: [...],  // 默认规则
  builtInActions: [...],  // 内置动作
});
```

---

## 数据组件映射机制

### 1. **扁平化 Spec 格式**

json-render 使用扁平化的 Spec 格式，而非树形结构：

```json
{
  "root": "card-1",
  "elements": {
    "card-1": {
      "type": "Card",
      "props": { "title": "Hello" },
      "children": ["btn-1", "btn-2"]
    },
    "btn-1": {
      "type": "Button",
      "props": { "label": "Click" },
      "children": []
    },
    "btn-2": {
      "type": "Button",
      "props": { "label": "Cancel" },
      "children": []
    }
  }
}
```

**优势**:
- **增量更新友好**: 每个元素有唯一 key，可以独立更新
- **流式友好**: 可以逐个添加元素，不需要等待完整树
- **移动/复制高效**: 通过 key 引用，不需要复制整个子树

### 2. **组件匹配流程**

```
Spec Element
  ↓
{type in catalog?}
  ├─ Yes → Get Component Definition
  │        ↓
  │    Validate Props with Zod
  │        ↓
  │    ├─ Valid → Resolve Expressions
  │    │            ↓
  │    │        Render Component
  │    │            ↓
  │    │        Render Children
  │    │
  │    └─ Invalid → Log Error + Fallback
  │
  └─ No → Fallback to Text
```

**关键步骤**:

1. **类型查找**: 从 `catalog.components` 中查找 `type` 对应的组件定义
2. **Props 验证**: 使用 Zod schema 验证 props 是否符合类型定义
3. **表达式解析**: 解析 `$state`、`$cond`、`$item` 等动态表达式
4. **组件渲染**: 调用实际组件（React 组件等）进行渲染
5. **递归渲染**: 递归渲染 `children` 数组中的每个元素

### 3. **表达式解析流程**

```typescript
function resolvePropValue(value, context) {
  if (isStateExpression(value)) {
    return context.stateModel.get(value.$state);
  }

  if (isCondExpression(value)) {
    const condition = evaluateCondition(value.$cond, context);
    return condition
      ? resolvePropValue(value.$then, context)
      : resolvePropValue(value.$else, context);
  }

  if (isTemplateExpression(value)) {
    return interpolateTemplate(value.$template, context);
  }

  if (isComputedExpression(value)) {
    const fn = context.functions[value.$computed];
    const args = resolveObject(value.args, context);
    return fn(args);
  }

  return value;  // 原始值
}
```

---

## 递归渲染实现

### 1. **递归函数**

```typescript
function renderElement(elementKey, spec, catalog, context) {
  const element = spec.elements[elementKey];
  const componentDef = catalog.components[element.type];

  // 解析 props
  const resolvedProps = resolveElementProps(element.props, context);

  // 递归渲染子元素
  const children = element.children.map(childKey =>
    renderElement(childKey, spec, catalog, context)
  );

  // 渲染组件
  return React.createElement(
    componentDef.component,
    resolvedProps,
    ...children
  );
}
```

### 2. **Repeat 循环渲染**

对于数组数据，使用 `repeat` 指令进行循环渲染：

```json
{
  "type": "List",
  "props": {
    "data": { "$state": "/users" }
  },
  "repeat": {
    "item": "user",
    "as": "user-card"
  },
  "children": ["user-card"]
}
```

**实现**:

```typescript
function renderRepeat(element, spec, catalog, context) {
  const data = resolvePropValue(element.props.data, context);

  return data.map((item, index) => {
    {const childContext = {
      ...context,
      repeatItem: item,
      repeatIndex: index,
    };

    return renderElement(element.children[0], spec, catalog, childContext);
  });
}
```

### 3. **条件渲染**

使用 `if` 指令进行条件渲染：

```json
{
  "type": "Section",
  "if": { "$state": "/user/isAdmin" },
  "children": ["admin-panel"]
}
```

---

## 优势和局限性

### 优势

#### 1. **AI-First 设计**
- Schema 驱动，AI 可以根据 Schema 生成符合规范的 JSON
- 自动生成 AI 系统提示词，减少提示工程工作
- 类型安全，减少 AI 生成的错误

#### 2. **流式渲染**
- 原生支持流式 AI 输出，边生成边更新 UI
- 使用 RFC 6902 JSON Patch，增量更新高效
- 用户体验好，不需要等待完整响应

#### 3. **类型安全**
- 基于 Zod 的完整类型系统
- 从 Schema 到 Catalog 到 Spec 全链路类型检查
- IDE 友好，有完整的类型提示

#### 4. **框架无关**
- 核心逻辑与框架解耦
- 支持 React、React Native、PDF 等多平台
- 可以轻松扩展到其他框架（Vue、Svelte 等）

#### 5. **动态表达式**
- 丰富的表达式系统（`$state`、`$cond`、`$item`、`$template`、`$computed`）
- 支持双向绑定（`$bindState`）
- 支持自定义计算函数

#### 6. **状态管理**
- 内置状态管理，支持订阅/发布
- 支持外部状态管理适配器（Redux、Zustand、Jotai）
- 支持服务端渲染（SSR）

#### 7. **验证系统**
- 内置验证函数（required、email、matches 等）
- 支持跨字段验证
- 支持条件验证

### 局限性

#### 1. **学习曲线**
- 概念较多（Schema、Catalog、Spec、SpecStream、表达式等）
- 需要理解 Zod 和 JSON Schema
- 动态表达式语法需要学习

#### 2. **性能开销**
- 表达式解析有运行时开销
- Zod 验证有性能成本
- 扁平化格式增加了内存占用

#### 3. **调试困难**
- JSON 格式不如 JSX 直观
- 表达式错误难以追踪
- 需要专门的调试工具

#### 4. **组件限制**
- 只能使用 Catalog 中注册的组件
- 组件 props 必须符合 Zod schema
- 不支持动态组件加载（需要预定义）

#### 5. **样式限制**
- 没有内置样式系统
- 需要组件自己处理样式
- 不支持 Tailwind CSS 等原子化 CSS 的自动转换

#### 6. **事件处理**
- 事件处理通过 `actions` 机制，不够灵活
- 不支持原生 DOM 事件（onClick、onChange 等）
- 需要包装所有交互逻辑

#### 7. **生态不成熟**
- 项目较新，社区生态不成熟
- 第三方组件库支持有限
- 文档和示例较少

---

## 可借鉴点

### 1. **Schema-First 架构**

对于 AI 生成 UI 的场景，Schema-First 是最佳实践：

```typescript
// 定义 Schema
const schema = defineSchema((s) => ({
  root: s.object({
    type: s.ref("catalog.components"),
    props: s.propsOf("catalog.components"),
    children: s.array(s.string()),
  }),
}));

// AI 根据 Schema 生成 JSON
const spec = await ai.generate(schema);
```

**借鉴价值**:
- 类型安全
- IDE 支持
- 自动文档生成
- AI 友好

### 2. **流式渲染设计**

使用 JSONL + JSON Patch 实现流式更新：

```typescript
// AI 逐行输出
{"op":"add","path":"/root","value":"card-1"}
{"op":"add","path":"/elements/card-1","value":{...}}

// 渲染器实时应用 patch
compiler.push(chunk);
```

**借鉴价值**:
- 增量更新，减少
---

## 生态位置（2026 年视角）

json-render 在 GenUI 生态中的位置已变得非常清晰：

- **在 Token 效率上**：低于 OpenUI Lang（多约 67.1% tokens），但高于直接生成 HTML/JSX
- **在平台覆盖上**：最广（10+ 渲染目标），是所有 GenUI 框架中最广的
- **在生态规模上**：最大（13,800+ Stars，Vercel 背书）
- **在上手速度上**：最快（36 预置组件，自动 Prompt 生成，Export 功能）

**适合场景**：Vercel/Next.js 生态、多平台渲染需求、对 token 成本不极度敏感的场景。

**与 OpenUI 的关系**：json-render 是 OpenUI 官方 Benchmark 中的比较基准方（"Vercel JSON-Render"），两者在 token 效率上的差距源于格式设计哲学的不同，而非实现质量的高低。

---

**调研修订时间**: 2026-04-01
**主要修订内容**: 项目结构补全（Vue/Svelte/Solid/Remotion/R3F/Ink 渲染器）、市场数据（13,800 Stars）、Token 效率比较基准说明
**报告版本**: v2.0（修订版）
