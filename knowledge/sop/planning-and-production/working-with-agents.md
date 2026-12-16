---
title: Working with Agents
description: What the Guides cover and who does what, how to brief the Agent,
  which decisions are yours, how to steer early, stop and resume, what happens
  when a round ends, and where to go next in the Guides.
type: Guide
timestamp: 2026-10-20T00:29:39.129Z
---
# Working with Agents

<!-- context:section id="goal" -->
Once you've finished [Quick Start](../../product/getting-started/quick-start.md), the Guides walk you through each real-world task: adding sources, planning and producing pages, reviewing drafts, building outputs, answering questions, and keeping everything current.

Every round splits responsibilities cleanly across three roles:

| Role | Responsibilities |
| --- | --- |
| **You** | Decide the goal, target readers, source boundaries, and approvals |
| **The Agent** | Reads material, proposes plans, drafts pages, and reports back |
| **Context** | Records sources and decisions, verifies every page against evidence, and builds packages and sites |

You steer entirely in plain language. Invoke `/c4a:context` (Cursor: `/c4a-context`), describe what you need, and answer clarifying questions — the Agent runs the CLI commands behind the scenes. Context never interrupts ordinary coding or design chats on its own; invoke it explicitly or continue an active Context session. For the five-step overview, see [The Workflow at a Glance](../../product/getting-started/workflow-at-a-glance.md).
<!-- /context:section -->

<!-- context:section id="brief" -->
## How to brief the Agent well

A clear opening message cuts down back-and-forth. Cover three essentials:

- **Readers & questions:** who will read the knowledge and what decisions or tasks they need it for.
- **Sources & exclusions:** repositories, modules, document folders or links, plus anything to skip.
- **Outputs & language:** an Agent knowledge package, a documentation site, or both — and the primary language.

```text
/c4a:context Initialize a Context knowledge workspace in ./kb and build knowledge for
../billing-service and ../docs/billing. Readers are on-call engineers who need
to diagnose failed invoices. Skip the legacy-export module. Investigate first,
then give me the work-start report.
```

Answers you give are remembered for the rest of the task so the Agent won't re-ask at every step.
<!-- /context:section -->

<!-- context:section id="who-decides" -->
## Which decisions belong to you

| You decide | The Agent decides |
| --- | --- |
| Which sources and modules are in scope | Which Indexer Skills to run |
| Which readers and questions matter | Topics, page boundaries, and structure within your approved plan |
| Whether two subjects belong in one page or two | Exact wording and internal layout of each page |
| Whether a custom Indexer or executable extension is acceptable | Individual workflow steps |
| Approving the work-start report and drafted pages | — |

Even in [Fully Managed Mode](managed-mode-and-review-policy.md), the Agent pauses whenever a missing purpose or scope would change the result. Before indexing a large area, it checks real material with you to filter out obsolete or irrelevant files rather than guessing from filenames.

> **Your two highest-leverage moments:** confirming the [Work-Start Report](start-reports.md) and checking the [Review Report](../review-and-revision/reading-review-reports.md).
<!-- /context:section -->

<!-- context:section id="progress" -->
## Steer and preview early

Drafting is the longest step (~1 minute per article on average). The Agent reports progress against total tasks in short updates (what changed, where things stand, what needs your input next), and you can ask for a local preview anytime.

Look closely at the [work-start report](start-reports.md) and the first few drafted pages. If tone, depth, counterexamples, or style rules feel off, say so early — corrections made up front shape every page that follows.
<!-- /context:section -->

<!-- context:section id="mid-task" -->
## Add material or change direction mid-task

Scope can evolve while work is underway. Tell the Agent directly in chat:

```text
Add ../docs/refunds to the sources, re-plan the affected part and give me a
new work-start report.
```

New material matching your confirmed goal merges into the plan while finished work stays intact. A new purpose or a new source type comes back for your confirmation first. For single-page fixes, see [Revising a Page](../review-and-revision/revising-a-page.md).
<!-- /context:section -->

<!-- context:section id="resume" -->
## Stop and resume at any time

All state lives in the knowledge workspace, never only in chat history. If you close the session or it crashes, open a new conversation in the same workspace and invoke `/c4a:context` — it resumes from the exact current state without redoing accepted work. To redo part of a task, tell the Agent rather than deleting files by hand.
<!-- /context:section -->

<!-- context:section id="git" -->
## What happens when a round ends

Once you approve the review, Context applies approved pages to `knowledge/` and rebuilds your outputs. The Agent then commits the knowledge workspace to Git, closing the round. Pushing, publishing, or deploying happens only when you explicitly ask.

The workspace remains ready for the next round — whenever sources move or you spot a gap, invoke `/c4a:context` again and only affected pages reopen.
<!-- /context:section -->

<!-- context:section id="guides-map" -->
## Navigate the Guides

The Guides follow the lifecycle of a knowledge base from first sources to ongoing operations. Jump straight to what you need:

1. **Adding Sources** — choose source types and register material: [Choosing How to Add Material](../registering-sources/source-batches.md).
2. **Planning and Producing** — briefing, work-start reports, large projects, and managed mode: [Confirming the Work-Start Report](start-reports.md).
3. **Review and Revision** — inspect diffs, revise pages, and reorganize: [Reading Review Reports](../review-and-revision/reading-review-reports.md).
4. **Outputs and Sites** — knowledge packages, documentation sites, themes, and localization: [Knowledge Packages](../outputs-and-sites/knowledge-packages.md).
5. **Using Knowledge** — query packages and connect Agents via MCP: [Asking Questions](../querying-knowledge/asking-questions.md).
6. **Keeping Knowledge Current** — incremental updates, versions, and workspace maintenance: [Updating Knowledge](../updates-and-versions/updating-knowledge.md).
7. **Knowledge Service** — run a shared knowledge Bot and ops runbooks for a team: [Building a Knowledge Service](../knowledge-service-agent/building-a-knowledge-service.md).
8. **Custom Indexers** — built-in Indexers, overrides, and building your own: [Built-in Indexers](../custom-indexers/community-indexers.md).
9. **Practices and Selection** — proven habits, model choices, and evaluation: [Best Practices](../practices/best-practices.md).
10. **Source Graph** — read pinned code evidence over HTTP/MCP without local clones: [What Is Source Graph](../source-graph/introduction.md).
11. **Agent Graph** — the workflow engine underneath Context, for Skill builders: [What Is Agent Graph](../agent-graph/introduction.md).
<!-- /context:section -->
