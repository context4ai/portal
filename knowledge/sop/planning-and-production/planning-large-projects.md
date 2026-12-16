---
title: Planning Large Projects in Stages
description: When a Context task counts as large, how the Agent researches it
  and splits it into stages, what to check in the PLAN report, how big a stage
  may be, and how to steer, resume and finish.
type: Guide
timestamp: 2026-12-16T03:10:47.677Z
---
# Planning Large Projects in Stages

<!-- context:section id="goal" -->
Large knowledge bases succeed when built in bounded stages rather than one massive pass. **Plan mode** (`context-plan`) researches the full scope up front, delivers a **PLAN report** split into manageable **stages**, and executes one stage at a time through the normal workflow — where each stage still gets its own [work-start report](start-reports.md), drafting, and review.

```mermaid
flowchart TD
  ask["You describe the project"] --> research["Agent researches the scope"]
  research --> plan["PLAN report"]
  plan -->|"you approve"| stage["Run one stage"]
  stage --> deliver["Write, review, build"]
  deliver -->|"results recorded in the PLAN"| next{"More stages?"}
  next -->|yes| stage
  next -->|no| close["PLAN removed in the final commit"]
```
<!-- /context:section -->

<!-- context:section id="when" -->
## When to use staged planning

Use plan mode whenever a task hits any of these triggers:

- **More than 30 source documents**
- **At least two repositories** requiring substantive investigation
- A **broad update** spanning multiple source versions
- A **new knowledge project** whose boundaries still need research

Small, well-bounded tasks go straight through `/c4a:context`. You can invoke plan mode directly, resume an existing PLAN, or let `/c4a:context` hand over when an authorized task crosses the threshold:

```text
/c4a:context-plan Build a knowledge base for our three payment services and the
design folder. Readers are new backend engineers. Plan it in stages and report
after each stage.
```

In Cursor, use `/c4a-context-plan`. For very large monorepos covering distinct business lines, prefer one knowledge workspace per business direction — plan mode does not split or migrate existing workspaces automatically.
<!-- /context:section -->

<!-- context:section id="research" -->
## What happens during research

Research runs in scratch space outside Git and never touches approved knowledge:

1. **Settle purpose and constraints first.** After reading any notes, proposals, source checklists, or prior PLANs you supplied, the Agent asks in one exchange only what remains unknown:
   - Where knowledge lives today, who maintains it, and whether it stays there or moves into this workspace
   - Which pages must keep their original wording
   - Target readers (coding Agents, Q&A, on-call, onboarding) and whether they need separate packages
   - Structural constraints (e.g., preserving existing top-level sections)

   *"Not decided yet"* is always valid — it is logged as an open decision without blocking research.

2. **Survey breadth first, pin versions.** The Agent starts from directory listings, versions, and existing coverage, reads representative docs and code entry points, and pins any branch or `"latest"` reference to an exact commit before using it as evidence. The PLAN stores enough metadata per source to resume even if scratch files are cleared.

3. **Decide reuse before proposing new pages.** For every topic, the Agent inspects existing approved pages and chooses: **reuse unchanged**, **revise or extend**, **consolidate**, **add**, or **investigate** (for unresolved conflicts or access gaps).

4. **Audit existing knowledge collections (if provided).** When you bring a wiki, doc folder, another workspace, or a published package, the Agent identifies its kind and real upstreams, spot-checks ~10 concrete claims against code at a fixed commit (scoring each *consistent*, *partly consistent*, *inconsistent*, or *unverifiable*, and separating *written wrong* from *went stale*), and scores onboarding options (see [Migrating an Existing Knowledge Base](../practices/migrating-a-knowledge-base.md)).

5. **Targeted diffing for broad updates.** Each repository is diffed between its baseline commit and the new revision, inspecting only files actually cited by approved pages — a changed file triggers investigation, not an automatic rewrite.

> **Optional source checklist:** Planning asks once if you already have a source checklist (template available at `references/source-checklist.md` in the `context` Skill). Without one, planning simply proceeds from chat.
<!-- /context:section -->

<!-- context:section id="report" -->
## What to check in the PLAN report

