---
title: Creating an Indexer
description: How to decide whether you need your own Indexer, ask
  context-indexer-create for one, what it delivers, how it is validated, and how
  to try it, install it and put it to use.
type: Guide
timestamp: 2026-10-19T18:48:05.928Z
---
# Creating an Indexer

<!-- context:section id="goal" -->
When built-in Indexers don't understand a custom framework or document family, ask **`context-indexer-create`** to author a reusable Indexer Skill in the directory you choose. It writes Skills only — it never creates a knowledge workspace or triggers production, and the Context workflow still owns task purpose, scope, and scheduling.

```mermaid
flowchart TD
  ask["You ask for a new Indexer<br/>in plain language"] --> clarify["Creator asks only for missing choices<br/>that change the result"]
  clarify --> write["Writes SKILL.md plus only<br/>useful references, templates or scripts"]
  write --> check["Validates resources and scripts,<br/>exercises anonymous realistic material"]
  check --> report["Reports files, supported inputs<br/>and limits"]
  report --> install["You install it through<br/>your chosen channel"]
  install --> use["You ask Context to use it<br/>for the chosen material"]
```
<!-- /context:section -->

<!-- context:section id="when" -->
## Do you actually need a new Indexer?

| What you need | Right solution |
| --- | --- |
| **Different wording, audience, or page layout in one workspace** | Adjust the outline or templates ([Customizing Pages and Themes](../outputs-and-sites/page-and-theme-customization.md)) — **no new Indexer** |
| **Extra framework/domain rules alongside a built-in Indexer** | Create a **specialist** that runs next to the built-in one |
| **Different reading/writing rules reused across multiple projects** | Create an **independent Indexer** and swap it in ([Choosing, Replacing and Disabling Indexers](providers-and-customization.md)) |

Never build an Indexer just because a topic is unfamiliar — outline and heading tweaks solve single-workspace needs far faster.
<!-- /context:section -->

<!-- context:section id="asking" -->
## How to ask `context-indexer-create`

It is **not** a slash command — ask in plain language and state explicitly that you want a new Context Indexer Skill for code, documents, notes, or session summaries. Have three things ready:

- **Target directory** where the creator should write the Skill.
- **Material family** (code / documents / notes / session summaries) and the specific framework or document type.
- **Realistic anonymized samples** so the creator can exercise the capabilities it claims.

```text
Create a Context Indexer Skill for code built with the Acme RPC framework.
Put it in ./skills/acme-rpc-indexer. Acme RPC services are declared in
*.acme files and registered in each module's server entry. Use the anonymized
sample module in ./fixtures/acme-sample to check it.
```
<!-- /context:section -->

<!-- context:section id="output" -->
## What it creates

- **`SKILL.md`:** Discoverable name, exact trigger scope, supported inputs, and honest limits.
- **References & templates:** Only where source-specific guidance or reader structure genuinely helps.
- **Scripts:** Only when deterministic helper logic removes repetitive error-prone work (portable relative paths; simple note Indexers need no scripts).

At completion, it reports created files, supported inputs, helper behavior, and remaining limitations.
<!-- /context:section -->

<!-- context:section id="anatomy" -->
## What makes an Indexer effective

Clear source-detection signals, cheap investigation steps, bounded helpers only where they add value, reader-topic suggestions (without hardcoding page counts), and source-grounded writing rules. See concrete code and document patterns in [Writing Indexer Guidance](code-indexers.md).
<!-- /context:section -->

<!-- context:section id="validation" -->
## Three-tier validation before handoff

`context-indexer-create` strictly separates **static checks**, **model output review**, and **real production runs** — never silently installing packages or claiming unrun tests:

| Check | What it verifies |
| --- | --- |
| **Frontmatter & local references** | Complete, self-contained package |
| **Scripts on anonymized fixtures** | Empty input, bounded partial scan, error/recovery paths, scope containment, zero secret/source dumps |
| **Non-happy-path outputs** | Useful output, insufficient-evidence honesty, and revising an existing article |
| **Family edge cases** | E.g., unadopted proposal, deep-read document, or dual-tech module |

Never advertise support for a material family you haven't tested.
<!-- /context:section -->

<!-- context:section id="try" -->
## Smoke-test in a separate workspace

Before sharing your Skill, install it locally ([Choosing, Replacing and Disabling Indexers](providers-and-customization.md)), open a dedicated test workspace, run `/c4a:context`, and inspect the work-start report and generated pages against your fixtures. Only a real Context run proves end-to-end compatibility.
<!-- /context:section -->

<!-- context:section id="install" -->
## Installing and rolling it out

1. Install the portable Skill via your preferred channel and restart/refresh your Agent host.
2. In `/c4a:context`, explicitly name which material should use it (and which built-in Indexer it replaces, if any), confirm which Indexers were selected, and review the resulting pages.

Because workspaces store only approved pages, sources, and scope (not temporary Skill choices), a teammate on another machine can run fresh updates without needing your former Skill.

**Next:** [Writing Indexer Guidance](code-indexers.md) · [Choosing, Replacing and Disabling Indexers](providers-and-customization.md).
<!-- /context:section -->
