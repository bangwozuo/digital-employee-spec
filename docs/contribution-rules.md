# Contribution Rules

## 概述

本文档定义向数字员工规范仓库（digital-employee-spec）贡献的详细规则。所有贡献者必须遵守这些规则以确保规范的质量和一致性。

## 贡献类型与流程

### 类型 1：文档修正（拼写、格式、链接）

- **流程**：直接提交 PR
- **审核**：1 名维护者快速审核
- **合并**：通过 CI 检查后即可合并

### 类型 2：示例补充/改进

- **流程**：直接提交 PR
- **审核**：1 名维护者审核
- **要求**：示例必须通过对应 Schema 验证

### 类型 3：规范修订

- **流程**：必须先提交 Issue 讨论
- **讨论期**：至少 7 天
- **审核**：2 名维护者批准
- **要求**：更新所有相关 Schema 和示例

### 类型 4：新增规范

- **流程**：RFC 流程
  1. 提交 RFC Issue（使用 `rfc` 标签）
  2. 社区讨论（至少 14 天）
  3. 维护者投票（至少 2/3 多数）
  4. 进入实现阶段
  5. 提交 PR
  6. 最终审核

## 提交规范

### Commit Message

```
<type>: <scope> - <subject>

<body>

<footer>
```

#### Type

| 类型 | 说明 |
|------|------|
| `spec` | 规范文档变更 |
| `schema` | JSON Schema 变更 |
| `docs` | 规则/指南文档变更 |
| `example` | 示例变更 |
| `fix` | 错误修复 |
| `chore` | 构建/工具变更 |

#### Scope

使用概念名称：`package`, `employee`, `skill`, `connector`, `workflow`, `daily-task`, `scheduled-task`, `team`, `solution`, `quality`, `marketplace`

#### 示例

```
spec: employee - 增加 multi_turn_enabled 配置项

在 DigitalEmployee 的 config 中增加 multi_turn_enabled 布尔字段，
用于控制是否启用多轮对话记忆。

Closes #123
```

## PR 规范

### PR 标题

```
[<type>] <scope>: <description>
```

示例：`[spec] employee: 增加 multi_turn_enabled 配置项`

### PR 描述模板

必须使用仓库提供的 PR 模板，包含：
- 变更描述
- 关联 Issue
- 兼容性影响评估
- 检查清单

## 审核标准

### 规范变更审核清单

- [ ] 变更经过 Issue 讨论
- [ ] 向后兼容性已评估
- [ ] 所有相关 Schema 已更新
- [ ] 示例已更新并通过验证
- [ ] 文档已更新
- [ ] 版本号已更新（如需要）
- [ ] 变更日志已更新

### Schema 变更审核清单

- [ ] Schema 语法有效（通过 JSON Schema 验证器）
- [ ] 与现有示例兼容
- [ ] 未引入破坏性变更（或已标注 MAJOR 版本）
- [ ] 字段描述完整

## 版本控制

规范遵循语义化版本：

- `MAJOR` — 不兼容的规范变更（需 RFC）
- `MINOR` — 向后兼容的功能添加（需讨论）
- `PATCH` — 文档修正、示例更新（直接 PR）

## 行为准则

所有贡献者必须遵守 [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md)。

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 RFC 流程详细步骤 |
| 2.0.0 | 2025-12-01 | 重构为 DigitalEmployee 概念贡献规则 |
| 1.0.0 | 2025-06-01 | 初始版本 |
