---
title: Choosing How to Add Material
description: Which way to add each kind of material — code, document folders,
  Lark documents, notes, conversation summaries, same-repository docs and
  Skills, or external entrances — and how to add many sources in one request.
type: Guide
timestamp: 2026-10-23T04:46:46.644Z
---
# Choosing How to Add Material

<!-- context:section id="goal" -->
Before the Agent can write anything, it must know which material it is authorized to read and cite. **Adding a source records what is in scope** — it does not decide what pages to write (that comes next in the [work-start report](../planning-and-production/start-reports.md)).

> **Large scope?** Adding many sources differs from producing a huge site in one shot. Whenever work spans **more than 30 documents** or substantive investigation of **two or more repositories**, the Agent plans it in stages first ([Planning Large Projects in Stages](../planning-and-production/planning-large-projects.md)).
<!-- /context:section -->

<!-- context:section id="material-kinds" -->
## Pick the right source type

| Your material | How Context handles it | Guide |
| --- | --- | --- |
| **Code repository or monorepo packages** | Pinned to a specific commit read by the Agent | [Code Repositories](code-repositories.md) |
| **Local Markdown files or doc folder** | Captured as a reproducible snapshot that pages cite | [Document Directories](document-directories.md) |
| **Versioned external docs or soon-to-be-archived collections** | Installed per exact release version to follow, or absorbed once and frozen | [Published and Archived Collections](versioned-external-content.md) |
| **Lark documents & Wiki pages** | Captured together with images, sheets, attachments, and embedded resources | [Lark Documents](lark-documents.md) |
| **Excerpts, decisions, observations you already hold** | Saved directly as a citable note | [Notes and Conversation Summaries](notes.md) |
| **Conclusions from an Agent conversation** | Saved as a bounded conversation summary | [Notes and Conversation Summaries](notes.md) |
| **Docs & Skills in the same repository as the workspace** | Linked and cited in place — never copied or regenerated | [Linking Existing Docs and Skills](same-repository-docs.md) |
| **External sites, Skills, repos, or packages to link out to** | Declared as an outbound entrance — never captured as evidence | [External Entrances](external-entrances.md) |

Not sure which fits? Describe the material and what readers need from it — the Agent proposes the right type and asks before widening scope.
<!-- /context:section -->

<!-- context:section id="checkpoint" -->
## Add multiple sources in one request

You don't need to register sources one by one. List them all together:

```text
Add ../billing-service as code, ../docs/user-guide.md as product documentation,
and this Wiki page: https://example.larkoffice.com/wiki/example-token
```

The Agent registers them as a single batch so they never collide. Long registrations checkpoint progress continuously: if interrupted, simply ask the Agent to continue — it re-verifies each source against current registrations rather than blindly trusting pre-interruption logs. Multiple packages from the same monorepo can be listed together; each becomes its own source registered by its repository-relative directory ([Code Repositories](code-repositories.md#how-a-package-is-registered)). Underlying flags: [CLI Commands](../../product/reference/context/cli-commands.md).
<!-- /context:section -->

<!-- context:section id="failure" -->
## Handling errors and interruptions

- **Partial failure preserves progress:** Every source registered before the failing entry stays registered. The Agent reports what succeeded and what failed so you fix only the failed item and continue.
- **Pre-validation rejects bad fields up front:** Before registering anything, the whole batch is validated. If any entry uses a field invalid for its source type, nothing is written and the error lists the allowed fields so the Agent can fix and resubmit cleanly.
- **One registration at a time:** Wait for an active registration to finish before starting another. If a hard stop leaves the workspace locked, ask the Agent to recover it before resuming.
<!-- /context:section -->
