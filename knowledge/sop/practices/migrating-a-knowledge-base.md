---
title: Migrating an Existing Knowledge Base
description: How to move an existing LLM Wiki, Skills collection or similar
  knowledge base into Context without losing what it already does well, usually
  through a staged plan.
type: Guide
timestamp: 2026-11-30T05:12:17.324Z
---
# Migrating an Existing Knowledge Base

<!-- context:section id="goal" -->
Already have an LLM-maintained wiki, a documentation folder, another knowledge workspace, or a published package? You don't need to start from scratch. Create a workspace, describe what exists, and let the Agent audit it and produce a **research report + PLAN** before writing a single page.

Because migrations almost always exceed single-batch thresholds, the Agent runs through `context-plan`: clarifying constraints, auditing each existing collection against code, proposing a tailored onboarding strategy per collection, and executing stage by stage (each with its own [work-start report](../planning-and-production/start-reports.md)). See [Planning Large Projects in Stages](../planning-and-production/planning-large-projects.md) and [Cold-Starting a Knowledge Base](cold-start.md).
<!-- /context:section -->

<!-- context:section id="prompt" -->
## Start with the migration prompt

Once your workspace exists, send:

```text
Research what Context can do, then plan bringing in our existing knowledge:

- Where it lives today, who maintains it, and whether it stays maintained there:
- How it is produced today (scripts, prompts, and so on):
- Content that must keep its wording, and structure that must not change:
- Who reads the result, and whether different readers need separate packages:
- Historical Q&A or an evaluation question set, to show how the knowledge is used

Write a research report, continue up to the PLAN and pause. I will review the
approach and the stages.
```

Fill in what you know (*"not decided yet"* is fine and tracked as an open decision). **The last bullet is the most valuable:** real historical questions reveal what the knowledge is truly used for and later double as your evaluation benchmark.

## What the research audit surfaces

For every existing collection, the Agent determines:

- **Collection kind & ownership:** mirrored summary layer, raw archive, code-derived wiki, team-maintained first-hand docs, or published package — plus who maintains it.
- **True upstreams:** which original docs and repos built its pages, which are already in your workspace, and what content is genuinely unique.
- **Accuracy audit:** ~10 concrete claims checked against code at a fixed commit (rated *consistent*, *partly consistent*, *inconsistent*, or *unverifiable*, distinguishing *written wrong* from *went stale*).
- **Impact:** proposed navigation placement, conflicts with existing pages, and package membership.

The research report opens with conclusions first — recommended approach per collection with benefit next to cost — followed by scores and evidence.
<!-- /context:section -->

<!-- context:section id="sources" -->
## Five ways to bring each collection in

Different collections (or parts of one) can use different strategies, each scored for feasibility, effort, and risk:

| Strategy | Best fit when | What happens to the original |
| --- | --- | --- |
| **Produce articles from it** | Knowledge should be rewritten for your readers and verified against code (a code-derived wiki still tells you which questions matter) | Can be archived once the workspace owns the topic |
| **Register the original upstream** | The collection mirrors or summarizes docs you can register directly; author insights become notes | Summary layer can be retired |
| **Keep pages as written** | A team's pages must retain exact wording while sitting in your navigation and being checked against code ([Keeping Pages as Written](../review-and-revision/keeping-pages-as-written.md)) | Maintained in place |
| **Follow a published version** | Another team publishes versioned releases as a doc repo or knowledge package ([Published and Archived Collections](../registering-sources/versioned-external-content.md)) | Follows upstream publisher |
| **Leave it where it is** | Serves Agents working inside its own repo, or only needs an outbound link | Maintained in place |

**Follow vs. absorb once:** Decide whether each collection stays **followed** (pinned versions tracked on routine updates) or is **absorbed once** (files imported as a folder-preserving document source, author judgments saved as notes, source frozen when the original is archived).

> **Packages and site navigation are independent:** A package selects articles by path or explicit list and needs no dedicated top-level menu. Package-only content can sit under a **hidden group** in `src/knowledge-map.yaml` (set by the Agent via `context task adjust`), staying out of website menus while remaining inside the package and LLM Docs. See [Knowledge Packages](../outputs-and-sites/knowledge-packages.md).

**Connecting material that stays put:**

- **[Document Directories](../registering-sources/document-directories.md):** register an existing doc folder so its contents are captured and cited.
- **[Linking Existing Docs and Skills](../registering-sources/same-repository-docs.md):** register same-repo docs and authored Skills as repository content so Context links instead of duplicating.
- **[External Entrances](../registering-sources/external-entrances.md):** declare outbound links to external content without downloading or capturing it.

> **Note on Skills & scripts:** Executable Skills, agents, and scripts bundled in an old collection are not knowledge — distribute them through your Agent host's Skill mechanism instead of packaging them as knowledge articles.
<!-- /context:section -->

<!-- context:section id="validate" -->
## Cut over only after measuring

Keep the legacy knowledge base running until the new Context workspace proves itself. Run the same evaluation question set against both and compare answer quality, latency, and tool calls — see [Evaluating Your Knowledge Base](./evaluating-your-knowledge-base.md).
<!-- /context:section -->
