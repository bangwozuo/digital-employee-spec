# Digital Employee Package Specification

## 版本

- **Version**: 2.1.0
- **Status**: Stable
- **Last Updated**: 2026-06-06

## 概述

`DigitalEmployeePackage`（数字员工资产包）是数字员工生态系统的核心分发单元。一个资产包包含完整的数字员工定义、业务技能、连接器、场景工作流、任务调度配置以及质量报告，可被任何兼容平台直接导入并运行。

## 核心定义

```yaml
DigitalEmployeePackage:
  id: string           # 全局唯一标识，小写蛇形，如 ecommerce-customer-service-employee
  name: string         # 人类可读的名称
  version: string      # 语义化版本，如 1.2.3
  description: string  # 一句话描述（30字以内）
  author: Author
  license: string      # SPDX License Identifier
  manifest: PackageManifest
  employees: DigitalEmployee[]
  skills: BusinessSkill[]
  connectors: BusinessConnector[]
  workflows: ScenarioWorkflow[]
  daily_tasks: DailyTask[]
  scheduled_tasks: ScheduledTask[]
  quality_report: QualityReport
```

## 字段详解

### `id`

- **类型**: `string`
- **格式**: 小写蛇形（snake_case），仅含 `a-z`, `0-9`, `-`, `_`
- **唯一性**: 全局唯一，跨仓库不可重复
- **示例**: `ecommerce-customer-service-employee`, `content-repurposing-employee`

### `name`

- **类型**: `string`
- **约束**: 1-50 个字符，支持中文
- **示例**: `电商客服员工`, `Content Repurposing Employee`

### `version`

- **类型**: `string`
- **格式**: [语义化版本 2.0.0](https://semver.org/)
- **示例**: `1.0.0`, `2.1.0-beta.1`

### `description`

- **类型**: `string`
- **约束**: 不超过 100 个字符
- **用途**: 在列表页和搜索结果中展示

### `author`

```yaml
Author:
  name: string
  email: string?      # 可选
  url: string?        # 可选，个人或组织主页
  organization: string? # 可选
```

### `license`

- **类型**: `string`
- **格式**: [SPDX License Identifier](https://spdx.org/licenses/)
- **推荐值**: `Apache-2.0`, `CC-BY-4.0`, `MIT`

### `manifest`

详见 [PackageManifest 定义](#packagemanifest)。

### `employees`

- **类型**: `DigitalEmployee[]`
- **约束**: 至少包含 1 个 `DigitalEmployee`
- **引用**: 每个元素必须符合 [digital-employee-spec.md](./digital-employee-spec.md)

### `skills`

- **类型**: `BusinessSkill[]`
- **约束**: 可选，但推荐至少包含 1 个
- **引用**: 每个元素必须符合 [business-skill-spec.md](./business-skill-spec.md)

### `connectors`

- **类型**: `BusinessConnector[]`
- **约束**: 可选
- **引用**: 每个元素必须符合 [business-connector-spec.md](./business-connector-spec.md)

### `workflows`

- **类型**: `ScenarioWorkflow[]`
- **约束**: 可选，但推荐至少包含 1 个核心工作流
- **引用**: 每个元素必须符合 [scenario-workflow-spec.md](./scenario-workflow-spec.md)

### `daily_tasks`

- **类型**: `DailyTask[]`
- **约束**: 可选
- **引用**: 每个元素必须符合 [daily-task-spec.md](./daily-task-spec.md)

### `scheduled_tasks`

- **类型**: `ScheduledTask[]`
- **约束**: 可选
- **引用**: 每个元素必须符合 [scheduled-task-spec.md](./scheduled-task-spec.md)

### `quality_report`

- **类型**: `QualityReport`
- **约束**: 必须包含
- **引用**: 必须符合 [quality-report 定义](#qualityreport)

## PackageManifest

```yaml
PackageManifest:
  format_version: string     # 本规范版本，如 "2.1.0"
  created_at: string         # ISO 8601 时间戳
  updated_at: string         # ISO 8601 时间戳
  platform_compatibility: PlatformCompatibility[]
  dependencies: Dependency[]
  tags: string[]
  categories: string[]       # 引用 digital-employee-taxonomy 分类 ID
  entry_points: EntryPoint[]
```

### PlatformCompatibility

```yaml
PlatformCompatibility:
  platform: string           # 平台标识，如 "hermes-agent", "langgraph"
  min_version: string        # 最低兼容版本
  max_version: string?       # 最高兼容版本（可选）
  tested: boolean            # 是否经过测试
```

### Dependency

```yaml
Dependency:
  id: string                 # 依赖资产包 ID
  version_range: string      # 版本范围，如 ">=1.0.0 <2.0.0"
  optional: boolean          # 是否为可选依赖
```

### EntryPoint

```yaml
EntryPoint:
  type: string               # "employee", "workflow", "skill", "connector"
  ref: string                # 引用 ID
  description: string        # 入口点描述
```

## QualityReport

```yaml
QualityReport:
  overall_score: number      # 0-100 综合评分
  test_coverage: number      # 测试覆盖率百分比
  documentation_score: number # 文档完整度 0-100
  security_scan: SecurityScan
  performance_baseline: PerformanceBaseline
  last_evaluated_at: string  # ISO 8601 时间戳
```

### SecurityScan

```yaml
SecurityScan:
  status: string             # "passed", "warning", "failed"
  issues: SecurityIssue[]
  scanner_version: string
```

### SecurityIssue

```yaml
SecurityIssue:
  severity: string           # "critical", "high", "medium", "low", "info"
  description: string
  location: string           # 问题所在文件/路径
  remediation: string?       # 修复建议
```

### PerformanceBaseline

```yaml
PerformanceBaseline:
  avg_response_time_ms: number
  p95_response_time_ms: number
  throughput_rps: number
  memory_usage_mb: number
  tested_at: string
```

## 文件结构

一个标准的 `DigitalEmployeePackage` 在文件系统中应如下组织：

```
<package-id>/
├── package.json              # 本规范定义的完整包定义
├── README.md                 # 人类可读的说明文档
├── LICENSE                   # 许可证文件
├── NOTICE                    # 归属与致谢
├── manifest.json             # PackageManifest（可与 package.json 合并）
├── employees/
│   └── <employee-id>.json
├── skills/
│   └── <skill-id>.json
├── connectors/
│   └── <connector-id>.json
├── workflows/
│   └── <workflow-id>.json
├── tasks/
│   ├── daily/
│   │   └── <task-id>.json
│   └── scheduled/
│   │   └── <task-id>.json
├── quality-report.json
└── tests/                    # 测试用例（可选但推荐）
    └── ...
```

## 验证规则

1. `id` 必须全局唯一
2. `version` 必须符合语义化版本
3. `employees` 数组长度 >= 1
4. `manifest.format_version` 必须与本规范版本兼容
5. `quality_report.overall_score` 必须在 0-100 范围内
6. 所有引用的 `categories` 必须存在于 [digital-employee-taxonomy](../digital-employee-taxonomy) 中
7. 所有内部引用（如 `EntryPoint.ref`）必须指向本包内存在的元素

## 示例

参见 [`examples/package/`](../examples/package/) 目录下的最小可运行示例。

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 PerformanceBaseline 内存指标 |
| 2.0.0 | 2025-12-01 | 重构为 DigitalEmployeePackage 概念 |
| 1.0.0 | 2025-06-01 | 初始版本 |
