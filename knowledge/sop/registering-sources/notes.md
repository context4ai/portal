---
title: Notes and Conversation Summaries
description: Save text you already hold as a note, or the conclusions of an
  Agent conversation as a summary, so pages can cite them; then correct either
  one without rewriting history.
type: Guide
timestamp: 2026-10-19T18:48:05.928Z
---
# Notes and Conversation Summaries

<!-- context:section id="goal" -->
Not all team knowledge lives in Git repos or readable docs — decisions from design threads, field observations, checklists, or conclusions reached in an Agent chat often have no document home. Save them as a **note** or a **conversation summary**: the saved text itself becomes citable evidence with no extra capture step.

| Material you have | Best way to add it |
| --- | --- |
| **Excerpts, summaries, field observations, checklists** you already hold | Save as a **note** |
| **Conclusions from an Agent session** (decisions, constraints, open questions) | Save as a **conversation summary** |
| **Docs Context can read directly** | Use [Document Directories](document-directories.md) or [Lark Documents](lark-documents.md) instead |
<!-- /context:section -->

<!-- context:section id="prepare" -->
## What makes a good note

Notes accept original text, verbatim excerpts, summaries, or a mix — no rigid template required. Follow four lightweight rules:

- **Separate originals from summaries** with clear headings or prose, and label summaries explicitly (never as a verbatim transcript).
- **Preserve nuance:** keep qualifications, exceptions, disagreements, and open questions that affect conclusions.
- **Cite provenance honestly:** state where material came from and notable omissions; quote only real input without inventing links, speakers, dates, or approvals (a URL inside a note does not imply its target was read).
- **Trim private content first:** pages cite the saved note directly, so omit anything eventual readers shouldn't see before saving.
<!-- /context:section -->

<!-- context:section id="summary-what" -->
## What a conversation summary is

Design discussions, debugging sessions, and requirements chats with an Agent frequently settle facts nobody wrote down elsewhere. A **conversation summary** stores a bounded, structured record of those conclusions so pages can cite them — always a curated summary, never a raw transcript (Context never scans Agent chat history automatically).
<!-- /context:section -->

<!-- context:section id="summary-keep" -->
## What to keep vs. drop from a conversation

| Keep | Drop |
| --- | --- |
| Core problem, confirmed decisions, and rationale | Repetitive back-and-forth turns |
| Hard constraints and open questions | Raw tool execution logs |
| Status of each statement (*proposed*, *agreed*, *implemented*, or *verified*) | Abandoned attempts (unless they explain a current limit) |

If only a user-supplied summary exists, the saved record states so. Speakers, dates, and approvals are never fabricated; if a chat yielded nothing reusable, leave it out of the workspace.
<!-- /context:section -->

<!-- context:section id="save" -->
## Saving a note

Ask in plain language:

```text
Save these release-process notes as a Context note, then use them for a
page on hotfix releases.
```

The Agent saves the note under a dated filename. Saving alone does not trigger production; when you ask for a page, the Agent adds the note to the task's source set alongside existing sources. A note that only reinforces an existing page joins that page's reading scope during revision.
<!-- /context:section -->

<!-- context:section id="summary-save" -->
## Saving a conversation summary

Ask at the end of the session:

```text
Summarize what we decided about retry limits and save it as a Context
conversation summary, linked to the merge request we just opened.
```

The Agent names the file using the actual conversation date (or collection date if unknown) and reuses that exact name for later corrections. You can optionally link commits and/or merge requests — links record an association only (they neither prove a change was merged/tested nor authorize fetching code).
<!-- /context:section -->

<!-- context:section id="use" -->
## How saved material becomes knowledge

Saving alone starts no workflow round. A summary introducing a new reader topic enters standard planning, writing, and review; one supporting an existing page joins that page's revision scope while preserving the page's primary source. Either way, knowledge distills conclusions into clear answers, explanations, and procedures — never a chronological meeting recap — with exact section citations back to the saved record.

For the full post-Q&A capture flow, see [Capturing from Conversations](../updates-and-versions/capturing-from-conversations.md).
<!-- /context:section -->

<!-- context:section id="writing" -->
## How notes are cited in articles

The Agent folds useful points into reader-oriented rules and steps without copying notes verbatim or promoting unconfirmed proposals into facts. Exact quotes are kept short and used only when wording matters. Citations always point to the saved note itself, never to an unreadable original behind it.
<!-- /context:section -->

<!-- context:section id="correct" -->
## Correcting a note

| Issue | What to ask |
| --- | --- |
| **The note itself misrepresents the source** | Ask the Agent to correct the note directly |
| **The note is right, but an article is misleading** | Ask the Agent to revise only that article (comes back for your review) |

Approving knowledge never alters or deletes the underlying note. To rename a note, ask the Agent — it previews the change first and updates all references safely.
<!-- /context:section -->

<!-- context:section id="summary-correct" -->
## Correcting a conversation summary

Ask the Agent to save a corrected version under the same filename (linked code references are preserved unless you ask to remove them). If the summary is right and only the article is off, revise the article instead. Neither saving a summary nor approving knowledge ever approves a referenced code change.
<!-- /context:section -->
