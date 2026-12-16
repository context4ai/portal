---
title: Built-in Indexers
description: What the Indexers that ship with Context cover — four kinds (code,
  document, note, session) with several Skills per kind — what pages each one
  gives you, what it will not do, and when to add a note or document instead.
type: Guide
timestamp: 2026-10-19T18:48:05.928Z
---
# Built-in Indexers

<!-- context:section id="goal" -->
An **Indexer** is a Skill that teaches the Agent how to investigate a specific kind of source and write grounded articles from it. Context ships four built-in Indexers — **code, document, note, and session** — plus an authoring Skill (`context-indexer-create`) for building your own specialists.

Start here to see what works out of the box; only move on to [Choosing, Replacing and Disabling Indexers](providers-and-customization.md), [Creating an Indexer](creating-an-indexer.md), or [Writing Indexer Guidance](code-indexers.md) when your material needs custom rules.

```mermaid
flowchart LR
  repo["Repository modules"] --> code["Code Indexer"]
  docs["Captured documents"] --> md["Document Indexer"]
  notes["Saved notes"] --> note["Note Indexer"]
  sess["Saved conversation summaries"] --> ses["Session Indexer"]
  code --> art["Source-grounded articles"]
  md --> art
  note --> art
  ses --> art
  family["Material that needs<br/>specialist guidance"] --> create["Indexer creator"]
  create --> own["Your own Indexer Skill"]
```
<!-- /context:section -->

<!-- context:section id="at-a-glance" -->
## At a glance

| Kind | Skill | Reads | Role |
| --- | --- | --- | --- |
| **Code** | `context-code-indexer` | Repository modules | Planning & writing |
| **Document** | `context-markdown-indexer` | Captured & same-repo docs | Planning & writing |
| **Note** | `context-note-indexer` | Saved notes, excerpts & observations | Planning & writing |
| **Session** | `context-sessions-indexer` | Saved conversation summaries | Planning & writing |
| **Creator** | `context-indexer-create` | Plain-language request for a new Indexer | Authoring assistant |
<!-- /context:section -->

<!-- context:section id="code" -->
## Code: `context-code-indexer`

- **Produces:** Reader-focused articles for authorized modules — tech stack, capability families, contracts, and integration points — with outlines tailored to **16 module types** (monorepos, web apps, SDK/component libraries, CLIs, API services, event consumers, storage repos, adapters, contract/generated sources, etc.).
- **Reads:** Structure + representative files during planning; exact implementation + contracts during writing (explicitly labeling partial counts).
- **Won't do:** Parse the entire repo during planning, dump every symbol, write knowledge directly, or edit your repository.
- **When to pair with notes/docs:** Code proves *implemented behavior*; add a note or document when you need *business intent or rationale*.
<!-- /context:section -->

<!-- context:section id="documents" -->
## Documents: `context-markdown-indexer`

- **Produces:** Reader-question-oriented articles preserving useful guidance, examples, limits, and passage citations across **13 document profiles** (domain references, PRDs, technical guides, runbooks, FAQs, ADRs, incident reviews, validation reports, migrations, doc sites).
- **Reads:** Titles, opening excerpts, and heading outlines during planning (diving deeper when grouping is ambiguous); full relevant source during writing (one heading ≠ one article).
- **Won't do:** Produce knowledge from linked same-repo docs/Skills unless explicitly asked ([Linking Existing Docs and Skills](../registering-sources/same-repository-docs.md)).
- **When to use notes instead:** Knowledge that lives in chat or people's heads ([Notes and Conversation Summaries](../registering-sources/notes.md)).
<!-- /context:section -->

<!-- context:section id="notes" -->
## Notes: `context-note-indexer`

- **Produces:** Strengthens an existing page or becomes a standalone article when answering an independent reader question, using **9 note profiles** plus all code and document profile styles.
- **Reads:** Saved notes, excerpts, and observations directly.
- **Won't do:** Scan host history, fetch unapproved URLs, or bend evidence to fit a claim.
- **When to use docs/sessions instead:** Ongoing maintained documents → document source; multi-turn decisions → session summary.
<!-- /context:section -->

<!-- context:section id="sessions" -->
## Session summaries: `context-sessions-indexer`

- **Produces:** Problem statement, decisions actually reached, rationale, open questions, and scope — keeping *"proposed"*, *"agreed"*, *"implemented"*, and *"verified"* strictly distinct. A linked commit/MR records context only, not merge or test proof.
- **Reads:** Bounded summaries prepared by the host or another tool.
- **Won't do:** Scan chat history, load full transcripts, or reconstruct conversations from diffs.
- **When to use notes instead:** Single excerpts or observations rather than conversation decisions.
<!-- /context:section -->

<!-- context:section id="creator" -->
## The creator: `context-indexer-create`

Writes a reusable Indexer Skill into the directory you specify. Trigger it in plain language (not a slash command) by explicitly asking for a new Context Indexer Skill for code, documents, notes, or session summaries. It writes Skills only — never initializes workspaces or runs production — and reports created files, supported inputs, and remaining limits ([Creating an Indexer](creating-an-indexer.md)).
<!-- /context:section -->

<!-- context:section id="installation" -->
## Installation

Installing the Context plugin ([Installation](../../product/getting-started/installation.md)) installs all built-in Indexers for Claude Code, Codex, and Cursor without a plugin prefix (same names on every host). Restart or refresh your Agent host afterward.
<!-- /context:section -->

<!-- context:section id="selection" -->
## Automatic selection

You never invoke an Indexer by hand — the Agent selects matching Skills automatically whenever Context work runs (ordinary coding chats never trigger them). To steer, replace, or disable one, see [Choosing, Replacing and Disabling Indexers](providers-and-customization.md).
<!-- /context:section -->

<!-- context:section id="combining" -->
## Combining several Indexers on one module

Multiple Indexers can examine different facets of the same module and contribute to **one unified article** rather than duplicate pages (e.g., code proves behavior while notes/docs explain rationale). Supporting notes enrich existing pages; notes answering standalone questions earn their own page.

**Next:** [Choosing, Replacing and Disabling Indexers](providers-and-customization.md) · [Creating an Indexer](creating-an-indexer.md) · [Writing Indexer Guidance](code-indexers.md) · [The Indexer System](../../architecture/knowledge/indexer-system.md).
<!-- /context:section -->
