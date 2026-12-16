---
title: Getting Started with Agent Graph
description: Create, validate, test, evaluate, route, run and build a starter
  Agent Graph Provider with the latest CLI in about ten minutes.
type: Guide
timestamp: 2026-10-19T18:55:52.431Z
---
# Getting Started with Agent Graph

<!-- context:section id="choose" -->
In ~10 minutes you'll scaffold, validate, test, evaluate, run, and bundle a working **Agent Graph Provider** using Node.js 20+ and `npx @c4a/agent-graph@latest` (zero pre-installation).

> This walkthrough builds a new Provider project from scratch (it doesn't modify any existing Agent host). Migrating an existing Skill or embedding into a product? Pick your path in [What Is Agent Graph](introduction.md).
<!-- /context:section -->

<!-- context:section id="init" -->
## 1. Scaffold a starter Provider

```bash
npx @c4a/agent-graph@latest init ./example-provider --id example-provider
cd example-provider
```

| Generated file | Purpose |
| --- | --- |
| `provider.yaml` | Provider manifest: ID, version, Graph list & Code Catalog |
| `graphs/main.yaml` | Graph with `default` entry, Action node `work`, and Terminal `done` |
| `actions/work.yaml` | Agent Action (`runner: agent`, `effect: write`) bound to the Skill |
| `skills/getting-started/SKILL.md` | Thin Skill binding Provider, Graph `main`, and Entry `default` |
| `resources/procedure.md` | Procedure file required by the Route |
| `codes.yaml` | Code Catalog declaring `route.main.work` |
| `tests/main.yaml` | Starter deterministic graph test |

*(No runtime directory is reserved — each host chooses where to store Run state.)*
<!-- /context:section -->

<!-- context:section id="validate" -->
## 2. Validate structure and run graph tests

```bash
npx @c4a/agent-graph@latest validate --format json
npx @c4a/agent-graph@latest test tests --format json
```

`validate` checks JSON Schemas, path containment, IDs/references, entrypoints, Terminals, edges, Subgraphs, recursion, materializers, and duplicate identities without executing any Action (`"state":"valid"`, 1 Graph / 2 nodes / 1 edge). `test` verifies routing (`"state":"passed","total":1,"failed":0`).
<!-- /context:section -->

<!-- context:section id="evaluate" -->
## 3. Evaluate and resolve the active Route

```bash
npx @c4a/agent-graph@latest evaluate main --format json
```

The Evaluation returns a stable `statusCode`, `revision` digest, `primaryRoute` (`work`, `reasonCode: route.main.work`, `availability: immediate`), compact alternatives, and diagnostics — **without** inlining Skill or procedure prose. Resolve the exact execution plan using both values from that Evaluation:

```bash
npx @c4a/agent-graph@latest route main <route-id> --revision <revision> --format json
```

`route` returns the selected node, Action, `commandPlan` (empty for an Agent Action), required resources (`SKILL.md` + `resources/procedure.md` with absolute paths, digests, and `readState: read-required`), and `afterAction: {evaluate: true, recordNode: "main/work"}`. Any file/input drift between `evaluate` and `route` is rejected as a stale revision.

You can also evaluate directly from the bound Skill:

```bash
npx @c4a/agent-graph@latest --skill ./skills/getting-started/SKILL.md evaluate --format json
```
<!-- /context:section -->

<!-- context:section id="run" -->
## 4. Track execution across turns with a Run

```bash
npx @c4a/agent-graph@latest run start main --state ./runtime/run.json --workspace "$PWD"
# ... Agent reads required resources and performs the work ...
npx @c4a/agent-graph@latest run record main/work completed --state ./runtime/run.json
npx @c4a/agent-graph@latest run status --manifest ./provider.yaml --state ./runtime/run.json --format json
```

Always record with the exact `afterAction.recordNode` key. Remember: recorded Outcomes never substitute for external Facts — in real Graphs, missing fact checks still route to verification or recovery ([Runs and Recovery](../../architecture/agent-graph/runs-and-recovery.md)).
<!-- /context:section -->

<!-- context:section id="build" -->
## 5. Build a relocatable bundle

```bash
npx @c4a/agent-graph@latest build ./dist/provider --format json
npx @c4a/agent-graph@latest --manifest ./dist/provider/manifest.json validate
```

`build` emits only reachable files, a normalized `provider.yaml`, and a content-hashed `manifest.json` with zero machine-specific paths and no test files — ready to ship inside your npm package or plugin.
<!-- /context:section -->

<!-- context:section id="next" -->
## Next steps

- Add Facts, human Gates, recovery, and loops: [Authoring Graphs](authoring-graphs.md)
- Wire CI tests and package publishing: [Testing and Publishing](testing-and-publishing.md)
- Understand evaluation semantics: [Core Model](../../architecture/agent-graph/core-model.md)
- Inspect runnable repo examples: `review-gate`, `facts-recovery`, `fact-driven-batch`, `monitoring-loop`, `subgraphs`
<!-- /context:section -->
