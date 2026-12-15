---
title: Revising a Page
description: Correct one page, a draft still in review or an already approved
  page, while keeping its identity, URL and source citations.
type: Guide
timestamp: 2026-11-30T05:12:17.324Z
---
# Revising a Page

<!-- context:section id="goal" -->
**Revision** updates an existing page without regenerating it from scratch. Starting from the current text, the Agent edits only what your request and sources support and sends the result back to review — preserving the page's identity, URL, and valid citations.
<!-- /context:section -->

<!-- context:section id="which" -->
## How your edit request is handled

| Current state of the page | How to ask | What happens |
| --- | --- | --- |
| **Draft inside an open review** | Leave a note in the review report or reply in chat | Agent repairs it inside the same batch and refreshes the report |
| **Approved page while a review is open** | *"Revise `<page>`: `<problem>`. Keep the source citations."* | Joins the open review batch (or continues from its existing draft if already in the batch) so you approve everything together |
| **Approved page with no review open** | Same request | Agent revises the page and opens a focused review |

Request as many edits as needed before approving (or list multiple pages in one message) — all join the same batch instead of waiting for another round.

> **Mechanical post-approval fixes:** Once a batch is approved, new content changes wait for the next round. The sole exception is a purely mechanical fix caused by the batch itself and caught before delivery (broken link/anchor, menu label, formatting): the Agent fixes it directly, logs what changed and why, and reports it with the delivery without a second review. Any change to factual meaning always goes through review.
<!-- /context:section -->

<!-- context:section id="how" -->
## What the Agent preserves and checks

- **Reads the whole page first:** preserves accurate explanations and your prior edits; when asked for fixes only, adds nothing unrequested.
- **Minimal source re-reading:** wording-only edits work straight from approved text; factual fixes re-read registered sources (any new fact supplied only in chat is saved as a [note](../registering-sources/notes.md) first so it can be cited).
- **Scoped section edits:** untouched sections keep their exact prose and citations. If a fix requires a new source, it is registered first and becomes available to other pages in the same revision.
- **Strict citation validity:** capture gaps (unobtainable resources) can never be cited, though surrounding captured text can. When revising for a new source version (e.g., an update), stale citations no longer confirmed by the new version cannot be kept — even in sections not rewritten.

Preview and submission surface every citation issue at once (by paragraph and line) and report any dropped prior citations. You can ask to see a before/after diff before submission.
<!-- /context:section -->

<!-- context:section id="move" -->
## Moving or renaming a page

Combine moving and revising in a single prompt — e.g., *"Move `<page>` under `<new section>` and tighten the introduction."* The page retains its identity, its internal links adapt automatically, and inbound links from other pages update on approval with no duplicate copy left behind. To change only a menu title or sidebar position, edit the knowledge map instead ([Reorganizing at Scale](reorganizing-at-scale.md)).
<!-- /context:section -->

<!-- context:section id="generated" -->
## Generated reference pages

Pages containing generated API tables are regenerated rather than hand-edited. Ask the Agent to regenerate the page — it rebuilds tables from current source even if the source version hasn't bumped. If a wrong value persists after regeneration, the Agent reports the exact page, field, and source comparison instead of looping. See [CLI Commands](../../product/reference/context/cli-commands.md).
<!-- /context:section -->

<!-- context:section id="source-wrong" -->
## When the upstream source is wrong

If a page faithfully reflects an inaccurate source, fix the source first (re-capture the doc or correct the note/conversation summary) and then update the page. If the source is right and only the page misleads, revise only the page.
<!-- /context:section -->
