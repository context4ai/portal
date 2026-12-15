---
title: 提问
description: 针对知识工作区或已安装的知识包向 Agent 提问，学会如何措辞让回答更精确，并获得注明每个论断出处的回答。
translation:
  locale: zh-CN
  artifact_ref: cb25b77b-565d-4c73-bebb-004762a36038
  source_digest: 8342faf2d5e7c889c9ad87f1c1966ff135b7b24f7c183b08bf1324cfd3f5dc41
  translated_at: 2026-12-15T11:56:37.347Z
---

# 提问

<!-- context:section id="goal" -->
`/c4a:context-inspect-search`（Cursor 为 `/c4a-context-inspect-search`）会**优先从已批准知识作答**，**仅当**知识留下可能改变结论的缺口时才沿证据链回读原始文档或固定提交代码。每条回答都严格只引用实际读过的内容。

```mermaid
flowchart LR
  q["问题"] --> k["搜索已批准的知识<br/>或知识包"]
  k -->|足够| a["附带引用的回答"]
  k -->|关键缺口| s["按固定版本<br/>追溯已记录的来源"]
  s --> a
  a -.->|知识缺失或过时| u["建议更新<br/>仅在你接受后开始"]
```
<!-- /context:section -->

<!-- context:section id="ask" -->
## 用自然语言提问

```text
/c4a:context-inspect-search 服务商已经确认退款了，为什么状态还停留在
pending？请引用相关代码。
```

> **完全只读：** 提问绝不改动来源、已批准页面、进行中任务或本地检出，也绝不为了回答触发构建。
<!-- /context:section -->

<!-- context:section id="modes" -->
## 三种接入方式

| 使用方式 | 需要准备什么 | 适用场景 |
| --- | --- | --- |
| **在知识工作区中** | 已安装 Context + 工作区目录 | 负责生产或维护该知识的团队 |
| **基于知识包** | 已安装 Context + 构建好的知识包目录 | 消费其他团队维护的知识（[在 Agent 中使用知识包](using-packages-in-agents.md)） |
| **通过 Source Graph MCP** | 只需 MCP 连接 + 检索提示词 | 零安装直接查询团队知识与代码（[在 Agent 中通过 MCP 查询](querying-via-mcp.md)） |

前两种由 Context 查询 Skill 驱动（自带结构化导航、证据链追溯与缺口更新建议）；纯 MCP 方式则依靠检索提示词保持同样的“先知识、按需查代码、始终附出处”优先级，不含 Skill 导航或更新建议。

安装了查询 Skill 时，宿主或 Bot 还可配置先读哪类材料，以及代码通过远程只读服务（如 Source Graph）还是本地检出读取（[构建知识服务](../knowledge-service-agent/building-a-knowledge-service.md#configuring-the-bot) · [选择 Context 读取代码的方式](../source-graph/connecting.md#choose-how-context-reads-code)）。
<!-- /context:section -->

<!-- context:section id="good-questions" -->
## 问出精准答案的四个技巧

- **问题具体：** 指明你关心的具体行为、报错文本或规则，不要笼统问整个领域。
- **限定模块或任务：** 例如 *“在 refunds 模块中……”* 或 *“我正在给……加重试”*，可大幅降低检索噪声。
- **据此行动时要求附出处：** 加上 *“请引用代码”* 或 *“附上页面链接”*。
- **顺着缺口追问：** 若回答提示某处未覆盖，可让 Agent 核查原来源或提议一次增量更新。

```text
/c4a:context-inspect-search 在 billing-service 的 invoicing 模块中，
创建发票时税务查询超时会发生什么？请引用代码和相关的知识页面。
```
<!-- /context:section -->

<!-- context:section id="search" -->
## 后台如何检索

- 结合业务术语、代码符号与同义词搜索已批准页面，按实际匹配度而非文件名选页，并连同适用条件一并阅读。
- 零命中时放宽检索词、结果过多时收窄范围（单次未命中绝不等于不存在）。
- 仅当存在可能改变结论的实质缺口时，才回读**知识所引用的精确版本**（而非 `main` 分支最新代码）；某个来源不可读只影响依赖它的结论。
- 只要已批准知识已经给出完整答案，就不拉取代码或逐一核查无关来源。
<!-- /context:section -->

<!-- context:section id="answer" -->
## 回答长什么样

回答**结论先行**并紧跟前提与边界条件；复杂问题还会说明机制并附简短核验摘录，清晰区分代码实现、契约声明、测试、运行时观察与推断。

引用直指实际核验过的工件（固定版本源文件、站点文章、原始文档）；没有可用 URL 时则给出可核验路径、符号和短摘录。*(注：站点链接表示工作区对应关系，不代表该版本已经部署上线。)*
<!-- /context:section -->

<!-- context:section id="gaps" -->
## 把知识缺口转为增量更新

缺口始终限定于本次检查范围。当证据显示知识缺失或过期时，Agent 会提议定向更新（受影响页面/缺口、拟改内容、涉及来源），在你确认前绝不启动。详见[从对话中采集](../updates-and-versions/capturing-from-conversations.md)。
<!-- /context:section -->
