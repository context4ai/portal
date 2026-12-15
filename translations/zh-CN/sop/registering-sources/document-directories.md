---
title: 文档目录
description: 把本地 Markdown 文件或文档文件夹登记为来源，只保留读者需要的部分，并采集成可供页面引用、可复现的快照。
translation:
  locale: zh-CN
  artifact_ref: 8a990784-16a3-4b84-957e-f5058ac73c3f
  source_digest: d4d0ee17e5bb7e4f1fba04e9fe00d69744ccbbf0803ea7a6389644a2236c40d7
  translated_at: 2026-12-15T11:56:37.347Z
---

# 文档目录

<!-- context:section id="goal" -->
当材料是本地 Markdown（单个文件、若干文件或文档目录）时，使用**文档来源**。与代码仓库不同，文档来源需要先**采集**：Context 生成可复现的快照，已批准页面引用的是快照而非随时在变的活目录。

```mermaid
flowchart LR
  reg["登记<br/>文件夹和章节"] --> cap["采集<br/>生成快照"]
  cap --> write["规划与写作<br/>引用快照"]
```
<!-- /context:section -->

<!-- context:section id="ask" -->
## 告诉 Agent

明确说明要导入哪些文档，而不只是提一下当前目录：

```text
请把 ../docs/user-guide 作为产品文档导入，只需要 getting-started 和 billing 两个章节。
```

> **任务指引 ≠ 文档来源：** 你发给 Agent 的运行说明、手册、计划或任务清单默认被视作任务指令，除非你明确要求导入。如果不确定，Agent 会先问你一次，不会误把指令文档当来源采集。
<!-- /context:section -->

<!-- context:section id="register" -->
## 登记前先敲定两项快照设置

登记时还不读正文，只记录文件夹/文件与章节过滤规则（如 `getting-started` 和 `billing`），准备后续采集。

在页面开始引用该来源**之前**先决定好两项选项（事后修改会让快照路径变动，如同文件重命名）：

| 选项 | 默认行为 | 何时调整 |
| --- | --- | --- |
| **保留文件夹结构** | 仅保留平铺文件名 | 路径本身有区分意义时开启（例如 `guides/` 和 `reference/` 下都有 `setup.md`）；会一并保留目录以及链接的图片和小型数据文件 |
| **将结构化文件当作文档** | 仅读取普通 Markdown | 页面需要把小型 JSON/YAML 当文本引用时补充扩展名（图片始终作为资源保留，不作文本引用） |

若工作区已有自定义来源配置，Agent 只做最小定向修改并告知改了什么。完整选项见[CLI 命令](../../product/reference/context/cli-commands.md)。
<!-- /context:section -->

<!-- context:section id="capture" -->
## 采集快照

采集会读取文件内容，因此需要你在当前对话中授权：

- 要求**采集、导入或读取**指定文档即视为授权；
- 只是顺口提及或只要求**登记**则不算——Agent 会先停下来询问。

**资源缺口不阻塞采集：** 若某张链接图片缺失、越出目录边界、命名冲突或超过 **5 MB**，采集不会中断——原链接照常保留，并上报资源缺口供你修复原文或接受缺口。

采集只生成不可变证据快照，不做摘要、分类或审批，Agent 也绝不手改快照。
<!-- /context:section -->

<!-- context:section id="sites" -->
## 本地文档站目录（MDX / 侧边栏）

采集默认按纯 Markdown 读取。若目录实为文档站（含 MDX、侧边栏或站点配置），Agent 会告知并征得同意后再切换读取方式，同时保留路由元数据与静态组件文本作为证据。

若某页面只是运行时动态拉内容的空壳，Agent 会直接指出并请你提供渲染后的站点或数据源，绝不编造正文。
<!-- /context:section -->

<!-- context:section id="later" -->
## 文档变化时

已批准页面继续引用原快照，直到你发起更新：Agent 采集新版本并指出哪些页面受影响（[更新知识](../updates-and-versions/updating-knowledge.md)）。

要引用其他团队按版本发布的文档，或处理即将归档的资料集？见[按版本发布与即将归档的资料](versioned-external-content.md)。
<!-- /context:section -->
