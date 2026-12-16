---
title: Custom Output Templates
description: How to accept or tailor the package template before the first build
  — the entry page, the query Skill and directory navigation — and the rules
  every build enforces on templates.
type: Guide
timestamp: 2026-10-28T03:53:56.231Z
---
# Custom Output Templates

<!-- context:section id="goal" -->
Every knowledge package renders from a **package template** in your workspace (default: `src/package-templates/kb/`), which supplies the entry page, query Skill, and Agent instructions while the build injects selected approved pages. The generated default works out of the box; customize it when you need domain terminology, curated entry navigation, routing hints, or additional task-specific Skills:

> Rename the query Skill to `android-query` and group the entry page by module.

```mermaid
flowchart LR
  tpl["src/package-templates/kb/"] --> render["Render with Handlebars"]
  vars["Built-in and custom variables"] --> render
  render --> out["dist/name/"]
  approved["Selected approved pages"] --> out
  out --> check["Path, link and<br/>honesty checks"]
```
<!-- /context:section -->

<!-- context:section id="review" -->
## Accept or edit before the first build

Before your very first build, the Agent asks you to either **accept the default template as-is** or **tailor files under `src/package-templates/`** (by hand or via the Agent). Context records which template files you accepted without judging your wording.
<!-- /context:section -->

<!-- context:section id="layout" -->
## Template layout and required files

```text
src/package-templates/
├── kb/
│   ├── AGENTS.md
│   ├── wikis/
│   │   └── index.md
│   ├── others/
│   │   └── context/
│   │       └── search-guide.md
│   └── skills/
│       └── context-knowledge-query/
│           ├── SKILL.md
│           └── scripts/
│               └── search.mjs
└── llms/
    └── llms.txt
```

**Hard layout rules:**

- Must include at least one `SKILL.md` and `wikis/index.md` (`AGENTS.md` alone is rejected).
- Every rendered Skill sits at `skills/<skill-name>/SKILL.md` with a matching `name` in front matter (Context never derives Skill names from the package name).
- Add a second Skill only when you need capabilities beyond standard knowledge lookup.
<!-- /context:section -->

<!-- context:section id="entry" -->
## Entry page and directory indexes

`wikis/index.md` is the package front door — summarize coverage, audience, and how to query. Every active root (`wikis/`, `guides/`, `rules/`, `feats/`) gets a generated index. By default, small subdirectories fold into their nearest ancestor index, receiving their own `index.md` only when exposing **> 50 entries** to their parent (configurable per package).

Build custom navigation in `wikis/index.md` with Handlebars variables:

```handlebars
{{#each knowledgeGroups}}
## {{title}} ({{count}})
{{#each items}}
- [{{title}}]({{href}})
{{/each}}
{{/each}}
```

| Variable | Provides |
| --- | --- |
| `{{displayName}}`, `{{packageName}}` | Package display name and identifier |
| `{{knowledgeCount}}`, `{{knowledgeTimestamp}}` | Selected page count and latest timestamp |
| `{{knowledgeItems}}` | Flat list of selected page metadata |
| `{{knowledgeGroups}}` | Pages grouped by root and first-level directory |
| `{{knowledgeTreeNodes}}`, `{{knowledgeTree}}` | Nested tree structure or Markdown tree preview |
| `{{wikisRoot}}` … `{{featsRoot}}` | Package-relative root paths for Skill links |

Full helpers, conditionals, and custom variable passing: [Template Variables](../../product/reference/context/template-variables.md).
<!-- /context:section -->

<!-- context:section id="skill" -->
## Customizing search without breaking the shared query Skill

The default `context-knowledge-query` Skill is **managed by Context** and identical across packages so one installation serves all packages — `context build` automatically refreshes older or hand-edited copies of it, so edits inside `context-knowledge-query/` won't persist.

Instead, put all package-specific tuning inside **`others/context/search-guide.md`** (project glossary, synonyms, common questions, preferred entry pages per task), which the Skill reads before searching. If you genuinely need custom query logic, add a separate Skill under its own directory and `name` alongside the shared one.

> **Upgrading from older `skills/knowledge-query/`:** On the next build, Context replaces it with `context-knowledge-query` in the same language, scaffolds `search-guide.md` if missing, and reports the upgrade so you can move any custom hints into `search-guide.md`.
<!-- /context:section -->

<!-- context:section id="rules" -->
## Four rules enforced on every build

1. **No second source of truth:** Template prose stating coverage, scope, gaps, or limits must be backed by approved knowledge, the inventory, or rendered structure data — put facts in approved pages.
2. **No path collisions:** Templates render first and may not collide with any selected page or generated index (rename the template file or exclude the page).
3. **Valid internal links:** Every link in root and child indexes must resolve inside the package.
4. **Fix at the source:** Always edit templates, approved pages, or `src/index.ts` and rebuild — never patch `dist/`.

Automated checks verify structure, not reader usefulness — always inspect built output yourself. Full API: [Package Templates](../../product/reference/context/package-templates.md).
<!-- /context:section -->
