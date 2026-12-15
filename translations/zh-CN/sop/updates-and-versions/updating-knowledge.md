---
title: 更新知识
description: 将已有页面更新到新的提交或文档版本——指定范围，让 Agent 找到受影响的页面，审核变更，并了解更新何时完成。
translation:
  locale: zh-CN
  artifact_ref: cc5ba25f-12c6-4554-b327-7abf30e64417
  source_digest: 8cc521eb3a7f0cc0764a624b8d44c4da29ece8055b6a09d6ea51dd080b39e1d7
  translated_at: 2026-12-15T11:56:37.347Z
---

# 更新知识

<!-- context:section id="goal" -->
每篇已批准页面都记录了写作时依据的精确来源版本。当代码前移或文档修改时，**更新**会对比新版本与已记录基线，**只修订受影响页面**并在批准后推进基线——无关页面保持不动。

```mermaid
flowchart LR
  ask["你指定范围<br/>和目标版本"] --> acq["Agent 获取<br/>新版本"]
  acq --> match["Agent 找到引用了<br/>变更材料的页面"]
  match --> decide["保留 / 修订 / 新增"]
  decide --> rev["你审核<br/>变更的页面"]
  rev --> build["应用已批准的页面，<br/>重新构建产物"]
```

**提前移动仓库固定提交（`context update --pending`）：** 如果你已通过 `context source add repo --ref <sha>` 前移仓库提交（Context 会先校验 SHA，拒绝输错或不存在的提交），Agent 会直接运行 `context update --pending` 处理，无需额外输入文件。只有引用文本真正改变的页面会被逐一核对（若新增内容波及其他引用该仓库的页面，也可在同一决策中一并修订）。当本地检出缺少该提交或部分克隆缺少被引用文件时，`--pending` 会拉取一次——拉取失败则明确报错停下，绝不误报所有引用失效。本地检出模式下，**只有 `--pending` 会联网**（`status`、`verify` 与显式输入更新均保持离线；改用[Source Graph](#without-checkout)时则由这些命令远程读取固定提交）。
<!-- /context:section -->

<!-- context:section id="ask" -->
## 发起更新

写明范围（整个仓库、指定模块或文档）以及目标版本（如有）：

```text
billing-service 已合入 release-2.4，请帮我找到受影响的知识并更新。
这次只处理 invoicing 和 refunds 两个模块。
```

- 仅修正单页错误？改用[修订页面](../review-and-revision/revising-a-page.md)。
- 想按计划自动巡检？参见[设置例行更新](scheduled-updates.md)。
- 若工作区仍有未完成任务，Agent 会先提醒并询问是先收尾还是回滚，再开启独立更新。
<!-- /context:section -->

<!-- context:section id="acquire" -->
## 如何确定新版本

Context 不在后台轮询外部平台——Agent 只针对你指定的范围用自身 Git/文档工具获取一次：

- **分支 / PR / MR：** 核实目标分支、是否已合并及主线实际提交（未合入提案不算主线，squash/rebase 会生成不同 commit SHA）。
- **中间提交与回滚：** 中间所有触及已登记模块的提交都会纳入；revert 也是真实变更；若新提交未改动已登记模块，可直接得出“无需更新知识”。
- **重写历史：** 若 force push 导致旧基线提交消失，Agent 会明示并改为拿当前材料直接对照已批准页面。
- **文档：** 明确区分读取失败、删除与移动——这些都不是自动下线页面的理由。
<!-- /context:section -->

<!-- context:section id="submit" -->
## 如何识别受影响页面

1. **失效引用：** 找出引用文本在新版本已对不上的页面（仅行号偏移的引用会依据 diff 自动跟随，无需人工确认）。
2. **未被引用但发生变更的文件：** 按目录分组列出，避免漏掉全新模块、接口或配置。
3. **重写为连贯现状，不写流水账：** 列表只是核查起点而非强制重写名单。修订后的页面统一按**当前状态**连贯表述，不堆砌“某日更新”注释（变更历史放在[Changelog](versions-and-changelog.md)）。未引用变更中的长期知识并入已有页面，或经你确认后新增页面。

若未指定模块，默认整个已登记来源都在范围内。
<!-- /context:section -->

<!-- context:section id="review" -->
## 审核与完成更新

改动页面在[审核报告](../review-and-revision/reading-review-reports.md)中并排展示改前/改后对比。修订页面**不能**保留新版本已不再支持的该来源引用——哪怕位于本次未改写的段落中（提交时会一次性列出全部问题及被移除的旧引用）。

**新版本何时正式生效：** 仅当所有选定修订获批、应用并完成重建后（或确认无需任何修改时）才记为已处理——绝不在拉取阶段或中途提前记录，确保中断后能准确续跑。

**未改动页面的自动维护：**

- 仅发生行号移动的引用会在跨机器环境自动更新（从上一基线提交核验原文本仍一致时才更新）。
- 若被保留页面的引用文本实际改变/无法确认，或引用的同仓文档/Skill 发生改动，Agent 会在更新结束时专门列出这些页面，方便你按需[修订](../review-and-revision/revising-a-page.md)。
- 更新结束会自动刷新 `knowledge/structure.yaml`，后续 `verify` 不会再要求重跑 Close。
<!-- /context:section -->

<!-- context:section id="only-needed" -->
## 只碰本次更新需要的来源

不相关仓库无需检出。笔记、纯文档更新、措辞微调或导航调整完全不需要代码；缺失的必需仓库也只在固定提交上恢复（[代码仓库](../registering-sources/code-repositories.md#checkouts-on-another-machine)）。
<!-- /context:section -->

<!-- context:section id="several-sources" -->
## 同时刷新多个来源

多个来源同时前移时（如[例行更新](scheduled-updates.md)），Agent 会先评估再分批推进：

1. **先摸底不移版本：** 统计各仓改动文件（排除测试、锁文件、生成产物与第三方代码）。大仓/monorepo 单独成批，小来源按主需求归组（共享来源只移动一次）。
2. **逐批执行：** 每批只移动本批来源、重采本批变更文档、审核并重建，把版本记录留到**最后一批**，让整次刷新合并为一条干净的版本和 Changelog。受影响页面多的批次还会分组交付已检查页面。

随时可要求**只做更正**：仅修正错误事实不新增主题（未写的新增项列在总结中）。
<!-- /context:section -->

<!-- context:section id="without-checkout" -->
## 不检出代码进行更新（Source Graph）

当已登记仓库同时托管在 [Source Graph](../source-graph/introduction.md) 上时，更新、修订、提交检查、`verify` 与 `status` 都可**免克隆完成**（按固定提交读取被引用文件并用 Git 对象 ID 校验，按路径对比提交）。用 `CONTEXT_SOURCE_MODE`（或 `--source-mode`）控制读取方式：

| 模式 | 行为 |
| --- | --- |
| `local` *(默认)* | 仅读本地检出，不向 Source Graph 发送任何请求 |
| `remote` | 全部仓库从 Source Graph 读取；任何无法提供的仓库（未登记、路径分组不含该目录、提交暂不可读）会连同原因跳过并保持原版本 |
| `auto` | 按仓库优先走 Source Graph，不可提供时自动回退到本地检出 |

> **每个工作区会话只需一次性授权：** 首个需要访问 Source Graph 的命令会请求一次授权。Agent 调用正在使用的 Source Graph MCP 服务的 `authorize_cli` 工具，并将一次性授权码交给 `context source sourcegraph-auth`，在 `.tmp/` 下换取并保存临时只读令牌（绝不打印、绝不提交，过期前复用）。开发机或 CI 中也可直接设置 `SOURCEGRAPH_URL` 和 `SOURCEGRAPH_API_TOKEN`。

若新固定提交暂不可读，`context update --pending` 会请求 Source Graph 在有限时间内准备。若仅旧基线提交不可用，更新仍照常执行，并将未引用变更标为“未知”而非“无变化”。注意：撰写全新代码页与运行代码解析器仍需本地检出；远程模式下 `status`、`verify` 与修订都会访问 Source Graph。
<!-- /context:section -->
