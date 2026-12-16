---
title: Installation
description: Install the Context CLI and Agent plugin for Claude Code, Codex or
  Cursor, and check that your Agent can see the entries.
type: Wiki
timestamp: 2026-11-30T05:12:17.324Z
---
# Installation

<!-- context:section id="prerequisites" -->

## Before you start

Install Context once per machine (or remote Agent environment), not once per project. Prerequisites:

- **Node.js 20+** with npm
- **[Bun](https://bun.sh)** — required because a new knowledge workspace installs its dependencies with `bun install` right after initialization
- **At least one Agent host:** Claude Code, Codex, or Cursor
- **Read access** to the repositories and documents you want to turn into knowledge

> **How it runs:** Context runs locally on your machine and never calls an LLM itself. Your Agent handles reading and writing; the `context` CLI handles deterministic work (observing the workspace, capturing sources, indexing code, validating evidence, applying reviews, and building outputs).

<!-- /context:section -->

<!-- context:section id="install" -->

## Install the CLI and the plugin

```bash
npm install -g @c4a/context-cli@latest
context plugin install
```

1. `npm install -g @c4a/context-cli@latest` installs the `context` CLI runtime.
2. `context plugin install` installs the Agent integration into every supported host it detects.
3. **Restart or refresh** your Agent host so it loads the new entries.

```mermaid
flowchart LR
  npm["npm install -g @c4a/context-cli"] --> cli["context runtime"]
  cli -->|context plugin install| hosts["Claude Code / Codex / Cursor"]
  hosts --> entries["/c4a:context and other entries"]
  hosts --> providers["Indexer Provider skills"]
```

A global installation creates the namespaced Context entries and also installs the four built-in Indexer Provider skills (`context-code-indexer`, `context-markdown-indexer`, `context-note-indexer`, `context-sessions-indexer`) **without a namespace** so every host can discover them. Installing a Provider only makes it available; the workflow selects which Providers to use per task.

### Alternative: install the plugin from the plugin marketplace

The [context4ai/context](https://github.com/context4ai/context) repository is itself a plugin marketplace. In **Claude Code** or **Codex**, you can install the `c4a` plugin via the host instead of running `context plugin install`:

```bash
claude plugin marketplace add context4ai/context && claude plugin install c4a@c4a
codex plugin marketplace add context4ai/context && codex plugin add c4a@c4a
```

You still need the CLI (`npm install -g @c4a/context-cli@latest`) installed first, because the plugin delegates workflow execution and bundled Indexers to it. Pick one method per host — both provide the same `c4a` plugin — and use `context plugin install` for Cursor.

<!-- /context:section -->

<!-- context:section id="entries" -->

## What you get

| Entry | Use it to |
| --- | --- |
| `/c4a:context` | Create or continue a knowledge workspace and run production, review, updates, and builds |
| `/c4a:context-plan` | Plan a large project or major update in stages before production |
| `/c4a:context-inspect-search` | Ask questions against knowledge packages or approved workspace knowledge, with cited sources |
| `/c4a:context-repo-content` | Register docs and Skills already maintained in the same repository so Context references rather than duplicates them |

`/c4a:context` is the main production entry for both new and existing workspaces; the other three plan, answer, or register repository content and hand production back to it. You never need to memorize lifecycle commands — describe your goal in plain language. Ordinary coding or design chats never trigger Context automatically; invoke it explicitly or continue an active Context session. See [Commands and Skills](commands-and-skills.md) for host-specific spellings and automatic Skills.

<!-- /context:section -->

<!-- context:section id="local" -->

## Install into one repository only

If you prefer not to touch global host configuration, install entries locally into a single repository:

```bash
context plugin install --local /path/to/repo --agent auto-detect
```

`--local` **requires an explicit `--agent` value**:

| `--agent` value | Where files are installed |
| --- | --- |
| `claude`, `cursor`, `codex` | That host's `.claude`, `.cursor`, or `.agents` directory inside the repo |
| `all` | All three host layouts |
| `auto-detect` | Any of those directories that already exist, falling back to `.agents/skills` |
| `standalone` | All skills written directly to `<path>/skills`, without commands |

Every mode supports `--dry-run`. Refreshing replaces only unmodified managed files; customized entries are preserved and reported as conflicts. Local entries omit the `c4a` plugin namespace. For Claude and Cursor, a local install also copies the `resources/` folders referenced by installed commands (such as routine update and version alignment references) and preserves each command's front matter.

<!-- /context:section -->

<!-- context:section id="verify" -->

## Check the installation

```bash
context --version
context plugin status
```

`context plugin status` inspects global hosts. Both `context plugin status` and `context plugin install` locate the `claude` and `codex` binaries on your shell's `PATH`; if either host shows as missing, verify its command resolves in that shell. Cursor requires no binary on `PATH` because its plugin files are written directly.

Next, open your Agent and invoke `/c4a:context`. If the entry is present but the `context` executable is missing:

- When your host already authorizes upgrading Context to a minimum version, the Agent installs it once, confirms `context --version`, and continues.
- Otherwise, it shows the install command above and stops instead of partially initializing a workspace. Normal `"not found"` responses from Context itself are never mistaken for a missing CLI.

<!-- /context:section -->

<!-- context:section id="versions" -->

## Keep versions aligned

Three components carry a Context version: the `context` CLI, the Context Skill installed in your Agent host (which declares its release version), and the `@c4a/context` SDK in your knowledge workspace. When production starts in a workspace, the Agent checks them once and aligns all three to the latest release on your current major line:

- **CLI:** installed at that exact release.
- **Host Skills:** Skills installed via `context plugin install` are refreshed automatically; host-supplied Skills are left untouched and reported so the host maintainer can update them.
- **Workspace SDK:** bumped and installed; `package.json` and its lock file are committed together in your next delivery (not in a stray commit). If a routine update finds no knowledge changes, the SDK upgrade ships on its own as a patch version so the workspace stays current. Both `context status` and `context version inspect` flag a workspace SDK older than the CLI.
- **Workspace-pinned CLI:** when a workspace also pins `@c4a/context-cli`, its `./node_modules/.bin/context` is authoritative — the Agent runs every workflow command with it and aligns it alongside the SDK.

> **Major upgrades are never silent:** When a newer major version exists, the Agent shows both latest releases, what changes, expected workspace impact, and a recommendation, then waits for your decision. Nothing is ever downgraded; if the release list cannot be fetched, the Agent reports it once and continues with your current versions.

Next: [Quick Start](quick-start.md).

<!-- /context:section -->
