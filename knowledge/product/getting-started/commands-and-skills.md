---
title: Commands and Skills
description: The entries you invoke in the conversation, how each Agent host
  spells them, example requests for the work you will do most, and what runs
  without being typed.
type: Wiki
timestamp: 2026-10-19T18:55:52.431Z
---
# Commands and Skills

<!-- context:section id="goal" -->
You only ever need to remember **four conversational entries**. Everything else — lifecycle CLI commands, Indexer skills, and internal workflow steps — runs automatically behind them, selected by the workflow for the current workspace state.

```mermaid
flowchart LR
  you["You, in plain language"] --> entry["Entry Skill<br/>/c4a:context and others"]
  entry --> cli["context CLI<br/>current step"]
  cli --> step["Workflow step Skills"]
  cli --> idx["Indexer Skills"]
  step --> cli
  idx --> cli
```
<!-- /context:section -->

<!-- context:section id="invoke" -->
## Entries you invoke

| Entry | Use it to | Example request |
| --- | --- | --- |
| `/c4a:context` | Create or continue a Context knowledge workspace and run production, review, updates, and builds | *"Build reviewed knowledge for ../billing-service for on-call engineers."* |
| `/c4a:context-plan` | Plan a large project or broad update in stages before writing | *"Plan knowledge for these three repositories and the design folder."* |
| `/c4a:context-inspect-search` | Ask questions against knowledge packages or approved knowledge, with cited sources | *"How are refunds retried? Cite the code."* |
| `/c4a:context-repo-content` | Reference docs and authored Skills already maintained in the same repository instead of regenerating them | *"Register docs/ and .agents/skills as repository content."* |

`/c4a:context` is the only entry that drives production. The other three plan, answer, or register same-repo content and hand work back to `/c4a:context` when knowledge should be written. Repository content keeps evolving alongside the project while knowledge links to it (see [Linking Existing Docs and Skills](../../sop/registering-sources/same-repository-docs.md)).

> **When Context activates:** Once a Context conversation is active, keep talking normally without re-typing the entry. Ordinary coding or design chats never start Context automatically. To build a custom Indexer, just ask in plain language (*"Create an Indexer Skill for our RPC framework in ./skills"*) — `context-indexer-create` picks it up without a menu command.
<!-- /context:section -->

<!-- context:section id="hosts" -->
## How each host spells them

| Host | Spelling |
| --- | --- |
| **Claude Code** | `/c4a:context`, `/c4a:context-plan`, `/c4a:context-inspect-search`, `/c4a:context-repo-content` |
| **Cursor** | `/c4a-context`, `/c4a-context-plan`, `/c4a-context-inspect-search`, `/c4a-context-repo-content` |
| **Codex** | Skills by name: `context`, `context-plan`, `context-inspect-search`, `context-repo-content` |
| **Repo-local install** (`context plugin install --local`) | The same entries without the `c4a` plugin namespace |

Restart or refresh your host after installing or upgrading the plugin so it picks up the latest entries. See [Installation](installation.md).
<!-- /context:section -->

<!-- context:section id="requests" -->
## Everyday requests

| Goal | What to say | Guide |
| --- | --- | --- |
| **Start fresh** | *"Create a Context knowledge workspace in ./kb for …; readers are …"* | [Quick Start](quick-start.md) |
| **Add material** | *"Add ../docs/refunds to the sources and re-plan the affected part."* | [Choosing How to Add Material](../../sop/registering-sources/source-batches.md) |
| **Fix a page** | *"Revise the retry page: the limit is five, not three."* | [Revising a Page](../../sop/review-and-revision/revising-a-page.md) |
| **Follow a release** | *"The billing repository moved to a new release; update the affected pages."* | [Updating Knowledge](../../sop/updates-and-versions/updating-knowledge.md) |
| **Delegate review for one task** | Explicitly authorize fully managed mode for that task; otherwise the run pauses for your review | [Fully Managed Mode](../../sop/planning-and-production/managed-mode-and-review-policy.md) |
<!-- /context:section -->

