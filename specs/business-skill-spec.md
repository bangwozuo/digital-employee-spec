# Business Skill Specification

## 版本

- **Version**: 2.1.0
- **Status**: Stable
- **Last Updated**: 2026-06-06

## 概述

`BusinessSkill`（业务技能）是可复用的业务能力模块，定义了数字员工在特定业务场景下执行任务的逻辑、输入输出格式、依赖资源和验证规则。技能是数字员工能力组合的基本单元，可在不同员工和资产包之间共享。

## 核心定义

```yaml
BusinessSkill:
  id: string
  name: string
  version: string
  description: string
  category: string
  input_schema: JSONSchema
  output_schema: JSONSchema
  execution: Execution
  dependencies: SkillDependency[]
  examples: SkillExample[]
  tests: SkillTest[]
  metadata: SkillMetadata
```

## 字段详解

### `id`

- **类型**: `string`
- **格式**: 小写蛇形，以 `skill-` 为前缀
- **示例**: `skill-product-recommendation`, `skill-meeting-minutes-extraction`

### `name`

- **类型**: `string`
- **约束**: 1-50 个字符
- **示例**: `商品推荐`, `Meeting Minutes Extraction`

### `category`

- **类型**: `string`
- **说明**: 引用 [digital-employee-taxonomy](../digital-employee-taxonomy) 中的技能分类
- **示例**: `ecommerce-retail`, `automation-office`, `customer-service`

### `input_schema`

- **类型**: `JSONSchema` (JSON Schema Draft 2020-12)
- **说明**: 定义技能接受的输入数据结构
- **示例**:

```json
{
  "type": "object",
  "properties": {
    "customer_id": { "type": "string" },
    "query": { "type": "string" },
    "context": { "type": "object" }
  },
  "required": ["query"]
}
```

### `output_schema`

- **类型**: `JSONSchema` (JSON Schema Draft 2020-12)
- **说明**: 定义技能返回的输出数据结构
- **示例**:

```json
{
  "type": "object",
  "properties": {
    "recommendations": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "product_id": { "type": "string" },
          "product_name": { "type": "string" },
          "confidence": { "type": "number", "minimum": 0, "maximum": 1 }
        }
      }
    },
    "reasoning": { "type": "string" }
  },
  "required": ["recommendations"]
}
```

### `execution`

```yaml
Execution:
  type: string               # "llm-prompt", "code", "workflow", "composite"
  runtime: string            # "python", "javascript", "prompt-only"
  code: string?              # 代码内容（如 type 为 code）
  prompt_template: string?   # 提示词模板（如 type 为 llm-prompt）
  workflow_ref: string?      # 引用的工作流（如 type 为 workflow）
  timeout_seconds: number
  max_retries: number
```

#### Execution Type

| 类型 | 说明 |
|------|------|
| `llm-prompt` | 基于大语言模型提示词的执行 |
| `code` | 代码逻辑执行 |
| `workflow` | 引用预定义工作流 |
| `composite` | 组合多种执行方式 |

### `dependencies`

- **类型**: `SkillDependency[]`

```yaml
SkillDependency:
  id: string                 # 依赖的技能或连接器 ID
  type: string               # "skill", "connector", "model"
  version_range: string?
  optional: boolean
```

### `examples`

- **类型**: `SkillExample[]`

```yaml
SkillExample:
  name: string
  input: object              # 符合 input_schema 的示例输入
  output: object             # 符合 output_schema 的示例输出
  description: string?
```

### `tests`

- **类型**: `SkillTest[]`

```yaml
SkillTest:
  name: string
  input: object
  expected_output: object?
  assertions: TestAssertion[]
```

#### TestAssertion

```yaml
TestAssertion:
  path: string               # JSONPath 表达式
  operator: string           # "equals", "contains", "exists", "type", "regex"
  expected: any
  description: string?
```

### `metadata`

```yaml
SkillMetadata:
  author: string
  created_at: string         # ISO 8601
  updated_at: string         # ISO 8601
  tags: string[]
  complexity: string         # "simple", "moderate", "complex"
  avg_execution_time_ms: number?
  documentation_url: string?
```

## 验证规则

1. `id` 必须以 `skill-` 开头
2. `input_schema` 和 `output_schema` 必须是有效的 JSON Schema
3. `execution.type` 必须是预定义值之一
4. `examples` 必须至少包含 1 个示例
5. `tests` 必须至少包含 1 个测试用例
6. 所有 `examples` 和 `tests` 的输入必须符合 `input_schema`
7. 引用的依赖 ID 必须可解析

## 示例

参见 [`examples/skill/`](../examples/skill/) 目录下的最小可运行示例。

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 composite 执行类型 |
| 2.0.0 | 2025-12-01 | 重构为 BusinessSkill 概念 |
| 1.0.0 | 2025-06-01 | 初始版本 |
