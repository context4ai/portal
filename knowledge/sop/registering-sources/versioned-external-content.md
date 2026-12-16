---
title: Published and Archived Collections
type: Guide
description: Use documentation that another team publishes as versions, keep
  following its releases, and absorb a collection once before its original is
  archived.
timestamp: 2026-11-25T02:35:51.926Z
---
# Published and Archived Collections

<!-- context:section id="goal" -->
Not every document set you cite is a local folder your team edits directly. Context handles two common external scenarios using a **document source**:

| Scenario | Strategy | How it behaves |
| --- | --- | --- |
| **Another team publishes versioned releases** (doc repo or knowledge package) | **Follow a published version** | Install one exact version as files, record origin + version, and upgrade cleanly when new releases ship |
| **A legacy wiki or folder is about to be archived** | **Absorb once & freeze** | Capture files, save author judgments as notes, write pages, then freeze the source so its snapshot stays citable after the original vanishes |

> Register material as a source only when pages need to **cite** it. Content readers only need to click through to belongs in [External Entrances](external-entrances.md).
<!-- /context:section -->

<!-- context:section id="register" -->
## Following a published version

Tell the Agent the exact version to pin:

```text
Register the payments team's API docs repository at commit 4f2a9c1 as a source.
Keep its folders; pages will cite the reference/ and guides/ chapters.
```

Context never downloads external content itself. Instead, the Agent installs that exact version as **real files** (not symlinks) into `sources/<kind>/<name>@<version>/` using the origin's own tooling outside the workspace (so no stray lock files or configs pollute your workspace), then registers it with origin metadata:

```bash
context source add file api-docs --layout tree \
  --local sources/git/api-docs@4f2a9c1 \
  --origin-kind git --origin-id https://example.com/payments/api-docs.git \
  --origin-version 4f2a9c1
```

**What registration handles for you:**

- Adds `sources/<kind>/` to `.gitignore` — only registration metadata and the captured snapshot enter Git, never raw installed files.
- For Git origins, returns both the exact install command and a command to check the latest version.
- Records origin and version in the snapshot so website source footers link every cited file to that exact release.

Use `--layout tree` to preserve folders and linked images (plus `--document-ext .json --document-ext .yaml` if pages cite small structured files as text). Pick layout options **before** pages cite the source — switching later changes snapshot paths. See [Document Directories](document-directories.md) for capture and asset gap rules.
<!-- /context:section -->

<!-- context:section id="upgrade" -->
## Upgrading to a newer version

When you ask for an update — or a [routine update](../updates-and-versions/scheduled-updates.md) runs — the Agent compares the latest upstream release against the registered version:

1. **Same version:** no-op.
2. **Newer version:** installs into `<name>@<new version>`, updates the registration, re-captures, and diffs the snapshot so **only pages citing changed files** reopen ([Updating Knowledge](../updates-and-versions/updating-knowledge.md)), then deletes the old version directory.
<!-- /context:section -->

<!-- context:section id="restore" -->
## Restoring in a fresh clone

Because installed files are Git-ignored, a fresh clone won't contain them yet. Capture reports a deferred gap whose next step is the exact install command for the **registered version** (not latest), ensuring knowledge rebuilds reproducibly from the version it was written against.
<!-- /context:section -->

<!-- context:section id="archive" -->
## Absorbing a collection before archival

To absorb a collection once instead of tracking it:

1. Register its folder with `--layout tree` and capture it.
2. Save unique author judgments — decisions, runbooks, comparisons found nowhere else — as [notes](notes.md).
3. Produce and approve the resulting knowledge articles.
4. Once the original is archived, **freeze** the source:

```bash
context source add file team-wiki --freeze
```

A frozen source keeps its snapshot permanently citable and is never re-captured, so the archived original can be deleted safely (`--unfreeze` re-enables capture if needed). For deciding which collections to follow vs. absorb, see [Migrating an Existing Knowledge Base](../practices/migrating-a-knowledge-base.md).
<!-- /context:section -->
