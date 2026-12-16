---
title: Using the Bot in Team Chat
description: How a team works with a Context knowledge Bot in chat — what to
  ask, what you see in the thread, answers with sources, saving knowledge, speed
  and boundaries.
type: Guide
timestamp: 2026-12-01T16:20:23.935Z
---
# Using the Bot in Team Chat

<!-- context:section id="goal" -->
A team-chat knowledge Bot runs the exact same Context Skills you use locally — so one Bot answers questions, launches production and updates, and guides teammates through review reports inside the thread. For server setup, see [Building a Knowledge Service](./building-a-knowledge-service.md).
<!-- /context:section -->

<!-- context:section id="asking" -->
## What to ask

Talk to the Bot like a teammate who has read the entire knowledge base:

```text
@Bot What does this knowledge base cover, and where is its website?
@Bot Why does <feature> reject <case>? Show me the code and the document that define it.
@Bot How do I install this knowledge package in my Agent?
```

It searches approved knowledge first and reads original code/documents only when there is a real gap. See [Asking Questions](../querying-knowledge/asking-questions.md) for phrasing tips and [Using a Package in Your Agent](../querying-knowledge/using-packages-in-agents.md) to install the same package locally.
<!-- /context:section -->

<!-- context:section id="messages" -->
## What happens in the thread

- **Three clean message states:** **Start**, a single live-updated **Progress** card (no channel spam), and **Final Result**.
- **Prompts only at real decision gates:** Work-start report, scope selection, or publication — with clickable options, never cryptic review codes ([Confirming the Work-Start Report](../planning-and-production/start-reports.md)).
- **Web review resumes automatically:** Finishing a diff review on the website advances the workflow directly without needing a "done" reply back in chat.
- **Uninterrupted delivery:** Committing and publishing finish end-to-end; the Bot pauses only for a diff review, permission issue, or disagreement.
<!-- /context:section -->

<!-- context:section id="answers" -->
## Verifiable answers & feedback

- **Clickable sources on every answer:** Direct links to knowledge pages, commit-pinned code lines, and original documents (never a vague *"according to the knowledge package"*).
- **Thumbs-up / thumbs-down ratings:** Collected alongside the thread to tune retrieval and prompts over time.
<!-- /context:section -->

<!-- context:section id="capture" -->
## Saving what you learned

When a thread reaches a conclusion worth keeping, turn it straight into knowledge:

```text
@Bot Save the conclusion of this thread as knowledge, and include the document I just shared.
```

The Bot proposes a plan, runs the update, and returns a diff report against the live site — review or request edits, and publishing completes automatically ([Reading Review Reports](../review-and-revision/reading-review-reports.md) · [Capturing from Conversations](../updates-and-versions/capturing-from-conversations.md)).

You can also ask the Bot for a full or partial refresh at any time, or schedule **automated patrols** with clear scope, no-change behavior, and escalation rules ([Scheduled Updates](../updates-and-versions/scheduled-updates.md)).
<!-- /context:section -->

<!-- context:section id="speed" -->
## Keeping answers fast

- **Preinstall the image:** Bake the CLI, workspace, and knowledge packages into the runtime to eliminate cold-start cloning.
- **Knowledge-first + remote code reads:** Read approved knowledge first, fetching commit-pinned code via Source Graph instead of cloning repos in the sandbox ([Knowledge Evaluation vs LLM-Wiki](../../architecture/benchmark/knowledge-retrieval.md)).
- **Latency target:** Under **1 minute** for a straightforward question.
<!-- /context:section -->

<!-- context:section id="boundaries" -->
## Public Bot boundaries

- **Role separation:** Public visitors can only ask questions; production, updates, and publishing are restricted to maintainers by the service layer.
- **Zero credential leakage:** Reads only registered public sources; secrets remain server-side and never enter knowledge, prompts, or replies.
- **Event transport:** Prefer long-connection event subscriptions so no public webhook callback URL is required.
<!-- /context:section -->
