---
title: Documentation Sites
description: How to add a documentation website to a knowledge package, what
  readers get (including built-in LLM Docs), how navigation and homepage cards
  are set up, and how to preview and deploy the site.
type: Guide
timestamp: 2026-11-30T05:12:17.324Z
---
# Documentation Sites

<!-- context:section id="goal" -->
A Context **documentation site** is a zero-backend static website compiled from the exact same approved knowledge as your knowledge package. Once enabled, every build outputs both the package and a sibling website folder (complete with built-in LLM Docs) ready for local preview or any static host.

```mermaid
flowchart LR
  map["Knowledge map"] --> build["Build"]
  approved["Approved knowledge"] --> build
  ext["Site customizations<br/>(optional)"] --> build
  build --> site["Website folder<br/>(with built-in llms.txt)"]
  site --> preview["Local preview"]
  site --> host["Your static host"]
```
<!-- /context:section -->

<!-- context:section id="enable" -->
## What to ask for

| You want | What the Agent does |
| --- | --- |
| **Package + website** | Builds both from one package declaration |
| **Package only** | Disables the site, rebuilds, and deletes the old website folder |
| **Add a website later** | Enables the site, places any unmapped pages into navigation, and rebuilds |
| **Website only for sharing** | Builds the package too, and shares only the website folder |

Example request:

> Add a documentation site titled "Project knowledge" in English, hosted under `/docs/`, with a link to our repository on the homepage.

The Agent configures title, language, URL prefix, and homepage cards in `src/index.ts`. The URL prefix changes links only — not the output folder name, which derives from the package name minus one trailing `-kb` (e.g., `project-kb` emits `dist/project-kb/` and `dist/project-site/`). Full options: [Project API](../../product/reference/context/project-api.md).
<!-- /context:section -->

<!-- context:section id="features" -->
## Built-in site features

![Article Footer Source Map](../../assets/guides/site-source-map.png)

