---
title: 登记和管理仓库
description: 登记 GitHub 或自定义 Git 仓库并设置分支、保留窗口、可见性和同步间隔，为私有仓库提供令牌，并将 Monorepo 拆分为路径组。
translation:
  locale: zh-CN
  artifact_ref: 56556e26-509e-4b66-a927-11c76940f7e9
  source_digest: 35809aa6f0aa3c536239ac4729cd309c07029b715cb3b647d866ed4f1c1e3ac6
  translated_at: 2026-12-16T03:11:34.445Z
---

# 登记和管理仓库

<!-- context:section id="goal" -->
登记仓库后，Source Graph 会自动镜像同步监控分支、按策略保留快照并建立搜索索引。登记操作需要管理员身份、服务令牌，或在站点开启 **Let signed-in users register repositories** 时由任意已登录用户自助完成（自助登记人自动成为该仓管理者）。

在 Web UI 点击 **Repositories → Register a repository**（支持按管理者筛选、按磁盘占用排序），或调用 `POST /sourcegraph/api/admin/v1/repos`（可带 `Idempotency-Key` 防重）：

```json
{
  "name": "context4ai/context",
  "code_provider": "github",
  "public_read": true,
  "index_mode": "full",
  "policy": { "default_branch": true, "count": 20 },
  "sync_interval_minutes": 180
}
```

落库前服务会在 20 秒内依次用你的令牌 → 全局令牌 → 匿名兜底探测远端可达性（失败不落库并报出明确错误如 `GIT_AUTH_FAILED` 或可重试的 `ACCESS_CHECK_TIMEOUT`）。成功返回 `202 Accepted` 并入队首次同步；重名返回 `409 REPOSITORY_EXISTS`（界面会提示原登记人）。

## 仓库管理者

管理员可管理所有仓库；用户自助登记的仓库初始由创建者担任管理者（单仓最多 50 位管理者，在仓库页按姓名或邮箱搜索添加）。管理者可编辑设置、预览/准备/补建索引、清理、取消任务、删除/永久清除以及增删管理者。
<!-- /context:section -->

<!-- context:section id="fields" -->
## 核心登记字段

