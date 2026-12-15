---
title: 工作流概览
description: Context 任务的五个步骤、需要你做出的两个决定，以及为什么可以随时中断和恢复。
translation:
  locale: zh-CN
  artifact_ref: db32d01a-0cfe-494c-bfc0-644be1583c78
  source_digest: c60bd5b03efcb72bde15d7a42a27851ac3faf6cfdeb8b72b8e132fcb4a84ee0b
  translated_at: 2026-12-15T11:56:37.347Z
---

# 工作流概览

<!-- context:section id="steps" -->
## 五个步骤，两次人工拍板

每台机器只需安装一次 Context（[安装](installation.md)）。之后无论是整理一个文档目录还是多个代码仓库，每个 Context 任务都走相同的五个步骤：你用自然语言把控方向，Agent 按 CLI 返回的工作流逐步执行。

```mermaid
flowchart LR
  s1["1 初始化"] --> s2["2 调研与计划"]
  s2 -->|"决定 1：确认<br/>开工报告"| s3["3 生产"]
  s3 --> s4["4 审核"]
  s4 -->|"修订"| s3
  s4 -->|"决定 2：批准"| s5["5 构建与提交"]
```

| 步骤 | 你要做什么 | 后台发生什么 |
| --- | --- | --- |
| **1. 初始化** | 让 `/c4a:context` 在指定目录创建工作区 | CLI 创建知识工作区，并把 Agent 指引写入 `AGENTS.md` |
| **2. 调研与计划** | 说明知识目标、来源与期望产物，并回答澄清问题 | Agent 登记来源、调研材料，提交**开工报告**（已确认范围、计划页面、预期产物）——**你的第一个决定** |
| **3. 生产** | 等待进度，或随时要求本地预览 | Agent 撰写绑定来源证据的页面，并按任务总数汇报进度 |
| **4. 审核** | 阅读审核报告，批准、拒绝或批注修改——**你的第二个决定** | 已批准页面落为 `knowledge/` 下持久保存的 Markdown |
| **5. 构建与提交** | 确认知识包与站点等产物 | Context 校验证据并构建产物；Agent 把知识工作区提交到 Git |

想看每一步的具体示例说法？直接看 [快速开始](quick-start.md)。
<!-- /context:section -->

<!-- context:section id="loop" -->
## 随时中断，随时续跑

每一个下一步都由**工作区的实际状态**决定，而非对话记忆。每次操作后，CLI 都会重新观察工作区并返回当前步骤、必读规范和精确命令。哪怕关闭对话隔几天再调用 `/c4a:context`，也能精准从断点续跑。详见 [工作流运行](../../architecture/context/workflow-execution.md)。
<!-- /context:section -->

<!-- context:section id="durations" -->
## 预期耗时与 Token 消耗

生产是耗时最长的阶段，平均**每个写作任务约一分钟**。写作过程中随时可以要求在浏览器本地预览。**开工报告**和**审核报告**是你影响产出的两个最关键节点。

**经验耗时与成本参考（基于真实生产数据）：**

| 场景 | 典型消耗 / 成本 |
| --- | --- |
| **首次构建（约 200 篇文档）** | 输入约 600M tokens（约 97% 缓存命中）+ 输出约 6M tokens；按 Opus 5.5 API 计费平均约 **$1–2 / 篇**，使用订阅额度（如 Claude 或 GPT Max 20）可降至约 **20%** |
| **单页增量更新** | 每次约 **$0.1–0.2** |
| **日常提问作答** | 平均每次约 **$0.2–0.3**（对比数据见 [知识测评 vs LLM-Wiki](../../architecture/benchmark/knowledge-retrieval.md)） |

> **省成本实践：** 建议用本地订阅额度完成首次全量构建并将知识工作区推送到 Git，后续日常补充和增量更新再放到远程执行。
<!-- /context:section -->

<!-- context:section id="lanes" -->
## 同一工作区的三种用法

上面的五步对应首轮生产。另外两条路径复用同一个工作区：

- **更新：** 构建只是完成当前已批准版本，不会冻结工作区。代码或文档变更时，新一轮只重新打开受影响页面（[知识的持续更新](../../architecture/knowledge/keeping-knowledge-current.md)）。
- **提问：** `/c4a:context-inspect-search` 基于知识包或工作区已批准知识回答问题，并把每条结论追溯回原始来源。

下一步：[安装](installation.md)。
<!-- /context:section -->
