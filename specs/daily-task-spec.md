# Daily Task Specification

## 版本

- **Version**: 2.1.0
- **Status**: Stable
- **Last Updated**: 2026-06-06

## 概述

`DailyTask`（每日任务）定义了数字员工每天需要执行的例行任务。与 `ScheduledTask` 不同，DailyTask 强调"每日"这一时间粒度，通常用于日报生成、数据汇总、例行检查等场景。DailyTask 可以配置执行时间窗口、依赖条件和失败重试策略。

## 核心定义

```yaml
DailyTask:
  id: string
  name: string
  version: string
  description: string
  schedule: DailySchedule
  actions: DailyAction[]
  conditions: DailyCondition[]?
  notifications: DailyNotification[]?
  error_handling: DailyErrorHandling
  metadata: DailyTaskMetadata
```

## 字段详解

### `id`

- **类型**: `string`
- **格式**: 小写蛇形，以 `daily-` 为前缀
- **示例**: `daily-sales-report`, `daily-customer-followup`

### `name`

- **类型**: `string`
- **约束**: 1-50 个字符
- **示例**: `每日销售报表`, `Daily Customer Follow-up`

### `schedule`

```yaml
DailySchedule:
  time: string               # HH:MM 格式，如 "09:00"
  timezone: string           # IANA 时区，如 "Asia/Shanghai"
  workdays_only: boolean     # 是否仅工作日执行
  holidays: HolidayConfig?
  retry_window_minutes: number # 失败后重试窗口（分钟）
```

#### HolidayConfig

```yaml
HolidayConfig:
  skip_holidays: boolean     # 是否跳过节假日
  holiday_calendar: string?    # 节假日日历来源
  custom_holidays: string[]?   # 自定义节假日日期（YYYY-MM-DD）
  custom_workdays: string[]?   # 自定义补班日期（YYYY-MM-DD）
```

### `actions`

- **类型**: `DailyAction[]`
- **约束**: 至少包含 1 个动作

```yaml
DailyAction:
  order: number              # 执行顺序
  type: string               # "skill", "workflow", "connector", "notify", "transform"
  ref: string?               # 引用的技能/工作流/连接器 ID
  config: object?            # 动作特定配置
  input_mapping: object?     # 输入数据映射
  output_mapping: object?    # 输出数据映射
  condition: TriggerCondition? # 执行条件
```

### `conditions`

- **类型**: `DailyCondition[]?`（可选）

```yaml
DailyCondition:
  type: string               # "pre_condition", "post_condition"
  description: string
  check: TriggerCondition
  on_fail: string            # "skip", "abort", "notify"
```

### `notifications`

- **类型**: `DailyNotification[]?`（可选）

```yaml
DailyNotification:
  trigger: string            # "on_start", "on_success", "on_failure", "on_skip"
  type: string               # "email", "sms", "app", "webhook", "connector"
  target: string             # 通知目标
  template: string?          # 通知模板
  include_output: boolean    # 是否包含任务输出
```

### `error_handling`

```yaml
DailyErrorHandling:
  max_retries: number
  retry_interval_minutes: number
  on_failure: string         # "abort", "skip", "notify_and_continue"
  fallback_action: DailyAction?
  escalation: EscalationConfig?
```

#### EscalationConfig

```yaml
EscalationConfig:
  enabled: boolean
  after_failures: number
  notify_targets: string[]
  message: string?
```

### `metadata`

```yaml
DailyTaskMetadata:
  author: string
  created_at: string         # ISO 8601
  updated_at: string         # ISO 8601
  tags: string[]
  estimated_duration_minutes: number?
  priority: string           # "low", "medium", "high", "critical"
```

## 验证规则

1. `id` 必须以 `daily-` 开头
2. `schedule.time` 必须符合 `HH:MM` 格式
3. `schedule.timezone` 必须是有效的 IANA 时区
4. `actions` 必须至少包含 1 个动作
5. `actions` 中的 `order` 必须唯一且连续
6. 所有引用的 `ref` 必须可解析
7. `metadata.priority` 必须是预定义值之一

## 与 ScheduledTask 的区别

| 特性 | DailyTask | ScheduledTask |
|------|-----------|---------------|
| 时间粒度 | 每日固定时间 | 任意 Cron 表达式 |
| 节假日处理 | 内置工作日/节假日支持 | 需自行配置 |
| 适用场景 | 日报、日检、日汇总 | 任意定时任务 |
| 复杂度 | 简化配置 | 完整 Cron 支持 |

## 示例

参见 [`examples/daily-tasks/`](../examples/daily-tasks/) 目录下的最小可运行示例。

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 custom_workdays 支持 |
| 2.0.0 | 2025-12-01 | 重构为 DailyTask 概念 |
| 1.0.0 | 2025-06-01 | 初始版本 |
