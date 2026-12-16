---
title: Best Practices
description: A short checklist of habits that make Context knowledge production
  go well, each linked to the guide that explains it, plus how to keep upstream
  documents honest when they lag behind code.
type: Guide
timestamp: 2026-12-16T03:10:47.677Z
---
# Best Practices

<!-- context:section id="goal" -->
Battle-tested habits from teams building large engineering knowledge bases with Context. Every habit comes down to one principle: **course-correct early, while changes are cheap.**

## Checklist
<!-- /context:section -->

<!-- context:section id="start" -->
- **Align before writing:** Share coverage, sources, target modules, and expected shape up front — let the Agent clarify until the work-start report looks right ([Confirming the Work-Start Report](../planning-and-production/start-reports.md)).
- **Screen messy sources first:** Starting from years of wikis or multiple repos? Explore code, cross-check docs, and lock down site structure before registering everything ([Cold-Starting a Knowledge Base](cold-start.md)).
- **Verify outputs before closing:** Check the built package and site at round end; the Agent commits the workspace to Git ([Starting a New Task and Saving Your Work](../workspace-maintenance/preparing.md)).
<!-- /context:section -->

<!-- context:section id="preview" -->
- **Preview early, steer with concrete examples:** Open changed pages as soon as they appear on large runs; show preferred wording, counterexamples, or style directly ([Revising a Page](../review-and-revision/revising-a-page.md)).
<!-- /context:section -->

<!-- context:section id="review" -->
- **Run the 3-question review check:** Does the structure match? Are the facts accurate? Is anything missing from scope — or accidentally included? ([Reading Review Reports](../review-and-revision/reading-review-reports.md))
<!-- /context:section -->

<!-- context:section id="reorganize" -->
- **Reorganize once the base matures:** First-version titles and folders are rarely optimal. Let the Agent propose a cleaner taxonomy from approved pages — restructuring costs far less than reproducing ([Reorganizing at Scale](../review-and-revision/reorganizing-at-scale.md)).
<!-- /context:section -->

<!-- context:section id="batches" -->
- **Stage very large projects:** Plan once, then produce, publish, and commit batch by batch ([Planning Large Projects in Stages](../planning-and-production/planning-large-projects.md)).
<!-- /context:section -->

<!-- context:section id="upstream" -->

## Keeping upstream docs in sync with code

Because Context cross-checks docs against code, finding stale upstream documents is normal. By default, Context fixes local knowledge to match code. To also track and repair the source docs, add this rule to your task or workspace `AGENTS.md`:

```text
When a revision is caused by a document lagging behind code, record it in
update-remote/<date>-<topic>.md with the context, the judgment and a suggested fix.
After the task, work through update-remote: find each upstream document and
revise it, or give a concise suggested fix for the user to decide.
```

See [Writing Back Upstream](../updates-and-versions/writing-back-upstream.md) for the authorized editing workflow.

<!-- /context:section -->
