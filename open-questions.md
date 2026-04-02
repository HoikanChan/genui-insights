# Runtime Generative UI v2 待确认问题

## 初始问题
1. v1 当前 orchestrator / worker 的真实职责边界是什么？是否已有 phase-based 生成协议？
2. 前端 DSL engine 当前支持到什么程度？是否已有节点 id、action schema、layout schema 基础？
3. 生成链路现在是一次性 JSON 输出，还是已有流式 token / chunk 处理基础？
4. research 目录里是否已有对模板复用、patch 协议、code sandbox 的前置结论？
5. POC 应该放在哪个目录实现，是否直接在 genui-insights 下建立验证工程，还是复用 horizon-generative-ui 内现有工程？
6. 如果采用更 agentic 的新架构，哪些角色必须独立，哪些可以保留为 phase 内部策略而不是独立 agent？
7. 更 agentic 的方案是否真的改善 token 成本与模板复用，还是只是把现有三阶段拆得更细？

## 任务中断风险
- 当前 genui 长任务曾被用户插入 OpenClaw 版本回退任务；因当前会话提权限制，该系统任务暂停，后续若再次执行回退，需依赖现有记录文件恢复。
