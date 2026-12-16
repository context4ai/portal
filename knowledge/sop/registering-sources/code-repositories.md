---
title: Code Repositories
description: Add a repository, or selected packages of a monorepo, as a source
  pinned to one commit, and know what happens on another machine and when the
  code moves on.
type: Guide
timestamp: 2026-11-30T05:12:17.324Z
---
# Code Repositories

<!-- context:section id="goal" -->
A registered repository defines a **pinned source boundary**: the exact commit the Agent may read and cite while drafting knowledge, ensuring citations never drift underneath approved pages. Registration does not decide what to write — that happens in the [work-start report](../planning-and-production/start-reports.md).

```mermaid
flowchart LR
  you["You name a local checkout"] --> agent["Agent finds the directory"]
  agent --> ctx["Context reads its remote<br/>and current commit"]
  ctx --> reg["Registered source<br/>pinned to that commit"]
  reg --> plan["Planning and writing<br/>read this commit only"]
```
<!-- /context:section -->

<!-- context:section id="ask" -->
## Ask the Agent

Name the local checkout and which area readers care about:

```text
Use ../payments-service as a code source. Readers need the refund flow;
skip the legacy admin module.
```

If you name exact local modules, the Agent won't ask you to repeat them or supply remote URLs — it locates each on disk and reads the remote URL and current commit automatically. It asks only when a name is ambiguous, nothing matches, or choosing a match would widen your stated scope.
<!-- /context:section -->

<!-- context:section id="recorded" -->
## What gets recorded

Context records the repository remote, selected module, and pinned commit SHA. Every citation in generated pages points directly at that commit so readers can inspect the exact lines behind each claim. Code needs no capture step because the Agent reads the checkout at the pinned commit. Sources registered together share one registration date.

Full CLI flags: [CLI Commands](../../product/reference/context/cli-commands.md).
<!-- /context:section -->

<!-- context:section id="monorepo" -->
## Monorepos: pick specific packages, not the whole tree

Context **never** widens a repository boundary on its own from your working directory, package names, or Git remotes. For a multi-package monorepo, the Agent lists package paths, asks which ones belong in scope, and registers each chosen package as its own source.

Choose packages explicitly — later file filters cannot select a package. Trim obsolete or unrelated code up front to save reading time and tokens, but don't skip a folder purely because its name sounds old.
<!-- /context:section -->

<!-- context:section id="package-scope" -->
## How a package is registered

Each selected package is registered by its **repository-relative directory** (`.` means the whole repo), so the Agent reads only that subtree and every citation stays inside it. Three registration forms are supported:

1. Point at a **package directory** inside a local checkout — Context infers repo, commit, and relative directory automatically.
2. Point at the **checkout root** and specify the relative package directory.
3. Supply only the **remote URL, pinned commit SHA, and package directory** — useful before anyone has a local checkout.

**Commit verification rules:**

- **Local checkout:** The commit must exist locally (or be fetched once from `origin`); nonexistent/mistyped SHAs are rejected.
- **Via Source Graph** ([Updating Knowledge](../updates-and-versions/updating-knowledge.md)): Source Graph must be able to read the commit, or a remote branch/tag must point to it so an update can prepare it later — otherwise registration is rejected (including when Source Graph is unreachable or unauthorized). An older unreachable-by-branch commit can still be registered on explicit request, with a warning.

Directories outside the repo are rejected. If a local path already points inside a package, naming a conflicting directory is rejected rather than silently picking one. Multiple packages from one repo can share a single checkout. See [CLI Commands](../../product/reference/context/cli-commands.md).
<!-- /context:section -->

<!-- context:section id="parsers" -->
## How the code is read

You don't configure parsers per repository — the selected Indexer inspects languages, manifests, entry points, routes, and contracts, then invokes the minimal set of parsers needed to answer reader questions. Built-in parsers cover **TypeScript/JavaScript, Go, Rush monorepos, Thrift, Protobuf, Markdown/MDX, API contracts, stylesheets, and SQL schemas**. See [Code Extraction](../../architecture/knowledge/code-extraction.md).
<!-- /context:section -->

<!-- context:section id="clones" -->
## Checkouts on another machine

Git stores only the remote, pinned commit, and module paths — never the source checkout itself. When you open the workspace on another machine and need code access, the Agent offers three options:

1. Point to an **existing local checkout**.
2. Name a **bounded directory** to search for a matching checkout.
3. Let Context **clone the registered repository** into the workspace's temporary area.

**Clone behavior & safeguards:**

- Always checks out the **exact registered commit** for reproducibility.
- Uses **shallow + partial clones** (when Git supports it): if every registered module is scoped to a package directory, only those directories are checked out; cited file contents are fetched lazily when an update needs them.
- **Timeouts & security:** Continues as long as Git reports progress, aborts after ~5 minutes of stall or 30 minutes max, and reports failures by source name without leaking credentials.
- In ordinary mode the Agent asks before cloning (in [Fully Managed Mode](../planning-and-production/managed-mode-and-review-policy.md) it restores in-scope repos automatically). It never scans an unspecified disk root or substitutes another branch or similar repo.
<!-- /context:section -->

<!-- context:section id="later" -->
## When the code moves on

A registered repository stays pinned to its commit until you decide to move it. Running `context source add repo <date> --module <name> --ref <sha>` updates only the registration: when existing knowledge was built from the old commit, both the command's `next` hint and the workspace Route guide you to `context update --pending` to process the new commit.

To bring pages up to date, simply ask for an update: the Agent prepares the new commit, diffs it against what approved pages actually cite, and asks which pages to revise. Knowledge moves to the new commit only after selected revisions are approved and outputs rebuilt. See [Updating Knowledge](../updates-and-versions/updating-knowledge.md).
<!-- /context:section -->
