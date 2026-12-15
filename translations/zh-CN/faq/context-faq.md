---
title: 常见问题
description: 团队在采用 Context 之前和使用过程中最常问的问题及简短回答。
translation:
  locale: zh-CN
  artifact_ref: c159a1f9-e117-446a-92b5-b8a5a46703f9
  source_digest: 8135ccaf0342d24421c5a73118489f972b33dce5d96bbebf8855ab195ebcb074
  translated_at: 2026-12-15T11:56:37.347Z
---

# 常见问题

<!-- context:section id="central-or-local" -->
## 小模块也需要中心知识库吗？

**不一定。** 按使用范围决定：

- **中心知识库：** 适合多人共享、需要远程访问的知识——仓库、文档和会议纪要只需登记一次，团队 Bot、文档站和每位开发者的编码 Agent 读到的都是同一份经过审核的知识。
- **同仓 `docs/`：** 适合小模块或单人维护的内容。把它登记为**仓库内容**，留在 `docs/` 随代码演进即可；Context 会直接链接它，不再重复生产或复制进知识库。参见 [链接已有的文档与 Skill](../sop/registering-sources/same-repository-docs.md)。
<!-- /context:section -->

<!-- context:section id="quality" -->
## 知识由 AI 撰写，质量如何保证？会不会越写越臃肿？

**人把控方向与批准，Context 强制溯源与压缩：**

- **发布前强制人工审核：** 你在 Diff 审核报告里把关分类、更新范围与粒度——未经批准绝不发布。
- **引用强校验：** 每条结论都绑定出处（文件、行号与版本），落盘 `knowledge/` 前必须通过引用检查。
- **对照代码交叉核验：** 生产与更新时 Agent 会核对文档与代码；若上游文档落后于代码，按代码修正知识，并可按需把修正回写上游。
- **面向问题压缩与按需重组：** Indexer 围绕真实问题提炼索引而非照搬原文；知识库变大后随时可让 Agent 重组目录和标题。

参见 [证据链与索引优先](../architecture/knowledge/evidence-chains.md) 和 [写给 Agent 的知识](../architecture/knowledge/knowledge-for-agents.md)。
<!-- /context:section -->

<!-- context:section id="package-vs-wiki" -->
## 知识包和 LLM Wiki 有什么不同？

知识包是**结构化容器**，不限制内容的写法——Context 提供默认 Indexer 与写作模式，团队也可接入自己的生产技能与查询技能。

相比只有正文的 LLM Wiki，知识包额外自带：

- 结构化**索引**与直达原始来源的**证据链**
- 面向 Agent 的**低 token 查询入口**
- 随知识库迭代**自动维护**的目录，无需人工同步

参见 [知识包与站点构建](../architecture/context/packages-and-sites.md)。
<!-- /context:section -->

<!-- context:section id="maintainer-steps" -->
## 更新流程看起来很长，维护者实际要处理什么？

**只需要审核。** 提交知识工作区、构建知识包和发布站点默认在后台静默完成。只有在 Diff 审核、遇到权限问题或存在异议时才会打扰你——在网页审核完 Diff 报告后，后续流程会自动跑完。
<!-- /context:section -->