<!-- context:section id="more-requests" -->
### Power-user prompts

Replace placeholders in `<angle brackets>`. Every request is a starting point — the Agent investigates, asks clarifying questions, and stops at decisions that belong to you.

| Scenario | Sample prompt | What happens |
| --- | --- | --- |
| **Plan a large project** | *"Plan a knowledge project for `<repositories and documents>`."* | Researches and writes a PLAN for your review ([Planning Large Projects in Stages](../../sop/planning-and-production/planning-large-projects.md)) |
| **Cold-start from mixed-quality sources** | *"Explore `<repositories>` first, then screen every document under `<wiki range>` against the code. Skip documents not updated since `<date>` except top-level designs; `<document>` is the baseline. Give me a PLAN with each document's decision and a three-level structure before any production."* | Read-only exploration, source screening, and a reviewable PLAN ([Cold-Starting a Knowledge Base](../../sop/practices/cold-start.md)) |
| **Reorganize structure** | *"Research the approved knowledge again and propose a more intuitive directory and title structure. Revise after I confirm."* | Proposes a new map first, then applies revisions ([Reorganizing at Scale](../../sop/review-and-revision/reorganizing-at-scale.md)) |
| **Update after a source release** | *"The sources have moved to `<version>`. Find the affected knowledge and review the updates."* | Impact analysis, targeted edits, and a review report |
| **Evaluate quality** | *"Evaluate the current knowledge base with `<question set>`, grade each answer on the four grades and give me P50/P90."* | Graded evaluation run with latency metrics ([Evaluating Your Knowledge Base](../../sop/practices/evaluating-your-knowledge-base.md)) |
| **Migrate an existing KB** | *"Research what Context can do, then migrate the current knowledge base …"* | See [Migrating an Existing Knowledge Base](../../sop/practices/migrating-a-knowledge-base.md) for the full prompt |
| **Build & preview** | *"Build the knowledge package and documentation site, and give me a local preview."* | Builds outputs and verifies the local preview URL; publishing to hosting requires separate authorization |

**Key terms used above:**

- **PLAN:** The upfront research report produced via `/c4a:context-plan` for large or cold-start projects before any writing begins.
- **Baseline document:** The authoritative doc you designate for a domain during cold start; conflicts with code or other docs are explicitly recorded with reasons.
- **Review report:** The interactive HTML report showing drafted or changed pages for approval or revision notes ([Reading Review Reports](../../sop/review-and-revision/reading-review-reports.md)).
- **Four grades & P50/P90:** Answer quality scale plus median / 90th-percentile response latency ([Scoring and Timing Standard](../../sop/practices/evaluation-standard.md)).
<!-- /context:section -->

<!-- context:section id="automatic" -->
## Skills that run automatically

You never invoke these by name:

- **Indexer Skills** (`context-code-indexer`, `context-markdown-indexer`, `context-note-indexer`, `context-sessions-indexer`): installed without a namespace so every host sees the same names; chosen per task based on sources and requirements (installing one makes it available, not globally enabled). See [Built-in Indexers](../../sop/custom-indexers/community-indexers.md).
- **Routed search:** `context-inspect-search` can also run automatically when a host routes knowledge questions to it.
- **Workflow step Skills:** stage writing, site translation, version recording, and stuck-task recovery run automatically whenever the workflow enters those steps.

See the [Skills reference](../reference/context/skills.md) for every Skill's trigger and hand-off.
<!-- /context:section -->

<!-- context:section id="never" -->
## What you never need to type

Lifecycle CLI commands (`context source add`, `context review …`, `context build`, etc.) are executed by the Agent according to the step the workflow returns. You'll see them in progress logs, but you always steer by stating goals. Full CLI reference: [CLI Commands](../reference/context/cli-commands.md).
<!-- /context:section -->
