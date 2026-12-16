---
title: Updating Knowledge
description: Bring existing pages up to a new commit or document version — name
  the scope, let the Agent find the affected pages, review the changes and know
  when the update is finished.
type: Guide
timestamp: 2026-11-30T05:16:53.545Z
---
# Updating Knowledge

<!-- context:section id="goal" -->
Every approved page records the exact source version it was written from. When code advances or a document changes, an **update** diffs the new version against the recorded baseline, revises **only affected pages**, and advances the baseline once approved — leaving unaffected pages untouched.

```mermaid
flowchart LR
  ask["You name the scope<br/>and target version"] --> acq["Agent fetches the<br/>new version"]
  acq --> match["Agent finds pages<br/>citing changed material"]
  match --> decide["Keep / revise / add"]
  decide --> rev["You review<br/>the changed pages"]
  rev --> build["Approved pages applied,<br/>outputs rebuilt"]
```

**Moving a pin ahead of time (`context update --pending`):** If you already moved a repo pin with `context source add repo --ref <sha>` (Context verifies the SHA first and rejects mistyped/missing commits), the Agent processes it via `context update --pending` with no extra input file. Pages whose cited text changed are evaluated one by one (while other pages citing the repo can also join if an addition affects them). If a checkout lacks the commit or cited files in a partial clone, `--pending` fetches them once — and stops clearly if unreachable instead of falsely marking citations missing. For checkout reads, **only `--pending` touches the network** (`status`, `verify`, and explicit-input updates stay offline; with [Source Graph](#without-checkout), those commands read registered commits remotely instead).
<!-- /context:section -->

<!-- context:section id="ask" -->
## Asking for an update

Name the scope (whole repo, specific modules, or documents) and target version when relevant:

```text
billing-service has moved to the release-2.4 merge. Locate the affected knowledge
and update it. Only the invoicing and refunds modules.
```

- Fixing a single inaccurate page? Use [Revising a Page](../review-and-revision/revising-a-page.md) instead.
- Want recurring checks? [Set Up Routine Updates](scheduled-updates.md).
- If unfinished work exists in the workspace, the Agent flags it and asks whether to finish or roll it back before starting a fresh update.
<!-- /context:section -->

<!-- context:section id="acquire" -->
## How the new version is determined

Context never polls external platforms on its own — the Agent inspects Git or document tools once for the scope you named:

- **Branches / PRs / MRs:** resolves the target branch, merge status, and exact mainline commit (an unmerged proposal is never mainline, and squash/rebase creates a distinct commit SHA).
- **Intervening commits & reverts:** all intervening commits touching registered modules are included; reverts count as real changes; commits leaving registered modules untouched can conclude *"no knowledge change."*
- **Rewritten history:** if a force push removed the old baseline commit, the Agent says so and compares current sources directly against approved pages.
- **Documents:** read failures, deletions, and moves are distinguished clearly — none automatically retires a page.
<!-- /context:section -->

<!-- context:section id="submit" -->
## How affected pages are identified

1. **Changed citations:** Context finds pages whose cited text changed at the new version (citations whose text merely shifted lines auto-track via diff line mapping without prompting).
2. **Uncited changed files:** Grouped by directory so brand-new modules, APIs, or configs aren't missed.
3. **Coherent rewrites, not append-only logs:** The match list is a starting point, not a forced rewrite list. Revised pages describe the **current state** cleanly without *"updated on…"* notes (history belongs in the [changelog](versions-and-changelog.md)). Lasting uncited changes go into an existing page or a newly proposed page confirmed with you first.

If you omit module names, the entire registered source is in scope.
<!-- /context:section -->

<!-- context:section id="review" -->
## Reviewing and completing the update

Changed pages open in the [review report](../review-and-revision/reading-review-reports.md) with inline before/after diffs. Revised pages **cannot** keep citations from the updated source that the new version no longer confirms — even inside untouched paragraphs (submission lists every invalid citation and any dropped citations at once).

**When the new version becomes official:** Only after all selected revisions are approved, applied, and rebuilt (or when the Agent confirms no page needs edits) — never early during fetch or mid-batch, ensuring interrupted updates resume cleanly.

**Automatic upkeep on unchanged pages:**

- Citations whose text simply moved auto-update across machines (reading prior text from the previous commit only when it still matches).
- If a kept page's cited text actually changed or can't be verified — or if cited same-repository docs/Skills changed — the Agent lists those pages at the end so you can inspect and fix any that need [revision](../review-and-revision/revising-a-page.md).
- Completing the update refreshes `knowledge/structure.yaml` automatically so `verify` won't ask for another Close.
<!-- /context:section -->

<!-- context:section id="only-needed" -->
## Only required sources are touched

Unrelated repositories never need local checkouts. Note edits, doc-only updates, wording tweaks, and map changes require zero code checkouts; missing required repos restore only at their pinned commit ([Code Repositories](../registering-sources/code-repositories.md#checkouts-on-another-machine)).
<!-- /context:section -->

<!-- context:section id="several-sources" -->
## Refreshing multiple sources together

When many sources moved (e.g., during a [routine update](scheduled-updates.md)), the Agent batches cleanly instead of updating everything in one giant sweep:

1. **Size first without moving pins:** lists changed files per repo (ignoring tests, lock files, generated output, and third-party dirs). Large repos/monorepos get their own batch; smaller sources group by primary requirement (shared sources move once).
2. **Execute one batch at a time:** moves only that batch's pins, re-captures its docs, reviews, applies, and rebuilds — holding version recording until the **final batch** so the entire refresh lands as one clean version and changelog entry. Large affected batches deliver checked pages in groups while the rest remain pending.

Ask for **corrections only** anytime to fix wrong facts without adding new topics (omitted additions are listed in the summary).
<!-- /context:section -->

<!-- context:section id="without-checkout" -->
## Updating without local checkouts (Source Graph)

When registered repos are also hosted on [Source Graph](../source-graph/introduction.md), updates, revisions, submission checks, `verify`, and `status` work **without cloning** (reading cited files at pinned commits verified by Git object ID and diffing changed paths). Control access via `CONTEXT_SOURCE_MODE` (or `--source-mode`):

| Mode | Behavior |
| --- | --- |
| `local` *(default)* | Local checkouts only; nothing sent to Source Graph |
| `remote` | Every repo read from Source Graph; any repo Source Graph cannot serve (unregistered, path group excludes dir, commit unreadable) is skipped with its reason and keeps its prior version |
| `auto` | Source Graph first per repo; seamlessly falls back to local checkout if unavailable |

> **One-time authorization per workspace session:** The first command needing Source Graph asks for authorization once. The Agent calls `authorize_cli` on the Source Graph MCP server it already uses and passes the one-time code to `context source sourcegraph-auth`, storing a temporary read-only token inside `.tmp/` (never printed, never committed, reused until expiry). On dev machines or in CI, set `SOURCEGRAPH_URL` and `SOURCEGRAPH_API_TOKEN` instead.

If a newly pinned commit isn't readable yet, `context update --pending` asks Source Graph to prepare it within a bounded wait. If only the old baseline commit disappeared, the update still runs while reporting uncited changes as unknown rather than absent. Note that drafting brand-new code pages and running code parsers still require a local checkout, and in remote modes `status`, `verify`, and revisions contact Source Graph.
<!-- /context:section -->
