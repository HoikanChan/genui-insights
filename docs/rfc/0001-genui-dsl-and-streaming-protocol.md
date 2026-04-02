# RFC 0001: GenUI DSL 语法规范

- **RFC 编号**: 0001
- **日期**: 2026-04-03
- **作者**: jennifer
- **状态**: Draft
- **关联文档**: `docs/genui-v2-design.md`
- **关联 RFC**: [RFC 0002 — SSE 流式传输协议](./0002-sse-streaming-protocol.md)

---

## Summary

本 RFC 定义 GenUI v2 的 **LLM DSL 语法**：LLM 生成 UI 骨架时使用的行导向声明式语言，包含全量生成模式和增量更新模式（`@patch`）。

流式传输协议（消息帧格式、SSE 设计）见 RFC 0002。

---

## Motivation

### 现有问题

GenUI v1 使用 JSON 格式描述 UI 结构，存在以下问题：

- **Token 冗余**：每个组件重复 `"component"`、`"props"`、`"children"` 三个 key，结构性 key 占总 Token 数 40–60%
- **数据混入**：实际业务数据值出现在 LLM 输出中，token 成本随数据量线性增长
- **增量更新困难**：JSON 树结构难以表达局部 patch，每次变更需全量重生成
- **动态列表缺失**：无法表达运行时长度不确定的列表渲染

### 设计目标

1. **Token 最小化**：LLM 只输出 UI 结构骨架，数据值通过绑定引用在运行时注入，不进入 LLM 输出
2. **流式友好**：行级流式生成，第一行解析完即可开始渲染
3. **增量更新**：子树级精确 patch，LLM 只输出变化的子树，不重发全树
4. **表达力完整**：静态值、动态绑定、数据转换、条件渲染、循环渲染、事件处理全覆盖
5. **传输层解耦**：DSL 语法与 SSE 消息帧格式独立演进

---

## Detailed Design

### Part 1：基础语法

#### 1.1 行结构

每行一个节点声明，格式为：

```
identifier = ComponentType(namedArg=value, :dynamicArg="/path", ...)
```

- `identifier`：节点唯一 ID，用于节点树引用和增量更新锚点
- `ComponentType`：组件注册表中的组件名
- 参数规则：**所有参数均使用命名参数**，无位置参数
- 第一行必须赋值给 `root`（渲染入口，全量模式）

#### 1.2 值类型

| 类型 | 语法 | 示例 |
|---|---|---|
| 静态字符串 | `"value"` | `title="总收入"` |
| 静态数字 | `123` | `cols=3` |
| 静态布尔 | `true / false` | `disabled=false` |
| 动态绑定（全局） | `:prop="/json/pointer"` | `:value="/kpi/revenue"` |
| 动态绑定（Loop item） | `:prop="./field"` | `:name="./name"` |
| 绑定 + 管道 | `:prop="/path \| pipe"` | `:value="/kpi/revenue \| currency"` |
| 管道链 | `:prop="/path \| p1 \| p2"` | `:text="/val \| upper \| prefix('名称：')"` |
| 表达式（三元） | `:prop="expr"` | `:color="/trend == 'up' ? 'green' : 'red'"` |
| 多路径复合 | `:prop="[/a \| pipe, /b]"` | `:label="[/revenue \| currency, /unit]"` |
| 子节点列表 | `children=[id1, id2]` | `children=[kpi1, kpi2, chart]` |
| 子节点条件三元 | `children=[..., (/cond ? a : b)]` | `children=[kpi1, (/view/detail ? chart_a : chart_b)]` |

数据绑定路径遵循 **JSON Pointer（RFC 6901）** 规范。`./field` 相对路径仅在 Loop 上下文内有效。

#### 1.3 事件处理

```
@event="handlerName"
@event="emit('eventName')"
@event="emit('eventName', {key: ./id})"
```

- 内置 handler 直接用名字：`@click="exportReport"`
- 自定义事件用 `emit()`，payload 中可引用绑定路径

#### 1.4 控制流组件

**If — 条件渲染**

```
node = If(:when="/path/to/bool", then=node_a, else=node_b)
node = If(:when="expr", then=node_a)   // 无 else = 条件不满足时不渲染
```

- `when` 为 falsy 时，`then` 节点从渲染树中移除（非 CSS hide）

**Loop — 循环渲染**

```
list = Loop(:each="/path/to/array", template=item_node, key="./id")
item_node = CardComponent(:title="./name", :value="./amount | currency")
```

- `each`：绑定到 DataModel 中的数组路径
- `template`：循环体节点 ID
- `key`：循环 item 的唯一 key，用 `./field` 相对路径指定
- 循环体内用 `./field` 引用当前 item 字段

#### 1.5 Code Component

```
viz = Code(name="CustomChart", :data="/viz/raw", :config="/viz/config", width=600)
```

- `name` 为组件名，其余参数支持完整绑定语法
- 实现由业务方注册，SDK 提供沙箱接口（v2 先定接口，实现后置）

#### 1.6 内置管道函数

