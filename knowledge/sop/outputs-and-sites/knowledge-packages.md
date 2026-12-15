---
title: Knowledge Packages
description: What a Context knowledge package contains, how to choose your
  outputs, what to tell the Agent, and what the build checks before you hand a
  package out.
type: Guide
timestamp: 2026-11-30T05:12:17.324Z
---
# Knowledge Packages

<!-- context:section id="goal" -->
A **knowledge package** is the Agent-facing output of a Context workspace: a self-contained folder under `dist/` that another Agent can install and query. It bundles reader-ready approved pages, a generic query Skill (`context-knowledge-query`), and a build inventory mapping every distributed file back to its workspace source. The same build can also emit a static documentation site and plain-text LLM Docs.

This subsection covers every post-approval output: Knowledge Packages (this page), [Documentation Sites & LLM Docs](documentation-sites.md), [Customizing Pages and Themes](page-and-theme-customization.md), [Multilingual Sites](multilingual-sites.md), and [Custom Output Templates](custom-output-templates.md).

```mermaid
flowchart LR
  approved["Approved knowledge"] --> build["Build"]
  tpl["Package template"] --> build
  build --> kb["Knowledge package<br/>dist/name/"]
  build --> site["Website (optional)"]
  kb --> agent["Installed in<br/>other Agents"]
```
<!-- /context:section -->

<!-- context:section id="choose" -->
## Choosing outputs

You select outputs once in the [work-start report](../planning-and-production/start-reports.md) (later steps reuse your choice):

- [x] **Agent knowledge package** — default for every new workspace
- [x] **Documentation website** — default alongside the package (includes built-in LLM Docs)
- [ ] **Standalone LLM text bundle** — optional plain-text export without a website; see [Documentation Sites — LLM Docs](documentation-sites.md#llm-docs)

You can also stop at approved Markdown with no build at all. Selecting an output grants build permission.

**Change outputs anytime in plain language:**

> Add a documentation website to this knowledge package, and leave out everything under `internal/`.

**Package-only content (hidden from website menus):**

> Put the API field tables in the package only, and link them from the API overview page.

The Agent places those pages under a **hidden group** in `src/knowledge-map.yaml`: they remain in package navigation and LLM Docs while staying out of website menus (still reachable if linked from an entry page, or fully omitted from the site if also excluded from the site package). You never need to hand-edit `src/index.ts`; full options live in [Project API](../../product/reference/context/project-api.md) and [Package Templates](../../product/reference/context/package-templates.md).
<!-- /context:section -->

<!-- context:section id="contents" -->
## What is inside a package

```text
dist/<package-name>/
├── AGENTS.md
├── skills/
│   └── context-knowledge-query/
│       ├── SKILL.md
│       └── scripts/search.mjs
├── others/context/search-guide.md   # package-specific search hints
├── wikis/
│   ├── index.md          # package entry page
│   ├── codeindex/ ...
│   ├── business/ ...
│   └── product/ ...
├── guides/ ...           # architecture, sop, faq, decision, incident
├── rules/ ...            # standards, test
├── feats/ ...
├── others/assets/ ...    # bundled images and resources
└── context-build-inventory.json
```

Because the folder already carries the package name, roots inside stay flat (`wikis/`, `guides/`, `rules/`, `feats/`). Pages route by collection — e.g., `sop` under `guides/sop/`, `codeindex` under `wikis/codeindex/` ([Knowledge Collections](../../product/reference/context/knowledge-collections.md)): `wikis/` holds structured entity/relationship knowledge while `guides/` and `rules/` explain, operationalize, or constrain it.

Every packaged page is cleaned for readers: internal markers are stripped and a human-readable **Sources** section is appended (repo links with pinned file/line ranges; document links with captured attribution), while exact section-level evidence remains in the workspace.
<!-- /context:section -->

<!-- context:section id="rules" -->
## Rules for Agent tools (`rules/`)

Pages in the `standards` and `test` collections ship under `rules/`. Because some AI tools copy `rules/` into their own rule directories and inject them into **every session**, keep rules concise and binding. Reference material (config dictionaries, enum tables, methodologies) belongs in `product`, `architecture`, or under `guides/`.

**Size guardrails (defaults: 16 KB/file, 64 KB total):** Exceeding these limits never blocks a build — instead, the build summary emits a rules report listing oversized files. The Agent reviews them with you, proposes which are true binding rules (marking session-critical ones `alwaysApply: true`) vs. reference docs to redirect under `guides/`, updates `src/index.ts` only after your sign-off, and rebuilds:

```ts
kbPackage({
  name: "team-kb",
  template: "src/package-templates/kb",
  rules: {
    exclude: ["standards/config-keys.md", "standards/metrics/**"], // shipped under guides/standards/
    alwaysApply: ["standards/red-lines.md"],                     // marked alwaysApply: true
    limits: { fileKb: 16, totalKb: 64 },                          // defaults
  },
})
```

Paths accept `*` and `**` globs. You may raise limits when larger rules are deliberate; the build never moves, drops, or fails a rule for size. (A workspace SDK older than the CLI ignores `rules` and prompts an SDK upgrade first.) See [Project API](../../product/reference/context/project-api.md).
<!-- /context:section -->

<!-- context:section id="query" -->
## How Agents query a package

The bundled `context-knowledge-query` Skill is identical across all Context packages, so **one installed copy serves every package** the Agent discovers (the local package, `--root` / `--base` folders, `CONTEXT_KNOWLEDGE_PACKAGES`, or host package-manager records). It reads `others/context/search-guide.md` first, then queries **structure-first**:

1. Start from generated directory indexes in each root.
2. Follow recorded page relationships in `context-build-inventory.json`.
3. Open the most likely pages and cite visible headings and passages.
4. Report a knowledge gap honestly if the package lacks the answer.

When indexes don't narrow scope or a page is large, the bundled `search.mjs` ranks Markdown chunks as leads (page bodies and relationships remain authoritative). If text alone doesn't settle a question, the Skill follows the page's **Sources** links (code at its pinned commit via authorized tools; documents at their current URL) and never claims to have read an unopened source.
<!-- /context:section -->

<!-- context:section id="build" -->
## Building and image bundling

Builds read **only approved knowledge**. A newly generated package template must be accepted or edited before the first build ([Custom Output Templates](custom-output-templates.md)).

Referenced images and assets bundle into `others/assets/` by default: each packaged image is capped at **≤ 1 MiB** and total images at **≤ 40 MiB** (oversized images compress into WebP inside `dist/` only, never touching sources or `knowledge/`). Source audit files and capture reports never ship as reader assets.
<!-- /context:section -->

<!-- context:section id="checks" -->
## Automatic build checks

| Check | What it enforces |
| --- | --- |
| **Template honesty** | Template prose claiming coverage, scope, or gaps must be backed by approved knowledge or package structure data |
| **Index links** | Every generated directory index resolves strictly inside the package |
| **Path collisions** | No template file may overwrite a selected knowledge page |
| **Relationship coverage** | Inventory records whether code-index pages carry fresh relationship data (distinguishing *"none found"* from *"not checked"*) |

When a check fails, the Agent fixes the template, approved knowledge, or package declaration and rebuilds — never hand-patching `dist/`. See [Custom Output Templates](custom-output-templates.md).
<!-- /context:section -->

<!-- context:section id="install" -->
## Using the package

Use a built package directly from `dist/` or copy it anywhere your Agent host reads packages. Setup steps for Claude Code, Codex, and Cursor: [Using a Package in Your Agent](../querying-knowledge/using-packages-in-agents.md).
<!-- /context:section -->
