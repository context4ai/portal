---
title: Customizing Pages and Themes
description: For site authors — how to replace homepage sections, add a logo or
  chat widget, publish custom pages, change site colors, and how light and dark
  mode behave.
type: Guide
timestamp: 2026-11-30T05:12:17.324Z
---
# Customizing Pages and Themes

<!-- context:section id="goal" -->
A Context site works out of the box with zero frontend code, yet lets site authors tailor presentation cleanly: swap homepage sections, add a brand logo, float a chat widget across every page, publish website-only custom pages, and customize light/dark palettes. Everything lives inside your workspace (`src/site/` for Vue/CSS/Markdown, `src/site/theme.json` for colors) and applies automatically on every build — approved knowledge and `dist/` are never hand-edited.

You can edit files directly or ask the Agent:

> Add our logo to the top bar and a support page linked from the sidebar.

```mermaid
flowchart LR
  ext["src/site/<br/>components, pages, CSS"] --> build["Build"]
  theme["src/site/theme.json"] --> build
  cfg["Site extensions<br/>in the package declaration"] --> build
  build --> site["Website"]
```
<!-- /context:section -->

<!-- context:section id="extensions" -->
## Declaring extensions

```ts
site: {
  title: "Engineering handbook",
  extensions: {
    root: "src/site",
    slots: {
      banner: "components/Banner.vue",
      floating: "components/Chat.vue",
    },
    pages: { support: "pages/support.md" },
  },
}
```

Paths resolve relative to `root`, which may contain Vue components, CSS, Markdown, and imported assets (use relative imports inside `root`, and declare external npm dependencies in the workspace's `package.json`).

> **Strict copy & security rules:** Hidden files, `node_modules`, and `dist` are excluded (not copied); **a symbolic link fails the build** (rejected). Never put credentials or private config in frontend files. All site options: [Project API](../../product/reference/context/project-api.md).
<!-- /context:section -->

<!-- context:section id="slots" -->
## Homepage and global slots

| Slot | Default | Customization |
| --- | --- | --- |
| `banner` | Homepage hero & actions | Replace with a Vue component |
| `knowledge` | Knowledge-map card grid | Replace with a Vue component |
| `resources` | Resource card grid | Replace with a Vue component |
| `footer` | Homepage footer | Replace with a Vue component |
| `floating` | Empty | Client-only component fixed bottom-right on every page |
| `brand` | Site title text | Component at the start of the top bar (e.g., a logo) |

Omit a slot to keep its default, or set it to `false` to hide it. Components replace only their own slot — never global navigation, the language switcher, or article provenance. Components can import scoped CSS and call VitePress `useData()` / `useRoute()`.

**Preventing first-paint language flash:** Render each language block with `data-context-locales="<tag>"` so the site stylesheet hides non-active languages before JS mounts; read `useData().lang` after mount ([Multilingual Sites](multilingual-sites.md)).
<!-- /context:section -->

<!-- context:section id="floating" -->
## Adding a floating chat or Bot widget

Your `floating` component owns its trigger button, panel, and open/close state:

- Keep the panel within the viewport, preserve keyboard focus and a close control, and lazy-load heavy chat SDKs only when opened.
- Because the site is purely static (no chat backend or secret storage), call your own authorized backend and ensure backend outages never block reading documentation.
- Non-floating components must render statically (guard browser APIs inside `onMounted`).
<!-- /context:section -->

<!-- context:section id="pages" -->
## Website-only custom pages

Every `pages` key compiles to `/custom/<key>.html` under the site's URL prefix. Custom pages are trusted Markdown that can import Vue components:

```md
# Support

<script setup>
import SupportPanel from '../components/SupportPanel.vue'
</script>

<SupportPanel />
```

**Placing custom pages in navigation:** Ask the Agent to add a normal knowledge-map entry targeting `artifact_ref: "site:<key>"` (e.g., `site:support`). The map is always updated via `context task adjust` — never hand-edit `src/knowledge-map.yaml` or its revision, and don't invent parallel `site.nav` menus for custom pages. Unplaced custom pages remain directly reachable by URL, and multiple menu entries may point to one custom page.

**Boundary with formal knowledge:** Custom pages are presentation-only (support forms, intros, tool launchers) and **never enter knowledge packages or LLM Docs**. Real knowledge belongs in approved pages — external team wikis or released packages should be registered as [versioned sources](../registering-sources/versioned-external-content.md), and edits to formal pages go through [revision](../review-and-revision/revising-a-page.md).

**Link & anchor validation:** Builds verify every internal link and anchor in custom pages and fail with the full list of broken targets. Heading IDs are lowercased with spaces and punctuation (`.` / `_`) converted to `-`, plus a leading `_` when starting with a digit (e.g., `3V架构` → `_3v架构`).
<!-- /context:section -->

<!-- context:section id="theme" -->
## Colors and light/dark mode

The first website build scaffolds `src/site/theme.json` with default light and dark hex palettes if absent (subsequent builds never overwrite your file; delete it to reset defaults). Both `light` and `dark` accept `brand`, `accent`, `background`, `surface`, `text`, `mutedText`, and `border` (omitted keys inherit defaults).

Override per package in `src/index.ts` when needed:

```ts
kbPackage({ site: { theme: {
  light: { brand: "#6750a4" }, dark: { brand: "#d0bcff" },
} } })
```

- **Precedence:** built-in defaults → `src/site/theme.json` → package `site.theme`.
- Offline [review reports](../review-and-revision/reading-review-reports.md) and Mermaid diagrams automatically share the same palette.
- In custom components, reference CSS variables (`--context-brand`, `--context-accent`, `--context-background`, `--context-surface`, `--context-text`, `--context-muted-text`, `--context-border`) instead of hard-coding hex colors.
- Sites open in **light mode** by default regardless of OS color scheme; once a reader toggles dark/light mode, the preference persists origin-wide across all Context sites on that origin and applies before first paint without flashing.
<!-- /context:section -->

<!-- context:section id="check" -->
## Pre-publish checklist

Theme and layout changes need no new sources, Indexers, or review — just edit and rebuild (failed builds preserve prior output). Before deploying the website folder, preview on **desktop + mobile**, under a **non-root URL prefix**, in **dark mode**, and with **keyboard navigation**. Base site setup & deployment: [Documentation Sites](documentation-sites.md).
<!-- /context:section -->
