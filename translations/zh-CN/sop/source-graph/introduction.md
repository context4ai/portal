---
title: Source Graph 是什么
description: Context Source Graph 是什么、为 AI Agent 读代码解决什么问题、为什么它对 Context
  用户是可选的、什么时候值得接入，以及如何从在线演示或你自己的实例开始。
translation:
  locale: zh-CN
  artifact_ref: 21b1ee4b-5485-4486-8e5c-60598d6e8dea
  source_digest: abf0297859f46df1886549c6ea168abf78593cb6a349d7bca29b251aee5289fd
  translated_at: 2026-12-15T11:56:37.347Z
---

# Source Graph 是什么

<!-- context:section id="purpose" -->
**Context Source Graph 让人、脚本与 AI Agent 无需克隆仓库，就能在精确 Git 提交上毫秒级搜索和阅读代码。** 每次查询直接读取预建索引，且每条结果都标明完整 commit SHA，确保引用 100% 可复现。

它开源、可自托管。现在即可打开匿名只读的[在线演示](https://context4ai.org/sourcegraph/)试跑——已索引 `context4ai/portal`（本站工作区）及 `context4ai/context`、`context4ai/sourcegraph`、`context4ai/agent-graph`。
<!-- /context:section -->

<!-- context:section id="problem" -->
## 解决什么痛点

AI Agent 回答代码问题很少需要整份克隆，只需要多轮短平快的*搜索 → 精读几行*。把大仓库逐一克隆进每个沙箱太慢，反复在本地工作树跑 `rg`/`git grep` 每次又都在全量重扫。Source Graph 把镜像同步与建索引前移到后台，查询直接命中现成索引。
<!-- /context:section -->

<!-- context:section id="what" -->
## 核心能力

- **毫秒级搜索：** 服务端索引搜索通常 `< 5 ms`（同区域含网络 `< 100 ms`；演示实例上本地 `rg` 约 61 ms 的字面搜索在这里仅约 1 ms，原理见[固定版本的搜索与阅读](../../architecture/source-graph/pinned-search-and-reads.md)）。
- **固定提交可复现：** 分支与标签读取前均先解析为 40 位完整 commit SHA，确保搜索命中、文件读取与 diff 基于同一快照（`refs` 还支持按时间倒序列出和筛选分支/标签）。
- **四端统一入口：** Web UI、HTTP API、Streamable HTTP MCP 与 CLI，提供公开匿名只读访问及私有仓库精细可见性（创建者 / 管理者 / 管理员）。
- **未建索引照样搜：** 尚无专属索引的提交自动走“最近索引 + 增量文件”或直接扫描，并在返回中标明。
- **免克隆更新知识：** 纯元数据 diff、原始文件读取、递归列目录及提交/路径可用性探测，让 Context 无需克隆即可刷新知识。
- **标签、细粒度 Token 与存储预算：** 支持仓库打标、按标签/可见性收窄个人 API Token、按需手动同步与单仓磁盘预算（浅层同步分支头 + 按需准备任意提交，超限时优先淘汰最旧的非受保护快照）。
- **极简部署：** 单进程管齐 Git 镜像、搜索与后台建索引，默认 SQLite，也支持 PostgreSQL / MongoDB。
<!-- /context:section -->

<!-- context:section id="context" -->
## Context 的可选加速项

不接 Source Graph，Context 照样开箱即用（自动回退到本地检出或稀疏部分克隆）。接入 Source Graph 是**纯粹的性能加速**——问答质量保持一致，而固定提交读码从秒级降到毫秒级（[选择 Context 读取代码的方式](connecting.md#choose-how-context-reads-code)）。

Source Graph 也能独立服务于任意 MCP 客户端：只要实例上托管了团队的知识仓和源码仓，配一段检索提示词就能零安装直接问答（[在 Agent 中通过 MCP 查询](../querying-knowledge/querying-via-mcp.md)）。
<!-- /context:section -->

<!-- context:section id="when" -->
## 什么时候值得接入

当 Agent 或脚本经常查本地没有的仓库、回答必须锁定精确提交，或高频并发检索同一批仓库时强烈建议接入（正在手改的本地代码直接读检出即可）。

> **扩容模型：** 每个实例在本地磁盘独占自己的镜像与索引；水平扩容方式是把不同仓库分散到不同实例，而非多副本共享同一存储。
<!-- /context:section -->

<!-- context:section id="start" -->
## 三步快速体验

1. **打开公开演示：** 访问 [https://context4ai.org/sourcegraph/](https://context4ai.org/sourcegraph/) 直接搜索和读码，无需登录。
2. **接入 Agent 或终端：** 从站点 **Connect** 页复制宿主配置（[连接 Agent 与工具](connecting.md)），安装 CLI（`npm i -g @c4a/sourcegraph`）与 Skill（`npx skills add context4ai/sourcegraph --skill sourcegraph`）；或直接体验零安装 MCP 问答（[在 Agent 中通过 MCP 查询](../querying-knowledge/querying-via-mcp.md)）。
3. **自托管自有仓库：** 用 Docker 启动、配置 Google/GitHub 登录（首位验证用户自动成为管理员）并登记仓库（[运维：部署](self-hosting.md) · [管理仓库](registering-repositories.md)）。
<!-- /context:section -->

<!-- context:section id="next" -->
## 下一步去哪

| 目标 | 推荐阅读 |
| --- | --- |
| 接入 Agent、脚本或 CLI | [连接 Agent、脚本和命令行使用 Source Graph](connecting.md) |
| 让 Context 免克隆读取引用代码 | [选择 Context 读取代码的方式](connecting.md#choose-how-context-reads-code) |
| 任意 MCP 客户端零安装查知识 + 代码 | [在 Agent 中通过 MCP 查询](../querying-knowledge/querying-via-mcp.md) |
| 登记仓库与 Monorepo 路径组 | [登记和管理仓库](registering-repositories.md) |
| 自部署、登录鉴权与日常运维 | [部署](self-hosting.md) · [登录与权限](authentication-and-access-control.md) · [日常运维](operations.md) |
| 架构原理与接口参考 | [架构概览](../../architecture/source-graph/overview.md) · [HTTP 与 MCP](../../product/reference/source-graph/http-and-mcp.md) · [CLI](../../product/reference/source-graph/cli.md) · [搜索语法](../../product/reference/source-graph/query-syntax.md) · [配置](../../product/reference/source-graph/configuration.md) |
<!-- /context:section -->
