---
title: 在团队聊天中使用 Bot
description: 团队如何在聊天中与 Context 知识 Bot 协作——问什么、在话题中会看到什么、带来源的回答、保存知识、速度与边界。
translation:
  locale: zh-CN
  artifact_ref: cadb9370-2f17-4d24-8482-f4e4696d0812
  source_digest: c9d413a2657f87a55d0b00ce86c1604b67dec4a6a6915fcdc94198e9fe1e0593
  translated_at: 2026-12-15T11:58:13.979Z
---

# 在团队聊天中使用 Bot

<!-- context:section id="goal" -->
团队群聊中的知识 Bot 运行着你在本地使用的同一套 Context Skills——一个机器人即可同时搞定日常问答、启动知识生产与更新，并在话题里带大家走完审核闭环。服务端搭建见[构建知识服务](./building-a-knowledge-service.md)。
<!-- /context:section -->

<!-- context:section id="asking" -->
## 怎么向 Bot 提问

像问一位通读了团队全部知识的同事一样自然提问：

```text
@Bot 这个知识库涵盖哪些内容？它的网站在哪里？
@Bot 为什么 <feature> 会拒绝 <case>？把定义它的代码和文档给我看看。
@Bot 怎样在我的 Agent 中安装这个知识包？
```

Bot 会先读团队已批准的知识，仅在确有缺口时才查原始代码和文档。精准提问技巧见[提问](../querying-knowledge/asking-questions.md)；在个人 Agent 中安装同一知识包见[在 Agent 中使用知识包](../querying-knowledge/using-packages-in-agents.md)。
<!-- /context:section -->

<!-- context:section id="messages" -->
## 话题里会看到哪些交互

- **三类简洁消息：** **开始**、单条持续就地刷新的**进度**消息（不刷屏）以及**最终结果**。
- **只在真正需要拍板时询问：** 如确认开工报告、选择范围或确认发布，直接给可点选项，无需手输暗号或审批码（[确认开工报告](../planning-and-production/start-reports.md)）。
- **网页审完自动续跑：** 在网站完成 Diff 审核后工作流自动向下推进，无需再回群里回复确认。
- **交付一气呵成：** 提交仓库与发布产物全程连贯完成，仅遇 Diff 审核、权限受阻或意见分歧时暂停。
<!-- /context:section -->

<!-- context:section id="answers" -->
## 可核查的回答与反馈

- **每条回答附可点击出处：** 直达知识页面、带 commit SHA 的代码行与原始文档（绝不只是笼统写“根据知识包”）。
- **点赞 / 点踩反馈：** 与对话上下文一并沉淀，用于持续优化检索效果与提示词。
<!-- /context:section -->

<!-- context:section id="capture" -->
## 随时沉淀结论与触发更新

话题里讨论出值得保留的结论时，直接在同一个话题里让 Bot 收录：

```text
@Bot 把这个话题的结论保存为知识，并把我刚分享的文档也加进去。
```

Bot 会先给计划、跑更新，再发出一份对比当前站点的 Diff 审核报告；你审阅通过或提修订意见后，发布自动完成（[阅读审核报告](../review-and-revision/reading-review-reports.md) · [从对话中采集](../updates-and-versions/capturing-from-conversations.md)）。

你也可以随时请 Bot 做全量或局部更新，或配置带明确范围与升级条件的**定时巡检**（[设置例行更新](../updates-and-versions/scheduled-updates.md)）。
<!-- /context:section -->

<!-- context:section id="speed" -->
## 保持问答响应速度

- **镜像预装：** 在运行时镜像中预装 CLI、知识工作区与知识包，消除冷启动克隆耗时。
- **先知识、后远程查码：** 先查已批准知识，确需核查源码时通过 Source Graph 按提交远程读取而非沙箱克隆（[知识测评 vs LLM-Wiki](../../architecture/benchmark/knowledge-retrieval.md)）。
- **延迟目标：** 常规简单问题 **1 分钟内** 返回答案。
<!-- /context:section -->

<!-- context:section id="boundaries" -->
## 公开 Bot 的安全边界

- **读写角色分离：** 公开访客仅可提问；生产、更新与发布由服务层严格限定仅维护者可操作。
- **零凭据外泄：** 仅读已登记公开来源，所有密钥留在服务端，绝不进入知识、提示词或回复。
- **长连接订阅：** 接入聊天平台优先采用长连接事件订阅，无需暴露公网回调地址。
<!-- /context:section -->
