---
title: FAQ
description: Short answers to the questions teams ask before and while adopting Context.
type: Guide
timestamp: 2026-10-19T19:58:33.381Z
---
# FAQ

<!-- context:section id="central-or-local" -->
## Does a small module need a central knowledge base?

**Not necessarily.** Choose based on who uses the knowledge:

- **Central knowledge base:** Best when many people or tools share knowledge remotely — register repositories, docs, and meeting notes once so your team's Bot, documentation site, and every developer's coding Agent read the same reviewed source.
- **Same-repo `docs/`:** Best for a small module or single maintainer. Register it as **repository content** so it stays in `docs/` evolving with the code; Context links to it directly instead of regenerating or copying it. See [Linking Existing Docs and Skills](../sop/registering-sources/same-repository-docs.md).

<!-- /context:section -->

<!-- context:section id="quality" -->
## Knowledge is written by AI. How is quality kept, and does it bloat?

**People steer direction and approval; Context enforces traceability and compression:**

- **Mandatory human review:** You verify categories, update scope, and granularity in the Diff review report — nothing publishes before approval.
- **Verified citations:** Every claim records its source (file, line, and version), and citations are checked before pages enter `knowledge/`.
- **Cross-checking against code:** During production and updates, the Agent checks docs against code, corrects knowledge from the code when docs drift, and can write fixes back upstream when asked.
- **Built-in compression & reorganization:** Indexers compress sources around concrete reader questions rather than copying prose. As the knowledge base grows, ask the Agent to reorganize directories and titles.

See [Evidence Chains and Index First](../architecture/knowledge/evidence-chains.md) and [Knowledge for Agents](../architecture/knowledge/knowledge-for-agents.md).
<!-- /context:section -->

<!-- context:section id="package-vs-wiki" -->
## How is a knowledge package different from an LLM Wiki?

A knowledge package is a **structured container**, not a fixed writing format — Context provides default Indexers and patterns, and teams can plug in their own production and query skills.

Unlike a plain LLM Wiki that contains only pages, a knowledge package bundles:

- A structured **index** and **evidence chains** back to exact sources
- An **Agent-facing query entry** for fast, low-token retrieval
- **Automatic upkeep** across iterations so nobody syncs indexes by hand

See [Packages and Sites](../architecture/context/packages-and-sites.md).
<!-- /context:section -->

<!-- context:section id="maintainer-steps" -->
## The update process looks long. What does a maintainer actually handle?

**Only review.** Committing the knowledge workspace, building the package, and publishing the site run quietly by default. You are interrupted only for the Diff review, a permission issue, or an objection — once you approve the Diff report, the rest finishes on its own.
<!-- /context:section -->
