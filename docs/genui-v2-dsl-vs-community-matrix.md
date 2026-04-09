# GenUI v2 DSL 与 JSON DSL / json-render / A2UI / OpenUI 功能特性对比

- 日期: 2026-04-03
- 结论口径: `✅` 原生明确支持 / `❌` 不支持 / `◐` 可通过宿主、renderer 或组件库补足，但不是该方案的一等能力
- 对比对象:
  - `GenUI v2 DSL`: 本仓库 RFC 0001 / 0002 定义中的目标方案
  - `JSON DSL`: GenUI v1 风格的内部基线格式
  - `json-render`: Vercel 的 schema-first Generative UI 框架
  - `A2UI`: Google 的 Agent-to-UI 协议
  - `OpenUI`: Thesys 的 OpenUI Lang + React runtime

## 功能特性矩阵

| 具体特性 | **GenUI v2 DSL** | **JSON DSL** | **json-render** | **A2UI** | **OpenUI** |
|---|---|---|---|---|---|
| 支持节点 ID / 可引用节点 | ✅ | ◐ | ✅ | ✅ | ✅ |
| 支持命名参数 | ✅ | ✅ | ✅ | ✅ | ❌ |
| 支持位置参数 | ❌ | ❌ | ❌ | ❌ | ✅ |
| 支持条件渲染 | ✅ | ◐ | ✅ | ◐ | ◐ |
| 支持循环渲染 | ✅ | ❌ | ✅ | ◐ | ◐ |
| 支持局部子树替换 | ✅ | ❌ | ✅ | ◐ | ❌ |
| 支持结构与数据分离 | ✅ | ❌ | ◐ | ✅ | ❌ |
| 支持运行时数据绑定 | ✅ | ◐ | ✅ | ✅ | ◐ |
| 支持 formatter / pipe | ✅ | ❌ | ✅ | ◐ | ❌ |
| 支持表达式计算 | ✅ | ❌ | ✅ | ◐ | ❌ |
| 支持数据模型独立更新 | ✅ | ❌ | ✅ | ✅ | ❌ |
| 支持渐进渲染 | ✅ | ❌ | ✅ | ✅ | ✅ |
| 支持增量更新 | ✅ | ❌ | ✅ | ✅ | ◐ |
| 支持删除节点 | ✅ | ❌ | ✅ | ✅ | ❌ |
| 支持事件 / action 回传 | ✅ | ◐ | ✅ | ✅ | ✅ |
| 支持自定义组件 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 支持代码组件 | ✅ | ◐ | ❌ | ❌ | ❌ |
| 支持多框架 / 多端 | ◐ | ◐ | ✅ | ✅ | ◐ |
| Token 效率 | ✅ | ❌ | ◐ | ❌ | ✅ |
| 适合模板缓存 / 复用 | ✅ | ◐ | ✅ | ✅ | ◐ |

## 关键判断

- `OpenUI` 是最像 `GenUI v2 DSL` 的外部参考，但它走的是“位置参数优先、极限压 token”的路线。
- `A2UI` 的优势不在 DSL，而在“结构流和数据流分离”以及协议级增量更新。
- `json-render` 的优势在 schema-first、增量 spec patch、多 renderer，而不是文本 DSL 本身。
- `GenUI v2 DSL` 当前最有差异化的点是:
  - 命名参数
  - 结构与数据强分离
  - `@patch` 子树替换
  - 运行时绑定 + pipe + 表达式

## 几个需要注意的 `◐`

- `JSON DSL` 的 `节点 ID / 可引用节点`、`运行时数据绑定`、`事件回传`、`代码组件`、`多框架 / 多端`、`模板缓存 / 复用` 都更偏“宿主补能力”，不是格式本身强约束。
- `json-render` 的 `结构与数据分离` 标成 `◐`，因为它可以做分离，但并不像 `GenUI v2 DSL` / `A2UI` 一样把这件事作为核心边界。
- `A2UI` 的 `条件渲染`、`循环渲染`、`formatter / pipe`、`表达式计算` 标成 `◐`，因为这些更多依赖 catalog 和 renderer 的实现，不是协议文本本身定义的富 DSL 能力。
- `OpenUI` 的 `运行时数据绑定`、`条件渲染`、`循环渲染`、`增量更新`、`多框架 / 多端`、`模板缓存 / 复用` 标成 `◐`，因为它强在 DSL 与 streaming parser，不强在独立数据模型协议和多端协议抽象。

## 参考资料

### 本仓库

- [RFC 0001: GenUI DSL 语法规范](./rfc/0001-genui-dsl-and-streaming-protocol.md)
- [RFC 0002: SSE 流式传输协议](./rfc/0002-sse-streaming-protocol.md)
- [OpenUI 调研](../research/openui-analysis.md)
- [json-render 调研](../research/json-render-analysis.md)
- [A2UI 调研](../research/a2ui-analysis.md)

### 官方资料

- OpenUI:
  - https://www.openui.com/
  - https://www.openui.com/docs/openui-lang/syntax
  - https://www.openui.com/docs/api-reference/react-lang
- json-render:
  - https://json-render.dev/
  - https://json-render.dev/docs
  - https://json-render.dev/docs/streaming
  - https://json-render.dev/docs/data-binding
- A2UI:
  - https://a2ui.org/specification/v0.9-a2ui/
  - https://a2ui.org/concepts/overview/
  - https://a2ui.org/concepts/components/
