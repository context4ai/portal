---
title: Knowledge Evaluation vs Anthropic Wiki
type: Guide
description: How Context compares with the knowledge wiki from Anthropic's
  Managed Agents quickstart on the same documents, questions, models and judge,
  where the two differ in answering and building, and what the results do not
  show.
timestamp: 2026-12-01T16:37:09.780Z
---
# Knowledge Evaluation vs Anthropic Wiki

<!-- context:section id="summary" -->
## Results at a glance

Anthropic publishes a knowledge-wiki quickstart for its Managed Agents: a lead agent and many sub-agents extract a document set into a wiki of small linked files, and an analyst agent answers questions from it. This evaluation builds a knowledge base from the same documents both ways, as an **Anthropic Wiki** and as a **Context** knowledge package, and has agents answer the same questions from each with the same models and the same judge.

- **Anthropic Wiki**: the `managed-agents/knowledge-wiki` quickstart from `anthropics/claude-quickstarts` at commit 4a4224b, replicated locally with Claude Code sub-agents in place of Managed Agents threads and a directory in place of the memory store. The official prompts and the official 25-batch split are used unchanged. The result is a wiki of 179 Markdown files (1.07 MB).
- **Context**: the community edition, `@c4a/context` 0.7.109. The result is 14 approved knowledge pages, delivered as a knowledge package of 26 files (450 KB).

Each side was built once by a Claude Sonnet 5.5 lead with Claude Haiku 5.5 sub-agents. Every question was then answered 3 times by Haiku and 3 times by Sonnet on each side, 120 answers in all, and graded blind by a Claude Opus 5.5 judge:

| Side · answer model | Main score | Fully solved | Partly solved | Substantive error | Cost per answer | Time per answer |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Anthropic Wiki · Haiku | 97.4 | 25 of 30 | 3 | 2 | \$0.0106 | 36.5 s |
| Context · Haiku | 96.0 | 22 of 30 | 4 | 4 | \$0.0073 | 28.0 s |
| Anthropic Wiki · Sonnet | 96.9 | 24 of 30 | 2 | 4 | \$0.1024 | 23.8 s |
| Context · Sonnet | 96.9 | 26 of 30 | 2 | 2 | \$0.1019 | 25.1 s |

| Build | Anthropic Wiki | Context |
| --- | ---: | ---: |
| Duration | 48.8 min | 62.2 min |
| Haiku sub-agents | 52 | 23 |
| Cost | \$13.26 | \$12.72 |

Four findings stand out:

1. **Accuracy is level.** Of 60 answers per side, 49 from the Anthropic Wiki and 48 from Context were fully solved, and each side had 6 substantive errors; no answer was unsolved. The paired per-question difference (Context − Anthropic Wiki) is −1.4 ± 6.0 with Haiku and 0.0 ± 2.8 with Sonnet (95% intervals), so neither side is ahead.
2. **The sides fail on different questions.** Context's errors are mostly on q10, where four answers named an individual although the question forbids it. The Anthropic Wiki's are mostly on q03, where answers named an individual or presented the superseded \$44.00 price as current. q04, which asks for FY2025 revenue that cannot exist after the October 2024 take-private, separates the sides most: every answer said the figure is unavailable, but Context answers left out the reason in 6 of 6 cases, Anthropic Wiki answers in 3 of 6.
3. **With Haiku, Context answers are 31% cheaper and about 8.5 s faster.** With Sonnet both sides cost \$0.102 per answer and take about as long.
4. **Building costs about the same, and Context takes longer.** Context used fewer than half as many sub-agents but took 13 minutes more.

