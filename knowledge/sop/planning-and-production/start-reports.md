---
title: Confirming the Work-Start Report
description: What the work-start report contains, when the Agent presents a full
  report or a short proposal, and how to confirm or change the plan before bulk
  writing begins.
type: Guide
timestamp: 2026-10-19T18:48:05.928Z
---
# Confirming the Work-Start Report

<!-- context:section id="goal" -->
Before writing pages in bulk, the Agent presents a **work-start report** showing what it discovered in your sources, which articles it plans to write, and how they will be organized.

> **Why this gate matters:** Changing a plan takes one sentence; rewriting thirty already-drafted pages takes another full revision round.

```mermaid
flowchart LR
  talk["Describe the goal<br/>and sources"] --> inv["Agent registers sources<br/>and investigates lightly"]
  inv --> rep["Work-start report"]
  rep -->|change scope| inv
  rep -->|confirm| write["Bulk writing"]
  write --> review["Review"]
```
<!-- /context:section -->

<!-- context:section id="before" -->
## How you get there

Start in plain language: explain what the knowledge should cover, where the sources live (repositories, modules, document links), and what outputs you want (an Agent package, a site, or both). The Agent samples representative material and asks only about gaps that would alter scope or outputs — no rigid questionnaire, and [Fully Managed Mode](managed-mode-and-review-policy.md) never authorizes guessing your answers.

```text
/c4a:context Build knowledge for ../billing-service and ../docs/billing for
on-call engineers. Investigate first, then give me the work-start report.
```

For an initial build, the Agent registers and captures confirmed sources, pulls a code skeleton and document outlines (surveying broadly rather than deep-reading every implementation), and then compiles the report.
<!-- /context:section -->

<!-- context:section id="contents" -->
## What to inspect in the report

![Work-Start Report layout](../../assets/guides/work-start-report.png)

The report is written in your language and adapts to the task. Focus on six parts:

| Section | What to verify |
| --- | --- |
| **Readers, goal & this batch** | Target audience, overall outcome, and what this first batch delivers (a first batch is never presented as the whole goal) |
| **What the materials support** | Checked topics vs. provisional topics, plus anything not yet investigated |
| **Articles & batches** | Each reader topic, whether new or existing, supporting sources, and intended depth (entry point, explanation, or procedure) |
| **Reading organization** | Proposed navigation; for a new site, top-level groups, a representative menu, and page outlines |
| **Indexing guidance** | Which Indexer Skills run on which sources |
| **Decisions & gaps** | Confirmed choices vs. recommendations, conflicts, exclusions, and unchecked coverage |

Material counts, article counts, and investigated scope are always kept separate — unknown totals are never displayed as zero.
<!-- /context:section -->

<!-- context:section id="answer" -->
## Full report vs. short proposal

What the Agent presents depends on task size and risk:

| Task | What you receive |
| --- | --- |
| **First build, or a complex scope that touches more than five articles** | Full work-start report — nothing is written until you explicitly confirm |
| **Separate open decision** (most commonly a **top-level navigation change**) | Dedicated question with a before/after tree requiring its own explicit confirmation |
| **More than 30 distinct images** with no policy set yet | Explicit question in the report on how images should be handled |
| **Small, bounded task** (a few docs, one module, or a focused revision) | Short proposal to confirm — or direct execution if your request already specified exact actions |

Reply in plain language: confirm as-is, or ask for adjustments (e.g., *"merge the two API pages"* or *"add a troubleshooting page"*). Requested edits are applied before your confirmation is recorded.

> **Strict confirmation rules:** Silence, elapsed time, follow-up questions, and objections never count as approval. Confirming an unchanged plan carries across batches and retries; material changes or a wider scope bring the plan back to you.
<!-- /context:section -->

<!-- context:section id="large" -->
## Large projects

When work spans **more than 30 source documents** or substantive investigation of **two or more repositories**, the Agent first proposes a staged project PLAN. Each stage then gets its own work-start report inside the approved plan. See [Planning Large Projects in Stages](planning-large-projects.md).
<!-- /context:section -->
