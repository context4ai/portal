# Changelog

## 0.19.0 — 2026-12-16

### Documentation readability overhaul, navigation reorganization, and UI guides

- Rewrote 55 guides across Getting Started, FAQ, Sources, Planning, Review, Outputs, Querying, Updates, Knowledge Service, Indexers, Practices, Source Graph and Agent Graph for faster scanning, leaving option-level detail to Reference; Chinese pages updated.
- Merged LLM Docs into Documentation Sites (#llm-docs), retired its page and updated homepage scenario links.
- Reorganized navigation along the reader workflow: Adding Sources first, Source Graph deployment and operations split out, Benchmarks under How It Works, specifications under Reference, duplicate Large Projects entry removed.
- Added three illustrations of the work-start report, review report and site source map.
- Review corrections: Agent Graph JSON errors need --format json; Source Graph is preferred before local checkouts; evaluation prompt points to the new groups; snapshot limits apply per path group; unsupported claims removed.
- Upgraded the workspace to @c4a/context and @c4a/context-cli 0.7.111: Source Graph pages no longer require the MCP server name context-sourcegraph, since the query Skill uses any read-only knowledge-source MCP the host configures.

Trigger: other: Site-wide readability polish, navigation reorganization and illustrations; repair: Pre-merge review of the rewrite found changed facts and an inaccurate illustration; dist: Workspace SDK and CLI upgraded to Context 0.7.111
User: qiansc (git)

## 0.18.1 — 2026-12-01

### Knowledge Evaluation vs Anthropic Wiki: answering detail and knowledge size

- Why Context answers read less breaks tool calls and reading down by model with a chart: the gap is largest with Haiku, because Context searches the knowledge directly while the wiki starts from a 40.7 KB index and reads the red-flag digest; the advantage is cost and speed, not accuracy.
- New section, As the knowledge base grows: a table and chart of the current knowledge on both sides, and reasoning, labelled as such, about how an index-first wiki grows with the knowledge base, especially with code. How the evaluation was run adds a note about time. Chinese translation updated.

Trigger: note: Benchmark note adds answering detail, knowledge size and a note about time
User: qiansc (git)

## 0.18.0 — 2026-12-01

### New page: Knowledge Evaluation vs Anthropic Wiki

- New evaluation page, Knowledge Evaluation vs Anthropic Wiki: Context against the knowledge wiki from Anthropic's Managed Agents quickstart on the same documents, questions, models and judge, explaining the background, how it was run, the results (accuracy, error kinds, answer and build cost and time) and why the sides differ; it links the benchmark website, the knowledge site Context built and the repository.
- The navigation adds the page after Knowledge Evaluation vs LLM-Wiki, the homepage results add a "vs Anthropic" link, and the Chinese translation is added.

Trigger: note: New public benchmark: Context vs Anthropic Wiki; navigation: Navigation adds the evaluation page
User: qiansc (git)

## 0.17.11 — 2026-12-01

### Evaluation page becomes Knowledge Evaluation vs LLM-Wiki

- The evaluation page is retitled Knowledge Evaluation vs LLM-Wiki: the opening defines an LLM-Wiki and states that the page compares an existing LLM-Wiki knowledge base with a Context knowledge base; figures, structure and links are unchanged, and the baseline is spelled LLM-Wiki throughout.
- The navigation title and the eight pages that link to the evaluation use the new title; the homepage results link reads Knowledge Evaluation vs LLM-Wiki and the baseline label reads LLM-Wiki.
- Chinese translations are updated to match.

Trigger: repair: Reframe and retitle the evaluation page ahead of further comparisons; navigation: Navigation title updated
User: qiansc (git)

## 0.17.10 — 2026-11-30

### Source Graph remote reads, tokens and the npm CLI

- Search answers commits without their own index (nearby index plus changed files, the branch's last indexed head, or a scan; Meta.Hybrid / Meta.Unindexed), and contents-only preparation, also by readers, is described in Pinned Search and Reads, Query Syntax, Operations and Registering Repositories.
- HTTP and MCP add the remote-read routes (names-only diff, raw blob and batches, scope availability, directories), prepare kind content, authorize\_cli with temporary read-only tokens and the updated toolsets; Sign-in and Permissions states that keys act as their owner, with tag scopes.
- The sourcegraph CLI from npm and the agent Skill are covered in CLI, Connecting and What Is Source Graph; Configuration and Self-Hosting add new settings, the Git reader pool, trusted proxies, the MongoDB database name and robots.txt; registration checks that a repository can be fetched.

Trigger: module: Source Graph source moved from e670b1c to 386f416
User: qiansc (git)

## 0.17.9 — 2026-11-30

### Context 0.7.102 to 0.7.108

- Updating Knowledge explains refreshing several sources in batches that record one version, and updating without a checkout by reading registered repositories through Source Graph (CONTEXT\_SOURCE\_MODE, authorize\_cli); Routine Updates, Planning Large Projects and Evidence for Context follow the same rules.
- Registering a repository commit is checked first (Code Repositories, CLI Commands with --source-mode, update --schema, source sourcegraph-auth and --allow-unverified-ref).
- Knowledge Packages, Project API and Knowledge Collections describe kbPackage.rules for Agent rule folders; Documentation Sites and Customizing Pages and Themes cover link and anchor checks on custom pages and map changes through task adjust.
- Lark Documents covers resource retries, reuse of saved resources and reference-only attachments and whiteboards; Installation covers committing the SDK with its lock file; Release Notes add Context 0.7.102 to 0.7.108; other pages cite the moved source lines.

Trigger: module: Context source moved from 0.7.101 (b319dd2) to 0.7.108 (faab591)
User: qiansc (git)

## 0.17.8 — 2026-11-29

### Context SDK upgraded to 0.7.107

- Context SDK and CLI upgraded to 0.7.107 (knowledge can be updated without cloning when repositories are registered on a Sourcegraph site: CONTEXT\_SOURCE\_MODE defaults to local; auto/remote read the registered commits remotely after authorizing a temporary read-only token through MCP); knowledge content unchanged.

Trigger: dist: upgrade with the Context 0.7.107 release
User: qiansc (git)

## 0.17.7 — 2026-11-28

### Context SDK upgraded to 0.7.106

- Context SDK and CLI upgraded to 0.7.106 (source updates read repository checkouts outside the workspace instead of marking citations out of scope, a batch revision preview blocks stale citations of processed sources, context update --schema prints the update input schema, and new guidance for refreshing sources in batches by requirement); knowledge content unchanged.

Trigger: dist: upgrade with the Context 0.7.106 release
User: qiansc (git)

## 0.17.6 — 2026-11-27

### Context SDK upgraded to 0.7.105

- Context SDK and CLI upgraded to 0.7.105 (Lark capture retries a timed-out or gateway-failed resource by itself, a retry downloads only the missing resources, and attachments and whiteboards can be kept as references); knowledge content unchanged.

Trigger: dist: upgrade with the Context 0.7.105 release
User: qiansc (git)

## 0.17.5 — 2026-11-26

### Context SDK upgraded to 0.7.104

- Context SDK and CLI upgraded to 0.7.104 (a package declaration can choose with rules which articles ship as Rules and which go to guides; the build warns when Rules are large); knowledge content unchanged.

Trigger: dist: upgrade with the Context 0.7.104 release
User: qiansc (git)

## 0.17.4 — 2026-11-25

### Context SDK upgraded to 0.7.103

- Context SDK and CLI upgraded to 0.7.103 (production is no longer blocked by unrelated pending captures; a workspace SDK behind the CLI is reported; the website build checks custom page links and anchors); knowledge content unchanged.

Trigger: dist: upgrade with the Context 0.7.103 release
User: qiansc (git)

## 0.17.3 — 2026-11-25

### More natural Chinese for four guides

- The Chinese text of Keeping Pages as Written, Migrating an Existing Knowledge Base, Planning Large Projects in Stages and Document Directories is rewritten to read naturally; meaning, sections, commands and links are unchanged.
- Keeping Pages as Written is now 原样纳入页面 in Chinese, and the six pages that refer to it use the same term.

Trigger: translation: Chinese rewrite of four guides and a consistent term for keeping pages as written
User: qiansc (git)

## 0.17.2 — 2026-11-25

### Clearer name for the versioned and archived collections guide

- The guide "Following Versioned Content and Archived Collections" is renamed "Published and Archived Collections", matching the other pages under Adding Sources; its menu label and the links to it from five pages follow.
- The Chinese version of the guide is rewritten to read naturally, and its title now separates material you keep following from material you take in once before it is archived.

Trigger: navigation: rename of the guide and its menu label; translation: Chinese rewrite of the guide and updated link labels
User: qiansc (git)

## 0.17.1 — 2026-11-24

### Context SDK upgraded to 0.7.102

- Context SDK and CLI upgraded to 0.7.102 (moving a repository source to a new checkout replaces its old link instead of failing); knowledge content unchanged.

Trigger: dist: upgrade with the Context 0.7.102 release
User: qiansc (git)

## 0.17.0 — 2026-11-24

### Context 0.7.100–0.7.101: existing knowledge, versioned sources and package-only content

- New guides: Following Versioned Content and Archived Collections (install an exact version, upgrade, restore, freeze after archiving) and Keeping Pages as Written (keep a team's wording, decide on code-backed revision proposals in the review report).
- Planning Large Projects and Migrating an Existing Knowledge Base describe the standardized research for existing collections: purpose and constraints first, collection kinds and upstreams, a sampled audit against code, scored approaches and a conclusions-first research report.
- Document Directories, Project API and CLI Commands cover folder layout, structured documents, asset gaps, origins, freezing and the original-revisions command; Documentation Sites, Knowledge Packages and Reorganizing at Scale explain hidden, package-only map groups.
- Release notes add Context 0.7.100 and 0.7.101; routine updates, review reports and two citations follow the new release. Chinese pages updated to match.

Trigger: module: Context 0.7.100–0.7.101 (source moved from 0bbb2a7 to b319dd2)
User: qiansc (git)

## 0.16.9 — 2026-11-24

### Context SDK upgraded to 0.7.101

- Context SDK and CLI upgraded to 0.7.101 (file sources can follow versioned external content, keep folders and be frozen; knowledge map entries can be package-only; requirements can keep pages as written); knowledge content unchanged.

Trigger: dist: upgrade with the Context 0.7.101 release
User: qiansc (git)

## 0.16.8 — 2026-11-16

### Context SDK upgraded to 0.7.100

- Context SDK and CLI upgraded to 0.7.100 (the first production step's resource commands no longer fail with an invalid workflow revision); knowledge content unchanged.

Trigger: dist: upgrade with the Context 0.7.100 release
User: qiansc (git)

## 0.16.7 — 2026-11-15

### Knowledge updated to Context 0.7.99

- Routine updates: the trigger content starts with a plain line naming the Context Skill instead of a slash command, because some schedulers expand a leading command and drop the paragraph and ROUTINE\_POLICY; runs also assess uncited changes and write at most five new pages (Set Up Routine Updates, Fully Managed Mode).
- Updates: --pending downloads cited contents missing from partial clones and stops with a reason when it cannot; uncited\_changes and suggested citation lines; revisions report every citation problem at once and cannot keep citations the new version no longer confirms (Updating Knowledge, Keeping Knowledge Current, Revising a Page).
- Lark identity fallback on code 3380004 with report and status warning; synced-block permission gaps and saved downgrades (Lark Documents).
- Versions: record refuses with drafts pending, merged versions are not reused, merging unpublished versions, map-only changes become patch versions (Versions and Changelog, Reorganizing at Scale).
- Task rollback with an unfinished production stage, local install resources/, pinned workspace CLI, entry Skill activation, Git fetch time limits (CLI Commands, Installation, Skills, Code Repositories).
- New release notes section for 0.7.95 – 0.7.99; 13 Chinese pages translated, including a repaired link in Fully Managed Mode.

Trigger: module: Context repository re-pinned from 3594851b to 0bbb2a76 (releases 0.7.95 – 0.7.99 and the routine trigger fix); translation: 13 Chinese pages updated
User: qiansc (git)

## 0.16.6 — 2026-11-13

### Context SDK upgraded to 0.7.99

- Context SDK and CLI upgraded to 0.7.99 (task rollback fixes: rollbacks no longer get stuck with an unfinished production stage or a partial revision delivery, and production stages prepared later are kept); knowledge content unchanged.

Trigger: dist: upgrade with the Context 0.7.99 release
User: qiansc (git)

## 0.16.5 — 2026-11-11

### Context SDK 0.7.98

- Upgrade Context SDK to 0.7.98. Knowledge content is unchanged.

Trigger: dist: Context 0.7.98 release
User: qiansc (git)

## 0.16.4 — 2026-11-10

### Context SDK 0.7.97

- Upgrade Context SDK to 0.7.97. Knowledge content is unchanged.

Trigger: dist: Context 0.7.97 release
User: qiansc (git)

## 0.16.3 — 2026-11-09

### Context SDK 0.7.96

- Upgrade Context SDK to 0.7.96. Knowledge content is unchanged.

Trigger: dist: Context 0.7.96 release
User: qiansc (git)

## 0.16.2 — 2026-11-09

### Source Graph job time limits and repository policy editors

- Day-to-Day Operations: a sync or index job runs for 45 minutes or the repository's Git timeout if longer (at most 60 minutes); a prepare job up to 16 times that.
- Configuration: repository policy is changed by administrators and the repository's managers and takes effect on the next synchronization or preparation.

Trigger: repair: Source Graph documentation review
User: qiansc (git)

## 0.16.1 — 2026-11-09

### Source Graph branch and tag discovery, on-demand snapshots and Context 0.7.95

- Upgrade Context SDK to 0.7.95.
- Connecting to Source Graph: choose the version to read; find branches and tags with refs, resolve any of them to a full commit, and have a repository manager prepare commits that are not indexed.
- HTTP and MCP, CLI and Configuration references: the refs route and tool, resolve forms and output fields, ref and capacity error codes, and ref discovery limits.
- Registering Repositories and Operations: prepared commits are ordinary snapshots; branch heads, pins and active jobs are protected; other snapshots are released oldest first when a path group or the storage budget is full, and unfinished Git collection is completed in the background.
- Architecture pages, What Is Source Graph, Self-Hosting and Querying via MCP describe the same behavior; Chinese translations updated.

Trigger: dist: Context 0.7.95 release; module: Source Graph release with branch and tag discovery and on-demand snapshots
User: qiansc (git)

## 0.16.0 — 2026-11-08

### Routine update triggers, workspace preparation and Context 0.7.94

- Set Up Routine Updates: the trigger starts with a short paragraph naming the knowledge base and the goal of the run; each run enters the configured knowledge workspace, cloning it in an empty environment, and never creates a new one.
- Routine trigger and Fully Managed Mode: the trigger has both a plain-language paragraph saying the run is managed and reviewed by the Agent and the ROUTINE\_POLICY block; the trigger's review settings take precedence over the host's; each run states its effective settings first; resuming a paused run repeats them.
- Knowledge Workspace: requests about existing knowledge always use the existing workspace; review report copies are kept under .tmp/review-reports/.
- Context 0.7.94 behavior: source updates fetch a missing registered commit; review reports open in the workspace language and every approved batch keeps its report; versions of a workspace inside a larger repository are compared within its directory; section-ID anchors for links in multilingual sites. Release notes cover 0.7.94.
- zh-CN translations updated.

Trigger: module: Context 0.7.94 and the entry Skill and routine settings changes (context4ai/context 3594851)
User: qiansc (git)

## 0.15.1 — 2026-11-08

### Context SDK 0.7.94

- Upgrade Context SDK to 0.7.94. Knowledge content is unchanged.

Trigger: dist: Context 0.7.94 release
User: qiansc (git)

## 0.15.0 — 2026-11-08

### Routine updates, version alignment and clearer review and revision guides

- New guide Set Up Routine Updates: what each scheduled run does, setting it up yourself or through your Agent, and a commented trigger prompt template; the menu label is Routine Updates.
- Installation explains how the Agent installs a missing CLI and keeps the CLI, the Context Skill and the workspace SDK on the latest release of the current major version.
- Revising a Page, Reorganizing at Scale and Reading Review Reports cover follow-up changes joining the open review, retirement inside a batch, mechanical fixes after approval, Previous/Next buttons and the list of navigation changes.
- Updating Knowledge, Keeping Knowledge Current, Fully Managed Mode, Versions and Multilingual Sites follow the current update, review report, document restore and translation cleanup behavior; the CLI reference, the five-file citation limit and the release notes are current.
- Upgrade Context SDK to 0.7.93.

Trigger: module: Context source advanced to 3e71a6d (0.7.93) with context update --pending.; navigation: Menu label for the routine update guide.; translation: Chinese pages updated with the English articles.; dist: Workspace SDK and CLI aligned to Context 0.7.93.
User: qiansc (git)

## 0.14.0 — 2026-11-07

### Source Graph private repositories, preparation rules, snapshot storage and a clearer guide structure

- Repositories are public or private. A private repository is visible only to its creator, its managers, administrators signed in on the website and the service token; personal API keys read as their owner, including an administrator's. Hidden repositories answer like unregistered names, and registering a taken name returns 409 with its registrant.
- Index preparation is open to administrators, the service token and repository managers through their session or own key; the per-key prepare permission is gone, and manual requests are paced per repository.
- New snapshot coverage: shallow branch-head synchronization, preparing and pinning a specific commit, retention by days or count, per-repository storage budgets and index collection, with the related settings and errors.
- New registrations default to a 180-minute sync interval; the repository list filters by manager and sorts by disk usage.
- Source Graph guides are organized by reader: What Is Source Graph presents it as an optional speed-up for Context (quality is the same without it), Connecting ("Connecting Agents, Scripts and the CLI to Source Graph") only covers connecting and choosing how Context reads code, administrator guides carry an "Ops:" prefix, and the left navigation uses short labels.
- The redundant Reading Code Evidence Remotely page is retired; its links point to Connecting › Choose how Context reads code.
- The updated pages and navigation labels are translated into Chinese.

Trigger: module: Community Source Graph source updated to a6235ce (private repositories, preparation rules and snapshot retention).; translation: Chinese pages updated with the English articles.; navigation: Requested a clearer guide structure that separates user and operator pages.
User: qiansc (git)

## 0.13.11 — 2026-11-07

### Update to Context 0.7.90 and the latest Source Graph, built with Context 0.7.92

- Package pages describe the shared context-knowledge-query Skill with per-package search guides; site pages explain per-article source maps and the site.sourceMap option.
- Updating Knowledge, Code Repositories, Keeping Knowledge Current, CLI Commands and the workflow pages explain context update --pending after a repository is re-pinned: only changed citations are candidates, and other pages of the source can be revised in the same decision.
- Source Graph pages cover repository managers and the setting that lets signed-in users register repositories, application secrets stored in the database with the upgrade, backup and data-directory changes, Git timeouts, sign-in on the site address and GIT\_REPOSITORY\_UNAVAILABLE.
- Planning Large Projects asks once whether a prepared source checklist exists.
- The site and package are built with Context 0.7.92; its review report has “Previous −” and “Next +” buttons and the - / + keys.
- Citations on affected pages point at the updated sources, and Chinese translations follow these changes.

Trigger: module: Context source advanced to 0.7.90 and Source Graph to its latest mainline, processed with context update --pending.; translation: Chinese pages updated for the revised articles.; dist: Upgrade to Context 0.7.91 without a new version; this entry is amended.; dist: Upgrade to Context 0.7.92 without a new version; the content is unchanged.
User: qiansc (git)

## 0.13.10 — 2026-10-26

### Update to Context 0.7.82, built with Context 0.7.87

- Release Notes add Context 0.7.81 and 0.7.82.
- The site now builds with Context 0.7.87: each article ends with a source map that groups the documents its sections cite by where they come from, highlights links on hover with the cited line ranges, opens the cited lines on click and switches to a list.
- Code Repositories explains how a monorepo package is registered by its directory: from a package checkout, a checkout root plus a repository-relative subpath, or a remote and pinned commit alone.
- Choosing How to Add Material and CLI Commands cover subpath in batch registration, the --subpath option and errors that list accepted batch fields.
- Documentation Sites explains that sidebars and section landing pages follow the knowledge map order, so articles and directories can be interleaved.
- Citations on affected pages point at the updated sources, and Chinese translations follow these changes.
- The knowledge package template now ships the shared context-knowledge-query Skill in place of knowledge-query, with package search hints in others/context/search-guide.md.

Trigger: module: Context source advanced to the 0.7.82 release.; translation: Chinese pages updated for the revised articles.; dist: The user asked to rebuild the site with Context 0.7.87 (no new version; this entry is revised).
User: qiansc (git)

## 0.13.9 — 2026-10-22

### Update to Context 0.7.80 and the latest Source Graph

- Release Notes add Context 0.7.72 to 0.7.80; the site now builds with Context 0.7.80.
- Updating Knowledge and Keeping Knowledge Current explain how settling an update relocates citations on a fresh clone, reports changed same-repository citations and keeps the structure current.
- Installation explains that plugin install and status look up the claude and codex commands on the PATH of the current shell; Module Layout notes that readers install only @c4a/context-cli; Documentation Sites notes that sites open in light mode.
- Source Graph pages describe the 7-day task failure history, archived job lookups, query-log batch counters, what REVISION\_NOT\_ELIGIBLE means, and the rule to keep repository, full SHA and path together when reading code.
- Citations on affected pages now point at the updated sources, and Chinese translations follow these changes.

Trigger: module: Context source advanced to the 0.7.80 release and Source Graph to its latest mainline.; translation: Chinese pages updated for the revised articles.
User: qiansc (git)

## 0.13.8 — 2026-10-21

### Benchmark rewritten as one report; query knowledge through MCP

- Knowledge Retrieval Benchmark is rewritten around three findings: knowledge replaces blind exploration, Source Graph replaces local preparation, and on the same knowledge models differ far more in speed and cost than in quality. All seven model runs, including DeepSeek V4.1 Flash 1017 and a self-hosted Qwen 3.8 Flash Next, sit in one table.
- Choosing Models is rewritten to match: the roles, a short summary of the benchmark and how to check a model on your own questions.
- New guide Querying Through MCP in Your Agent: connect any MCP client to Source Graph and give it a retrieval prompt to answer from a team's knowledge and code with nothing installed, with the public demo as a working example.
- Asking Questions now compares the three ways to reach knowledge; What Is Source Graph and Self-Hosting describe the demo's four repositories, including this site's knowledge workspace.
- zh-CN versions of all changed pages are written in natural Chinese.

Trigger: note: New benchmark runs and a verified guide to MCP querying on the public demo were recorded as notes.; translation: zh-CN pages rewritten for the changed pages.
User: qiansc (git)

## 0.13.7 — 2026-10-21

### Update model selection and retrieval comparisons

- Add Muse Wonder as a primary candidate for knowledge retrieval and code Q&A, with a scoped 24-question comparison against Opus.
- Align English and Chinese model guidance while preserving existing team preferences and anonymized evaluation boundaries.

Trigger: note: Updated aggregate evaluation results and model-selection guidance.
User: qiansc (git)

## 0.13.6 — 2026-10-20

### Polish zh-CN translations and clarify the Context definition

- Add symmetric spacing around inline links in the zh-CN translations.
- Clarify that agents read knowledge first when answering questions.
- Promote DeepSeek 4.1 Flash 1017 as the primary model in model guidance.

Trigger: translation: Polished zh-CN translations for readability and consistency.
User: qiansc (git)

## 0.13.5 — 2026-10-20

### Guides restructured around the reader's journey

- Guides now follow the order you work in: Planning and Producing, Adding Sources, Review and Revision, Outputs and Sites, Using Knowledge, Keeping Knowledge Current, Knowledge Service, Custom Indexers, Practices and Evaluation, then Source Graph and Agent Graph as the last two subsections.
- Working with Agents opens the Guides in a friendlier tone and introduces each following section under Learn more through these Guides; pages are written as requests to your Agent instead of CLI and configuration detail.
- Merged overlapping pages: session summaries into Notes and Conversation Summaries, large projects into Planning Large Projects in Stages, restoring into Versions, Changelog and Restoring, committing into Starting a New Task and Saving Your Work, document indexers into Writing Indexer Guidance, deployment recommendations into Self-Hosting, and prompt recipes into Commands and Skills.
- Clarified that the Agent commits to Git when a round ends, that the four Indexer kinds each hold several Skills, and that the benchmark results describe Context with Source Graph.
- Updated the zh-CN translations and sidebar titles for the revised Guides, and link labels on other pages now use the new page titles.
- Fixed bold text in Chinese pages that showed literal asterisks next to Chinese punctuation.

Trigger: navigation: Guides reorganized by reader task, with merged and retitled pages.; translation: zh-CN site pages re-translated for the revised Guides.
User: qiansc (git)

## 0.13.4 — 2026-10-19

### Responsive homepage and portable preview workflow

- Improve phone and tablet homepage layouts and keep documentation navigation clear of the brand.
- Serve a useful temporary response while preview output is rebuilding.
- Restore pinned source caches as self-contained repositories.
- Upgrade Context SDK and CLI to 0.7.73.

Trigger: repair: Publish the reviewed homepage, preview and source restoration improvements.
User: qiansc (git)

## 0.13.3 — 2026-10-16

### Introduction video and a quieter documentation home

- The documentation home uses one blue for links and highlights, and lighter borders across the site.
- Site Map and Tools and Resources share the heading, card and spacing of the sections above; section names on site-map cards are no longer shrunk to small gray text.
- Benchmark and compression figures use the body font in ink; blue marks only links, knowledge figures and the live path.
- Homepage diagrams use one dash pattern, lighter lines and labels of at least 12px; the footer keeps a single rule.
- The homepage slogan and docs home open the three-minute introduction at /intro/, with native fullscreen playback on phones and tablets.
- Local preview serves the homepage and documentation together; outlined entry buttons use a solid page-colored background.
- Build tooling uses Context SDK and CLI 0.7.72.

Trigger: other: Review of the documentation home found sections with different heading, card and color styles; the quieter variant was chosen without changing the layout.; other: Requested the introduction video, local preview and solid button backgrounds.
User: qiansc (git)

## 0.13.2 — 2026-10-15

### Citations re-confirmed against Context 0.7.71 sources

- Citations on 42 pages point to the current source positions; 17 cited passages had changed (version numbers, links, the Bun requirement, marketplace install text) and were re-read.
- Project API documents the nav link position option; Page and Theme Customization notes that sites open in light mode and remember the reader's choice per origin.
- Chinese translations follow both changes.

Trigger: repair: Source regions cited by pages written before region baselines existed no longer matched the 0.7.71 sources.
User: qiansc (git)

## 0.13.1 — 2026-10-15

### Plugin marketplace install and Context 0.7.63–0.7.71 updates

- Installation adds installing the c4a plugin in Claude Code or Codex by adding the context4ai/context repository as a plugin marketplace; the CLI is still installed from npm.
- The knowledge-workspace page links to Referencing Same-Repository Docs and Skills by its current title.
- Release Notes add Context 0.7.63–0.7.67 (light-mode default, builds without source checkouts, inline code links, section landing cards, start nav links) and 0.7.70–0.7.71 (marketplace install, heading and quote locators, up to eight regions per fragment, kept citations on revision, relocated citations after updates, incremental translation drafts).
- Documentation Sites, Page and Theme Customization, Multilingual Sites, Revising a Page, Updating Knowledge, Evidence Chains, CLI Commands, Package Templates and the Code and Document Indexer guides follow these changes.
- Chinese translations follow every change.

Trigger: module: Context and Agent Graph sources updated to the Context 0.7.71 release.; other: Requested documentation of the plugin marketplace installation and a corrected link title.
User: qiansc (git)

## 0.13.0 — 2026-10-15

### Clearer getting-started path, cost guidance and same-repository content

- What is Context states its main strength (building systematic knowledge step by step from existing docs and code), defines LLM Wiki, says what a round produces and sets the reading order.
- The Workflow at a Glance now has five steps after a one-time installation, marks the two decisions that are yours, and adds token cost from experience for a first build, updates and answers.
- Quick Start drops commands the Agent runs for you, adds resuming after an interruption and a first question; Core Concepts explains the work-start report and managed mode and separates knowledge/structure.yaml from the navigation map.
- Commands and Skills puts common requests first and summarizes automatic Skills; Installation adds Bun and notes it happens once per machine.
- Same-Repository Docs is now Referencing Same-Repository Docs and Skills: register docs and Skills maintained beside the code so Context references them instead of producing them again; related pages and the FAQ link to it.
- Chinese translations follow every change.

Trigger: note: New getting-started guidance note: main strengths, reading order and token cost.; other: Port reader-facing refinements from another Context knowledge base's getting-started pages, excluding organization-specific infrastructure.; translation: Update zh-CN translations of the revised pages.
User: qiansc (git)

## 0.12.1 — 2026-10-14

### Natural Chinese example prompts and language-stable anchors

- Translate plain-text example prompts and explanatory comments into natural Chinese while preserving commands, paths and placeholders.
- Links to a section keep the Chinese reader on the Chinese page and scroll to the matching heading, including repeated clicks and back/forward.

Trigger: translation: Refresh Chinese text blocks without changing approved source articles.; module: Context CLI 0.7.70 permits translated prose in text, txt and plaintext fences, keeps anchors in the reader's language and records translation baselines for incremental updates.
User: qiansc (git)

## 0.12.0 — 2026-10-14

### Cold-starting a knowledge base

- New guide Cold-Starting a Knowledge Base: explore code before registering, screen each source group by relevance, reader fit, authority, recency, verifiability and conflict, name a baseline, settle a three-level structure before writing, and keep raw material apart from sources, with two example opening conversations.
- Knowledge for Agents explains how deep code knowledge goes: locating and contract layers up front, implementation read on demand at a pinned commit.
- External Entrances separates registered sources, entrances and a raw folder; Best Practices and Prompt Recipes link the new guide.

Trigger: note: A desensitized note on cold-start practice and two example conversations.; navigation: Cold-Starting a Knowledge Base placed second under Practices.; translation: Chinese translations for the new and revised pages.
User: qiansc (git)

## 0.11.3 — 2026-10-14

### Source Graph code source settings

- Registering Repositories and Configuration now describe the Code sources settings page, with one card per source holding its token and, for the custom Git source, its name, host and HTTPS username, and the personal Code source tokens.
- The GitHub environment token is SOURCEGRAPH\_GITHUB\_TOKEN, with SOURCEGRAPH\_GIT\_TOKEN still read while it is unset.
- Source Graph pages cite its new code sources and tokens reference; their other guidance is unchanged.

Trigger: module: Source Graph reorganized its code source settings, renamed the GitHub environment token and added a code sources reference.; translation: Chinese translations for the revised pages.
User: qiansc (git)

## 0.11.2 — 2026-10-14

### Context 0.7.67

- The site opens in light mode regardless of the system color scheme; the reader's light/dark and language choices are shared across sites on this origin.
- Pages are built without reading the source repositories; CI fails when context verify reports a changed or moved cited source region.

Trigger: other: Upgrade to Context 0.7.67, which leaves source-region checks to verify.
User: qiansc (git)

## 0.11.1 — 2026-10-14

### Source Graph code sources

- Registering Repositories now explains the two code sources, GitHub and a custom Git host, that the repository host is fixed at registration, and the token order: your own, global, environment, then anonymous for GitHub.
- Configuration gained a Code sources section covering deployment defaults, the custom Git settings on the website and the SOURCEGRAPH\_CONFIG\_FILE startup file, locked fields and the in-use host rule; SOURCEGRAPH\_CUSTOM\_GIT\_TOKEN is listed.
- HTTP and MCP lists GET /v1/code-sources and the code\_source settings section; the CLI page describes the host-bound credential helper; Authentication and Operations now refer to per-source tokens.

Trigger: module: Source Graph added configurable GitHub and custom Git code sources.; translation: Chinese translations for the six revised pages.
User: qiansc (git)

## 0.11.0 — 2026-10-14

### Source Graph and Agent Graph introductions

- Added What Is Source Graph and What Is Agent Graph as the first Guide pages, explaining why each exists, what problem it solves and where to start.
- Moved self-hosting, deployment, sign-in and operations pages into a separate Operating Source Graph group so Source Graph users see the introduction, connecting and registering first.
- Renamed Agent Graph Getting Started to Quick Start and replaced its path table with what the tutorial delivers and a link to the introduction.
- Connecting to Source Graph now opens with why to connect and links the introduction; the optional-use note moved there.
- Renamed Why Graph Engineering to Graph Engineering Principles and removed the example and usage guidance now covered by the introduction.
- Renamed the Source Graph overview to Architecture Overview and kept it to surfaces, components and access, linking the introduction for purpose.

Trigger: navigation: Guides now lead with introduction pages; operator pages and renamed How It Works pages moved accordingly.; translation: Chinese translations for the new and revised pages.
User: qiansc (git)

## 0.10.1 — 2026-10-13

### Guide order

- Guides reorder their groups to follow how readers meet them: registering sources, planning and production, review, outputs and sites, querying, updates and versions, and workspace maintenance, then the knowledge service Agent, custom Indexers, Source Graph, Agent Graph, practices and evaluation
- Custom Indexers lists the community Indexers first, then combining, replacing and disabling them, then creating and writing your own; the Community Indexers page's next steps follow the same order

Trigger: navigation: Guide groups and Indexer guides reordered; translation: zh-CN translation of the revised Community Indexers page
User: qiansc (git)

## 0.10.0 — 2026-10-13

### Evaluation guides

- New Guides › Evaluation group: Evaluating Your Knowledge Base, Scoring and Timing Standard, and Knowledge Retrieval Benchmark; Benchmark Results is no longer under How It Works
- Evaluating Your Knowledge Base now covers the full design: scope, questions and per-question guides, frozen conditions, evidence, blind grading, attribution, deliverables and a copyable Agent prompt
- New Scoring and Timing Standard: metrics, material errors, four grades, fairness, calibration, denominators, timing and tool calls, with the industry methods it draws on
- Knowledge Retrieval Benchmark adds a three-model comparison, error and overhead causes, a startup estimate and next improvements
- Homepage evidence links follow the default branch, and the Source Graph card on the docs home opens the service directly

Trigger: note: New evaluation method note; navigation: Evaluation group replaces Benchmark Results; repair: Homepage links returned 404; translation: zh-CN translations
User: qiansc (git)

## 0.9.1 — 2026-10-13

### Clickable Indexer names and source paths

- The Indexer System drops its separate Source column: each built-in Indexer name now links to its Skill directory at the cited revision.
- Community Indexers drops the Source directory column; Skill names in the overview and the source path at the end of each section link to the cited revision instead of hand-written GitHub links.
- Both pages are updated in Simplified Chinese.
- Upgrades Context to 0.7.65, which links cited repository paths and Skill names in article text.

Trigger: repair: User-requested revision so repository names and paths are clickable instead of listed in separate columns.; translation: Simplified Chinese translations of both revised pages.; other: Context 0.7.65 release.
User: qiansc (git)

## 0.9.0 — 2026-10-13

### Source Graph deployment recommendations

- New guide, Source Graph Deployment Recommendations: choosing one instance or repository-sharded instances, sizing and sharding rules, and how the public demo behind this site is deployed on Fly.io.
- HTTP and MCP notes that Source Graph is optional for Context: without it, the query skill reads code through a shallow sparse clone and grep.
- Every new and changed page is available in Simplified Chinese.
- Connecting explains that Source Graph is optional and points to the public demo as a ready target.
- Reading Code Evidence Remotely states up front that Source Graph is optional and that the query skill falls back to a shallow sparse clone with grep.
- Why Graph Engineering links the Agent Graph GitHub repository.
- Source Graph Overview adds the GitHub repository, the live demo endpoints that serve this site's knowledge service, and that Source Graph is optional for Context.
- The How it works diagram on What is Context is split into three rows: produce, review and use.
- Self-Hosting keeps building, databases and backups, and points to Deployment Recommendations for topology and the Fly.io example.

Trigger: note: Registered a maintainer note on the public Fly.io demo deployment.; navigation: Added Deployment Recommendations to Guides › Source Graph.; translation: Simplified Chinese translation of the new page.; repair: User-requested revisions to existing pages.
User: qiansc (git)

## 0.8.0 — 2026-10-12

### Context 0.7.62 and Agent Graph 0.3.1

- Updated for Context v0.7.62: What is Context follows the new positioning as a knowledge workflow for engineering teams and their AI agents, and the getting-started pages match the rewritten README and installation steps.
- Release Notes add Context 0.7.62 and Agent Graph 0.3.1; Contributing and Support follow the projects' new contributing and support guides.
- Agent Graph pages document 0.3.1: Provider compatibility ^0.3.0, file, Graph-action and Host-action location envelopes in Routes, and the 0.3.0 upgrade steps in Migration.
- Core Concepts no longer claims that rejected material keeps a durable fingerprint; Module Layout lists the plugin's bundled Skills.
- Source citations follow the moved lines in the updated repositories, and every changed page is available in Simplified Chinese.

Trigger: module: Updated the Context repository source to v0.7.62 and the Agent Graph source to v0.3.1.; translation: Simplified Chinese translation of the revised pages.
User: qiansc (git)

## 0.7.0 — 2026-10-12

### Context 0.7.61 and the More menu

- More menu: new Release Notes, Contributing and Support pages for Context and Agent Graph.
- Updated for Context v0.7.61: the production entry and the other public Skills, first-paint theme and localized 404 pages on documentation sites, homepage fallback for reader languages, and object-ID comparison when planning broad updates.
- Fixed the More menu order in the Project API reference: custom items come before LLM Docs and Changelog.
- Module Layout now states where extractor and evidence-plugin changes land; What is Context links to the Source Graph and Agent Graph sections.
- Every changed page is available in Simplified Chinese.

Trigger: module: Updated the Context repository source from v0.7.60 to v0.7.61.; note: Updated the note on how this site is produced to cover the source update.; navigation: Added Release Notes, Contributing and Support to the More menu.; translation: Simplified Chinese translation of the new and revised pages.
User: qiansc (git)

## 0.6.0 — 2026-10-12

### Agent Graph

- How It Works › Agent Graph: why Graph Engineering, the core model, runs and recovery, Skills and Providers, and how Context uses Agent Graph, including how this site was built with Context.
- Guides › Agent Graph: getting started, authoring Graphs with a worked example, and testing and publishing.
- Reference › Agent Graph: the v1 specification, the CLI and SDK, and migration across releases.
- Fixed a diagram that did not render on the Skills and Providers page.
- Every new page and navigation title is available in Simplified Chinese.

Trigger: module: Added the Agent Graph repository, pinned at v0.3.0, as a source for the fifth stage.; note: Added a reviewed note describing how this documentation site is produced with Context.; navigation: Added Agent Graph sections under How It Works, Guides and Reference.; translation: Simplified Chinese translation of the new pages and navigation.
User: qiansc (git)

## 0.5.0 — 2026-10-12

### Source Graph: how it works, guides and reference

- Add a Source Graph group under How It Works: Source Graph Overview, Pinned Search and Reads, Evidence for Context.
- Add a Source Graph group under Guides: Connecting, Registering Repositories, Self-Hosting, Authentication and Access Control, Operations.
- Add a Source Graph group under Reference: HTTP and MCP, CLI, Query Syntax, Configuration.
- Correct the Operations guide: the Storage page moves only Git mirrors; indexes stay in the data root.
- Add Simplified Chinese translations for all new pages and navigation titles.

Trigger: module: New pages written from the community Source Graph repository and the Context remote code evidence integration.; navigation: How It Works, Guides and Reference each gain a Source Graph group.; translation: Simplified Chinese added for new pages.
User: qiansc (git)

## 0.4.0 — 2026-10-12

### Outputs and sites, knowledge service Agent, workspace maintenance, practices and the Context reference

- Add an Outputs and Sites group: Knowledge Packages, Documentation Sites, Page and Theme Customization, LLM Docs, Multilingual Sites, Custom Output Templates.
- Add a Knowledge Service Agent group: Building a Knowledge Service, Using the Bot in Team Chat, Operational Knowledge.
- Add a Workspace Maintenance group: Preparing, Restoring, Committing.
- Add a Practices group: Best Practices, Choosing Models, Prompt Recipes, Migrating an Existing Knowledge Base, Evaluating Your Knowledge Base.
- Add a Reference section with a Context group: CLI Commands, Project API, Skills, Package Templates, Template Variables, Knowledge Collections.
- Link Commands and Skills to the new CLI Commands and Skills references.
- Add Simplified Chinese translations for all new pages and navigation titles.

Trigger: module: New guides and reference pages written from the Context repository's CLI, SDK, plugin Skills and manuals.; note: Practices and knowledge service guides written from reviewed usage, service design and benchmark notes.; navigation: Guides gain four groups; a top-level Reference section is added.; translation: Simplified Chinese added for new pages.
User: qiansc (git)

## 0.3.0 — 2026-10-12

### Knowledge workspace overview, commands, large projects and custom Indexers

- Add The Context Knowledge Workspace and Commands and Skills to Getting Started.
- Add Planning a Large Project to Planning and Production.
- Add a Custom Indexers group: Community Indexers, Creating an Indexer, Code Indexers, Document Indexers, Providers and Customization.
- Call the user's repository the Context knowledge workspace throughout Getting Started and How It Works; link the Indexer System to each Indexer's source.
- Update Simplified Chinese translations for new and revised pages.

Trigger: module: New guides written from the Context repository's CLI, plugin Skills and manuals.; navigation: Getting Started reordered; Custom Indexers group added.; translation: Simplified Chinese updated for new and revised pages.
User: qiansc (git)

## 0.2.0 — 2026-10-12

### Guides for registering sources, production, review, updates and querying

- Guides › Registering Sources: code repositories, document directories, Lark documents, notes, session summaries, source batches, external entrances and same-repository docs.
- Guides › Planning and Production: work-start reports, working with Agents, and managed mode with every confirmation policy switch, custom Bot defaults and task-scoped review policy.
- Guides › Review and Revision: reading review reports, revising a page and reorganizing at scale.
- Guides › Updates and Versions: updating knowledge, capturing from conversations, scheduled updates, writing back upstream, and versions and changelog.
- Guides › Querying Knowledge: asking questions, using packages in Agents and reading code evidence remotely.
- Pages use one name, Context knowledge workspace, and are available in Simplified Chinese.

Trigger: module: Second stage of the context4ai.org documentation plan, written from the Context repository and reviewed notes.; repair: Review feedback: enumerate all policy switches and unify workspace naming.; translation: Simplified Chinese translation of the new pages and navigation.
User: qiansc (git)

## 0.1.0 — 2026-10-12

### Getting Started and How It Works for Context

- Getting Started: what Context is, installation, a quick start, the six-step workflow, large projects, core concepts and an FAQ.
- How It Works › Context Architecture: overview, why Context is a workflow, the knowledge lifecycle, module layout, workflow execution, and packages and sites.
- How It Works › Knowledge Mechanisms: knowledge written for Agents, evidence chains and index-first reading, version-aware knowledge, keeping knowledge current, the Indexer system and code extraction.
- How It Works › Benchmark Results: the knowledge retrieval benchmark.
- Every page is available in Simplified Chinese, and diagrams follow the site's visual style.

Trigger: initial: First stage of the context4ai.org documentation plan, written from the Context repository and reviewed notes.; translation: Simplified Chinese translation of the new pages and navigation.
User: qiansc (git)

