---
title: Building a Knowledge Service
description: How to run Context as a resident knowledge service Agent for a team
  on any Agent runtime — what it is, how the pieces fit, the three flows,
  choosing a runtime and configuring the Bot.
type: Guide
timestamp: 2026-12-16T03:10:47.677Z
---
# Building a Knowledge Service

<!-- context:section id="goal" -->

A **knowledge service Agent** is a resident Agent that runs Context Skills on an existing Agent runtime to answer questions, produce knowledge, and run updates for a whole team — while people still review at key decision gates.

You bring the **runtime, entrances, and session API**; Context brings the **Skills and workflow**. For a small repo-local module, `docs/` is often enough; the same Skills also run in local coding Agents such as Claude Code, Codex or Cursor, and a resident service pays off for knowledge a team shares, where questions need an answer at any time. For day-to-day team usage, see [Using the Bot in Team Chat](./using-the-bot-in-team-chat.md).

<!-- /context:section -->

<!-- context:section id="layers" -->
## Architecture at a glance

```mermaid
flowchart TB
  entry["Entrances<br/>website chat, team chat Bot,<br/>scheduled task, API"] --> service["Service layer<br/>session API"]
  service --> agent["Agent runtime<br/>one isolated sandbox per session"]
  agent --> skills["Context Skills plugin"]
  skills --> base["context CLI, Agent Graph,<br/>Source Graph MCP, Git"]
  base --> out["Knowledge repository,<br/>package, website"]
```

| Layer | Responsibility |
| --- | --- |
| **Entrances** | Website chat, team chat Bot, scheduled tasks, or API calls sending questions, production requests, and patrols |
| **Service layer** | Your session API: auth, rate limiting, sandbox lifecycle, event streaming, web/chat rendering, and user ratings |
| **Agent runtime** | One isolated sandbox per session running the system prompt + your Bot prompt and loading matching Skills |
| **Context Skills plugin** | Executes production, source-grounded Q&A, and same-repo doc maintenance ([Skills](../../product/reference/context/skills.md)) |
| **Foundations** | `context` CLI + Agent Graph, Source Graph MCP (remote commit-pinned reads), and Git |
| **Outputs** | Knowledge repo in Git, knowledge package, and documentation site published together |
<!-- /context:section -->

<!-- context:section id="setup" -->

## Five steps to stand up the service

1. **Pick a runtime** with one isolated sandbox per session ([Choosing a runtime](#choosing-a-runtime)).
2. **Bake Context into the runtime image:** Install the `context` CLI and plugin ([Installation](../../product/getting-started/installation.md)), and **preinstall the knowledge workspace and packages** so sessions don't install and clone each time (cold start dominates first-answer latency).
3. **Wire remote code retrieval** via Source Graph so the Agent reads code by commit without cloning ([Choose how Context reads code](../source-graph/connecting.md#choose-how-context-reads-code)).
4. **Write the Bot prompt** with your review policy and retrieval order ([Configuring the Bot](#configuring-the-bot)).
5. **Connect entrances & permissions** in your service layer: public visitors ask questions; maintainers produce, update, and publish ([Using the Bot in Team Chat](./using-the-bot-in-team-chat.md)).

Smoke-test both paths before launch: ask a known question, and run a small update all the way through review.

<!-- /context:section -->

<!-- context:section id="flows" -->
## The three flows it runs

All three flows use the exact same Context Skills:

- **Production:** Restores workspace/source versions, plans, snapshots sources, writes cited sections, verifies references, presents a diff review report, builds, publishes, and records a version + changelog.
- **Questions:** Searches approved knowledge first (indexes → page bodies → evidence), falling back to commit-pinned originals via Source Graph only on real gaps ([Asking Questions](../querying-knowledge/asking-questions.md)).
- **Updates:** Triggered from chat, a confirmed Q&A gap, or a scheduled patrol; diffs old vs. new versions, revises only affected pages, presents a review report, and reports changed articles + new version ([Updating Knowledge](../updates-and-versions/updating-knowledge.md)).

Human gates stay identical to local work (confirm plan, review diff, approve publish) unless explicitly delegated in the Bot prompt.
<!-- /context:section -->

<!-- context:section id="runtime" -->
## Choosing a runtime

Evaluate hosted runtimes on four criteria:

- **Sandbox cold-start time** — primary driver of first-answer speed.
- **Session length limit** — production sessions run significantly longer than single-turn Q&A.
- **Filesystem persistence** — whether workspaces and installed tools survive across sessions.
- **Egress control** — which Git hosts, doc services, and Source Graph endpoints the sandbox may reach.

Keep your service layer behind a thin generic session interface (`create`, `send`, `stream`, `end`) so swapping runtimes never requires changing Context Skills.
<!-- /context:section -->

<!-- context:section id="configure" -->
## Configuring the Bot

The **Bot prompt** is the Bot's trusted instance configuration:

- **Review policy:** Applies to every task and overrides both default and fully managed rules (e.g., always send diff reports to humans, but publish to the configured target without extra confirmation — see [Fully Managed Mode](../planning-and-production/managed-mode-and-review-policy.md)).
- **Retrieval order & code access:** Choose whether Q&A reads workspace approved knowledge first, a package first, or both, and whether code reads go remote or local ([Asking Questions](../querying-knowledge/asking-questions.md)).
- **Scheduled patrols:** Define dedicated patrol prompts covering scope, no-op handling, and human escalation rules ([Scheduled Updates](../updates-and-versions/scheduled-updates.md)).

> **Mismatch safeguard:** If the workflow hits a required human gate that your Bot prompt tried to skip, the Agent stops and reports the mismatch instead of self-approving.
<!-- /context:section -->
