---
title: Migration
description: Upgrade Providers across Agent Graph releases from 0.1 to 0.3.0,
  and turn an existing Skill, script set or dependency workflow into a reviewed
  Provider with the importers.
type: Wiki
timestamp: 2026-10-12T20:24:32.970Z
---
# Migration

<!-- context:section id="releases" -->
Agent Graph is pre-1.0 (`0.x` releases may tighten schemas or invariants, documented with updated templates and tests). A Provider's own `version` is independent of `@c4a/agent-graph`.

| Release | Key changes for Provider authors |
| --- | --- |
| **0.1.0 / 0.1.1** | Initial spec/SDK/CLI/schemas; stricter Graph validation & explicit Run recovery |
| **0.2.0** | **Breaking:** Action/Gate nodes require `route.*` `reasonCode`; Skill bindings require all 3 metadata fields; declared Code Catalog is closed |
| **0.2.1 – 0.2.7** | Additive: Gate `resolutionAction` & read-only `inspectionAction`, read receipts & `readState`, lifecycle Facts, delegated `session-authority` policies, host-materialized resources |
| **0.3.0** | **Breaking:** Numbered resource schemas split into 3 independent `v1` protocols |
| **0.3.1** | Scaffolds/examples set `compatibility.agentGraph: ^0.3.0` + 0.3.0 migration docs |
<!-- /context:section -->

<!-- context:section id="to-020" -->
## Upgrading to 0.2.x

1. Add a stable `route.*` `reasonCode` to every Action and Gate node.
2. Register every `reasonCode` as a `route-reason` entry if `catalogs.codes` is declared (otherwise `route-reason-code-missing`).
3. Declare all three binding fields on every bound Skill:

```yaml
metadata:
  agent-graph: path:../../provider.yaml
  agent-graph.graph: release
  agent-graph.entry: default
```

4. Run `agent-graph validate` before switching hosts. *(All 0.2.1–0.2.7 features are opt-in.)*
<!-- /context:section -->

<!-- context:section id="to-030" -->
## Upgrading to 0.3.0

Replace the removed numbered resource schema IDs (which now fail with `schema-invalid`) with their explicit protocol names:

| Before (0.2.x) | Resource role | After (0.3.0) |
| --- | --- | --- |
| `agent-graph.resource.v1` *(with `path`)* | Static non-Markdown file (schema, template, diagnostic) | `agent-graph.resource.file.v1` |
| `agent-graph.resource.v1` *(with `materializer`)* | Command/script context view | `agent-graph.resource.graph-action.v1` |
| `agent-graph.resource.v2` | Host-materialized resource | `agent-graph.resource.host-action.v1` |
| `agent-graph.resource-location.v1` | Resolved file or context-view location | `agent-graph.resource-location.file.v1` or `.graph-action.v1` |
| `agent-graph.resource-location.v2` | Resolved host-action location | `agent-graph.resource-location.host-action.v1` |

Bump `compatibility.agentGraph` to `^0.3.0` and re-run `agent-graph validate` (see `examples/host-materialized-resource`). Markdown resources with frontmatter `id`/`kind`/`media-type` are unaffected; hosts reading Route resources should branch on the new location schema names (host-action ABI & recovery rules are unchanged).
<!-- /context:section -->

<!-- context:section id="import-skill" -->
## Importing an existing Skill

```bash
agent-graph init ./provider --id product-workflow
agent-graph import skill ../legacy-skill/SKILL.md --into ./provider --graph legacy-capability
agent-graph --manifest ./provider/provider.yaml validate
```

Copies the entire Skill directory into `skills/<graph>/`, adds the 3-field binding, and generates one Agent Action + Graph — preserving original prose verbatim without guessing phases or touching the source Skill.
<!-- /context:section -->

<!-- context:section id="import-other" -->
## Importing scripts & dependency workflows

```bash
agent-graph import scripts ./inspect.sh ./package.sh --into ./provider --graph package-flow
agent-graph import workflow ./workflow.yaml --into ./provider
```

- **Scripts:** Generates a sequential Graph (runtime picked by extension: Node/Bun/Python/shell; `effect` defaults safely to `write`).
- **Workflows:** Accepts `id` + `steps` (`id`, `command`, `effect`, `dependsOn`), validates shapes/cycles/collisions upfront, wires `join: all` fan-in edges, adds start/Terminal nodes, and registers per-step reason codes (topology ≠ parallel execution; templates/secrets/matrices/vendor retries are not interpreted).

Every import appends an authoring checklist to `IMPORT_REPORT.md` (flagging what must be reviewed rather than guessed: effects, Outcomes, recovery, Gates, resources, fact-backed completion) and refuses to overwrite existing Graphs, Actions, scripts, or Skills.
<!-- /context:section -->

<!-- context:section id="review" -->
## Incremental refactor path for large Skills

Migrate in small, testable slices rather than one big rewrite:

1. Import without modifying the original Skill and run `validate`.
2. Add one graph test for today's happy path.
3. Extract deterministic commands into Action files and phase-specific prose into Route resources.
4. Add external **Facts** + `satisfiedBy`, explicit **Gates**, and `failed` / `partial` / `unverified` recovery edges (plus loop tests if repeatable).
5. Build and test the relocatable bundle — only *then* swap the legacy Skill for the thin bound entry.

> **Node design rule:** Only promote independently actionable, gated, recoverable, or testable transitions into Graph nodes; keep supporting instructions as Resources ([Authoring Graphs](../../../sop/agent-graph/authoring-graphs.md) · [Testing and Publishing](../../../sop/agent-graph/testing-and-publishing.md)).
<!-- /context:section -->
