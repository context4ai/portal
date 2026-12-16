---
title: 测试与发布
description: 为每个重要的 Route 编写确定性的 Graph 测试，在 CI 中运行校验和测试，构建可复现的产物包，并随你自己的包一起发布。
translation:
  locale: zh-CN
  artifact_ref: cde7ef93-fa8b-4b5d-95e8-40164f98bb61
  source_digest: 3e31c16ebdf0fcd5bba5ed2ed8d9ee949d7a7ac15fbc65c1def7d23f8aeb219b
  translated_at: 2026-12-16T03:11:34.445Z
---

# 测试与发布

<!-- context:section id="tests" -->
**Graph 测试**给评估器喂入合成状态（`facts`、`outcomes`、`authorities`）并断言精确的 Evaluation 与 Route——**不调模型、不跑外部命令**，极速、确定且天然适合 CI。

```yaml
schema: agent-graph.test.v1
name: claimed publication without a URL is checked
graph: report
entry: default
state:
  facts:
    report: { digest: "sha256:abc", approved: true }
  outcomes:
    report/publish: completed
expect:
  statusCode: actionable
  primaryNode: check-publication
```

Outcome 键名与 `afterAction.recordNode` 一致（`<graph>/<node>`）。始终对 **Schema 字段和代码** 做断言，切勿断言人类描述文案：

| 断言类别 | `expect` 字段 |
| --- | --- |
| **状态与路由** | `statusCode`、`primaryNode`、`primaryReasonCode`、`alternativeNodes`、`availability`、`outcome` |
| **执行目标** | `command`、`handler`、`recordNode` |
| **加载上下文** | `requiredResources`、`recommendedResources` |
| **Gate** | `gateResolution`、`inspectionCommand`、`inspectionHandler`、`inspectionSkill`、`inspectionInputSchema`、`resolutionCommand`、`resolutionHandler`、`resolutionSkill`、`resolutionInputSchema` |
| **诊断** | `diagnosticsInclude` |
<!-- /context:section -->

<!-- context:section id="matrix" -->
## 最低测试覆盖矩阵

每个生产 Graph 至少覆盖：

- 初始 Route + 稳定 `reasonCode` 及每条分支 Outcome；
- 人工 Gate vs 显式委托 Gate（`session-authority`）；
- 缺失必需 Facts、事实支撑的完成，以及口头宣称却无证据（`unverified`）的完成；
- `partial` / `failed` 批次恢复、`join: all` / `join: any`、循环续跑与终止条件；
- Subgraph 子 Route 与父级续跑、主备排序以及所有阻塞性诊断。

周报 Graph 的 7 用例示范（[编写 Graph](authoring-graphs.md)）：

| 用例 | 状态 | 预期结果 |
| --- | --- | --- |
| 新的一周 | 无 | `actionable`、`draft`、`route.report.draft` |
| 循环 | `report/draft: partial` | `actionable`，再次 `draft` |
| 已观察到草稿 | `report.digest` | `waiting-user`、`approve`、`gateResolution: user` |
| 已委托 | `report.digest`，授权 `report.publish` | `actionable`、`approve`、`gateResolution: session-authority` |
| 已批准 | `report.digest`、`report.approved: true` | `actionable`、`publish` |
| 发布未经证实 | 已批准，`report/publish: completed`，无 URL | `actionable`、`check-publication` |
| 完成 | 已批准，`publication.url` | `complete`、`outcome: completed` |

使用动态或宿主物化 Resource 时，还需覆盖三种协议并存、分发前拒绝非法输入、内联 vs 托管结果、handler/schema 不匹配、过期 revision 及持久化恢复。
<!-- /context:section -->

<!-- context:section id="ci" -->
## 在 CI 中校验与构建

锁定 `@c4a/agent-graph` 版本确保自动化可复现：

```bash
npx @c4a/agent-graph@0.3.0 --manifest provider.yaml validate
npx @c4a/agent-graph@0.3.0 --manifest provider.yaml test tests
npx @c4a/agent-graph@0.3.0 --manifest provider.yaml build dist/provider
npx @c4a/agent-graph@0.3.0 --manifest dist/provider/manifest.json validate
```

失败时返回非零退出码；加 `--format json` 时输出 `agent-graph.error.v1` 信封（按 `error.code` 分支处理）：

| 常见错误码 | 原因 |
| --- | --- |
| `graph-flow-cycle` | 普通边成环，请改用 `repeat` 边 |
| `route-reason-code-missing` | 节点的 `reasonCode` 未在 Code Catalog 声明 |
| `test-path-missing` | 测试路径为空或不存在（绝不空过） |

校验还会拦截缺失文件、重复 ID、路径越界、缺失 Subgraph 入口、非法重复目标与递归。
<!-- /context:section -->

<!-- context:section id="bundle" -->
## 可复现的产物包

`build` 只打包运行时可达文件（Graph、Action、Schema、声明 `files`、引用 Skill 目录、Resource 与物化器、Code Catalog——排除测试与无关文件），并写出不含时间戳的确定性 `manifest.json`（含逐文件与整体 `sha256:` 摘要）。构建器拒绝覆盖源文件或泄露本机绝对路径，加载产物包时会自动校验全部摘要与身份。
<!-- /context:section -->

<!-- context:section id="ship" -->
## 发布前核查清单

将产物包放进你的 npm 包或插件分发（也可将单文件 `dist/agent-graph.mjs` 放在包旁提供免安装的 Node.js 20+ 入口）。发布前逐项确认：

1. 测试、fixture 与产物包不含凭据、业务数据或本机路径；
2. 构建摘要与安装文件一致；
3. 迁移后 `path:` Skill 绑定仍可解析，`provider:` 绑定在干净 registry 下可解析；
4. 动态视图物化只写入显式缓存目录；
5. 宿主生成的 Resource 从不在 Agent Graph 内执行，且经得起序列化与恢复校验。
<!-- /context:section -->

<!-- context:section id="security" -->
## 安全边界

> **校验证明结构合法，不证明代码安全。** 必须把所有 Action 命令、脚本、effect 与资源当作可执行供应链代码严格审查。`effect: read` 只是声明并非沙箱，`external` 操作应置于显式 Gate 或宿主策略之后。完整 API 见[CLI 与 SDK](../../product/reference/agent-graph/cli-and-sdk.md)。
<!-- /context:section -->
