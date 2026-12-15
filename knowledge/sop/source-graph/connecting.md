---
title: Connecting Agents, Scripts and the CLI to Source Graph
description: Connect your Agent to Source Graph so Context can read cited code
  without cloning, then connect a browser, script or the command-line client,
  choose the right credential, pick the branch, tag or commit to read and follow
  the search-then-read loop.
type: Guide
timestamp: 2026-11-30T05:46:05.090Z
---
# Connecting Agents, Scripts and the CLI to Source Graph

<!-- context:section id="goal" -->
Every Source Graph instance exposes four interfaces under `/sourcegraph/`, sharing the same rules and commit-pinned guarantees (except HTTP has no batch `read_many` and thin `sourcegraph-cli` has no `refs` subcommand):

| Caller | Entry point |
| --- | --- |
| **Browser** | `/sourcegraph/` — web UI, code search, repo management & **Connect** page |
| **AI Agent / MCP client** | `/sourcegraph/mcp` — stateless Streamable HTTP returning JSON |
| **Scripts & services** | HTTP API — `/sourcegraph/v1/…` (reads/refs/resolve) & `/sourcegraph/api/search` |
| **Terminal** | `sourcegraph` (`npm i -g @c4a/sourcegraph`) or bundled thin `sourcegraph-cli` |

> **Tip:** The web UI's **Connect** page generates ready-to-copy snippets with the exact URL and auth requirements for your instance — always prefer it over hand-typed examples. For overview and live demo, see [What Is Source Graph](introduction.md).
<!-- /context:section -->

<!-- context:section id="mcp" -->
## Connect your Agent over MCP (for Context)

