---
title: 开始新任务与保存工作
description: 何时在知识工作区中请求重新开始、哪些内容会被丢弃、哪些会被保留，以及一轮工作结束时 Agent 如何把你的工作提交到 Git。
translation:
  locale: zh-CN
  artifact_ref: 307b902e-f337-4e9d-a849-acdc0127be22
  source_digest: 0a5e90b1c93cbf79d794faf254d21391ca89baf1de2ed10bbc6740a95427af3d
  translated_at: 2026-12-15T11:56:37.347Z
---

# 开始新任务与保存工作

<!-- context:section id="goal" -->
每个 Context 工作区都严格区分两层状态：**持久资产**（已批准页面、来源与配置）和**进行中任务状态**。本页讲清楚一轮工作的首尾两件事：清理废弃的旧任务以便轻装重启，以及把完工成果干净地提交到 Git。

需要清空放弃或中断的旧任务时：

```text
为下一个任务准备这个知识工作区。
```

Agent 会列出待清理内容，仅当目标不清或可能丢失你未同意舍弃的数据时才二次确认。
<!-- /context:section -->

<!-- context:section id="capture" -->
> **只想补充文档？** 无需重新开始——Agent 登记采集后即停止，原有任务、草稿与已批准页面毫发无损（[选择添加材料的方式](../registering-sources/source-batches.md)）。
<!-- /context:section -->

<!-- context:section id="scope" -->
## 清理前 Agent 会检查什么

Agent 会先检查当前任务、仍在运行的写入进程（如有则先等其结束）、未提交改动和已登记来源，列出即将清除的未完成草稿和排队更新。若工作区状态不可读，会先排查原因而不会武断视为空白。

已登记来源独立于单次任务——清理任务**绝不会**注销来源或删除其证据。
<!-- /context:section -->

<!-- context:section id="end" -->
## 哪些会被清除，哪些始终保留

| 重新开始时清除 | 始终保留 |
| --- | --- |
| 未完成的生产步骤、未批准草稿、临时审核状态与排队中的更新 | 已批准页面（`knowledge/`）、来源记录与快照、项目配置（`src/`）、仓库检出、已存基线及现有 `dist/` 产物 |

动手前会精确预览移除列表；报告、独有文件、未知文件和你手动改过的检出未经同意绝不删除。保留检出和基线既避免下次慢速重克隆，也能让后续更新精准区分“移动行”与“修改行”。

> 请只在**两轮之间**请求重新开始，切勿在版本记录、构建或重试仍依赖当前任务状态时中途清理（顺利完工的一轮会自动清掉临时状态）。
<!-- /context:section -->

<!-- context:section id="sources" -->
## 确认各类来源就绪

| 来源类型 | 准备检查动作 |
| --- | --- |
| **代码仓库** | 复用匹配的本地检出，或经允许按**已登记 commit** 克隆缺失仓库（绝不拉更新的提交）；同仓同提交模块只克隆一次；你改过的检出绝不重置 |
| **飞书文档** | 核验并修复已保存正文与附件；若线上文档与快照不同，那是需你决定的[更新](../updates-and-versions/updating-knowledge.md)，不是修复 |
| **笔记、会话摘要、本地文件** | 确认保存文件完好；丢失的原文绝不从已生成知识倒推重建 |
<!-- /context:section -->

<!-- context:section id="finish" -->
## 工作区何时就绪

当没有残留任务、没有运行中进程、配置正常加载且所选来源都位于登记版本时，工作区即就绪。遇到任何阻塞项会连同下一步操作一并报告后停下，不会擅自开写或全量重采。若需回退旧版本，见[版本、Changelog 与恢复](../updates-and-versions/versions-and-changelog.md)。
<!-- /context:section -->

<!-- context:section id="commit-when" -->
## 把完工成果提交到 Git

一轮工作确认结束后，Agent 会自动将知识工作区提交到 Git（分阶段项目按已批准 [PLAN](../planning-and-production/planning-large-projects.md) 的提交约定执行）。其他时机随时可手动要求：

```text
现在提交这个知识工作区。
```

若尚无 Git 仓库会先与你商定初始化位置；若无实质改动则跳过空提交。
<!-- /context:section -->

<!-- context:section id="select" -->
### 提交包含哪些文件

提交只收录**持久状态**：配置、来源记录与快照、已批准页面、译文与 Changelog。可复现的 `dist/` 产物、临时 `.tmp/` 任务状态和源码检出均不入库（[Context 知识工作区](../../product/getting-started/knowledge-workspace.md)）。

当工作区位于大型仓库的子目录内时，**只提交本工作区文件**——你手头已暂存或未暂存的其他改动原封不动。
<!-- /context:section -->

<!-- context:section id="commit" -->
### 提交信息与 Git 异常

Agent 按仓库规范总结实际改动生成提交信息。若遇 Git 身份缺失、hook 拦截、签名、冲突或权限问题，会如实报告而绝不绕过安全约束。
<!-- /context:section -->

<!-- context:section id="verify" -->
### 提交后校验

Agent 确认提交仅含预期文件（若有 Git hook 改动了文件也会明示）后，返回 commit SHA 与简短改动摘要。除非你明确要求，否则**绝不**推送、发布或新建远程仓库。
<!-- /context:section -->
