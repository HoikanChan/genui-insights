# RFC 0002: SSE 流式传输协议

- **RFC 编号**: 0002
- **日期**: 2026-04-03
- **作者**: jennifer
- **状态**: Draft
- **关联文档**: `docs/genui-v2-design.md`
- **关联 RFC**: [RFC 0001 — GenUI DSL 语法规范](./0001-genui-dsl-and-streaming-protocol.md)

---

## Summary

本 RFC 定义 GenUI v2 服务端 SDK 向浏览器下发 UI 结构的 **SSE 流式传输协议**：消息帧类型、帧信封格式、并发流控制，以及 DSL `@patch` 模式在传输层的对应消息序列。

DSL 语法（LLM 生成格式、`@patch` 增量语法）见 RFC 0001。

---

## Motivation

服务端 SDK 实时解析 LLM 输出的 DSL 文本，将其转为结构化消息帧，通过 SSE 推送给浏览器。传输协议需要解决：

1. **并发流冲突**：用户快速连续触发两次意图变化时，两条 SSE 流的帧可能交叉，前端需要能丢弃旧流
2. **全量 vs 增量语义区分**：前端收到帧后，需要知道是清空旧树重建，还是在旧树上做局部更新
3. **节点语义区分**：新增节点和更新节点是不同操作，前端渲染器处理方式不同
4. **流生命周期管理**：需要明确的开始和结束信号

---

## Detailed Design

### Part 1：分层职责

```
LLM 输出层             服务端 SDK                   SSE 传输层        客户端
──────────────    ────────────────────────────    ─────────────    ─────────────────
行语法 DSL 文本 → 行级实时解析 → 结构化消息帧 →  JSON 事件流  →  节点树状态
                                                                   ↑
                                                              DataModel（客户端自有）
```

**职责边界**：
- 服务端 SDK：DSL 解析、`@patch` diff 计算、帧封装、requestId 管理
- 传输层：SSE 事件流，每条 `data:` 是一个 JSON 帧
- 前端：维护节点树 Map，响应帧操作，binding resolver 读取 DataModel

### Part 2：帧信封格式

所有 SSE 消息帧共用信封结构：

```typescript
interface Frame {
  requestId: string   // 流标识，前端用于丢弃旧流的帧
  type: FrameType
  payload?: unknown
}
```

SSE 事件格式：

```
data: {"requestId":"req_abc","type":"stream_start","payload":{"mode":"full"}}

data: {"requestId":"req_abc","type":"add_node","payload":{...}}

data: {"requestId":"req_abc","type":"done"}
```

### Part 3：消息帧类型

#### 3.1 stream_start — 流开始

每条 SSE 流的第一帧，前端据此决定是清空旧树还是进入 patch 模式：

```typescript
{
  requestId: string,
  type: "stream_start",
  payload: {
    mode: "full" | "patch"
    // full:  前端清空旧节点树，准备全量接收
    // patch: 前端保留旧节点树，后续帧为局部更新
  }
}
```

#### 3.2 add_node — 新增节点

节点在当前树中**不存在**，首次创建：

```typescript
{
  requestId: string,
  type: "add_node",
  payload: {
    id: string,
    component: string,
    props: Record<string, PropValue>,
    children: string[]
  }
}
```

#### 3.3 replace_node — 更新节点

节点在当前树中**已存在**，用新声明覆盖：

```typescript
{
  requestId: string,
  type: "replace_node",
  payload: {
    id: string,
    component: string,
    props: Record<string, PropValue>,
    children: string[]
  }
}
```

> **为什么拆分 add / replace？**
> 前端渲染器对新增节点和更新节点的处理不同：新增需要挂载（mount），更新只需 reconcile props。拆分后语义清晰，也便于调试和可观测性。

#### 3.4 remove_node — 删除节点

节点不再被任何 children 引用，由 SDK diff 自动生成（LLM 不显式输出删除）：

```typescript
{
  requestId: string,
  type: "remove_node",
  payload: {
    id: string
  }
}
```

#### 3.5 done — 流结束

```typescript
{
  requestId: string,
  type: "done"
}
```

#### 3.6 error — 错误

```typescript
{
  requestId: string,
  type: "error",
  payload: {
    code: string,          // "LLM_TIMEOUT" | "PARSE_ERROR" | "QUOTA_EXCEEDED" | ...
    message: string,
    recoverable: boolean   // true = 可降级，false = 需要用户重试
  }
}
```

### Part 4：PropValue 类型

服务端 SDK 将 DSL 行解析为结构化 PropValue 后放入帧 payload：

```typescript
type PropValue =
  | { $static: string | number | boolean }
  | { $bind: string }                                                   // JSON Pointer
  | { $bind: string; pipe: PipeExpr[] }                                 // 绑定 + 管道
  | { $expr: string }                                                   // 三元表达式
  | { $multi: Array<{ $bind: string; pipe?: PipeExpr[] } | string> }   // 多路径复合
  | string[]                                                            // children ID 列表

type PipeExpr = { name: string; args?: unknown[] }
```

