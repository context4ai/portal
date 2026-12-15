---
title: 创建 Indexer
description: 如何判断是否需要自己的 Indexer、如何请 context-indexer-create 创建、它交付什么、如何验证，以及如何试用、安装并投入使用。
translation:
  locale: zh-CN
  artifact_ref: 85a7b33c-5b89-45f1-a88b-bd64aaa70ecb
  source_digest: a10d4ec6e2bf68f38c1e0a4e579c7a2fce0a2a2c6152c0236c47ebe5e5e8812c
  translated_at: 2026-12-15T11:56:37.347Z
---

# 创建 Indexer

<!-- context:section id="goal" -->
当内置 Indexer 不懂某个自研框架或特定文档体系时，可以请 **`context-indexer-create`** 在指定目录生成可复用的专属 Indexer Skill。它只负责写 Skill（绝不创建工作区或启动知识生产），任务目的、范围和调度仍由 Context 主工作流掌控。

```mermaid
flowchart TD
  ask["你用自然语言<br/>请求新 Indexer"] --> clarify["创建器只询问会影响结果的<br/>缺失选择"]
  clarify --> write["编写 SKILL.md，只附带<br/>有用的参考、模板或脚本"]
  write --> check["验证资源和脚本，<br/>用匿名的真实材料试运行"]
  check --> report["汇报文件、支持的输入<br/>和限制"]
  report --> install["你通过自己选择的<br/>渠道安装"]
  install --> use["你请 Context 把它<br/>用于选定的材料"]
```
<!-- /context:section -->

<!-- context:section id="when" -->
## 先判断：真的需要新建 Indexer 吗？

| 你的需求 | 正确做法 |
| --- | --- |
| **单个工作区的措辞、受众或页面版式不对** | 改大纲或模板即可（[页面与主题定制](../outputs-and-sites/page-and-theme-customization.md)）——**无需新建 Indexer** |
| **内置 Indexer 适用，但框架/业务层需要额外规则** | 建一个**专项 Indexer**，与内置 Indexer 协同工作 |
| **内置读写方式不合适，且规则需跨项目复用** | 建一个**独立 Indexer**，并在工作区中显式替换（[选择、替换与停用 Indexer](providers-and-customization.md)） |

切勿仅因主题陌生就造 Indexer——单一工作区的问题靠改大纲和标题就能更快解决。
<!-- /context:section -->

<!-- context:section id="asking" -->
## 如何向 `context-indexer-create` 提需求

它**不是**斜杠命令——用自然语言明确说“要为代码/文档/笔记/会话摘要创建一个新的 Context Indexer Skill”。提前备好三样信息：

- **输出目录：** Skill 写到哪里；
- **材料类别：** 代码 / 文档 / 笔记 / 会话摘要及具体框架或文档形态；
- **真实匿名样例：** 供创建器实测它声称支持的每一项能力。

```text
请帮我为使用 Acme RPC 框架的代码创建一个 Context Indexer Skill，
放在 ./skills/acme-rpc-indexer。Acme RPC 服务在 *.acme 文件中声明，
并在各模块的服务端入口注册。请用 ./fixtures/acme-sample 中的匿名化示例模块检查效果。
```
<!-- /context:section -->

<!-- context:section id="output" -->
## 交付物清单

- **`SKILL.md`：** 易发现的名称、精准触发边界、支持输入与如实声明的限制；
- **参考文件与模板：** 仅当特定来源规则或读者版式确有帮助时生成；
- **脚本：** 仅当重复操作需要确定性辅助时提供（使用可移植相对路径；简单笔记类无需脚本）。

完成后汇报创建的文件、支持输入、辅助工具行为与剩余限制。
<!-- /context:section -->

<!-- context:section id="anatomy" -->
## 好 Indexer 的核心要素

清晰的材料识别信号、低成本调研步骤、仅在增效时提供的有界脚本、建议读者主题（不硬编码页数）以及忠于来源的写作规则。具体代码与文档写法示例见[编写 Indexer 指引](code-indexers.md)。
<!-- /context:section -->

<!-- context:section id="validation" -->
## 交付前的三层验证

`context-indexer-create` 严格区分**静态检查**、**模型输出评审**与**真实生产试跑**，绝不静默装依赖，也绝不虚报未跑过的测试：

| 检查项 | 覆盖目标 |
| --- | --- |
| **Frontmatter 与全部本地引用** | 确保 Skill 包结构完整 |
| **匿名夹具上的脚本实测** | 空输入、有界局部扫描、异常与恢复、不越出范围、零密钥/源码原文泄露 |
| **非理想路径输出测试** | 有效产出、证据不足时的诚实表达、既有文章修订 |
| **各声明类别的代表性差异** | 如未采纳提议、需深读文档、或同模块多技术栈 |

未经测试的材料类别绝不写入支持声明。
<!-- /context:section -->

<!-- context:section id="try" -->
## 在独立测试工作区端到端试跑

对外分享前，先在本地安装（[选择、替换与停用 Indexer](providers-and-customization.md)），新建一个独立测试工作区运行 `/c4a:context`，核对开工报告与生成页面是否符合你的样本预期——只有真实的 Context 工作流才能验证端到端兼容性。
<!-- /context:section -->

<!-- context:section id="install" -->
## 安装并推广使用

1. 通过团队渠道安装可移植 Skill，并重启/刷新 Agent 宿主。
2. 在 `/c4a:context` 中明确指明哪些材料使用该 Skill（以及替换哪个内置 Indexer），确认实际选用结果并抽检页面。

工作区只持久化已批准页面、来源与范围（不锁死临时 Skill 选择），因此其他同事在新机器上无需装你之前的 Skill 也能正常续跑生产。

**延伸阅读：** [编写 Indexer 指引](code-indexers.md) · [选择、替换与停用 Indexer](providers-and-customization.md)。
<!-- /context:section -->
