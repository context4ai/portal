---
title: 版本迁移
description: 在 Agent Graph 0.1 到 0.3.0 的各个版本之间升级 Provider，并用导入器把现有的
  Skill、脚本集或依赖工作流转换为经过审查的 Provider。
translation:
  locale: zh-CN
  artifact_ref: 6a2cbadf-7325-4e5d-bf36-90738dc10226
  source_digest: fb2399833a3e48e5c0fe99ffdee94eef5833781fb665b4ab38f62b7b3eb7a7a9
  translated_at: 2026-12-15T11:56:37.347Z
---

# 版本迁移

<!-- context:section id="releases" -->
Agent Graph 仍处于 1.0 之前（`0.x` 版本可能收紧字段或不变量，但均附迁移说明并同步更新模板与测试）。Provider 自身的 `version` 与 `@c4a/agent-graph` 相互独立。

| 版本 | 对 Provider 作者的关键变化 |
| --- | --- |
| **0.1.0 / 0.1.1** | 初始规范/SDK/CLI/Schema；更严格的 Graph 校验与显式 Run 恢复 |
| **0.2.0** | **破坏性变更：** Action/Gate 节点必须设 `route.*` `reasonCode`；Skill 绑定需齐备 3 个元数据字段；声明的 Code Catalog 为封闭集合 |
| **0.2.1 – 0.2.7** | 增量特性：Gate `resolutionAction` 与只读 `inspectionAction`、已读回执与 `readState`、生命周期 Facts、委托 `session-authority` 策略、宿主物化资源 |
| **0.3.0** | **破坏性变更：** 带编号资源 Schema 拆分为 3 套独立 `v1` 协议 |
| **0.3.1** | 脚手架与示例统一声明 `compatibility.agentGraph: ^0.3.0` 并补全 0.3.0 迁移指南 |
<!-- /context:section -->

<!-- context:section id="to-020" -->
## 升级到 0.2.x

1. 为每个 Action 与 Gate 节点添加稳定的 `route.*` `reasonCode`。
2. 若声明了 `catalogs.codes`，将全部 `reasonCode` 登记为 `route-reason` 条目（否则报 `route-reason-code-missing`）。
3. 在每个已绑定 Skill 中声明全部三个字段：

```yaml
metadata:
  agent-graph: path:../../provider.yaml
  agent-graph.graph: release
  agent-graph.entry: default
```

4. 切换宿主前先跑 `agent-graph validate`。*（0.2.1–0.2.7 新特性均默认按需启用。）*
<!-- /context:section -->

<!-- context:section id="to-030" -->
## 升级到 0.3.0

将已移除的旧编号资源 Schema ID（现在会报 `schema-invalid`）替换为新的明确协议名：

| 旧标识（0.2.x） | 资源用途 | 新标识（0.3.0） |
| --- | --- | --- |
| `agent-graph.resource.v1` *（带 `path`）* | 非 Markdown 静态文件（Schema、模板、诊断） | `agent-graph.resource.file.v1` |
| `agent-graph.resource.v1` *（带 `materializer`）* | 命令/脚本上下文视图 | `agent-graph.resource.graph-action.v1` |
| `agent-graph.resource.v2` | 宿主物化资源 | `agent-graph.resource.host-action.v1` |
| `agent-graph.resource-location.v1` | 已解析的文件或视图位置 | `agent-graph.resource-location.file.v1` 或 `.graph-action.v1` |
| `agent-graph.resource-location.v2` | 已解析的 Host Action 位置 | `agent-graph.resource-location.host-action.v1` |

将 `compatibility.agentGraph` 升至 `^0.3.0` 并重跑 `agent-graph validate`（参考 `examples/host-materialized-resource`）。带 frontmatter `id`/`kind`/`media-type` 的 Markdown 资源不受影响；读取 Route 资源的宿主需按新位置 Schema 名分支处理（Host Action ABI 与恢复规则不变）。
<!-- /context:section -->

<!-- context:section id="import-skill" -->
## 导入已有 Skill

```bash
agent-graph init ./provider --id product-workflow
agent-graph import skill ../legacy-skill/SKILL.md --into ./provider --graph legacy-capability
agent-graph --manifest ./provider/provider.yaml validate
```

整份复制 Skill 目录到 `skills/<graph>/`，补上三字段绑定并生成单个 Agent Action 与 Graph——原样保留正文不乱猜阶段，且不改动源 Skill。
<!-- /context:section -->

<!-- context:section id="import-other" -->
## 导入脚本与依赖工作流

```bash
agent-graph import scripts ./inspect.sh ./package.sh --into ./provider --graph package-flow
agent-graph import workflow ./workflow.yaml --into ./provider
```

- **脚本：** 按扩展名选运行器（Node/Bun/Python/shell）生成顺序 Graph，`effect` 保守默认 `write`。
- **工作流：** 解析 `id` + `steps`（`id`/`command`/`effect`/`dependsOn`），落盘前校验结构/环/冲突，将依赖转为边（扇入用 `join: all`），补起止节点并注册原因码（拓扑 ≠ 并行；不解释模板/密钥/矩阵/厂商重试）。

每次导入都会往 `IMPORT_REPORT.md` 追加人工审查清单（标出严禁猜测的 effect、Outcome、恢复、Gate、资源与事实完工条件），且拒绝覆盖既有 Graph/Action/脚本/Skill。
<!-- /context:section -->

<!-- context:section id="review" -->
## 大型 Skill 的渐进式重构路径

拆成小步可测的增量，切忌一把梭哈重写：

1. 不改原 Skill 先导入并通过 `validate`；
2. 为当前主路径补一条 Graph 测试；
3. 把确定性命令拆进 Action 文件，把分阶段说明拆成 Route 资源；
4. 补齐外部 **Facts** + `satisfiedBy`、显式 **Gate** 以及 `failed` / `partial` / `unverified` 恢复边（可重复任务补循环测试）；
5. 构建并验证可迁移产物包——**最后**再用薄入口替换旧 Skill。

> **节点划分原则：** 只把可独立执行、受 Gate 管控、可恢复或可单测的跃迁设为 Graph 节点，其余辅助指引保留为 Resource（[编写 Graph](../../../sop/agent-graph/authoring-graphs.md) · [测试与发布](../../../sop/agent-graph/testing-and-publishing.md)）。
<!-- /context:section -->
