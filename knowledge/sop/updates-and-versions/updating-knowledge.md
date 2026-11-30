---
title: Updating Knowledge
description: Bring existing pages up to a new commit or document version — name
  the scope, let the Agent find the affected pages, review the changes and know
  when the update is finished.
type: Guide
timestamp: 2026-11-30T05:16:53.545Z
---
# Updating Knowledge

<!-- context:section id="goal" -->

Every approved page records which source version it was written from. When a repository moves on or a document is edited, an **update** compares the new version with the one the pages were written from, revises only the affected pages and then records the new version as processed. Unaffected pages are left alone.

```mermaid
flowchart LR
  ask["You name the scope<br/>and target version"] --> acq["Agent fetches the<br/>new version"]
  acq --> match["Agent finds pages<br/>citing changed material"]
  match --> decide["Keep / revise / add"]
  decide --> rev["You review<br/>the changed pages"]
  rev --> build["Approved pages applied,<br/>outputs rebuilt"]
```

If you have already moved a repository's pin with `context source add repo --ref <sha>` — Context checks that commit first and refuses one it cannot find, such as a mistyped SHA — the Agent processes it with `context update --pending`, which needs no other input. Only pages whose cited text changed are asked about one by one; every other page that cites the repository can still be revised in the same decision when an addition affects it, and the new commit is recorded once that decision and its revisions are done. When the source checkout does not have that commit yet, it is fetched first; if it cannot be fetched, the update stops and asks for the commit to be checked out instead of treating every citation as missing. In a partial clone, the update also downloads the contents of cited files the clone does not have yet, in one request per source; if they cannot be downloaded, it stops and names the source, the number of files and the reason. Reading from checkouts, only `--pending` uses the network: an update with an explicit input file reads what the checkouts already have and says so when a commit or contents are missing, and checking status or verifying never fetches anything. When repositories are read [through Source Graph](#without-checkout), those commands read the registered commits from it instead.

<!-- /context:section -->

<!-- context:section id="ask" -->

## Ask for the update

Name the scope — a whole repository, some modules or specific documents — and, when it matters, the version:

```text
billing-service has moved to the release-2.4 merge. Locate the affected knowledge
and update it. Only the invoicing and refunds modules.
```

For a single page whose text is wrong, a [revision](../review-and-revision/revising-a-page.md) is the better tool. To have sources checked on a schedule instead of asking each time, [set up routine updates](scheduled-updates.md). If other work is still unfinished in the knowledge workspace, the Agent tells you and asks whether to finish or roll it back before starting an independent update.

<!-- /context:section -->

<!-- context:section id="acquire" -->
## How the new version is chosen

Context does not watch platforms for changes; the Agent uses its own Git and document tools once, for the scope you named.

- For a branch or merge request, it works out the target branch, whether the change is merged and the actual commit on that branch. An unmerged proposal is not the mainline, and a squash or rebase can produce a different commit than the feature branch.
- Intervening commits that touch the registered modules are included; reverts are real changes.
- A new commit that leaves the registered modules unchanged can conclude "no knowledge change".
- If the old version is no longer available after a force push or history cleanup, the Agent says so and compares the current material with the approved knowledge instead.
- For documents, a read failure, a deletion and a move are reported differently; none of them is a reason to retire a page.
<!-- /context:section -->

<!-- context:section id="submit" -->

## Which pages change

The Agent first finds the pages whose cited text no longer matches at the new version; citations whose text only moved follow it automatically and are not asked about. For a repository citation it also gets the lines the source diff moved the old text to, which saves working out new line numbers. Changed files that no page cites are listed as well, grouped by directory, so new modules, interfaces or settings are not missed. That list is a starting point, not a list of pages that must change: the Agent reads the change and each page, keeps what is still right and revises what changed. A revised page is rewritten to describe the current state as one coherent article, rather than collecting "updated" notes; the change history belongs in the [changelog](versions-and-changelog.md). Lasting knowledge from those uncited changes goes into an existing page, or, for a genuinely new topic, into a proposed new page, shown to you for confirmation before it is written.

If you name no modules, the whole registered source is in scope.

<!-- /context:section -->

<!-- context:section id="review" -->

## Review and finishing

