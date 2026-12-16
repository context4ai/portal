---
title: 链接已有的文档与 Skill
description: 让 Context 链接并引用项目在同一仓库中已维护的文档和自编 Skill，而不是把它们重新生产为知识。
translation:
  locale: zh-CN
  artifact_ref: b807271a-bf7a-483f-b571-b9b0c5dc0dd6
  source_digest: acebffe3788a53aa5046ba5457c5eb38a92b575a83f4667967fa191ba5a34f09
  translated_at: 2026-12-15T11:56:37.347Z
---

# 链接已有的文档与 Skill

<!-- context:section id="goal" -->
如果项目已经在**同一个 Git 仓库**里把文档和 Agent Skill 放在代码旁维护（例如 `docs/` 和 `.agents/skills/`），完全无需把它们再生产一遍。把它们登记为**仓库内容**：原文件留在原地随每次提交演进，Context 直接链接和引用原件，绝不复制正文。

```mermaid
flowchart LR
  orig["docs/ 和 .agents/skills/<br/>随项目维护"] --> reg["登记为<br/>仓库内容"]
  reg --> kn["知识链接并<br/>引用原件"]
  reg --> pkg["知识包入口页：<br/>README 与 Skill 列表"]
```
<!-- /context:section -->

<!-- context:section id="boundaries" -->
## 什么时候改用其他方式

| 需求 | 改用 |
| --- | --- |
| **其他仓库的文档或第三方安装的 Skill** | [外部入口](external-entrances.md) |
| **面向另一批读者改写选定文档** | [文档目录](document-directories.md)（走标准生产与审核——仓库内容绝不会被整体镜像） |
<!-- /context:section -->

<!-- context:section id="register" -->
## 登记仓库内容

在 Agent 中调用：

```text
/c4a:context-repo-content 把 docs/ 和 .agents/skills 登记为仓库内容。
```

Cursor 中使用 `/c4a-context-repo-content`。`context-repo-content` 只查看项目中纳入 Git 跟踪的 README、`docs/` 与自编 Skill 目录（优先提议整洁目录而非零散 Markdown，并自动跳过第三方安装的 Skill）。

- 之后在已登记目录中新增文件无需重新登记。
- 登记不会启动生产、更新知识、构建、发布或提交。
- 同一个 Skill 也可原地创建或编辑这些项目文档。
<!-- /context:section -->

<!-- context:section id="cite" -->
## 知识如何使用已登记内容

- **链接：** 页面可直接链接到原件；构建时若有代码仓库网页地址会自动转为远程文件链接，否则保留清晰路径。
- **证据：** 页面可像引用普通来源一样引用原件，精确记录提交、路径与行范围（未提交文本会明确标注）。
- **生产辅助：** 文档 Indexer 将已登记内容作为有边界的辅助证据阅读，不会再复制出一套平行页面。
<!-- /context:section -->

<!-- context:section id="page" -->
## 知识包与站点里包含什么

构建出的知识包**不会**内嵌原文档或 Skill 脚本，而是可附带一个**入口页**（分组时每组一页），展示：

- 该分组的 `README`（相对链接自动改写为仓库网页地址）
- 已登记 Skill 一览表（名称、描述与指向原件的链接）

新建且已登记仓库内容的工作区会默认把入口页收入知识包。如需同时展示在文档站上，请告诉 Agent 并在公开前先审阅 README。

> **本地 vs 远程读者：** 在同一仓库中工作的 Agent 直接读原件；在其他地方安装知识包的读者看到入口页链接，需要仓库权限才能阅读全文。
<!-- /context:section -->

<!-- context:section id="updates" -->
## 原件变化时

编辑原文档或 Skill 本身不会自动触发知识更新。当改动可能影响链接或引用它们的页面时，让 `/c4a:context` 检查影响——Context 会对比文档被引用的区域以及每个 Skill 的整个目录，只重新打开受影响小节。
<!-- /context:section -->

<!-- context:section id="registry" -->
## 登记文件存放在哪里

- **`repo-content.yaml`**（工作区根目录）：记录相对 Git 根目录的登记项、可选分组及单条排除规则。
- **`repo-content/`**：指向原件的只读视图——**务必编辑原件，切勿修改视图**。

工作区文件布局见[Context 知识工作区](../../product/getting-started/knowledge-workspace.md)，Skill 边界见[技能清单](../../product/reference/context/skills.md)。
<!-- /context:section -->

<!-- context:section id="fix" -->
## 修复无效登记

- 若登记信息失效，Agent 在检查工作区时会直接报错，构建也会在覆盖旧产物前停下——请让 Agent 修正登记，而不是反复修视图。
- 仅在 `repo-content/` 视图缺失或指向错误位置时才需要修复视图。

登记仓库内容绝不等于授权安装、执行或发布任何内容。
<!-- /context:section -->
