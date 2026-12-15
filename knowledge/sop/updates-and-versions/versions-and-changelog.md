---
title: Versions, Changelog and Restoring
description: How a knowledge workspace gets one version and one changelog entry
  per completed round, where readers see the history, and how to go back to an
  earlier version.
type: Guide
timestamp: 2026-11-15T02:10:58.658Z
---
# Versions, Changelog and Restoring

<!-- context:section id="goal" -->
Every Context knowledge workspace carries its own SemVer version. Each completed round records **one** new version and a concise changelog entry shared across the package, documentation site, and LLM Docs — intermediate batches and partial drafts never receive standalone versions.
<!-- /context:section -->

<!-- context:section id="bump" -->
## Choosing the SemVer increment

| What changed in this round | Version bump |
| --- | --- |
| **New modules or expanded knowledge coverage** | **Minor** (`0.x.0`) |
| **Fixes, updates to existing modules, navigation tweaks, status updates** | **Patch** (`0.0.x`) |
| **Explicit breaking/milestone release** | **Major** (`x.0.0`) — only on your explicit instruction |

Workspaces start at `0.1.0` unless already higher or specified otherwise. Work in progress never bumps the version. Post-delivery knowledge-map-only adjustments (menu titles, order, grouping) record directly as a **Patch** version.
<!-- /context:section -->

<!-- context:section id="record" -->
## How versions and changelog entries are recorded

After pages are approved and before the final build, the Agent diffs the workspace against Git (articles, assets, structure, navigation, templates) and writes a compact changelog entry (title, key changes, and trigger such as new module/update/fix), grouping related edits cleanly.

- **Clean & attributed:** entries never include credentials, raw chat logs, local paths, or private account IDs; author metadata comes straight from your Git identity.
- **Subdirectory workspaces:** compared strictly inside the workspace directory against the latest commit by default (or a specified base commit) so parent-repo tags don't collide with knowledge versions.
- **Immutability guardrails:** versions cannot be recorded while drafts await review, and any version already merged to the remote default branch is never reused or rewritten.
- **Squashing unpublished intermediate versions:** if multiple unmerged/untagged versions accumulated before publishing, the Agent can restore just the version files to the last published version (keeping all knowledge edits) and record one clean consolidated entry. Recording a version never publishes or deploys on its own. See [CLI Commands](../../product/reference/context/cli-commands.md).
<!-- /context:section -->

<!-- context:section id="retries" -->
## Failed builds and republishing

Retrying a failed build reuses the recorded version without bumping it. Unpublished versions may still be amended if content must change after a failed build; once published, any further change requires a higher version (a local build alone never seals a version).
<!-- /context:section -->

<!-- context:section id="readers" -->
## Where readers see version history

Documentation sites include a **History** page (newest cards first, latest three expanded, older collapsed) accessible from the header History button and footer timestamp. Knowledge packages and LLM Docs embed the exact same version and changelog.
<!-- /context:section -->

<!-- context:section id="restore" -->
## Restoring an earlier version

Ask in plain language:

```text
Restore the knowledge as of last Friday.
```

The Agent identifies the saved state, clears any unfinished work, and restores **only** the workspace's own files and the sources that version relied on — never resetting the rest of a parent repo or resurrecting temporary task progress. Clear restore targets proceed without a second confirmation; ambiguous targets prompt you first.
<!-- /context:section -->

<!-- context:section id="target" -->
### How target versions are resolved

| What you say | Target state |
| --- | --- |
| **Nothing specific** | Last committed workspace state (discards uncommitted edits) |
| **"The previous version"** | Preceding saved state of this workspace (not just `HEAD~1` of a shared repo) |
| **A commit SHA** | That verified commit |
| **A date** | Interpreted in your timezone (e.g., end of that day); asks to disambiguate if multiple commits match |

Before touching files, the Agent previews exact changes (flagging newly added files for removal while preserving unrelated files, staged work, and source checkouts, and accounting for renames/moves).
<!-- /context:section -->

<!-- context:section id="restore-result" -->
### What comes back after restoring

- **Workspace files** at the target state with full branch history preserved.
- **Matching sources** (pinned repo versions, document snapshots, attachments) — never substituting newer remote content for a missing old snapshot, and never re-fetching still-valid sources.
- **Single-document restore:** need only one doc rolled back? Say *"Restore the handbook to its capture from last Friday"* — its text, images, and manifest restore atomically while leaving all other docs untouched.
- **Build & compatibility checks:** existing `dist/` outputs are flagged out-of-date until you ask to rebuild; restoring an older incompatible config surfaces your choices instead of silently rewriting pages.

After verifying nothing unrelated changed (and reporting any partial source gaps), the Agent stops without committing or pushing — ask it to commit once you verify the result ([Starting a New Task and Saving Your Work](../workspace-maintenance/preparing.md)).
<!-- /context:section -->
