---
title: Reading Review Reports
description: Find your way around the review report, judge structure, content
  and scope, answer with approval, revision notes or both, and know what happens
  once pages are approved.
type: Guide
timestamp: 2026-11-24T21:42:41.958Z
---
# Reading Review Reports

<!-- context:section id="goal" -->
Nothing the Agent drafts enters `knowledge/` until you approve it in review. Context opens one interactive HTML **review report** for the entire current batch of drafted pages and waits for your decision. Because this gate controls both scope and quality, inspect every report with three questions in mind: structure, content, and scope.
<!-- /context:section -->

<!-- context:section id="layout" -->
## Inside the review report

![Knowledge Review Report layout](../../assets/guides/review-report.png)

| Part | What you see |
| --- | --- |
| **Change overview** | Batch summary alongside current navigation and expected workspace file tree |
| **Navigation** | Where each page will sit plus every menu change in the batch (including entries for pages outside the batch); unplaced pages are flagged so the Agent can place them before asking you |
| **Planned retirement** | When the batch retires pages: which pages are removed, menu updates, and any drafts still linking to them (repaired before approval) |
| **Revision proposals** | For [pages kept as written](keeping-pages-as-written.md): each proposed fix shown above the page with original text, revised text, *wrong vs. went stale*, and supporting code |
| **Pages** | Full rendered Markdown (diagrams + citations), title, path, and summary; new pages carry a *New* badge and modified pages display inline diffs against prior text |
| **Revision notes** | A per-page note box — typing in it marks that page for revision |

**Quick navigation & notes:**

- Step between pages with **Previous / Next** (or `-` / `+` keys). Opening a page marks it **READ** locally in your browser (read counts and notes are convenience helpers, never approval).
- Click **Copy** in the revision counter to export all notes with article IDs and titles as plain text, ready to paste into chat.
- Switch display language with the language button (saved per browser). Every approved batch keeps its archived report under `.tmp/review-reports/` — whether approved by you or reviewed by the Agent in [fully managed mode](../planning-and-production/managed-mode-and-review-policy.md).
<!-- /context:section -->

<!-- context:section id="three-checks" -->
## Three things to verify

1. **Structure:** Are topics, directories, and page boundaries organized the way readers actually look for answers?
2. **Content:** Do pages deliver the intended depth, accuracy, and tone so a reader can complete the promised task?
3. **Scope:** Is anything essential missing, or did unrelated material sneak in?

> **Tip:** Valid citations and clean menus don't guarantee usefulness on their own — spot-check a few pages against their sources, especially defaults, boundary conditions, and command steps.
<!-- /context:section -->

<!-- context:section id="answer" -->
## How to respond

```mermaid
flowchart LR
  rep["Review report"] --> a{"Your reply"}
  a -->|approve| ok["Approved"]
  a -->|notes only| fix["Agent repairs"]
  fix --> rep2["Updated report"]
  rep2 --> a
  a -->|notes + approve after fixing| fix2["Agent repairs and verifies"]
  fix2 --> ok
```

Reply in plain language — no special review codes required:

| What you say | What happens |
| --- | --- |
| **Approve / continue** | Approves the entire presented batch |
| **Revision notes only** | Agent fixes annotated pages, re-verifies, and shows an updated report |
| **Notes + "approve after fixing"** | Agent repairs, verifies the fix, and approves only the agreed pages without asking again |
| **"Fix it and show me"** | Edits only; pauses for your confirmation on the refreshed report |

> Silence, an ignored message, or clicking READ never counts as approval. Rejecting a draft omits it from this batch — it never retires an already approved page.
<!-- /context:section -->

<!-- context:section id="required" -->
## Planned articles must return

Rejecting an article that belongs to the approved plan does not delete it from the plan — the current stage cannot close while a planned page remains rejected. The Agent converts your feedback into a revision and brings it back to review. To intentionally drop a planned article, ask the Agent to update the plan instead.
<!-- /context:section -->

<!-- context:section id="partial" -->
## Approving part of a batch early

You can approve ready pages while sending others back for edits. Approval alone does not rebuild outputs — if you want already-approved pages published before the rest finish, ask for an early publish. As long as approved pages don't link to still-pending pages, Context applies them, rebuilds outputs, and then resumes reviewing the remaining drafts.
<!-- /context:section -->

<!-- context:section id="after" -->
## After approval

Approved pages are applied to `knowledge/` and verified without rewriting your approved prose, then all configured outputs (knowledge package and site) rebuild automatically. Nothing is ever published before approval.
<!-- /context:section -->
