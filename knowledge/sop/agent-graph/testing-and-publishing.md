---
title: Testing and Publishing
description: Write deterministic graph tests for every Route that matters, run
  validation and tests in CI, build a reproducible bundle and ship it inside
  your own package.
type: Guide
timestamp: 2026-12-16T03:10:47.677Z
---
# Testing and Publishing

<!-- context:section id="tests" -->
A **graph test** feeds a synthetic state (`facts`, `outcomes`, `authorities`) into the evaluator and asserts the exact Evaluation and Route — **zero LLM calls, zero shell execution**, making it fast, deterministic, and CI-safe.

```yaml
schema: agent-graph.test.v1
name: claimed publication without a URL is checked
graph: report
entry: default
state:
  facts:
    report: { digest: "sha256:abc", approved: true }
  outcomes:
    report/publish: completed
expect:
  statusCode: actionable
  primaryNode: check-publication
```

Outcome keys match `afterAction.recordNode` (`<graph>/<node>`). Always assert on **schema fields and reason codes**, never on human prose:

| Assertion group | `expect` fields |
| --- | --- |
| **Status & routing** | `statusCode`, `primaryNode`, `primaryReasonCode`, `alternativeNodes`, `availability`, `outcome` |
| **Execution target** | `command`, `handler`, `recordNode` |
| **Loaded context** | `requiredResources`, `recommendedResources` |
| **Gates** | `gateResolution`, `inspectionCommand`, `inspectionHandler`, `inspectionSkill`, `inspectionInputSchema`, `resolutionCommand`, `resolutionHandler`, `resolutionSkill`, `resolutionInputSchema` |
| **Diagnostics** | `diagnosticsInclude` |
<!-- /context:section -->

<!-- context:section id="matrix" -->
## Minimum coverage matrix

Cover every production Graph across these cases:

- initial Route + stable `reasonCode`, plus every branch Outcome;
- user Gate vs. explicitly delegated Gate (`session-authority`);
- missing required Facts, fact-backed completion, and claimed-but-unproven (`unverified`) completion;
- `partial` / `failed` batch recovery, `join: all` / `join: any`, repeat continuation & terminal stop;
- Subgraph child Routes & parent continuation, primary/alternative ranking, and every blocking diagnostic.

Example 7-case matrix for the weekly-report Graph ([Authoring Graphs](authoring-graphs.md)):

| Case | State | Expected |
| --- | --- | --- |
| Fresh week | none | `actionable`, `draft`, `route.report.draft` |
| Loop | `report/draft: partial` | `actionable`, `draft` again |
| Draft observed | `report.digest` | `waiting-user`, `approve`, `gateResolution: user` |
| Delegated | `report.digest`, authority `report.publish` | `actionable`, `approve`, `gateResolution: session-authority` |
| Approved | `report.digest`, `report.approved: true` | `actionable`, `publish` |
| Unproven publish | approved, `report/publish: completed`, no URL | `actionable`, `check-publication` |
| Done | approved, `publication.url` | `complete`, `outcome: completed` |

For dynamic or host-produced Resources, also test coexistence of all 3 resource protocols, bad-input rejection pre-dispatch, inline vs. managed results, handler/schema mismatches, stale revisions, and persisted recovery.
<!-- /context:section -->

<!-- context:section id="ci" -->

## Running validation & build in CI

Pin the `@c4a/agent-graph` version for reproducible CI:

```bash
npx @c4a/agent-graph@0.3.0 --manifest provider.yaml validate
npx @c4a/agent-graph@0.3.0 --manifest provider.yaml test tests
npx @c4a/agent-graph@0.3.0 --manifest provider.yaml build dist/provider
npx @c4a/agent-graph@0.3.0 --manifest dist/provider/manifest.json validate
```

Failures exit non-zero and, with `--format json`, print an `agent-graph.error.v1` envelope (branch on `error.code`):

| Common code | Cause |
| --- | --- |
| `graph-flow-cycle` | Ordinary edge forms a loop — use a `repeat` edge instead |
| `route-reason-code-missing` | Node's `reasonCode` isn't declared in the Code Catalog |
| `test-path-missing` | Empty or nonexistent test path (never silently passes) |

Validation also catches missing files, duplicate IDs, path escapes, missing Subgraph entries, invalid repeat targets, and recursion.

<!-- /context:section -->

<!-- context:section id="bundle" -->
## Reproducible bundles

`build` copies only runtime-reachable files (Graphs, Actions, schemas, declared `files`, referenced Skill directories, Resources + materializers, Code Catalog — excluding tests and unrelated files) and writes a deterministic `manifest.json` with per-file + overall `sha256:` digests and no timestamps. It rejects source overwrites or leaked machine-specific absolute paths, and bundle loading verifies every digest and identity.
<!-- /context:section -->

<!-- context:section id="ship" -->
## Shipping checklist

Ship the built bundle inside your package/plugin (or colocate the single-file `dist/agent-graph.mjs` for a zero-install Node.js 20+ entry). Before publishing, verify:

1. zero credentials, business data, or machine-specific paths in tests, fixtures, or bundles;
2. built digests match installed files;
3. `path:` Skill bindings survive relocation and `provider:` bindings resolve on a clean registry;
4. dynamic view materializers write only to the explicit cache;
5. host-produced Resources never execute inside Agent Graph and survive serialization/recovery.
<!-- /context:section -->

<!-- context:section id="security" -->
## Security boundary

> **Validation proves structure, not safety.** Review every Action command, script, effect, and resource as executable supply-chain code. `effect: read` is a declaration — not a sandbox — and `external` effects should sit behind explicit Gates or host policy. Full API details: [CLI and SDK](../../product/reference/agent-graph/cli-and-sdk.md).
<!-- /context:section -->
