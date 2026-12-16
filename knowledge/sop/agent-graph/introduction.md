---
title: What Is Agent Graph
description: Why Agent Graph exists and what it is for — stable Agent workflows
  with the knowledge each step needs and consistent results, made observable and
  testable — plus how Context uses it, when to adopt it and where to start.
type: Guide
timestamp: 2026-10-14T00:29:03.049Z
---
# What Is Agent Graph

<!-- context:section id="purpose" -->
**Agent Graph keeps Agents on stable, repeatable workflows.** Each step receives only the instructions and files it actually needs, so re-running or resuming a task reaches a consistent outcome instead of drifting with conversation history — while making every step **observable and deterministically testable**.
<!-- /context:section -->

<!-- context:section id="what" -->
## What it is

Agent Graph is a **work-contract layer for Agent Skills** shipped as `@c4a/agent-graph` (specs, Node.js SDK, `agent-graph` CLI; [github.com/context4ai/agent-graph](https://github.com/context4ai/agent-graph)). You model legal steps as a small Graph; at runtime Agent Graph reads external **Facts** and tells the Agent what to do next, which files to read, and what proves completion.

> It coordinates **work**, not Agents — it never calls an LLM, manages Agent identities, or schedules workers. Your existing Agent host executes every step.
<!-- /context:section -->

<!-- context:section id="problem" -->
## Why long monolithic Skills break down

In long tasks, the hard part isn't Agent intelligence — it's knowing which rule applies **right now**, which next action is legal, what proves it finished, and where to resume after a crash. Stuffing every rule into one giant `SKILL.md` forces the model to guess state from chat history and makes routing impossible to unit-test without calling a model.

> Context should be discovered, not accumulated. The plan is explicit; the path is selected from current reality.
<!-- /context:section -->

<!-- context:section id="example" -->
## A 30-second example

```mermaid
flowchart LR
  write["Write draft"] -->|"completed"| check["Check draft"]
  check -->|"completed"| done(["Done"])
```

If observed facts are `draft.saved = true` and `review.passed = false`, Agent Graph selects **Check draft** as the current **Route** — zero guessing from chat history. Once `review.passed` turns `true`, the next evaluation hits **Done**. Four primitives power everything: **Graph** (legal transitions), **Facts** (current ground truth), **Route** (next legal step), and **Action** (how to execute it) — extended in real workflows with required resources, human **Gates**, explicit **Outcomes**, and recovery paths.
<!-- /context:section -->

<!-- context:section id="benefits" -->
## What you get

| Goal | How Agent Graph delivers it |
| --- | --- |
| **Consistent results** | Same Facts always select the same Route — retries and new sessions behave identically |
| **Just-in-time context** | Procedures, schemas, and manuals stay separate files loaded only for the active Route |
| **Crash-safe resumption** | External Facts + explicit Outcomes reconstruct position (optional Run adds events & checkpoints) |
| **Observability** | Routes, events, and diagnostics show *which* step ran, *why*, and *what* returned |
| **Model-free testing** | Validate schemas, cycles, resource boundaries, and expected Routes deterministically in CI |

Agent Graph never rewrites its own plan — runtime Outcomes steer recovery, while logs and tests help *people* refine the Graph over time.
<!-- /context:section -->

<!-- context:section id="context" -->
## Production proof: Context itself

Context runs its entire knowledge lifecycle on Agent Graph behind a single thin Skill entry. Each evaluation serves only the procedures needed for that Route, requires read receipts, and uses revision-bound commands to reject stale writes ([Agent Graph in Context](../../architecture/agent-graph/agent-graph-in-context.md)).
<!-- /context:section -->

<!-- context:section id="when" -->
## When to adopt it (and when not to)

Keep short single-session tasks in a plain `SKILL.md`. Adopt Agent Graph when your host can supply trustworthy external **Facts** and you need verifiable completion, cross-session recovery, testable routing, or explicit human **Gates**.

Installing the CLI alone does nothing — an integration combines a **Provider** (work contract), a **Skill** (discovery entry), and a **Host** (supplies Facts, enforces Gates, records Outcomes).
<!-- /context:section -->

<!-- context:section id="start" -->
## Where to start

| Your starting point | Go here |
| --- | --- |
| Existing Skill has grown huge, loses place across sessions, or encodes Gates in prose | [Migration](../../product/reference/agent-graph/migration.md) |
| Designing a new workflow from scratch | [Quick Start](getting-started.md) → [Authoring Graphs](authoring-graphs.md) |
| Embedding Agent Graph inside your own Agent platform/CLI | [Skills and Providers](../../architecture/agent-graph/skills-and-providers.md) · [CLI and SDK](../../product/reference/agent-graph/cli-and-sdk.md) |
| Just using an already-integrated capability like Context | Invoke its Skill normally — no Agent Graph setup needed |

**Architecture deep dive:** [Graph Engineering Principles](../../architecture/agent-graph/why-graph-engineering.md) · [Core Model](../../architecture/agent-graph/core-model.md) · [Runs and Recovery](../../architecture/agent-graph/runs-and-recovery.md).
<!-- /context:section -->
