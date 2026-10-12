# Digital Employee Spec

> 一句话说明：数字员工（Digital Employee）开源生态的总规范仓库，定义 DigitalEmployeePackage、DigitalEmployee、BusinessSkill、BusinessConnector、ScenarioWorkflow、DailyTask、ScheduledTask 等核心概念的统一标准，确保所有资产跨平台兼容。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Spec Version](https://img.shields.io/badge/Spec%20Version-2.1-green)]()

---

## 你可以直接用什么

| 资源 | 说明 | 路径 |
|------|------|------|
| **规范文档** | 9份核心概念规范 | [`specs/`](./specs/) |
| **JSON Schema** | 9份验证Schema | [`schemas/`](./schemas/) |
| **分类体系** | 行业 / 岗位 / 技能 / 连接器 / 标签的合法取值 | [`taxonomy/`](./taxonomy/) |
| **最小示例** | 各概念的最小可运行示例 | [`examples/`](./examples/) |
| **规则文档** | 命名、目录、贡献、导入等规则 | [`docs/`](./docs/) |

---

## 快速开始

### 验证你的资产是否符合规范

```bash
# 安装验证工具（示例使用 Python jsonschema）
pip install jsonschema

# 验证一个 DigitalEmployeePackage 定义
jsonschema -i your-package.json schemas/package.schema.json
```

### 阅读核心规范

1. [Digital Employee Package 规范](./specs/digital-employee-package-spec.md) — 资产包总规范
2. [Digital Employee 规范](./specs/digital-employee-spec.md) — 单员工定义
3. [Business Skill 规范](./specs/business-skill-spec.md) — 业务技能
4. [Business Connector 规范](./specs/business-connector-spec.md) — 连接器
5. [Scenario Workflow 规范](./specs/scenario-workflow-spec.md) — 场景工作流

---

## 目录结构

```
digital-employee-spec/
├── README.md                                    # 本文件
├── LICENSE                                      # Apache-2.0
├── NOTICE                                       # 归属与致谢
├── CONTRIBUTING.md                              # 贡献指南
├── CODE_OF_CONDUCT.md                           # 行为准则
├── SECURITY.md                                  # 安全政策
├── SUPPORT.md                                   # 获取帮助
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── specs/                                       # 核心规范文档
│   ├── digital-employee-package-spec.md
│   ├── digital-employee-spec.md
│   ├── business-skill-spec.md
│   ├── business-connector-spec.md
│   ├── scenario-workflow-spec.md
│   ├── daily-task-spec.md
│   ├── scheduled-task-spec.md
│   ├── employee-team-template-spec.md
│   └── solution-pack-spec.md
├── schemas/                                     # JSON Schema 验证
│   ├── package.schema.json
│   ├── employee.schema.json
│   ├── skill.schema.json
│   ├── connector.schema.json
│   ├── workflow.schema.json
│   ├── daily-tasks.schema.json
│   ├── scheduled-tasks.schema.json
│   ├── quality-report.schema.json
│   └── marketplace.schema.json
├── examples/                                    # 最小示例
│   ├── package/
│   ├── employee/
│   ├── skill/
│   ├── connector/
│   ├── workflow/
│   ├── daily-tasks/
│   ├── scheduled-tasks/
│   ├── quality-report/
│   └── marketplace/
├── taxonomy/                                    # 分类体系（合法取值来源）
│   ├── industries/                              # 行业分类
│   ├── roles/                                   # 岗位定义
│   ├── skills/skill-categories.yaml             # 技能大类
│   ├── connectors/connector-categories.yaml     # 连接器平台分类
│   └── tags/tag-groups.yaml                     # 通用标签组
└── docs/                                        # 规则与指南
    ├── naming-rules.md
    ├── directory-rules.md
    ├── legacy-term-mapping.md
    ├── contribution-rules.md
    ├── license-rules.md
    └── platform-import-rules.md
```

---

## 核心概念速查

| 概念 | ID 前缀 | 说明 | 规范文档 |
|------|---------|------|---------|
| `DigitalEmployeePackage` | `package-` | 完整的数字员工资产包 | [package-spec](./specs/digital-employee-package-spec.md) |
| `DigitalEmployee` | `employee-` | 单个数字员工定义 | [employee-spec](./specs/digital-employee-spec.md) |
| `BusinessSkill` | `skill-` | 可复用业务技能 | [skill-spec](./specs/business-skill-spec.md) |
| `BusinessConnector` | `connector-` | 第三方系统连接器 | [connector-spec](./specs/business-connector-spec.md) |
| `ScenarioWorkflow` | `workflow-` | 端到端场景工作流 | [workflow-spec](./specs/scenario-workflow-spec.md) |
| `DailyTask` | `daily-` | 每日例行任务 | [daily-task-spec](./specs/daily-task-spec.md) |
| `ScheduledTask` | `scheduled-` | 定时调度任务 | [scheduled-task-spec](./specs/scheduled-task-spec.md) |
| `EmployeeTeamTemplate` | `team-` | 多员工团队模板 | [team-spec](./specs/employee-team-template-spec.md) |
| `SolutionPack` | `solution-` | 行业解决方案包 | [solution-spec](./specs/solution-pack-spec.md) |

---

## 平台入口

- **总入口**: [awesome-digital-employees-zh](https://github.com/bangwozuo/awesome-digital-employees-zh)
- **员工总目录**: [digital-employees-hub-zh](https://github.com/bangwozuo/digital-employees-hub-zh)
- **官网**: [bangwozuo.github.io](https://bangwozuo.github.io)
- **分类体系**: [`taxonomy/`](./taxonomy/)（原独立仓库 `digital-employee-taxonomy` 已并入本仓）

> 说明：早期生态的 `digital-employee-taxonomy` / `-manifest` / `-quality-gates` / `-skills-zh` / `-connectors-zh` / `-workflows-zh` / `-examples` / `-solution-packs-zh` / `-teams-zh` / `-schedules-zh` / `-marketplace-spec` / `-devkit` / `digital-employees-zh` 等仓库已归档下线，其规范内容统一收敛到本仓 [`specs/`](./specs/) + [`schemas/`](./schemas/) + [`docs/`](./docs/) + [`taxonomy/`](./taxonomy/)。

---

## 贡献方式

规范变更需要经过社区讨论和版本控制。详见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

---

## License

本仓库采用 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) 授权。
