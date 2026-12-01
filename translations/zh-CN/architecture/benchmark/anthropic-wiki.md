---
title: 知识测评 vs Anthropic Wiki
description: 用同一批文档分别建成 Context 知识库和 Anthropic Managed Agents 快速入门示例中的知识 Wiki，让
  Agent 回答相同的问题，比较两者的表现。
translation:
  locale: zh-CN
  artifact_ref: sha256:4533dcd9a6e0b5df1fbf6a48461a189a463cd44391b700870a8bb7f6a95f659b
  source_digest: 3cd93a449662fa195a900c3eef29ecd09caf9ebef0150426c203133f43354edc
  translated_at: 2026-12-01T16:47:25.077Z
---

# 知识测评 vs Anthropic Wiki

<!-- context:section id="background" -->
## 背景

完整的测评结果，包括每个答案、每项裁定和证据（中英文），都在 **[测评网站](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/overview)** 上。本页说明比较了什么，以及得出了什么结论。

Anthropic 的 Managed Agents 示例中有一个知识 Wiki 快速入门：主 Agent 把一组文档交给许多子 Agent，由它们抽取成由许多小文件组成的 Wiki，包括实体、关系、指标和待解问题，外加一份索引和一份风险提示汇总。之后由分析 Agent 根据这份 Wiki 回答问题。它是“把文档整理成供 Agent 作答的知识”的一个参考设计，因此很适合拿来与 Context 对照。

本测评用同一批文档分别建成两种知识库，让 Agent 基于两边回答相同的问题：

- **Anthropic Wiki**：在本地运行该示例（`anthropics/claude-quickstarts` 中 commit 4a4224b 的 `managed-agents/knowledge-wiki`），使用官方提示词和官方的 25 批文档切分。用 Claude Code 子 Agent 代替 Managed Agents 线程，用一个目录代替记忆库。建库产出一个包含 179 个 Markdown 文件（1.07 MB）的 Wiki。
- **Context**：社区版 `@c4a/context` 0.7.109。建库产出 [14 篇已审核的知识页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/)，以 26 个文件（450 KB）的知识包交付。

文档是该示例自己的核心资料：8 份关于 Squarespace 私有化交易的公开 SEC 文件，以及示例中标明为合成数据的 2 份笔记。题目是示例公开的关于这笔交易的 10 道题。
<!-- /context:section -->

<!-- context:section id="setup" -->
## 测评是怎么做的

**两边条件相同。** 两个知识库都只建一次，在同一天、同一个 Claude Code 环境中，由 Claude Sonnet 5.5 主会话带 Claude Haiku 5.5 子 Agent 完成。Anthropic Wiki 一侧是示例的 25 个抽取器、1 个解析器、25 个分析器和 1 个整理器；Context 一侧由 9 个子 Agent 从文档中整理笔记、14 个子 Agent 起草文章，主会话负责规划和审核。

**题目。** 为了公平，测评只保留示例公开的 10 道题（4 道演示题和 6 道留出题），判定标准依据示例的笔记整理，不另外加题。示例更大的 21 题测评集及其评分标准没有公开。复现本测评时，可以自行增加题目。

**作答。** 每边的每道题都由 Haiku 和 Sonnet 各回答 3 次，共 120 个答案。每个答案都由一个全新的子 Agent 用相同的分析提示词作答，只有描述知识的那一段不同。Context 一侧按 Context 的查询流程（`context-inspect-search`）读取本地文件；它可以追溯已登记的来源文档，但 120 个答案都没有用到。

**评分。** Claude Opus 5.5 裁判不了解两个系统的任何背景，对匿名答案逐条评判。主分是答案通过的必选条件（含引用）所占的比例，满分 100。每个答案还会得到一个等级：完全解决、部分解决、实质错误或未解决。成本根据会话记录中的 Token 数，按官方标价计算。

[评分页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/scoring)给出了判定标准、错误规则和评分期间的裁定；[复现页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/reproduce)说明了如何重新运行。
<!-- /context:section -->

<!-- context:section id="results" -->
## 结果

### 准确率持平

两个知识库几乎都答好了每道题。每边 60 个答案中，Anthropic Wiki 完全解决 49 个，Context 48 个，两边各有 6 个实质错误，没有未解决的答案。

| 方案 · 作答模型 | 主分 | 完全解决 | 部分解决 | 实质错误 |
| --- | ---: | ---: | ---: | ---: |
| Anthropic Wiki · Haiku | 97.4 | 25 / 30 | 3 | 2 |
| Context · Haiku | 96.0 | 22 / 30 | 4 | 4 |
| Anthropic Wiki · Sonnet | 96.9 | 24 / 30 | 2 | 4 |
| Context · Sonnet | 96.9 | 26 / 30 | 2 | 2 |

