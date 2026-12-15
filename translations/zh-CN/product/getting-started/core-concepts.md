---
title: 核心概念
description: Context 文档中反复出现的术语、它们之间的关系，以及延伸阅读的入口。
translation:
  locale: zh-CN
  artifact_ref: 31a5553a-c85b-4bd5-ab0f-29829bc9bbf5
  source_digest: 747812efbe1336282de42c4a9148cd9d23222e1a2a5500fbbe55cdfa13ae269b
  translated_at: 2026-12-15T11:56:37.347Z
---

# 核心概念

<!-- context:section id="map" -->
## 概念如何串联

```mermaid
flowchart LR
  subgraph ws["Context 知识工作区"]
    direction LR
    src["来源"] --> plan["开工报告"]
    req["需求"] --> plan
    plan -->|你确认| idx["Indexer 写作页面"]
    idx --> cand["候选"]
    cand -->|审核| kn["已批准的知识"]
  end
  kn --> pkg["知识包与站点"]
```

一切都放在同一个 **Context 知识工作区**中。你登记**来源**并说明**需求**；Agent 在**开工报告**中提出写作计划；你确认后，**Indexer** 写出**候选**页面；**审核**将其收录为**已批准的知识**；构建再将其打包为**知识包与站点**。下文按同一顺序介绍各个概念。
<!-- /context:section -->

<!-- context:section id="workspace" -->
## Context 知识工作区

一个通常纳入 Git 版本管理的本地目录，存放整套知识的全部状态：

| 目录 | 存放内容 | 写入方 |
| --- | --- | --- |
| `src/` | 来源、阶段与知识包声明，以及 `indexers.yaml` 需求 | Agent（仅在当前步骤要求时修改） |
| `sources/` | 已登记来源与采集到的文档快照 | `context` CLI |
| `knowledge/` | 已批准的 Markdown 知识与持久决策 | `context` CLI |
| `dist/` | 可复现的构建产物（Git 忽略） | `context` CLI |
| `.tmp/` | 可丢弃的运行时状态与 HTML 报告（Git 忽略） | `context` CLI |

完整目录与文件清单见 [Context 知识工作区](knowledge-workspace.md)。
<!-- /context:section -->

<!-- context:section id="sources" -->
## 来源、采集、基线、笔记与会话

- **来源：** 一条登记过的权限边界——代码仓库模块、本地文档目录或在线文档。登记只记录身份与范围，既不决定写什么，也不授予边界之外的读取权限。
- **采集：** 把文档正文及嵌入资源保存为可审计快照。代码仓库按固定提交读取，无需采集。
- **基线：** 已批准页面所依据的来源版本。更新时 Context 将新版本与基线对比，只修订受影响页面并前移基线（[更新知识](../../sop/updates-and-versions/updating-knowledge.md)）。
- **笔记与会话：** 整理过的摘录/观察（**笔记**）和保存下来的对话摘要（**会话**），可直接导入并作为一等证据使用（[笔记与会话摘要](../../sop/registering-sources/notes.md)）。
<!-- /context:section -->

<!-- context:section id="indexers" -->
## 需求与 Indexer

- **需求（`src/indexers.yaml`）：** 记录目标读者、必须回答的问题以及授权读取的来源。
- **Indexer：** 专精某一类来源（代码、文档、笔记或会话）的 Agent Skill，负责读取证据并撰写可溯源页面。Context 内置了一批默认 Indexer，团队也可自定义；Agent 在规划时挑选合适的 Indexer。参见 [内置 Indexer](../../sop/custom-indexers/community-indexers.md) 和 [Indexer 体系](../../architecture/knowledge/indexer-system.md)。
<!-- /context:section -->

<!-- context:section id="start-report" -->
## 开工报告与全托管模式

- **开工报告：** 开始实质性新工作前，Agent 抽样调研来源并提交范围、拟用 Skill 与首批页面计划。确认后才开始写；影响范围的歧义会先向你提问而不是猜测（[确认开工报告](../../sop/planning-and-production/start-reports.md)）。
- **全托管模式：** 默认情况下你还需审核结构和候选页面。当你为某次任务明确授权全托管模式时，Agent 会代为执行可委托的审核决定并汇报结果——但仅限人工的决定和开工报告依然会暂停等你确认（[全托管模式](../../sop/planning-and-production/managed-mode-and-review-policy.md)）。
<!-- /context:section -->

<!-- context:section id="candidates" -->
## 候选、审核与已批准的知识

1. **候选：** Agent 提交的草稿，已绑定源码行号并通过覆盖度与过期校验。
2. **审核：** 展示可读标题、路径、摘要与改动对比。批准后落为 `knowledge/` 下的持久 Markdown；拒绝则退回重写（拒绝状态仅存在临时账本中，`knowledge/` 只存已批准页面）。
3. **应用与重建：** 一轮结束时，已批准页面写入 `knowledge/`，引用与清单刷新，已配置的知识包和站点重新构建，Agent 将知识工作区提交到 Git。

**证据链与导航（刻意分离）：**

- **证据链与 `knowledge/structure.yaml`：** 每个小节都引用精确来源位置，构成 [证据链](../../architecture/knowledge/evidence-chains.md)。每次应用已批准页面时都会刷新 `knowledge/structure.yaml`，记录全部文章、小节及引用。
- **知识地图（`src/knowledge-map.yaml`）：** 控制文档站如何分组和排序页面。在知识地图中移动页面绝不会改变其 URL。
<!-- /context:section -->

<!-- context:section id="packages" -->
## 知识包与站点

**构建**把已批准知识编译为一种或多种产物：Agent 知识包、静态文档站或 LLM 文档。每次构建都会生成清单，把分发文件映射回知识工作区。详见 [知识包与站点构建](../../architecture/context/packages-and-sites.md)。
<!-- /context:section -->

<!-- context:section id="route" -->
## 工作流如何选择下一步

流程未异常中断时，可先跳过本节：

- **Facts（事实）：** CLI 直接从工作区观察到的状态——对话中的口头声称不算完成证据。
- **Route（路径）：** 根据 Facts 选出的唯一下一步动作，附带必读规范与完成契约。
- **Gate（闸门）：** 需要人工判断或额外授权的暂停点（例如确认开工报告或审核报告）。

正因每一步都从工作区 Facts 重新计算而非依赖 Agent 记忆，任务才能随时安全中断并恢复。详见 [工作流运行](../../architecture/context/workflow-execution.md)。
<!-- /context:section -->
