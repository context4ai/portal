---
title: Choosing, Replacing and Disabling Indexers
description: How the Agent chooses Indexers for your material, why installing a
  Skill is not the same as choosing it for a workspace, how several Indexers
  work on one module, how to replace or disable a built-in Indexer, and where
  custom Indexers live.
type: Guide
timestamp: 2026-10-19T18:48:05.928Z
---
# Choosing, Replacing and Disabling Indexers

<!-- context:section id="goal" -->
Use this guide when built-in Indexers aren't quite enough — you want to apply a specialist Indexer to specific material, swap out a built-in Indexer, or disable one completely. See [Built-in Indexers](community-indexers.md) for defaults and [The Indexer System](../../architecture/knowledge/indexer-system.md) for lifecycle internals.

```mermaid
flowchart TD
  host["Skills visible in your Agent host"] --> avail["Available Indexers"]
  disabled["Disabled Skills"] -.->|"left out"| avail
  replace["Replacements you asked for"] -.->|"preferred"| avail
  avail --> pick["Agent picks per material<br/>and reader task"]
  pick --> write["Planning and writing"]
```
<!-- /context:section -->

<!-- context:section id="selection" -->
## How the Agent picks Indexers

At planning time, the Agent inspects every enabled Skill in your host and picks the ones matching the actual material and reader task (a Skill's name is only a hint). It always:

- skips Skills you have **disabled** in the host;
- honors any **explicit replacement** you requested.

Check the **Indexing guidance** line in the [Work-Start Report](../planning-and-production/start-reports.md) to verify or override the choice before writing begins.
<!-- /context:section -->

<!-- context:section id="install-vs-select" -->
## Installing ≠ selecting

Installing an Indexer makes it *discoverable*, not permanently bound to every workspace. Workspaces store purpose, audience, coverage, and sources — **not** an Indexer list — so selection happens fresh at each planning step. When a specific Skill matters, mention it in your request and verify the work-start report; disable unwanted Skills directly in the host.
<!-- /context:section -->

<!-- context:section id="combine" -->
## Combining Indexers on one module

Different source types do not require separate pages — multiple Indexers feed into the same article:

- **By source or module:** e.g., Code Indexer for a service + Note Indexer for its on-call notes.
- **Layered on one module:** General `context-code-indexer` for structure + a framework specialist or business-intent notes for domain context.
<!-- /context:section -->

<!-- context:section id="replace" -->
## Replacing a built-in Indexer

1. Install and enable your custom Skill ([Creating an Indexer](creating-an-indexer.md)).
2. Continue the workspace via `/c4a:context` and state the swap explicitly:

   ```text
   For the notes under oncall/, use oncall-qa-indexer instead of the Note Indexer. Keep the current choice for all other sources.
   ```

3. Ask which Indexers were selected for each source, then verify the written pages.
4. Once no workspace needs the old Skill, disable it in your host.

> Keep the **Context plugin** installed — it still provides core workflow entries and the remaining built-in Indexers.
<!-- /context:section -->

<!-- context:section id="steer" -->
## Quick reference

| Goal | Action |
| --- | --- |
| **Add a specialist** | Create via [Creating an Indexer](creating-an-indexer.md), install in host, and specify target material in your request |
| **Override a built-in Indexer** | State the replacement explicitly in `/c4a:context` (step 2 above) |
| **Stop an Indexer completely** | Disable the Skill in your Agent host |
| **One-off tweak for a single task** | State the adjustment in that task (doesn't alter the Skill) |

> If a structural fact isn't visible in code at all, writing guidance can't invent it — you need a parser ([Code Extraction](../../architecture/knowledge/code-extraction.md)).
<!-- /context:section -->

<!-- context:section id="where" -->
## Where custom Indexers live

| Install location | Visible to |
| --- | --- |
| **Repo `.claude/`, `.cursor/`, or `.agents/`** | Anyone opening that repo in the matching host (no plugin namespace) |
| **User `~/.agents/skills` (Codex/Cursor) or `~/.claude/skills` (Claude Code)** | All your projects on that machine (same place built-in Indexers live) |
| **Distributed plugin** | Everyone who installs the plugin |

Keep every custom Skill portable and distribute it through your normal channel.
<!-- /context:section -->
