---
title: 外部入口
description: 声明外部知识站点和 Skill，让读者可以跳转过去，而不把它们作为证据采集。
translation:
  locale: zh-CN
  artifact_ref: 9e5aef24-16bb-4f72-9488-298444ea7de7
  source_digest: 2dd78f84ca67f26a5bf1a0b90cd0fbe5c1b095af6adec10ba27a0c74c9c285c6
  translated_at: 2026-12-15T11:56:37.347Z
---

# 外部入口

<!-- context:section id="goal" -->
有时读者需要稳定跳转到知识库之外的资料——例如其他团队的工程手册或发布在另一个仓库的 Skill。把它们声明在 `imports.yaml` 里作为**外部入口**：Context 绝不下载、安装或采集它们，但页面和知识包可以通过 ID 干净地链接过去。

| 目标 | 适用工具 |
| --- | --- |
| **给读者提供指向外部站点、仓库或 Skill 的跳转链接** | **外部入口**（`imports.yaml`） |
| **需要证据可溯源并跟踪上游变更** | 登记并采集为来源（[选择添加材料的方式](source-batches.md)） |
| **引用当前同一仓库里的文档或 Skill** | [链接已有的文档与 Skill](same-repository-docs.md) |
<!-- /context:section -->

<!-- context:section id="declare" -->
## 声明入口

需要长期关联时告诉 Agent（问答过程中的临时查阅绝不会自动登记入口）：

```text
把我们的工程手册 https://docs.example.org/engineering/ 添加为外部入口，
命名为 engineering-guide，描述为“Engineering conventions”。
```

- 每个入口都必须有**稳定 ID** 和**不含凭据的 HTTP(S) URL**（严禁把访问令牌放进查询参数）。
- 可选提示字段：`kind`（如 knowledge 或 Skill）、`title`、`description`、`path`、`version`。
- 当目标本身身份改变时，请启用**新 ID**，不要复用旧 ID。
<!-- /context:section -->

<!-- context:section id="link" -->
## 在页面中引用入口

请 Agent 在合适位置链接该入口。Markdown 源文中按 ID 引用：

```markdown
See the [Engineering guide](context:import/engineering-guide).
```

构建时 Context 会将 ID **原样替换**为声明的 URL——绝不猜测地址、拼接路径或改写版本。若引用了未知 ID，会降级为纯文本并给出构建警告。

想给读者提供全部入口的总目录？可以让 Agent 在知识包（以及可选的站点导航）中添加一个**入口页**。由于该页直接渲染声明信息，在公开私有链接前请先确认适合目标受众。
<!-- /context:section -->

<!-- context:section id="evidence" -->
## 入口只做导航，不做证据

外部入口**从不被引用**，也不会进入任何页面的证据链。当你让 Agent 检查外部入口是否有更新时，它会使用自身已获授权的工具比对最新与声明版本——无法访问的目标报告为“版本未知”而非“有变更”，Context 本身从不访问外部服务。

冷启动阶段如何配合使用外部入口、正式来源与手工原件，见[知识库冷启动](../practices/cold-start.md)。
<!-- /context:section -->