| 字段 | 说明 |
| --- | --- |
| `name` | 远端路径（`owner/repo` 或嵌套 `a/b/c`，≤512 字符）；拉取地址为 `<code_host>/<name>.git` |
| `code_provider` | `github` *（默认）* 或 `git`（自定义 Git 主机）；登记后不可更改 |
| `public_read` | `true` *（默认）* 公开；`false` 私有（仅创建者、管理者与管理员可见，见[登录与权限](authentication-and-access-control.md#public-and-private-repositories)） |
| `index_mode` | `full` *（默认）* 全仓，或 `monorepo`（需配 `path_groups`） |
| `policy.branches` / `policy.default_branch` | 总计监控 1–8 个分支（含默认分支）；标签不自动拉取 |
| `policy.days` 或 `policy.count` | 普通快照保留二选一：`1–365` 天或最近 `1–4096` 个快照（均省略则走站点默认 30 天） |
| `tags` | 仓库标签，用于列表筛选及收窄个人 API Token 权限 |
| `manual_updates` | 设 `true` 关闭定时同步，仅手动触发 |
| `sync_interval_minutes` | `1, 3, 5, 10, 30, 60, 180` *（默认）*、`360, 720, 1440` |
| `git_timeout_minutes` | `0`/省略继承站点默认（15 分钟）；可覆盖为 `15, 30, 45, 60` |

登记后的仓库设置中还可配置 **Pinned snapshots**（`pinned_commits`）与 **Storage budget**（`max_storage_bytes`），见[快照与存储](#snapshots-and-storage)。
<!-- /context:section -->

<!-- context:section id="code-sources" -->
## 两类代码源

| 代码源 | `code_provider` | 托管主机 | 无令牌时 |
| --- | --- | --- | --- |
| **GitHub** | `github` | `https://github.com` | 公开仓库可匿名拉取 |
| **自定义 Git** | `git` | 在 **System settings › Code sources** 或启动文件配置 | 必须提供令牌（未配主机报 `409 CODE_SOURCE_NOT_CONFIGURED`） |

登记时会把当时的主机地址固化在仓库的 `code_host` 上，事后修改全局代码源地址不会悄悄搬移已登记仓库（[配置](../../product/reference/source-graph/configuration.md#code-sources)）。
<!-- /context:section -->

<!-- context:section id="private" -->
## 私有仓库拉取令牌

令牌可存在 **User settings › Code source tokens**（个人，每源一个）或 **System settings › Code sources**（站点全局兜底，支持提前 7 天过期预警；自定义 Git 卡片同时保存源名、主机与 HTTPS 用户名）。

**拉取凭据优先级**（严格限于当前仓库的 `code_provider`，两类代码源绝不串用）：

1. 创建者的个人令牌；
2. 该代码源的站点全局令牌；
3. 环境变量兜底（`SOURCEGRAPH_GITHUB_TOKEN` / 兼容旧 `SOURCEGRAPH_GIT_TOKEN`，或 `SOURCEGRAPH_CUSTOM_GIT_TOKEN`），仅在数据库未保存全局令牌时生效；
4. 仅限 GitHub：匿名拉取（放在最后，防止已吊销令牌阻断公开仓）。

> **拉取权限 ≠ 站内读取权限：** 代码源令牌只决定服务能否*拉取*代码（开启用户自助登记意味着用户可登记全局令牌能读的任意远端）；谁能在 Source Graph 上*查看*该仓库完全由 `public_read` 决定。令牌在库中加密保存（状态：`ready` / `expiring` / `expired` / `invalid` / `unreadable`），仅通过内置 Git 凭据助手（默认用户名 `oauth2`）递给对应主机。
<!-- /context:section -->

<!-- context:section id="monorepo" -->
## Monorepo 路径组

超大型仓库可通过 `index_mode: "monorepo"` 配合部分克隆，只拉取并索引指定目录：

```json
{
  "name": "acme/platform",
  "index_mode": "monorepo",
  "path_groups": [
    { "name": "web", "paths": ["apps/web", "packages/ui"] },
    { "name": "api", "paths": ["services/api"] }
  ],
  "policy": { "branches": ["main"], "count": 50 }
}
```

- **配额上限：** 1–16 个组，总计 ≤64 个目录；组名匹配 `[A-Za-z0-9_-]{1,64}`（留空取 `default`）。
- **路径规则：** 仅相对目录（禁通配符、`..`、`.git`）；同组嵌套目录自动合并，跨组重叠直接拒绝。
- **运行要求：** 远端需支持部分克隆（否则 `PARTIAL_CLONE_UNSUPPORTED`）；越界查询报 `PATH_NOT_REGISTERED`；未准备好该组报 `CONTENT_NOT_READY`；所有组均在同一提交建好索引后，该提交才对全仓就绪。
<!-- /context:section -->

<!-- context:section id="after" -->
## 同步、按需准备任意提交与变更管理

- **自动同步：** 每次拉取监控分支头的 depth-1 快照（两次同步间的中间提交不自动索引）；未建索引分支头自动入队（连续失败 3 次暂停直至分支推进）；扫描器每分钟巡检到期任务。
- **按需准备任意 40 位 SHA**（旧提交、未监控分支、标签——名称先经 `refs`/`resolve` 解析）：通过页面 **Create index**、`POST /sourcegraph/api/admin/v1/repo/prepare` 或 MCP `prepare` 触发。有读取权的已登录用户还可申请纯内容准备（`kind: "content"` / `content_only`，受配额限流）以支持无索引扫描。准备为异步操作，产物作为*普通*快照保留（不会自动固定）。
- **编辑与清除：** 改分支或保留策略会取消在途任务并在下次完成后生效（改 `path_groups` 会清空观测头并重同步）；禁用并删除的仓库满 1 分钟后可永久清除（[运维：日常运维](operations.md)）。

*（提示：启动参数 `SOURCEGRAPH_SEED_DEMO=true` 会自动登记 `context4ai/context` 与 `context4ai/sourcegraph` 演示仓。）*
<!-- /context:section -->

<!-- context:section id="snapshots" -->
## 快照保留与存储预算

Web 界面提交下拉框最多展示 20 个已观测快照。每个路径组的快照分两类：

- **受保护快照：** 当前分支头、**Pinned snapshots**（由管理者/管理员设置，最多 4096 个完整 SHA，不自动拉取缺失提交）及在途任务涉及提交——永不淘汰。
- **普通快照：** 其余所有快照（含按需准备的 SHA），每次同步/准备/建索引后按 `policy.days` 或 `policy.count` 清理。

单仓默认 **100 GiB 存储预算**（可配 `1 GiB` – `10 TiB`，含 Git 对象、索引分片与准备文件）。某个路径组达到 4096 个快照或仓库达到预算上限时，系统在步骤安全点按每批 ≤64 释放最旧非受保护快照（已释放版本报 `REVISION_NOT_ELIGIBLE`，随时可重新准备；运行中构建仅超 120% 才中止，见[运维：日常运维](operations.md#disk-and-storage)）。

仅当**受保护快照本身**占满限额，或运行中的构建超出预算 120% 时才报错：

| 错误码 | 原因 | 解决方法 |
| --- | --- | --- |
| `REPOSITORY_STORAGE_LIMIT` | 受保护快照占满预算，或在途构建超 120% | 移除无用固定 SHA 或提高存储预算 |
| `SNAPSHOT_LIMIT` | 单路径组受保护快照达到 4096 上限 | 移除无用固定 SHA |

*（整机磁盘低于预留水位统一返回 `INSUFFICIENT_STORAGE`，不受单仓预算影响。）*
<!-- /context:section -->
