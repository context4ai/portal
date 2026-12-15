---
title: Cold-Starting a Knowledge Base
description: How to start a knowledge base from many documents of mixed quality
  — explore before registering, screen and adjudicate sources, settle the
  structure, then write — with two example conversations.
type: Guide
timestamp: 2026-10-14T10:24:19.082Z
---
# Cold-Starting a Knowledge Base

<!-- context:section id="goal" -->
Most first knowledge bases don't start from a tidy source list — they start from hundreds or thousands of mixed-quality wiki pages, outdated specs, and weekly notes. Registering everything blindly copies noise straight into your knowledge base.

**The rule that works:** **screen sources first, settle structure second, write last.** Everything below is simply what you ask the Agent to do in your opening conversation; the Agent researches, presents a PLAN, and waits for your sign-off before drafting a single page.

```mermaid
flowchart LR
  explore["Explore code<br/>without registering"] --> screen["Screen documents<br/>against the code"]
  screen --> decide["Decide each source group"]
  decide --> structure["Settle levels 1–3<br/>and the article list"]
  structure --> plan["PLAN you approve"]
  plan --> write["Register, capture, write"]
```
<!-- /context:section -->

<!-- context:section id="explore" -->
## 1. Explore before registering

1. **Load Context first** so the Agent knows the workflow rules.
2. **Explore code read-only:** point the Agent at your code repositories (a plain read-only clone is enough — no registration or capture yet).
3. **Screen documents against code:** pass a document batch or wiki subtree and ask the Agent to match docs to code, evaluating relevance and recency.
4. **Agree on target shape:** align on levels 1–3 of the site navigation and which articles belong under each group.

This produces a matched **source specification** + **target specification** that anchors the entire project.

> For scopes above 30 documents or two or more repositories, the Agent automatically switches to [staged planning](../planning-and-production/planning-large-projects.md) (`PLAN-*.md` in scratch storage, with scope checks at >100 and >500 docs). For large Lark wiki trees, see [Lark Documents](../registering-sources/lark-documents.md).
<!-- /context:section -->

<!-- context:section id="screen" -->
## 2. Screen and adjudicate each source group

Ask the Agent to score every group of documents across six consistent dimensions:

| Dimension | Question to answer |
| --- | --- |
| **Relevance** | Does it answer reader questions and match real modules, APIs, or configs in code? |
| **Reader fit** | Is it written for the same audience and scope as this knowledge base? |
| **Authority** | Is it an authoritative baseline/formal doc, or a secondhand summary, personal note, or process log? |
| **Recency** | When was it last edited? Treat as a **signal only**, never an automatic verdict. |
| **Verifiability** | Can key claims be verified against code or another formal source? |
| **Conflict** | Does it contradict the baseline doc or code — and if so, which wins and why? |

Every group receives one explicit verdict: **adopt**, **supporting**, **evidence only**, **exclude**, or **to confirm** — exclusions always carry a reason so nothing disappears silently.

> **Don't judge by metadata alone:** Dates, polished prose, or archive folders never prove authority or obsolescence by themselves. When giving recency filters (e.g., *"skip docs untouched for 365 days"*), specify the exact cutoff date and explicit exceptions (e.g., *"except top-level designs"*).
<!-- /context:section -->

<!-- context:section id="baseline" -->
## 3. Name a baseline and log conflicts

If one document is the authoritative source of truth for a domain, name it explicitly. Within its scope it takes precedence; whenever another document or the code disagrees, ask the Agent to record both the verdict and its rationale rather than letting the newest timestamp win by default.

When an article preserves a historical practice alongside the current one, it states exact applicability (version, time period, or region) and what replaced what — never merging the two silently.
<!-- /context:section -->

<!-- context:section id="structure" -->
## 4. Settle structure before writing

Agree on the reader-facing hierarchy (**levels 1–3** plus the article list in each) inside the PLAN — or in the [work-start report](../planning-and-production/start-reports.md) for smaller tasks. You can point to an existing site whose layout already works well as a reference.

Keep **source layout** and **reader layout** separate: originals, diagrams, and versions stay as evidence, while articles are organized around reader tasks with minimal overlap (one question per page, linked together — never one page per source doc).
<!-- /context:section -->

<!-- context:section id="raw" -->
## Where raw research material belongs

Collecting originals in a `raw/` directory with a YAML link manifest during research is helpful, but avoid letting it turn into a parallel source system:

