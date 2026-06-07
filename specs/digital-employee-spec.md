# Digital Employee Specification

## 版本

- **Version**: 2.1.0
- **Status**: Stable
- **Last Updated**: 2026-06-06

## 概述

`DigitalEmployee`（数字员工）是数字员工资产包中的核心执行单元。一个数字员工代表一个具有特定业务角色、技能组合、知识库和行为模式的 AI 实体，能够独立完成或协作完成业务任务。

## 核心定义

```yaml
DigitalEmployee:
  id: string
  name: string
  version: string
  description: string
  role: Role
  skills: SkillRef[]
  knowledge_base: KnowledgeBase
  behavior: Behavior
  connectors: ConnectorRef[]
  workflows: WorkflowRef[]
  tasks: TaskRef[]
  config: EmployeeConfig
  metadata: EmployeeMetadata
```

## 字段详解

### `id`

- **类型**: `string`
- **格式**: 小写蛇形，以 `employee-` 为前缀
- **示例**: `employee-ecommerce-customer-service`, `employee-content-marketer`

### `name`

- **类型**: `string`
- **约束**: 1-50 个字符
- **示例**: `电商客服专员`, `Content Marketing Specialist`

### `role`

```yaml
Role:
  title: string              # 岗位名称
  level: string              # "junior", "mid", "senior", "lead"
  department: string         # 部门，引用 taxonomy 分类
  responsibilities: string[]  # 职责列表
  reporting_to: string?      # 汇报对象（可选）
```

### `skills`

- **类型**: `SkillRef[]`
- **说明**: 引用本包或外部包中的 `BusinessSkill`

```yaml
SkillRef:
  id: string                 # BusinessSkill ID
  version: string?             # 版本要求
  config: object?            # 技能特定配置
  required: boolean            # 是否为必需技能
```

### `knowledge_base`

```yaml
KnowledgeBase:
  documents: DocumentRef[]
  faq: FAQEntry[]
  procedures: Procedure[]
  context_window: number       # 上下文窗口大小（token 数）
```

#### DocumentRef

```yaml
DocumentRef:
  id: string
  source: string             # 文件路径或 URL
  format: string             # "markdown", "pdf", "txt", "json"
  embedding_model: string?     # 使用的嵌入模型
```

#### FAQEntry

```yaml
FAQEntry:
  question: string
  answer: string
  tags: string[]
  source: string?             # 来源文档 ID
```

#### Procedure

```yaml
Procedure:
  id: string
  name: string
  steps: ProcedureStep[]
  trigger_conditions: string[]
```

#### ProcedureStep

```yaml
ProcedureStep:
  order: number
  description: string
  action: string             # 引用的技能或工作流
  validation: string?        # 验证条件
  fallback: string?          # 失败时的回退步骤
```

### `behavior`

```yaml
Behavior:
  tone: string                 # "professional", "friendly", "formal", "casual"
  language: string             # 主要工作语言，如 "zh-CN", "en-US"
  response_style: string       # "concise", "detailed", "structured"
  escalation_rules: EscalationRule[]
  error_handling: ErrorHandling
```

#### EscalationRule

```yaml
EscalationRule:
  condition: string          # 触发条件描述
  target: string             # 升级目标（员工 ID 或人类操作员）
  timeout_seconds: number      # 超时时间
  priority: string           # "low", "medium", "high", "critical"
```

#### ErrorHandling

```yaml
ErrorHandling:
  max_retries: number
  retry_interval_seconds: number
  fallback_action: string
  notify_on_error: string[]    # 通知目标列表
```

### `connectors`

- **类型**: `ConnectorRef[]`

```yaml
ConnectorRef:
  id: string                 # BusinessConnector ID
  config: object             # 连接器配置（API Key、端点等）
  enabled: boolean
```

### `workflows`

- **类型**: `WorkflowRef[]`

```yaml
WorkflowRef:
  id: string                 # ScenarioWorkflow ID
  trigger: string            # 触发方式
  enabled: boolean
```

### `tasks`

- **类型**: `TaskRef[]`

```yaml
TaskRef:
  id: string                 # DailyTask 或 ScheduledTask ID
  enabled: boolean
```

### `config`

```yaml
EmployeeConfig:
  model: string              # 使用的 LLM 模型
  temperature: number        # 0.0 - 2.0
  max_tokens: number
  timeout_seconds: number
  memory_enabled: boolean    # 是否启用长期记忆
  multi_turn_enabled: boolean # 是否支持多轮对话
```

### `metadata`

```yaml
EmployeeMetadata:
  created_at: string         # ISO 8601
  updated_at: string         # ISO 8601
  author: string
  tags: string[]
  industries: string[]      # 适用行业，引用 taxonomy
  complexity: string         # "simple", "moderate", "complex"
  estimated_setup_minutes: number
```

## 验证规则

1. `id` 必须以 `employee-` 开头
2. `skills` 中至少包含 1 个 `required: true` 的技能
3. `role.level` 必须是预定义值之一
4. `config.temperature` 必须在 0.0-2.0 范围内
5. `metadata.complexity` 必须是预定义值之一
6. 所有引用的技能、连接器、工作流、任务 ID 必须在包内或依赖中可解析

## 示例

参见 [`examples/employee/`](../examples/employee/) 目录下的最小可运行示例。

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 multi_turn_enabled 配置项 |
| 2.0.0 | 2025-12-01 | 重构为 DigitalEmployee 概念 |
| 1.0.0 | 2025-06-01 | 初始版本 |