1. If your instance requires auth, sign in and create a personal API key ([Choose a credential](#choose-a-credential)). The public demo needs none.
2. Copy the Claude Code, Codex, or Cursor snippet from the site's **Connect** page.
3. **Keep the server name `context-sourcegraph`** so Context's query Skill finds it automatically.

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

- **Auth & optional plugins:** For authenticated instances, add `"headers": { "Authorization": "Bearer <token>" }`. Query parameter `plugins` accepts `auto` (default), `off`, or up to 16 comma-separated plugin names.
- **Tool tiers by credential:** Anonymous → read-only tools; personal key → adds `prepare` (for admins/repo managers) and `authorize_cli` (mints a temporary read-only CLI token without exposing your key in chat); service token → all tools ([HTTP and MCP reference](../../product/reference/source-graph/http-and-mcp.md)).
- **Optional Agent Skill:** Install `npx skills add context4ai/sourcegraph --skill sourcegraph` (or Claude Code `/plugin install sourcegraph --marketplace context4ai/sourcegraph`) so Agents know when to pick MCP vs. CLI.
<!-- /context:section -->

<!-- context:section id="evidence" -->
## Choose how Context reads code

Once `context-sourcegraph` is connected, Context reuses suitable local checkouts first and otherwise prefers Source Graph over cloning. Override per conversation by asking to *"read only through Source Graph"* or *"work offline"*, or lock the mode in a Knowledge Bot's prompt. Make sure the instance covers both the knowledge workspace and its source repos ([Missing a repository?](#missing-a-repository)).
<!-- /context:section -->

<!-- context:section id="missing-repository" -->
## Missing a repository?

Both unregistered repos and private repos your credential cannot view return `REPOSITORY_NOT_FOUND`. Private repos are visible only to their creator, managers, and admins — ask one of them to add you as a manager (re-attempting an existing name on the site reveals who registered it). Unregistered repos require an admin (or any signed-in user if self-registration is enabled) plus a code-source token for private remotes ([Registering and Managing Repositories](registering-repositories.md)).
<!-- /context:section -->

<!-- context:section id="credentials" -->
## Choose a credential

| Credential | How to obtain | Permissions |
| --- | --- | --- |
| **Anonymous** | None | Read-only access to public repos (when enabled), per-client rate-limited |
| **Personal API key (`sgk_…`)** | User settings → API tokens | Acts as you: public repos + private repos you created/manage (admin keys are *not* auto-widened to every private repo); manageable/admin actions as permitted; can be narrowed by tags or non-public scope |
| **Temporary read-only token** | Agent calls MCP `authorize_cli` → CLI exchanges code automatically | Search, read & content preparation within the key owner's scope; expires after 3 h idle / 24 h max |
| **Service token** | ≥32 chars, seeded by `SOURCEGRAPH_API_TOKEN` on first boot (DB value thereafter) | Full HTTP & MCP access across all repos (registration, indexing, automation) |

Pass keys via `Authorization: Bearer <value>`. Invalid tokens always fail with `AUTHENTICATION_REQUIRED` (never silently falling back to anonymous). Store credentials in secret stores or env vars, never committed config ([Ops: Sign-in and Permissions](authentication-and-access-control.md)).
<!-- /context:section -->

<!-- context:section id="versions" -->
## Picking the branch, tag, or commit

`search`, `read`, `list`, and `diff` accept a **monitored branch** or a **full 40-char commit SHA** (omitting revision uses the default branch's last synced head). For unmonitored branches or tags:

1. **Discover with `refs`:** Lists remote branches/tags newest-first (`kind=branch|tag|all`, `query`, `author`, `title`, `since`, `until`, `sort=name`, `first=1..100`, `after=<next_cursor>`).
2. **Resolve with `resolve`:** Turns any branch, tag, `refs/heads/<name>`, or `refs/tags/<name>` into its full `commit`, `indexed` boolean, and `source` (`observed` / `catalog` / `remote`).
3. **Read at that SHA:** If `indexed: false`, prepare the SHA first via a repo manager or MCP `prepare`. Neither `refs` nor `resolve` downloads code or triggers indexing.

> **Edge cases:** Names are case-sensitive; ambiguous bare names return `REF_AMBIGUOUS` (pass `refs/heads/…` or `refs/tags/…`); short SHAs, `HEAD`, and rev expressions are rejected; unmonitored branch names passed straight to search/read return `BRANCH_NOT_MONITORED`; initial listing on huge repos may return `REFS_CATALOG_PREPARING` with `Retry-After`.
<!-- /context:section -->

<!-- context:section id="http" -->
## Calling the HTTP API

Pass `?repo=owner/repository` on every repo-scoped call; JSON bodies use capitalized field names and reject unknown keys:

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

`refs` filters are single-use query params; `read_many` is MCP-only (issue multiple `read` calls over HTTP).
<!-- /context:section -->

<!-- context:section id="cli" -->
## Using the CLI

**Full npm CLI** (stores a 90-day personal token per site; supports `search`, `read`, `read-many`, `refs`, and repo/token admin):

```bash
npm i -g @c4a/sourcegraph
sourcegraph login
sourcegraph search -r context4ai/context -g '*.ts' 'OnboardingVersion' packages
```

**Bundled thin `sourcegraph-cli`** (reads HTTPS `SOURCEGRAPH_URL` + optional `SOURCEGRAPH_API_TOKEN`; `rg`-style flags; raw JSON output; exits `3` if accepted-not-ready; no `refs` command):

```bash
export SOURCEGRAPH_URL="https://context4ai.org/sourcegraph"
sourcegraph-cli search -repo context4ai/context -g '*.ts' 'OnboardingVersion' packages
sourcegraph-cli read -repo context4ai/context -revision <commit> \
  -path README.md -start-line 1 -end-line 40
```

Full flag reference: [CLI](../../product/reference/source-graph/cli.md).
<!-- /context:section -->

<!-- context:section id="loop" -->
## The search-then-read loop

1. **Search** using default branch, monitored branch, or already-resolved full SHA.
2. **Pin `Meta.Commit`** from the search response.
3. **Read** decisive line ranges at that exact commit (`read_many` grouped by repo + commit; `end_line` is an absolute line number).
4. **Paginate & respect limits:** Continue from the returned next line if needed, and treat `Partial` / `Truncated` / coverage flags as bounds — never proof of absence.

Only call `repositories`, `refs`, or `resolve` when repo/version is unknown or a request fails. Unindexed commits still return `Hybrid` or `Unindexed` search results immediately; on errors like `409 REVISION_NOT_SEARCHABLE`, see [Ops: Day-to-Day Operations](operations.md#common-errors).
<!-- /context:section -->
