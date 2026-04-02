# Phase A：现状审计（第一版）

## 1. 目录与模块扫描结果

### v1 代码路径
`/Users/chenxie/workspace/horizon-generative-ui/packages/generative-ui-agent`

### 当前模块结构
- API 层：`api.py`, `config.py`
- Workflow / Agent 层：`agent/workflow.py`, `agent/state.py`, `agent/prompts.py`, `agent/llm_service.py`, `agent/generators.py`
- Node 执行层：`agent/nodes/layout_node.py`, `agent/nodes/expansion_node.py`, `agent/nodes/assembly_node.py`
- 模型 / 协议层：`model/data_models.py`, `model/dsl_types.py`, `model/block_types.py`, `model/with_expression.py`, `model/llm_config.py`
- 工具层：`utils/data_utils.py`, `utils/message_utils.py`, `utils/tool_dsl.py`
- 测试：`tests/test_workflow_core.py`, `tests/nodes/test_layout_node.py`, `tests/nodes/test_expansion_node.py`, `tests/nodes/test_assembly_node.py`, 以及并发/数据/表格相关测试

### research 目录
- `a2ui-analysis.md`
- `genui-community-research.md`
- `genui-complete-solution.md`
- `genui-insights.md`
- `json-render-analysis.md`
- `openui-analysis.md`
- `tambo-deep-research.md`

---

## 2. v1 实现能力表

| 能力项 | 当前状态 | 说明 |
|---|---|---|
| 三阶段生成工作流 | 已实现 | layout -> parallel block generation -> assembly |
| 树形 block 拆解 | 已实现 | 支持 children / parent_block / tree_path |
| 并发 worker 执行 | 已实现 | 递归创建 block worker task，异步并发执行 |
| 结构化 LLM 输出 | 已实现 | Pydantic schema + structured output |
| 按块类型生成 DSL | 已实现 | `block.type -> generator` |
| 基于数据路径解析 block data | 已实现 | layout 阶段预解析 block_data |
| 最终 DSL 组装 | 已实现 | 支持 flat / nested 两种组装模式 |
| 基础测试覆盖 | 已实现 | workflow/layout/expansion/assembly 均有测试 |
| 流式渲染协议 | 未实现 | 当前仍为一次性完整 DSL 产出 |
| Patch / diff / incremental update | 未实现 | 无 patch planner / diff protocol |
| 运行时 state / binding | 未实现（待补充确认） | 当前主状态为 workflow state，不是 runtime state |
| 模板固化 / 模板命中 | 未实现 | 无模板索引与命中机制 |
| Code Component 生成与治理 | 未实现 | 当前仅 schema 化 DSL 生成 |
| 成本治理 / cache / tracing | 明显不足 | LLM service 仅最小封装 |
| 商用级安全治理 | 明显不足 | 无 sandbox / policy guard / artifact 审计层 |

---

## 3. v1 关键瓶颈表

| 瓶颈 | 严重度 | 说明 |
|---|---|---|
| 运行时协议过薄 | 高 | 当前是 block 级完整 DSL 快照，不支持流式、patch、状态绑定 |
| generator 过于按 block.type 绑定 | 高 | 不利于模板匹配、patch 规划、code component 分流等横切能力独立化 |
| assembly 仅做拼接 | 高 | 不能承担 v2 所需的 runtime composition / patch merge |
| LLM service 太薄 | 高 | 缺少 retry / fallback / budget / tracing / cache / metrics |
| prompt 场景化硬编码严重 | 高 | 明显绑定 copilot drawer + 固定宽度，不适合平台化 |
| 模板复用能力缺失 | 高 | 每次仍偏从零生成，token 成本无法从架构层压低 |
| 缺少代码组件受控引入机制 | 高 | 无 sandbox / registry / artifact 生命周期 |
| 缺少 runtime state 模型 | 中高 | 无法支撑交互式增量更新 |

---

## 4. v2 目标与现状差距表

| v2 目标 | v1 现状 | 差距判断 |
|---|---|---|
| 支持流式渲染 | 无 | 需要新增流式协议层 |
| 支持用户交互 | 有少量 action prompt | 缺完整 action routing / state / 回路 |
| 页面布局增强 | 有 block tree layout | 可保留布局拆解思想，但需升级表达能力 |
| 生成后 DSL 增量更新 | 无 | 需重建 patch 机制 |
| 引入 code component | 无 | 需新增 code artifact / sandbox / registry |
| 模板固化与复用 | 无 | 需新增模板层与命中机制 |
| token 成本控制 | 主要靠 prompt | 需升级为缓存/模板/patch/分层生成架构 |
| 商用标准 | 不足 | 需补齐安全、治理、可观测、降级 |

---

## 5. 保留 / 增强 / 重构 / 推翻建议表

| 类别 | 对象 | 建议 |
|---|---|---|
| 保留 | phase-based workflow 思路 | 可保留“先规划后生成再组装”的分层思想 |
| 保留 | tree block decomposition | 可继续作为 layout decomposition 基础 |
| 保留 | schema-driven generation | 仍应保留类型约束与结构化输出 |
| 增强 | layout planner | 从单场景 prompt 升级为可配置布局策略层 |
| 增强 | worker context | 后续应引入模板命中、patch 上下文、组件策略上下文 |
| 重构 | assembly layer | 从 snapshot assembler 升级为 runtime composer / patch merger |
| 重构 | llm service | 升级为 budget-aware / cached / observable orchestration layer |
| 重构 | prompt system | 从大 prompt 堆叠改为协议 + 注册表 + 模板 + 少量策略 prompt |
| 推翻 | block-level full snapshot 作为唯一产物 | v2 不应继续以完整块 DSL 快照作为唯一运行时协议 |
| 推翻 | 场景硬编码主链路 | 平台级能力必须从固定场景假设中抽离 |

---

## 6. 当前待确认风险列表

1. `with_expression.py` 是否已有可复用的动态表达式基础，尚待补读。
2. 前端 DSL engine 的真实能力边界尚未审计，需在 Phase B/C 中与后端方案对齐。
3. 若采用更 agentic 架构，需控制调度深度，避免 token 成本与延迟失控。
4. Code Component 引入若没有 registry + sandbox + policy guard，会直接破坏商用品质。
5. 模板固化若设计成“prompt cache 的别名”，价值有限；必须升级为结构模板与参数化模板机制。

---

## 审计结论（第一版）

v1 已具备真实可继承的任务拆解和结构化生成经验，但不足以直接演进为 v2 的商用级 Runtime Generative UI 架构。

**推荐判断：** v2 不应做“局部修补式升级”，而应在保留 v1 任务分解思想的前提下，重建运行时协议层、状态层、patch 层、模板层、代码组件治理层与 LLM 治理层。