| Material type | Where it belongs |
| --- | --- |
| Claims that must stay source-traceable | Register as a formal Context source and capture a snapshot |
| Links readers only need to jump out to | Declare in `imports.yaml` as an [external entrance](../registering-sources/external-entrances.md) |
| Hand-collected evidence that can't be reliably captured | Keep in `raw/` labeled with origin, retrieval time, version, status, and what it replaces |

Keep code indexing light too: index terms, file locations, and contracts; read deep implementation on demand ([Knowledge for Agents](../../architecture/knowledge/knowledge-for-agents.md)).
<!-- /context:section -->

<!-- context:section id="case-business" -->
## Example 1: adding business rules to an engineering knowledge base

**Situation:** A frontend team already had 200+ engineering articles and wanted to layer in business rules (unreadable from code alone) drawn from a space with thousands of wiki nodes.

**Opening prompt:**

```text
Look at every document under the <area A>, <area B>, <onboarding> and <technical designs> subtrees of the
<space> document space and cross-check them against the 5 registered repositories. Keep only business
definitions, rules, processes and boundaries that cannot be read from the code.

Recency:
- skip documents not updated in 500 days, except top-level designs such as one-pagers, overviews and architecture guides;
- skip SOPs and conventions not updated in 365 days;
- always skip daily and weekly reports, surveys, tests, on-call notes, archives and templates.

Do not add repositories; use the code only to check the rules in the documents.
Write me a research plan first: the screening steps, the decision and destination for each document, the
relation to existing knowledge and how the directory should change. Do not start production before I approve it.
```

**What the PLAN returned:** A clear screening funnel (thousands of nodes → several hundred in named subtrees → under 200 after filtering by title, type, recency, and content type → nearly all read). Every doc was classified as *full text*, *key rules only*, *index only*, or *excluded* (with reason). Spot-checking two "active" rules against code caught one discrepancy, established a source-authority hierarchy (code wins over stale doc wording), proposed a navigation-only restructuring, split work into 7 stages of ≤ 30 sources, and surfaced open decisions.

**Follow-up steering reply:**

```text
The directory proposal is fine, but keep the top-level name and split "events" and "incentives" at the
second level. For the threshold conflict, write both versions and mark it "to confirm with the business";
I will ask them. Leave the personal notes out for now. Run the rest as planned, and wait for my review after each stage.
```
<!-- /context:section -->

<!-- context:section id="case-domain" -->
## Example 2: building a new domain knowledge base

**Situation:** An infrastructure team (traffic access) needed a knowledge base for business engineers first, later powering a knowledge Bot and operations Skills — combining mixed-age wikis, repo ops docs, a team LLM Wiki, installed ops Skills, and scattered infra context.

**Opening prompt:**

```text
I want a knowledge base for traffic access. The first readers are XXXX business engineers; later it will
back a knowledge Bot, operations Skills and operations capabilities such as queries and attribution.

Sources:
- every article under wiki range A, including diagrams and embedded tables;
- range B is the focus; document C is the core and the latest baseline;
- weigh other documents by update date; where they conflict with C, C and the code win, with the reason recorded;
- the operations docs under docs/ in the project;
- the team's LLM Wiki is also a baseline; use it but keep references, it will be linked later;
- the first few XXXX business services and their repositories: <list>.

Requirements:
- do not repeat what installed operations Skills cover; write the glossary, key facts and preconditions and link the Skill;
- fill in infrastructure facts that are not tools (data centres, deployment architecture, network and compliance boundaries);
- keep articles orthogonal and link them to each other.

Research thoroughly: retrieve the originals and summarize the evidence, then propose topics, a three-level
structure and each article's content as a PLAN. I will review it before anything is written. Use <existing site> as a structural reference.
```

**What the PLAN returned:** Retrieved counts and scope; each source's role relative to baseline C, code, and the LLM Wiki with explicit conflict rulings; a three-level hierarchy (domain overview/glossary, access paths, infra/deployment constraints, initial service catalog, access & troubleshooting guides); clear boundaries with ops Skills; staged delivery; and open decisions.

**Follow-up steering reply:**

```text
The structure is mostly fine. Do the service catalog for the first 3 services only and move the rest to a
later stage. The deployment architecture article must state the constraints it puts on XXXX business access,
not just the concepts. Organize troubleshooting by the problems users hit, not by source; give each guide its
preconditions, decision path and stop conditions, and leave the queries to the Skills. Where the LLM Wiki
conflicts with the baseline in two places, the baseline wins; note it in the articles.
```

Once approved, each stage executes through the normal review workflow. For day-to-day habits that keep quality high, see [Best Practices](best-practices.md).
<!-- /context:section -->
