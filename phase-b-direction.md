# Phase B：架构方向定型（草案）

## 总体判断

v2 推荐采用 **“偏 agentic 的分层重构架构”**，而不是：
- 仅在 v1 三阶段上做修补；或
- 走完全去中心化、多智能体无限拆分的复杂架构。

---

## 路线对比

### 方案 A：渐进演进（保守）
- 在 v1 上增加 streaming / patch / template / code component
- 优点：改动看似小
- 问题：旧协议和旧节点边界会拖累 v2，容易做成补丁堆
- 判断：**备选，不推荐作为主路线**

### 方案 B：偏 agentic 的分层重构（推荐）
- 保留 decomposition 思想
- 重建 runtime protocol / patch / template / code artifact / policy guard
- 将真正横切且高价值的能力独立成角色化模块
- 判断：**推荐**

### 方案 C：重型多 agent 编排平台（过度设计）
- 每个步骤都独立 agent 化，追求极致自治
- 问题：调度成本高、链路长、难治理、token 浪费
- 判断：**不推荐**

---

## 推荐的总体架构路线（草案）

1. **Intent & Context Normalizer**
   - 统一输入意图、上下文、数据特征、设备约束

2. **Template Matcher**
   - 优先命中固化模板 / 结构模板 / 参数化模板
   - 未命中再进入生成链路

3. **View Planner**
   - 输出页面/区域级结构规划
   - 不直接输出最终完整 DSL

4. **Section Generator**
   - 生成 section-level UI spec
   - 优先声明式 DSL

5. **Patch Planner**
   - 处理已有 UI 的增量更新请求
   - 输出 patch / stream events，而不是整页重生成

6. **Code Component Synthesizer**
   - 当 DSL 无法表达或复杂度超阈值时触发
   - 输出受控 code artifact

7. **Policy & Sandbox Guard**
   - 对 code artifact、危险 action、越权行为做治理

8. **Runtime Composer**
   - 汇总 template / DSL / patch / code artifact
   - 生成统一前端可消费协议

9. **Cache / Budget / Observability Layer**
   - 命中缓存、统计 token 成本、跟踪阶段耗时与命中率

---

## 下一步输出内容
- 架构分层图（文字版）
- 核心模块职责表
- 关键设计决策表
- 推荐 / 备选 / 不推荐方案对比
