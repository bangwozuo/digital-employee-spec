# Directory Rules

## 概述

本文档定义数字员工资产包和仓库的标准目录结构。所有数字员工资产必须遵循此结构以确保跨平台兼容性和可发现性。

## 标准资产包目录结构

```
<package-id>/                          # 资产包根目录（与 package ID 同名）
├── package.json                       # 资产包主定义文件
├── README.md                          # 人类可读的说明文档
├── LICENSE                            # 许可证文件
├── NOTICE                             # 归属与致谢
├── manifest.json                      # PackageManifest（可与 package.json 合并）
├── employees/                         # 数字员工定义
│   └── <employee-id>.json
├── skills/                            # 业务技能定义
│   └── <skill-id>.json
├── connectors/                        # 连接器定义
│   └── <connector-id>.json
├── workflows/                         # 场景工作流定义
│   └── <workflow-id>.json
├── tasks/                             # 任务配置
│   ├── daily/                         # 每日任务
│   │   └── <task-id>.json
│   └── scheduled/                     # 定时任务
│   │   └── <task-id>.json
├── knowledge/                         # 知识库文件
│   ├── documents/                     # 文档
│   ├── faq/                           # FAQ
│   └── procedures/                    # 流程
├── quality-report.json                # 质量报告
├── tests/                             # 测试用例
│   ├── unit/                          # 单元测试
│   ├── integration/                   # 集成测试
│   └── e2e/                           # 端到端测试
├── docs/                              # 补充文档
│   ├── setup-guide.md                 # 安装指南
│   ├── usage-guide.md                 # 使用指南
│   └── troubleshooting.md           # 故障排除
└── assets/                            # 静态资源
    ├── icons/                         # 图标
    └── screenshots/                   # 截图
```

## 规范仓库目录结构

```
digital-employee-spec/
├── README.md
├── LICENSE
├── NOTICE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── SUPPORT.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── specs/                             # 核心规范文档
│   ├── digital-employee-package-spec.md
│   ├── digital-employee-spec.md
│   ├── business-skill-spec.md
│   ├── business-connector-spec.md
│   ├── scenario-workflow-spec.md
│   ├── daily-task-spec.md
│   ├── scheduled-task-spec.md
│   ├── employee-team-template-spec.md
│   └── solution-pack-spec.md
├── schemas/                           # JSON Schema 验证
│   ├── package.schema.json
│   ├── employee.schema.json
│   ├── skill.schema.json
│   ├── connector.schema.json
│   ├── workflow.schema.json
│   ├── daily-tasks.schema.json
│   ├── scheduled-tasks.schema.json
│   ├── quality-report.schema.json
│   └── marketplace.schema.json
├── examples/                          # 最小示例
│   ├── package/
│   ├── employee/
│   ├── skill/
│   ├── connector/
│   ├── workflow/
│   ├── daily-tasks/
│   ├── scheduled-tasks/
│   ├── quality-report/
│   └── marketplace/
└── docs/                              # 规则与指南
    ├── naming-rules.md
    ├── directory-rules.md
    ├── legacy-term-mapping.md
    ├── contribution-rules.md
    ├── license-rules.md
    └── platform-import-rules.md
```

## 分类仓库目录结构

```
digital-employee-taxonomy/
├── README.md
├── LICENSE
├── NOTICE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── SUPPORT.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── industries/                        # 行业分类
│   └── <industry-id>.yaml
├── roles/                             # 岗位定义
│   └── <role-id>.yaml
├── skills/                            # 技能分类
│   └── <skill-category-id>.yaml
├── connectors/                        # 连接器平台分类
│   └── <connector-category-id>.yaml
└── tags/                              # 通用标签
    └── <tag-group-id>.yaml
```

## 目录命名规则

1. 所有目录名使用小写，连字符分隔
2. 不使用中文目录名
3. 不使用大写字母
4. 不使用空格
5. 目录名不超过 30 个字符

## 文件放置规则

1. 每个概念定义一个独立的 JSON/YAML 文件
2. 文件名与概念 ID 一致（不含前缀）
3. 示例文件以 `.example.json` 或 `.example.yaml` 结尾
4. 测试文件以 `.test.json` 或 `.spec.json` 结尾

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 assets/ 目录 |
| 2.0.0 | 2025-12-01 | 重构为 DigitalEmployee 概念目录 |
| 1.0.0 | 2025-06-01 | 初始版本 |
