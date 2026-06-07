# Platform Import Rules

## 概述

本文档定义数字员工资产包导入第三方平台的规则和标准流程。所有兼容平台必须支持此规范定义的导入格式。

## 导入格式

### 标准导入包

数字员工资产包必须以以下格式之一提供：

1. **Git 仓库** — 标准 Git 仓库，包含完整资产包目录结构
2. **ZIP 归档** — 包含资产包目录结构的 ZIP 文件
3. **JSON 单文件** — 包含完整 `DigitalEmployeePackage` 定义的 JSON 文件

### 导入入口点

平台必须识别以下入口点：

| 入口点 | 文件 | 说明 |
|--------|------|------|
| 包定义 | `package.json` | 主定义文件 |
| 清单 | `manifest.json` | 兼容性信息 |
| 说明 | `README.md` | 人类可读文档 |
| 质量 | `quality-report.json` | 质量报告 |

## 导入流程

```
1. 获取资产包（Git Clone / 下载 ZIP / 上传 JSON）
2. 验证 package.json 存在且语法有效
3. 使用对应 Schema 验证结构
4. 检查平台兼容性（manifest.platform_compatibility）
5. 解析依赖并检查可用性
6. 导入员工、技能、连接器、工作流、任务
7. 验证所有内部引用可解析
8. 生成导入报告
```

## 平台兼容性声明

资产包必须在 `manifest.platform_compatibility` 中声明兼容的平台：

```json
{
  "platform_compatibility": [
    {
      "platform": "hermes-agent",
      "min_version": "2.0.0",
      "max_version": "3.0.0",
      "tested": true
    }
  ]
}
```

### 平台标识符

| 平台 | 标识符 | 说明 |
|------|--------|------|
| Hermes Agent | `hermes-agent` | 数字员工平台 |
| LangGraph | `langgraph` | LangChain 工作流框架 |
| Dify | `dify` | Dify AI 应用平台 |
| Coze | `coze` | 扣子 AI 应用平台 |
| FastGPT | `fastgpt` | FastGPT 知识库平台 |

## 依赖解析

### 内部依赖

资产包内的引用（如员工引用技能）必须在导入时验证：

- 所有 `ref` 字段必须指向包内存在的元素
- 版本要求必须满足

### 外部依赖

资产包引用的外部依赖（如外部技能包）必须：

- 在 `manifest.dependencies` 中声明
- 平台必须提供依赖安装机制或提示用户手动安装

## 配置迁移

### 连接器配置

连接器通常需要平台特定的配置（API Key、端点等）：

- 平台必须提示用户配置必需的连接器参数
- 配置必须安全存储（加密或环境变量）
- 不得在日志中输出敏感配置

### 模型配置

员工使用的 LLM 模型可能需要映射：

- 平台应提供模型映射表
- 不支持的模型应提示替代方案

## 导入报告

导入完成后，平台应生成导入报告：

```json
{
  "import_status": "success|partial|failed",
  "imported": {
    "employees": ["employee-id-1"],
    "skills": ["skill-id-1"],
    "connectors": ["connector-id-1"],
    "workflows": ["workflow-id-1"],
    "daily_tasks": ["daily-id-1"],
    "scheduled_tasks": ["scheduled-id-1"]
  },
  "skipped": [],
  "failed": [],
  "warnings": [],
  "requires_configuration": ["connector-taobao-open"]
}
```

## 安全要求

1. 导入前必须扫描恶意代码
2. 不得自动执行导入包中的代码
3. 敏感配置必须用户手动输入
4. 导入日志必须记录但脱敏

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 Coze 平台标识符 |
| 2.0.0 | 2025-12-01 | 重构为 DigitalEmployeePackage 导入规则 |
| 1.0.0 | 2025-06-01 | 初始版本 |