### Part 5：并发流控制（requestId）

**问题场景**：用户快速触发两次意图，Server 启动两条 SSE 流 req_1 和 req_2，req_2 的帧可能比 req_1 的帧先到达（或交叉到达）。

**解决方案**：前端维护 `activeRequestId`，收到 `stream_start` 时更新：

```typescript
// 前端伪代码
let activeRequestId: string | null = null

onFrame(frame) {
  if (frame.type === "stream_start") {
    activeRequestId = frame.requestId  // 切换到新流
    if (frame.payload.mode === "full") clearNodeTree()
    return
  }

  if (frame.requestId !== activeRequestId) return  // 丢弃旧流的帧

  switch (frame.type) {
    case "add_node":     nodeTree.set(frame.payload.id, frame.payload); break
    case "replace_node": nodeTree.set(frame.payload.id, frame.payload); break
    case "remove_node":  nodeTree.delete(frame.payload.id); break
    case "done":         /* 流结束，可触发后处理 */; break
    case "error":        handleError(frame.payload); break
  }
}
```

### Part 6：消息序列

#### 6.1 首次生成（全量模式）

```
→ stream_start({ mode: "full" })          // 前端清空旧树
→ add_node(root)                          // DSL 第一行解析完立即发，前端开始渲染骨架
→ add_node(header)
→ add_node(body)
→ add_node(kpi1)
→ add_node(kpi2)
→ add_node(order_table)
→ add_node(order_row)                     // Loop template 节点
→ ...
→ done
```

#### 6.2 增量更新（@patch 模式）

DSL 中含 `@patch` 声明时，SDK 进入 patch 模式：

```
// DSL: @patch body + @patch header（用户说"换个布局，改标题"）
→ stream_start({ mode: "patch" })         // 前端保留旧树
→ replace_node(header)                    // header 已存在，props 变了
→ replace_node(body)                      // body.children 变了
→ add_node(kpi4)                          // 新节点
→ remove_node(chart)                      // SDK diff 自动生成，body.children 里消失了
→ done
```

**SDK 内部处理（@patch diff）**：

```
收到 DSL "@patch body"：
  1. 快照旧 body 子树的所有节点 ID
  2. 解析后续 DSL 行，直到下一个 @patch 或 EOF
  3. 已存在的节点 → replace_node；新节点 → add_node
  4. 旧子树中不再可达的节点 → remove_node
```

#### 6.3 纯数据刷新（不走 LLM，不走 SSE）

```
// 完全在客户端，不经过服务端，不产生任何 SSE 帧
sdk.patchDataModel([
  { op: "replace", path: "/kpi/revenue", value: "$1.5M" }
])
```

---

## Alternatives Considered

### upsert_node（add + replace 合并，被否决）

用单一 `upsert_node` 取代 `add_node` + `replace_node`，有则覆盖无则新增。

- 被否决原因：前端无法区分"首次挂载"和"props 更新"，渲染器需要自行 diff 节点是否存在；失去语义精确性，增加调试难度；`stream_start.mode` 已经区分了全量/patch 上下文，节点级别也应保持语义清晰

### 无 stream_start 帧（被否决）

前端收到第一帧 `add_node(root)` 时自动触发清空。

- 被否决原因：patch 模式下不应清空旧树，需要一个显式信号区分两种模式；`requestId` 也需要在流最开始就传递，以便前端能丢弃旧流的帧

### WebSocket 替代 SSE（暂不采用）

WebSocket 支持双向通信，可以在同一连接上接收用户交互事件。

- 暂不采用原因：服务端推送是单向的，SSE 足够；WebSocket 需要额外的连接管理和心跳逻辑；用户交互事件（action）通过独立的 HTTP POST 发送，不需要双向复用同一连接

---

## Unresolved Questions

1. **SSE 连接复用**：每次生成是建立新的 SSE 连接，还是在一个长连接上用 `requestId` 区分多条流？长连接可以降低连接建立开销，但需要更复杂的服务端管理。

2. **背压控制**：LLM 生成速度可能超过前端处理速度，是否需要在 SSE 层面加背压？还是依赖浏览器的 SSE 缓冲？

3. **stream_start 时机**：`stream_start` 在 LLM 开始生成前发出（立即响应用户操作），还是第一行 DSL 解析完后一起发出？前者延迟更低但需要提前判断 mode。

4. **error 后的恢复**：`recoverable: true` 的错误如何处理？是自动重试、降级到旧 UI，还是提示用户？

5. **帧大小限制**：节点的 props 可能很大（如 Loop template 带复杂绑定），是否需要对单帧 payload 大小加限制？
