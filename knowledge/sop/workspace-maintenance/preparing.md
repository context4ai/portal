---
title: Starting a New Task and Saving Your Work
description: When to ask for a fresh start in a knowledge workspace, what is
  discarded and what is kept, and how the Agent commits your work to Git when a
  round ends.
type: Guide
timestamp: 2026-10-19T18:48:05.928Z
---
# Starting a New Task and Saving Your Work

<!-- context:section id="goal" -->
Every Context workspace separates two layers of state: **durable assets** (approved pages, sources, config) and **in-progress task state**. This guide covers both ends of a round: clearing out an abandoned task for a clean start, and committing finished work cleanly to Git.

To clear an abandoned or interrupted task:

```text
Prepare this workspace for the next task.
```

The Agent shows what will be discarded and asks only if the target is ambiguous or unapproved data would be lost.
<!-- /context:section -->

<!-- context:section id="capture" -->
> **Just adding documents?** You don't need a fresh start — the Agent registers and captures them and stops, leaving existing tasks, drafts, and approved pages untouched ([Choosing How to Add Material](../registering-sources/source-batches.md)).
<!-- /context:section -->

<!-- context:section id="scope" -->
## What the Agent checks before clearing

The Agent inspects active tasks, running writers (waiting for any active writer to finish first), uncommitted changes, and registered sources, then lists which unfinished drafts and queued updates would be cleared. If workspace status cannot be read, it investigates instead of assuming the workspace is empty.

Registered sources live outside tasks — clearing a task **never** unregisters a source or deletes its evidence.
<!-- /context:section -->

<!-- context:section id="end" -->
## What gets cleared vs. always kept

| Cleared on fresh start | Always preserved |
| --- | --- |
| Unfinished production steps, unapproved drafts, temporary review state, queued updates | Approved pages (`knowledge/`), source records & snapshots, project config (`src/`), repo checkouts, saved source baselines, and existing `dist/` outputs |

The Agent previews exact removals before acting. Reports, unique files, unknown files, and locally modified checkouts are never removed without your agreement. Checkouts and saved baselines stay intact to avoid slow re-clones and preserve moved-line tracking on future updates.

> Only ask for a fresh start **between rounds**, never mid-round while version recording, builds, or retries still need active task state (a finished round cleans up its own temporary state automatically).
<!-- /context:section -->

<!-- context:section id="sources" -->
## Checking that sources are ready

| Source kind | Preparation check |
| --- | --- |
| **Repositories** | Reuses matching local checkouts or clones missing ones at the **registered commit** (never a newer commit) once permitted; shared repo+commit modules clone once; user-modified checkouts are never reset |
| **Lark documents** | Verifies and repairs stored text/attachments; if the live doc differs from the saved snapshot, that's an [update](../updates-and-versions/updating-knowledge.md) for you to decide, not a repair |
| **Notes, conversation summaries, local files** | Verifies saved files are intact; lost originals are never reconstructed from generated pages |
<!-- /context:section -->

<!-- context:section id="finish" -->
## Ready state

A workspace is ready when no task remains, nothing is running, config loads cleanly, and selected sources sit at their pinned versions. Any blocker is reported with its exact next step, then the Agent stops without starting writing or re-capturing. To roll back to an earlier version instead, see [Versions, Changelog and Restoring](../updates-and-versions/versions-and-changelog.md).
<!-- /context:section -->

<!-- context:section id="commit-when" -->
## Saving finished work to Git

At the end of a confirmed round, the Agent commits the workspace to Git automatically (staged projects follow the commit rules in their approved [PLAN](../planning-and-production/planning-large-projects.md)). To commit manually anytime:

```text
Commit the knowledge workspace now.
```

If no Git repo exists yet, the Agent confirms where to initialize it first; if nothing changed, it skips creating an empty commit.
<!-- /context:section -->

<!-- context:section id="select" -->
### Which files enter Git

Commits include **durable state only**: configuration, source records and snapshots, approved pages, translations, and changelog. Reproducible `dist/` outputs, temporary `.tmp/` task state, and repository checkouts stay excluded ([The Context Knowledge Workspace](../../product/getting-started/knowledge-workspace.md)).

When a workspace lives inside a larger repository, **only workspace files are committed** — your other staged or unstaged changes remain untouched.
<!-- /context:section -->

<!-- context:section id="commit" -->
### Commit messages and Git errors

The Agent summarizes actual changes following your repo's commit conventions. If Git identity, hooks, signing, conflicts, or permissions block the commit, it reports the exact issue rather than bypassing safeguards.
<!-- /context:section -->

<!-- context:section id="verify" -->
### Post-commit verification

After verifying the commit contains only intended files (and noting if any Git hook altered files), the Agent reports the commit SHA and a short summary. It **never** pushes, publishes, or creates a remote repo unless explicitly asked.
<!-- /context:section -->
