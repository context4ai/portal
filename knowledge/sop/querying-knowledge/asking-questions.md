---
title: Asking Questions
description: Ask your Agent questions against a knowledge workspace or an
  installed package, phrase them so answers are precise, and get answers that
  cite where each claim comes from.
type: Guide
timestamp: 2026-11-07T13:54:53.020Z
---
# Asking Questions

<!-- context:section id="goal" -->
`/c4a:context-inspect-search` (Cursor: `/c4a-context-inspect-search`) answers questions from approved knowledge first, tracing back to original docs or pinned code **only** when the knowledge leaves a gap that could change the answer. Every answer cites strictly what was actually read.

```mermaid
flowchart LR
  q["Question"] --> k["Search approved knowledge<br/>or a package"]
  k -->|enough| a["Answer with citations"]
  k -->|gap that matters| s["Trace recorded sources<br/>at their pinned versions"]
  s --> a
  a -.->|knowledge missing or stale| u["Suggest an update<br/>starts only if you accept"]
```
<!-- /context:section -->

<!-- context:section id="ask" -->
## Ask in plain language

```text
/c4a:context-inspect-search Why does a refund stay pending after the
provider confirms it? Cite the code.
```

> **100% read-only:** Asking a question never alters sources, approved pages, active tasks, or local checkouts — and never triggers a build.
<!-- /context:section -->

<!-- context:section id="modes" -->
## Three ways to reach the knowledge

| Access path | What you need | Best for |
| --- | --- | --- |
| **Inside a knowledge workspace** | Context installed + workspace folder | Teams producing or maintaining the knowledge |
| **From a knowledge package** | Context installed + built package folder | Consuming knowledge maintained by another team ([Using a Package in Your Agent](using-packages-in-agents.md)) |
| **Through Source Graph MCP** | Only an MCP connection + retrieval prompt | Zero-install Q&A over a team's knowledge & code ([Querying Through MCP in Your Agent](querying-via-mcp.md)) |

The first two use the Context query Skill (structured navigation, evidence-chain tracing, and gap/update suggestions). With raw MCP, your retrieval prompt enforces the same *knowledge-first, code-on-demand, always-cite* priority without Skill-guided navigation or update proposals.

When the query Skill is installed, your host or Bot can configure which sources are checked first and whether cited code is read remotely (e.g., Source Graph) or from local checkouts ([Building a Knowledge Service](../knowledge-service-agent/building-a-knowledge-service.md#configuring-the-bot) · [Choose how Context reads code](../source-graph/connecting.md#choose-how-context-reads-code)).
<!-- /context:section -->

<!-- context:section id="good-questions" -->
## Four tips for sharper answers

- **Be specific:** name the exact behavior, error string, or rule rather than a broad topic.
- **Scope the module or task:** *"In the refunds module…"* or *"I'm adding a retry to…"* cuts search noise dramatically.
- **Ask for citations** when acting on the answer (*"cite the code"* or *"link the page"*).
- **Follow up on gaps:** if knowledge doesn't cover a detail, ask the Agent to inspect cited sources or suggest an update.

```text
/c4a:context-inspect-search In billing-service's invoicing module, what
happens when a tax lookup times out during invoice creation? Cite the code
and the relevant knowledge pages.
```
<!-- /context:section -->

<!-- context:section id="search" -->
## How search works behind the scenes

- Searches approved pages using business terms, code symbols, and synonyms — choosing articles by actual match rather than filename, and reading sections together with their conditions.
- Broadens terms on zero hits and narrows on too many hits (a miss alone never proves absence).
- Falls back to recorded sources **at the exact pinned version the knowledge cites** (not whatever happens to be on `main`) only when a genuine gap could alter the answer. One unreadable source affects only claims depending on it.
- Stops early without fetching code once approved knowledge already settles the question.
<!-- /context:section -->

<!-- context:section id="answer" -->
## What a good answer contains

Answers put the **direct conclusion first** alongside qualifying conditions, adding mechanism explanations and short verification excerpts for complex questions — keeping implementation, contracts, tests, runtime observations, and inferences clearly distinct.

Citations link to exact inspected artifacts (pinned source files, site articles, original documents) — or provide verifiable paths, symbols, and short excerpts when no URL exists. *(A site URL reflects workspace links and does not prove that version is already deployed.)*
<!-- /context:section -->

<!-- context:section id="gaps" -->
## Turning missing knowledge into an update

Gaps are always scoped to what was inspected. When evidence shows missing or stale knowledge, the Agent can propose a targeted update (affected page/gap, proposed change, sources involved) — nothing runs until you accept. See [Capturing from Conversations](../updates-and-versions/capturing-from-conversations.md).
<!-- /context:section -->
