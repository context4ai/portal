---
title: External Entrances
description: Declare external knowledge sites and Skills so readers can navigate
  to them, without capturing them as evidence.
type: Guide
timestamp: 2026-10-19T18:48:05.928Z
---
# External Entrances

<!-- context:section id="goal" -->
Sometimes readers need a reliable jump link to material that lives outside your knowledge base — another team's engineering handbook or a Skill published in a separate repo. Declare it in `imports.yaml` as an **external entrance**: Context never downloads, installs, or captures it, but pages and packages can link to it cleanly by ID.

| Goal | Right tool |
| --- | --- |
| **Link readers out to an external site, repo, or Skill** | **External entrance** (`imports.yaml`) |
| **Trace claims to evidence and track upstream changes** | Registered, captured source ([Choosing How to Add Material](source-batches.md)) |
| **Reference docs or Skills in this same repository** | [Linking Existing Docs and Skills](same-repository-docs.md) |
<!-- /context:section -->

<!-- context:section id="declare" -->
## Declare an entrance

Ask the Agent whenever you want a durable link (one-off lookups during Q&A never register entrances automatically):

```text
Add our engineering handbook at https://docs.example.org/engineering/ as an
external entrance called engineering-guide, described as "Engineering conventions".
```

- Every entrance has a **stable ID** and an **HTTP(S) URL without credentials** (never place access tokens in query strings).
- Optional metadata hints: `kind` (e.g., knowledge or Skill), `title`, `description`, `path`, and `version`.
- If the target's identity changes, create a **new ID** instead of reusing the old one.
<!-- /context:section -->

<!-- context:section id="link" -->
## Link to an entrance from any page

Ask the Agent to reference the entrance where readers need it. In Markdown source, links use the entrance ID:

```markdown
See the [Engineering guide](context:import/engineering-guide).
```

At build time, Context resolves the ID to the declared URL **verbatim** — never guessing URLs, appending paths, or rewriting versions. An unknown ID renders as plain text and emits a build warning.

To expose a full directory of all entrances, ask the Agent to add an **entrances page** to the package (and optionally website navigation). Because that page renders declared metadata directly, verify every entrance is appropriate for the target audience before exposing private URLs.
<!-- /context:section -->

<!-- context:section id="evidence" -->
## Entrances are navigation, not evidence

External entrances are **never cited** and never appear in a page's evidence chain. If you ask the Agent to check declared entrances for updates, it uses its own authorized tools to compare live versions against declared metadata — unreachable targets report `"version unknown"` rather than a change, and Context itself never contacts external services.

For how external entrances, registered sources, and hand-collected research originals work together during onboarding, see [Cold-Starting a Knowledge Base](../practices/cold-start.md).
<!-- /context:section -->
