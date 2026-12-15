---
title: 选择添加材料的方式
description: 每种材料（代码、文档目录、飞书文档、笔记、会话摘要、同仓库的文档与 Skill，或外部入口）该用哪种方式添加，以及如何在一次请求中添加多个来源。
translation:
  locale: zh-CN
  artifact_ref: 8d6384ca-b7a3-46ae-8a46-82c64a65008a
  source_digest: 0295224c12394d06d6f4d0ffc6bfaaa424c5f1d324710dc49471077c2a559a57
  translated_at: 2026-12-15T11:56:37.347Z
---

# 选择添加材料的方式

<!-- context:section id="goal" -->
在 Agent 动笔之前，必须先明确允许它读取和引用哪些材料。**添加来源只界定范围**——不决定写哪些页面（那一步在[开工报告](../planning-and-production/start-reports.md)中决定）。

> **范围很大？** 一次添加很多来源，不等于一口气生成超大站点。只要任务覆盖**超过 30 份文档**或需要深入调研**两个及以上仓库**，Agent 会先分阶段规划（[分阶段规划大型项目](../planning-and-production/planning-large-projects.md)）。
<!-- /context:section -->

<!-- context:section id="material-kinds" -->
## 选对来源类型

| 你的材料 | Context 如何处理 | 对应指南 |
| --- | --- | --- |
| **代码仓库或 monorepo 中的包** | 固定到 Agent 读取的确切 commit | [代码仓库](code-repositories.md) |
| **本地 Markdown 文件或文档目录** | 采集为可供页面引用的可复现快照 | [文档目录](document-directories.md) |
| **外部按版本发布的文档或即将归档的资料集** | 按确切版本安装持续跟进，或一次性吸收后冻结 | [按版本发布与即将归档的资料](versioned-external-content.md) |
| **飞书文档与 Wiki 页面** | 连同图片、表格、附件及其他嵌入资源一并采集 | [飞书文档](lark-documents.md) |
| **你手头已有的摘录、决定、观察** | 直接保存为可引用的笔记 | [笔记与会话摘要](notes.md) |
| **一次 Agent 对话的结论** | 保存为有边界的会话摘要 | [笔记与会话摘要](notes.md) |
| **与工作区同仓维护的文档和 Skill** | 原地链接与引用，绝不复制或重写 | [链接已有的文档与 Skill](same-repository-docs.md) |
| **只需供读者外跳的站点、Skill、仓库或包** | 声明为外部入口，不作为证据采集 | [外部入口](external-entrances.md) |

拿不准用哪一种？直接描述材料和读者需求，Agent 会建议最合适的方式，并在可能扩大范围前先问你。
<!-- /context:section -->

<!-- context:section id="checkpoint" -->
## 一次请求添加多个来源

无需逐个登记，在一条消息里全部列出即可：

```text
把 ../billing-service 作为代码，把 ../docs/user-guide.md 作为产品文档，
再加上这个 Wiki 页面：https://example.larkoffice.com/wiki/example-token
```

Agent 会在同一批次中统一登记，互不干扰。较长的登记过程会持续记录断点：中途中断后只需让 Agent 继续，它会对照当前已登记状态逐项复核，不会盲信中断前日志。同一个 monorepo 的多个包也可以一起列出，每个包都会按仓库内相对目录登记为独立来源（见[代码仓库](code-repositories.md#how-a-package-is-registered)）。完整参数见[CLI 命令](../../product/reference/context/cli-commands.md)。
<!-- /context:section -->

<!-- context:section id="failure" -->
## 失败与中断如何处理

- **部分失败保留已完成进度：** 失败项之前成功登记的来源全部保留；Agent 会列出成功项与失败项，你只需修复失败项再继续。
- **事前全量校验拒绝非法字段：** 写入前先校验整批请求；若某条目包含该类型不支持的字段，不会写入任何内容，报错会列出合法字段供修正后重提。
- **同一工作区串行登记：** 已有登记进行中时请等它完成，不要并发再起；若强行中止导致工作区锁住，先让 Agent 恢复再继续。
<!-- /context:section -->
