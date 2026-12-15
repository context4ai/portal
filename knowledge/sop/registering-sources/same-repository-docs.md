---
title: Linking Existing Docs and Skills
description: Let Context link to and cite the documentation and authored Skills
  a project already maintains in the same repository, instead of producing them
  again as knowledge.
type: Guide
timestamp: 2026-10-19T18:48:05.928Z
---
# Linking Existing Docs and Skills

<!-- context:section id="goal" -->
If your project already maintains docs and Agent Skills alongside code (e.g., `docs/` and `.agents/skills/`) in the **same Git repository** as the knowledge workspace, don't duplicate them into knowledge. Register them as **repository content**: the originals stay in place evolving with every PR, while Context links to and cites them directly without copying prose.

```mermaid
flowchart LR
  orig["docs/ and .agents/skills/<br/>maintained with the project"] --> reg["Registered as<br/>repository content"]
  reg --> kn["Knowledge links to<br/>and cites the originals"]
  reg --> pkg["Package entrance page:<br/>README and Skill list"]
```
<!-- /context:section -->

<!-- context:section id="boundaries" -->
## When to pick a different option

| Need | Use instead |
| --- | --- |
| **Another repository or third-party installed Skill** | [External Entrances](external-entrances.md) |
| **Rewriting docs for a different audience** | [Document Directories](document-directories.md) (standard production & review — repository content is never mirrored wholesale) |
<!-- /context:section -->

<!-- context:section id="register" -->
## Registering repository content

Run in your Agent:

```text
/c4a:context-repo-content Register docs/ and .agents/skills as repository content.
```

In Cursor, use `/c4a-context-repo-content`. The `context-repo-content` Skill inspects only tracked READMEs, `docs/`, and authored Skill folders (proposing useful directories rather than every stray Markdown file, and skipping installed third-party Skills).

- Files added later inside a registered folder are picked up automatically without re-registration.
- Registering never starts production, updates knowledge, builds, publishes, or commits.
- The same Skill can also create or edit those project docs in place.
<!-- /context:section -->

<!-- context:section id="cite" -->
## How knowledge uses registered content

- **Links:** Pages link directly to originals; builds rewrite links to the repository's web URL when available (or a plain path otherwise).
- **Evidence:** Pages cite originals just like any other source — recording commit, file path, and line range (uncommitted text is explicitly marked).
- **Supporting context during production:** Document Indexers read registered content as bounded supporting evidence without generating a parallel copy.
<!-- /context:section -->

<!-- context:section id="page" -->
## What appears in packages and sites

The built package does **not** embed copies of the registered docs or Skill scripts. Instead, it can include an **entrance page** (one per group if grouped) containing:

- The group's `README` (with relative links rewritten to the repository's web address)
- A table of registered Skills (names, descriptions, and links to originals)

New workspaces with registered repository content include this entrance page in the package by default. Ask the Agent if you also want it surfaced on the website — and review the README first before exposing it.

> **Local vs. remote readers:** Agents working in the same repository read originals directly; readers installing the package elsewhere see the entrance page links and need repository access to read full files.
<!-- /context:section -->

<!-- context:section id="updates" -->
## When the originals change

Editing original docs or Skills never triggers a knowledge update automatically. When a change may affect pages that link to or cite them, ask `/c4a:context` to check impact — Context compares cited regions of docs and the full directory of each Skill, reopening only affected sections.
<!-- /context:section -->

<!-- context:section id="registry" -->
## Where registration files live

- **`repo-content.yaml`** (workspace root): stores repo-relative registrations, optional groups, and per-entry exclusions.
- **`repo-content/`**: a read-only view of the originals — **always edit the originals, never the view**.

See [The Context Knowledge Workspace](../../product/getting-started/knowledge-workspace.md) for layout details and [Skills](../../product/reference/context/skills.md) for exact Skill boundaries.
<!-- /context:section -->

<!-- context:section id="fix" -->
## Fixing invalid registrations

- If registration metadata is invalid, the Agent reports it during workspace checks and the build halts before overwriting existing outputs — ask the Agent to fix the registration rather than patching the view.
- Repairing the `repo-content/` view is only needed if it is missing or points to the wrong location.

Registering repository content never authorizes installing, executing, or publishing anything.
<!-- /context:section -->
