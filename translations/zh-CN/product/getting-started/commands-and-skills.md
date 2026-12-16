---
title: 命令与技能
description: 你在对话中调用的入口、各 Agent 宿主中的写法、最常做工作的示例请求，以及无需输入即可运行的内容。
translation:
  locale: zh-CN
  artifact_ref: 7a07aeaf-a286-43a3-90c8-d04d2a8a0011
  source_digest: f8375825e031452080468680f283c2497de3ddc3905706d2c76654df4b2419e1
  translated_at: 2026-12-15T11:56:37.347Z
---

# 命令与技能

<!-- context:section id="goal" -->
你只需记住**四个对话入口**。其余一切——生命周期 CLI 命令、Indexer 技能和内部工作流步骤——都在后台按工作区当前状态自动选用和运行。

```mermaid
flowchart LR
  you["你，使用自然语言"] --> entry["入口 Skill<br/>/c4a:context 等"]
  entry --> cli["context CLI<br/>当前步骤"]
  cli --> step["工作流步骤 Skill"]
  cli --> idx["Indexer Skill"]
  step --> cli
  idx --> cli
```
<!-- /context:section -->

<!-- context:section id="invoke" -->
## 你调用的入口

| 入口 | 用途 | 示例请求 |
| --- | --- | --- |
| `/c4a:context` | 创建或继续 Context 知识工作区，执行生产、审核、更新与构建 | *“为 ../billing-service 构建经过审核的知识，读者是值班工程师。”* |
| `/c4a:context-plan` | 在写作前分阶段规划大型项目或大范围更新 | *“为这三个仓库和设计文档目录规划知识。”* |
| `/c4a:context-inspect-search` | 基于知识包或已批准知识提问，并附带来源引用 | *“退款是如何重试的？请引用代码。”* |
| `/c4a:context-repo-content` | 引用同一仓库中已维护的文档和自编 Skill，避免重复生产 | *“把 docs/ 和 .agents/skills 登记为仓库内容。”* |

只有 `/c4a:context` 驱动生产。另外三个入口分别负责规划、回答或登记同仓内容，需要写知识时再交回 `/c4a:context`。仓库内容随项目持续演进，知识直接链接到它（参见 [链接已有的文档与 Skill](../../sop/registering-sources/same-repository-docs.md)）。

> **触发规则：** 一旦处于活跃的 Context 对话中，直接接着说即可，无需重复输入入口；普通编码或设计对话绝不会自行启动 Context。要新建自定义 Indexer，直接用自然语言提出（如 *“在 ./skills 中为我们的 RPC 框架创建一个 Indexer Skill”*），`context-indexer-create` 会自动接手，不需要菜单命令。
<!-- /context:section -->

<!-- context:section id="hosts" -->
## 各宿主中的写法

| 宿主 | 写法 |
| --- | --- |
| **Claude Code** | `/c4a:context`、`/c4a:context-plan`、`/c4a:context-inspect-search`、`/c4a:context-repo-content` |
| **Cursor** | `/c4a-context`、`/c4a-context-plan`、`/c4a-context-inspect-search`、`/c4a-context-repo-content` |
| **Codex** | 按名称调用的 Skill：`context`、`context-plan`、`context-inspect-search`、`context-repo-content` |
| **单仓库本地安装**（`context plugin install --local`） | 相同的入口，去掉 `c4a` 插件命名空间 |

安装或升级插件后请重启或刷新宿主，使其加载最新入口。详见 [安装](installation.md)。
<!-- /context:section -->

<!-- context:section id="requests" -->
## 高频日常请求

| 目标 | 可以这样说 | 对应指南 |
| --- | --- | --- |
| **从零开始** | *“在 ./kb 中为……创建一个 Context 知识工作区；读者是……”* | [快速开始](quick-start.md) |
| **追加材料** | *“把 ../docs/refunds 加入来源，并重新规划受影响的部分。”* | [选择添加材料的方式](../../sop/registering-sources/source-batches.md) |
| **修正页面** | *“修订重试页面：上限是五次，不是三次。”* | [修订页面](../../sop/review-and-revision/revising-a-page.md) |
| **跟进发版** | *“billing 仓库发布了新版本；更新受影响的页面。”* | [更新知识](../../sop/updates-and-versions/updating-knowledge.md) |
| **单次任务委托审核** | 为该任务明确授权全托管模式；未授权时仍会停下来请你审核 | [全托管模式](../../sop/planning-and-production/managed-mode-and-review-policy.md) |
<!-- /context:section -->

