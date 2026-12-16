---
title: Using a Package in Your Agent
description: Give your Agent a knowledge package to use, know what it does with
  the package when you ask questions, and follow citations back to the sources.
type: Guide
timestamp: 2026-11-07T13:54:53.020Z
---
# Using a Package in Your Agent

<!-- context:section id="goal" -->
A **knowledge package** is a self-contained folder of approved Markdown plus a bundled query Skill. It lets your Agent consume team knowledge **without needing the workspace that built it** — ideal when reading another team's knowledge or working inside a project with no Context workspace of its own.

For package internals and build rules, see [Knowledge Packages](../outputs-and-sites/knowledge-packages.md).
<!-- /context:section -->

<!-- context:section id="share" -->
## Making a package available to your Agent

A package works right where it was built, from a global install, or from any folder your Agent host can read. Pick either setup:

1. **One-off use:** point your Agent directly at the package folder for the current question.
2. **Ongoing use:** install the bundled `context-knowledge-query` Skill into your host's Skills directory so it is available across future tasks.

```text
Use the knowledge package in ./dist/billing-kb to answer questions in this
project. Install its query Skill for this host.
```

Because every Context package ships the exact same `context-knowledge-query` Skill, **one installed copy serves every package** the Agent can discover (the surrounding package, `--root` / `--base` paths, `CONTEXT_KNOWLEDGE_PACKAGES`, or host package-manager records). After that, just ask normally ([Asking Questions](asking-questions.md)) without copying files around.

### Before sharing a package with others

Tailor **`others/context/search-guide.md`** with your domain glossary, synonyms, common questions, and preferred entry pages (or explicitly accept the default template). Leave `context-knowledge-query/` itself unmodified — Context manages it centrally and replaces hand-edited copies on build ([Custom Output Templates](../outputs-and-sites/custom-output-templates.md)).
<!-- /context:section -->

<!-- context:section id="query" -->
## How your Agent navigates a package

The query Skill enforces **navigate first, search second**:

1. Lists discoverable packages and matches your question against each package's index and search guide (unless you named a specific package).
2. Classifies your question (lookup, explanation, procedure, rule, relationship, detail, or coverage), opens the matching directory index, and follows links to target pages.
3. Reads only the needed sections and cites visible page titles and headings (titles/descriptions guide navigation but never prove claims on their own).
4. Falls back to keyword search for exact symbols, error strings, or multi-term queries when indexes don't narrow scope — treating hits strictly as leads to open and verify. If the package lacks evidence, it says so plainly and lists what it checked.
<!-- /context:section -->

<!-- context:section id="sources" -->
## Following citations back to original sources

Every packaged page preserves its **Sources** section. When page prose alone can't settle a detail, the query Skill follows repository links at their recorded commit (via authorized host tools) and document links at the current document. For remote read-only code tracing without local clones, `/c4a:context-inspect-search` can follow citations straight through Source Graph — see [Asking Questions](asking-questions.md) and [Choose how Context reads code](../source-graph/connecting.md#choose-how-context-reads-code).
<!-- /context:section -->
