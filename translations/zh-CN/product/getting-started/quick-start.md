---
title: 快速开始
description: 创建 Context 知识工作区，登记一个仓库和一个文档目录，把第一批审核通过的页面构建成知识包和站点，并提出第一个问题。
translation:
  locale: zh-CN
  artifact_ref: a5f433c5-3840-4ddf-8306-59b6a59e4dac
  source_digest: b3d56554b2e9849915e210c514eb8b189f8673b51104eaebf7a84e7e4b237842
  translated_at: 2026-12-15T11:56:37.347Z
---

# 快速开始

<!-- context:section id="goal" -->
只需六个简短步骤，就能把一个代码仓库和一个本地文档目录整理成已批准的 Agent 知识包与可浏览的文档站——你只需用自然语言下达指令，Agent 会在后台运行工作流命令。

**开始前：** 请先完成 [安装](installation.md)（Node.js 20+、用于安装工作区依赖的 Bun，以及 Context CLI 与插件），并重启 Agent 宿主使入口生效。
<!-- /context:section -->

<!-- context:section id="init" -->
## 1. 创建知识工作区

告诉 Agent 工作区放在哪里、整理什么内容、面向哪些读者：

```text
/c4a:context 请在 ./context 创建一个 Context 知识工作区，整理我们的组件库和产品文档。
读者是刚开始使用这个组件库的前端开发者。
```

Agent 会创建目录并运行 `bun install`，生成如下结构：

```text
context/
├── AGENTS.md       # 给 Agent 的工作指引
├── src/            # 来源、阶段和知识包声明
├── sources/        # 已登记的来源和采集到的证据
├── knowledge/      # 已批准的知识（初始为空）
├── dist/           # 构建产物（Git 忽略）
└── .tmp/           # 运行状态和报告（Git 忽略）
```
<!-- /context:section -->

<!-- context:section id="register" -->
## 2. 指定来源

说明要纳入的仓库或目录，以及需要跳过的部分：

```text
代码请使用 ../component-lib，产品文档使用 ../docs。
已经废弃的 v1 文件夹就不纳入了。
```

Agent 会登记每条来源边界。登记只界定范围，此时不会开始写作。

> **Monorepo 提示：** 把范围收敛到读者真正关心的包或服务，能节省阅读时间与 token；但不要只因为文件名显得旧就盲目排除。
>
> 要为跨仓库或整个业务域建设大型知识库？请先看 [分阶段规划大型项目](../../sop/planning-and-production/planning-large-projects.md)。
<!-- /context:section -->

<!-- context:section id="plan" -->
## 3. 确认开工报告

Agent 会抽样阅读代表性材料，就可能改变范围的问题向你确认，记录读者目标，然后给出**开工报告**，包含：

- 已确认的来源与排除项
- 将选用的 Indexer 技能
- 计划产出的首批页面及其在文档目录中的位置

在你确认之前不会写入任何页面。想调整计划直接在对话里说即可，例如 *“合并两个 API 页面”* 或 *“增加一个故障排查页面”*。详见 [确认开工报告](../../sop/planning-and-production/start-reports.md)。
<!-- /context:section -->

<!-- context:section id="produce" -->
## 4. 让 Agent 写作，然后你来审核

确认后，Agent 逐页起草并绑定精确的文件与行号引用，提交进行覆盖度与过期检查。平均每个写作任务耗时约**一分钟**；Agent 会按总任务数汇报进度，你也可以随时要求本地浏览器预览。

写作完成后，Context 会生成**审核报告**，展示每页标题、路径、摘要与正文。你可以直接批准、拒绝或留下修改意见：

```mermaid
flowchart LR
  write["Agent 写作页面"] --> review["你来审核"]
  review -->|"修订"| write
  review -->|"批准"| kn["knowledge/"]
  kn --> build["构建"]
  build --> kb["dist/component-kb/"]
  build --> site["dist/component-site/"]
```

通过审核的页面会作为持久 Markdown 落入 `knowledge/`；被拒绝或带批注的页面会回到写作阶段。详见 [阅读审核报告](../../sop/review-and-revision/reading-review-reports.md)。

> **中途被打断了？** 直接关闭对话，改天回到工作区再次运行 `/c4a:context` 即可。它会直接从工作区记录的状态续跑，已完成的工作不会重做。
<!-- /context:section -->

<!-- context:section id="build" -->
## 5. 构建知识包和站点

对于新工作区，Agent 默认建议并同时构建两类产物：

- **`dist/component-kb/`**——供 Agent 安装和查询的知识包
- **`dist/component-site/`**——供人浏览、自带本地搜索的静态文档站

想看站点效果，直接说 *“在本地预览站点。”* 产物配置位于 `src/index.ts`（定制方法见 [知识包](../../sop/outputs-and-sites/knowledge-packages.md)）。本轮结束时，Agent 会把知识工作区提交到 Git，方便后续审查、版本管理和增量刷新。
<!-- /context:section -->

<!-- context:section id="ask" -->
## 6. 提出第一个问题

立即验证刚产出的知识：

```text
/c4a:context-inspect-search Button 组件是如何处理加载状态的？请引用代码。
```

回答会同时引用已批准页面和背后的源码行号。如果发现知识缺口，直接把缺口反馈给 `/c4a:context` 作为下一轮目标即可。
<!-- /context:section -->

<!-- context:section id="next" -->
## 下一步

- **理解人机分工：** 阅读 [与 Agent 协作](../../sop/planning-and-production/working-with-agents.md)。
- **保持知识新鲜：** 代码或文档更新时告诉 `/c4a:context` 变了什么，只会重新打开受影响页面（[更新知识](../../sop/updates-and-versions/updating-knowledge.md)）。
- **随规模整理结构：** 让 Agent 提案更清晰的目录与标题层级（[大规模重组](../../sop/review-and-revision/reorganizing-at-scale.md)）。
- **查看全部入口与常用提示词：** 参见 [命令与技能](commands-and-skills.md) 或 [分阶段规划大型项目](../../sop/planning-and-production/planning-large-projects.md)。
<!-- /context:section -->
