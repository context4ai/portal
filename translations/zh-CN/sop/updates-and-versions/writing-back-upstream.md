---
title: 回写上游
description: 当文档落后于代码时，依据代码事实修正知识，收集与上游的差异，并在你授权后修正原始文档。
translation:
  locale: zh-CN
  artifact_ref: c69e4047-18f9-463a-8c47-569bc306287b
  source_digest: 45bbea2d29c5abc1b7d64192018043c7646406296af95e579cc2e902376c2af2
  translated_at: 2026-12-15T11:56:37.347Z
---

# 回写上游

<!-- context:section id="goal" -->
文档落后于代码是研发常态。生产和更新期间，Context 会交叉核对文档与代码，默认按代码事实修正本地知识——但上游原文档仍停留在旧状态，除非你让 Agent 顺手记录差异并在任务末尾统一处理。

```mermaid
flowchart LR
  diff["文档落后于代码"] --> fix["知识遵循<br/>代码事实"]
  diff --> log["记录到 update-remote/<br/>背景、判断、建议"]
  log --> choose["任务结束后：<br/>由你决定"]
  choose -->|已授权| write["Agent 编辑原文<br/>并回读确认"]
  choose -->|暂不处理| sugg["给负责人的<br/>简明建议"]
```
<!-- /context:section -->

<!-- context:section id="setup" -->
## 只需配置一次

在任务开头加上下面这段指引，或直接写入工作区 `AGENTS.md` 长期生效：

```text
如果这次修订是因为文档落后于代码，请在 update-remote/<date>-<topic>.md 记录背景、判断和修改建议。
任务完成后，请逐项处理 update-remote：找到对应的上游文档，直接修订，
或给我一份简短的建议，由我来决定。
```

这样上游文档就能及时追平代码，避免知识库与原文档越走越远。
<!-- /context:section -->

<!-- context:section id="judge" -->
## 先确认上游原文是否真有误

提议修改上游前，Agent 会先区分三种情况：

| 情况 | 处理动作 |
| --- | --- |
| **本地知识误解了正确的原文** | 只修正本地知识页面 |
| **已确认决策尚未同步进文档** | 先保存为本地笔记，同时评估是否修改上游 |
| **结论仍不确定** | 本地与上游都不作为事实写入 |
<!-- /context:section -->

<!-- context:section id="write" -->
## 逐条授权并执行远程修改

> **每处远程编辑都必须单独授权：** 无论是批准知识还是[全托管模式](../planning-and-production/managed-mode-and-review-policy.md)，都**绝不**自动授予远程写入权限。

对每一处上游修订，Agent 都会先列出具体文档、目标段落、修改前后对比、理由以及受影响的知识页面，仅在获得你针对该具体修改的明确授权后才执行：

1. 写入前重新读取实时原文（若期间有人改过，仅在你授权的范围内适配）；
2. 调用文档工具写入并回读核验；
3. 将改后的文档走标准采集与更新流程，让本地快照与上游对齐（若远程已写成功但本地重建失败，只续跑本地交付而不重复写上游）。

Agent 绝不擅自发评论、通知群聊或改动权限；若缺少写权限，会留给你一份可直接转交文档负责人的简明修改建议。
<!-- /context:section -->
