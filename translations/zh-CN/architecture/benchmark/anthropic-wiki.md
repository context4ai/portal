---
title: 知识测评 vs Anthropic Wiki
description: 在同样的文档、题目、模型和裁判下，比较 Context 与 Anthropic Managed Agents 快速入门示例中的知识
  Wiki：两者在作答和建库上有哪些差别，以及这些结果不能说明什么。
translation:
  locale: zh-CN
  artifact_ref: sha256:4533dcd9a6e0b5df1fbf6a48461a189a463cd44391b700870a8bb7f6a95f659b
  source_digest: 230dbf167ee5a25c8c2c87ee5185783eebb40bf9938b297fac53ec8c7886adab
  translated_at: 2026-12-01T16:38:28.159Z
---

# 知识测评 vs Anthropic Wiki

<!-- context:section id="summary" -->
## 结果速览

Anthropic 为 Managed Agents 发布了一个知识 Wiki 快速入门示例：由主 Agent 带着许多子 Agent 把一组文档抽取成由小文件互相链接的 Wiki，再由分析 Agent 根据它回答问题。本测评用同一批文档分别建成 **Anthropic Wiki** 和 **Context** 知识包，让 Agent 用相同的模型基于两边回答相同的问题，并由同一个裁判评分。

- **Anthropic Wiki**：`anthropics/claude-quickstarts` 中 commit 4a4224b 的 `managed-agents/knowledge-wiki` 示例，在本地复现：用 Claude Code 子 Agent 代替 Managed Agents 线程，用一个目录代替记忆库。官方提示词和官方的 25 批切分原样使用。产出是一个包含 179 个 Markdown 文件（1.07 MB）的 Wiki。
- **Context**：社区版 `@c4a/context` 0.7.109。产出是 14 篇已审核的知识页面，以 26 个文件（450 KB）的知识包交付。

两边各由一个 Claude Sonnet 5.5 主会话带 Claude Haiku 5.5 子 Agent 建库一次。之后每道题在每边由 Haiku 和 Sonnet 各回答 3 次，共 120 个答案，由 Claude Opus 5.5 裁判盲评：

| 方案 · 作答模型 | 主分 | 完全解决 | 部分解决 | 实质错误 | 每题成本 | 每题耗时 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Anthropic Wiki · Haiku | 97.4 | 25 / 30 | 3 | 2 | \$0.0106 | 36.5 秒 |
| Context · Haiku | 96.0 | 22 / 30 | 4 | 4 | \$0.0073 | 28.0 秒 |
| Anthropic Wiki · Sonnet | 96.9 | 24 / 30 | 2 | 4 | \$0.1024 | 23.8 秒 |
| Context · Sonnet | 96.9 | 26 / 30 | 2 | 2 | \$0.1019 | 25.1 秒 |

| 建库 | Anthropic Wiki | Context |
| --- | ---: | ---: |
| 耗时 | 48.8 分钟 | 62.2 分钟 |
| Haiku 子 Agent | 52 | 23 |
| 成本 | \$13.26 | \$12.72 |

主要有四点结论：

1. **准确率持平。** 每边 60 个答案中，Anthropic Wiki 完全解决 49 个，Context 48 个，两边各有 6 个实质错误，没有未解决的答案。按题配对的差值（Context − Anthropic Wiki）Haiku 为 −1.4 ± 6.0，Sonnet 为 0.0 ± 2.8（95% 区间），哪一边都不占优。
2. **两边错在不同的题上。** Context 的错误主要在 q10：题目禁止点名个人，有四个答案点了名。Anthropic Wiki 的错误主要在 q03：点名个人，或把已被取代的 \$44.00 价格当成现价。最能拉开差距的是 q04：它问 FY2025 收入，而公司 2024 年 10 月私有化后不会再有这个数。所有答案都说明拿不到这个数，但 Context 的答案 6 次都没给出原因，Anthropic Wiki 漏了 3 次。
3. **用 Haiku 作答时，Context 每题便宜 31%，快约 8.5 秒。** 用 Sonnet 时两边每题都是 \$0.102，耗时也差不多。
4. **建库成本相近，Context 更慢。** Context 用的子 Agent 不到一半，但多花了 13 分钟。