| 管道名 | 描述 | 示例输入 | 示例输出 |
|---|---|---|---|
| `currency(locale?)` | 货币格式化 | `1200000` | `¥1,200,000` |
| `number(suffix?)` | 数字格式化 | `450000` | `450,000` |
| `percent(digits?)` | 百分比 | `0.123` | `12.3%` |
| `date(format)` | 日期格式化 | `"2026-04-03"` | `"04/03"` |
| `upper` | 转大写 | `"hello"` | `"HELLO"` |
| `lower` | 转小写 | `"HELLO"` | `"hello"` |
| `prefix(str)` | 前缀拼接 | `"1.2M"` | `"收入：1.2M"` |
| `suffix(str)` | 后缀拼接 | `"12.3"` | `"12.3%"` |
| `default(val)` | 空值兜底 | `null` | `"—"` |

业务方可通过 `registerPipe(name, fn)` 注册自定义管道函数。

#### 1.7 完整示例（全量模式）

```
root = Page(children=[header, body])

header = Header(title="销售看板", :sub="/dashboard/period | date('YYYY Q')")

body = Grid(children=[stats_section, order_section, empty_section], cols=1)

stats_section = If(:when="/orders/hasData", then=stats_row)
stats_row = Grid(children=[kpi1, kpi2, kpi3], cols=3)
kpi1 = StatCard(:value="/kpi/revenue | currency('CNY')", title="总收入",
                :trend="/kpi/revenue_trend",
                :color="/kpi/revenue_trend == 'up' ? 'green' : 'red'")
kpi2 = StatCard(:value="/kpi/orders | number",   title="订单数",
                :trend="/kpi/orders_trend")
kpi3 = StatCard(:value="/kpi/rate | percent(1)", title="转化率",
                :trend="/kpi/rate_trend")

order_section = If(:when="/orders/hasData", then=order_table)
order_table = Loop(:each="/orders/list", template=order_row, key="./id")
order_row = OrderRow(:id="./id",
                     :name="./name",
                     :amount="./amount | currency",
                     :status="./status",
                     :statusColor="./status == 'paid' ? 'green' : 'gray'",
                     @click="emit('openOrder', {id: ./id})")

empty_section = If(:when="/orders/isEmpty", then=empty_tip)
empty_tip = Empty(text="暂无订单数据", icon="inbox")

export_btn = Button(label="导出报表", variant="outline",
                    @click="exportReport",
                    :disabled="/export/loading")
```

---

### Part 2：增量更新模式（@patch）

#### 2.1 设计来源

借鉴 React Server Components 的子树更新模型：RSC 重渲时只发变化组件开始的子树 payload，客户端按稳定 ID 找到挂载点，替换该子树，其余部分不动。

我们的 `@patch` 实现相同语义：LLM 声明变化子树的根节点 ID，只输出该子树内有变化的节点，SDK 负责合并与清理。

#### 2.2 @patch 语法规则

```
@patch <nodeId>
<变化的节点声明...>
```

**LLM 输出约束**：

1. `@patch <nodeId>` 声明本次更新的子树根（变化最高层级的节点）
2. 子树根节点**必须重新输出**（其 children 列表是 SDK diff 的依据）
3. 子树内有变化的后代节点重新输出，没有变化的**不输出**
4. **无需显式声明删除**：不再出现在任何 children 中的旧节点由 SDK 自动 remove

**SDK 合并规则**：

```
收到 @patch nodeId：
  for each node declared in this patch:
    if node existed → replace_node
    else           → add_node
  
  for each children reference in patch subtree:
    if declared in this patch → use new version
    if not declared           → inherit from old tree unchanged

  old_reachable = nodes reachable from nodeId in old tree
  new_reachable = nodes reachable from nodeId in new tree (after merge)
  for id in (old_reachable - new_reachable):
    emit remove_node(id)
```

#### 2.3 单子树变化示例

场景：在现有销售看板中，加一个利润 KPI，去掉图表。

```
@patch body
body = Grid(children=[kpi1, kpi2, kpi3, kpi4], cols=4)
kpi4 = StatCard(title="利润", :value="/kpi/profit | currency('CNY')",
                :trend="/kpi/profit_trend")

// kpi1, kpi2, kpi3 仍在 body.children，未重声明 → SDK 继承旧节点，不变
// chart 不再出现在 body.children → SDK 自动 remove_node(chart)
```

#### 2.4 多子树变化示例

场景：header 标题变了，body 整体改成订单列表布局。两棵子树互不相邻，发两次 `@patch`：

```
@patch header
header = Header(title="订单管理", :sub="/orders/period | date('YYYY MM')")

@patch body
body = Grid(children=[kpi_summary, order_table], cols=1)
kpi_summary = StatCard(title="总订单", :value="/orders/total | number")
order_table = Loop(:each="/orders/list", template=order_row, key="./id")
order_row = OrderRow(:name="./name", :amount="./amount | currency",
                     :status="./status",
                     @click="emit('openOrder', {id: ./id})")

// header 的旧子节点若有不再引用的 → remove
// body 原来的 kpi1~kpi3, chart → 不再被 body.children 引用 → SDK remove
// root 不需要重输，header 和 body 的 ID 没变
```

