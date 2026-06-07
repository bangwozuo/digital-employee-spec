# Legacy Term Mapping

## 概述

本文档记录数字员工生态系统中的术语演变，帮助开发者和用户理解旧术语与新术语的对应关系。所有新开发必须使用右侧的新术语。

## 术语映射表

| 旧术语（已废弃） | 新术语（必须使用） | 说明 |
|-----------------|-------------------|------|
| Agent Pack | DigitalEmployeePackage | 资产包概念统一 |
| Agent | DigitalEmployee | 单员工概念统一 |
| Plugin | BusinessConnector | 连接器概念统一 |
| 通用技能 | BusinessSkill | 业务技能概念统一 |
| Workflow | ScenarioWorkflow | 场景工作流概念统一 |
| Daily Routine | DailyTask | 每日任务概念统一 |
| Cron Job | ScheduledTask | 定时任务概念统一 |
| Manifest | PackageManifest | 清单概念统一 |
| Quality Gate | QualityReport | 质量报告概念统一 |
| 自进化 | （已移除） | 不再作为核心概念 |
| 反馈闭环 | （已移除） | 不再作为核心概念 |
| 插件市场 | 连接器市场 | 市场概念统一 |
| 技能市场 | 技能市场 | 保持不变 |
| 工作流市场 | 工作流市场 | 保持不变 |

## 废弃术语说明

### Agent Pack → DigitalEmployeePackage

`Agent Pack` 是早期版本中的概念，指一组 AI Agent 的打包分发单元。在 2.0 版本中，统一为 `DigitalEmployeePackage`，强调"数字员工"而非"Agent"的业务导向。

### Agent → DigitalEmployee

`Agent` 过于通用，容易与各种 AI Agent 框架混淆。`DigitalEmployee` 明确表达"数字化的企业员工"这一业务定位。

### Plugin → BusinessConnector

`Plugin` 暗示功能扩展，而 `BusinessConnector` 明确表达"业务系统连接器"的定位，强调与第三方业务系统的连接能力。

### 通用技能 → BusinessSkill

`通用技能` 含义模糊。`BusinessSkill` 明确表达"业务技能"，强调技能的业务场景导向。

### Workflow → ScenarioWorkflow

`Workflow` 过于通用。`ScenarioWorkflow` 强调"场景化工作流"，与具体业务场景绑定。

### 自进化（已移除）

`自进化` 在 2.0 版本中不再作为核心概念。相关能力被拆分到 `BusinessSkill` 的优化迭代和 `QualityReport` 的持续改进中。

### 反馈闭环（已移除）

`反馈闭环` 在 2.0 版本中不再作为核心概念。相关能力被整合到 `ScenarioWorkflow` 的异常处理和 `QualityReport` 的评估机制中。

## 迁移指南

### 代码迁移

在代码和配置中搜索并替换：

```bash
# 不推荐（旧术语）
agent_pack_id = "..."
agent_id = "..."
plugin_id = "..."

# 推荐（新术语）
package_id = "..."
employee_id = "..."
connector_id = "..."
```

### 文档迁移

所有新文档必须使用新术语。旧文档应在页首添加迁移提示：

```markdown
> 本文档使用旧术语。最新术语参见 [legacy-term-mapping.md](./legacy-term-mapping.md)。
```

## 兼容性策略

| 版本 | 策略 |
|------|------|
| 2.x | 新术语唯一合法，旧术语在解析层做兼容映射 |
| 3.x（计划） | 完全移除旧术语兼容层 |

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 QualityReport 映射 |
| 2.0.0 | 2025-12-01 | 大规模术语重构 |
| 1.0.0 | 2025-06-01 | 初始版本 |
