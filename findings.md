# Runtime Generative UI v2 关键发现

## 当前发现
- v2_features.md 已经沉淀了大量候选方向，但当前更像“特性池/方案库”，还不是基于现有 v1 代码约束收敛后的商用级架构方案。
- v1 后端并非概念验证空壳，而是一个真实存在的三阶段异步工作流：layout -> parallel block generation -> assembly。
- v1 已具备弱 agentic 雏形：树形 block 拆解、parent_block、layout_context、tree_path、递归并发 worker、按树路径组装。
- v1 当前真正短板不在“有没有 workflow”，而在运行时协议过薄：仍以 block 级一次性完整 DSL 为主，没有 state / binding / patch / stream protocol / template hit / code artifact 治理层。
- 当前 prompt 和协议明显偏单场景（copilot drawer, 300-600px），距离通用商用 Runtime Generative UI 平台仍有明显差距。
- 关键评审焦点已明确：流式渲染、Patch/增量更新、模板固化、Code Component、安全治理、token 成本控制。
