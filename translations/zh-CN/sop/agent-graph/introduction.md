---
title: Agent Graph 是什么
description: Agent Graph 为什么存在、目的是什么——让 Agent
  按稳定的工作流运行，每一步具备所需知识，多次任务结果一致，过程可观测、可测试——以及 Context 如何使用它、何时采用、从哪里开始。
translation:
  locale: zh-CN
  artifact_ref: 3a6ac1dd-079a-47fc-b57b-e69032d0f793
  source_digest: 012716b7044185b0313188112ee7e88cf31a753807f96ab33d873a8fb33a72f7
  translated_at: 2026-12-15T11:56:37.347Z
---

# Agent Graph 是什么

<!-- context:section id="purpose" -->
**Agent Graph 让 Agent 沿着稳定、可复现的工作流推进。** 每一步只交付当下真正需要的规范与文件，确保重复运行或中断续跑都能收敛到一致结果，同时让每一步决策**可观测、可离线确定性测试**。
<!-- /context:section -->

<!-- context:section id="what" -->
## 它是什么

Agent Graph 是面向 Agent Skill 的**工作契约层**，以 `@c4a/agent-graph` 发布（规范、Node.js SDK 与 `agent-graph` CLI；源码见 [github.com/context4ai/agent-graph](https://github.com/context4ai/agent-graph)）。你把合法步骤建造成一张小图；运行时它读取外部 **Facts**，告诉 Agent 下一步做什么、要读哪几份文件、凭什么判定完工。

> 它协调的是**工作**而不是 Agent——绝不调用大模型、不管理 Agent 身份、不调度 worker，每一步仍由你现有的 Agent 宿主执行。
<!-- /context:section -->

<!-- context:section id="problem" -->
## 为什么超长单体 Skill 容易失控

长任务里真正的难题不是模型不够聪明，而是判断**此刻**哪条规则适用、下一步哪些操作合法、如何证明上一步已完成、中断后从哪续跑。把所有规则塞进一篇超长 `SKILL.md`，既迫使模型从聊天记录里盲猜状态，又让路由逻辑根本没法不调模型直接单测。

> Context should be discovered, not accumulated. The plan is explicit; the path is selected from current reality.
<!-- /context:section -->

<!-- context:section id="example" -->
## 30 秒看懂核心循环

```mermaid
flowchart LR
  write["写稿"] -->|"completed"| check["检查稿件"]
  check -->|"completed"| done(["完成"])
```

若外部事实为 `draft.saved = true`、`review.passed = false`，Agent Graph 直接选出 **检查稿件** 作为当前 **Route**，无需从对话猜测；一旦 `review.passed` 变为 `true`，下次评估即到达 **完成**。四个原语撑起整套机制：**Graph**（合法转移）、**Facts**（当前客观事实）、**Route**（下一个合法步骤）、**Action**（执行方式）——真实场景中再叠加必读资源、人工 **Gate**、显式 **Outcome** 与恢复路径。
<!-- /context:section -->

<!-- context:section id="benefits" -->
## 核心收益

| 目标 | Agent Graph 的做法 |
| --- | --- |
| **多次结果一致** | 相同 Facts 永远选出相同 Route，重试与新会话行为完全一致 |
| **按需加载上下文** | 流程、Schema、手册保持独立文件，仅当前 Route 需要时才读取 |
| **中断安全恢复** | 外部 Facts + 显式 Outcome 重建进度（可选 Run 增加事件流与检查点） |
| **全过程可观测** | Route、事件与诊断清晰记录*跑了哪步*、*为何选中*与*返回了什么* |
| **免调模型测路由** | 在 CI 中确定性校验 Schema、环路、资源边界与预期 Route |

Agent Graph 绝不擅自改写计划——运行期由 Outcome 引导恢复，长期由人依据日志与测试持续打磨 Graph。
<!-- /context:section -->

<!-- context:section id="context" -->
## 生产实践：Context 本身

Context 将完整知识生命周期全部跑在 Agent Graph 之上，对外只暴露极薄的 Skill 入口：每次评估仅交付当前 Route 所需规范、校验已读回执，并用 revision 绑定命令拦截过期写入（[在 Context 中的应用](../../architecture/agent-graph/agent-graph-in-context.md)）。
<!-- /context:section -->

<!-- context:section id="when" -->
## 何时采用（以及何时不必）

单会话即可跑完的短任务留在普通 `SKILL.md` 即可。当宿主能提供可信外部 **Facts**，且任务需要可验证完工、跨会话恢复、可测试路由或显式人工 **Gate** 时，再引入 Agent Graph。

单装 CLI 不会改变任何 Agent 行为——完整集成由三部分构成：**Provider**（工作契约）、**Skill**（发现入口）与 **宿主**（提供 Facts、执行 Gate、记录 Outcome）。
<!-- /context:section -->

<!-- context:section id="start" -->
## 从哪里入手

| 你的现状 | 推荐起点 |
| --- | --- |
| 已有 Skill 越写越长、跨会话丢进度，或用纯文本写 Gate/恢复 | [版本迁移](../../product/reference/agent-graph/migration.md) |
| 从零设计新工作流 | [快速上手](getting-started.md) → [编写 Graph](authoring-graphs.md) |
| 在自有 Agent 平台或 CLI 中嵌入 Agent Graph | [技能与 Provider](../../architecture/agent-graph/skills-and-providers.md) · [CLI 与 SDK](../../product/reference/agent-graph/cli-and-sdk.md) |
| 仅使用已集成能力（如 Context） | 正常调用该 Skill，无需额外配置 Agent Graph |

**架构深读：** [Graph Engineering 设计原则](../../architecture/agent-graph/why-graph-engineering.md) · [核心模型](../../architecture/agent-graph/core-model.md) · [运行与恢复](../../architecture/agent-graph/runs-and-recovery.md)。
<!-- /context:section -->
