---
title: Context 是什么
description: Context 把代码、文档、笔记和会话整理成经过审核、可追溯来源的知识，供 Agent、Bot 和开发者使用。
translation:
  locale: zh-CN
  artifact_ref: e510e5c1-951c-4073-9607-efcf7caee18e
  source_digest: 4a66ff9d9a9676502c10a19ba52dd3bf564e5622f54d81b92d76899f63855d35
  translated_at: 2026-12-15T11:56:37.347Z
---

# Context 是什么

<!-- context:section id="definition" -->
**Context 把代码仓库、文档、笔记和会话整理成经过审核、带版本、可追溯来源的知识**，再把同一份知识构建成 Agent 知识包、静态文档站和 LLM 文档。

> **一句话记住它：** 你只需说明需要什么知识、材料在哪里；Agent 负责阅读与起草；Context 负责约束证据校验、审核闸门和确定性构建。回答问题时，Agent 先读索引后的知识，只有需要精确细节时才沿证据链回到原始出处。
<!-- /context:section -->

<!-- context:section id="overview" -->
## 整体如何运作

从原始研发材料到开发者与 Agent 提问，整个流程分为三个清晰阶段：

```mermaid
flowchart TB
  subgraph produce["生产"]
    direction LR
    src["代码、文档、笔记、会话"] -->|"登记并采集"| agent["装有 Context 技能的 Agent"]
  end
  subgraph approve["审核"]
    direction LR
    review["人工审核"] -->|"批准"| kb["已批准的知识"]
  end
  subgraph use["使用"]
    direction LR
    out["知识包、文档站、LLM Docs"] -->|"附来源作答"| users["Agent、Bot、开发者"]
  end
  produce -->|"写出候选"| approve
  approve -->|"构建"| use
```

Context 不是一次性摘要工具。来源快照、审核状态、已批准的知识和知识包清单都保存在本地的 **Context 知识工作区**中，因此一切都可检查、可在 Git 中做版本管理，并在来源变更时增量刷新。
<!-- /context:section -->

<!-- context:section id="pillars" -->
## 有何不同

| 核心原则 | 实际效果 | 延伸阅读 |
| --- | --- | --- |
| **带证据链的索引，而不是照搬原文** | Indexer 只保留能回答读者问题的内容，并将每条论述精确绑定到出处。在一个大型生产 monorepo 中，约 202 MB 代码和文档被压缩为约 1.75 MB 已批准知识（约为源材料体量的 1/115）。 | [写给 Agent 的知识](../../architecture/knowledge/knowledge-for-agents.md)、[证据链与索引优先](../../architecture/knowledge/evidence-chains.md) |
| **就在你日常使用的 Agent 里的技能与 CLI** | Context 自身不调用 LLM，也不是托管 SaaS 平台。技能运行在 Claude Code、Codex、Cursor 或托管 Agent 中，确定性工作由本地 CLI 完成。 | [为什么是工作流](../../architecture/context/why-a-workflow.md) |
| **发布前必须人工审核** | 目标、来源边界、目录结构和审核决策都由人来定。草稿只有经人批准后才会作为 Markdown 进入 `knowledge/`。 | [知识生命周期](../../architecture/context/knowledge-lifecycle.md) |
| **知识随来源保持同步** | 来源固定在指定提交或快照上；后续变更只重新打开受影响的页面，无需全部重建。 | [知识的持续更新](../../architecture/knowledge/keeping-knowledge-current.md) |
| **一份知识，多种产物** | 同一批已批准页面可同时构建 Agent 知识包、文档站和 LLM Docs，每种产物都能通过构建清单映射回知识工作区。 | [知识包与站点构建](../../architecture/context/packages-and-sites.md) |
<!-- /context:section -->

<!-- context:section id="who" -->
## 适合谁

当团队知识已经散落在代码和文档中、需要随代码库长期演进，但还不能直接被 Agent 可靠使用时，Context 最能发挥价值。典型场景包括：

- 把产品、架构、运维或 FAQ 文档整理成可浏览的知识库；
- 把代码结构与解释性文档关联起来，同时保留精确的文件与行号证据；
- 将多个代码仓库和多套文档整合为同一个经过审核的知识包；
- 在来源变更时增量更新已有知识工作区，而不必推倒重来。

**实测效果：** 在来自一个大型生产 monorepo 的 24 个真实开发者问题上，结合 Context 知识与 Source Graph 的 Agent 比阅读 LLM-Wiki（由 LLM 一次性生成、Agent 在本地检索的 Wiki）的 Agent 完全解决了更多问题，**用时不到一半**，**估算成本约为九分之一**。仅使用 Context 并在本地检索时，同样解决了更多问题且工具调用次数大幅减少。参见 [知识测评 vs LLM-Wiki](../../architecture/benchmark/knowledge-retrieval.md)。
<!-- /context:section -->

<!-- context:section id="companions" -->
## Source Graph 与 Agent Graph

两个配套项目承担了工作流中的可选或底层能力——入门时两者都不是必需的：

- **Source Graph：** 通过网页、MCP、HTTP 和 CLI 在固定提交上搜索与阅读代码仓库。Context 提供可选的证据插件，让 Agent 无需克隆仓库即可在通过 Source Graph 读代码时拿到知识章节的精确来源。参见 [Source Graph 概览](../../architecture/source-graph/overview.md) 和 [选择 Context 读取代码的方式](../../sop/source-graph/connecting.md#choose-how-context-reads-code)。
- **Agent Graph：** Context 工作流的底层运行时，根据知识工作区中观察到的事实选出每一个下一步，让长流程可中断恢复、可测试。参见 [为什么是 Graph Engineering](../../architecture/agent-graph/why-graph-engineering.md) 和 [工作流运行](../../architecture/context/workflow-execution.md)。
<!-- /context:section -->

<!-- context:section id="delivery" -->
## 如何获取

Context 以 npm CLI（`@c4a/context-cli` 提供的 `context`）加 Agent 插件的形式交付。安装一次、重启 Agent 宿主，即可用自然语言向 `/c4a:context` 描述知识目标。一轮结束后，你会得到由 Agent 提交到 Git 的已批准 Markdown，以及由它们构建的知识包和文档站。

**推荐阅读顺序：** [工作流概览](workflow-at-a-glance.md) → [安装](installation.md) → [快速开始](quick-start.md)。
<!-- /context:section -->
