---
title: Set Up Routine Updates
description: Schedule a recurring Agent run that keeps a knowledge workspace
  current — what each run does, how to set it up yourself or through your Agent,
  and a prompt template.
type: Guide
timestamp: 2026-11-30T05:12:17.324Z
---
# Set Up Routine Updates

<!-- context:section id="goal" -->
Context never checks your sources on its own. A **routine update** is a scheduled Agent run that does it for you: it looks for changes in every registered repository and document, updates the articles that depend on them, and tells you what happened. You set it up once; each run then needs only a short trigger prompt, because the procedure itself is part of the Context Skill.

Routine updates keep an existing knowledge workspace current. They never add sources, so build the workspace and register its sources first — see [Working with Agents](../planning-and-production/working-with-agents.md).
<!-- /context:section -->

<!-- context:section id="what-runs" -->

## What each run does

```mermaid
flowchart LR
  timer["Schedule"] --> prep["Get ready<br/>versions, unfinished work"]
  prep --> check["Check sources<br/>for changes"]
  check -->|nothing changed| none["No knowledge<br/>changes this run"]
  check -->|changes| batch["Update in batches<br/>review, merge"]
  batch --> pub["Publish once"]
  pub --> result["Result"]
  none --> result
```

1. **Gets ready.** Enters the knowledge workspace that your Agent host's configuration names, cloning it first when the run starts in an empty environment, then brings the CLI and Context versions up to date (see [Installation](../../product/getting-started/installation.md#versions)), updates the workspace and finishes anything an earlier run left unfinished. Repositories are read as your host's `CONTEXT_SOURCE_MODE` sets: with `remote` or `auto`, a repository Source Graph serves needs no clone (see [Updating Knowledge](updating-knowledge.md)); any other missing registered repository is cloned. A routine run never creates a new workspace: when none is configured or it cannot be cloned, the run reports that and stops.
2. **Checks for changes first.** Compares each registered repository's latest commit and each document's current revision with what the knowledge was last built from. A document source that follows a published version is compared by its latest available version, and a frozen source never counts as changed. Changes in files and documents your articles cite lead to revisions; generated code, lock files and third-party directories do not count. When nothing changed, or the only changes are in uncited files that hold no lasting knowledge, the run replies "no knowledge changes this run" and stops without publishing anything; the only commit it may make then is a workspace SDK upgrade, delivered on its own.
3. **Updates in batches.** The changed sources are sized first and grouped by requirement, a large repository or monorepo in a batch of its own; batches run one at a time, and a batch with many affected articles is delivered in groups of about 30. Each batch moves only its own sources to their new commits — a new commit is checked before it is registered — and is the ordinary [update flow](updating-knowledge.md). Changed code that no article cites is assessed too: what readers still need after this release, such as a new module, public API, configuration or workflow change, goes into an existing article or becomes a new page under the existing top-level menu, at most five new pages per run; the rest goes into the plan for a later run. When the trigger or the workspace asks for corrections only, no new pages are written and the left-out additions are listed in the result. A newer published version is installed beside the old one and the source is moved to it before the pages are revised. For pages you keep as written, a passage that contradicts the changed code is revised in the knowledge base only and listed in the result, and a contradiction you already chose to keep is not raised again unless its code changed. Other affected articles are revised to describe the current state as one coherent text — no "updated on…" notes or change history in the article; that belongs in the changelog.
4. **Reviews, merges, publishes.** Each batch is reviewed and merged; the run records one new version and changelog entry, with the last batch, covering every batch. Publishing happens once at the end by default.
5. **Stops on time.** When the time budget is used up, no new batch starts; the remaining work is saved and the next run continues from there.

The result lists which sources changed and which articles were revised, the merged batches, whether and where it was published, the new pages with links, and anything that needs you: sources that could not be read (reported as gaps, never a reason to remove a page), revisions made to pages kept as written, uncited changes it assessed but did not write up, each with a one-line reason or carried into the plan, and proposed changes to the top-level menu.

<!-- /context:section -->

<!-- context:section id="setup" -->
## Set it up

There are two ways; the trigger prompt is the same.

**Yourself.** Use whatever already starts your Agent on a schedule — a scheduled-task feature of your Agent host, a CI schedule, or cron — and give it the trigger prompt below. Then:

