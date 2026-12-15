---
title: 连接 Agent、脚本和命令行使用 Source Graph
description: 把你的 Agent 接入 Source Graph，让 Context
  无需克隆就能读取被引用的代码；再接入浏览器、脚本或命令行客户端，选择合适的凭据，选定要读取的分支、标签或提交，并遵循先搜索、再读取的循环。
translation:
  locale: zh-CN
  artifact_ref: 154d582d-953d-40e3-afd5-f214c2c17909
  source_digest: 10641f6a147efb242e846297be7b4a6034ba54ebe7ed80178061826fd2a54b9e
  translated_at: 2026-12-15T11:56:37.347Z
---

# 连接 Agent、脚本和命令行使用 Source Graph

<!-- context:section id="goal" -->
每个 Source Graph 实例都在 `/sourcegraph/` 下提供四类统一入口，共享相同规则与提交锁定语义（仅 HTTP API 不提供批量 `read_many`，轻量 `sourcegraph-cli` 不含 `refs` 子命令）：

| 调用方 | 入口 |
| --- | --- |
| **浏览器** | `/sourcegraph/` —— 网页搜索、代码阅读、仓库管理与 **Connect** 接入页 |
| **AI Agent / MCP 客户端** | `/sourcegraph/mcp` —— 无状态 Streamable HTTP，返回 JSON |
| **脚本与服务** | HTTP API —— `/sourcegraph/v1/…`（读取/refs/resolve）与 `/sourcegraph/api/search` |
| **终端** | `sourcegraph`（`npm i -g @c4a/sourcegraph`）或随服务编译的轻量 `sourcegraph-cli` |

> **小贴士：** 站点 **Connect** 页会自动生成带准确地址与鉴权方式的现成配置片段，请优先直接复制。概览与演示见[Source Graph 是什么](introduction.md)。
<!-- /context:section -->

<!-- context:section id="mcp" -->
## 通过 MCP 接入 Agent（供 Context 使用）

