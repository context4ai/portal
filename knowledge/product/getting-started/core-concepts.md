---
title: Core Concepts
description: The terms used throughout the Context documentation, how they
  relate, and where to read more.
type: Wiki
timestamp: 2026-10-19T18:55:52.431Z
---
# Core Concepts

<!-- context:section id="map" -->
## How the concepts connect

```mermaid
flowchart LR
  subgraph ws["Context knowledge workspace"]
    direction LR
    src["Sources"] --> plan["Work-start report"]
    req["Requirements"] --> plan
    plan -->|you confirm| idx["Indexers write pages"]
    idx --> cand["Candidates"]
    cand -->|Review| kn["Approved knowledge"]
  end
  kn --> pkg["Packages and sites"]
```

Everything lives inside one **Context knowledge workspace**. You register **sources** and state **requirements**; the Agent proposes a plan in a **work-start report**; after you confirm, **Indexers** draft **Candidates**; **Review** promotes them into **approved knowledge**; builds turn that knowledge into **packages and sites**. The sections below walk through these concepts in the same order.
<!-- /context:section -->

<!-- context:section id="workspace" -->
## Context knowledge workspace

A local directory — normally versioned in Git — holding everything for one knowledge base:

| Directory | What lives here | Who writes it |
| --- | --- | --- |
| `src/` | Source, phase, and package declarations, plus `indexers.yaml` requirements | Agent (only when the current step asks) |
| `sources/` | Registered sources and captured document snapshots | `context` CLI |
| `knowledge/` | Approved Markdown knowledge and durable decisions | `context` CLI |
| `dist/` | Reproducible built packages and sites (Git-ignored) | `context` CLI |
| `.tmp/` | Disposable runtime state and HTML reports (Git-ignored) | `context` CLI |

Full file-by-file breakdown: [The Context Knowledge Workspace](knowledge-workspace.md).
<!-- /context:section -->

<!-- context:section id="sources" -->
## Sources, capture, baseline, notes, and sessions

- **Source:** A registered permission boundary — a code repository module, a local document folder, or an online document. Registration records identity and scope; it neither chooses what to write nor grants access outside that boundary.
- **Capture:** Preserves document bodies and embedded resources as auditable snapshots. Code repositories are read at a pinned commit and need no capture.
- **Baseline:** The source version an approved page was written from. During an update, Context diffs the new version against the baseline, revises only affected pages, and advances the baseline ([Updating Knowledge](../../sop/updates-and-versions/updating-knowledge.md)).
- **Notes & sessions:** Curated excerpts/observations (**notes**) and saved conversation summaries (**sessions**), imported directly as first-class evidence ([Notes and Conversation Summaries](../../sop/registering-sources/notes.md)).
<!-- /context:section -->

<!-- context:section id="indexers" -->
## Requirements and Indexers

- **Requirements (`src/indexers.yaml`):** Record who the readers are, which questions must be answered, and which sources are authorized.
- **Indexers:** Agent Skills specialized for one source kind (code, documents, notes, or sessions) that read evidence and write source-grounded pages. Context ships built-in Indexers and teams can author custom ones; the Agent selects the right Indexers during planning. See [Built-in Indexers](../../sop/custom-indexers/community-indexers.md) and [The Indexer System](../../architecture/knowledge/indexer-system.md).
<!-- /context:section -->

<!-- context:section id="start-report" -->
## Work-start report and managed mode

- **Work-start report:** Before substantial new work, the Agent samples sources and presents scope, chosen Skills, and initial planned pages. Writing starts only after your confirmation; ambiguous scope questions are asked rather than guessed ([Confirming the Work-Start Report](../../sop/planning-and-production/start-reports.md)).
- **Fully managed mode:** By default you also review proposed structure and Candidate pages. When you explicitly authorize fully managed mode for a task, the Agent executes delegable review decisions and reports back — while human-only decisions and the work-start report still pause for you ([Fully Managed Mode](../../sop/planning-and-production/managed-mode-and-review-policy.md)).
<!-- /context:section -->

<!-- context:section id="candidates" -->
## Candidates, Review, and approved knowledge

1. **Candidates:** Drafts submitted by the Agent, bound to source lines and validated for coverage and staleness.
2. **Review:** Presents readable titles, paths, summaries, and diffs. Approving writes durable Markdown to `knowledge/`; rejecting sends the page back to writing (rejected status lives only in the temporary ledger — `knowledge/` holds approved pages alone).
3. **Apply & rebuild:** At the end of a round, approved pages are written to `knowledge/`, citations and inventories refresh, configured packages and sites rebuild, and the Agent commits the workspace to Git.

**Evidence vs. navigation (kept intentionally separate):**

- **Evidence chain & `knowledge/structure.yaml`:** Every section cites exact source locations, forming the [evidence chain](../../architecture/knowledge/evidence-chains.md). `knowledge/structure.yaml` records all articles, sections, and citations whenever approved pages are applied.
- **Knowledge map (`src/knowledge-map.yaml`):** Controls how documentation sites group and order pages. Moving a page in the knowledge map never changes its URL.
<!-- /context:section -->

<!-- context:section id="packages" -->
## Packages and sites

A **build** compiles approved knowledge into one or more outputs: an Agent knowledge package, a static documentation site, or LLM documents. Every build produces an inventory mapping distributed files back to the knowledge workspace. See [Packages and Sites](../../architecture/context/packages-and-sites.md).
<!-- /context:section -->

<!-- context:section id="route" -->
## How the workflow chooses the next step

You can skip this section until something pauses unexpectedly:

- **Facts:** Workspace state observed directly by the CLI — chat claims never count as completion evidence.
- **Route:** The single next action chosen from Facts, bundled with required reading and its completion contract.
- **Gate:** A pause point requiring human judgment or additional authority (e.g., confirming a work-start report or review).

Because every step is recomputed from workspace Facts rather than Agent memory, any task can safely stop and resume later. See [Workflow Execution](../../architecture/context/workflow-execution.md).
<!-- /context:section -->
