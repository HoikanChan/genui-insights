# Runtime Generative UI v2 — 架构设计文档

> **状态**：设计中（进行中）
> **日期**：2026-04-02
> **作者**：jennifer

---

## 一、项目定位与约束

### 系统定位

运行时生成式 UI SDK，输入为用户意图 + 业务数据，输出为可交互 React UI 界面。

与通用 GenUI（v0、Tambo）的本质区别：

| 维度 | 通用 GenUI | 本项目 |
|---|---|---|
| 输入 | 自然语言 | 用户意图 + 已知业务数据 |
| LLM 任务 | 理解意图 + 决定数据 + 生成 UI | 只做意图→UI结构映射，数据不经过 LLM 输出 |
| 数据来源 | LLM 自行填充 | 系统已有，通过绑定注入 |
| 重复率 | 低 | 高（同一用户反复查看相似报表） |

### 交付形态

- **主**：React SDK（`npm install`，业务方自带 LLM key）
- **辅**：sdk（业务方指向平台服务）

### 三个核心设计约束（所有决策围绕这三点取舍）

1. **Token 最小化** — LLM 只输出 UI 骨架描述，用户数据绝不重复进入 LLM 输出
2. **模板固化** — 相同意图的 UI 结构复用，不每次重新生成
3. **CodeGen 友好** — DSL 中能无缝嵌入 Code Component 节点，提升灵活性上限

### 硬约束

- 最少引入第三方依赖（每个依赖需说明必要性和替代方案）
- 商用标准：稳定性、安全性、可观测性、故障降级、性能
- Code Component 安全沙箱为可插拔模块（v2 先设计接口，实现后置）

---

## 二、对齐确认（设计输入）

| 维度 | 决策 |
|---|---|
| 交付形式 | React SDK（主）+ SaaS API（辅） |
| 前端环境 | React 应用，业务方集成组件 + hooks |
| v1 现状 | 全新设计，无遗留代码 |
| 模板共享 | 平台级跨用户（主）+ 单用户沉淀（辅），需 tenant 隔离 |
| Code Component | 兜底 + 高自由度，非主路径；DSL 中的特殊节点类型 |
| 沙箱安全 | 可插拔 SandboxAdapter，v2 先定接口 |

---

## 三、整体架构（Section 1）

### 系统分层图

```
┌─────────────────────────────────────────────────────────────┐
│                        业务方应用                             │
│  intent: "看今日销售"   dataModel: { kpi: {...}, chart: {...} }│
└────────────────────────┬────────────────────────────────────┘
                         │ useGenUI(intent, dataModel, config)
┌────────────────────────▼────────────────────────────────────┐
│                    GenUI SDK（核心）                           │
│                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌───────────────┐  │
│  │ Template     │    │ LLM          │    │ DSL           │  │
│  │ Matcher      │───▶│ Orchestrator │───▶│ Parser        │  │
│  │ (3-Layer)    │    │              │    │ (Streaming)   │  │
│  └──────────────┘    └──────────────┘    └───────┬───────┘  │
│                                                  │           │
│  ┌───────────────────────────────────────────────▼───────┐  │
│  │                    Renderer                            │  │
│  │  ┌─────────────────┐    ┌──────────────────────────┐  │  │
│  │  │ Component        │    │ DataModel Binding        │  │  │
│  │  │ Registry         │    │ Resolver (JSON Pointer)  │  │  │
│  │  └─────────────────┘    └──────────────────────────┘  │  │
│  │  ┌─────────────────┐                                   │  │
│  │  │ Code Component   │ ← 可插拔沙箱 (SandboxAdapter)    │  │
│  │  │ Executor         │                                   │  │
│  │  └─────────────────┘                                   │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
           ↕ 可插拔适配器接口
┌──────────┴──────────────────────────────────────────────────┐
│  LLMAdapter │ EmbeddingAdapter │ TemplateStoreAdapter        │
│  (业务方提供，或指向 SaaS 服务)                                │
└─────────────────────────────────────────────────────────────┘
```

### 核心数据流

```
用户意图 + DataModel
    │
    ▼
[1] Template Matcher
    ├─ L1 Preset 命中 ──────────────────────────────────┐
    ├─ L2 Embedding 命中 ──────────────────────────────┐│
    └─ Miss → [2] LLM Orchestrator                     ││
                  │ 只传 intent + DataModel Schema      ││
                  │ (不传实际数据)                       ││
                  ▼                                     ││
              LLM 输出流式 DSL                          ││
                  │                                     ││
    ┌─────────────▼─────────────────────────────────────┘│
    │             │ DSL 骨架                              │
    ▼             ▼                                       │
[3] DSL Parser (行级流式解析)    ◄─────────────────────────┘
    │ 每解析一行立即触发渲染
    ▼
[4] Renderer
    ├─ 普通 DSL 节点 → Component Registry → React Element
    ├─ bind() 引用 → Binding Resolver → 从 DataModel 取值
    └─ CodeComponent 节点 → Sandbox Executor → React Element
    │
    ▼
流式 React UI（Skeleton → 逐步填充 → 完成）
```

### 两个关键设计原则

**原则一：数据永不经过 LLM 输出**

LLM context 里只有 DataModel 的 Schema 描述（字段路径和类型），不包含实际数据值。LLM 输出 `bind="/kpi/revenue"`，运行时 Binding Resolver 从 DataModel 取实际值。

**原则二：模板命中时 LLM 调用为零**

Template Matcher 是数据流的第一关。L1/L2 命中时，DSL 骨架直接来自缓存，完全跳过 LLM Orchestrator。

---

## 四、待设计章节（进行中）

- [ ] Section 2：DSL 语法规范（行语法 + Code Component 节点）
- [ ] Section 3：Template 三层缓存架构
- [ ] Section 4：LLM Orchestrator 与增量更新协议
- [ ] Section 5：Renderer 与 Component Registry
- [ ] Section 6：SDK 接口设计（useGenUI / GenUIRenderer / Config）
- [ ] Section 7：可插拔适配器接口定义
- [ ] Section 8：商用标准（可观测性、降级、安全边界）
- [ ] Section 9：渐进落地路线（v2.0 → v2.1 → v2.2）