1. 若目标实例需要鉴权，先登录并生成个人 API Key（[选择凭据](#choose-a-credential)）；公开演示实例无需凭据。
2. 从站点 **Connect** 页复制 Claude Code、Codex 或 Cursor 的配置。
3. **务必保留服务名 `context-sourcegraph`**，Context 查询 Skill 会按此名称自动发现服务。

```json
{
  "mcpServers": {
    "context-sourcegraph": {
      "type": "http",
      "url": "https://context4ai.org/sourcegraph/mcp?plugins=auto"
    }
  }
}
```

- **鉴权与插件参数：** 需认证实例添加 `"headers": { "Authorization": "Bearer <token>" }`；`plugins` 参数支持 `auto`（默认）、`off` 或最多 16 个逗号分隔插件名。
- **按凭据开放的工具：** 匿名 → 只读工具；个人 Key → 额外开放 `prepare`（管理员/仓库管理者）与 `authorize_cli`（向同机 CLI 签发临时只读令牌，不把 Key 暴露进对话）；服务令牌 → 全部工具（[HTTP 与 MCP 接口](../../product/reference/source-graph/http-and-mcp.md)）。
- **可选 Agent Skill：** 安装 `npx skills add context4ai/sourcegraph --skill sourcegraph`（Claude Code 亦可用 `/plugin install sourcegraph --marketplace context4ai/sourcegraph`），让 Agent 清楚何时选 MCP 何时选 CLI。
<!-- /context:section -->

<!-- context:section id="evidence" -->
## 选择 Context 读取代码的方式

接上 `context-sourcegraph` 后，Context 默认先复用合适的本地检出，否则优先走 Source Graph 而非克隆。你可以在对话里随时覆盖（例如要求*“仅通过 Source Graph 读取”*或*“离线工作”*），也可在知识 Bot 提示词中固定模式。请确保实例覆盖知识工作区及所有依赖源码仓（[缺少某个仓库？](#missing-a-repository)）。
<!-- /context:section -->

<!-- context:section id="missing-repository" -->
## 缺少某个仓库？

未登记仓库和当前凭据无权查看的私有仓库都会返回 `REPOSITORY_NOT_FOUND`。私有仓库仅对创建者、管理者和管理员可见，请找其中任一位加你为管理者（在站点重复填写已有仓库名时会提示登记人）。未登记仓库需由管理员登记（若站点开启自助登记则已登录用户均可），拉取私有远端还需配置对应代码源令牌（[登记和管理仓库](registering-repositories.md)）。
<!-- /context:section -->

<!-- context:section id="credentials" -->
## 选择凭据

| 凭据类型 | 获取方式 | 权限范围 |
| --- | --- | --- |
| **匿名** | 无需 | 公开仓库只读（站点允许时），按客户端限流 |
| **个人 API Key（`sgk_…`）** | 用户设置 → API 令牌 | 以你本人身份访问公开仓库及你创建/管理的私有仓库（管理员 Key **不会**自动扩大到所有私有仓）；可按标签或仅非公开仓收窄范围 |
| **临时只读 Token** | Agent 调 MCP `authorize_cli` → CLI 自动换取 | 在 Key 所属权限内执行搜索、读取与内容准备；空闲 3 小时 / 最长 24 小时过期 |
| **服务令牌** | ≥32 字符，首次启动由 `SOURCEGRAPH_API_TOKEN` 初始化（之后读库） | 全仓库所有 HTTP 与 MCP 操作（登记、建索引、自动化） |

统一使用 `Authorization: Bearer <value>` 传递；无效凭据一律返回 `AUTHENTICATION_REQUIRED`（绝不静默回退匿名）。凭据应放密钥库或环境变量，切勿入库（[运维：登录与权限](authentication-and-access-control.md)）。
<!-- /context:section -->

<!-- context:section id="versions" -->
## 选定分支、标签或提交

`search`、`read`、`list`、`diff` 接受**已监控分支**或 **40 位完整 commit SHA**（省略 revision 默认取默认分支最近同步头）。对于未监控分支或标签：

1. **用 `refs` 发现：** 按创建时间倒序列出远端分支/标签（支持 `kind=branch|tag|all`、`query`、`author`、`title`、`since`、`until`、`sort=name`、`first=1..100`、`after=<next_cursor>`）。
2. **用 `resolve` 解析：** 将任意分支名、标签名、`refs/heads/<name>` 或 `refs/tags/<name>` 转为完整 `commit`、`indexed` 状态与 `source`（`observed` / `catalog` / `remote`）。
3. **在该 SHA 上读取：** 若 `indexed: false`，先由仓库管理者或 MCP `prepare` 准备。`refs` 与 `resolve` 均不拉代码、不建索引。

> **常见边界：** 名称区分大小写；同名分支与标签冲突报 `REF_AMBIGUOUS`（改传 `refs/heads/…` 或 `refs/tags/…`）；拒绝短 SHA、`HEAD` 与版本表达式；把未监控分支直接传给搜索/读取报 `BRANCH_NOT_MONITORED`；超大仓首次列 `refs` 可能返回 `REFS_CATALOG_PREPARING` 并带 `Retry-After`。
<!-- /context:section -->

<!-- context:section id="http" -->
## 调用 HTTP API

每个仓库级请求通过 `?repo=owner/repository` 指定仓库；JSON 请求体字段首字母大写且拒绝未知字段：

```bash
# Search at the default branch head
curl -s -X POST 'https://context4ai.org/sourcegraph/api/search?repo=context4ai/context' \
  -H 'Content-Type: application/json' \
  -d '{"Pattern":"timeout","IgnoreCase":true,"Paths":["packages"]}'

# Read lines at the commit returned in Meta.Commit
curl -s -X POST 'https://context4ai.org/sourcegraph/v1/repo/read?repo=context4ai/context' \
  -H 'Content-Type: application/json' \
  -d '{"Revision":"<commit>","Path":"README.md","StartLine":1,"EndLine":40}'

# Find the ten newest tags created since 1 October 2026
curl -s 'https://context4ai.org/sourcegraph/v1/repo/refs?repo=context4ai/context&kind=tag&since=2026-10-01&first=10'

# Resolve a tag to its full commit and check whether it is indexed
curl -s -X POST 'https://context4ai.org/sourcegraph/v1/repo/resolve?repo=context4ai/context' \
  -H 'Content-Type: application/json' \
  -d '{"Revision":"refs/tags/v0.7.95"}'
```

`refs` 过滤参数均为单次查询参数；`read_many` 仅限 MCP（HTTP 侧请发起多次 `read`）。
<!-- /context:section -->

<!-- context:section id="cli" -->
## 使用命令行客户端

**完整版 npm CLI**（按站点保存 90 天个人 Token，支持 `search`、`read`、`read-many`、`refs` 及仓库/Token 管理）：

```bash
npm i -g @c4a/sourcegraph
sourcegraph login
sourcegraph search -r context4ai/context -g '*.ts' 'OnboardingVersion' packages
```

**随服务构建的轻量 `sourcegraph-cli`**（读取 HTTPS `SOURCEGRAPH_URL` 与可选 `SOURCEGRAPH_API_TOKEN`；`rg` 风格参数；输出原始 JSON；未就绪退出码 `3`；无 `refs` 子命令）：

```bash
export SOURCEGRAPH_URL="https://context4ai.org/sourcegraph"
sourcegraph-cli search -repo context4ai/context -g '*.ts' 'OnboardingVersion' packages
sourcegraph-cli read -repo context4ai/context -revision <commit> \
  -path README.md -start-line 1 -end-line 40
```

全部命令参数见 [CLI](../../product/reference/source-graph/cli.md)。
<!-- /context:section -->

<!-- context:section id="loop" -->
## 先搜索、再读取的推荐循环

1. **搜索：** 使用默认分支、监控分支或已解析的完整 SHA。
2. **锁定 `Meta.Commit`：** 记录搜索元数据返回的完整提交号。
3. **精读：** 在同一提交上读取关键行区间（`read_many` 按仓库 + 提交分组；`end_line` 为绝对行号）。
4. **翻页与严守边界：** 未读完从返回行号继续；始终把 `Partial` / `Truncated` / 覆盖度标记视为结果上限，绝不当作“不存在”的证明。

仅当仓库或版本未知、或请求失败时才调用 `repositories`、`refs` 或 `resolve`。未建索引提交会直接返回 `Hybrid` 或 `Unindexed` 结果；遇 `409 REVISION_NOT_SEARCHABLE` 等错误时查[运维：日常运维](operations.md#common-errors)。
<!-- /context:section -->
