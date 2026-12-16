---
title: Capturing from Conversations
description: When a question settles something or exposes a gap, keep it — save
  the conversation, a document, code or a merge request as a source and let the
  Agent update the affected pages.
type: Guide
timestamp: 2026-10-19T18:50:25.454Z
---
# Capturing from Conversations

<!-- context:section id="goal" -->
Hard-won answers from Q&A or debugging chats disappear unless captured. Whenever a conversation settles a lasting fact — or exposes missing/stale knowledge — ask the Agent to save it as a source and feed it into a standard reviewed [update](updating-knowledge.md).

```mermaid
flowchart LR
  qa["Q&A or discussion"] --> keep{"Worth keeping?"}
  keep -->|yes| src["Save as a source<br/>summary / document / code / MR"]
  src --> plan["Agent proposes<br/>affected pages"]
  plan --> upd["Update and review"]
  upd --> kb["Approved knowledge"]
```
<!-- /context:section -->

<!-- context:section id="when" -->
## When a question exposes a gap

If [asking a question](../querying-knowledge/asking-questions.md) uncovers missing or stale pages, the Agent proposes a concrete update (affected page/gap, planned edit, sources involved) and waits for your go-ahead before carrying that evidence into the workspace.

The exact same loop works inside team chat via a knowledge Bot — see [Using the Bot in Team Chat](../knowledge-service-agent/using-the-bot-in-team-chat.md#saving-what-you-learned).
<!-- /context:section -->

<!-- context:section id="what" -->
## What you can capture

| What you have | Saved as |
| --- | --- |
| **Conclusions from this chat** | [Conversation summary](../registering-sources/notes.md) (optionally linked to commits or MRs) |
| **Pasted text or excerpt** | [Note](../registering-sources/notes.md) |
| **New document** | [Document directory](../registering-sources/document-directories.md) or [Lark document](../registering-sources/lark-documents.md) source |
| **Code change or merged MR** | Pin update on the registered [code repository](../registering-sources/code-repositories.md) |

```text
That explanation of the retry limits is right. Save this conversation as a
summary linked to the merge request, and update the affected pages.
```
<!-- /context:section -->

<!-- context:section id="how" -->
## Three-step flow

1. **Save cleanly:** conversations are distilled into problem, confirmed decisions, rationale, and open questions — never raw transcripts.
2. **Propose affected pages:** identifies existing pages to revise and asks confirmation before creating any brand-new page.
3. **Update & review:** runs the normal update and presents changed pages for review.

Saving alone starts no workflow, so you can capture now and update later. A summary saved after code was already updated can still revise pages without re-processing the code.
<!-- /context:section -->

<!-- context:section id="boundaries" -->
## Safety boundaries

- **Explicit capture only:** the Agent never scans past chat history on its own.
- **Links are associations, not proof:** linking an MR neither proves it was merged/tested nor approves any upstream code change.
<!-- /context:section -->
