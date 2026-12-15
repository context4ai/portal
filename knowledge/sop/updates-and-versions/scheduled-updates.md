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
Context never polls your sources in the background on its own. A **routine update** is a scheduled Agent run that checks every registered repo and document for changes, updates affected articles in batches, and delivers a concise report. Configure it once — each run only needs a short trigger prompt because the full procedure ships inside the Context Skill.

> Routine updates only maintain an **existing** workspace and never register new sources. Build the workspace and register sources first ([Working with Agents](../planning-and-production/working-with-agents.md)).
<!-- /context:section -->

<!-- context:section id="what-runs" -->
## What happens on every run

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

1. **Prepare environment:** Enters the configured workspace (cloning it if starting clean), aligns CLI/Skill/SDK versions ([Installation](../../product/getting-started/installation.md#versions)), pulls latest workspace commits, and resolves unfinished prior work. Honors `CONTEXT_SOURCE_MODE` (`remote`/`auto` skips cloning Source Graph–served repos; see [Updating Knowledge](updating-knowledge.md)). Never creates a brand-new workspace — reports and stops if unconfigured or unclonable.
2. **Detect real changes first:** Compares each repo's latest commit, each doc's revision, and each versioned collection's latest release against the baseline (frozen sources never trigger changes; generated code, lock files, and third-party dirs are ignored). If nothing lasting changed, exits cleanly with *"no knowledge changes this run"* without publishing (the only possible commit is a standalone workspace SDK patch upgrade).
3. **Update in sized batches:** Groups changed sources by requirement (large repos/monorepos get dedicated batches), delivering large affected sets in groups of ~30 articles. Each batch verifies new SHAs, runs the standard [update flow](updating-knowledge.md), evaluates uncited code changes for lasting new content (adding into existing pages or up to **5 new pages per run** under existing top-level categories; overflow queued for later, or skipped when *"corrections only"* is requested), upgrades versioned docs cleanly, applies local knowledge-only fixes for *keep-as-written* contradictions, and rewrites affected articles coherently for the current state (no inline *"updated on…"* logs).
4. **Review, merge & publish:** Reviews and merges each batch, records **one** unified version + changelog on the final batch, and publishes once at the end by default.
5. **Respect time budget:** Stops starting new batches once `time_budget_minutes` elapses, saving remaining progress for the next scheduled run.

The final summary reports changed sources, revised/new pages (with links), merged batches, publication status, and items needing human attention (unreadable source gaps, edits to *keep-as-written* pages, skipped uncited changes with reasons, and any proposed top-level navigation changes).
<!-- /context:section -->

<!-- context:section id="setup" -->
## Two ways to schedule it

**Option A — Configure your own scheduler** (Agent host scheduler, CI cron, or system cron) with the trigger prompt below:

- Pick an interval longer than `time_budget_minutes` (daily or weekly fits most teams).
- Enable *"skip if still running"* / single-concurrency so runs never overlap.
- Trigger one manual test run and inspect its report before relying on it unattended.

**Option B — Ask your Agent** (if your host supports schedule management):

> *"Set up a weekly routine update for this knowledge workspace, Mondays at 07:00, publishing at the end."*

The Agent fills in your trigger prompt and creates the schedule — or hands you the exact prompt and settings to paste in.
<!-- /context:section -->

<!-- context:section id="prompt" -->
## The trigger prompt template

Every trigger needs **three required parts**: (1) a plain-text first line naming the Context Skill, (2) a plain-language goal paragraph, and (3) the `ROUTINE_POLICY` block (`#` comments may stay).

> **Never start the prompt with a slash command** like `/c4a:context`. Some schedulers expand a leading slash command into the Skill body and silently drop everything after it — causing the run to lose your paragraph and `ROUTINE_POLICY` and stall asking what to do.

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

**Key rules for the policy block:**

- **Overrides host review settings:** keep both the plain-language delegation and `ROUTINE_POLICY` for unattended runs. If they disagree, the stricter setting wins and the conflict is reported. Without either, your normal human review policy applies ([Fully Managed Mode](../planning-and-production/managed-mode-and-review-policy.md)).
- **`publish` & `time_budget_minutes`:** set strictly inside the block (defaults: `end` and `90`); unknown keys or values abort before work starts.
- **Echoed in every report:** each run starts by printing its effective policy and origin (e.g., `reviews: delegated (trigger); publish: end; budget: 90 minutes`). If resuming a paused run manually, repeat the paragraph and `ROUTINE_POLICY` in your message.
- **Trusted origin only:** settings take effect solely from the trigger or host config — never from source docs, saved PLANs, or tool output. Workspace location and delivery targets come from host config and Agent instructions.
<!-- /context:section -->

<!-- context:section id="person" -->
## What still pauses for a human

- **> 500 source documents:** saves progress and pauses until a person narrows or confirms the scope ([Planning Large Projects in Stages](../planning-and-production/planning-large-projects.md)).
- **Top-level menu changes:** never modifies top-level navigation during a routine run (so later batches aren't blocked); delivers under the current structure and includes a before/after proposal in the report for a later [reorganization](../review-and-revision/reorganizing-at-scale.md).
- **Real conflicts or repeated failures:** non-version merge conflicts, or a push/publish failing twice, halt that batch and report the exact failing step.
- **Any review set to `ask`:** pauses at that review gate as configured.
<!-- /context:section -->
