---
title: Registering and Managing Repositories
description: Register a GitHub or custom Git repository with its branches,
  retention window, visibility and sync interval, supply tokens for private
  repositories, and split a monorepo into path groups.
type: Guide
timestamp: 2026-12-16T03:10:47.677Z
---
# Registering and Managing Repositories

<!-- context:section id="goal" -->
Registering a repository enables background mirroring, snapshot retention, and search indexing. Registration requires an administrator, the service token, or — when **Let signed-in users register repositories** is enabled — any signed-in user (who becomes that repository's manager).

Use **Repositories → Register a repository** in the web UI (filterable by manager, sortable by disk usage) or `POST /sourcegraph/api/admin/v1/repos` (with optional `Idempotency-Key`):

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

Before saving, Source Graph verifies remote reachability within 20 seconds using your token → site-wide token → anonymous fallback (failing cleanly with codes like `GIT_AUTH_FAILED` or retryable `ACCESS_CHECK_TIMEOUT`). Successful calls return `202 Accepted` and queue the first sync; duplicate names return `409 REPOSITORY_EXISTS` (showing the registrant in the UI).

## Repository managers

Admins manage all repos; user-registered repos start with the creator as manager (up to 50 managers per repo, searchable by name/email on the repo page). Managers can edit settings, preview/prepare/index commits, clean up, cancel jobs, delete/purge, and add/remove managers.
<!-- /context:section -->

<!-- context:section id="fields" -->
## Registration fields

| Field | Meaning |
| --- | --- |
| `name` | Remote path (`owner/repo` or nested `a/b/c`, ≤512 chars); remote URL becomes `<code_host>/<name>.git` |
| `code_provider` | `github` *(default)* or `git` (custom Git host); immutable after registration |
| `public_read` | `true` *(default)* = public; `false` = private (creator, managers & admins only — [Sign-in & Permissions](authentication-and-access-control.md#public-and-private-repositories)) |
| `index_mode` | `full` *(default)* or `monorepo` (requires `path_groups`) |
| `policy.branches` / `policy.default_branch` | 1–8 monitored branches total (counting default branch); tags are never auto-fetched |
| `policy.days` or `policy.count` | Ordinary snapshot retention: either `1–365` days or `1–4096` recent snapshots (omit both for site default, initially 30 days) |
| `tags` | Labels for filtering repos and scoping personal API tokens |
| `manual_updates` | `true` disables scheduled syncs (sync on demand only) |
| `sync_interval_minutes` | `1, 3, 5, 10, 30, 60, 180` *(default)*, `360, 720, 1440` |
| `git_timeout_minutes` | `0`/omitted inherits site default (15 m); overrides: `15, 30, 45, 60` |

Post-registration settings also expose **Pinned snapshots** (`pinned_commits`) and **Storage budget** (`max_storage_bytes`) — see [Snapshots and storage](#snapshots-and-storage).
<!-- /context:section -->

<!-- context:section id="code-sources" -->
## Code sources

| Source | `code_provider` | Host | Without a token |
| --- | --- | --- | --- |
| **GitHub** | `github` | `https://github.com` | Public repos fetch anonymously |
| **Custom Git** | `git` | Configured via **System settings › Code sources** or startup file | Token required (`409 CODE_SOURCE_NOT_CONFIGURED` if no host) |

Registration snapshots the source's current host as `code_host` on the repo, so changing global code-source host settings later never silently moves already-registered repos ([Configuration](../../product/reference/source-graph/configuration.md#code-sources)).
<!-- /context:section -->

<!-- context:section id="private" -->
## Tokens for private repositories

Store code-source tokens in **User settings › Code source tokens** (personal, 1 per source) or **System settings › Code sources** (site-wide fallback with optional expiry warning 7 days ahead; Custom Git card also holds source name, host, and HTTPS username).

**Fetch credential resolution order** (strictly within the repo's `code_provider` — sources never cross-share tokens):

1. Creator's personal token for that source;
2. Site-wide global token for that source;
3. Env fallback (`SOURCEGRAPH_GITHUB_TOKEN` / legacy `SOURCEGRAPH_GIT_TOKEN` or `SOURCEGRAPH_CUSTOM_GIT_TOKEN`) when no DB global token is saved;
4. GitHub only: anonymous access (tried last because GitHub rejects revoked tokens even on public repos).

> **Keep fetch vs. read access distinct:** A code-source token only lets Source Graph *fetch* code (and letting users register repos lets them fetch anything the site-wide token can see). Who can *read* the repo on Source Graph is controlled solely by `public_read`. Tokens are encrypted in the DB (`ready` / `expiring` / `expired` / `invalid` / `unreadable`) and handed only to the matching host via the bundled Git credential helper (`oauth2` default user).
<!-- /context:section -->

<!-- context:section id="monorepo" -->
## Monorepo path groups

For massive repos, set `index_mode: "monorepo"` to fetch and index only selected subdirectories via partial clones:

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

- **Limits:** 1–16 groups, ≤64 directories total; group names `[A-Za-z0-9_-]{1,64}` (empty → `default`).
- **Paths:** Relative dirs only (no wildcards, `..`, or `.git`); nested dirs merge within a group, cross-group overlaps fail validation.
- **Runtime behavior:** Requires partial-clone support (`PARTIAL_CLONE_UNSUPPORTED` otherwise); queries outside registered paths fail with `PATH_NOT_REGISTERED`; reads require the group prepared (`CONTENT_NOT_READY`); a commit is ready for the whole repo only when every group is indexed at that commit.
<!-- /context:section -->

<!-- context:section id="after" -->
## Syncing, on-demand commits & edits

- **Automatic sync:** Depth-1 snapshots of monitored branch heads (intermediate un-synced commits aren't auto-indexed); unindexed heads queue automatically (stopped after 3 consecutive failures until head moves); scanner checks intervals every minute.
- **Preparing any arbitrary 40-char SHA** (older commits, unmonitored branches, tags — resolve names via `refs`/`resolve` first): use **Create index** in UI, `POST /sourcegraph/api/admin/v1/repo/prepare`, or MCP `prepare`. Any authorized signed-in reader can request content-only prep (`kind: "content"` / `content_only`, within rate limits) to enable file-scan search without full indexing. Preparing is async and creates an *ordinary* snapshot (not pinned).
- **Editing & deleting:** Changing branches/retention cancels active jobs and applies on next completion (changing `path_groups` clears observed heads for a fresh sync). Disabled+deleted repos can be purged permanently after 1 minute ([Ops: Day-to-Day Operations](operations.md)).

*(Tip: boot with `SOURCEGRAPH_SEED_DEMO=true` to auto-register `context4ai/context` and `context4ai/sourcegraph`.)*
<!-- /context:section -->

<!-- context:section id="snapshots" -->

## Snapshots and storage

Web UI commit pickers show up to 20 observed snapshots. Every snapshot in a path group is either:

- **Protected** — current branch heads, **Pinned snapshots** (set by managers/admins, up to 4096 full SHAs, does not auto-fetch absent SHAs), and commits in active jobs. Never evicted.
- **Ordinary** — all other snapshots (including on-demand prepared SHAs), pruned by `policy.days` or `policy.count` after every sync/prep/index.

Each repo defaults to a **100 GiB Storage budget** (configurable `1 GiB` – `10 TiB` across Git objects, index shards, and prep files). When a path group reaches 4096 snapshots or the repository reaches its budget, Source Graph evicts the oldest unprotected snapshots in batches of ≤64 at safe points (released versions answer `REVISION_NOT_ELIGIBLE` and can be re-prepared anytime; running builds abort only above 120% budget — see [Ops: Day-to-Day Operations](operations.md#disk-and-storage)).

Hard errors occur only when **protected** snapshots fill capacity or a running build exceeds 120% of the budget:

| Error code | Cause | Fix |
| --- | --- | --- |
| `REPOSITORY_STORAGE_LIMIT` | Protected snapshots fill budget, or active build >120% | Unpin unneeded SHAs or raise storage budget |
| `SNAPSHOT_LIMIT` | Protected snapshots reach 4096 in a path group | Unpin unneeded SHAs |

*(Instance-wide disk reserve exhaustion returns `INSUFFICIENT_STORAGE` regardless of repo budget.)*

<!-- /context:section -->
