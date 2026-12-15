---
title: Reorganizing at Scale
description: After the first round, ask the Agent for a clearer directory and
  title structure, then apply it with map adjustments, page moves, splits,
  merges and retirement.
type: Guide
timestamp: 2026-11-24T21:42:41.958Z
---
# Reorganizing at Scale

<!-- context:section id="goal" -->
First-round page titles are often abstract and initial directory trees rarely feel ideal. Once your first round is approved, plan a quick restructuring pass: with real pages in front of it, the Agent can propose a much cleaner, reader-first hierarchy than was possible during upfront planning. Reorganizing runs as lightweight revisions — far cheaper than producing from scratch.

```text
Survey the approved knowledge and propose a more direct directory and title
structure. Show me the before/after, then revise once I confirm.
```
<!-- /context:section -->

<!-- context:section id="tools" -->
## Pick the lightest tool for the job

```mermaid
flowchart TB
  q{"What needs to change?"} -->|menu titles, order, grouping| map["Adjust the knowledge map<br/>no prose rewritten"]
  q -->|a page's location| move["Move the page<br/>same identity, links updated"]
  q -->|content boundaries| split["Split or merge<br/>new and revised pages"]
  split --> retire["Retire obsolete pages<br/>after destinations are approved"]
```

| What you want to change | Example prompt | What stays untouched |
| --- | --- | --- |
| **Rename, reorder, regroup, or cross-list in menus** | *"Rename the Operations menu to Runbooks and put Alerts first."* | Article identity, URL, and prose |
| **Move a page to a new path** | *"Move the deployment page under Source Graph."* | Identity and section IDs; inbound links auto-update on approval |
| **Split or merge pages** | *"Split the setup page into install and configure; merge the two FAQ pages."* | Useful detail stays until destinations are approved |
| **Keep in packages but hide from site menus** | *"Hide the Internal Notes directory from the website; keep it in the package."* | Identity, URL, and package/LLM Docs inclusion |
| **Retire obsolete pages** | *"Retire the old guide; point readers to the current guide."* | Sources and shared assets |
<!-- /context:section -->

<!-- context:section id="map" -->
## Knowledge-map adjustments (zero prose rewrite)

`src/knowledge-map.yaml` governs both website navigation and LLM Docs grouping. You can rename menus, reorder pages, or regroup topics during or after production without re-capturing sources. Post-delivery map-only updates record straight as a patch version and rebuild immediately without reopening production. Because every entry keeps a stable key, renaming or moving a menu item **never changes the page URL**.

**Hidden directories:** Mark a group **hidden** to omit it and all descendants from website menus and the *"All articles"* list while keeping pages placed in knowledge packages and LLM Docs — ideal for Agent-only context linked from an entry page ([Documentation Sites](../outputs-and-sites/documentation-sites.md)).

> **Preferred order of change:** revise an existing page → add a page to an existing group → add a focused child group. Any **top-level** addition, rename, or removal is shown as a before/after tree and requires explicit approval.
<!-- /context:section -->

<!-- context:section id="split" -->
## Splitting and merging pages

Before splitting, merging, or retiring, the Agent reads the affected pages and current sources. **Destinations are always approved first** — only after replacement content is approved are old pages and inbound links updated, ensuring no useful conditions, steps, or explanations are lost. Remember: rejecting a draft in review only drops that draft; it never retires an already approved article.
<!-- /context:section -->

<!-- context:section id="retire" -->
## Retiring pages safely

Tell the Agent which pages to retire, what replaces each one, and why. Before deleting anything, the Agent previews the full blast radius — removed pages, redirected or removed menu entries, inbound links to repair, and translations to remove — and applies cleanly after you confirm:

| Workspace state | How retirement executes |
| --- | --- |
| **No review open** | Standalone step confirmed in chat: removes pages and nav entries together, redirects inbound links to replacements, and stays reversible if you change your mind |
| **Review currently open** | Joins the open batch: pages needing link updates join the batch, the review report previews the full outcome, and nothing deletes until you approve the batch (replacements may be drafted in the same batch) |

Links targeting a specific anchor on a split page are repaired first because Context cannot guess where a paragraph moved. Sources and shared assets are **never** deleted.

> Keep pages with lasting value (such as older version docs). A shorter rewrite or renamed menu is not a reason to retire a page.
<!-- /context:section -->

<!-- context:section id="record" -->
## Lock in the new structure for future updates

Before publishing, verify every page sits under its primary reader task, titles match content, siblings follow a deliberate order, and no group is empty or duplicated. Ask the Agent to document each category's lasting purpose briefly in the workspace's `AGENTS.md` so future rounds place new pages consistently.
<!-- /context:section -->