When you need to choose between approaches or audit existing collections, the Agent first produces a standalone single-page HTML **research report** (built via the Skill's dependency-free `templates/research-report/build.mjs`). It leads with executive conclusions — current state, per-collection recommendations with benefit vs. cost, and next steps — followed by scored options, navigation impact, package membership, audit findings, and background. Decisions made while discussing it are recorded in the PLAN before approval.

The **PLAN** itself is plain Markdown at the Git root. Review these parts:

| Section | What to verify |
| --- | --- |
| **Outcome & current position** | Readers, desired outcome, workspace, and repo match your intent |
| **Purpose, constraints & decisions** | Your answers, document-derived facts, decision log, and open decisions are accurate |
| **Research scope & findings** | Every intended source has an exact version; access gaps are explicitly listed |
| **Existing knowledge collections** | Kind, maintainer, upstreams, unique content, audit scores, and chosen approach |
| **Existing knowledge relationships** | Overlaps reuse or revise existing pages instead of duplicating them |
| **Target structure & packages** | Navigation changes plus each package's audience and article list |
| **Proposed stages** | Clear reader outcome, pinned sources/versions, and sensible dependencies per stage |
| **Approval & execution choices** | Review policy, progress cadence, publish destination, and Git process |
| **Current stage, Results & Resume notes** | Next-stage scope, completed outputs, and exact resume pointer |

Ask for edits freely — e.g., *"split S03 into references and guides"* or *"drop the legacy folder."* Approving the PLAN approves only the roadmap, never individual articles, source permissions, Git pushes, or publication.
<!-- /context:section -->

<!-- context:section id="limits" -->

## Stage size limits and large-scope pauses

| Boundary | Default rule |
| --- | --- |
| **Source documents per stage** | Recommended ≤ 30; never more than 50 (any batch above 30 must record its reason in the PLAN) |
| **New repository investigation** | One new repository per stage (previously studied repos can support later stages). Refreshing already-registered repos is not new investigation — it batches by requirement, with only large repos in their own batch ([Updating Knowledge](../updates-and-versions/updating-knowledge.md)) |
| **Revision stage** | At most 30 target articles |
| **> 100 documents** | Agent checks with you whether bounded research can establish a practical scope |
| **> 500 documents** | Entire task pauses until a human narrows scope or explicitly confirms keeping all of it |

These are Agent planning guardrails, not hard CLI errors. Offered filters include directory/domain selection, excluding archives, recency cutoffs with explicit dates, or durable docs only — nothing is ever dropped silently. **The 500-document pause cannot be bypassed by delegation, fully managed mode, or scheduled triggers.**

<!-- /context:section -->

<!-- context:section id="review" -->
## Who reviews the PLAN

By default **you** review the PLAN, even in fully managed mode. You may explicitly delegate PLAN review to the Agent for a single task ([Fully Managed Mode](managed-mode-and-review-policy.md)): the Agent then audits scope, stage limits, dependencies, overlaps, evidence gaps, and publishing settings, fixing gaps before recording approval. Delegating PLAN review does **not** change article review policy.

The Agent also confirms your preferred reporting cadence: once after all stages, or after each stage (and whether to continue automatically or pause for your reply). Research-only requests always stop at the report.
<!-- /context:section -->

<!-- context:section id="steer" -->
## Steer early

Preview the work-start report and first drafted pages as soon as Stage 1 produces them. Share counterexamples whenever wording, depth, or structure feels wrong — early adjustments propagate automatically to every subsequent stage.
<!-- /context:section -->

<!-- context:section id="stages" -->
## Running the stages

Each stage runs the standard workflow scoped strictly to its own sources, target pages, reuse/revision decisions, and delivery choices from the approved PLAN.

After finishing a stage, the Agent logs actual results (research, writing, review, merge, publication) into the PLAN and commits before starting the next stage. If a stage requires publication, it counts as complete only after publication succeeds — a local build or open PR/MR does not count. Before each new stage, the Agent re-reads affected knowledge (including earlier-stage pages) to prevent duplication or accidental overwrites.
<!-- /context:section -->

<!-- context:section id="resume" -->
## Interruptions and finishing

If a session ends mid-project, open a new conversation in the same workspace and invoke `/c4a:context-plan`. It reads the PLAN's resume notes and picks up the active stage without redoing project-wide research. (A delegated PLAN review recorded in the PLAN is historical only — on resume, it applies only if your current task instructions still authorize it.)

Once all agreed stages are complete and merged, the PLAN file is removed in the final commit while remaining preserved in Git history.
<!-- /context:section -->
