---
title: 从对话中采集
description: 当一个问题得出了结论或暴露了缺口，把它保留下来：将对话、文档、代码或合并请求保存为来源，让 Agent 更新受影响的页面。
translation:
  locale: zh-CN
  artifact_ref: d885e8ca-37d8-4ab1-83da-83458e7d9e07
  source_digest: a548c5b048981923d9abb34943bb2f9b65d784d764af41168455b52ff26ae001
  translated_at: 2026-12-15T11:56:37.347Z
---

# 从对话中采集

<!-- context:section id="goal" -->
问答或排障对话里好不容易得出的结论，不沉淀很快就会流失。只要一次对话敲定了长期有效的事实——或暴露出知识缺失/过时——随时可以让 Agent 将其存为来源，并接入标准的[更新](updating-knowledge.md)审核流程。

```mermaid
flowchart LR
  qa["问答或讨论"] --> keep{"值得保留吗？"}
  keep -->|"是"| src["保存为来源<br/>摘要 / 文档 / 代码 / MR"]
  src --> plan["Agent 提出<br/>受影响的页面"]
  plan --> upd["更新与审核"]
  upd --> kb["已批准的知识"]
```
<!-- /context:section -->

<!-- context:section id="when" -->
## 当提问暴露出知识缺口

当[提问](../querying-knowledge/asking-questions.md)发现页面缺失或过时，Agent 会提议具体更新（受影响页面/缺口、拟改内容与涉及来源），并在你同意后把证据带入目标工作区推进。

团队群聊中的知识 Bot 支持完全相同的闭环——参见[在团队聊天中使用 Bot](../knowledge-service-agent/using-the-bot-in-team-chat.md#saving-what-you-learned)。
<!-- /context:section -->

<!-- context:section id="what" -->
## 哪些内容可以直接采集

| 你手头的材料 | 保存为 |
| --- | --- |
| **本次对话敲定的结论** | [会话摘要](../registering-sources/notes.md)（可选关联提交或合并请求） |
| **粘贴文本或摘录** | [笔记](../registering-sources/notes.md) |
| **新文档** | [文档目录](../registering-sources/document-directories.md)或[飞书文档](../registering-sources/lark-documents.md)来源 |
| **代码改动或已合入 MR** | 将已登记[代码仓库](../registering-sources/code-repositories.md)前移到合入提交 |

```text
刚才关于重试次数限制的解释是对的。请把这段对话保存为摘要，关联到合并请求，
并更新受影响的页面。
```
<!-- /context:section -->

<!-- context:section id="how" -->
## 三步执行流程

1. **提炼保存：** 将对话压缩为问题、已确认决策、理由与待决项，绝不保存原始聊天记录。
2. **提案受影响页面：** 列出待修订的现有页面，若建议新建页面会先向你确认。
3. **更新与审核：** 走标准更新流程并把修改页面提交审核。

仅保存来源不触发工作流，可先存着稍后统一更新。代码先更新完后才补录的会话摘要，也能直接触发页面修订而不必重扫代码。
<!-- /context:section -->

<!-- context:section id="boundaries" -->
## 安全边界

- **仅显式采集：** Agent 绝不会自行翻扫历史聊天记录。
- **关联 ≠ 证明或批准：** 关联 MR 既不证明改动已合入或通过测试，也不代表批准任何上游代码改动。
<!-- /context:section -->
