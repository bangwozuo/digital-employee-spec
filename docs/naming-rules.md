# Naming Rules

## 概述

本文档定义数字员工生态系统中所有标识符、文件名、目录名和引用的命名规范。严格遵守这些规则确保跨仓库、跨平台的一致性和可解析性。

## 通用规则

### 字符集

- 只允许使用：小写字母 `a-z`、数字 `0-9`、连字符 `-`、下划线 `_`
- 不允许使用：大写字母、空格、中文、特殊符号

### 长度限制

| 类型 | 最大长度 | 示例 |
|------|---------|------|
| 文件/目录名 | 50 字符 | `ecommerce-customer-service` |
| ID | 64 字符 | `employee-ecommerce-customer-service` |
| 标签 | 30 字符 | `content-marketing` |

## ID 命名规范

### 前缀规则

所有核心概念 ID 必须使用以下前缀：

| 概念 | 前缀 | 示例 |
|------|------|------|
| DigitalEmployeePackage | （无前缀，直接 snake_case） | `ecommerce-customer-service-employee` |
| DigitalEmployee | `employee-` | `employee-ecommerce-customer-service` |
| BusinessSkill | `skill-` | `skill-product-recommendation` |
| BusinessConnector | `connector-` | `connector-taobao-open` |
| ScenarioWorkflow | `workflow-` | `workflow-order-fulfillment` |
| DailyTask | `daily-` | `daily-sales-report` |
| ScheduledTask | `scheduled-` | `scheduled-weekly-report` |
| EmployeeTeamTemplate | `team-` | `team-ecommerce-operation` |
| SolutionPack | `solution-` | `solution-ecommerce-smb` |
| PackageManifest | `manifest-` | `manifest-v2-1-0` |
| QualityReport | `quality-` | `quality-2026-06-06` |

### 复合命名

当需要表达层级关系时，使用连字符 `-` 连接：

```
<domain>-<subdomain>-<entity>
```

示例：
- `ecommerce-customer-service-employee`（电商-客服-员工）
- `skill-product-recommendation`（技能-商品-推荐）
- `connector-taobao-open-api`（连接器-淘宝-开放-API）

## 文件命名

### Markdown 文件

- 使用小写，连字符分隔
- 扩展名：`.md`
- 示例：`digital-employee-spec.md`, `business-skill-spec.md`

### JSON 文件

- 使用小写，连字符分隔
- 扩展名：`.json`
- Schema 文件以 `.schema.json` 结尾
- 示例：`package.schema.json`, `employee.schema.json`

### YAML 文件

- 使用小写，连字符分隔
- 扩展名：`.yaml` 或 `.yml`（推荐 `.yaml`）
- 示例：`one-person-company.yaml`

## 目录命名

- 全部小写
- 使用连字符分隔
- 不使用中文路径
- 示例：`digital-employee-spec/`, `business-connectors/`, `scenario-workflows/`

## 版本号

遵循 [语义化版本 2.0.0](https://semver.org/)：

```
MAJOR.MINOR.PATCH[-prerelease][+build]
```

- `MAJOR`：不兼容的 API 变更
- `MINOR`：向后兼容的功能添加
- `PATCH`：向后兼容的问题修复

## 禁止的命名

以下命名方式被明确禁止：

- 中文路径或文件名
- 大写字母（README.md、LICENSE 等标准文件除外）
- 空格
- 下划线开头的隐藏文件（`.env` 等标准文件除外）
- 保留字：`con`, `prn`, `aux`, `nul`（Windows 兼容）

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 QualityReport 前缀 |
| 2.0.0 | 2025-12-01 | 统一为 DigitalEmployee 概念前缀 |
| 1.0.0 | 2025-06-01 | 初始版本 |
