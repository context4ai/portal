---
title: 选择、替换与停用 Indexer
description: Agent 如何为你的材料选择 Indexer，为什么安装 Skill 不等于为知识工作区选用它，多个 Indexer
  如何作用于同一模块，如何替换或停用内置 Indexer，以及自定义 Indexer 放在哪里。
translation:
  locale: zh-CN
  artifact_ref: 1a348ca1-024e-4348-b2eb-df8a7870c7f6
  source_digest: d48bca7380720350dfe71dbe78d1a78e6de92ec6085856713b13a0fa1d32c609
  translated_at: 2026-12-15T11:56:37.347Z
---

# 选择、替换与停用 Indexer

<!-- context:section id="goal" -->
当内置 Indexer 不够贴合你的业务时读本页：把团队专属 Indexer 用到指定材料、替换某个内置 Indexer，或彻底停用某个 Indexer。内置能力见[内置 Indexer](community-indexers.md)，内部生命周期见[Indexer 体系](../../architecture/knowledge/indexer-system.md)。

```mermaid
flowchart TD
  host["你的 Agent 宿主中可见的 Skill"] --> avail["可用的 Indexer"]
  disabled["被停用的 Skill"] -.->|"排除"| avail
  replace["你要求的替换"] -.->|"优先"| avail
  avail --> pick["Agent 按材料<br/>和读者任务选择"]
  pick --> write["规划与写作"]
```
<!-- /context:section -->

<!-- context:section id="selection" -->
## Agent 如何自动挑选

规划阶段，Agent 会检查宿主中全部已启用 Skill，按实际材料和读者任务择优加载（Skill 名称只是提示）。它始终遵守两条硬规则：

- 排除你在宿主中**停用**的 Skill；
- 遵循你明确指定的**替换**关系。

开写前可在[开工报告](../planning-and-production/start-reports.md)的 **Indexing 指引** 一行核实或纠正所选 Skill。
<!-- /context:section -->

<!-- context:section id="install-vs-select" -->
## 安装 ≠ 自动绑定

把 Indexer 装进宿主只让它*可被发现*，并不会永久绑定到所有工作区。工作区长期持久化的是目标、受众、覆盖范围与授权来源——**不是** Indexer 列表——因此每次规划都会重新匹配。关心哪批材料用哪个 Skill 时，在请求中点明并核对开工报告；想彻底屏蔽请在宿主里停用该 Skill。
<!-- /context:section -->

<!-- context:section id="combine" -->
## 同一模块组合多个 Indexer

不同来源类型不需要拆成多篇重复页面——多个 Indexer 可共同支撑同一篇文章：

- **按来源/模块分工：** 例如服务代码用 Code Indexer，值班笔记用 Note Indexer。
- **同模块多层互补：** 通用 `context-code-indexer` 讲清骨架，再叠加框架专属 Indexer 或业务意图笔记补齐上下文。
<!-- /context:section -->

<!-- context:section id="replace" -->
## 替换内置 Indexer

1. 在宿主中安装并启用自定义 Skill（[创建 Indexer](creating-an-indexer.md)）。
2. 通过 `/c4a:context` 继续该工作区，明确声明替换范围：

   ```text
   oncall/ 下的笔记请使用 oncall-qa-indexer，而不是 Note Indexer。其他来源保持当前的选择。
   ```

3. 询问 Agent 实际为各批材料选用了哪些 Indexer，并抽查写出的页面。
4. 确认无人再需要旧 Skill 时，在宿主中停用它。

> **不要卸载 Context 插件**——核心生产、规划、问答入口以及其他内置 Indexer 仍依赖它。
<!-- /context:section -->

<!-- context:section id="steer" -->
## 操作速查

| 目标 | 做法 |
| --- | --- |
| **新增专项 Indexer** | 按[创建 Indexer](creating-an-indexer.md)生成并安装到宿主，请求中指明目标材料 |
| **覆盖某个内置 Indexer** | 在 `/c4a:context` 中显式声明替换（见上文第 2 步） |
| **彻底停用某个 Indexer** | 在 Agent 宿主中停用该 Skill |
| **仅本次任务临时微调** | 在当前任务说明要求（不改动 Skill 本身） |

> 若 Agent 在源码中根本看不到某类结构事实，靠写作指引无法凭空补齐，需要配置代码解析器（[代码抽取](../../architecture/knowledge/code-extraction.md)）。
<!-- /context:section -->

<!-- context:section id="where" -->
## 自定义 Indexer 的安装位置

| 存放目录 | 可见范围 |
| --- | --- |
| **仓库的 `.claude/`、`.cursor/` 或 `.agents/`** | 在对应宿主打开该仓库的所有人（无插件前缀） |
| **用户级 `~/.agents/skills`（Codex/Cursor）或 `~/.claude/skills`（Claude Code）** | 本机全部项目（内置 Indexer 也装在这里） |
| **团队分发的插件** | 所有安装该插件的成员 |

保持自定义 Skill 可移植，沿用团队常用分发渠道即可。
<!-- /context:section -->
