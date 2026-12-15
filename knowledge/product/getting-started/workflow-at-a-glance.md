---
title: The Workflow at a Glance
description: The five steps of a Context task, the two decisions that are yours,
  and why you can stop and resume at any point.
type: Wiki
timestamp: 2026-12-01T16:20:23.935Z
---
# The Workflow at a Glance

<!-- context:section id="steps" -->
## Five steps, two human decisions

Install Context once per machine ([Installation](installation.md)). After that, every Context task — whether one document folder or several repositories — runs through the same five steps. You steer in plain language; the Agent executes the workflow steps returned by the CLI.

```mermaid
flowchart LR
  s1["1 Initialize"] --> s2["2 Research and plan"]
  s2 -->|"Decision 1: confirm<br/>work-start report"| s3["3 Produce"]
  s3 --> s4["4 Review"]
  s4 -->|revise| s3
  s4 -->|"Decision 2: approve"| s5["5 Build and commit"]
```

| Step | What you do | What happens behind the scenes |
| --- | --- | --- |
| **1. Initialize** | Ask `/c4a:context` to create a workspace in a directory | CLI creates the knowledge workspace and writes Agent instructions to `AGENTS.md` |
| **2. Research & plan** | Describe your knowledge goals, sources, and outputs, and answer clarifying questions | Agent registers sources, investigates them, and delivers a **work-start report** (confirmed scope, planned pages, expected outputs) — **your first decision** |
| **3. Produce** | Wait, or request a local preview anytime | Agent writes pages bound to source evidence and reports progress against total task count |
| **4. Review** | Inspect the review report and approve, reject, or annotate pages — **your second decision** | Approved pages land as durable Markdown under `knowledge/` |
| **5. Build & commit** | Confirm the package and site outputs | Context verifies citations and builds the outputs; the Agent commits the knowledge workspace to Git |

Want concrete prompts for each step? Walk through [Quick Start](quick-start.md).
<!-- /context:section -->

<!-- context:section id="loop" -->
## Stop and resume at any time

Every next step is derived from the **workspace's actual state**, never from chat memory. After each action, the CLI re-observes the workspace and returns the exact step, required reading, and commands. If you close the conversation and invoke `/c4a:context` days later, it picks up precisely where the work left off. See [Workflow Execution](../../architecture/context/workflow-execution.md).
<!-- /context:section -->

<!-- context:section id="durations" -->
## Expected time and token cost

Production is the longest phase, averaging **about one minute per writing task**. You can ask for a browser preview at any point while pages are being drafted. Your highest-leverage input happens at the **work-start report** and the **review report**.

**Ballpark token and dollar cost (from real production runs):**

| Activity | Typical cost / usage |
| --- | --- |
| **Initial build (~200 docs)** | ~600M input tokens (~97% cache hit) + ~6M output tokens; roughly **$1–2 per document** at Opus 5.5 API rates, dropping to **~20%** on a subscription plan (e.g., Claude or GPT Max 20) |
| **Updating a single page** | ~**$0.1–0.2** per update |
| **Answering a question** | ~**$0.2–0.3** on average (see comparison in [Knowledge Evaluation vs LLM-Wiki](../../architecture/benchmark/knowledge-retrieval.md)) |

> **Cost-saving practice:** Run the initial build locally using your subscription quota, push the knowledge workspace to Git, and run incremental additions and updates remotely thereafter.
<!-- /context:section -->

<!-- context:section id="lanes" -->
## Three ways you reuse the same workspace

The five steps above cover initial production. Two more paths build on the exact same workspace:

- **Updates:** Building completes the currently approved state without freezing the workspace. When code or docs change, a new round reopens only affected pages ([Keeping Knowledge Current](../../architecture/knowledge/keeping-knowledge-current.md)).
- **Questions:** `/c4a:context-inspect-search` answers questions from knowledge packages or approved workspace knowledge, tracing every claim back to its sources.

Next: [Installation](installation.md).
<!-- /context:section -->