- **Homepage & navigation:** Top-level knowledge-map sections appear in the top bar and as homepage cards; the left sidebar scopes strictly to the current section, and section landing pages render subgroups as cards.
- **Local search:** Instant offline search via the search button or `Cmd/Ctrl+K` — zero external search service required.
- **Light & dark themes:** Opens in light mode until toggled, persisting the choice across pages ([Customizing Pages and Themes](page-and-theme-customization.md)).
- **Friendly 404:** Unknown paths render a localized 404 page with a link back home.
- **Interactive Mermaid diagrams:** Rendered in-browser with fit, 100%, zoom, full-screen, and raw-source controls (invalid diagrams show source with a notice rather than failing the build).
- **Inline provenance & Source Map footer:** Enabled by default (`site.sourceMap: false` restores a plain list). Each article ends with an interactive **Source Map** placing page sections in the center surrounded by cited sources grouped by origin — hover to highlight connections, click a source to jump to exact pinned lines, switch to List view (auto-selected on narrow screens), and browse related articles citing the same sources. Inline code naming a cited repo file/directory also links straight to that pinned revision.
- **Built-in LLM Docs & Changelog:** Automatically generated plain-text [LLM Docs](#llm-docs) and the workspace changelog link directly from the site.

Code samples and raw HTML always render as safe content and are never executed.
<!-- /context:section -->

<!-- context:section id="navigation" -->
## Navigation comes from the knowledge map

`src/knowledge-map.yaml` drives the sidebar. Every entry references a page by stable identity — renaming a label or moving a page **never changes its URL**, and one page can be cross-listed in multiple menus while keeping one canonical URL. All selected pages must be placed before building (empty groups are allowed while pages are still planned).

**Exact ordering at every level:** Articles and child directories can interleave freely in any order (e.g., an overview and quick start followed by Guides and Reference folders). Section landing pages preserve the exact same order, rendering directories as cards and grouping consecutive loose articles into a shared card at their position. *(Note: Context versions prior to `0.7.82` always placed directories ahead of sibling articles.)* See [Reorganizing at Scale](../review-and-revision/reorganizing-at-scale.md).

**Extra links & hidden groups:**

- Ask the Agent for extra top-bar links, **More** menu items (such as out-of-map release notes), icon links, or a custom title link target (paths starting with `/` resolve on the same origin — handy when sharing a domain under `/docs/`). See [Project API](../../product/reference/context/project-api.md).
- To keep Agent-only material out of website menus without removing it from packages or LLM Docs, place it in a **hidden group** in the knowledge map (link it from an entry page on the site, or exclude its paths from the website package to omit it from the site entirely; see [Knowledge Packages](knowledge-packages.md)).
<!-- /context:section -->

<!-- context:section id="home-cards" -->
## Homepage resource cards

Resource cards point readers beyond the docs (e.g., to the knowledge repository) with an outbound link, a copyable command, or both; featured cards also appear among top-of-homepage actions.

Values come strictly from verified sources — your confirmed settings, workspace Git remotes, or real deployment outputs — never invented links or empty placeholders. Updating cards requires a rebuild and redeploy.
<!-- /context:section -->

<!-- context:section id="llm-docs" -->
## Built-in LLM Docs (and standalone text bundles)

Every documentation site build automatically writes plain-text **LLM Docs** inside the website folder (matching its URL prefix) so models, retrieval pipelines, and readers can consume raw approved Markdown directly:

| File | What it contains |
| --- | --- |
| `llms.txt` | Index preserving the knowledge map's grouping, order, and cross-listed placements |
| `llms-full.txt` | All selected approved pages concatenated once in first-placement order |
| `llms/pages/<identity>.txt` | One raw Markdown file per approved page |
| `llms/index.html` | Website landing page linking index, full text, and the knowledge map |

LLM Docs stay in the workspace's primary language even on multilingual sites. Text files include a UTF-8 BOM so browsers detect encoding when hosts omit charset headers (serve as `text/plain; charset=utf-8`). Any page or map change rebuilds both the site and LLM Docs together; a failed build preserves prior output.

**Need plain text without a website?** Ask for a **standalone LLM text package** in the [work-start report](../planning-and-production/start-reports.md) or anytime later (*"Also build an LLM text package for this knowledge."*). It emits `llms.txt` (from its own template), `llms-full.txt`, and per-page text files under `dist/`, and can coexist alongside a [knowledge package](knowledge-packages.md). Declaration details: [Project API](../../product/reference/context/project-api.md).
<!-- /context:section -->

<!-- context:section id="build" -->
## Previewing locally

Ask in plain language:

> Build the site and open a local preview.

The Agent builds into a staging folder first (preserving previous outputs if anything fails) and serves the site over a local HTTP server. The completion summary reports **package**, **website**, and **LLM text** separately (`generated`, `failed`, or `not selected`), along with navigation coverage and the verified local preview URL.

The build also validates all internal links and heading anchors inside custom pages and fails with an exact list if any target is missing ([Customizing Pages and Themes](page-and-theme-customization.md)). Because builds don't re-read source repos, you can build and deploy without local checkouts — though before deploying, the Agent still checks whether cited sources moved, changed, or went missing.
<!-- /context:section -->

<!-- context:section id="deploy" -->
## Deploying to static hosting

Deploy only the **contents of the website folder** using your static host of choice (Context includes no built-in hosting service, login, or automatic deployment). After a successful build, the Agent names the exact folder to deploy — and if you authorized a target, runs a compatible deployment Skill, reporting success only after verifying the live URL. **Never deploy** `sources/`, private workspace state, or the full package folder.

Once live, ask the Agent to record the site's public URL in the package so query Skills can link answers directly to hosted pages (stored as an access hint and preserved across rebuilds).

Next: [Customizing Pages and Themes](page-and-theme-customization.md) · [Multilingual Sites](multilingual-sites.md).
<!-- /context:section -->
