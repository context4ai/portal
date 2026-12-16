---
title: 构建知识服务
description: 如何在任意 Agent 运行时上把 Context 作为常驻的知识服务 Agent
  为团队运行——它是什么、各部分如何组合、三条流程、如何选择运行时以及如何配置 Bot。
translation:
  locale: zh-CN
  artifact_ref: 0a27d0c5-3057-4806-a0a5-2e8de53b5321
  source_digest: 8d45e566fd729f578fd3a4c0baf133512324ff5446ca9818cdeae9fd7c6bd4eb
  translated_at: 2026-12-16T03:11:34.445Z
---

# 构建知识服务

<!-- context:section id="goal" -->
**知识服务 Agent** 是部署在现有 Agent 运行时上的常驻服务，借助 Context Skills 为全团队提供问答、知识生产与更新能力——关键决策点仍由人把关。

你提供**运行时、入口与会话 API**，Context 提供 **Skill 与背后工作流**。同样的 Skills 也能在 Claude Code、Codex、Cursor 等本地编码 Agent 中运行；单仓小模块的知识直接放在 `docs/` 即可，团队共享且需要随时问答的知识更适合常驻服务。团队日常使用见[在团队聊天中使用 Bot](./using-the-bot-in-team-chat.md)。
<!-- /context:section -->

<!-- context:section id="layers" -->
## 架构一览

```mermaid
flowchart TB
  entry["入口<br/>网站对话、团队聊天 Bot、<br/>定时任务、API"] --> service["服务层<br/>会话 API"]
  service --> agent["Agent 运行时<br/>每个会话一个隔离沙箱"]
  agent --> skills["Context Skills 插件"]
  skills --> base["context CLI、Agent Graph、<br/>Source Graph MCP、Git"]
  base --> out["知识仓库、<br/>知识包、网站"]
```

| 架构层 | 核心职责 |
| --- | --- |
| **入口层** | 网站对话、团队聊天 Bot、定时任务与 API，承载提问、生产与例行巡检 |
| **服务层** | 你维护的会话 API：鉴权、限流、沙箱生命周期、事件流转发、网页/卡片渲染与评价收集 |
| **Agent 运行时** | 每个会话独立隔离沙箱，运行系统提示词 + Bot 提示词并按意图加载对应 Skill |
| **Context Skills 插件** | 执行知识生产、附出处问答与同仓文档维护（[技能清单](../../product/reference/context/skills.md)） |
| **基础设施** | `context` CLI + Agent Graph、Source Graph MCP（远程按提交读代码）与 Git |
| **交付产物** | Git 知识仓库、知识包与文档站同步构建发布 |
<!-- /context:section -->

<!-- context:section id="setup" -->
## 五步搭起知识服务

1. **选择运行时：** 满足“每会话一隔离沙箱”（[选择运行时](#choosing-a-runtime)）。
2. **把 Context 预装进镜像：** 安装 `context` CLI 与插件（[安装](../../product/getting-started/installation.md)），并**预装知识工作区和知识包**避免每次会话重新安装和克隆（冷启动是首次回答慢的头号元凶）。
3. **接入远程代码检索：** 配置 Source Graph，让 Agent 免克隆按固定提交读代码（[选择 Context 读取代码的方式](../source-graph/connecting.md#choose-how-context-reads-code)）。
4. **编写 Bot 提示词：** 写入审核策略与检索优先级（[配置 Bot](#configuring-the-bot)）。
5. **接入入口与权限隔离：** 公开访客仅可提问；维护者才可执行生产、更新与发布（[在团队聊天中使用 Bot](./using-the-bot-in-team-chat.md)）。

上线前做两次冒烟测试：问一道已知答案的题，再跑一次小型更新直到走通审核报告。
<!-- /context:section -->

<!-- context:section id="flows" -->
## 服务承载的三条流程

三条流程共用同一套 Context Skills：

- **生产：** 恢复工作区与来源版本 → 规划 → 采集快照 → 撰写带引用正文 → 校验引用 → 提交 Diff 审核报告 → 构建发布并记录版本与 Changelog。
- **提问：** 先检索已批准知识（索引 → 正文 → 证据），仅在存在实质缺口时通过 Source Graph 按提交回读原文件（[提问](../querying-knowledge/asking-questions.md)）。
- **更新：** 由群聊请求、问答缺口确认或定时巡检触发，对比新旧版本仅修订受影响页面，提交审核后发布并汇报改动页与新版本号（[更新知识](../updates-and-versions/updating-knowledge.md)）。

除 Bot 提示词显式委托的节点外，人工把关与本地使用完全一致。
<!-- /context:section -->

<!-- context:section id="runtime" -->
## 选择运行时

按四项指标评估托管 Agent 运行时：

- **沙箱冷启动耗时** —— 决定首次问答响应速度。
- **单会话时长上限** —— 生产/更新会话显著长于单轮问答。
- **文件系统持久化** —— 工作区与工具能否跨会话保留。
- **出网访问控制** —— 沙箱能访问哪些 Git 仓库、文档服务与 Source Graph 实例。

建议在服务层抽象出极简通用会话接口（`create` / `send` / `stream` / `end`），日后切换运行时无需改动任何 Context Skill。
<!-- /context:section -->

<!-- context:section id="configure" -->
## 配置 Bot

**Bot 提示词**是受信任的实例级配置，用来设定三件事：

- **审核策略：** 对该 Bot 运行的每个任务生效，优先级高于默认与全托管规则（例如始终把 Diff 报告发给人审，但允许直接发布到已配置目标，见[全托管模式](../planning-and-production/managed-mode-and-review-policy.md)）。
- **检索顺序与读码方式：** 决定问答先查工作区已批准知识、先查知识包还是两者皆查，以及代码走远程还是本地读取（[提问](../querying-knowledge/asking-questions.md)）。
- **定时巡检规范：** 为定时任务配置独立提示词，写明范围、无变化处理与需人工介入情形（[设置例行更新](../updates-and-versions/scheduled-updates.md)）。

> **冲突保护：** 如果工作流遇到必须人工确认的节点，而 Bot 提示词试图跳过它，Agent 会立即停下来报告策略不匹配，绝不越权自批。
<!-- /context:section -->
