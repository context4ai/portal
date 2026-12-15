---
title: 最佳实践
description: 让 Context 知识生产更顺利的一份简短习惯清单，每条都链接到详细说明的指南，并介绍上游文档落后于代码时如何让它们保持准确。
translation:
  locale: zh-CN
  artifact_ref: 6130b9e4-4934-45ce-980b-2909ab4f206e
  source_digest: d013a9de0639ba7231f324e118fd6be2aec6362ea33f5ff7fe338f28c9110b28
  translated_at: 2026-12-15T11:56:37.347Z
---

# 最佳实践

<!-- context:section id="goal" -->
来自大型研发组织落地 Context 的实战习惯，归结为一句话：**趁修改代价还小，尽早纠偏。**

## 习惯清单
<!-- /context:section -->

<!-- context:section id="start" -->
- **先对齐再动笔：** 把覆盖范围、来源链接、目标模块和预期形态一次说清，让 Agent 反问直到开工报告准确无误（[确认开工报告](../planning-and-production/start-reports.md)）。
- **杂乱来源先筛后录：** 面对多年积累的大型 Wiki 或多代码仓，先探索代码、交叉核对文档并定好站点目录，再分批登记（[知识库冷启动](cold-start.md)）。
- **收尾核查产物再落盘：** 每轮结束检查知识包与文档站，再由 Agent 提交工作区到 Git（[开始新任务与保存工作](../workspace-maintenance/preparing.md)）。
<!-- /context:section -->

<!-- context:section id="preview" -->
- **早预览、用实例纠偏：** 大任务首批页面一出就打开看；风格或措辞不对时直接给期望示例或反例（[修订页面](../review-and-revision/revising-a-page.md)）。
<!-- /context:section -->

<!-- context:section id="review" -->
- **每次审核必问三句话：** 结构对不对？内容准不准？范围有没有漏收或误收？（[阅读审核报告](../review-and-revision/reading-review-reports.md)）
<!-- /context:section -->

<!-- context:section id="reorganize" -->
- **内容成型后及时重组：** 第一版标题和目录很少一次到位；基于已批准页面让 Agent 提议更清晰的导航树，成本远低于推倒重来（[大规模重组](../review-and-revision/reorganizing-at-scale.md)）。
<!-- /context:section -->

<!-- context:section id="batches" -->
- **超大项目分阶段交付：** 先出全局计划，再逐批生产、发布与提交（[分阶段规划大型项目](../planning-and-production/planning-large-projects.md)）。
<!-- /context:section -->

<!-- context:section id="upstream" -->
## 顺手保持上游文档与代码同步

Context 交叉核对来源时常会发现文档落后于代码。默认只修正本地知识；如果你想把上游文档一并修准，在任务开头或工作区 `AGENTS.md` 里加上这条规则：

```text
如果这次修订是因为文档落后于代码，请在 update-remote/<date>-<topic>.md 记录背景、判断和修改建议。
任务完成后，请逐项处理 update-remote：找到对应的上游文档并修订，
或给用户一份简短的修改建议，由用户来决定。
```

逐条授权与回写细节见[回写上游](../updates-and-versions/writing-back-upstream.md)。
<!-- /context:section -->