逐题比较主分（Context 减 Anthropic Wiki），Haiku 的差值为 −1.4 ± 6.0，Sonnet 为 0.0 ± 2.8（95% 置信区间），哪一边都不占优。10 道题中有 9 道两边几乎都答对，差距很难显现。

### 两边错的地方不同

错误多半在于没有遵守题目的附加要求，而不是数字算错：

- **题目要求不点名个人却点了名**：Context 4 个答案，都在 q10；Anthropic Wiki 2 个，在 q03。
- **把已被取代的 \$44.00 价格当成现价**：Anthropic Wiki 2 个答案，在 q03。
- **资料里有的事实却说拿不到**：两边各 1 个。
- **其他事实错误**：两边各 1 个。

最能拉开两边差距的是 q04，它问 FY2025 收入。公司在 2024 年 10 月完成私有化后不会再有这个数，所有答案都说明了这一点。但判定标准还要求说出原因，即需要交割后的财报；Context 的答案 6 次都漏了，Anthropic Wiki 漏了 3 次。[准确率页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/results?s=evidence)逐一列出了每个错误及其证据。

### 用 Haiku 作答时，Context 更省

| 方案 · 作答模型 | 每题成本 | 每题耗时 |
| --- | ---: | ---: |
| Anthropic Wiki · Haiku | \$0.0106 | 36.5 秒 |
| Context · Haiku | \$0.0073 | 28.0 秒 |
| Anthropic Wiki · Sonnet | \$0.1024 | 23.8 秒 |
| Context · Sonnet | \$0.1019 | 25.1 秒 |

用 Haiku 作答时，Context 每题便宜 31%，快约 8.5 秒。用 Sonnet 时两边成本相同，每题都是 \$0.102，耗时也差不多。

### 建库成本相近，Context 更慢

| 建库 | Anthropic Wiki | Context |
| --- | ---: | ---: |
| 耗时 | 48.8 分钟 | 62.2 分钟 |
| Haiku 子 Agent | 52 | 23 |
| 成本 | \$13.26 | \$12.72 |

Context 用的子 Agent 不到一半，成本略低，但多花了 13 分钟。
<!-- /context:section -->

<!-- context:section id="answering" -->
## 为什么 Context 作答读得少

Context 一侧的 Haiku 答案平均调用工具 6.3 次，对方是 7.5 次；读取知识 31 KB，对方 56 KB；提示 Token 约 19.9 万，对方约 29.4 万。差别来自知识的组织方式：Context 的 [14 篇主题页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/)每篇 17–32 KB，把一道题需要的事实集中在一两处；Wiki 则把这些事实分散在 179 个文件里，光索引就有 40 KB。

用 Sonnet 时差距消失。两边每个答案 52%–67% 的成本都是启动全新子 Agent 的固定开销，这也是这里的绝对成本是示例自身数据 1.6–1.9 倍的原因。[作答页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/toolcalls)给出了工具调用的明细。
<!-- /context:section -->

<!-- context:section id="building" -->
## 为什么 Context 建库更慢，多花的时间换来什么

Anthropic Wiki 建库时把文档读两遍，一遍抽取、一遍分析，子 Agent 同时写入共享文件，编辑经常冲突并重试。Context 只读一遍文档，整理成笔记，先规划文章，再根据笔记起草。

Context 的步骤依次执行。约 8 分钟用于采集来源、审核、记录版本和打包，Anthropic Wiki 的建库没有这些步骤。其余时间大多花在四个起草批次上：每一批起草后，先对照冻结的来源快照校验引用，下一批才开始。批次并行没有尝试。

多花的时间换来的，是团队在知识持续变化时保持其正确所需的东西：

- 每一节都引用来源的行范围，批次被接受前先对照冻结快照校验；
- 文章先规划，再分批起草，经审核批准后才成为知识；
- 由知识地图控制导航，每次发布都有版本号和更新日志；
- 产出是带查询技能的知识包，附有清单，把每个文件对应回已批准的知识及其来源。

Anthropic Wiki 的建库直接写入记忆目录，没有闸门、版本、打包或引用校验。[建库页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/build?s=slower)给出了时间分布，[Context 建出的知识站点](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/)展示了建库的结果。语料、提示词、会话记录和脚本都在[代码仓库](https://github.com/context4ai/benchmark-context-vs-anthropic-wiki)里。
<!-- /context:section -->