<!-- context:section id="more-requests" -->
### 进阶场景提示词

将 `<尖括号>` 替换为实际内容。每个请求都是起点——Agent 会先调研、按需追问，并在需要你拍板的节点停下来。

| 场景 | 参考说法 | 执行结果 |
| --- | --- | --- |
| **规划大型项目** | *“为 `<repositories and documents>` 规划一个知识项目。”* | 调研并产出 PLAN 供你审阅（[分阶段规划大型项目](../../sop/planning-and-production/planning-large-projects.md)） |
| **多源冷启动筛查** | *“先探索 `<repositories>`，再对照代码筛查 `<wiki range>` 下的每篇文档。除顶层设计外，跳过自 `<date>` 以来未更新的文档；以 `<document>` 为基准。在任何生产之前，给我一份 PLAN，包含每篇文档的处理决定和三级结构。”* | 只读探索、来源筛查与可审阅 PLAN（[知识库冷启动](../../sop/practices/cold-start.md)） |
| **结构重组** | *“重新调研已批准的知识，提出更直观的目录和标题结构。我确认后再修订。”* | 先提结构方案，确认后再批量修订（[大规模重组](../../sop/review-and-revision/reorganizing-at-scale.md)） |
| **来源发版后更新** | *“来源已升级到 `<version>`。找出受影响的知识并审核更新。”* | 影响评估、定向修订与审核报告 |
| **评测质量** | *“用 `<question set>` 评测当前知识库，按四档评分为每个回答打分，并给出 P50/P90。”* | 带分级评分与耗时指标的评测运行（[评测知识库效果](../../sop/practices/evaluating-your-knowledge-base.md)） |
| **迁移已有知识库** | *“先调研 Context 能做什么，再迁移当前知识库……”* | 完整提示词见 [迁移已有知识库](../../sop/practices/migrating-a-knowledge-base.md) |
| **构建与本地预览** | *“构建知识包和文档站，并给我一个本地预览。”* | 构建并校验本地预览地址；对外发布到托管环境需另行授权 |

**上表关键术语：**

- **PLAN：** 通过 `/c4a:context-plan` 为大型或冷启动项目生成的前置调研报告，生产前供你审阅。
- **基准文档：** 冷启动中你指定的领域权威文档；其他材料或代码与之冲突时，会记录处理决定及理由。
- **审核报告：** 展示草稿或改动页面的交互式 HTML 报告，供你批准或批注（[阅读审核报告](../../sop/review-and-revision/reading-review-reports.md)）。
- **四档评分与 P50/P90：** 回答质量分级标准及中位数 / 第 90 百分位耗时（[测评评分与计时标准](../../sop/practices/evaluation-standard.md)）。
<!-- /context:section -->

<!-- context:section id="automatic" -->
## 自动运行的 Skill

你无需按名称调用以下技能：

- **Indexer Skill**（`context-code-indexer`、`context-markdown-indexer`、`context-note-indexer`、`context-sessions-indexer`）：无命名空间安装，各宿主名称统一；由工作流按来源与需求挑选（安装仅表示可用，不会在所有工作区自动启用）。详见 [内置 Indexer](../../sop/custom-indexers/community-indexers.md)。
- **路由检索：** 当宿主配置把知识提问路由给 `context-inspect-search` 时也会自动运行。
- **工作流步骤 Skill：** 阶段写作、站点翻译、版本记录与卡住任务恢复等步骤，会在工作流走到对应节点时自动触发。

每个 Skill 的触发条件与交接关系见 [技能清单](../reference/context/skills.md)。
<!-- /context:section -->

<!-- context:section id="never" -->
## 你永远不需要手敲的内容

生命周期 CLI 命令（`context source add`、`context review …`、`context build` 等）都由 Agent 按工作流返回的步骤自动执行。你会在进度日志里看到它们，但始终只需描述目标即可。完整命令参考见 [CLI 命令参考](../reference/context/cli-commands.md)。
<!-- /context:section -->
