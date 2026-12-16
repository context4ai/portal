---
title: Multilingual Sites
description: How to publish a Context site in several reader languages, how the
  Agent keeps translations up to date each round, and what readers see when a
  translation is outdated or missing.
type: Guide
timestamp: 2026-11-08T13:14:14.832Z
---
# Multilingual Sites

<!-- context:section id="goal" -->
A Context site can serve every page in **multiple languages at the exact same URL**. Declare your target locales, let the Agent incrementally translate approved pages and navigation titles each round, and readers automatically see their preferred language (falling back cleanly to the primary language when a translation is missing).

> **Single source of truth:** Approved knowledge in the primary language remains authoritative — translations exist strictly for site readers and never alter review, evidence verification, or Agent knowledge packages.

```mermaid
flowchart LR
  approved["Approved page<br/>primary language"] --> tr["Agent translates<br/>what changed"]
  tr --> files["Translations in<br/>the workspace"]
  approved --> build["Build"]
  files --> build
  build --> page["One page,<br/>every language"]
```
<!-- /context:section -->

<!-- context:section id="declare" -->
## Declaring reader languages

Ask the Agent in plain language:

> Add a Simplified Chinese version of the site, titled 项目知识.

It adds the locale to `site.locales`:

```ts
site: {
  lang: "en-US",
  locales: { "zh-CN": { title: "项目知识" } },
}
```

Each locale can override `label`, `title`, `description`, and homepage settings — set only what differs (omitted homepage fields inherit from the primary language and then built-in defaults, so translating `title` alone preserves actions and resource cards). No per-language routes are needed for links, navigation, or custom pages because every page bundles all locales.

**Language selection order:** reader's saved choice (shared origin-wide unless configured otherwise) → browser languages → site primary language. Even without extra locales declared, the UI language toggle still switches site chrome between Chinese and English. Full options: [Project API](../../product/reference/context/project-api.md).
<!-- /context:section -->

<!-- context:section id="workflow" -->
## How translation fits into each round

Once locales are configured, translation runs automatically after pages are approved and before recording the version:

- **First round:** translates every approved page and navigation title.
- **Subsequent rounds:** incrementally updates only pages/titles that changed since the last translation (starting from existing translations; works best when approved pages and translations commit together each round).
- **Skipping a round:** say *"skip translation this round"* — pending pages publish in the primary language for now, and the next round prompts again.

**Strict structural checks on submission:** Translations keep exact section IDs, code blocks, commands, file paths, and link targets unchanged — translating only prose, titles, and diagram labels. Always link cross-page sections by **section ID** (e.g., `installation.md#versions`) rather than localized heading anchors; heading-anchor links are flagged so the Agent can fix the original link to its section ID. If any translated page fails checks, **nothing from that batch is saved**. See [CLI Commands](../../product/reference/context/cli-commands.md).
<!-- /context:section -->

<!-- context:section id="storage" -->
## Where translations live

Translations are stored per locale under `translations/` alongside translated navigation titles. They are formal workspace files — committed to Git, tracked in version records, and any edit triggers a website rebuild.
<!-- /context:section -->

<!-- context:section id="freshness" -->
## Translation freshness states

Every translation records the exact source digest of the approved page it came from:

| State | Meaning | What readers see on the site |
| --- | --- | --- |
| **Current** | Matches current approved page | Translated page |
| **Outdated** | Approved page changed since translation | Translation + outdated banner with one-click switch to the original |
| **Missing** | Not yet translated | Original primary-language page with a notice |

Edits that don't touch title, description, or body never mark translations outdated. Translations of retired pages are cleaned up automatically on the next translation pass (even if nothing else needs translating), while translations of pages merely omitted from one package stay intact. Build reports summarize current, outdated, and missing counts per locale.
<!-- /context:section -->

<!-- context:section id="reading" -->
## Reader experience

- **Unified URLs & fallback:** Navigation titles without a translation fall back to the translated page title, then the original.
- **Cross-language search & anchors:** Local search indexes every locale (opening a result in another language switches seamlessly); heading links preserve the active language across in-page jumps, cross-page links, and browser back/forward navigation.
- **Primary-language exports:** LLM Docs and the Changelog always stay in the primary language.

Related: [Documentation Sites](documentation-sites.md) · [Customizing Pages and Themes](page-and-theme-customization.md).
<!-- /context:section -->
