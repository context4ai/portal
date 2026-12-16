---
title: 与 Agent 协作
description: 指南讲些什么、大家如何分工；怎样向 Agent 交代任务，哪些事由你拍板，如何尽早纠偏、随时中断与恢复，一轮工作结束时会发生什么，以及接下来可以读哪些指南。
translation:
  locale: zh-CN
  artifact_ref: ef41f849-6248-47da-afec-638ab2542c22
  source_digest: 26e051a160b00d1cf7e4c1be248a44d655752621747f5e8ddfeab24ea3ed5f71
  translated_at: 2026-12-15T11:56:37.347Z
---

# 与 Agent 协作

<!-- context:section id="goal" -->
完成 [快速开始](../../product/getting-started/quick-start.md) 后，这组指南会带你逐个击破真实任务：添加来源、规划与生产页面、审核草稿、构建产物、基于知识提问以及持续保持最新。

每一轮工作都在三方之间有清晰分工：

| 角色 | 职责 |
| --- | --- |
| **你** | 决定目标、读者、来源边界与最终审批 |
| **Agent** | 阅读材料、提出方案、起草页面并汇报进度 |
| **Context** | 记录来源与决定、逐页核验证据链，并构建知识包与站点 |

你全程用自然语言把控方向：调用 `/c4a:context`（Cursor 为 `/c4a-context`），说明目标并回答澄清问题，CLI 命令由 Agent 在后台代劳。Context 不会自行打断普通编码或设计对话，需要时主动调用或在活跃 Context 对话中继续即可。五步概览见 [工作流概览](../../product/getting-started/workflow-at-a-glance.md)。
<!-- /context:section -->

<!-- context:section id="brief" -->
## 如何高效向 Agent 交代任务

开场说得越清楚，后续追问越少。建议覆盖三个要点：

- **读者与问题：** 谁来读这些知识，要解决什么具体决策或任务。
- **来源与排除项：** 涉及哪些仓库、模块、文档目录或链接，哪些部分需要跳过。
- **产物与语言：** 给 Agent 用的知识包、文档站，还是两者都要，以及主语言。

```text
/c4a:context 请在 ./kb 初始化 Context 知识工作区，为 ../billing-service 和 ../docs/billing 整理知识。
读者是需要排查开票失败问题的值班工程师，legacy-export 模块不纳入这次范围。
请先调研，再给我一份开工报告。
```

你给过的答复会在整轮任务中保留，Agent 不会在后续步骤反复追问。
<!-- /context:section -->

<!-- context:section id="who-decides" -->
## 哪些决定由你来做

| 由你决定 | 由 Agent 决定 |
| --- | --- |
| 哪些来源和模块纳入范围 | 选用哪些 Indexer Skill |
| 服务哪些读者、解决哪些问题 | 在已批准计划内划分主题、页面边界与结构 |
| 两个主题合为一页还是拆成两页 | 每个页面的具体措辞与内部排版 |
| 是否接受自定义 Indexer 或可执行扩展 | 具体的工作流执行步骤 |
| 批准开工报告与起草完成的页面 | — |

即使处于 [全托管模式](managed-mode-and-review-policy.md)，只要缺少目的或范围会影响结果，Agent 仍会停下来问你。索引大范围材料前，它会结合实际内容与你共同筛掉过时或无关文件，而不是凭文件名猜测。

> **最关键的两次拍板：** 确认 [开工报告](start-reports.md) 与检查 [审核报告](../review-and-revision/reading-review-reports.md)。
<!-- /context:section -->

<!-- context:section id="progress" -->
## 尽早纠偏与预览

写作是耗时最长的阶段（平均每篇约 1 分钟）。Agent 会按总任务数简短汇报进度（改了什么、当前状态、下一步需要你确认什么），你可以随时要求启动本地预览。

建议重点盯住 [开工报告](start-reports.md) 和最早写出的几页。如果语气、深度、反例或风格不对，越早提出越能直接影响后面全部页面。
<!-- /context:section -->

<!-- context:section id="mid-task" -->
## 途中补充材料或调整方向

计划在执行过程中可以随时调整，直接在对话里告诉 Agent：

```text
请把 ../docs/refunds 加入来源，重新规划受影响的部分，再给我一份新的开工报告。
```

符合既定目标的新材料会并入计划，已完成页面照常保留；如果目标变化或引入新类型来源，Agent 会先交回给你确认。单页微调见 [修订页面](../review-and-revision/revising-a-page.md)。
<!-- /context:section -->

<!-- context:section id="resume" -->
## 随时中断，随时恢复

全部状态都保存在知识工作区中，而不是仅存在聊天记录里。会话关闭或崩溃后，在同一工作区新开对话调用 `/c4a:context` 即可精准续跑，已批准内容绝不重做。需要重做某部分时，直接告知 Agent，不要手动删除工作区文件。
<!-- /context:section -->

<!-- context:section id="git" -->
## 一轮结束时会发生什么

批准审核后，Context 将通过审核的页面写入 `knowledge/` 并重新构建产物，随后 Agent 把知识工作区提交到 Git，结束本轮。推送、发布或部署只在你明确要求时执行。

工作区随时可以进入下一轮——来源变更或发现缺口时再次调用 `/c4a:context`，只会重新打开受影响页面。
<!-- /context:section -->

<!-- context:section id="guides-map" -->
## 指南导览

本组指南按知识库从导入材料到长期运营的完整生命周期编排，可按需直达：

1. **添加来源**——选择来源类型并登记材料：[选择添加材料的方式](../registering-sources/source-batches.md)。
2. **规划与生产**——交代任务、开工报告、大型项目与全托管模式：[确认开工报告](start-reports.md)。
3. **审核与修订**——审阅 Diff、单页修订与目录重组：[阅读审核报告](../review-and-revision/reading-review-reports.md)。
4. **输出与站点**——知识包、文档站、主题定制与多语言：[知识包](../outputs-and-sites/knowledge-packages.md)。
5. **使用知识**——基于知识包提问与通过 MCP 接入 Agent：[提问](../querying-knowledge/asking-questions.md)。
6. **保持知识最新**——增量更新、版本历史与工作区维护：[更新知识](../updates-and-versions/updating-knowledge.md)。
7. **知识服务**——搭建团队知识 Bot 与运维手册：[构建知识服务](../knowledge-service-agent/building-a-knowledge-service.md)。
8. **定制 Indexer**——内置 Indexer、覆盖配置与编写自定义技能：[内置 Indexer](../custom-indexers/community-indexers.md)。
9. **实践与选型**——行之有效的习惯、模型选择与效果评测：[最佳实践](../practices/best-practices.md)。
10. **Source Graph**——无需本地克隆，通过 HTTP/MCP 读取固定版本代码证据：[Source Graph 是什么](../source-graph/introduction.md)。
11. **Agent Graph**——Context 底层的工作流引擎，面向 Skill 开发者：[Agent Graph 是什么](../agent-graph/introduction.md)。
<!-- /context:section -->