- choose an interval longer than the run's time budget; daily or weekly is usually right;
- turn on the scheduler's "skip if still running" or one-at-a-time option, because the time budget alone does not stop two runs from overlapping;
- start it once by hand and read the result before relying on it.

**Through your Agent.** If your Agent can manage schedules in its host, ask it, for example: *"Set up a weekly routine update for this knowledge workspace, Mondays at 07:00, publishing at the end."* The Agent fills in the trigger prompt with your choices and creates the schedule; where it cannot create one, it gives you the prompt and the settings to enter yourself.
<!-- /context:section -->

<!-- context:section id="prompt" -->

## The trigger prompt

The trigger has three required parts: a first line in plain text that asks for a routine update with the Context Skill, a paragraph in plain language, and the `ROUTINE_POLICY` block. Lines starting with `#` explain the template and can stay.

Do not start the content with a slash command such as `/c4a:context`. Some schedulers expand a leading slash command into the Skill's text and drop everything after it, so the run never sees the paragraph or the block: it treats the task as a plain request to start Context and stops to ask what to do.

```text
Routine update: use the `c4a:context` Skill and follow its routine update procedure.
# required paragraph: which knowledge base, what the run should achieve, that the whole run is managed and reviewed by the Agent, and any team guidance
This is the routine update of the Billing knowledge base. Refresh it from the latest registered code and documents and revise the affected articles so they describe the current state, and write lasting new content as new pages under the existing top-level categories. The whole run is fully managed: review the plan and the articles yourself, fix problems before approving, and continue without waiting for a person. Write for the platform team and keep API names in English.
# optional: registered sources only; delete for all sources
Scope: repository web-app; document "Billing rules"
# required settings: override your Agent host's review settings and set publishing and the time budget
ROUTINE_POLICY:
  # delegate = the Agent approves its batch plan; ask = waits for you
  plan_review: delegate
  # delegate = the Agent reviews and approves articles; ask = waits for you
  knowledge_review: delegate
  # end = once at the end; each-batch = after every batch; none = merge only
  publish: end
  # no new batch after this; keep it shorter than the interval
  time_budget_minutes: 90
```

- The first line names the Skill and asks for the routine update, so the Agent loads the procedure while the rest of the content stays visible as task instructions.
- The paragraph names the knowledge base and what the run should achieve, so the Agent can confirm it is in the right workspace and knows what matters; team guidance goes there too, but cannot relax review or add sources. Saying that the whole run is managed and reviewed by the Agent delegates both reviews, the same as the two `delegate` lines.
- The block's review lines take precedence over review settings in your Agent host's configuration. Keep both for an unattended schedule; if the paragraph and the block disagree, the stricter setting applies and the run reports the conflict. Without either, the run uses your usual review setting and waits at review. What delegated review does and does not allow is described in [Fully Managed Mode](../planning-and-production/managed-mode-and-review-policy.md).
- `publish` and `time_budget_minutes` are set only in the block; they default to `end` and 90. An unknown setting or value is rejected and reported before any work starts.
- Each run first states its effective settings and where each came from, for example "reviews: delegated (trigger); publish: end; budget: 90 minutes", and repeats them in each report. Check that line first. If you resume a paused run by hand, repeat the paragraph's requirement and the block in your message instead of referring to the original trigger.
- The settings take effect only from the trigger or your Agent host's own configuration; text in a source, a saved plan or a tool's output cannot grant them. Leave out everything else: the workspace location, the delivery configuration and the steps above come from the host's configuration and the Agent's instructions.

<!-- /context:section -->

<!-- context:section id="person" -->
## What still comes to you

- **A very large scope.** Above 500 source documents the run saves its progress and stops until you narrow or confirm the scope; see [Planning Large Projects in Stages](../planning-and-production/planning-large-projects.md).
- **Top-level menu changes.** A routine run never adds, removes, renames or repurposes a top-level menu section, because a batch waiting for you would hold up every later batch. It delivers within the current structure and puts the proposal — the structure before and after, and why — in the result. Ask for it afterwards as an ordinary [reorganization](../review-and-revision/reorganizing-at-scale.md).
- **Real conflicts and repeated failures.** A merge conflict outside the version files, or a push or publish that fails twice, stops that batch and is reported with the exact step.
- **Reviews you kept.** With a review set to `ask`, the run waits at that review.
<!-- /context:section -->
