# Solution Pack Specification

## 版本

- **Version**: 2.1.0
- **Status**: Stable
- **Last Updated**: 2026-06-06

## 概述

`SolutionPack`（解决方案包）是针对特定行业或业务场景的预配置数字员工组合。解决方案包在 `DigitalEmployeePackage` 的基础上增加了行业最佳实践、预训练知识库、标准化流程模板和合规性配置，使企业可以快速部署符合行业特性的数字员工团队。

## 核心定义

```yaml
SolutionPack:
  id: string
  name: string
  version: string
  description: string
  industry: string
  target_audience: TargetAudience
  package_base: PackageRef
  customizations: SolutionCustomization
  best_practices: BestPractice[]
  compliance: ComplianceConfig?
  onboarding: OnboardingGuide
  metadata: SolutionMetadata
```

## 字段详解

### `id`

- **类型**: `string`
- **格式**: 小写蛇形，以 `solution-` 为前缀
- **示例**: `solution-ecommerce-smb`, `solution-saas-customer-success`

### `name`

- **类型**: `string`
- **约束**: 1-50 个字符
- **示例**: `中小电商全链路解决方案`, `SaaS Customer Success Solution`

### `industry`

- **类型**: `string`
- **说明**: 引用 [digital-employee-taxonomy](../digital-employee-taxonomy) 中的行业分类
- **示例**: `ecommerce-retail`, `tech-outsourcing`, `content-marketing`

### `target_audience`

```yaml
TargetAudience:
  company_size: string       # "solo", "micro", "small", "medium", "large"
  roles: string[]            # 目标用户角色
  pain_points: string[]      # 解决的核心痛点
  use_cases: string[]        # 主要使用场景
```

### `package_base`

```yaml
PackageRef:
  package_id: string         # 基础 DigitalEmployeePackage ID
  version_range: string      # 兼容版本范围
  override_policy: string    # "strict", "loose", "custom"
```

### `customizations`

```yaml
SolutionCustomization:
  employees: EmployeeCustomization[]
  skills: SkillCustomization[]
  connectors: ConnectorCustomization[]
  workflows: WorkflowCustomization[]
  knowledge_bases: KnowledgeBaseCustomization[]
```

#### EmployeeCustomization

```yaml
EmployeeCustomization:
  employee_id: string
  overrides: object          # 覆盖基础包的员工配置
  additions: object          # 新增的配置项
  disabled_features: string[] # 禁用的功能
```

#### SkillCustomization

```yaml
SkillCustomization:
  skill_id: string
  prompt_overrides: object?  # 提示词覆盖
  parameter_defaults: object? # 参数默认值
  examples_additions: object[]? # 新增示例
```

#### ConnectorCustomization

```yaml
ConnectorCustomization:
  connector_id: string
  endpoint_overrides: object? # 端点覆盖
  auth_config_hints: object?  # 认证配置提示
  rate_limit_adjustments: object? # 速率限制调整
```

#### WorkflowCustomization

```yaml
WorkflowCustomization:
  workflow_id: string
  node_overrides: object?    # 节点配置覆盖
  trigger_overrides: object? # 触发器覆盖
  variable_defaults: object? # 变量默认值
```

#### KnowledgeBaseCustomization

```yaml
KnowledgeBaseCustomization:
  kb_id: string
  documents_add: DocumentRef[]  # 新增文档
  documents_remove: string[]      # 移除文档
  faq_add: FAQEntry[]             # 新增 FAQ
  procedures_add: Procedure[]     # 新增流程
```

### `best_practices`

- **类型**: `BestPractice[]`

```yaml
BestPractice:
  id: string
  title: string
  description: string
  applicability: string[]      # 适用的员工/技能/工作流 ID
  implementation: string     # 实施说明
  expected_outcome: string
  metrics: PracticeMetric[]
```

#### PracticeMetric

```yaml
PracticeMetric:
  name: string
  target_value: number
  unit: string
  measurement_method: string
```

### `compliance`

- **类型**: `ComplianceConfig?`（可选）

```yaml
ComplianceConfig:
  regulations: RegulationRef[]
  data_handling: DataHandlingPolicy
  audit_requirements: AuditRequirement[]
```

#### RegulationRef

```yaml
RegulationRef:
  name: string               # 法规名称，如 "GDPR", "PIPL"
  applicability: string      # 适用范围说明
  controls: ComplianceControl[]
```

#### ComplianceControl

```yaml
ComplianceControl:
  control_id: string
  description: string
  implementation: string
  verification_method: string
```

#### DataHandlingPolicy

```yaml
DataHandlingPolicy:
  retention_days: number
  encryption_required: boolean
  anonymization_rules: object?
  cross_border_transfer: boolean
  sensitive_data_types: string[]
```

#### AuditRequirement

```yaml
AuditRequirement:
  frequency: string          # "continuous", "daily", "weekly", "monthly"
  scope: string[]            # 审计范围
  log_retention_days: number
  report_recipients: string[]
```

### `onboarding`

```yaml
OnboardingGuide:
  estimated_setup_minutes: number
  prerequisites: Prerequisite[]
  setup_steps: SetupStep[]
  verification_tests: VerificationTest[]
  troubleshooting: TroubleshootingEntry[]
```

#### Prerequisite

```yaml
Prerequisite:
  item: string
  description: string
  verification_command: string? # 验证是否满足的命令/步骤
```

#### SetupStep

```yaml
SetupStep:
  order: number
  title: string
  description: string
  action: string             # 具体操作说明
  expected_result: string
  screenshot_refs: string[]?   # 参考截图路径
```

#### VerificationTest

```yaml
VerificationTest:
  name: string
  description: string
  test_script: string        # 验证脚本或步骤
  expected_output: string
  timeout_seconds: number
```

#### TroubleshootingEntry

```yaml
TroubleshootingEntry:
  symptom: string
  possible_causes: string[]
  solutions: string[]
```

### `metadata`

```yaml
SolutionMetadata:
  author: string
  created_at: string         # ISO 8601
  updated_at: string         # ISO 8601
  tags: string[]
  maturity: string           # "experimental", "beta", "stable", "enterprise"
  support_level: string      # "community", "standard", "premium"
  pricing_tier: string?      # 定价层级
```

## 验证规则

1. `id` 必须以 `solution-` 开头
2. `industry` 必须是 [digital-employee-taxonomy](../digital-employee-taxonomy) 中定义的有效行业
3. `package_base.package_id` 必须可解析
4. `customizations` 中所有引用的 ID 必须在基础包或本包中存在
5. `target_audience.company_size` 必须是预定义值之一
6. `metadata.maturity` 必须是预定义值之一

## 示例

参见 [`examples/package/`](../examples/package/) 目录下的解决方案包示例。

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 compliance.audit_requirements |
| 2.0.0 | 2025-12-01 | 重构为 SolutionPack 概念 |
| 1.0.0 | 2025-06-01 | 初始版本 |
