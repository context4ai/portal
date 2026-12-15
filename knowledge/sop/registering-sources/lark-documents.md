---
title: Lark Documents
description: Add Lark documents and Wiki pages as sources, choose the read
  identity, know how embedded resources are captured, and choose image handling
  for larger tasks.
type: Guide
timestamp: 2026-11-30T05:12:17.324Z
---
# Lark Documents

<!-- context:section id="goal" -->
A **Lark source** captures a remote Lark document or Wiki page into a local snapshot — along with its embedded images, attachments, sheets, Base tables, whiteboards, and synced blocks — so approved pages cite the snapshot directly. Capture preserves resources as they are; the Agent never fabricates or substitutes summaries for missing embeds.

```mermaid
flowchart LR
  url["Document or Wiki URL"] --> reg["Register"]
  reg --> cap["Capture body<br/>and resources"]
  cap --> snap["Snapshot"]
  snap --> pages["Approved pages<br/>and packages"]
```
<!-- /context:section -->

<!-- context:section id="register" -->
## Add a document or Wiki subtree

Give the Agent the Lark document or Wiki URL (titles are fetched with the body automatically):

```text
Ingest this Wiki page as our operations handbook:
https://example.larkoffice.com/wiki/example-token
```

- **Multiple URLs:** listed in one request are added together (separate docs don't have to map 1:1 to separate articles).
- **Whole Wiki subtrees:** ask the Agent to list the tree and page titles first (without reading bodies) so you can pick which pages to include.
- **Reusing research fetches:** if earlier research already fetched a document, the Agent can reuse that copy while keeping its original capture timestamp (so it never appears fresher than it is). See [CLI Commands](../../product/reference/context/cli-commands.md).
<!-- /context:section -->

<!-- context:section id="large-wiki-trees" -->
## Very large Wiki trees

Don't expect a huge Wiki tree to land in a single pass: above **30 source documents**, the Agent switches to staged planning and confirms or narrows very large scopes with you up front ([Planning Large Projects in Stages](../planning-and-production/planning-large-projects.md)).
<!-- /context:section -->

<!-- context:section id="authorization" -->
## Permission to read

Capture reads remote documents and requires your permission in the current conversation. Asking to **capture, ingest, or read** named URLs grants it; merely mentioning a link or asking only to register it does not — expect a confirmation prompt before capture starts.
<!-- /context:section -->

<!-- context:section id="identity" -->
## Read identity (`user` vs. `bot`)

Every document and all of its embedded resources are read under **one consistent identity**, configured via `CONTEXT_LARK_IDENTITY` (`user` by default, or `bot`) in the execution environment (a line inside a Bot prompt does not change it):

- **`user`:** reads strictly as you.
- **`bot`:** may fall back **once** to reading as you if the Bot cannot read the document body (including when Lark refuses the Bot with error code `3380004`). Fallback restarts the entire document so a page is never mixed across two identities.

**Tracking & fixing fallbacks:**

- The capture report logs which identity read each doc and why the Bot failed; `context status` keeps flagging fallback docs until they are re-captured cleanly.
- The Agent warns you of the risk (content only you can see is now in the snapshot, and later Bot runs may fail to refresh it) and the fix (have the doc owner share it with the Bot).
- Reading an unchanged revision under a different identity always triggers a full re-capture rather than reusing the prior snapshot.
- Once the body succeeds, every embedded resource uses that same identity — failed images, sheets, network errors, rate limits, or format errors never switch identity or ask for another user's credentials.
<!-- /context:section -->

<!-- context:section id="resources" -->
## How embedded resources are captured

| Resource | Captured form |
| --- | --- |
| **Image** | Original image (or a single preview marked as preview if download is denied) |
| **Attachment** | Original file linked from the doc |
| **Sheet** | Markdown table + CSV snapshot |
| **Base** | Selected table or view as Markdown table + data snapshot |
| **Whiteboard / diagram** | Readable preview + raw structured export |
| **Synced block** | Source block's body |
| **Bookmark, sub-doc, chat, embed** | Stable navigation reference |
| **Video** | Reference only (downloaded only when you explicitly request bundling videos) |

**Retries, warnings & partial captures:**

- **Automatic retries:** Transient timeouts, gateway errors, and dropped connections retry up to **3 times** per resource without blocking other resources (rate-limit throttling still pauses capture). If a required resource still fails, the partial snapshot saves with a failure report; re-running keeps already-downloaded files for that revision and fetches only missing ones — or asks whether to downgrade persistently failing resource types to references.
- **Deferred docs:** While some docs wait on read permission, stages that don't depend on them proceed normally (`context status` lists waiting docs as deferred).
- **Non-blocking resource gaps:** Deleted whiteboards/diagrams, explicit per-embed permission denials, and inaccessible synced-block targets leave an explicit *"unavailable resource"* notice in the snapshot (never reported as downloaded and never citable, though surrounding text remains citable). To resolve a permission gap, request the missing app scope at `https://open.larkoffice.com/app` or have the owner share the resource, then re-capture.
- **Downgrades vs. blocking errors:** Re-capturing an unchanged revision saves the new snapshot even if a previously captured resource became a gap or preview (listing every downgrade). A blocking read failure never overwrites an existing good snapshot.

> **Privacy reminder:** Captured resources live in the workspace's Git history as evidence — keep the repository private whenever source docs or screenshots are access-controlled.
<!-- /context:section -->

<!-- context:section id="images" -->
## Image and attachment policies for larger tasks

Image handling is configured **once per task** (not per document). You can choose to include images, keep image references only, or switch automatically by document count — the **default threshold is 10 documents** (≤ 10: include images; > 10: image references only).

**More than 30 distinct images:** If a task brings in over 30 distinct images without an active policy, the [work-start report](../planning-and-production/start-reports.md) pauses and asks you to pick one of three options:

1. **Intelligent conversion and inclusion** *(recommended)*
2. **Include all images**
3. **Placeholders only**

To make a choice permanent for a workspace, tell the Agent (e.g., *"keep image and GIF references only for the handbook"*).

**Attachments & whiteboards** (including non-inline diagrams) download by default. Ask the Agent to keep them as references if you want to skip downloading them (it will ask before excluding a resource type on its own). Switching a previously captured doc to references saves placeholders and records the change as a degraded resource.
<!-- /context:section -->
