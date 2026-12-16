---
title: Writing Back Upstream
description: When documents lag behind the code, correct the knowledge from code
  facts, collect the upstream differences, and fix the original documents with
  your authorization.
type: Guide
timestamp: 2026-10-12T16:07:52.846Z
---
# Writing Back Upstream

<!-- context:section id="goal" -->
Documentation lagging behind code is normal. During production and updates, Context cross-checks docs against code and corrects your knowledge from code facts — leaving the original upstream document stale unless you also ask the Agent to log discrepancies and reconcile them at the end.

```mermaid
flowchart LR
  diff["Document lags code"] --> fix["Knowledge follows<br/>the code facts"]
  diff --> log["Record in update-remote/<br/>context, judgment, suggestion"]
  log --> choose["After the task:<br/>you decide"]
  choose -->|authorized| write["Agent edits the original<br/>and reads it back"]
  choose -->|not now| sugg["Concise suggestion<br/>for the owner"]
```
<!-- /context:section -->

<!-- context:section id="setup" -->
## Enable it once

Include this instruction at the start of a task — or add it permanently to your workspace's `AGENTS.md`:

```text
When a revision is caused by documentation lagging behind the code, record it
in update-remote/<date>-<topic>.md with the context, the judgment and the
suggested change. After the task, work through update-remote: find each
upstream document and either revise it or give a concise suggestion for me
to decide on.
```

That keeps upstream documents synchronized with code and prevents long-term drift.
<!-- /context:section -->

<!-- context:section id="judge" -->
## Verifying the upstream doc is truly wrong

Before proposing any upstream change, the Agent separates three distinct cases:

| Situation | Action |
| --- | --- |
| **Knowledge misread accurate source text** | Fix only the local knowledge page |
| **Confirmed decision hasn't reached the doc yet** | Save locally as a note while considering an upstream edit |
| **Conclusion is still uncertain** | Never write it as fact locally or upstream |
<!-- /context:section -->

<!-- context:section id="write" -->
## Authorizing and applying the remote edit

> **Explicit per-edit authorization required:** Neither approving knowledge nor [fully managed mode](../planning-and-production/managed-mode-and-review-policy.md) ever authorizes a remote write.

For every upstream edit, the Agent presents the exact document, target passage, before/after text, rationale, and affected knowledge pages, proceeding only with your explicit authorization for that concrete edit:

1. Re-reads the live passage immediately before writing (adapting strictly inside your authorized scope if someone else edited it concurrently).
2. Writes via its document tool and reads the updated passage back.
3. Feeds the updated document through normal capture and update so the local snapshot matches upstream. (If the remote write succeeded but local rebuild failed, it resumes locally instead of editing upstream twice.)

The Agent never posts comments, notifies chat groups, or modifies permissions — and whenever it lacks write permission, hands you a concise, ready-to-send suggestion for the doc owner.
<!-- /context:section -->
