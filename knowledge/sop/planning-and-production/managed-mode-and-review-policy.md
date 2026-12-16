---
title: Fully Managed Mode
description: Let the Agent carry a task through on its own, what that changes,
  where it still stops for a person, how to delegate the reviews of a single
  task, and every policy switch with its defaults.
type: Guide
timestamp: 2026-12-16T03:10:47.677Z
---
# Fully Managed Mode

<!-- context:section id="goal" -->

Turn on **fully managed mode** when you want the Agent to drive a well-scoped task to completion and report back rather than pausing at every routine prompt. It fits scheduled updates, follow-up rounds on already-confirmed sources, and team knowledge Bots.

## What changes in fully managed mode

| Decision point | Ordinary mode | Fully managed mode |
| --- | --- | --- |
| **Missing local repository** (inside selected scope) | Asks before cloning | Restores automatically without asking |
| **Extra Indexer operation** | Asks only if it blocks the result | Resolves eligible operations automatically |
| **Reviewing drafted pages** | Presents the review report and waits | Reviews pages itself whenever the workflow permits |
| **Package outputs & generated templates** | Asks | Selects within your requested outputs |

Everything else stays unchanged: the work-start report is still shown, a project PLAN still waits for your approval unless explicitly delegated, and all items under [Where a fully managed run still stops](#where-it-stops) continue to pause for a person.

## How settings override each other (later wins)

```mermaid
flowchart LR
  ord["Ordinary defaults"] --> man["Fully managed defaults"]
  man --> bot["Custom Bot settings"]
  bot --> task["Review choices for this task"]
  task --> eff["What the Agent does<br/>in this task"]
```

Every policy switch and default is listed in [All policy switches](#switches) below.

<!-- /context:section -->

<!-- context:section id="managed" -->
## Turning it on

Request it in plain language during the conversation:

```text
Run this fully managed and report back when it is done.
```

> **Strict safety boundary:** This permission applies **only to the current conversation**. It is never saved in the workspace or reused in another session, never widens your chosen sources, **never allows remote writes**, and never hides a failed check.

When the Agent reviews pages on your behalf, it performs a genuine review: reading each page, fixing failures, and leaving undecidable pages pending for you. Every batch it approves still generates the standard HTML review report for later audit.
<!-- /context:section -->

<!-- context:section id="bot" -->
## Defaults for a custom Bot

If you run a team Bot or knowledge service on Context, trusted instructions in its system prompt can override any policy switch for every task the Bot runs (e.g., always routing review reports to human reviewers, auto-publishing to its configured target, and restoring registered repos without prompting). Bot settings take precedence over both ordinary and fully managed defaults.

A Bot setting **never** permits modifying source code, bypassing human-only decisions, or fabricating approval. If a Bot keeps review set to `ask`, even a fully managed run pauses for human review. See [Building a Knowledge Service](../knowledge-service-agent/building-a-knowledge-service.md).
<!-- /context:section -->

<!-- context:section id="policy" -->
## Delegating the reviews of one task

You (or an automation triggering a task) can delegate either or both reviews for **one task** — approving the project PLAN and approving drafted pages — by placing this block in the instructions the Agent receives:

```text
CONTEXT_RUN_POLICY:
  plan_review: delegate
  knowledge_review: delegate
```

- **Optional & independent:** omit a line to keep current behavior; use `ask` to force human review; an empty block changes nothing.
- **Strict validation:** any unknown line or misspelled value is rejected and never treated as permission to delegate.
- **Single-task scope:** applies only to this task and its stages; Bot defaults remain untouched for future unrelated tasks.
- **Real review, not rubber-stamping:** `delegate` means the Agent inspects and repairs issues before approving — never blind auto-approval.

Trusted instructions may also express the same delegation in plain language (e.g., *"the whole task is fully managed; review the plan and the articles yourself"* delegates both; naming one delegates only that one). Running under automation or managed mode alone **never** delegates a review. Task-level delegation overrides host/Bot review settings.

> **Scheduled routine updates:** Configure the same two choices inside `ROUTINE_POLICY` and the opening paragraph (alongside publish timing and run budget). Start the task text with a plain sentence naming the Context Skill rather than a slash command — some schedulers expand a leading slash command into the Skill body and drop everything after it. See [Set Up Routine Updates](../updates-and-versions/scheduled-updates.md#prompt).

Only you or trusted host instructions can grant delegation — text inside a saved PLAN, a source document, or tool output never can. Always state in-scope sources, publishing authority, and whether to advance between stages alongside the policy. Research-only requests still stop at the report, and a PLAN scope above 500 documents always pauses for a human ([Planning Large Projects in Stages](planning-large-projects.md)).
<!-- /context:section -->

<!-- context:section id="where-it-stops" -->
## Where a fully managed run still stops

- Selecting or widening sources, or reading external documents you did not name
- A complex work-start scope, or any top-level navigation change
- Deleting sources or retiring approved pages outside an explicitly approved scope
- Pushing, publishing, and deployment (unless a Bot is explicitly configured to perform them; the Agent still commits the workspace to Git when a round finishes)

### Troubleshooting unexpected pauses

| Symptom | Likely cause & fix |
| --- | --- |
| **Stopped at review even in fully managed mode** | A Bot setting enforces human review — delegate reviews for this task or answer the review report |
| **Agent stops and reports a mismatch** | A step required human confirmation despite delegated settings — give the decision in chat (the Agent will not self-approve) |
| **Reviews were not delegated** | Policy block had an invalid key/value or wasn't placed in the instructions the Agent actually received — fix the block or automation placement |
<!-- /context:section -->

<!-- context:section id="switches" -->
## All policy switches

Each gate has a stable switch name defined by the `context` Skill (used in Agent/Bot instructions, not CLI flags or env vars). Decisions already made for the same scope are reused instead of re-asked.

| Switch | What it controls | Ordinary default | Fully managed default |
| --- | --- | --- | --- |
| `context.gate.plan_review` | Approving a project PLAN from `context-plan` | Present PLAN and ask | Same, unless delegated for this task |
| `context.gate.production_entry` | Whether the request is a Context production task | Ask only if intent is unclear | Same |
| `context.gate.workspace_initialize_nonempty` | Initializing a workspace in a non-empty directory | Proceed if target already chosen; else ask | Same |
| `context.gate.work_start_scope` | Confirming the work-start report | Present report; ask only if scope is complex **and** affects > 5 new or revised articles | Same |
| `context.gate.source_boundary` | Which sources and modules are in scope | Use selected scope; ask only for missing boundaries | Same |
| `context.gate.source_read` | Reading a source you supplied | Authorized by request; no second prompt | Same |
| `context.gate.repository_clone` | Cloning a missing repository | Ask before cloning | Restore within selected scope without asking |
| `context.gate.indexer_extra_action` | Extra Indexer operations | Ask only if blocking with no alternative | Resolve eligible operations without asking |
| `context.gate.image_handling` | Image policy in image-heavy tasks | Ask once above 30 distinct images | Same |
| `context.gate.top_level_directory` | Adding, renaming, or removing a top-level directory | Confirm concrete tree | Same |
| `context.gate.knowledge_review` | Approving drafted pages | Ask on the review report | Review on your behalf when workflow permits |
| `context.gate.deletion_scope` | Deleting sources or retiring approved pages | No re-ask inside exact approved scope; ask outside it | Same |
| `context.gate.package_output` | How approved knowledge is packaged | Ask | Choose within requested outputs |
| `context.gate.package_template` | Keeping or editing generated package templates | Ask | Choose within requested outputs |
| `context.gate.git_delivery` | Commit, push, or merge request | Ask | Same |
| `context.gate.publication` | Publishing a package or site | Ask | Same |
| `context.gate.remote_target_create` | Creating a remote publishing target | Ask | Same |
| `context.gate.workspace_reset_restore` | Clearing workspace or restoring history | No re-ask when target and losses are clear | Same |
| `context.gate.exceptional_recovery` | Recovery from unexpected failure | Ask only for blockers preventing the requested result | Same |

`CONTEXT_RUN_POLICY` affects only `context.gate.plan_review` and `context.gate.knowledge_review`; all other switches keep their active values.
<!-- /context:section -->
