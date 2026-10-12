# 分类体系（Taxonomy）

> 本目录定义数字员工生态中所有 `category`、`industry`、`role`、`tag` 的**合法取值**，是 [specs/](../specs/) 与 [schemas/](../schemas/) 中相关字段的取值依据。

## 为什么在这里

分类体系原为独立仓库 `digital-employee-taxonomy`。规范合并后，该仓库已归档下线，其内容**完整并入本仓 `taxonomy/` 目录**，使规范自洽：所有 "引用分类体系" 的字段在同一个仓库内即可解析。

## 目录结构

```
taxonomy/
├── README.md                           # 本文件
├── industries/                         # 行业分类（20 个）
│   └── <industry-id>.yaml
├── roles/                              # 岗位定义（15 个）
│   └── <role-id>.yaml
├── skills/                             # 技能分类
│   └── skill-categories.yaml
├── connectors/                         # 连接器平台分类
│   └── connector-categories.yaml
└── tags/                               # 通用标签组
    └── tag-groups.yaml
```

## 各目录用途

| 目录 | 对应字段 | 说明 |
|------|---------|------|
| `industries/` | `SolutionPack.industry`、`DigitalEmployee.target_industries` | 行业分类，如 `ecommerce-retail`（电商零售）、`local-life`（本地生活）、`one-person-company`（一人公司） |
| `roles/` | `DigitalEmployee.role` | 岗位定义，如 `ecommerce-operations`、`content-strategist` |
| `skills/skill-categories.yaml` | `BusinessSkill.category` | 技能大类，如 `customer-interaction`、`content-production`、`data-processing` |
| `connectors/connector-categories.yaml` | `BusinessConnector.category` | 连接器平台分类 |
| `tags/tag-groups.yaml` | `metadata.tags` | 通用标签组：商业模式、企业阶段、技术栈、部署方式、语言、复杂度、定价、集成能力 |

## 使用方式

在资产定义中引用分类 ID（而非中文名）：

```yaml
# DigitalEmployee 示例
role: ecommerce-operations
target_industries:
  - ecommerce-retail
  - local-life

# BusinessSkill 示例
category: customer-interaction
```

新增分类需提交 PR，遵循 [docs/naming-rules.md](../docs/naming-rules.md) 的命名规则（小写、连字符分隔）。

## 文件格式

单个分类文件示例（`industries/ecommerce-retail.yaml`）：

```yaml
id: ecommerce-retail
name: 电商零售
description: 电商平台运营、店铺管理、商品上架、订单处理、物流跟踪
parent: null          # 支持层级分类，顶层为 null
level: 1
order: 8
tags: [...]
related_industries: [...]
common_roles: [...]
common_skills: [...]
```

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.2.0 | 2026-10-12 | 由独立仓库 `digital-employee-taxonomy` 并入本仓 `taxonomy/` |
| 2.1.0 | 2026-06-06 | 增加 tags 标签组 |
| 1.0.0 | 2025-06-01 | 初始版本（独立仓库） |
