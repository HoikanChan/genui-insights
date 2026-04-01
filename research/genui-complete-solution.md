# horizon-generative-ui 完整演进方案（修订版）

**生成时间**: 2026-03-31 22:05（修订：2026-04-01）
**项目名称**: horizon-generative-ui
**版本**: v2.0（修订版）

> ⚠️ **[修订说明]** 原方案整体架构方向正确，以下内容已修正：
> 1. **后端 Schema 系统**：原方案使用 Python + Pydantic，更正为 TypeScript + Zod（与前端共享 Schema，类型对齐零成本）；Python + Pydantic 作为备选方案保留说明。
> 2. **架构图数据流方向**：原图前端层在上、生成层在下，箭头 `↑` 向上，方向混乱。已修正为自上而下（生成层 → 协议层 → 前端层）。
> 3. **技术栈建议**：后端推荐调整为 TypeScript 优先，同时提供 Python 备选。

---

## 目录

1. [项目概述](#1-项目概述)
2. [架构设计](#2-架构设计)
3. [前端渲染器设计](#3-前端渲染器设计)
4. [后端 UI 生成 Agent 设计](#4-后端-ui-生成-agent-设计)
5. [三大界面范式实现](#5-三大界面范式实现)
6. [技术栈详细说明](#6-技术栈详细说明)
7. [实施路径](#7-实施路径)
8. [Demo 设计](#8-demo-设计)

---

## 1. 项目概述

### 1.1 项目目标

构建一个完整的生成式 UI 系统，实现三大界面范式：

1. **UI 组件注入** - 数据&意图驱动的 UI 组件匹配，准确率 90%
2. **界面即时重组布局** - 数据&意图驱动的页面布局，满意度 > 80%
3. **UI 效果语义随动** - 基于语义通过样式突出关键信息

### 1.2 核心价值

- 🎯 **类型安全**：前后端类型对齐，编译时错误检查
- 🔄 **流式渲染**：增量式 UI 更新，提升感知性能
- 🧠 **智能选择**：基于语义的组件和布局选择
- 🎨 **语义驱动**：UI 效果基于业务语义，而非硬编码
- ⚡ **高性能**：优化渲染性能，支持大规模组件

### 1.3 技术亮点

- **Schema-Driven Development**：统一接口定义，自动验证和类型生成
- **Component-as-Tool**：自然地将 UI 组件抽象为 AI 工具
- **Streaming UI Updates**：增量式渲染，提升感知性能
- **Hybrid State Management**：用户和 AI 协作的状态管理
- **Semantic Effect Mapping**：语义驱动的 UI 效果系统

---

## 2. 架构设计

### 2.1 整体架构（已修正数据流方向）

> ⚠️ **[修订]** 原图前端层在上、生成层在下（箭头 `↑`），与实际数据流方向相反。已修正为生成层在上（起点）→ 协议层 → 前端层（终点），数据自上而下流动（↓）。

```
┌─────────────────────────────────────────────────────────────┐
│                        生成层（Backend）                      │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              LLM 集成（LLM Integration）                  │ │
│  │  • OpenAI GPT / Anthropic Claude                       │ │
│  │  • 多阶段提示策略                                       │ │
│  │  • 流式生成                                             │ │
│  └─────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              Prompt 工程（Prompt Engineering）             │ │
│  │  • 自动从 Catalog 生成组件 Prompt                       │ │
│  │  • 布局生成 Prompt                                      │ │
│  │  • 效果映射 Prompt                                      │ │
│  └─────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              组件选择（Component Selection）             │ │
│  │  • Component-as-Tool 模式（参考 Tambo）                 │ │
│  │  • 智能匹配算法                                         │ │
│  │  • Fallback 机制                                        │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                            ↓ LLM 输出
┌─────────────────────────────────────────────────────────────┐
│                        协议层（Protocol）                     │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              声明式 DSL（Declarative DSL）                │ │
│  │  • Component DSL: { type, props, children }            │ │
│  │  • Layout DSL: { type, children, constraints }         │ │
│  │  • Effect DSL: { type, target, value }                 │ │
│  └─────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              Schema 验证（Schema Validation）            │ │
│  │  • 前端验证（Zod）                                      │ │
│  │  • 后端验证（Zod 或 Pydantic）                          │ │
│  └─────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              流式传输（Streaming Protocol）              │ │
│  │  • SSE（单向流式）                                       │ │
│  │  • WebSocket（双向交互）                                │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                            ↓ 渲染指令
┌─────────────────────────────────────────────────────────────┐
│                        前端层（React）                        │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              组件注册表（Component Registry）             │ │
│  │  • BarChart, LineChart, PieChart, DataTable, ...      │ │
│  └─────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              类型安全渲染器（Type-Safe Renderer）        │ │
│  │  • Schema 验证                                         │ │
│  │  • 组件映射                                             │ │
│  │  • 错误处理                                             │ │
│  └─────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              流式更新机制（Streaming Updates）            │ │
│  │  • 增量更新                                             │ │
│  │  • 乐观更新                                             │ │
│  │  • 状态同步                                             │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 数据流

```
用户输入
   ↓
后端 UI 生成 Agent
   ↓
1. 分析用户意图（Intent Analysis）
   ↓
2. 选择合适组件（Component Selection）
   ↓
3. 生成组件 DSL（Component DSL Generation）
   ↓
4. 生成布局 DSL（Layout DSL Generation）
   ↓
5. 生成效果 DSL（Effect DSL Generation）
   ↓
6. 流式传输到前端（Streaming to Frontend）
   ↓
前端渲染器
   ↓
1. Schema 验证（Schema Validation）
   ↓
2. 组件映射（Component Mapping）
   ↓
3. 增量渲染（Incremental Rendering）
   ↓
4. 状态同步（State Synchronization）
   ↓
UI 展示
```

---

## 3. 前端渲染器设计

### 3.1 组件注册表系统

**核心概念：** 前端维护一个组件注册表，将组件类型映射到实际 React 组件

```typescript
// components/registry.ts
import { z } from 'zod';

// 组件 Schema 定义
export const ChartSchema = z.object({
  type: z.enum(['bar', 'line', 'pie']),
  data: z.array(z.object({
    label: z.string(),
    value: z.number()
  })),
  title: z.string().optional(),
  color: z.string().optional()
});

export type ChartProps = z.infer<typeof ChartSchema>;

// 组件注册表
export const ComponentRegistry = {
  'BarChart': {
    component: BarChartComponent,
    schema: ChartSchema,
    description: '用于显示分类数据的柱状图',
    examples: [
      {
        type: 'bar',
        data: [
          { label: 'A', value: 10 },
          { label: 'B', value: 20 }
        ],
        title: '示例柱状图'
      }
    ]
  },
  'LineChart': {
    component: LineChartComponent,
    schema: LineChartSchema,
    description: '用于显示时间序列数据的折线图',
    examples: [...]
  },
  // ... 更多组件
};
```

### 3.2 类型安全渲染器

**核心概念：** 基于 Schema 验证，确保类型安全

```typescript
// renderer/TypeSafeRenderer.tsx
import { z } from 'zod';

export class TypeSafeRenderer {
  private registry: ComponentRegistry;

  constructor(registry: ComponentRegistry) {
    this.registry = registry;
  }

  render(componentDSL: ComponentDSL): React.ReactNode {
    const { type, props, children } = componentDSL;

    // 1. 查找组件
    const registeredComponent = this.registry[type];
    if (!registeredComponent) {
      console.error(`Component not found: ${type}`);
      return <ErrorComponent message={`Unknown component: ${type}`} />;
    }

    // 2. Schema 验证
    const validationResult = registeredComponent.schema.safeParse(props);
    if (!validationResult.success) {
      console.error('Schema validation failed:', validationResult.error);
      return <ErrorComponent
        message="Invalid props"
        details={validationResult.error}
      />;
    }

    // 3. 渲染组件
    const Component = registeredComponent.component;
    return (
      <Component {...validationResult.data}>
        {children?.map(child => this.render(child))}
      </Component>
    );
  }
}
```

### 3.3 流式更新机制

**核心概念：** 支持增量式 UI 更新，提升感知性能

```typescript
// renderer/StreamingRenderer.tsx
import { useState, useEffect } from 'react';

export function StreamingRenderer() {
  const [components, setComponents] = useState<Map<string, ComponentDSL>>(new Map());
  const [updates, setUpdates] = useState<StreamUpdate[]>([]);

  useEffect(() => {
    // 建立 WebSocket 连接
    const ws = new WebSocket('ws://localhost:8000/stream');

    ws.onmessage = (event) => {
      const update: StreamUpdate = JSON.parse(event.data);

      // 处理不同类型的更新
      switch (update.type) {
        case 'add':
          setComponents(prev => new Map(prev).set(update.componentId, update.component));
          break;
        case 'update':
          setComponents(prev => {
            const newMap = new Map(prev);
            const existing = newMap.get(update.componentId);
            if (existing) {
              newMap.set(update.componentId, {
                ...existing,
                ...update.patch
              });
            }
            return newMap;
          });
          break;
        case 'remove':
          setComponents(prev => {
            const newMap = new Map(prev);
            newMap.delete(update.componentId);
            return newMap;
          });
          break;
      }
    };

    return () => ws.close();
  }, []);

  return (
    <div>
      {Array.from(components.entries()).map(([id, component]) => (
        <Renderer key={id} component={component} />
      ))}
    </div>
  );
}
```

### 3.4 混合状态管理

**核心概念：** AI 控制状态和用户控制状态分离

```typescript
// state/HybridStateManager.tsx
import { useState, useEffect } from 'react';

export function useHybridState<T>(
  aiStream: Stream<T>,
  initialState: T
) {
  // AI 控制状态
  const [aiState, setAIState] = useState<T>(initialState);

  // 用户控制状态
  const [userState, setUserState] = useState<Partial<T>>({});

  // 乐观更新
  const [optimisticState, setOptimisticState] = useState<T | null>(null);

  // 监听 AI 流
  useEffect(() => {
    for (const update of aiStream) {
      setAIState(prev => ({ ...prev, ...update }));
    }
  }, [aiStream]);

  // 应用乐观更新
  const currentState = optimisticState ?? {
    ...aiState,
    ...userState
  };

  // 乐观更新函数
  const updateOptimistically = (updates: Partial<T>) => {
    const newOptimisticState = { ...currentState, ...updates };
    setOptimisticState(newOptimisticState);

    // 后台同步到 AI
    syncToAI(updates).then(() => {
      setOptimisticState(null);
    }).catch(() => {
      // 失败时回滚
      setOptimisticState(null);
    });
  };

  return {
    state: currentState,
    aiState,
    userState,
    setUserState,
    updateOptimistically
  };
}
```

---

## 4. 后端 UI 生成 Agent 设计

### 4.1 Schema 定义系统

> ⚠️ **[修订]** 原方案后端使用 Python + Pydantic。考虑到 2026 年 Web GenUI 生态已转向 TypeScript 全栈（Tambo、json-render、OpenUI 均为纯 TS），推荐**以下两套方案**，优先选择 TypeScript 方案以实现前后端 Schema 共享：

**方案 A（推荐）：TypeScript + Zod（前后端 Schema 共享）**

```typescript
// schemas/component_schemas.ts  ← 前后端共用
import { z } from 'zod'

export const DataPoint = z.object({
  label: z.string(),
  value: z.number(),
})

export const ChartSchema = z.object({
  type: z.enum(["bar", "line", "pie"]),
  data: z.array(DataPoint),
  title: z.string().optional(),
  color: z.string().optional(),
})

export const ComponentDSL = z.object({
  type: z.string(),
  props: z.record(z.any()),
  children: z.array(z.lazy((): z.ZodTypeAny => ComponentDSL)).optional(),
})

export const LayoutDSL = z.object({
  type: z.enum(["grid", "flex", "stack"]),
  children: z.array(ComponentDSL),
  constraints: z.record(z.any()).optional(),
})

export type ChartProps = z.infer<typeof ChartSchema>
export type ComponentDSLType = z.infer<typeof ComponentDSL>
```

**方案 B（备选）：Python + Pydantic（如已有 Python 基础设施）**

```python
# schemas/component_schemas.py
from pydantic import BaseModel, Field
from typing import List, Literal, Optional

class DataPoint(BaseModel):
    label: str
    value: float

class ChartSchema(BaseModel):
    type: Literal["bar", "line", "pie"]
    data: List[DataPoint]
    title: Optional[str] = None
    color: Optional[str] = None

class ComponentDSL(BaseModel):
    type: str
    props: dict
    children: Optional[List["ComponentDSL"]] = None

class LayoutDSL(BaseModel):
    type: Literal["grid", "flex", "stack"]
    children: List[ComponentDSL]
    constraints: Optional[dict] = None
```

### 4.2 组件注册表（后端）

**核心概念：** 后端维护组件注册表，用于 Prompt 生成和验证

```python
# agent/component_registry.py
from typing import Dict, List

COMPONENT_REGISTRY = {
    "BarChart": {
        "schema": ChartSchema,
        "description": "用于显示分类数据的柱状图",
        "examples": [
            {
                "type": "bar",
                "data": [
                    {"label": "A", "value": 10},
                    {"label": "B", "value": 20}
                ],
                "title": "示例柱状图"
            }
        ],
        "semantic_tags": {
            "data_type": "categorical",
            "visualization_type": "comparison",
            "cardinality": "low"
        }
    },
    "LineChart": {
        "schema": LineChartSchema,
        "description": "用于显示时间序列数据的折线图",
        "examples": [...],
        "semantic_tags": {
            "data_type": "temporal",
            "visualization_type": "trend",
            "cardinality": "medium"
        }
    },
    # ... 更多组件
}

def get_component_description() -> str:
    """生成组件注册表的描述，用于 Prompt"""
    import json
    return json.dumps(COMPONENT_REGISTRY, indent=2, ensure_ascii=False)
```

### 4.3 智能组件选择

**核心概念：** 基于语义标签和用户意图选择合适的组件

```python
# agent/component_selector.py
from typing import Dict, List, Optional

class ComponentSelector:
    def __init__(self, registry: Dict):
        self.registry = registry

    def analyze_intent(self, user_request: str) -> Dict:
        """分析用户意图"""
        # 这里可以调用 LLM 进行意图分析
        # 返回语义标签
        return {
            "data_type": "categorical",
            "visualization_type": "comparison",
            "urgency": "medium"
        }

    def select_component(self, intent: Dict) -> Optional[str]:
        """基于意图选择组件"""
        best_match = None
        best_score = 0

        for component_name, component_info in self.registry.items():
            score = self._calculate_match_score(intent, component_info["semantic_tags"])
            if score > best_score:
                best_score = score
                best_match = component_name

        return best_match

    def _calculate_match_score(self, intent: Dict, tags: Dict) -> float:
        """计算匹配分数"""
        score = 0
        for key, value in intent.items():
            if key in tags and tags[key] == value:
                score += 1
        return score
```

### 4.4 Prompt 工程系统

**核心概念：** 多阶段 Prompt 策略，优化 LLM 输出

```python
# agent/prompt_engine.py
from typing import Dict, List

class PromptEngine:
    def __init__(self, component_registry: Dict):
        self.component_registry = component_registry

    def generate_component_selection_prompt(
        self,
        user_request: str,
        data_context: Dict
    ) -> str:
        """生成组件选择 Prompt"""
        return f"""
你是一个智能 UI 组件选择器。根据用户请求和数据上下文，选择最合适的组件。

## 可用组件

{self._get_component_descriptions()}

## 用户请求

{user_request}

## 数据上下文

{data_context}

## 任务

1. 分析用户意图
2. 分析数据特征
3. 选择最合适的组件
4. 生成组件实例

## 输出格式

{{
  "component_type": "BarChart",
  "reasoning": "选择 BarChart 因为...",
  "component_instance": {{
    "type": "bar",
    "data": [...],
    "title": "..."
  }}
}}
"""

    def generate_layout_generation_prompt(
        self,
        components: List[ComponentDSL],
        user_preferences: Dict
    ) -> str:
        """生成布局生成 Prompt"""
        return f"""
你是一个智能布局生成器。根据组件列表和用户偏好，生成最优布局。

## 组件列表

{components}

## 用户偏好

{user_preferences}

## 任务

1. 分析组件关系
2. 选择合适的布局类型（grid / flex / stack）
3. 设置布局约束
4. 生成布局 DSL

## 输出格式

{{
  "layout_type": "grid",
  "
---

**方案修订时间**: 2026-04-01
**主要修订内容**:
1. 架构图数据流方向修正（前端层↑生成层 → 生成层↓协议层↓前端层）
2. 4.1节 后端 Schema 系统双方案化（TypeScript+Zod 为主推，Python+Pydantic 作备选）
3. 后端技术栈建议调整（TypeScript 优先，Python 备选）
4. 协议层 Schema 验证注释更新（"Zod 或 Pydantic"）
**报告版本**: v2.0（修订版）
