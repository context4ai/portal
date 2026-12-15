---
title: 把运维手册写成知识
description: 如何把运维手册写成知识文章，通过 Agent 对话使用它们，避免凭据进入知识，并让运维手册保持最新。
translation:
  locale: zh-CN
  artifact_ref: da3d3b26-40b2-4183-b9d7-73cff0b8980f
  source_digest: a9571fd7ffc1bef1de44e34b275822e046e184acc29d895b9d0655c94ff5fffd
  translated_at: 2026-12-15T11:56:37.347Z
---

# 把运维手册写成知识

<!-- context:section id="goal" -->
把部署、缓存轮换、服务巡检等运维 SOP 沉淀为 Context 文章，一份内容**人机共用**：研发人员在文档站阅读，知识服务 Agent 在对话中直接按手册在运行时里执行命令并汇报结果：

```text
按我们的“重启卡住的消费者”运维手册处理 payments 集群，在做任何改动之前先告诉我你发现了什么。
```

知识服务 Agent 的搭建方法见[构建知识服务](./building-a-knowledge-service.md)。
<!-- /context:section -->

<!-- context:section id="capture" -->
## 按手册当前存放位置选择采集方式

| 运维手册当前在哪里 | 推荐接入方式 |
| --- | --- |
| **只在人脑或群聊记录里** | 保存为**笔记**（原文、逐字摘录或带标注摘要；未敲定提议仍标为提议，见[笔记与会话摘要](../registering-sources/notes.md)） |
| **和代码放在一起**（`docs/`、`.agents/skills/`） | 链接为**同仓库内容**，随代码演进而直接被 Context 引用（[链接已有的文档与 Skill](../registering-sources/same-repository-docs.md)） |
| **文档目录或飞书文档** | 作为**文档来源**登记（[文档目录](../registering-sources/document-directories.md) · [飞书文档](../registering-sources/lark-documents.md)） |

```text
把 docs/runbooks 下的值班运维手册添加为仓库内容，并把这个讨论串里的步骤保存为缓存清空流程的笔记。
```

**让手册开箱可被 Agent 执行：** 写清楚确切命令、预期输出、成功/失败判据，以及哪些高危步骤必须先停下来问人。若已有现成外部 Skill 封装了这些命令，直接以[外部入口](../registering-sources/external-entrances.md)链接过去而不是复制步骤（入口仅做导航，可追溯结论仍需绑定真实来源）。
<!-- /context:section -->

<!-- context:section id="secrets" -->
## 只写环境变量名，绝不写密钥值

把操作所需的密钥配在 Agent 运行时的环境变量中；运维知识文章里**只写变量名、绝不写实际值**，确保凭据留在服务端，产出的知识包和网站可以放心分发。
<!-- /context:section -->

<!-- context:section id="maintain" -->
## 保持运维手册不过时

- **流程变更：** 更新源材料后让 Agent 跑增量更新，自动修订受影响页面。
- **来源没错但文章有误导：** 单页定向修复（[修订页面](../review-and-revision/revising-a-page.md)）。
- **知识文章比原文档更准确：** 通过[回写上游](../updates-and-versions/writing-back-upstream.md)保持双端一致。
<!-- /context:section -->
