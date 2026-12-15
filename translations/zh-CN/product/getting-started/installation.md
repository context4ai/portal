---
title: 安装
description: 为 Claude Code、Codex 或 Cursor 安装 Context CLI 和 Agent 插件，并确认 Agent 能看到各个入口。
translation:
  locale: zh-CN
  artifact_ref: 8b33d042-c5e4-45aa-9a23-a99f9cf50caa
  source_digest: 6039eef580830a0da4ecd308ff9ffe3035184209b575f48e5b740bb03be2fa64
  translated_at: 2026-12-15T11:56:37.347Z
---

# 安装

<!-- context:section id="prerequisites" -->
## 准备工作

每台机器（或远程 Agent 环境）只需安装一次 Context，无需按项目重复安装。前置条件：

- **Node.js 20+** 与 npm
- **[Bun](https://bun.sh)**——新建知识工作区在初始化后会立即用 `bun install` 安装依赖
- **至少一个 Agent 宿主：** Claude Code、Codex 或 Cursor
- **读取权限：** 能访问计划整理成知识的仓库与文档

> **运行方式：** Context 在本机运行，CLI 自身从不调用 LLM。阅读与写作由宿主中的 Agent 完成，`context` CLI 负责确定性工作（观察工作区、采集来源、索引代码、校验证据、应用审核和构建产物）。
<!-- /context:section -->

<!-- context:section id="install" -->
## 安装 CLI 和插件

```bash
npm install -g @c4a/context-cli@latest
context plugin install
```

1. `npm install -g @c4a/context-cli@latest` 安装 `context` 运行时。
2. `context plugin install` 把 Agent 集成安装到本机检测到的所有受支持宿主。
3. **重启或刷新** Agent 宿主，加载新入口。

```mermaid
flowchart LR
  npm["npm install -g @c4a/context-cli"] --> cli["context 运行时"]
  cli -->|context plugin install| hosts["Claude Code / Codex / Cursor"]
  hosts --> entries["/c4a:context 等入口"]
  hosts --> providers["Indexer Provider 技能"]
```

全局安装会创建带命名空间的 Context 入口，并同时以**无命名空间**形式安装四个内置 Indexer Provider 技能（`context-code-indexer`、`context-markdown-indexer`、`context-note-indexer`、`context-sessions-indexer`），让所有宿主都能发现它们。安装 Provider 只是让它可用；具体选用哪些 Provider 由工作流按任务决定。

### 替代方式：从插件市场安装插件

[context4ai/context](https://github.com/context4ai/context) 仓库本身就是一个插件市场。在 **Claude Code** 或 **Codex** 中，可以直接通过宿主安装 `c4a` 插件，代替运行 `context plugin install`：

```bash
claude plugin marketplace add context4ai/context && claude plugin install c4a@c4a
codex plugin marketplace add context4ai/context && codex plugin add c4a@c4a
```

仍需先安装 CLI（`npm install -g @c4a/context-cli@latest`），因为插件会把工作流与内置 Indexer 交给它执行。每个宿主二选一即可——两种方式提供同一个 `c4a` 插件；Cursor 请使用 `context plugin install`。
<!-- /context:section -->

<!-- context:section id="entries" -->
## 安装后得到什么

| 入口 | 用途 |
| --- | --- |
| `/c4a:context` | 创建或继续知识工作区，执行生产、审核、更新与构建 |
| `/c4a:context-plan` | 在生产前分阶段规划大型项目或大范围更新 |
| `/c4a:context-inspect-search` | 基于知识包或知识工作区中已批准的知识提问，并附带来源 |
| `/c4a:context-repo-content` | 登记同一仓库中已维护的文档和 Skill，让 Context 直接引用而非重复生产 |

`/c4a:context` 是新建和已有工作区的主生产入口；另外三个负责规划、提问或登记仓库内容，并在需要生产时交回给它。你无需背诵生命周期命令，用日常语言描述目标即可。普通编码或设计对话不会自动触发 Context，必须显式调用或在已有 Context 会话中继续。各宿主的写法和自动运行的 Skill 见 [命令与技能](commands-and-skills.md)。
<!-- /context:section -->

<!-- context:section id="local" -->
## 只安装到单个仓库

如果不想修改全局宿主配置，可以把入口只安装到单个仓库：

```bash
context plugin install --local /path/to/repo --agent auto-detect
```

`--local` **必须显式指定 `--agent`**：

| `--agent` 取值 | 安装位置 |
| --- | --- |
| `claude`、`cursor`、`codex` | 安装到仓库内对应的 `.claude`、`.cursor` 或 `.agents` 目录 |
| `all` | 同时安装这三种宿主布局 |
| `auto-detect` | 安装到上述目录中已存在的路径，都不存在时回退到 `.agents/skills` |
| `standalone` | 把所有技能直接写入 `<path>/skills`，不包含命令 |

每种模式都支持 `--dry-run`。刷新只替换未改动的托管文件；自定义过的入口会保留并报告冲突。本地安装的入口不带 `c4a` 命名空间。对于 Claude 和 Cursor，本地安装还会复制命令链接到的 `resources/` 目录（如例行更新和版本对齐参考），并保留每个命令的 front matter。
<!-- /context:section -->

<!-- context:section id="verify" -->
## 检查安装结果

```bash
context --version
context plugin status
```

`context plugin status` 用于检查全局宿主。它和 `context plugin install` 都会在当前 shell 的 `PATH` 上查找 `claude` 和 `codex` 命令；若提示缺失，请先确认对应命令在该 shell 中可解析。Cursor 无需 `PATH` 命令，插件文件会直接写入。

接着打开 Agent 并调用 `/c4a:context`。如果入口存在但缺少 `context` 可执行文件：

- 当宿主已允许 Agent 将 Context 升级到最低版本时，Agent 会安装一次，验证 `context --version` 后继续；
- 否则会展示上面的安装命令并停止，避免把工作区初始化到一半。Context 自身正常的 `"not found"` 提示不会被误判为缺少 CLI。
<!-- /context:section -->

<!-- context:section id="versions" -->
## 保持版本一致

有三处携带 Context 版本：`context` CLI、安装在 Agent 宿主中的 Context 技能（入口声明随哪个版本发布），以及工作区依赖的 `@c4a/context` SDK。在工作区启动生产时，Agent 会统一比对一次，并将三者对齐到当前主版本线的最新正式版：

- **CLI：** 安装为该确切版本；
- **宿主技能：** 通过 `context plugin install` 安装的技能会自动刷新；宿主内置提供的技能保持原样并报告出来，方便宿主维护者更新；
- **工作区 SDK：** 提升版本并安装，`package.json` 与锁文件随下次交付一并提交（不单独提交）。若例行更新无知识变更，SDK 升级会单独作为一个补丁版本交付，防止工作区落后。`context status` 和 `context version inspect` 会提示落后于 CLI 的 SDK；
- **工作区锁定 CLI：** 当工作区同时固定了 `@c4a/context-cli` 时，以 `./node_modules/.bin/context` 为准——Agent 用它运行全部工作流命令，并与 SDK 一起对齐版本。

> **跨主版本绝不静默升级：** 出现新主版本时，Agent 会展示新旧主版本的最新版本号、变更内容、对工作区的预期影响和建议，等待你做决定。任何组件都不会被降级；如果无法拉取发布列表，Agent 只报告一次并继续使用现有版本。

下一步：[快速开始](quick-start.md)。
<!-- /context:section -->
