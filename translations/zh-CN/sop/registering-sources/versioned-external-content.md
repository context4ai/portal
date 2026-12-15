---
title: 按版本发布与即将归档的资料
description: 引用其他团队按版本发布的文档并跟进新版本；资料即将归档时，先一次性吸收再冻结。
translation:
  locale: zh-CN
  artifact_ref: sha256:44c05e8b132571a0c84023ce6a0dc8ccb6fe8f91c681416f61eedf01ca3f777b
  source_digest: ca59ca3c15352f2f772d29616f7ba49fcd7d9f685b23ca7b96de9677aafe4294
  translated_at: 2026-12-15T11:56:37.347Z
---

# 按版本发布与即将归档的资料

<!-- context:section id="goal" -->
并非所有要引用的文档都是本团队直接编辑的本地目录。Context 通过**文档来源**优雅覆盖两种常见外部场景：

| 场景 | 策略 | 行为方式 |
| --- | --- | --- |
| **其他团队按版本发布文档**（文档仓库或知识包） | **持续跟进已发布版本** | 按确切版本安装成真实文件、记录出处与版本，有新版本时平滑升级并只改受影响页面 |
| **旧 Wiki 或目录即将归档** | **一次性吸收并冻结** | 采集文件、把作者见解沉淀为笔记、生成文章，原资料归档后冻结来源使快照持续可引用 |

> 只有页面需要**引用**的材料才登记为来源；只需供读者跳转浏览的继续用[外部入口](external-entrances.md)。
<!-- /context:section -->

<!-- context:section id="register" -->
## 跟进已发布的版本

直接把确切版本号告诉 Agent：

```text
把支付团队 API 文档仓库的 4f2a9c1 提交登记为来源。
保留它的文件夹，页面会引用 reference/ 和 guides/ 两部分。
```

Context 本身不下载外部内容。Agent 会用来源自己的工具在工作区外完成安装（避免锁文件或工具配置污染工作区），再以**真实文件**（非符号链接）放入 `sources/<kind>/<name>@<version>/` 并连同出处信息登记：

```bash
context source add file api-docs --layout tree \
  --local sources/git/api-docs@4f2a9c1 \
  --origin-kind git --origin-id https://example.com/payments/api-docs.git \
  --origin-version 4f2a9c1
```

**登记时自动完成的事：**

- 将 `sources/<kind>/` 加入 `.gitignore`——只把登记信息与采集快照提交到 Git，原始安装文件不入库。
- 对 Git 来源同时返回精确安装命令与查询最新版本的命令。
- 在快照中记录出处与版本，文档站页脚的来源关系图会自动把被引用文件链接到该精确版本。

加 `--layout tree` 保留文件夹与链接图片（若页面要引用小型 JSON/YAML 文本，再加 `--document-ext .json --document-ext .yaml`）。务必在页面开始引用**之前**确定布局——事后切换会改变快照路径。采集与资源缺口规则见[文档目录](document-directories.md)。
<!-- /context:section -->

<!-- context:section id="upgrade" -->
## 升级到新版本

当你发起更新——或[例行更新](../updates-and-versions/scheduled-updates.md)运行时——Agent 会比对上游最新版与当前登记版本：

1. **版本一致：** 什么都不做。
2. **出现新版本：** 安装到新的 `<name>@<new version>` 目录，更新登记并重新采集，通过快照 Diff **只重新打开引用了变更文件的页面**（[更新知识](../updates-and-versions/updating-knowledge.md)），完成后删除旧版本目录。
<!-- /context:section -->

<!-- context:section id="restore" -->
## 在新克隆的工作区中恢复

由于安装文件已被 Git 忽略，新克隆的工作区里还不包含它们。此时采集会报告一个待补缺口，给出的下一步正是安装**已登记确切版本**（而非最新版）的命令，确保知识严格按写作所依据的版本复现。
<!-- /context:section -->

<!-- context:section id="archive" -->
## 归档前一次性吸收资料集

如果不打算长期跟进，只需一次性吸收：

1. 用 `--layout tree` 登记目录并完成采集；
2. 将别处找不到的作者判断（决策、流程、对比）保存为[笔记](notes.md)；
3. 生产并批准目标知识文章；
4. 原资料归档后执行**冻结**：

```bash
context source add file team-wiki --freeze
```

冻结后的来源保留可引用快照且不再重新采集，原目录删除也无妨（需要重新采集时可用 `--unfreeze` 解除）。如何判断哪些持续跟进、哪些一次性吸收，见[迁移已有知识库](../practices/migrating-a-knowledge-base.md)。
<!-- /context:section -->
