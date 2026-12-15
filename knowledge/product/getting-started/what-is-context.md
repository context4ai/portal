---
title: What is Context
description: Context turns code, documents, notes and conversations into
  reviewed, traceable knowledge for Agents, Bots and people.
type: Wiki
timestamp: 2026-12-01T16:20:23.935Z
---
# What is Context

<!-- context:section id="definition" -->

**Context turns code repositories, documents, notes, and conversations into reviewed, versioned, source-traceable knowledge** — then builds that same knowledge into Agent knowledge packages, static documentation sites, and LLM-ready documents.

> **One sentence to remember:** You define what knowledge your team needs and where the material lives; your Agent reads and drafts; Context enforces evidence checks, review gates, and deterministic builds. When answering questions, Agents read the indexed knowledge first and follow its evidence chain to the original source only when exact detail is needed.

<!-- /context:section -->

<!-- context:section id="overview" -->
## How it fits together

The path from raw engineering material to developers and Agents has three clear stages:

```mermaid
flowchart TB
  subgraph produce["Produce"]
    direction LR
    src["Code, documents, notes, sessions"] -->|registered and captured| agent["Your Agent with Context skills"]
  end
  subgraph approve["Review"]
    direction LR
    review["Human review"] -->|approves| kb["Approved knowledge"]
  end
  subgraph use["Use"]
    direction LR
    out["Package, site, LLM Docs"] -->|answers with sources| users["Agents, Bots, developers"]
  end
  produce -->|writes candidates| approve
  approve -->|builds| use
```

Context is not a one-shot summarizer. Source snapshots, review state, approved knowledge, and package inventories all live in a local **Context knowledge workspace**, so everything stays inspectable, versioned in Git, and incrementally refreshable when sources change.
<!-- /context:section -->

<!-- context:section id="pillars" -->
## What makes it different

| Principle | What it means in practice | Deep dive |
| --- | --- | --- |
| **Index with evidence chains, not copied prose** | Indexers keep only what answers reader questions and pin every claim to its source. In a large production monorepo, ~202 MB of code and docs compressed to ~1.75 MB of reviewed knowledge (~1/115 of source volume). | [Knowledge for Agents](../../architecture/knowledge/knowledge-for-agents.md), [Evidence Chains](../../architecture/knowledge/evidence-chains.md) |
| **Skills + CLI inside the Agents you already use** | Context never calls an LLM itself and is not a hosted SaaS platform. Skills run inside Claude Code, Codex, Cursor, or a managed Agent; the local CLI handles deterministic steps. | [Why a Workflow](../../architecture/context/why-a-workflow.md) |
| **Review before anything is published** | People own the goal, source boundaries, structure, and review decisions. Drafts enter `knowledge/` as approved Markdown only after human approval. | [Knowledge Lifecycle](../../architecture/context/knowledge-lifecycle.md) |
| **Knowledge that follows its sources** | Sources are pinned to commits or snapshots; later updates reopen only affected pages instead of rebuilding everything. | [Keeping Knowledge Current](../../architecture/knowledge/keeping-knowledge-current.md) |
| **One body of knowledge, several outputs** | The same approved pages build an Agent knowledge package, a documentation site, and LLM Docs, each traceable back to the workspace via a build inventory. | [Packages and Sites](../../architecture/context/packages-and-sites.md) |
<!-- /context:section -->

<!-- context:section id="who" -->
## Who it is for

Context shines when team knowledge already exists across code and scattered docs, needs to evolve alongside the codebase over time, and isn't yet structured for Agents to consume reliably. Common use cases:

- Turn product, architecture, operations, or FAQ documents into a navigable knowledge base.
- Connect code structure with explanatory docs while keeping exact file-and-line evidence.
- Combine multiple repositories and document sets into one reviewed knowledge package.
- Keep an existing knowledge workspace up to date as sources change, without starting over.

**Measured impact:** On 24 real developer questions from a large production monorepo, Agents using Context knowledge together with Source Graph fully solved more questions than Agents reading an LLM-Wiki (a one-shot LLM-generated wiki searched locally), in **less than half the time** and at **roughly one-ninth the estimated cost**. Context alone with local retrieval also solved more questions with far fewer tool calls. See [Knowledge Evaluation vs LLM-Wiki](../../architecture/benchmark/knowledge-retrieval.md).
<!-- /context:section -->

<!-- context:section id="companions" -->
## Source Graph and Agent Graph

Two companion projects support optional or underlying parts of the workflow — you do not need either to start:

- **Source Graph:** Searches and reads repositories at a pinned commit over web, MCP, HTTP, and CLI. Context provides an optional evidence plugin so Agents reading code through Source Graph receive exact source evidence without cloning the repository. See [Source Graph Overview](../../architecture/source-graph/overview.md) and [Choose how Context reads code](../../sop/source-graph/connecting.md#choose-how-context-reads-code).
- **Agent Graph:** The runtime underneath Context that picks each next step from facts observed in the workspace, keeping long multi-step workflows resumable and testable. See [Why Graph Engineering](../../architecture/agent-graph/why-graph-engineering.md) and [Workflow Execution](../../architecture/context/workflow-execution.md).
<!-- /context:section -->

<!-- context:section id="delivery" -->
## How you get it

Context ships as an npm CLI (`context` from `@c4a/context-cli`) plus an Agent plugin. Install both once, restart your Agent host, and describe your goal to `/c4a:context` in plain language. At the end of a round you get reviewed Markdown committed to Git by the Agent, plus the package and documentation site built from it.

**Suggested reading order:** [The Workflow at a Glance](workflow-at-a-glance.md) → [Installation](installation.md) → [Quick Start](quick-start.md).
<!-- /context:section -->
