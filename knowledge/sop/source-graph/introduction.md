---
title: What Is Source Graph
description: What Context Source Graph is, the problem it solves for AI Agents
  reading code, why it is optional for Context users, when it is worth
  connecting and how to start with the live demo or your own instance.
type: Guide
timestamp: 2026-11-30T05:46:05.090Z
---
# What Is Source Graph

<!-- context:section id="purpose" -->
**Context Source Graph lets people, scripts, and AI Agents search and read code at an exact Git commit without cloning the repository.** Queries answer in milliseconds from prebuilt indexes, and every result carries its exact commit SHA so citations stay 100% reproducible.

It is open source and self-hosted. Try the anonymous read-only [live demo](https://context4ai.org/sourcegraph/) right now — it indexes `context4ai/portal` (this site's workspace) plus `context4ai/context`, `context4ai/sourcegraph`, and `context4ai/agent-graph`.
<!-- /context:section -->

<!-- context:section id="problem" -->
## The problem it solves

An Agent answering a code question rarely needs a full clone — it needs a few exact lines across many short *search → read* loops. Cloning full repos into every Agent sandbox is slow, and repeating `rg` or `git grep` rescans the working tree on every call. Source Graph moves mirroring and indexing into the background so queries read a prepared index instead.
<!-- /context:section -->

<!-- context:section id="what" -->
## Key capabilities

- **Millisecond search:** Typically `< 5 ms` server-side (`< 100 ms` round-trip in-region; on the demo, a literal query taking ~61 ms with local `rg` returns in ~1 ms — see [Pinned Search and Reads](../../architecture/source-graph/pinned-search-and-reads.md)).
- **Commit-pinned reads:** Every branch/tag resolves to a full 40-char commit SHA before reading, so search hits, file reads, and diffs share one consistent snapshot (`refs` also lists/filters branches & tags newest-first).
- **Four uniform interfaces:** Web UI, HTTP API, Streamable HTTP MCP, and CLI — all exposing the same operations, with public read-only anonymous access and private per-creator/manager/admin visibility.
- **Zero-wait unindexed search:** Commits without their own index are still searchable via hybrid index+diff or live file scan (explicitly marked in results).
- **Checkout-free updates:** Metadata-only diffs, raw reads, recursive listings, and commit/path availability checks let Context refresh knowledge without cloning.
- **Tags, scoped tokens & retention budgets:** Tag repos, scope personal API tokens by tag/visibility, configure manual-only sync, and cap per-repo disk budgets (shallow branch heads + on-demand commit snapshots; oldest unprotected snapshots evict first).
- **Tiny footprint:** Single process managing Git mirrors, search, and background indexing — SQLite by default, plus PostgreSQL or MongoDB.
<!-- /context:section -->

<!-- context:section id="context" -->
## Optional performance upgrade for Context

Context works out of the box without Source Graph (falling back to local checkouts or sparse partial clones). Connecting Source Graph is a **pure speed upgrade** — answer quality stays identical, while commit-pinned code reads drop from seconds to milliseconds ([Choose how Context reads code](connecting.md#choose-how-context-reads-code)).

Source Graph also stands on its own: pair its MCP endpoint with a short retrieval prompt to query a team's knowledge + code with zero Context installation ([Querying Through MCP in Your Agent](../querying-knowledge/querying-via-mcp.md)).
<!-- /context:section -->

<!-- context:section id="when" -->
## When to connect it

Worth connecting when Agents or scripts frequently read repos they don't hold locally, when answers must cite exact commits, or when shared repos are queried heavily each day. (For code you are actively editing right now, a local checkout is simpler.)

> **Scaling model:** Each instance owns its mirrors and indexes on local disk; scale horizontally by assigning disjoint repository sets across instances rather than sharing storage across replicas.
<!-- /context:section -->

<!-- context:section id="start" -->
## Get started in 3 steps

1. **Explore the live demo:** Open [https://context4ai.org/sourcegraph/](https://context4ai.org/sourcegraph/) — no login needed.
2. **Connect your Agent or terminal:** Copy your host config from the site's **Connect** page ([Connecting Agents, Scripts and the CLI](connecting.md)), install the CLI (`npm i -g @c4a/sourcegraph`), and add the Skill (`npx skills add context4ai/sourcegraph --skill sourcegraph`). Or try zero-install MCP Q&A right away ([Querying Through MCP](../querying-knowledge/querying-via-mcp.md)).
3. **Self-host for your own repos:** Start with Docker, configure Google/GitHub sign-in (first verified user becomes admin), and register repos ([Ops: Self-Hosting Source Graph](self-hosting.md) · [Registering and Managing Repositories](registering-repositories.md)).
<!-- /context:section -->

<!-- context:section id="next" -->
## Where to go next

| Goal | Read |
| --- | --- |
| Connect an Agent, script, or CLI | [Connecting Agents, Scripts and the CLI to Source Graph](connecting.md) |
| Let Context read cited code without cloning | [Choose how Context reads code](connecting.md#choose-how-context-reads-code) |
| Query knowledge + code from any MCP client | [Querying Through MCP in Your Agent](../querying-knowledge/querying-via-mcp.md) |
| Register repositories & monorepo path groups | [Registering and Managing Repositories](registering-repositories.md) |
| Self-host, secure & operate an instance | [Self-Hosting](self-hosting.md) · [Sign-in & Permissions](authentication-and-access-control.md) · [Operations](operations.md) |
| Architecture & API references | [Overview](../../architecture/source-graph/overview.md) · [HTTP & MCP](../../product/reference/source-graph/http-and-mcp.md) · [CLI](../../product/reference/source-graph/cli.md) · [Query Syntax](../../product/reference/source-graph/query-syntax.md) · [Configuration](../../product/reference/source-graph/configuration.md) |
<!-- /context:section -->