The [benchmark website](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/overview) presents every answer, ruling and piece of evidence, in English and Chinese; the [knowledge site Context built](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/) shows the knowledge the Context answers came from, and the [repository](https://github.com/context4ai/benchmark-context-vs-anthropic-wiki) holds the corpus, prompts, transcripts and scripts.
<!-- /context:section -->

<!-- context:section id="setup" -->
## How the evaluation was run

- **Corpus.** The quickstart's core tier, the same 10 documents as its official recorded build: 8 public SEC EDGAR filings about the Squarespace take-private (two 10-Ks, a 10-Q, the annual proxy, the merger proxy and three 8-Ks) and 2 synthetic notes labelled as such. They were used as-is.
- **Questions.** For a fair comparison, the evaluation keeps exactly the 10 questions the official quickstart publishes (4 demo and 6 held-out), with grading criteria derived from its notes, and adds none of its own. The quickstart's own 21-question benchmark and rubric are not public. Testers who reproduce the evaluation can add their own questions.
- **Building.** The Anthropic Wiki side ran the official prompts: 25 extractors, a resolver, 25 analyzers and an organizer, all Haiku sub-agents under a Sonnet lead. The Context side ran the Context workflow from a Sonnet session with 9 note-taking and 14 drafting Haiku sub-agents; its plan and review gates were delegated to the session. Both builds ran on the same day in the same Claude Code environment.
- **Answering.** Each answer came from a fresh sub-agent with the same analyst prompt; only the paragraph describing the knowledge differed. The Context answerer followed Context's query procedure (`context-inspect-search`) on local files. It may trace a registered source document, and none of the 120 answers needed to.
- **Grading.** A Claude Opus 5.5 judge with no background on either system graded anonymized answers criterion by criterion as PASS or FAIL. The main score is the share of required criteria passed, citation included, averaged over the 3 answers to a question and then over the 10 questions. Each answer also received one level: fully solved, partly solved, substantive error or unsolved.
- **Cost.** Token counts from the transcripts, priced at official list prices.

The [scoring page](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/scoring) gives the criteria, the error rules and four rulings made during grading; the [reproduction page](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/reproduce) explains how to run it again.
<!-- /context:section -->

<!-- context:section id="answering" -->
## Why Context answers read less

A Haiku answer on the Context side made 6.3 tool calls on average against 7.5, read 31 KB of knowledge against 56 KB, and carried about 199,000 prompt tokens against 294,000. The knowledge is organized differently: 14 dense topic pages of 17–32 KB put the facts for a question in one or two places, while the wiki spreads them over 179 files, and its index alone is 40 KB.

With Sonnet the gap closes: both sides cost \$0.102 per answer and take 24–25 s. On both sides 52–67% of an answer's cost is the fresh sub-agent's fixed cache writes, which is why absolute costs here are 1.6–1.9 times the quickstart's own figures. The [answering page](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/toolcalls) breaks the calls down.

The errors are mostly about following a question's extra instructions, not wrong figures. Besides naming an individual (Anthropic Wiki 2, Context 4) and the superseded price (Anthropic Wiki 2), each side made one absence claim — saying a fact is unavailable although the sources hold it — and one other factual error. The [accuracy page](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/results?s=evidence) lists each with its evidence.
<!-- /context:section -->

<!-- context:section id="building" -->
## Why the Context build takes longer, and what it buys

The Anthropic Wiki build reads the corpus twice, once to extract and once to analyze, and its sub-agents write into shared files at the same time, so edits often conflict and are retried. Context reads the corpus once into notes, plans the articles and drafts them from those notes. The two builds end up costing about the same, \$12.72 against \$13.26.

Context took 62.2 minutes against 48.8 because its steps run in sequence. About 8 minutes go to source capture, review, versioning and packaging, which the Anthropic Wiki build does not do. Most of the rest goes to four drafting batches: each is drafted, its citations validated against frozen source snapshots, and submitted before the next starts. Running batches in parallel was not tried.

The extra time buys what a team needs to keep knowledge current:

- every section cites source line ranges, validated against frozen snapshots before a batch is accepted;
- articles are planned, then drafted in gated batches, then reviewed and approved before they become knowledge;
- a knowledge map controls navigation, and each release gets a version and a changelog;
- the result is a package with a query skill and an inventory that maps every file back to approved knowledge and its sources.

The Anthropic Wiki build writes straight into a memory directory with no gate, version, package or citation check. The [build page](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/build?s=slower) shows where the minutes go.
<!-- /context:section -->

<!-- context:section id="limits" -->
## What these results do not show

- **A significant difference.** There was one build per side and one domain, and the 10 published questions are mostly answered at full marks: nine of the ten are answered almost perfectly by both sides. The intervals are wide and the results are exploratory.
- **The official rubric.** It is not public; the criteria were derived from the quickstart's notes, and the rulings made during grading are recorded with the keys.
- **Calibrated grading.** A single model judge graded every answer, without human calibration. The two sides cite in different styles, so grading cannot be fully blind.
- **Managed Agents figures.** The Anthropic Wiki side ran on Claude Code sub-agents, not the Managed Agents runtime, so absolute time and cost are not comparable with the quickstart's own figures (23 minutes and \$16.02 for its recorded build). Both sides ran in the same environment, so the comparison between them holds. The quickstart's own benchmark uses different questions, criteria and judges, so its scores are not comparable with these.
- **Context beyond text.** The evaluation uses only Context's text processing, to match what the quickstart evaluates. Code repositories, online documents, notes and session summaries are outside its scope; for an evaluation on a production codebase, see [Knowledge Evaluation vs LLM-Wiki](knowledge-retrieval.md).
<!-- /context:section -->
