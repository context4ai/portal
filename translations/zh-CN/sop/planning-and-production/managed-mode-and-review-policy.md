---
title: 全托管模式
description: 让 Agent 独立完成一个任务：这会改变什么、哪些地方仍会停下等人决定、如何委托单个任务的审核，以及每个策略开关及其默认值。
translation:
  locale: zh-CN
  artifact_ref: 3310f7ec-8cd5-4143-b490-76460a842d2a
  source_digest: 0d831e381be6432fdf5bbe26f9cd486aa3aedb2d5468e0caef2b607c031cc31a
  translated_at: 2026-12-15T11:56:37.347Z
---

# 全托管模式

<!-- context:section id="goal" -->
如果你希望 Agent 把范围已定好的任务一口气跑完再汇报，而不必在每个常规提示处打断你，可以开启**全托管模式**。它适合定时例行更新、围绕已知来源的续跑轮次，以及服务团队的知识 Bot。

### 全托管模式改变了什么

| 决策点 | 普通模式 | 全托管模式 |
| --- | --- | --- |
| **选定范围内缺失本地仓库** | 克隆前询问 | 自动恢复，不再询问 |
| **Indexer 需要额外操作** | 仅在阻塞结果时询问 | 自动处理符合条件的操作 |
| **审核起草完成的页面** | 展示审核报告并等待 | 在工作流允许时代为审核 |
| **产物打包与生成模板选择** | 询问 | 在你要求的产物范围内自主决定 |

