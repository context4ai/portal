---
title: 代码仓库
description: 将一个仓库或 monorepo 中选定的包添加为固定到某个 commit 的来源，并了解在另一台机器上以及代码继续演进时会发生什么。
translation:
  locale: zh-CN
  artifact_ref: d929e5f1-7f84-4525-93f8-4bfd5729453d
  source_digest: 49a111a1d7c345634e94e5c8d7c76b9650bf628e370eb56df2fe6c59f21b5506
  translated_at: 2026-12-15T11:58:13.979Z
---

# 代码仓库

<!-- context:section id="goal" -->
已登记的代码仓库是一条**固定版本的来源边界**：限定 Agent 写作时允许读取和引用的精确 commit，避免已批准页面脚下的代码漂移。登记本身不决定写什么，写什么在[开工报告](../planning-and-production/start-reports.md)中敲定。

```mermaid
flowchart LR
  you["你指定一个本地检出"] --> agent["Agent 找到该目录"]
  agent --> ctx["Context 读取其远程地址<br/>和当前 commit"]
  ctx --> reg["已登记的来源<br/>固定到该 commit"]
  reg --> plan["规划和写作<br/>只读取该 commit"]
```
<!-- /context:section -->

<!-- context:section id="ask" -->
## 告诉 Agent

用自然语言说明本地检出和读者关心的模块：

```text
请把 ../payments-service 作为代码来源。读者需要了解退款流程；
跳过旧的管理模块。
```

如果你已经点名确切的本地模块，Agent 不会让你重复或手动贴远程 URL——它会自动定位磁盘路径并读取远程地址与当前 commit；只有在名称有歧义、找不到匹配或选择结果会扩大范围时才反问你。
<!-- /context:section -->

<!-- context:section id="recorded" -->
## 记录了哪些信息

Context 记录仓库远程地址、所选模块以及固定的 commit SHA。生成页面的每条引用都直指该 commit，读者可随时打开准确行号核查。代码无需额外采集步骤，Agent 直接在该 commit 上读取。同批添加的多个仓库和文档共用同一个登记日期。

完整参数见[CLI 命令](../../product/reference/context/cli-commands.md)。
<!-- /context:section -->

<!-- context:section id="monorepo" -->
## Monorepo：按包选择，不要扫整棵树

Context **绝不会**根据当前目录、包名或 Git 远程自行扩大边界。遇到多包 monorepo 时，Agent 会列出包路径并让你挑选，然后把每个选中包登记为独立来源。

务必在登记时显式选包——后续文件过滤无法补选包。提前剔除废弃或无关区域可节省阅读时间与 token，但不要仅凭目录名显旧就轻易舍弃。
<!-- /context:section -->

<!-- context:section id="package-scope" -->
## 如何登记单个包

每个选中包按其在仓库内的**相对目录**登记（`.` 代表整个仓库），Agent 只读该子树且所有引用均落入其中。支持三种方式：

1. 直接指向本地检出中的**包目录**——Context 自动推断仓库、当前 commit 与相对目录。
2. 指向**检出根目录**并注明相对包目录。
3. 只提供**远程 URL、固定 commit SHA 与包目录**——适合本机尚无检出时提前登记。

**提交校验规则：**

- **本地检出：** 该 commit 必须存在（若仅 `origin` 有则拉取一次）；两边都不存在（如拼错 SHA）直接拒绝。
- **通过 Source Graph**（[更新知识](../updates-and-versions/updating-knowledge.md)）：Source Graph 必须能读取该 commit，或远端有分支/标签指向它以便更新时准备——否则拒绝（包括 Source Graph 不可达或未授权）。无分支/标签指向的较旧 commit 仍可按明确要求带警告登记。

仓库外目录会被拒绝；若本地路径已位于某个包内，再传一个冲突目录也会被拒而非悄悄二选一。同一仓库多个包可共享一份检出。详见[CLI 命令](../../product/reference/context/cli-commands.md)。
<!-- /context:section -->

<!-- context:section id="parsers" -->
## 代码如何被解析

你无需按仓库手工配置解析器——所选 Indexer 会先看语言、清单文件、入口、路由和契约，再调用能回答读者问题的最小解析器集合。社区内置解析器覆盖 **TypeScript/JavaScript、Go、Rush monorepo、Thrift、Protobuf、Markdown/MDX、API 契约、样式表与 SQL schema**。详见[代码抽取](../../architecture/knowledge/code-extraction.md)。
<!-- /context:section -->

<!-- context:section id="clones" -->
## 在另一台机器上打开工作区

Git 只保存重新找回代码所需的元信息（远程地址、固定 commit、模块路径），不提交代码检出本身。换机器后若任务需要读代码，Agent 提供三种选择：

1. 指向**已有的本地检出**；
2. 指定一个**有边界的目录**让它查找匹配检出；
3. 由 Context 将已登记仓库**克隆到工作区临时目录**。

**克隆行为与护栏：**

- 始终检出**登记的精确 commit**，保证已有知识可复现。
- 优先使用**浅克隆 + 部分克隆**（Git 支持时）：若所有已登记模块都限定在包目录内，则只检出这些目录；知识引用的文件内容在后续更新需要时按需拉取。
- **超时与安全：** Git 持续报告进度时不会中断，停滞约 5 分钟或总计超过 30 分钟时中止；报错只报来源名，不泄露凭据。
- 普通模式下克隆前先征得你同意（[全托管模式](../planning-and-production/managed-mode-and-review-policy.md)下会自动恢复选定范围内的仓库），绝不扫描未指定的磁盘根目录，也绝不用其他分支或相似仓库顶替。
<!-- /context:section -->

<!-- context:section id="later" -->
## 代码继续演进时

已登记仓库的 commit 在你主动前移前保持不动。执行 `context source add repo <日期> --module <名称> --ref <sha>` 只修改登记记录：当已有知识基于旧 commit 生产时，命令的 `next` 提示和工作区 Route 都会指向 `context update --pending` 来处理新 commit。

想让知识跟上新代码，直接发起更新即可：Agent 准备新 commit、对比已批准页面实际引用的文件，再向你确认哪些页面需要修订。只有所选修订通过审核并重建产物后，知识基线才会推进到新 commit。详见[更新知识](../updates-and-versions/updating-knowledge.md)。
<!-- /context:section -->
