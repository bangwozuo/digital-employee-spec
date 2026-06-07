# Scenario Workflow Specification

## 版本

- **Version**: 2.1.0
- **Status**: Stable
- **Last Updated**: 2026-06-06

## 概述

`ScenarioWorkflow`（场景工作流）是端到端的业务流程自动化定义，描述了数字员工在特定业务场景下从触发到完成的完整执行路径。工作流由节点（Node）和边（Edge）组成，支持条件分支、并行执行、人工审核和异常处理。

## 核心定义

```yaml
ScenarioWorkflow:
  id: string
  name: string
  version: string
  description: string
  trigger: Trigger
  nodes: Node[]
  edges: Edge[]
  variables: WorkflowVariable[]
  error_handling: WorkflowErrorHandling
  metadata: WorkflowMetadata
```

## 字段详解

### `id`

- **类型**: `string`
- **格式**: 小写蛇形，以 `workflow-` 为前缀
- **示例**: `workflow-ecommerce-order-fulfillment`, `workflow-content-publish-pipeline`

### `name`

- **类型**: `string`
- **约束**: 1-50 个字符
- **示例**: `电商订单履约流程`, `Content Publish Pipeline`

### `trigger`

```yaml
Trigger:
  type: string               # "event", "schedule", "manual", "webhook", "api"
  config: TriggerConfig
  conditions: TriggerCondition[]?
```

#### TriggerConfig

```yaml
TriggerConfig:
  event_source: string?        # 事件来源（如 connector ID）
  event_type: string?        # 事件类型
  schedule: string?          # Cron 表达式（如 trigger.type 为 schedule）
  webhook_path: string?        # Webhook 路径（如 trigger.type 为 webhook）
  api_endpoint: string?      # API 端点（如 trigger.type 为 api）
```

#### TriggerCondition

```yaml
TriggerCondition:
  field: string              # 字段路径（JSONPath）
  operator: string           # "equals", "not_equals", "contains", "gt", "lt", "exists", "regex"
  value: any
```

### `nodes`

- **类型**: `Node[]`
- **约束**: 至少包含 2 个节点（起始节点和结束节点）

```yaml
Node:
  id: string                 # 节点标识，工作流内唯一
  type: string               # 见下方 Node Type 表
  name: string
  description: string?
  config: NodeConfig
  position: NodePosition?     # 可视化布局用
```

#### Node Type

| 类型 | 说明 |
|------|------|
| `start` | 工作流起始节点 |
| `end` | 工作流结束节点 |
| `skill` | 执行业务技能 |
| `connector` | 调用连接器操作 |
| `condition` | 条件分支 |
| `parallel` | 并行执行分支 |
| `wait` | 等待节点（延时或外部事件） |
| `human_review` | 人工审核节点 |
| `sub_workflow` | 嵌套子工作流 |
| `transform` | 数据转换节点 |
| `notify` | 通知节点 |

#### NodeConfig

```yaml
NodeConfig:
  # 根据 node.type 不同，配置内容不同
  # skill 类型
  skill_id: string?
  skill_input_mapping: object?
  skill_output_mapping: object?
  
  # connector 类型
  connector_id: string?
  operation_id: string?
  operation_input: object?
  
  # condition 类型
  conditions: ConditionBranch[]?
  
  # wait 类型
  wait_seconds: number?
  wait_until: string?        # ISO 8601 时间戳或条件表达式
  
  # human_review 类型
  review_type: string?       # "approval", "input", "verification"
  reviewers: string[]?       # 审核者标识列表
  timeout_seconds: number?
  
  # sub_workflow 类型
  workflow_id: string?
  workflow_input: object?
  
  # transform 类型
  transform_script: string?  # 数据转换表达式或代码
  
  # notify 类型
  notify_type: string?       # "email", "sms", "app", "webhook"
  notify_target: string?
  notify_template: string?
```

#### ConditionBranch

```yaml
ConditionBranch:
  id: string
  name: string
  condition: TriggerCondition
  target_node_id: string     # 条件满足时跳转的目标节点
```

#### NodePosition

```yaml
NodePosition:
  x: number
  y: number
```

### `edges`

- **类型**: `Edge[]`

```yaml
Edge:
  id: string
  source: string             # 源节点 ID
  target: string             # 目标节点 ID
  condition: TriggerCondition? # 边上的条件（可选，用于条件分支）
  label: string?             # 边标签
```

### `variables`

- **类型**: `WorkflowVariable[]`

```yaml
WorkflowVariable:
  name: string
  type: string               # "string", "number", "boolean", "object", "array"
  default: any?
  description: string?
  scope: string              # "global", "node", "branch"
```

### `error_handling`

```yaml
WorkflowErrorHandling:
  default_action: string     # "retry", "skip", "abort", "fallback"
  fallback_node_id: string?  # 异常时跳转的节点
  max_retries: number
  retry_interval_seconds: number
  on_error_notify: string[]? # 错误时通知目标
```

### `metadata`

```yaml
WorkflowMetadata:
  author: string
  created_at: string         # ISO 8601
  updated_at: string         # ISO 8601
  tags: string[]
  estimated_duration_seconds: number?
  complexity: string         # "simple", "moderate", "complex"
  industries: string[]       # 适用行业
```

## 验证规则

1. `id` 必须以 `workflow-` 开头
2. 必须包含且仅包含 1 个 `start` 类型节点
3. 必须包含至少 1 个 `end` 类型节点
4. 所有 `edges` 的 `source` 和 `target` 必须指向存在的节点
5. 不能有孤立的节点（至少有一条入边或出边，start 节点除外）
6. 不能有循环依赖（除非显式配置 `allow_cycles: true`）
7. `condition` 类型节点的 `config.conditions` 必须至少包含 2 个分支
8. 所有变量引用必须在 `variables` 中定义或在节点输出中声明

## 示例

参见 [`examples/workflow/`](../examples/workflow/) 目录下的最小可运行示例。

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 parallel 节点类型 |
| 2.0.0 | 2025-12-01 | 重构为 ScenarioWorkflow 概念 |
| 1.0.0 | 2025-06-01 | 初始版本 |
