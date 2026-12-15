---
title: 内置 Indexer
description: Context 自带的 Indexer 覆盖哪些内容：四类（代码、文档、笔记、会话），每类可有多个 Skill；每个 Indexer
  为你产出哪些页面、不会做什么，以及何时应改为添加笔记或文档。
translation:
  locale: zh-CN
  artifact_ref: 10bbdcee-144f-4852-92a4-21cee25050c4
  source_digest: 670a96041835aa87c75fbaead86afff7dac55f34fc007f1dc0d074a585a1cc19
  translated_at: 2026-12-15T11:56:37.347Z
---

# 内置 Indexer

<!-- context:section id="goal" -->
**Indexer** 是教 Agent 如何调研特定来源并撰写有据可查文章的 Skill。Context 内置四类开箱即用的 Indexer——**代码、文档、笔记与会话**——并附带创建器 Skill（`context-indexer-create`）帮你编写专属 Indexer。

先读本页了解开箱覆盖的能力；只有当内置规则不够贴合你的材料时，再看[选择、替换与停用 Indexer](providers-and-customization.md)、[创建 Indexer](creating-an-indexer.md) 或[编写 Indexer 指引](code-indexers.md)。

```mermaid
flowchart LR
  repo["仓库模块"] --> code["代码 Indexer"]
  docs["已采集的文档"] --> md["文档 Indexer"]
  notes["已保存的笔记"] --> note["笔记 Indexer"]
  sess["已保存的会话摘要"] --> ses["会话 Indexer"]
  code --> art["基于来源的文章"]
  md --> art
  note --> art
  ses --> art
  family["需要专门指引的<br/>材料"] --> create["Indexer 创建器"]
  create --> own["你自己的 Indexer Skill"]
```
<!-- /context:section -->

<!-- context:section id="at-a-glance" -->
## 能力速览

| 类别 | Skill | 读取对象 | 角色 |
| --- | --- | --- | --- |
| **代码** | `context-code-indexer` | 仓库模块 | 规划与撰写 |
| **文档** | `context-markdown-indexer` | 已采集文档与同仓文档 | 规划与撰写 |
| **笔记** | `context-note-indexer` | 已保存笔记、摘录与观察 | 规划与撰写 |
| **会话** | `context-sessions-indexer` | 已保存会话摘要 | 规划与撰写 |
| **创建器** | `context-indexer-create` | 创建新 Indexer 的自然语言需求 | 编写助手 |
<!-- /context:section -->

<!-- context:section id="code" -->
## 代码：`context-code-indexer`

- **产出：** 面向读者的已授权模块文章——技术栈、能力族、契约与集成点——内置适配 **16 类模块**（monorepo、Web 应用、SDK/组件库、CLI、API 服务、事件消费者、存储层、适配器、契约/生成源码等）。
- **读取方式：** 规划期看结构与代表文件；写作期精读所需实现与契约（局部计数明确标注）。
- **不会做：** 规划期解析全仓、罗列全量符号、直接写知识或修改你的仓库。
- **何时配笔记/文档：** 代码证明*已实现的行为*；需要说明*业务意图或设计取舍*时请搭配笔记或文档。
<!-- /context:section -->

<!-- context:section id="documents" -->
## 文档：`context-markdown-indexer`

- **产出：** 以读者问题为中心重组的文章，保留原文有效指引、示例、边界与段落引用，内置适配 **13 类文档**（领域参考、PRD、技术指南、运维手册、FAQ、ADR、事故复盘、验证报告、迁移指南、文档站等）。
- **读取方式：** 规划期看标题、开头摘录与目录大纲（分组不清时深入全文）；写作期通读相关原文（一个标题 ≠ 一篇文章）。
- **不会做：** 未经要求不会把仅做链接的同仓文档/Skill 重写为新知识（[链接已有的文档与 Skill](../registering-sources/same-repository-docs.md)）。
- **何时改用笔记：** 经验在聊天记录或人脑里而非成文文档中（[笔记与会话摘要](../registering-sources/notes.md)）。
<!-- /context:section -->

<!-- context:section id="notes" -->
## 笔记：`context-note-indexer`

- **产出：** 充实已有页面，或在回答独立问题时单独成篇；自带 **9 种笔记画像**，并能沿用全部代码与文档画像风格。
- **读取方式：** 直接读取已保存笔记、摘录与观察。
- **不会做：** 扫描宿主历史记录、抓取未批准 URL 或为迎合结论扭曲证据。
- **何时改用文档/会话：** 持续维护的正式文档 → 文档来源；多轮讨论的决策结论 → 会话摘要。
<!-- /context:section -->

<!-- context:section id="sessions" -->
## 会话摘要：`context-sessions-indexer`

- **产出：** 问题背景、实际敲定的决策、关键理由、遗留问题与适用边界——严格区分*“提议”“已同意”“已实现”“已验证”*（关联提交/MR 只记录讨论上下文，不证明已合入或通过测试）。
- **读取方式：** 直接读取宿主或工具产出的有界摘要。
- **不会做：** 翻查历史对话、加载完整 transcript 或凭 diff 脑补对话。
- **何时改用笔记：** 只想保留单条摘录或观察，而非整场决策过程。
<!-- /context:section -->

<!-- context:section id="creator" -->
## 创建器：`context-indexer-create`

在你指定的目录生成可复用的新 Indexer Skill。用自然语言触发（非斜杠命令），明确说明要为代码、文档、笔记或会话摘要创建新的 Context Indexer Skill。它只负责写 Skill（绝不初始化工作区或启动生产），并在结束后汇报新建文件、支持输入与已知限制（[创建 Indexer](creating-an-indexer.md)）。
<!-- /context:section -->

<!-- context:section id="installation" -->
## 安装方式

安装 Context 插件（[安装](../../product/getting-started/installation.md)）即自动为 Claude Code、Codex 与 Cursor 装好全部内置 Indexer（不带插件前缀，各宿主名称一致）。装完重启或刷新宿主即可生效。
<!-- /context:section -->

<!-- context:section id="selection" -->
## 自动选用机制

无需手动调用任何 Indexer——运行 Context 任务时 Agent 会自动匹配适用的 Skill（日常写代码聊天绝不误触发）。如需指定、替换或停用，见[选择、替换与停用 Indexer](providers-and-customization.md)。
<!-- /context:section -->

<!-- context:section id="combining" -->
## 同一模块协同使用多个 Indexer

多个 Indexer 可分别考察同一模块的不同侧面并汇入**同一篇连贯文章**，避免重复建页（例如代码证明行为、笔记/文档补充业务背景）。支撑性笔记融入现有页面；回答独立问题的笔记则独立成页。

**延伸阅读：** [选择、替换与停用 Indexer](providers-and-customization.md) · [创建 Indexer](creating-an-indexer.md) · [编写 Indexer 指引](code-indexers.md) · [Indexer 体系](../../architecture/knowledge/indexer-system.md)。
<!-- /context:section -->
