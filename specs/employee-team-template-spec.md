# Employee Team Template Specification

## 版本

- **Version**: 2.1.0
- **Status**: Stable
- **Last Updated**: 2026-06-06

## 概述

`EmployeeTeamTemplate`（员工团队模板）定义了多个数字员工之间的协作关系、通信协议、任务分配策略和冲突解决机制。团队模板使复杂业务场景可以通过多个专业数字员工的协作来完成，模拟真实企业中的团队协作模式。

## 核心定义

```yaml
EmployeeTeamTemplate:
  id: string
  name: string
  version: string
  description: string
  team_structure: TeamStructure
  communication: TeamCommunication
  task_allocation: TaskAllocation
  conflict_resolution: ConflictResolution
  workflows: TeamWorkflowRef[]
  metadata: TeamMetadata
```

## 字段详解

### `id`

- **类型**: `string`
- **格式**: 小写蛇形，以 `team-` 为前缀
- **示例**: `team-ecommerce-operation`, `team-content-studio`

### `name`

- **类型**: `string`
- **约束**: 1-50 个字符
- **示例**: `电商运营团队`, `Content Studio Team`

### `team_structure`

```yaml
TeamStructure:
  members: TeamMember[]
  roles: TeamRole[]
  hierarchy: HierarchyLevel[]?
```

#### TeamMember

```yaml
TeamMember:
  employee_id: string        # 引用的 DigitalEmployee ID
  role_id: string            # 在团队中的角色
  responsibilities: string[]
  authority_level: number    # 权限等级，数字越大权限越高
  availability: AvailabilityConfig?
```

#### AvailabilityConfig

```yaml
AvailabilityConfig:
  work_hours: string         # 工作时间，如 "09:00-18:00"
  timezone: string
  workdays: string[]         # "monday", "tuesday", ...
  max_concurrent_tasks: number
```

#### TeamRole

```yaml
TeamRole:
  id: string
  name: string
  description: string
  permissions: string[]      # 权限列表
  can_delegate: boolean      # 是否可以委派任务
  can_escalate: boolean      # 是否可以升级问题
```

#### HierarchyLevel

```yaml
HierarchyLevel:
  level: number
  role_ids: string[]         # 该层级的角色
  reporting_to: number?      # 汇报给哪个层级
```

### `communication`

```yaml
TeamCommunication:
  channels: CommunicationChannel[]
  protocols: CommunicationProtocol[]
  message_format: MessageFormat
```

#### CommunicationChannel

```yaml
CommunicationChannel:
  id: string
  name: string
  type: string               # "direct", "broadcast", "group", "async"
  participants: string[]       # 参与者 employee_id 列表
  priority: string           # "low", "medium", "high", "critical"
  timeout_seconds: number?
```

#### CommunicationProtocol

```yaml
CommunicationProtocol:
  name: string
  trigger: string            # 触发条件
  sender: string             # 发送者角色
  receiver: string           # 接收者角色
  message_template: string
  expected_response: string? # 期望的响应类型
  on_no_response: string     # "escalate", "skip", "retry", "abort"
```

#### MessageFormat

```yaml
MessageFormat:
  schema: JSONSchema         # 团队内消息的数据格式
  required_fields: string[]
  metadata_inclusion: string[] # 自动包含的元数据字段
```

### `task_allocation`

```yaml
TaskAllocation:
  strategy: string           # "round_robin", "capability_match", "load_balanced", "priority_based", "manual"
  rules: AllocationRule[]
  fallback: AllocationFallback?
```

#### AllocationRule

```yaml
AllocationRule:
  condition: TriggerCondition
  target_role: string
  priority_boost: number?
  override_strategy: boolean # 是否覆盖默认策略
```

#### AllocationFallback

```yaml
AllocationFallback:
  enabled: boolean
  fallback_role: string      # 无匹配时的默认分配角色
  notify_on_fallback: boolean
```

### `conflict_resolution`

```yaml
ConflictResolution:
  strategy: string             # "hierarchy", "consensus", "seniority", "random", "manual"
  timeout_seconds: number
  escalation_path: EscalationStep[]
```

#### EscalationStep

```yaml
EscalationStep:
  order: number
  resolver_role: string
  resolution_method: string  # "override", "vote", "merge", "delegate"
  timeout_seconds: number
```

### `workflows`

- **类型**: `TeamWorkflowRef[]`

```yaml
TeamWorkflowRef:
  workflow_id: string        # 引用的 ScenarioWorkflow ID
  trigger_role: string?      # 哪个角色可以触发
  auto_assign: boolean       # 是否自动分配工作流中的任务
```

### `metadata`

```yaml
TeamMetadata:
  author: string
  created_at: string         # ISO 8601
  updated_at: string         # ISO 8601
  tags: string[]
  industries: string[]
  min_team_size: number
  max_team_size: number
  complexity: string         # "simple", "moderate", "complex"
```

## 验证规则

1. `id` 必须以 `team-` 开头
2. `team_structure.members` 必须至少包含 2 个成员
3. 所有 `team_structure.members.employee_id` 必须可解析
4. `task_allocation.strategy` 必须是预定义值之一
5. `conflict_resolution.strategy` 必须是预定义值之一
6. 所有 `communication.channels.participants` 必须是有效的 `employee_id`
7. `metadata.min_team_size` 必须 >= 2

## 示例

参见 [`examples/employee/`](../examples/employee/) 目录下的团队示例。

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 availability 配置 |
| 2.0.0 | 2025-12-01 | 重构为 EmployeeTeamTemplate 概念 |
| 1.0.0 | 2025-06-01 | 初始版本 |
