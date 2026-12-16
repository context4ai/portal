---
title: Operations Runbooks as Knowledge
description: How to turn operations runbooks into knowledge articles, use them
  through an Agent conversation, keep credentials out, and keep the runbooks
  current.
type: Guide
timestamp: 2026-10-19T18:48:05.928Z
---
# Operations Runbooks as Knowledge

<!-- context:section id="goal" -->
Turn operational procedures — deployments, cache rotations, service health checks — into Context articles that work for **both humans and Agents**. Teammates read them on the site, and a knowledge service Agent reads the same runbook, runs the commands in its runtime, and reports back in chat:

```text
Follow our "restart a stuck consumer" runbook for the payments cluster and tell me what you find before changing anything.
```

See [Building a Knowledge Service](./building-a-knowledge-service.md) for setting up the service Agent.
<!-- /context:section -->

<!-- context:section id="capture" -->
## Capturing runbooks from wherever they live

| Where the procedure lives today | How to add it |
| --- | --- |
| **Tribal knowledge or chat threads** | Save as a **note** (original text, verbatim excerpts, or labeled summary); proposals stay labeled as proposals ([Notes and Conversation Summaries](../registering-sources/notes.md)) |
| **Docs or Skills beside the code** (`docs/`, `.agents/skills/`) | Link as **same-repository content** so Context references them as they evolve with code ([Linking Existing Docs and Skills](../registering-sources/same-repository-docs.md)) |
| **Document directories or Lark** | Add as a **document source** ([Document Directories](../registering-sources/document-directories.md) · [Lark Documents](../registering-sources/lark-documents.md)) |

```text
Add our on-call runbooks under docs/runbooks as repository content, and save the steps from this thread as a note for the cache-flush procedure.
```

**Make runbooks Agent-ready:** Include exact commands, expected output, pass/fail signals, and explicit stop-and-ask gates. If an external Skill already owns the commands, link it as an [External Entrance](../registering-sources/external-entrances.md) instead of duplicating steps (remember entrances are navigation only — traceable facts still need a real source).
<!-- /context:section -->

<!-- context:section id="secrets" -->
## Name environment variables, never values

Configure required secrets as environment variables inside the Agent runtime. Runbook articles must name **only the variable names**, never their values — keeping credentials strictly server-side so packages and sites stay safe to publish.
<!-- /context:section -->

<!-- context:section id="maintain" -->
## Keeping runbooks current

- **Procedure changed:** Update its source and run an update so the Agent revises affected articles.
- **Source is right, article misleads:** Fix that single article via [Revising a Page](../review-and-revision/revising-a-page.md).
- **Article outpaced the original doc:** Sync fixes back with [Writing Back Upstream](../updates-and-versions/writing-back-upstream.md).
<!-- /context:section -->