Changed pages appear in the review report with their changed blocks next to the previous text. Approve, comment or ask for changes as in [Reading Review Reports](../review-and-revision/reading-review-reports.md). A revised page cannot keep a citation of the updated source that the new version no longer confirms, even in a paragraph the update did not rewrite; the Agent sees every such problem of a page at once, and the submission result lists the citations a section no longer carries.

The update is finished when every selected revision is approved, the approved pages are applied and the outputs rebuilt — or when the Agent concludes that nothing needs to change. Only then is the new version recorded as processed. It is not recorded when the new version is fetched or after the first approved page, so an interrupted update can resume without losing track of what remains.

On pages that were kept as they are, citations whose text merely moved in the new version are updated automatically, so verification no longer reports them. This also works in a fresh clone or on another machine: the cited text is read from the previously processed commit and is used only if it still matches. If cited text actually changed or can no longer be confirmed, the Agent lists those pages when the update finishes; their citations still point to the previous locations. Pages citing the project's own docs or Skills (same-repository content) are listed too when that text changed, even though their citations are updated to the current text — verification will not flag them later, so check them from the list. Correct each listed page that needs it with a [revision](../review-and-revision/revising-a-page.md). Finishing the update also leaves the knowledge structure current, so verification does not ask you to run Close again.

<!-- /context:section -->

<!-- context:section id="only-needed" -->
## Only the sources the update needs

Unrelated repositories do not need to be checked out for an update. A note, a document-only change, a wording fix or a navigation change needs no code at all. When required code is missing, the Agent restores only that repository at its recorded commit; see [Code Repositories](../registering-sources/code-repositories.md#checkouts-on-another-machine).
<!-- /context:section -->

<!-- context:section id="several-sources" -->
## Refreshing several sources together

When several registered sources have moved on — for example in a [routine update](scheduled-updates.md) — the Agent does not update them all at once. It sizes the changes first without moving any pin, listing the changed files of each repository and leaving out tests, lock files, generated output and third-party code. A large repository, a monorepo or one with many relevant changes gets a batch of its own; the other sources are grouped by the requirement whose pages cite them most, and a source shared by several requirements moves once, in one batch.

The batches then run one at a time, each through the update flow on this page: the Agent moves only that batch's pins, re-captures its changed documents and starts one update for them. Every batch but the last is reviewed, applied and rebuilt without recording a version, so the next batch can start right away; the last batch records the one version and changelog entry of the whole refresh. A batch with many affected pages delivers checked pages in groups while the rest stay pending.

You can also ask for corrections only: the pages are corrected where they are wrong, no new topics are added, and the additions left out are listed in the result.
<!-- /context:section -->

<!-- context:section id="without-checkout" -->
## Updating without a checkout

When the registered repositories are also registered on a [Source Graph](../source-graph/introduction.md) site, the Agent can read them there instead of cloning them. Updates, revisions, submission checks, verification and status then need no checkout, and the result is the same as from one: Context reads each cited file at the registered commit and checks it against its Git object ID, and compares commits by their changed paths. Choose how repositories are read with `CONTEXT_SOURCE_MODE` (or `--source-mode` on a command):

| Mode | What happens |
| --- | --- |
| `local` | The default: checkouts only, exactly as before; nothing is sent to Source Graph |
| `remote` | Every repository is read from Source Graph. One it cannot serve — not registered there, a path group that does not contain the registered directory, a commit it cannot read yet — is left out of the update and listed with its reason, and keeps its previous version |
| `auto` | Source Graph first, per repository; one it cannot serve is read from its checkout |

The first command that needs Source Graph asks for authorization once. The Agent calls the `authorize_cli` tool of the Source Graph MCP server it already uses and hands the one-time code to `context source sourcegraph-auth`, which exchanges it for a temporary read-only token kept in the workspace's temporary files — never printed and never committed — and reused until it expires. On a development machine or in CI, `SOURCEGRAPH_URL` and `SOURCEGRAPH_API_TOKEN` can be set instead.

When the newly registered commit is not readable yet, `context update --pending` asks Source Graph to prepare it and waits a bounded time. When only the previously processed commit is gone, the update still runs, but changes no page cites are reported as unknown rather than absent. Writing a new page and parsing code still need a checkout, and in a remote mode `status`, `verify` and revisions contact Source Graph.
<!-- /context:section -->
