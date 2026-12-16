---
title: Document Directories
description: Add local Markdown files or a documentation folder as a source,
  limit it to the parts readers need, and capture a reproducible snapshot that
  pages cite.
type: Guide
timestamp: 2026-11-25T02:35:51.926Z
---
# Document Directories

<!-- context:section id="goal" -->
Use a **document source** for local Markdown — a single file, selected files, or a documentation folder. Unlike code repositories, document sources are **captured**: Context saves a reproducible snapshot, and approved pages cite that snapshot rather than a moving live folder.

```mermaid
flowchart LR
  reg["Register<br/>folder and chapters"] --> cap["Capture<br/>a snapshot"]
  cap --> write["Plan and write<br/>cite the snapshot"]
```
<!-- /context:section -->

<!-- context:section id="ask" -->
## Ask the Agent

Specify which documents to ingest — not just your current working folder:

```text
Ingest ../docs/user-guide as product documentation. Only the getting-started
and billing chapters.
```

> **Instructions vs. sources:** Run handbooks, task lists, or plans you hand the Agent are treated as task instructions — not sources — unless you explicitly ask to ingest them. If anything is ambiguous, the Agent asks once instead of accidentally capturing your prompt docs.
<!-- /context:section -->

<!-- context:section id="register" -->
## Two snapshot choices to make up front

Registering reads no document bodies yet — it records the folder/files and any chapter filters (e.g., `getting-started` and `billing`), preparing the source for capture.

Decide two snapshot options **before** pages start citing the source (changing either later shifts snapshot paths like a file rename):

| Option | Default | When to change it |
| --- | --- | --- |
| **Keep folder structure** | Flattens to file names only | Turn on when paths matter (e.g., both `guides/` and `reference/` contain `setup.md`); preserves folders alongside linked images and small data files |
| **Structured files as documents** | Plain Markdown only | Add extensions (such as `.json`, `.yaml`) when pages should cite small structured files as text (images remain assets, never text citations) |

If your workspace already has custom source settings, the Agent makes a minimal targeted edit and reports what changed. Full flags: [CLI Commands](../../product/reference/context/cli-commands.md).
<!-- /context:section -->

<!-- context:section id="capture" -->
## Capturing the snapshot

Because capture reads file contents, it requires your authorization in the current conversation:

- Asking to **capture, ingest, or read** the named documents grants permission.
- Merely mentioning them or asking only to **register** them does not — expect a confirmation prompt first.

**Asset gaps don't block capture:** If a linked image is missing, outside the source boundary, collides in name, or exceeds **5 MB**, capture keeps going, leaves the link as written, and reports an asset gap so you can fix the source or accept the gap.

Capture produces an immutable evidence snapshot — it never summarizes, classifies, or approves content, and the Agent never hand-edits snapshots.
<!-- /context:section -->

<!-- context:section id="sites" -->
## Local documentation site folders (MDX / sidebars)

Capture assumes plain Markdown by default. If the directory is actually a documentation site (MDX files, sidebar configs, site config), the Agent informs you and asks before changing its capture mode, preserving route metadata and static component text as evidence.

If a page is only an empty runtime shell that fetches content dynamically, the Agent flags it and asks for the rendered site or underlying data source instead of inventing content.
<!-- /context:section -->

<!-- context:section id="later" -->
## When the documents change

Approved pages keep citing their original snapshot until you ask for an update: the Agent captures the new version and surfaces which pages are affected ([Updating Knowledge](../updates-and-versions/updating-knowledge.md)).

Working with versioned docs published by another team — or a collection about to be archived? See [Published and Archived Collections](versioned-external-content.md).
<!-- /context:section -->
