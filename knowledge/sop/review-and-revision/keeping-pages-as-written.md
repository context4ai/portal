---
title: Keeping Pages as Written
type: Guide
description: Bring a team's existing pages into the knowledge base without
  rewriting them, check them against code, and decide on each proposed
  correction.
timestamp: 2026-11-25T02:35:51.926Z
---
# Keeping Pages as Written

<!-- context:section id="goal" -->
Some documents must keep their exact wording — on-call procedures, policies, or runbooks whose owners remain accountable for every sentence — yet still need to live in your knowledge base, ship in packages, and stay verified against code. Marking a requirement **keep as written** imports each page with its original title, headings, order, and wording, proposing edits **only** where a passage contradicts the code.

```mermaid
flowchart LR
  orig["Original page"] --> art["Article: same title,<br/>sections and wording"]
  art --> check{"Contradicts<br/>the code?"}
  check -->|no| keep["Kept as written"]
  check -->|yes| prop["Proposed revision<br/>shown in the review report"]
  prop --> decide["You decide"]
```
<!-- /context:section -->

<!-- context:section id="ask" -->
## How to request it

First register the collection as a [document source](../registering-sources/document-directories.md) with `--layout tree` (and origin metadata if it releases versions — see [Published and Archived Collections](../registering-sources/versioned-external-content.md)). Then tell the Agent:

```text
Bring the on-call pages from the ops wiki in as written. Keep titles, sections
and wording; check them against the order and billing services.
```

The Agent sets `preserve_original: true` on the requirement and attaches the relevant code repositories as supporting sources. Without those supporting repositories, pages can cite only the original document and code contradictions cannot be detected.
<!-- /context:section -->

<!-- context:section id="writing" -->
## What the writer does

- **1:1 preservation:** Every original page becomes one article with identical title, section headings, ordering, and prose — style and phrasing that do not contradict code stay untouched.
- **Dual citations:** Each section cites both the exact lines of the original document and the code passages it describes.
- **Evidence-backed proposals:** Wherever a passage contradicts code or describes removed behavior, the writer places the corrected text in the draft and attaches a proposal showing the exact original passage, whether it was **wrong** from the start or **went stale** as code evolved, and the code lines proving it.
<!-- /context:section -->

<!-- context:section id="decide" -->
## Deciding on proposals in the review report

The [review report](reading-review-reports.md) displays each proposal directly above its article. Pick one of three outcomes per proposal:

| Choice | Effect on knowledge article | Effect on upstream original |
| --- | --- | --- |
| **Accept and fix the original too** | Keeps the corrected text | Proposes the fix back to the page's owners ([Writing Back Upstream](../updates-and-versions/writing-back-upstream.md)) |
| **Revise here only** | Keeps the corrected text | Left unchanged |
| **Keep the original** | Restores the original passage (keeping code citations) | Left unchanged |

The Agent applies your decision, logs it in the batch changelog, and clears the proposal (proposals exist only during review; afterwards the article, changelog, and Git history carry the record).

> **In fully managed / routine runs:** In [fully managed mode](../planning-and-production/managed-mode-and-review-policy.md) or [routine updates](../updates-and-versions/scheduled-updates.md), the Agent applies revisions locally to the knowledge base and lists every change in its summary so you can adjust any decision later.
<!-- /context:section -->

<!-- context:section id="later" -->
## When the code changes later

Because every kept passage remains linked to its cited code lines, later code commits flow into these articles through the normal [update workflow](../updates-and-versions/updating-knowledge.md). A contradiction you explicitly chose to keep is never flagged again unless the cited code changes afterwards.
<!-- /context:section -->