#### 2.5 LLM Context 组成（增量模式）

```
[系统 prompt（含 @patch 规则说明）]
[组件注册表 schema]
[当前完整 DSL 全文]      ← 让 LLM 知道现在渲染了什么
[新意图]
```

LLM 看到完整旧 DSL 后，自行判断哪些节点需要变化，选择最高层级的变化节点作为 `@patch` 的锚点。

#### 2.6 Token 效率对比

| 场景 | LLM 输出行数 | 说明 |
|---|---|---|
| 全量生成（首次，N 个节点） | N 行 | 每个节点一行 |
| 加一个组件 | 2 行 | `@patch parent` + 新节点 |
| 改一个节点的 props | 2 行 | `@patch nodeId`（子树根）+ 该节点 |
| 去掉一个组件 | 1 行 | `@patch parent`（children 变了）|
| 完全重排布局 | 1~3 行 | `@patch` 最近公共祖先 + 变化节点 |
| 两棵不相邻子树变化 | 两次 `@patch` | 各自独立处理 |

---

## DataModel 归属

DataModel 由**客户端自有管理**，服务端 SSE 流只下发 UI 结构（节点树）。业务方通过客户端 SDK API 注入和更新数据：

```typescript
sdk.setDataModel({ "/kpi/revenue": "$1.2M", "/orders/list": [...] })
sdk.patchDataModel([{ op: "replace", path: "/kpi/revenue", value: "$1.5M" }])
```

参考 A2UI 和 json-render 的社区实践：数据生命周期由应用层管理，不绑定到 UI 生成流程。

---

## Alternatives Considered

### 全 JSON DSL（被否决）

LLM 直接生成 JSON 格式 UI 描述。

- 被否决原因：JSON 结构性 key 冗余（40–60% token 浪费）；LLM 生成 JSON 时括号匹配错误率高；数据值容易混入 LLM 输出；同等内容比行语法多 ~50% token

### 纯行语法透传至前端（被否决）

服务端不解析 DSL，原始 DSL 文本直接透传到前端，前端解析。

- 被否决原因：前端需要内置 DSL 解析器，与框架耦合；多端支持需各自实现解析；DSL 格式升级需同步更新所有端

### 位置参数（被否决）

必填参数使用位置参数，可选参数使用命名参数。

- 被否决原因：LLM 需要记住每个组件的参数顺序，增加幻觉风险；命名参数语义自描述，与 Vue 风格绑定语法一致，生成更稳定

### `?if` 特殊 prop（被否决）

条件渲染用 `?if="/path"` 特殊 prop，而非 If 组件。

- 被否决原因：破坏"一切皆组件"的统一模型；与 Loop 对称性差；特殊语法增加解析器复杂度

### root 强制重输增量模式（被否决）

增量更新时始终重新输出 `root` 行，SDK 从 root 开始做全树 diff。

- 被否决原因：root → 变化节点之间的所有中间节点都需重输，LLM 容易漏中间层；当变化节点在树的深层时 token 浪费严重；不如 `@patch` 直接声明变化子树根精确

### 显式 `- nodeId` 删除语法（被否决）

增量模式用 `- id` 显式声明删除节点，而非从 children 隐式推断。

- 被否决原因：LLM 容易遗漏显式删除（幻觉）；`@patch` 的子树 diff 已经能隐式处理删除，不需要额外语法

---

## Unresolved Questions

1. **Loop 嵌套**：Loop 内部是否允许再嵌套 Loop？嵌套时 `./` 路径如何区分层级？（暂定 v2.1 处理）

2. **表达式安全边界**：三元表达式的求值在客户端如何沙箱化？支持哪些运算符？（需在 Renderer 设计中明确）

3. **管道函数的 i18n**：`currency` 和 `date` 管道的 locale 如何与业务方的 i18n 配置对接？

4. **Code Component 沙箱协议**：`Code()` 节点的组件实现如何注册、版本管理、安全隔离？（v2 先定接口，详见 SandboxAdapter 设计）

5. **DataModel 初始化时序**：`sdk.setDataModel()` 和 SSE 节点流之间无强制顺序，前端需处理"节点已渲染但 DataModel 尚未注入"的中间态（skeleton 状态）。最佳实践待定。

6. **双向绑定**：表单场景需要用户输入直接写回 DataModel。当前版本不包含，暂由业务方通过 `@change` + `sdk.patchDataModel()` 实现。是否在 v2.1 引入 `:bindState` 语法？

7. **@patch 与 Loop 的交互**：当 Loop 的 template 节点需要变化时，`@patch` 的锚点应该是 Loop 本身还是 template 节点？

---

## Implementation Notes

- DSL 解析器运行在服务端 SDK 内，行级流式处理，每解析完一行立即向传输层 emit
- 增量模式下，LLM context 中注入现有完整 DSL 全文；`@patch` 行标记子树边界
- SDK 维护当前节点树快照，用于 `@patch` 时的 diff 计算
- DataModel 在前端以 JSON Pointer 为 key 的扁平 Map 存储，binding resolver 按路径取值并执行管道
