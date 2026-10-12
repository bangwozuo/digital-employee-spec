# License Rules

## 概述

本文档定义数字员工生态系统中各仓库和资产的许可证选择规则。

## 仓库许可证矩阵

| 仓库 | 推荐许可证 | 说明 |
|------|-----------|------|
| digital-employee-spec | Apache-2.0 | 规范文档 + 分类体系（`taxonomy/`），专利保护 |
| awesome-digital-employees-zh | CC-BY-4.0 | 精选目录，知识共享 |
| digital-employees-hub-zh | CC-BY-4.0 | 员工总目录与演示视频索引，知识共享 |
| bangwozuo.github.io | CC-BY-4.0 | 生态官网，知识共享 |
| 数字员工资产包仓（25 个 · `<role>-zh`） | Apache-2.0 / MIT | 业务技能与场景工作流代码，宽松许可 |

> 早期生态的 `digital-employee-taxonomy` / `-manifest` / `-quality-gates` / `-skills-zh` / `-connectors-zh` / `-workflows-zh` / `-examples` / `-solution-packs-zh` / `-teams-zh` / `-schedules-zh` / `-marketplace-spec` / `-devkit` / `digital-employees-zh` 等仓库已归档下线，其中仍具规范效力的内容（分类体系、清单、质量门禁、市场规范等）已并入 `digital-employee-spec`，按本行 Apache-2.0 执行。

## 资产包许可证规则

### 代码为主的资产包

- **推荐**：Apache-2.0 或 MIT
- **理由**：保护贡献者专利授权，同时保持商业友好

### 文档/配置为主的资产包

- **推荐**：CC-BY-4.0
- **理由**：知识共享，促进传播和改编

### 混合资产包

- **推荐**：Apache-2.0（覆盖全部）
- **替代**：代码部分 Apache-2.0 + 文档部分 CC-BY-4.0（需明确标注）

## 许可证文件要求

每个仓库/资产包必须包含：

1. **LICENSE** — 主许可证全文
2. **NOTICE** — 归属与致谢（如使用 Apache-2.0）
3. 代码文件头（推荐）：

```python
# Copyright 2024-2026 [Author Name]
# Licensed under the Apache License, Version 2.0
```

## 第三方依赖许可证

- 必须记录所有第三方依赖及其许可证
- 禁止依赖 GPL/AGPL 等强 copyleft 许可证（除非资产本身采用兼容许可证）
- 推荐依赖：MIT, Apache-2.0, BSD, CC0

## 许可证兼容性

```
Apache-2.0  ← 兼容 →  MIT
Apache-2.0  ← 兼容 →  BSD
MIT         ← 兼容 →  BSD
CC-BY-4.0   ← 不兼容代码许可证 →  Apache-2.0（需分别授权）
```

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.2.0 | 2026-10-12 | 仓库矩阵收敛为当前生态 4 类仓库；分类体系并入 spec 仓 |
| 2.1.0 | 2026-06-06 | 增加 solution-packs 许可证建议 |
| 2.0.0 | 2025-12-01 | 重构为 DigitalEmployee 概念许可证规则 |
| 1.0.0 | 2025-06-01 | 初始版本 |
