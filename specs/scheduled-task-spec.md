# Scheduled Task Specification

## 版本

- **Version**: 2.1.0
- **Status**: Stable
- **Last Updated**: 2026-06-06

## 概述

`ScheduledTask`（定时任务）是通用的任务调度定义，支持 Cron 表达式、间隔触发和事件驱动等多种调度方式。ScheduledTask 是 DailyTask 的通用化版本，适用于非每日频率的自动化任务，如每周报告、月度结算、实时数据同步等。

## 核心定义

```yaml
ScheduledTask:
  id: string
  name: string
  version: string
  description: string
  trigger: ScheduledTrigger
  actions: ScheduledAction[]
  conditions: ScheduledCondition[]?
  notifications: ScheduledNotification[]?
  error_handling: ScheduledErrorHandling
  concurrency: ConcurrencyConfig
  metadata: ScheduledTaskMetadata
```

## 字段详解

### `id`

- **类型**: `string`
- **格式**: 小写蛇形，以 `scheduled-` 为前缀
- **示例**: `scheduled-weekly-report`, `scheduled-realtime-sync`

### `name`

- **类型**: `string`
- **约束**: 1-50 个字符
- **示例**: `每周运营报告`, `Real-time Data Sync`

### `trigger`

```yaml
ScheduledTrigger:
  type: string               # "cron", "interval", "event", "api"
  config: ScheduledTriggerConfig
  timezone: string           # IANA 时区
  enabled: boolean
  start_date: string?        # ISO 8601，开始生效日期
  end_date: string?          # ISO 8601，失效日期
```

#### ScheduledTriggerConfig

```yaml
ScheduledTriggerConfig:
  # cron 类型
  cron_expression: string?   # 标准 Cron 表达式，如 "0 9 * * 1"（每周一 9:00）
  
  # interval 类型
  interval_seconds: number?
  interval_minutes: number?
  interval_hours: number?
  interval_days: number?
  
  # event 类型
  event_source: string?      # 事件来源 connector ID
  event_type: string?          # 监听的事件类型
  event_filter: object?        # 事件过滤条件
  
  # api 类型
  api_endpoint: string?
  api_method: string?          # "POST", "GET"
```

### `actions`

- **类型**: `ScheduledAction[]`
- **约束**: 至少包含 1 个动作

```yaml
ScheduledAction:
  order: number
  type: string               # "skill", "workflow", "connector", "notify", "transform", "branch"
  ref: string?               # 引用的技能/工作流/连接器 ID
  config: object?
  input_mapping: object?
  output_mapping: object?
  condition: TriggerCondition?
  parallel: boolean?         # 是否与其他动作并行执行
```

### `conditions`

- **类型**: `ScheduledCondition[]?`（可选）

```yaml
ScheduledCondition:
  type: string               # "pre_condition", "post_condition", "invariant"
  description: string
  check: TriggerCondition
  on_fail: string            # "skip", "abort", "notify", "continue"
  evaluation_point: string   # "before_all", "before_each", "after_each", "after_all"
```

### `notifications`

- **类型**: `ScheduledNotification[]?`（可选）

```yaml
ScheduledNotification:
  trigger: string            # "on_start", "on_success", "on_failure", "on_skip", "on_timeout"
  type: string               # "email", "sms", "app", "webhook", "connector"
  target: string
  template: string?
  include_output: boolean
  include_logs: boolean
  throttle: NotificationThrottle?
```

#### NotificationThrottle

```yaml
NotificationThrottle:
  enabled: boolean
  max_notifications_per_hour: number
  cooldown_minutes: number
```

### `error_handling`

```yaml
ScheduledErrorHandling:
  max_retries: number
  retry_interval_seconds: number
  retry_backoff: string      # "fixed", "exponential", "linear"
  on_failure: string         # "abort", "skip", "notify_and_continue", "degrade"
  fallback_action: ScheduledAction?
  escalation: EscalationConfig?
  timeout_seconds: number
```

### `concurrency`

```yaml
ConcurrencyConfig:
  max_concurrent: number     # 最大并发执行数
  queue_enabled: boolean     # 是否启用队列
  queue_max_size: number?    # 队列最大长度
  skip_if_running: boolean   # 如果已有实例在运行，是否跳过
  coalesce: boolean          # 是否合并相同任务的触发
```

### `metadata`

```yaml
ScheduledTaskMetadata:
  author: string
  created_at: string         # ISO 8601
  updated_at: string         # ISO 8601
  tags: string[]
  estimated_duration_seconds: number?
  priority: string           # "low", "medium", "high", "critical"
  resource_requirements: ResourceRequirements?
```

#### ResourceRequirements

```yaml
ResourceRequirements:
  cpu_cores: number?
  memory_mb: number?
  timeout_seconds: number?
```

## 验证规则

1. `id` 必须以 `scheduled-` 开头
2. `trigger.type` 必须是预定义值之一
3. `trigger.config.cron_expression` 必须是有效的 Cron 表达式
4. `trigger.timezone` 必须是有效的 IANA 时区
5. `actions` 必须至少包含 1 个动作
6. `concurrency.max_concurrent` 必须 >= 1
7. 如果 `concurrency.skip_if_running` 为 `true`，则 `concurrency.max_concurrent` 应为 1

## Cron 表达式参考

| 表达式 | 说明 |
|--------|------|
| `0 9 * * *` | 每天 9:00 |
| `0 9 * * 1` | 每周一 9:00 |
| `0 9 1 * *` | 每月 1 日 9:00 |
| `0 */6 * * *` | 每 6 小时 |
| `*/5 * * * *` | 每 5 分钟 |

## 示例

参见 [`examples/scheduled-tasks/`](../examples/scheduled-tasks/) 目录下的最小可运行示例。

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 coalesce 并发配置 |
| 2.0.0 | 2025-12-01 | 重构为 ScheduledTask 概念 |
| 1.0.0 | 2025-06-01 | 初始版本 |