[测评网站](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/overview)用中英文公开了每个答案、裁定和证据；[Context 建出的知识站点](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/)展示了 Context 作答所依据的知识；[代码仓库](https://github.com/context4ai/benchmark-context-vs-anthropic-wiki)包含语料、提示词、会话记录和脚本。
<!-- /context:section -->

<!-- context:section id="setup" -->
## 测评是怎么做的

- **语料。** 使用示例的核心资料，与官方建库记录相同的 10 份文档：8 份关于 Squarespace 私有化交易的公开 SEC EDGAR 文件（两份 10-K、一份 10-Q、年度委托书、合并委托书和三份 8-K），以及 2 份标明为合成数据的笔记。全部原样使用。
- **题目。** 为了公平，测评只保留官方示例公开的 10 道题（4 道演示题和 6 道留出题），判定标准依据其笔记整理，不另外加题。示例自己的 21 题测评集和评分标准没有公开。复现本测评时，可以自行增加题目。
- **建库。** Anthropic Wiki 一侧运行官方提示词：25 个抽取器、1 个解析器、25 个分析器和 1 个整理器，都是 Sonnet 主会话下的 Haiku 子 Agent。Context 一侧由 Sonnet 会话运行 Context 工作流，配 9 个记笔记和 14 个起草的 Haiku 子 Agent；规划和审核闸门交由该会话处理。两边在同一天、同一个 Claude Code 环境中建库。
- **作答。** 每个答案都由一个全新的子 Agent 用相同的分析提示词作答，只有描述知识的那一段不同。Context 一侧按 Context 的查询流程（`context-inspect-search`）读取本地文件。它可以追溯已登记的来源文档，但 120 个答案都没有用到。
- **评分。** Claude Opus 5.5 裁判不了解两个系统的任何背景，对匿名答案逐条判定 PASS 或 FAIL。主分是通过的必选条件（含引用）所占比例，先对每题的 3 个答案取平均，再对 10 道题取平均。每个答案还会得到一个等级：完全解决、部分解决、实质错误或未解决。
- **成本。** 根据会话记录中的 Token 数，按官方标价计算。

[评分页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/scoring)给出了判定标准、错误规则和评分期间做出的四项裁定；[复现页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/reproduce)说明了如何重新运行。
<!-- /context:section -->

<!-- context:section id="answering" -->
## 为什么 Context 作答读得少

Context 一侧的 Haiku 答案平均调用工具 6.3 次，对方是 7.5 次；读取知识 31 KB，对方 56 KB；提示 Token 约 19.9 万，对方约 29.4 万。差别来自知识的组织方式：14 篇 17–32 KB 的主题页面把一道题需要的事实集中在一两处，而 Wiki 把它们分散在 179 个文件里，光索引就有 40 KB。

用 Sonnet 时差距消失：两边每题都是 \$0.102，耗时 24–25 秒。两边每个答案 52%–67% 的成本都花在全新子 Agent 固定的缓存写入上，这也是这里的绝对成本是示例自身数据 1.6–1.9 倍的原因。[作答页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/toolcalls)给出了调用明细。

错误多半在于没遵守题目的附加要求，而不是数字算错。除了点名个人（Anthropic Wiki 2 次，Context 4 次）和价格已被取代（Anthropic Wiki 2 次），两边各有一次“声称没有”（资料里有这个事实，却说拿不到）和一次其他事实错误。[准确率页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/results?s=evidence)逐一列出了证据。
<!-- /context:section -->

<!-- context:section id="building" -->
## 为什么 Context 建库更慢，多花的时间换来什么

Anthropic Wiki 建库时把语料读两遍，一遍抽取、一遍分析，子 Agent 同时写入共享文件，编辑经常冲突并重试。Context 只读一遍语料，整理成笔记，先规划文章，再根据笔记起草。两边最终的建库成本相近：\$12.72 对 \$13.26。

Context 用了 62.2 分钟，对方 48.8 分钟，因为它的步骤依次执行。约 8 分钟用于采集来源、审核、记录版本和打包，Anthropic Wiki 的建库没有这些步骤。其余时间大多花在四个起草批次上：每批起草后，先对照冻结的来源快照校验引用，提交后下一批才开始。批次并行没有尝试。

多花的时间换来的是团队持续维护知识所需的东西：

- 每一节都引用来源的行范围，批次被接受前先对照冻结快照校验；
- 文章先规划，再分批起草，经审核批准后才成为知识；
- 由知识地图控制导航，每次发布都有版本号和更新日志；
- 产出是带查询技能的知识包，附有清单，把每个文件对应回已批准的知识及其来源。

Anthropic Wiki 的建库直接写入记忆目录，没有闸门、版本、打包或引用校验。[建库页面](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/build?s=slower)给出了时间分布。
<!-- /context:section -->

<!-- context:section id="limits" -->
## 这些结果不能说明什么

- **显著差异。** 每边只建库一次、只有一个领域，公开的 10 道题大多答到满分：其中 9 道两边几乎都答对。区间很宽，结果只是探索性的。
- **官方评分标准。** 它没有公开；本测评的判定标准依据示例的笔记整理，评分期间的裁定与答案要点一起记录。
- **经过校准的评分。** 所有答案由同一个模型裁判评分，没有人工校准。两边的引用格式不同，评分无法做到完全盲评。
- **Managed Agents 下的数据。** Anthropic Wiki 一侧运行在 Claude Code 子 Agent 上，而不是 Managed Agents 运行时，因此绝对耗时和成本不能与示例自身的数据（其建库记录为 23 分钟、\$16.02）比较。两边在同一环境中运行，相互之间的比较仍然成立。示例自己的测评使用不同的题目、标准和裁判，分数也不能与这里的直接比较。
- **文本以外的 Context。** 为了与示例的测评范围一致，本测评只用到 Context 的文本处理能力。代码仓库、在线文档、笔记和会话摘要不在范围内；基于生产代码库的测评见 [知识测评 vs LLM-Wiki](knowledge-retrieval.md)。
<!-- /context:section -->
