---
title: 发布说明
description: 近期 Context 与 Agent Graph 版本有哪些变化、升级时哪些变化需要处理，以及完整的变更日志在哪里。
translation:
  locale: zh-CN
  artifact_ref: sha256:6633b4690c3eb582de872f2146b3f64e4a9875065aaadf45701e590516810fd8
  source_digest: 4bd77c690f21a8bc40808b370225334b2169d10d1c8f922e570ce4a102665fbd
  translated_at: 2026-11-30T05:19:52.079Z
---

# 发布说明

<!-- context:section id="overview" -->
这里按读者和 Agent 能感知到的变化，汇总近期的产品版本。完整历史见 [Context CHANGELOG](https://github.com/context4ai/context/blob/main/CHANGELOG.md) 和 [Agent Graph CHANGELOG](https://github.com/context4ai/agent-graph/blob/main/CHANGELOG.md)。“更多”菜单里本站自己的 **Changelog** 是另一回事：它列出的是这套文档的版本，而不是产品版本。

升级 Context 时，运行与首次安装相同的两条命令——`npm install -g @c4a/context-cli@latest` 和 `context plugin install`——然后重启 Agent 会话；也可以在下次开始生产时让 Agent 来做。参见 [安装](../getting-started/installation.md#versions)。进行中的知识工作区不需要迁移步骤：下一次 `context status` 会为升级后的 CLI 返回新的 Route，任务恢复时也会保留工作流的读取回执。
<!-- /context:section -->

<!-- context:section id="context-0808" -->
## Context 0.7.102 至 0.7.108（2026-11-24 至 2026-11-30）

**保持知识最新**

- 已登记的仓库可以通过 Source Graph 读取，不再需要本地检出：把 `CONTEXT_SOURCE_MODE` 设为 `remote` 或 `auto` 后，更新、修订、校验和状态查询远程读取已登记的提交，引用和结果与检出相同；默认的 `local` 模式不变。Agent 通过 Source Graph MCP 工具授权一次，命令行在工作区中保存一个临时只读令牌（0.7.107）。参见[更新知识](../../sop/updates-and-versions/updating-knowledge.md)。
- 刷新多个已登记来源时先评估规模，再按需求分批运行，大仓库单独成批；除最后一批外都跳过版本记录，整次刷新只记录一个版本（0.7.106 – 0.7.108）。例行更新按同样的步骤进行，要求只做更正时不添加新主题（0.7.106）。参见[设置例行更新](../../sop/updates-and-versions/scheduled-updates.md)。
- 登记仓库提交时先检查：输错的 SHA 会被拒绝；在远程模式下，Source Graph 必须能读取该提交，或有分支或标签指向它（0.7.108）。参见[代码仓库](../../sop/registering-sources/code-repositories.md)。
- 更新能读取保存在工作区之外的检出中的引用，说明保留的引用为什么无法解析，批量预览会在提交前报告过期的引用；`context update --schema` 输出更新的输入格式（0.7.106）。

**站点与知识包**

- `kbPackage` 支持 `rules`，决定哪些 `standards` 和 `test` 文章作为规则交给 AI 工具、哪些始终生效、规则可以多大；构建会报告过大的规则，由你决定如何处理（0.7.104）。参见[知识包](../../sop/outputs-and-sites/knowledge-packages.md)。
- 网站构建会检查自定义页面中的内部链接和锚点；其他团队的知识作为带版本的来源跟随，而不是复制到自定义页面（0.7.103）。参见[定制页面与主题](../../sop/outputs-and-sites/page-and-theme-customization.md)。

**飞书来源**

- 超时或遇到网关错误的资源会自行重试，不中断文档；重试会保留已保存的资源，只下载缺少的部分；附件和画板可以只保留引用（0.7.105）。生产阶段只等待自己需要的文档（0.7.103）。参见[飞书文档](../../sop/registering-sources/lark-documents.md)。

**安装**

- `context status` 和 `context version inspect` 会报告比命令行旧的工作区 SDK；升级与锁文件一起提交，例行更新没有知识变化时则单独交付（0.7.103）。参见[安装](../getting-started/installation.md)。
- `context source add repo` 会替换指向已不存在的检出的链接（0.7.102）。
<!-- /context:section -->

<!-- context:section id="context-0801" -->

## Context 0.7.100 与 0.7.101（2026-11-16 至 2026-11-24）

**接入已有知识**

- `context-plan` 每次都用同样的方式调研已有知识资料集：与你确定目的和约束，识别每个资料集的类型和真实上游，抽样核对其中的说法与代码是否一致，为每个资料集的接入方式打分，并用内置模板生成结论先行的调研报告（0.7.101）。参见[分阶段规划大型项目](../../sop/planning-and-production/planning-large-projects.md)和[迁移已有知识库](../../sop/practices/migrating-a-knowledge-base.md)。
- 文档来源可以跟随其他团队按版本发布的内容：你把确切版本安装为文件，Context 在快照中记录来源和版本，站点链接到该版本。来源还可以保留文件夹和链接的图片、把 JSON 或 YAML 文件作为文档采集，并在原文归档后冻结。链接图片损坏或过大时，现在会报告为资源缺口，而不会中断采集（0.7.101）。参见[按版本发布与即将归档的资料](../../sop/registering-sources/versioned-external-content.md)。
- 需求可以设置把页面原样纳入：文章保留原有标题、章节、顺序和措辞，与代码矛盾的段落作为修订建议，由你在审核报告中决定（0.7.101）。参见[原样纳入页面](../../sop/review-and-revision/keeping-pages-as-written.md)。

**站点与知识包**

- 知识地图中的分组可以隐藏：它不出现在网站菜单和“全部文章”列表中，但保留在知识包和 LLM Docs 里，适合只由知识包承载的内容（0.7.101）。参见[文档站](../../sop/outputs-and-sites/documentation-sites.md#navigation)。

**修复**

- 在尚无需求的新工作区中，第一步的资源命令不再因“workflow revision is invalid”而失败（0.7.100）。
- 在有大量来源未检出的工作区中更新单个仓库时，每个无法读取的来源只列出一次，使更新指令保持精简；知识地图调整会报告地图自身的输入错误（0.7.101）。

<!-- /context:section -->

<!-- context:section id="context-0799" -->

## Context 0.7.95 至 0.7.99（2026-11-08 至 2026-11-13）

**让知识保持最新**

- `context update --pending` 会下载部分克隆中还没有的被引用文件内容，每个来源一次；下载不了时会停下，并说明来源、文件数和原因。带显式输入文件的更新只读取检出中已有的内容（0.7.95）。见[更新知识](../../sop/updates-and-versions/updating-knowledge.md)。
- 来源更新会按目录列出没有任何已批准页面引用的变更文件，新模块和接口也会被评估；例行更新会把其中的长期知识写进已有页面，或每次运行最多写五个新页面（0.7.95）。见[设置例行更新](../../sop/updates-and-versions/scheduled-updates.md)。
- 例行更新会进入宿主指定的工作区，必要时先克隆，从不新建工作区，并在任何其他步骤之前说明生效的审核、发布和时间设置（0.7.95）。它的任务内容现在以一行点名 Context 技能的普通文字开头，而不是斜杠命令，因为有些调度器会展开开头的命令并丢掉后面的设置；请更新已有的定时任务。
- 耗时较长的 Git 拉取和克隆只要 Git 还在显示进度就会继续，约五分钟没有进度时停止，最长 30 分钟（0.7.97）。见[代码仓库](../../sop/registering-sources/code-repositories.md#clones)。

**审核与修订**

- 预览和提交会一次列出页面或生产阶段文章的所有引用问题，处理某个来源版本的修订不能保留该版本已无法确认的引用，结果会列出章节不再携带的引用（0.7.95 – 0.7.97）。采集缺口不能被引用，它周围已采集的文字可以（0.7.97）。见[修订页面](../../sop/review-and-revision/revising-a-page.md)。
- 仍有草稿等待审核时 `context version record` 会拒绝执行，已进入远端默认分支的版本不会再被提议复用，交付后只改动知识地图的变更会记录为补丁版本并直接构建（0.7.96 – 0.7.97）。见[版本、Changelog 与恢复](../../sop/updates-and-versions/versions-and-changelog.md)。

**飞书来源**

- 使用 Bot 身份时，Bot 打不开的文档（错误码 3380004）会改以你的身份重新读取；采集报告会记录身份和原因，在文档重新采集之前，`context status` 会一直显示这次回退及其风险（0.7.98）。见[飞书文档](../../sop/registering-sources/lark-documents.md#identity)。
- 读取身份打不开源文档的同步块会成为权限缺口，并说明如何补上；刷新修订版本未变的文档时会保存快照并列出每一处降级（0.7.97）。

**回滚任务**

- 工作区有未完成的生产阶段时，`context task rollback` 也能完成，预览会说明该阶段是丢弃还是保留；回滚之后才准备的阶段会保留，回滚取消的已请求部分交付会被列出（0.7.99）。见[CLI 命令](../reference/context/cli-commands.md#tasks)。

**安装**

- 本地安装插件时也会安装命令所链接的 `resources/` 目录，并保留每个命令的 front matter；固定了自己 CLI 的工作区会用它运行工作流命令；当你在对话中要求生产、更新、修订、发布或恢复知识时，入口技能就会启动（0.7.96）。见[安装](../getting-started/installation.md#local)。
- 把命令行输出交给提前结束读取的程序时，命令行不再崩溃（0.7.97）。

<!-- /context:section -->

<!-- context:section id="context-0793" -->

## Context 0.7.83 至 0.7.94（2026-10-24 至 2026-11-08）

**让知识保持最新**

- 例行更新：定时运行的 Agent 检查所有已登记来源，分批更新有变化的内容，最后统一发布一次，并汇报需要你处理的事项。见[设置例行更新](../../sop/updates-and-versions/scheduled-updates.md)。
- 更新只询问引用文字已对不上的页面；只是移动了位置的引用会自动跟随，重新固定版本的仓库无需再说明变更即可处理——来源检出还没有新 commit 时会先拉取。见[更新知识](../../sop/updates-and-versions/updating-knowledge.md)。
- 飞书文档的新副本不完整时，保留上一份完好的副本。见[飞书文档](../../sop/registering-sources/lark-documents.md)。
- 可以把单个文档恢复到更早的采集版本。见[版本、Changelog 与恢复](../../sop/updates-and-versions/versions-and-changelog.md)。

**审核与修订**

- 批准前追加的修改会并入正在进行的审核；多个修订页面在提交前一起检查；批准后的纯机械性修正无需再次审核。见[修订页面](../../sop/review-and-revision/revising-a-page.md)。
- 可以在进行中的审核里下线页面，删除任何内容之前报告会先展示计划结果。见[大规模重组](../../sop/review-and-revision/reorganizing-at-scale.md)。
- 审核报告以工作区语言打开，有“上一页”“下一页”按钮，并列出所有导航变化；每个批准的批次都保留一份报告副本。见[阅读审核报告](../../sop/review-and-revision/reading-review-reports.md)。

**安装与版本**

- 宿主允许升级 Context 时，缺少的命令行会自动安装一次；命令行、Context 技能和工作区的 SDK 保持在你当前版本线的最新正式版。见[安装](../getting-started/installation.md#versions)。

**知识包与站点**

- 知识包共用一个查询技能，它会检索所有已安装的 Context 知识包，并沿每个页面的来源追溯到记录的代码或文档。见[在 Agent 中使用知识包](../../sop/querying-knowledge/using-packages-in-agents.md)。
- 网站文章末尾附有来源地图。见[文档站](../../sop/outputs-and-sites/documentation-sites.md)。
- 已删除页面的译文会自动清理；链接到其他页面的某一节时使用章节 ID，各语言都能定位。见[多语言站点](../../sop/outputs-and-sites/multilingual-sites.md)。
- 放在更大仓库子目录中的知识工作区，只在自身目录内比较版本。见[版本、Changelog 与恢复](../../sop/updates-and-versions/versions-and-changelog.md)。
- 大型知识工作区中的状态查询、更新和页面提交更快了。

<!-- /context:section -->

<!-- context:section id="context-0782" -->
## Context 0.7.81 和 0.7.82（2026-10-22 至 2026-10-23）

**登记 monorepo 中的包**

- 仓库来源可以用相对仓库根目录的 `subpath` 指定其模块目录：既可以作为 `context source add batch` 中仓库条目的 `subpath` 字段，也可以使用 `context source add repo --subpath <dir>`。因此，一个包可以只凭仓库的 `remote` 和固定的 `ref` 登记，无需任何检出；也可以用检出根目录加包目录来登记（0.7.81）。
- 把 `local` 指向检出中的某个目录时，仍由它自行决定范围；若 `subpath` 指定了不同的目录，会被拒绝，而不是悄悄覆盖。绝对路径和用 `..` 离开仓库的路径会被拒绝，`.` 表示仓库根目录。
- 批量登记中如果某个条目带有 Context 不接受的字段，错误信息现在会列出该类条目接受的字段，Agent 一次即可修正。来源采集指引直接说明了登记字段，不再要求 Agent 自行查找命令结构。

**网站导航**

- 网站侧边栏和分区落地页在每一层都遵循知识地图的顺序。文章和目录可以交错排列，例如先放概览和快速上手，再放「指南」目录和「参考」目录；早期版本总是把目录移到同级文章之前（0.7.82）。
- 在分区落地页上，每个目录是一张卡片，连续的独立文章在它们于知识地图中的位置合并为一张卡片。知识地图本来就把目录排在前面的站点，升级后看起来不变。
<!-- /context:section -->

<!-- context:section id="context-0780" -->
## Context 0.7.72 至 0.7.80（2026-10-15 至 2026-10-21）

**更新与修订**

- 结算来源更新或修订队列后，`knowledge/structure.yaml` 不再处于过期状态。此前，重新定位的引用或推进的仓库内容引用会保留旧的输入哈希，因此 `verify` 会一直报告 "Structure is stale; run Close"，直到再次运行 Close。
- 在没有本地来源区域缓存的机器上（例如全新克隆）也能重新定位引用：对于仓库来源，Context 会从上一次结算的提交读取被引用的区域，并且只有在它仍与记录的摘要一致时才使用；否则保留该引用并像以前一样报告。
- 当仓库检出与固定的 ref 不一致时，指定了 `processed_version` 的来源更新会返回错误，并且不再遗留工作区写锁。
- `repo-content:` 引用发生变化或无法确认的保留页面，现在会列在更新的 `reference_warnings` 中。它们的引用仍会重新签名到当前仓库文本，因此要从这份回执中找到它们。

**安装与站点**

- `context plugin install` 和 `context plugin status` 会在运行它们的 shell 继承的 `PATH` 上查找 `claude` 和 `codex` 命令，并安全地为可执行文件名加引号（0.7.73）。
- 包输出指南现在说明，网站默认以浅色模式打开，直到读者切换，而不是跟随操作系统。

**性能**

- 在同一命令及其进程内的工作流步骤中，Markdown 链接解析会通过一个独立的有界缓存复用。文件新鲜度和工作流权限检查不变，也没有后台服务或跨进程缓存（0.7.80）。
<!-- /context:section -->

<!-- context:section id="context-0771" -->
## Context 0.7.70 与 0.7.71（2026-10-14）

**安装**

- Claude Code 和 Codex 也可以把 context4ai/context 仓库添加为插件市场来安装 `c4a` 插件；CLI 仍从 npm 安装。安装说明在 Node.js 20 旁列出了 Bun，因为知识工作区使用 `bun install` 安装依赖。参见 [安装](../getting-started/installation.md)。

**修订与更新**

- 修订时省略 `references` 的章节会保留已验证的引用；列出引用则会按任务来源重新确认。引用可以用 Markdown 标题或精确引文定位，一个片段最多可引用三个来源文件中的区域，总计八个区域。较早的 CLI 无法读取片段中超过三个区域的结构。
- 被拒绝的引用和不完整的来源更新决定会作为用户输入问题报告，指明片段、输入路径以及允许的来源或页面。修订需要超出其范围的来源时，会说明如何登记该来源、在 `src/indexers.yaml` 中将其关联到需求，并运行 `context task adjust`；新增来源对队列中其余页面仍可引用。
- 来源更新收尾时，保留页面中仅位置移动的引用会被重新定位。被引用文本已变化或无法确认的保留页面会列在 `reference_warnings` 中，待更新队列完成后用 `context revise` 修正。

**翻译**

- `translate prepare` 改为增量方式：每篇待翻译文章都会得到一份草稿——过期的现有译文，或缺失时的已批准原文；当 Git 历史中保有其翻译所依据的版本时，还会附带 `source_diff`。编辑过的草稿会被保留，成功提交后草稿会被删除。译文不再保存 `source_parts`。
- `text`、`txt` 和 `plaintext` 代码块中的说明文字可以翻译。页内和跨页锚点会保持读者的语言，阅读页还会把每个片段 ID 暴露为锚点。

参见 [修订页面](../../sop/review-and-revision/revising-a-page.md)、[更新知识](../../sop/updates-and-versions/updating-knowledge.md) 和 [多语言站点](../../sop/outputs-and-sites/multilingual-sites.md)。
<!-- /context:section -->

<!-- context:section id="context-0767" -->
## Context 0.7.63 至 0.7.67（2026-10-13 至 2026-10-14）

**知识网站**

- 无论系统配色如何，站点都以浅色模式打开。读者的浅色／深色和语言选择默认按源（origin）记住，因此同一源下的站点共享这些选择。
- `context build` 不再比对被引用的来源区域，因此发布构建不需要已登记来源的检出副本；发布前请运行 `context verify`。
- 文章中的行内代码如果是被引用仓库的文件、其中某个目录或此类目录的唯一名称，会链接到记录版本中的对应路径；未被引用或有歧义的名称保持纯文本。
- 分区落地页把每个一级分组显示为卡片。带 `position: "start"` 的 `site.nav` 链接显示在各分区之前，不属于任何分区的页面不显示侧边栏，首页会高亮指向当前页的导航链接，而不是第一个分区。
- 主页横幅等自定义插槽在深色模式下不再塌陷，折叠的更新日志卡片会把长标题截断显示在一行内。

参见 [文档站](../../sop/outputs-and-sites/documentation-sites.md)。
<!-- /context:section -->

<!-- context:section id="context-0762" -->
## Context 0.7.62（2026-10-13）

- 被“更多”菜单项指向的已批准文章不再需要出现在知识地图中：知识包构建、知识地图调整和结构批准都接受这类文章，审核报告也不再把它们列为未放置。
- 仓库 README 以及贡献、支持和开发指南都链接到本文档站点，并介绍 Context 生态。
<!-- /context:section -->

<!-- context:section id="context-0761" -->
## Context 0.7.61（2026-10-12）

**知识站点**

- 读者保存的浅色或深色选择从首次绘制起生效，页面加载时不再先闪现系统配色。
- 某个读者语言未设置的首页字段，会沿用站点自身首页的标题、标语、描述和操作按钮，而不是回退到默认值。
- 访问不存在的地址时，显示居中的 404 页面，使用读者的语言，并提供返回首页的链接。
- 图表在离线审核和站点中都一次渲染完成；连线标签字号更小、居中压在所标注的连线上，子图标题不再贴住边框。

**规划**

- 大范围版本更新时，先按 Git 对象 ID 比较被引用的仓库文件再读取内容，并在部分克隆中一次性批量拉取对象，避免长时间卡顿。
<!-- /context:section -->

<!-- context:section id="context-0760" -->
## Context 0.7.60（2026-10-08）

**多语言站点**

- `site.locales` 让一个站点以多种语言发布。译文存放在 `translations/<tag>/` 下，记录它译自哪个已批准版本，过期或缺失时显示提示。
- `context translate status|prepare|submit|skip` 会校验章节、代码块和链接；翻译是记录版本之前的一个知识工作区 Route 步骤，并计入知识包的新鲜度，同时新增 `translation` Changelog 触发项。

**站点导航**

- `site.nav`、`site.more` 和 `site.socialLinks` 用于添加顶部链接、“更多”菜单条目和社交图标。“更多”菜单条目可以指向放在知识地图之外的已批准文章——本页就是这样——以根目录开头的路径还可以链接到同一域名下的兄弟应用。

参见 [多语言站点](../../sop/outputs-and-sites/multilingual-sites.md) 和 [文档站](../../sop/outputs-and-sites/documentation-sites.md)。
<!-- /context:section -->

<!-- context:section id="context-0750" -->
## Context 0.7.50（2026-10-03）

**同仓库内容**

- 登记仓库自身的文档和自编 Skill，不把正文复制进知识，并维护安全的相对符号链接入口；参见 [同仓库文档](../../sop/registering-sources/same-repository-docs.md)。
- 证据插件以及本地或远程查询都能识别这类引用，包括符号链接索引覆盖不完整的情况。

**证据与构建**

- 证据保留历史上的仓库路径和提交，能发现文档区域的位置移动，也能察觉 Skill 目录中任意位置的变化。
- 可选的仓库入口页、原始来源链接、本地化导航和离线构建回退。
- 无效的登记只作为提示并给出修复指引；无效的构建输入会被拒绝，且不会替换上一次的输出。
<!-- /context:section -->

<!-- context:section id="context-074x" -->
## Context 0.7.40 – 0.7.43（2026-09-29 至 2026-10-01）

这几个版本让远程代码证据成为日常查询的一部分：

- **0.7.40**——查询在获取本地不可用的来源之前，可以先在记录的仓库基线上使用可选的只读远程代码证据，同时保留固定提交、返回的行范围、部分批量结果和权限边界。
- **0.7.42**——无需检出仓库即可远程读取已批准的知识和记录的代码证据。CLI 内置一个只读的仓库 Wasm 插件，为读取结果附上章节证据和指向具体提交的源码 URL，通过 `context evidence install` 或在初始化知识工作区时安装。
- **0.7.43**——插件升级到 ABI 2，为每个读取项附上紧凑的引用而不替换其内容；远程查询指引改为遵循有界的默认读取、仅文件搜索和按文件的匹配上限。

本地和离线检索始终可用。参见 [选择 Context 读取代码的方式](../../sop/source-graph/connecting.md#choose-how-context-reads-code)。
<!-- /context:section -->

<!-- context:section id="context-0735" -->
## Context 0.7.35 – 0.7.36（2026-09-22）

- **大型项目规划。** `context-plan` Skill 负责调研项目或大范围的来源更新，每次把一个阶段交给生产，并依靠 Git 中的计划恢复进度。建议每个阶段三十篇文档、最多五十篇，每个阶段只新调研一个仓库；大范围发现需要确认范围，超过五百篇文档需要人工介入。参见 [规划大型项目](../../sop/planning-and-production/planning-large-projects.md)。
- **委托审核。** 任务可以委托计划审核和文章审核，同时人工审核仍是默认方式，授权边界保持不变；参见 [托管模式与审核策略](../../sop/planning-and-production/managed-mode-and-review-policy.md)。
- **文档采集。** 在线文档快照可以脱离知识工作区先抓取、之后再导入；目录发现可以断点续跑，登记以暂存方式进行，支持检查点、状态查询、重放和取消。
- **审核报告**会列出未放入导航的文章，并给出导航恢复指引。

0.7.35 之前的版本见完整的 CHANGELOG。
<!-- /context:section -->

<!-- context:section id="agent-graph" -->
## Agent Graph

<strong>0.3.1（2026-10-13）</strong>把脚手架、模板和示例中的 `compatibility.agentGraph` 范围提高到 `^0.3.0`，补充了 0.3.0 Resource 协议的迁移说明，并让仓库中的各指南链接到本站。

<strong>0.3.0（2026-08-31）</strong>对 Provider 作者是一个不兼容版本。原来的 Resource v1/v2 划分被三个相互独立的 v1 协议取代——文件、Graph-action 和 Host-action 三类资源及其位置——原有的 `agent-graph.resource.v1`、`.v2`、`agent-graph.resource-location.v1` 和 `.v2` 标识被移除。Host Action 的输入、输出和恢复接口不变，但每种物化授权现在都在序列化的 Route 和 SDK 类型中明确写出。按 [版本迁移](../reference/agent-graph/migration.md) 重命名现有 Provider 中的协议。

0.2 系列构建了 0.3.0 所重命名的契约：

| 版本 | 主要新增 |
| --- | --- |
| 0.2.7 | 由宿主物化的资源，带版本化的输入输出 schema，以及调度前的 Provider 校验 |
| 0.2.6 | 由 Gate 持有的委托执行策略 |
| 0.2.5 | 把感知生命周期的证据作为普通的、绑定修订号的 Facts |
| 0.2.3 | 当前会话中的资源读取回执 |
| 0.2.1 – 0.2.2 | Gate 解决动作和只读的 Gate 检查动作 |
| 0.2.0 | 基于 Facts 的路由契约和由目录支撑的原因码 |

0.1.0（2026-07-22）发布了最初的规范、SDK、CLI、schema、模板和示例。这些术语的含义见 [核心模型](../../architecture/agent-graph/core-model.md)。
<!-- /context:section -->
