---
title: Agent Graph 快速上手
description: 用最新版 CLI，在大约十分钟内创建、校验、测试、评估、路由、运行并构建一个入门 Agent Graph Provider。
translation:
  locale: zh-CN
  artifact_ref: 3eab390f-44a1-49e0-a4d5-317b4705b6b9
  source_digest: cbd0dfca7363625069d324bac95f79853f8886e7972846412449e6707605f8ac
  translated_at: 2026-12-15T11:56:37.347Z
---

# Agent Graph 快速上手

<!-- context:section id="choose" -->
约 10 分钟内，使用 Node.js 20+ 与 `npx @c4a/agent-graph@latest`（免预装），完成一个入门 **Agent Graph Provider** 的初始化、校验、测试、评估、运行与打包。

> 本教程从零新建一个 Provider 开发项目（不改动任何现有 Agent 宿主）。如果要迁移已有 Skill 或嵌入产品，请先在[Agent Graph 是什么](introduction.md)选择对应路径。
<!-- /context:section -->

<!-- context:section id="init" -->
## 1. 初始化入门 Provider

```bash
npx @c4a/agent-graph@latest init ./example-provider --id example-provider
cd example-provider
```

| 生成文件 | 用途 |
| --- | --- |
| `provider.yaml` | Provider 清单：ID、版本、Graph 列表与 Code Catalog |
| `graphs/main.yaml` | 包含入口 `default`、Action 节点 `work` 与终止节点 `done` |
| `actions/work.yaml` | 绑定到下方 Skill 的 Agent Action（`runner: agent`、`effect: write`） |
| `skills/getting-started/SKILL.md` | 声明 Provider / Graph `main` / Entry `default` 的轻量 Skill |
| `resources/procedure.md` | 当前 Route 要求 Agent 必读的流程文件 |
| `codes.yaml` | 声明 `route.main.work` 原因码的 Code Catalog |
| `tests/main.yaml` | 确定性 Graph 入门测试 |

*（协议不预留运行时目录，Run 状态文件存放位置由宿主决定。）*
<!-- /context:section -->

<!-- context:section id="validate" -->
## 2. 校验结构并跑 Graph 测试

```bash
npx @c4a/agent-graph@latest validate --format json
npx @c4a/agent-graph@latest test tests --format json
```

`validate` 检查 JSON Schema、路径边界、ID/引用、入口、Terminal、边、Subgraph、递归、物化器与重复 ID，绝不执行任何 Action（输出 `"state":"valid"`，1 Graph / 2 nodes / 1 edge）；`test` 验证路由结果（`"state":"passed","total":1,"failed":0`）。
<!-- /context:section -->

<!-- context:section id="evaluate" -->
## 3. 评估并解析当前 Route

```bash
npx @c4a/agent-graph@latest evaluate main --format json
```

Evaluation 返回稳定的 `statusCode`、`revision` 摘要、`primaryRoute`（`work`、`reasonCode: route.main.work`、`availability: immediate`）、精简备选项与诊断——**绝不**内联 Skill 或流程正文。用同一次 Evaluation 的两个字段解析具体执行计划：

```bash
npx @c4a/agent-graph@latest route main <route-id> --revision <revision> --format json
```

`route` 返回选中节点、Action、空的 `commandPlan`（Agent Action 不跑命令）、必读资源（`SKILL.md` 与 `resources/procedure.md` 的绝对路径、摘要与 `readState: read-required`）以及 `afterAction: {evaluate: true, recordNode: "main/work"}`。若两次调用间文件或输入变化，旧 revision 会被直接拒绝。

也可直接凭已绑定 Skill 执行评估：

```bash
npx @c4a/agent-graph@latest --skill ./skills/getting-started/SKILL.md evaluate --format json
```
<!-- /context:section -->

<!-- context:section id="run" -->
## 4. 用 Run 跨轮跟踪执行

```bash
npx @c4a/agent-graph@latest run start main --state ./runtime/run.json --workspace "$PWD"
# ... Agent reads required resources and performs the work ...
npx @c4a/agent-graph@latest run record main/work completed --state ./runtime/run.json
npx @c4a/agent-graph@latest run status --manifest ./provider.yaml --state ./runtime/run.json --format json
```

记录时严格使用 `afterAction.recordNode` 键名。牢记：记录下来的 Outcome 不能代替外部 Facts——在真实 Graph 中，缺少事实验证时下一次评估仍会导向校验或恢复（[运行与恢复](../../architecture/agent-graph/runs-and-recovery.md)）。
<!-- /context:section -->

<!-- context:section id="build" -->
## 5. 构建可迁移产物包

```bash
npx @c4a/agent-graph@latest build ./dist/provider --format json
npx @c4a/agent-graph@latest --manifest ./dist/provider/manifest.json validate
```

`build` 只收集运行时可达文件、规范化 `provider.yaml` 与带逐文件摘要的 `manifest.json`——不含测试与本机绝对路径，可直接放进你的 npm 包或插件分发。
<!-- /context:section -->

<!-- context:section id="next" -->
## 下一步

- 加入 Facts、人工 Gate、恢复与循环：[编写 Graph](authoring-graphs.md)
- 接入 CI 测试与发布流程：[测试与发布](testing-and-publishing.md)
- 深入评估语义：[核心模型](../../architecture/agent-graph/core-model.md)
- 参考仓库 `examples/` 可运行范例：`review-gate`、`facts-recovery`、`fact-driven-batch`、`monitoring-loop`、`subgraphs`
<!-- /context:section -->
