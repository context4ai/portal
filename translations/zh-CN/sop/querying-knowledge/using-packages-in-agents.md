---
title: 在 Agent 中使用知识包
description: 把知识包交给你的 Agent 使用，了解提问时 Agent 会如何使用知识包，并沿引用回到来源。
translation:
  locale: zh-CN
  artifact_ref: e9c6dca7-c6c3-40f5-8439-726ad9262b15
  source_digest: a22a2e89e33122e00d34846c2685a037c775f768b1d3c952c7a5d9cf65524e9c
  translated_at: 2026-12-15T11:56:37.347Z
---

# 在 Agent 中使用知识包

<!-- context:section id="goal" -->
**知识包**是一个包含已批准 Markdown 与内置查询 Skill 的自包含目录，让你的 Agent **无需拥有生产该知识的工作区**即可消费团队知识——非常适合阅读其他团队的知识，或在没有独立 Context 工作区的项目中直接问答。

知识包内部结构与构建规范见[知识包](../outputs-and-sites/knowledge-packages.md)。
<!-- /context:section -->

<!-- context:section id="share" -->
## 把知识包交给 Agent

知识包既可直接在构建位置使用，也可全局安装或放在宿主可读的任意目录。两种接入方式任选其一：

1. **临时使用：** 针对当前问题直接把知识包目录告诉 Agent。
2. **长期使用：** 把随包附带的 `context-knowledge-query` Skill 安装到宿主的 Skills 目录，供后续所有任务复用。

```text
使用 ./dist/billing-kb 中的知识包回答这个项目里的问题。
为当前宿主安装它的查询 Skill。
```

由于每个 Context 知识包携带完全相同的 `context-knowledge-query` Skill，**安装一份即可服务所有可发现的知识包**（当前所在包、`--root`/`--base` 目录、`CONTEXT_KNOWLEDGE_PACKAGES` 或宿主包管理器记录的包）。安装后无需搬移文件，直接提问即可（[提问](asking-questions.md)）。

### 对外分享知识包前

请先在 **`others/context/search-guide.md`** 中补充项目术语、同义词、常见问题与首选入口页（或在模板审核时明确接受默认模板）。请勿手改 `context-knowledge-query/` 本身——它由 Context 统一维护，构建时会覆盖修改过的副本（[定制输出模板](../outputs-and-sites/custom-output-templates.md)）。
<!-- /context:section -->

<!-- context:section id="query" -->
## Agent 如何浏览知识包

内置查询 Skill 强制执行**先导航，再搜索**：

1. 列出可读取的知识包，除非你明确指定，否则按各包索引与检索指南匹配问题；
2. 判定问题类型（查找、原理解释、操作流程、规则、关系、细节或覆盖面），打开对应目录索引并顺链接定位目标页；
3. 只读取必要章节并引用可见页面标题与小节标题（标题与摘要仅作寻路提示，绝不单独作为论断依据）；
4. 仅当索引无法收敛时，才对精确符号、报错字符串或多关键词执行全文搜索——并把命中结果严格当作线索先开页核实再作答；若缺少证据则如实说明并列出已查范围。
<!-- /context:section -->

<!-- context:section id="sources" -->
## 沿引用回溯原始来源

包内每页都完整保留 **Sources** 章节。正文不足以定论时，查询 Skill 会自行沿引用回查（通过宿主授权工具读取固定提交代码，或打开原文档）。如需在无本地克隆下远程追溯固定版本代码，`/c4a:context-inspect-search` 可直接通过 Source Graph 回溯——见[提问](asking-questions.md)与[选择 Context 读取代码的方式](../source-graph/connecting.md#choose-how-context-reads-code)。
<!-- /context:section -->
