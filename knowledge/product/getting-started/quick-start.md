---
title: Quick Start
description: Create a Context knowledge workspace, register a repository and a
  document folder, build your first reviewed pages as a package and a site, and
  ask a first question.
type: Wiki
timestamp: 2026-10-19T18:55:52.431Z
---
# Quick Start

<!-- context:section id="goal" -->
In six short steps, you will turn one code repository and one local document folder into a reviewed Agent knowledge package plus a browsable documentation site — using plain language while the Agent runs the workflow commands behind the scenes.

**Before starting:** complete [Installation](installation.md) (Node.js 20+, Bun for workspace dependencies, and the Context CLI + plugin) and restart your Agent host so the entries load.
<!-- /context:section -->

<!-- context:section id="init" -->
## 1. Create the knowledge workspace

Tell your Agent where the workspace should live, what it covers, and who will read it:

```text
/c4a:context Create a Context knowledge workspace in ./context for our component library
and its product docs. Readers are frontend developers new to the library.
```

The Agent creates the workspace directory and runs `bun install`, producing:

```text
context/
├── AGENTS.md       # guidance for the Agent
├── src/            # source, phase, and package declarations
├── sources/        # registered sources and captured evidence
├── knowledge/      # approved knowledge (empty for now)
├── dist/           # built outputs (ignored by Git)
└── .tmp/           # runtime state and reports (ignored by Git)
```
<!-- /context:section -->

<!-- context:section id="register" -->
## 2. Point it at your sources

Name the repositories or folders to include, plus anything to skip:

```text
Use ../component-lib for code and ../docs for product documents.
Skip the deprecated v1 folder.
```

The Agent registers each source boundary. Registration only defines what is in scope — nothing is written yet.

> **Tip for monorepos:** Narrow scope to the specific package or service your readers care about to save reading time and tokens, but don't exclude a file solely because its name looks old.
>
> Building a large multi-repo or domain-wide knowledge base? Start with [Planning Large Projects in Stages](../../sop/planning-and-production/planning-large-projects.md).
<!-- /context:section -->

<!-- context:section id="plan" -->
## 3. Confirm the work-start report

The Agent samples representative material, asks clarifying questions if anything affects scope, records reader goals, and presents a **work-start report** covering:

- Confirmed sources and exclusions
- Which Indexer skills it will run
- The first planned pages and where they sit in the documentation map

Nothing is written until you approve. Ask for changes directly in chat — e.g., *"merge the two API pages"* or *"add a troubleshooting page"* — and the Agent updates the plan. See [Confirming the Work-Start Report](../../sop/planning-and-production/start-reports.md).
<!-- /context:section -->

<!-- context:section id="produce" -->
## 4. Let it write, then review

Once confirmed, the Agent drafts each page with exact file-and-line citations and submits them for coverage and staleness checks. Expect roughly **one minute per writing task**; progress is reported against the total task count, and you can request a local browser preview at any time.

When drafting finishes, Context generates a **review report** showing each page's title, path, summary, and full content. Approve pages, reject them, or leave revision notes:

```mermaid
flowchart LR
  write["Agent writes pages"] --> review["You review"]
  review -->|revise| write
  review -->|approve| kn["knowledge/"]
  kn --> build["Build"]
  build --> kb["dist/component-kb/"]
  build --> site["dist/component-site/"]
```

Approved pages become durable Markdown under `knowledge/`; rejected or annotated pages return to writing. See [Reading Review Reports](../../sop/review-and-revision/reading-review-reports.md).

> **Interrupted mid-run?** Close the chat and come back later. Run `/c4a:context` inside the workspace and it resumes directly from workspace state — nothing already completed is redone.
<!-- /context:section -->

<!-- context:section id="build" -->
## 5. Build the package and site

For a new workspace, the Agent proposes two outputs by default:

- **`dist/component-kb/`** — the Agent knowledge package ready to install and query
- **`dist/component-site/`** — a static documentation site with full pages and local search for human readers

To inspect the site, simply say *"Preview the site locally."* Output settings live in `src/index.ts` (see [Knowledge Packages](../../sop/outputs-and-sites/knowledge-packages.md) to customize them). When the round finishes, the Agent commits the knowledge workspace to Git so it can be inspected, versioned, and refreshed later.
<!-- /context:section -->

<!-- context:section id="ask" -->
## 6. Ask your first question

Test your new knowledge immediately:

```text
/c4a:context-inspect-search How does the Button component handle loading state? Cite the code.
```

The answer cites approved pages along with the underlying source lines. Spot a gap? Feed it right back into `/c4a:context` as the goal for your next round.
<!-- /context:section -->

<!-- context:section id="next" -->
## Next steps

- **Understand the division of labor:** read [Working with Agents](../../sop/planning-and-production/working-with-agents.md).
- **Keep knowledge fresh:** when code or docs change, tell `/c4a:context` what moved — only affected pages reopen ([Updating Knowledge](../../sop/updates-and-versions/updating-knowledge.md)).
- **Clean up as it grows:** ask the Agent to propose a clearer directory and title hierarchy ([Reorganizing at Scale](../../sop/review-and-revision/reorganizing-at-scale.md)).
- **Explore all entries and prompts:** see [Commands and Skills](commands-and-skills.md) or [Planning Large Projects in Stages](../../sop/planning-and-production/planning-large-projects.md).
<!-- /context:section -->
