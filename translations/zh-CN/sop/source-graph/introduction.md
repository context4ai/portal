---
title: Source Graph 是什么
description: Context Source Graph 是什么、为 AI Agent 读代码解决什么问题、为什么它对 Context
  用户是可选的、什么时候值得接入，以及如何从在线演示或你自己的实例开始。
translation:
  locale: zh-CN
  artifact_ref: 21b1ee4b-5485-4486-8e5c-60598d6e8dea
  source_digest: 28eca8c871dbd849bb8f3a60cc71e450c24da30687369a1835a61b7639d8543a
  translated_at: 2026-11-30T05:48:44.967Z
---

# Source Graph 是什么

<!-- context:section id="purpose" -->
**Context Source Graph 让人、脚本和 AI Agent 无需克隆仓库，就能在确定的 Git 提交上搜索和阅读代码。** 结果来自预先建好的索引，毫秒级返回；每个结果都标明读取所用的提交，同一个问题总能拿到同样的证据。

它开源、可自托管。公开的只读 [在线演示](https://context4ai.org/sourcegraph/) 同时提供本文档站自己的 Context 知识工作区 `context4ai/portal`，以及 `context4ai/context`、`context4ai/sourcegraph` 和 `context4ai/agent-graph` 的源码，所以你马上就能试用代码搜索，也能试试“先读知识”的问答。本节的指南介绍如何接入实例、如何与 Context 配合使用，以及面向管理员的登记仓库、自托管、安全保护和运维。
<!-- /context:section -->

<!-- context:section id="problem" -->
## 它解决什么问题

Agent 回答代码问题时，通常只需要少量确切的代码行，而不是整个仓库。它的工作是针对并未检出的代码，进行很多轮小而精确的“先搜索、再阅读”。把每个仓库都按正确版本克隆到每个 Agent 沙箱里很慢；在检出目录上运行 `rg` 或 `git grep`，每次调用又要把同样的内容完整扫描一遍。

Source Graph 把这部分工作挪到提问之前：它在后台为每个已登记仓库保持镜像和索引，查询读取的是预先建好的索引，而不是扫描工作树。仓库越大，差距越明显。
<!-- /context:section -->

<!-- context:section id="what" -->
## 你能得到什么

- **快速搜索。** 服务端的索引搜索通常在 5 ms 内完成；与调用方部署在同一区域时，含网络在内的完整请求也远低于 100 ms。在演示实例上，一次在本地检出目录里 `rg` 约需 61 ms 的字面量搜索，大约 1 ms 就能返回。速度从何而来，见 [固定版本的搜索与阅读](../../architecture/source-graph/pinned-search-and-reads.md)。
- **可复现的读取。** 已登记仓库的任何分支或标签，在读取任何内容之前都先解析为一个完整提交，因此搜索命中、它指向的文件和之后的差异，描述的是同一个快照。分支和标签可以按名称、作者、标题或日期列出和搜索，最新的在前，Agent 因此能找到问题所涉及的版本。
- **为 Agent 而生。** 同样的操作（列出仓库、查找分支和标签、解析版本、搜索、读取一段或多段代码、列出目录、比较两个提交）在网站、HTTP API、MCP 服务器和命令行客户端上都可用。任何支持 Streamable HTTP 的 MCP 客户端都能接入；匿名访问为只读，且仅限公开仓库。仓库也可以设为私有，只对其创建者、管理者和管理员可见。
- **无需等待索引即可搜索。** 还没有索引的提交也照样能搜索——用最近的索引加上之后变化的文件，或者扫描它的文件——并在答案中说明。
- **不检出代码就能更新。** 只含元数据的 diff、原始文件读取、递归目录清单以及按提交和路径的可用性检查，让 Context 等工具无需克隆就能保持知识最新。
- **标签、Token 范围和手动更新。** 为仓库加标签，把个人 Token 收窄到带标签的仓库或非公开仓库，并可登记只在请求时更新的仓库。
- **快照保留。** 只浅层同步分支最新提交、按需准备任意提交的快照，并为每个仓库设置存储预算，让磁盘占用可预期。仓库用满容量时，最旧的快照会最先被释放，而当前的分支最新提交和在仓库设置中固定的版本会被保留。
- **占用小。** 一个进程同时管理 Git 镜像、搜索引擎和后台建索引。默认数据库为 SQLite，也支持 PostgreSQL 和 MongoDB。
<!-- /context:section -->

<!-- context:section id="context" -->
## 为 Context 加快读取代码

默认情况下，Context 从本地仓库或对所引用提交的稀疏部分克隆中读取答案背后的代码，这需要一些时间。有 Source Graph 时，它能在同一提交上更快地读取同样的代码。Source Graph 是一项只为性能服务的渐进增强：不使用它，答案质量也不会改变。如何接入以及如何选择读取方式，见 [连接 Agent、脚本和命令行使用 Source Graph](connecting.md#choose-how-context-reads-code)。

反过来，Source Graph 也可以脱离 Context 使用。只要实例上既有团队的知识仓库，也有它的代码，任何 MCP 客户端只凭一段检索提示词就能基于两者作答；参见 [在 Agent 中通过 MCP 查询](../querying-knowledge/querying-via-mcp.md)。
<!-- /context:section -->

<!-- context:section id="when" -->
## 什么时候值得接入

当 Agent 或脚本经常需要本地没有的仓库代码、回答必须引用确切的提交，或者同一批仓库每天被反复查询时，就值得接入 Source Graph。对于你正在修改的代码，本地检出仍然更简单。

Source Graph 是一个在固定版本上做文本搜索与阅读的服务。每个实例在本地磁盘上持有自己的镜像和索引；扩容的方式是让多个实例分别负责互不重叠的仓库，而不是在同一份数据上运行多个副本。
<!-- /context:section -->

<!-- context:section id="start" -->
## 三步开始

1. **试用在线演示。** 打开 [https://context4ai.org/sourcegraph/](https://context4ai.org/sourcegraph/)，直接在浏览器中搜索和阅读代码，无需账号。
2. **接入你的 Agent。** 打开站点的 **Connect**（接入）页面，复制适用于你的 Agent 宿主的配置。MCP、HTTP、CLI 和凭据的用法见 [连接 Agent、脚本和命令行使用 Source Graph](connecting.md)；`npm i -g @c4a/sourcegraph` 安装 CLI，`npx skills add context4ai/sourcegraph --skill sourcegraph` 安装 Agent 技能。想马上向本站的知识提问，按 [在 Agent 中通过 MCP 查询](../querying-knowledge/querying-via-mcp.md) 操作即可。
3. **为自己的仓库运行实例。** 用 Docker 启动，配置 Google 或 GitHub 登录，第一个完成验证的用户会成为管理员并登记仓库。具体步骤见 [运维：自行部署 Source Graph](self-hosting.md) 和 [登记和管理仓库](registering-repositories.md)。
<!-- /context:section -->

<!-- context:section id="next" -->
## 下一步

| 如果你想… | 阅读 |
| --- | --- |
| 接入你的 Agent、脚本或 CLI | [连接 Agent、脚本和命令行使用 Source Graph](connecting.md) |
| 让 Context 无需克隆即可读取所引用的代码 | [选择 Context 读取代码的方式](connecting.md#choose-how-context-reads-code) |
| 在任意 MCP 客户端中基于团队的知识和代码作答 | [在 Agent 中通过 MCP 查询](../querying-knowledge/querying-via-mcp.md) |
| 添加仓库和 Monorepo 路径组 | [登记和管理仓库](registering-repositories.md) |
| 部署并配置自己的实例 | [运维：自行部署 Source Graph](self-hosting.md) |
| 设置登录并决定谁可以读取 | [运维：登录与权限](authentication-and-access-control.md) |
| 监控健康状态和任务，并修复常见错误 | [运维：日常运维与排障](operations.md) |
| 了解服务是如何构建的 | [架构概览](../../architecture/source-graph/overview.md) 和 [固定版本的搜索与阅读](../../architecture/source-graph/pinned-search-and-reads.md) |
| 查阅路由、工具、参数和设置 | [HTTP 与 MCP 接口](../../product/reference/source-graph/http-and-mcp.md)、[CLI](../../product/reference/source-graph/cli.md)、[搜索语法](../../product/reference/source-graph/query-syntax.md) 和 [配置](../../product/reference/source-graph/configuration.md) |
<!-- /context:section -->
