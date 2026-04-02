# Runtime Generative UI v2 架构笔记

## 评审原则
- 优先基于现有 v1 实现做事实判断，不做脱离上下文的理想化设计。
- 每个关键决策必须给出：推荐 / 备选 / 不推荐。
- token 成本、模板复用、增量更新优先通过协议、缓存、模板层、生成分层解决，而非依赖 prompt 技巧。

## 待形成的主判断
- v1 是否适合继续沿 orchestrator-worker 扩展
- DSL 是否应从“静态完整树”升级为“结构 + 状态 + patch 协议”
- code component 是否作为 DSL 的 escape hatch，而不是默认主路径
- 是否应直接升级为更 agentic 的架构：planner / layout strategist / component generator / patch planner / template matcher / code component synthesizer / policy guard 等角色化模块

## 新增评估轴：agentic 重构
- 不把“更 agentic”默认视为更优，要评估它是否真正降低 token 成本、提升复用率、提升可治理性。
- 如果 agentic 只增加链路长度、重复思考和调度开销，则不应作为推荐方案。
- 如果 agentic 能把模板命中、patch 规划、code component 风险治理拆成独立可控阶段，则可能成为 v2 推荐主架构。

## 基于源码的初步判断
- v1 已经存在任务分解骨架，因此 v2 不必从“无 agent”起步；真正需要重构的是协议层与运行时能力层。
- v1 当前生成器机制是 block.type -> generator -> structured output schema，这对新增组件类型友好，但不利于模板命中、patch 规划、code component 分流等横切能力独立化。
- layout prompt、DSL prompt、assembly 逻辑均带较强场景化假设，说明 v2 若面向商用平台，必须将场景假设下沉为策略配置，而不是硬编码在主链路中。
