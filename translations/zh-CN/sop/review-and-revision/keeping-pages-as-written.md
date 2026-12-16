---
title: 原样纳入页面
description: 把团队已有的页面原样纳入知识库，与代码核对，并对每条修订建议做出决定。
translation:
  locale: zh-CN
  artifact_ref: sha256:9c860f717092e1a038316a7465118dab3c9aa05db7da7dc6b25a21b386927468
  source_digest: ea8e1920f23808f4d6496aa95881c31b8e036bf9d284edddbbd53cf8e079c751
  translated_at: 2026-12-15T11:56:37.347Z
---

# 原样纳入页面

<!-- context:section id="goal" -->
有些文档必须保留一字不改的原措辞——团队依赖的值班 SOP、合规制度或仍由原作者担责的运维手册——同时你又希望它们进入知识库目录、随知识包分发，并接受代码一致性核验。把需求设为**原样纳入**即可满足：每页完整保留原标题、章节、顺序与正文，**只**在段落与代码矛盾时提出修订建议，交由你拍板。

```mermaid
flowchart LR
  orig["原页面"] --> art["文章：标题、章节<br/>和措辞不变"]
  art --> check{"与代码<br/>矛盾？"}
  check -->|否| keep["原样保留"]
  check -->|是| prop["修订建议<br/>显示在审核报告中"]
  prop --> decide["由你决定"]
```
<!-- /context:section -->

<!-- context:section id="ask" -->
## 如何提出

先用 `--layout tree` 把资料集登记为[文档来源](../registering-sources/document-directories.md)（若持续按版本发布，同时记下仓库与版本出处，见[按版本发布与即将归档的资料](../registering-sources/versioned-external-content.md)），再告诉 Agent：

```text
把运维 wiki 里的值班页面原样纳入。标题、章节和措辞都保持不变，
并用订单服务和计费服务的代码核对。
```

Agent 会在需求上设置 `preserve_original: true` 并把相关代码仓库挂为辅助来源。缺少这些辅助仓库时，页面只能引用原文档，无法发现与代码的矛盾。
<!-- /context:section -->

<!-- context:section id="writing" -->
## 写作时会怎么处理

- **1:1 完整保留：** 每篇原文档成为一篇独立文章，标题、小节标题、内容顺序和措辞原封不动；只要不与代码冲突，原有风格绝不改动。
- **双重引用：** 每个章节同时引用所复现的原文行号，以及该段描述的代码位置。
- **有据可查的修订建议：** 一旦发现段落与代码矛盾或描述已下线行为，写作者会在草稿中放入修正文本并附上建议，展示精确原文、注明是一开始**写错**还是随代码变更**过时**，并附上证明代码行。
<!-- /context:section -->

<!-- context:section id="decide" -->
## 在审核报告中裁决建议

[审核报告](reading-review-reports.md)会把每条建议直接显示在对应文章上方，你可以逐条三选一：

| 选择 | 对知识库文章的影响 | 对上游原文的影响 |
| --- | --- | --- |
| **采纳，并同步修正原文** | 保留修正文本 | 向原文负责人提议更正（[回写上游](../updates-and-versions/writing-back-upstream.md)） |
| **只在这里修订** | 保留修正文本 | 保持不变 |
| **保留原文** | 恢复原文段落（仍保留代码引用） | 保持不变 |

Agent 按你的选择更新文章、记入本批次 changelog 并清除建议（修订建议仅在审核期存在，事后由文章、changelog 与 Git 历史承载记录）。

> **全托管 / 例行更新模式下：** 在[全托管模式](../planning-and-production/managed-mode-and-review-policy.md)或[例行更新](../updates-and-versions/scheduled-updates.md)中，Agent 仅修订知识库文章并在总结报告中逐条列出，方便你事后随时改判。
<!-- /context:section -->

<!-- context:section id="later" -->
## 代码后续变化时

由于保留的段落始终挂着代码引用，后续代码改动会通过常规[更新流程](../updates-and-versions/updating-knowledge.md)自然触达这篇文章。你已明确保留的矛盾不会反复重提，除非所引用的代码在你决定之后再次变更。
<!-- /context:section -->