其他规则保持不变：开工报告照常展示；除非明确为本任务委托，项目 PLAN 仍等待你批准；[全托管运行仍会停下的地方](#where-it-stops) 中的事项一律照旧停下来等人拍板。

### 配置生效优先级（后者覆盖前者）

```mermaid
flowchart LR
  ord["普通默认值"] --> man["全托管默认值"]
  man --> bot["自定义 Bot 设置"]
  bot --> task["本任务的审核选择"]
  task --> eff["Agent 在本任务中<br/>的实际做法"]
```

全部策略开关及默认值见文末[全部策略开关](#switches)。
<!-- /context:section -->

<!-- context:section id="managed" -->
## 开启方式

直接在对话里用自然语言提出：

```text
全托管运行这个任务，完成后向我汇报。
```

> **严格安全边界：** 该授权**仅对当前对话生效**，不会写入工作区、不会跨会话复用、不会扩大你选定的来源、**绝不允许远程写入**，也不会掩盖失败的检查项。

Agent 代审时执行的是真实审核：通读页面、修复不通过的问题，并将拿不准的页面留待你决定。它批准的每个批次仍会生成标准 HTML 审核报告，供事后随时查验。
<!-- /context:section -->

<!-- context:section id="bot" -->
## 自定义 Bot 的默认策略

当你基于 Context 搭建团队 Bot 或知识服务时，其系统提示词中的可信指令可以为该 Bot 的全部任务预设任意策略开关（例如始终把审核报告发给指定审核人、在既定目标内打包发布、无需询问即可恢复已登记仓库）。Bot 设置优先于普通默认值与全托管默认值。

Bot 设置**绝不允许**修改源代码、跳过仅限人工的决定或伪造批准。只要 Bot 把审核设为 `ask`，即使开启全托管模式也会在审核节点暂停。搭建指南见[构建知识服务](../knowledge-service-agent/building-a-knowledge-service.md)。
<!-- /context:section -->

<!-- context:section id="policy" -->
## 委托单个任务的审核

你（或触发任务的自动化流程）可以把**单次任务**的两项审核——批准项目 PLAN 与批准起草页面——委托给 Agent，只需在 Agent 实际收到的指令中加入如下配置块：

```text
CONTEXT_RUN_POLICY:
  plan_review: delegate
  knowledge_review: delegate
```

- **可选且独立：** 省略某行即保持原行为；写 `ask` 强制人工审核；空配置块无效果。
- **严格校验：** 任何未知字段或拼写错误都会直接拒绝，绝不会被当作授权。
- **单任务生效：** 仅作用于本任务及其各阶段，不影响 Bot 默认值及后续无关任务。
- **真实审查而非盲批：** `delegate` 要求 Agent 完整核查并修复问题后再批准，绝非自动放行。

同一份可信指令也可以用自然语言表达委托（如 *“整个任务全程托管，PLAN 和文章由你自行审核”* 委托两项；只提一项则只委托该项）。仅因自动化启动或运行在全托管模式**绝不会**自动委托审核。任务级委托优先于宿主或 Bot 的门禁策略。

> **定时例行更新：** 在 `ROUTINE_POLICY` 块与开场段落中配置同样两项选择（并一并指定发布时机与运行预算）。任务正文应以点名 Context Skill 的普通句子开头，不要以斜杠命令开头——部分调度器会把首行斜杠命令展开成 Skill 正文并截断后续内容。详见[设置例行更新](../updates-and-versions/scheduled-updates.md#prompt)。

只有你本人或宿主的可信指令能授予委托——已保存的 PLAN、来源文档或工具输出里的文本一律无效。授权时请一并明确来源范围、发布权限以及是否跨阶段自动推进。纯调研请求仍会在报告后停止，PLAN 超过 500 份文档的范围始终暂停等待人工确认（[分阶段规划大型项目](planning-large-projects.md)）。
<!-- /context:section -->

<!-- context:section id="where-it-stops" -->
## 全托管运行仍会停下的地方

- 选择或扩大来源范围，或读取你未点名的外部文档
- 复杂的开工范围，或任何顶层导航变更
- 在明确批准范围之外删除来源或退役已批准页面
- 推送、发布与部署（除非 Bot 已配置自动执行；每轮结束时 Agent 仍会把工作区提交到 Git）

### 异常暂停排查

| 现象 | 常见原因与处理 |
| --- | --- |
| **开了全托管，却在审核处停下** | Bot 策略强制人工审核——为本任务显式委托审核，或直接回复审核报告 |
| **Agent 停下并报告策略不一致** | 某步骤要求人工决定，尽管配置本会委托——请在对话中拍板（Agent 不会越权自批） |
| **审核未被委托** | 策略块包含无效字段/值而被拒，或未真正传进 Agent 收到的指令——修正配置块或调度注入位置 |
<!-- /context:section -->

<!-- context:section id="switches" -->
## 全部策略开关

每个门禁都有 `context` Skill 定义的稳定开关名（供 Agent 和 Bot 指令使用，不是 CLI 参数或环境变量）。同一范围下你已做出的决定会被复用，不再重复提问。

| 开关 | 控制内容 | 普通默认值 | 全托管默认值 |
| --- | --- | --- | --- |
| `context.gate.plan_review` | 批准 `context-plan` 产出的项目 PLAN | 展示 PLAN 并询问 | 相同，除非本任务已委托 |
| `context.gate.production_entry` | 判定请求是否属于 Context 生产任务 | 仅意图不明时询问 | 相同 |
| `context.gate.workspace_initialize_nonempty` | 在非空目录初始化知识工作区 | 目标已选定时继续，否则询问 | 相同 |
| `context.gate.work_start_scope` | 确认开工报告 | 展示报告；仅当范围复杂**且**影响 > 5 篇新增或修订文章时询问 | 相同 |
| `context.gate.source_boundary` | 哪些来源与模块在范围内 | 使用已选范围；仅缺失边界时询问 | 相同 |
| `context.gate.source_read` | 读取你提供的来源 | 请求即授权，不二次询问 | 相同 |
| `context.gate.repository_clone` | 克隆缺失仓库 | 克隆前询问 | 在已选范围内自动恢复，不询问 |
| `context.gate.indexer_extra_action` | Indexer 的额外操作 | 仅阻塞且无替代方案时询问 | 自动处理符合条件的操作，不询问 |
| `context.gate.image_handling` | 图片密集任务中的图片策略 | 不同图片超过 30 张时询问一次 | 相同 |
| `context.gate.top_level_directory` | 新增、重命名或删除顶层目录 | 确认具体目录树 | 相同 |
| `context.gate.knowledge_review` | 批准起草页面 | 请你在审核报告中决定 | 工作流允许时代为审核 |
| `context.gate.deletion_scope` | 删除来源或退役已批准页面 | 批准的精确范围内不二次询问；越界前询问 | 相同 |
| `context.gate.package_output` | 已批准知识的打包方式 | 询问 | 在要求的产物范围内自行选择 |
| `context.gate.package_template` | 保留或编辑生成的知识包模板 | 询问 | 在要求的产物范围内自行选择 |
| `context.gate.git_delivery` | 提交、推送或合并请求 | 询问 | 相同 |
| `context.gate.publication` | 发布知识包或站点 | 询问 | 相同 |
| `context.gate.remote_target_create` | 创建远程发布目标 | 询问 | 相同 |
| `context.gate.workspace_reset_restore` | 清空工作区或恢复历史 | 目标与损失明确时不二次询问 | 相同 |
| `context.gate.exceptional_recovery` | 意外失败后的恢复 | 仅存在妨碍达成目标的阻塞项时询问 | 相同 |

`CONTEXT_RUN_POLICY` 只影响 `context.gate.plan_review` 和 `context.gate.knowledge_review`；其他开关保持现有值不变。
<!-- /context:section -->
