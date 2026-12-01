---
title: Knowledge Evaluation vs Anthropic Wiki
type: Guide
description: How Context compares with the knowledge wiki from Anthropic's
  Managed Agents quickstart when both build a knowledge base from the same
  documents and agents answer the same questions from it.
timestamp: 2026-12-01T17:25:50.496Z
---
# Knowledge Evaluation vs Anthropic Wiki

<!-- context:section id="background" -->
## Background

The complete evaluation, with every answer, ruling and piece of evidence in English and Chinese, is on the **[benchmark website](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/overview)**. This page explains what was compared and what came out of it.

Anthropic's Managed Agents examples include a knowledge-wiki quickstart. A lead agent hands a set of documents to many sub-agents, which extract it into a wiki of many small files: entities, relations, metrics and open questions, with an index and a digest of red flags. An analyst agent then answers questions from the wiki. It is a reference design for turning documents into knowledge that agents answer from, which makes it a natural point of comparison for Context.

This evaluation builds a knowledge base from the same documents both ways and lets agents answer the same questions from each:

- **Anthropic Wiki**: the quickstart (`anthropics/claude-quickstarts`, `managed-agents/knowledge-wiki` at commit 4a4224b), run locally with its official prompts and its official split of the documents into 25 batches. Claude Code sub-agents stand in for Managed Agents threads, and a directory stands in for the memory store. The build produced a wiki of 179 Markdown files (1.07 MB).
- **Context**: the community edition, `@c4a/context` 0.7.109. The build produced [14 approved knowledge pages](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/), delivered as a knowledge package of 26 files (450 KB).

The documents are the quickstart's own core set: eight public SEC filings about the take-private of Squarespace, plus two synthetic notes that the quickstart labels as such. The questions are the ten the quickstart publishes about this deal.
<!-- /context:section -->

<!-- context:section id="setup" -->
## How the evaluation was run

**Same conditions on both sides.** Each knowledge base was built once, on the same day and in the same Claude Code environment, by a Claude Sonnet 5.5 lead session working with Claude Haiku 5.5 sub-agents. On the Anthropic Wiki side these were the quickstart's 25 extractors, a resolver, 25 analyzers and an organizer. On the Context side, 9 sub-agents took notes from the documents and 14 drafted the articles, while the lead session handled planning and review.

**Questions.** For a fair comparison, the evaluation keeps exactly the 10 questions the quickstart publishes (4 demo questions and 6 held-out ones), with grading criteria derived from the quickstart's notes, and adds none of its own. The quickstart's larger 21-question benchmark and its rubric are not public. Testers who reproduce the evaluation can add their own questions.

**Answering.** Every question was answered 3 times with Haiku and 3 times with Sonnet on each side, 120 answers in all. Each answer came from a fresh sub-agent with the same analyst prompt; only the paragraph describing the knowledge differed. The Context answerer followed Context's query procedure (`context-inspect-search`) on local files. It is allowed to trace a registered source document, but none of the 120 answers needed to.

**Grading.** A Claude Opus 5.5 judge with no background on either system graded the anonymized answers criterion by criterion. The main score is the share of required criteria an answer passed, citation included, out of 100. Each answer also received one level: fully solved, partly solved, substantive error or unsolved. Costs come from the token counts in the transcripts, priced at official list prices.

**Time.** Measured times depend on network latency, API load and the test machine. Both sides ran at the same time on the same machine and network: the two builds started 11 seconds apart, and so did the two answer runs, so the comparison between the sides holds. Absolute times are not comparable with the quickstart's own figures, which were recorded on Managed Agents, possibly in a faster environment.

The [scoring page](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/scoring) gives the criteria, the error rules and the rulings made during grading, and the [reproduction page](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/reproduce) explains how to run the evaluation again.
<!-- /context:section -->

<!-- context:section id="results" -->
## Results

### Accuracy is level

Both knowledge bases answered almost every question well. Of the 60 answers on each side, 49 from the Anthropic Wiki and 48 from Context were fully solved, and each side had 6 substantive errors. No answer was left unsolved.

| Side · answer model | Main score | Fully solved | Partly solved | Substantive error |
| --- | ---: | ---: | ---: | ---: |
| Anthropic Wiki · Haiku | 97.4 | 25 of 30 | 3 | 2 |
| Context · Haiku | 96.0 | 22 of 30 | 4 | 4 |
| Anthropic Wiki · Sonnet | 96.9 | 24 of 30 | 2 | 4 |
| Context · Sonnet | 96.9 | 26 of 30 | 2 | 2 |

Compared question by question, the difference in main score (Context minus Anthropic Wiki) is −1.4 ± 6.0 with Haiku and 0.0 ± 2.8 with Sonnet, at 95% confidence, so neither side is ahead. Nine of the ten questions are answered almost perfectly by both, which leaves little room for a difference to show.

### The sides make different mistakes

The errors are mostly about following a question's extra instructions rather than getting figures wrong:

- **Naming an individual** although the question asks not to: 4 Context answers, all on q10, and 2 Anthropic Wiki answers, on q03.
- **Presenting the superseded \$44.00 price as current**: 2 Anthropic Wiki answers, on q03.
- **Claiming a fact is unavailable** although the sources hold it: 1 answer on each side.
- **Another factual error**: 1 answer on each side.

The question that separates the sides most is q04, which asks for FY2025 revenue. After the take-private in October 2024 there is no such figure, and every answer said so. The criteria also expect the reason, that post-closing financials would be needed; Context answers left it out in all 6 cases, Anthropic Wiki answers in 3 of 6. The [accuracy page](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/results?s=evidence) shows each error with its evidence.

### Context answers cost less with Haiku

| Side · answer model | Cost per answer | Time per answer |
| --- | ---: | ---: |
| Anthropic Wiki · Haiku | \$0.0106 | 36.5 s |
| Context · Haiku | \$0.0073 | 28.0 s |
| Anthropic Wiki · Sonnet | \$0.1024 | 23.8 s |
| Context · Sonnet | \$0.1019 | 25.1 s |

Answering with Haiku, Context is 31% cheaper and about 8.5 seconds faster per answer. With Sonnet the two sides cost the same, \$0.102 per answer, and take about as long.

### The builds cost about the same, and Context takes longer

| Build | Anthropic Wiki | Context |
| --- | ---: | ---: |
| Duration | 48.8 min | 62.2 min |
| Haiku sub-agents | 52 | 23 |
| Cost | \$13.26 | \$12.72 |

Context used fewer than half as many sub-agents and cost slightly less, but took 13 minutes longer.
<!-- /context:section -->

<!-- context:section id="answering" -->
## Why Context answers read less

The gap is largest with Haiku. A Haiku answer on the Context side made 6.3 tool calls on average against 7.5, read 31 KB of knowledge against 56 KB, and carried about 199,000 prompt tokens against 294,000. With Sonnet the two sides read about the same:

```mermaid
xychart-beta
  title "Knowledge read per answer (KB)"
  x-axis ["Wiki · Haiku", "Context · Haiku", "Wiki · Sonnet", "Context · Sonnet"]
  y-axis "KB" 0 --> 60
  bar [56.2, 31.1, 24.6, 26.2]
```

The difference comes from where an answer starts:

| Side · model | Tool calls | Knowledge read | Where the reading goes |
| --- | ---: | ---: | --- |
| Anthropic Wiki · Haiku | 7.5 | 56 KB | the 40.7 KB index opened about twice (22 KB read), the red-flag digest (12 KB), 1.6 searches (15 KB), one page (7 KB) |
| Context · Haiku | 6.3 | 31 KB | the query procedure once (9 KB), 1.8 searches (12 KB), one page (8 KB), the workspace map in half the answers (3 KB) |
| Anthropic Wiki · Sonnet | 5.3 | 25 KB | the index about once (10 KB), 1.2 searches (6 KB), the digest in half the answers |
| Context · Sonnet | 5.5 | 26 KB | the query procedure once (9 KB), 1.6 searches (8 KB), one page (9 KB) |

The quickstart's analyst rules start every answer from the wiki's index. Context's query procedure, `context-inspect-search`, instead has the agent search the approved knowledge with business terms and symbols, and tells it not to download the whole navigation first. The agent lands directly on a reviewed, organized page: Context's [14 topic pages](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/), 17–32 KB each, put the facts a question needs in one or two places, while the wiki spreads them over 179 files. A smaller model like Haiku benefits most, because it does not have to work its way through the index. Sonnet reads selectively on either knowledge base, so the two sides cost the same.

The advantage is in cost and speed, not accuracy. With Haiku alone, Context fully solved 22 of 30 answers with 4 substantive errors and the Anthropic Wiki 25 of 30 with 2; across both models accuracy is level. On both sides 52–67% of an answer's cost is the fixed cost of starting a fresh sub-agent, which is also why the absolute costs here are 1.6–1.9 times the quickstart's own figures. The [answering page](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/toolcalls) breaks the tool calls down.
<!-- /context:section -->

<!-- context:section id="scale" -->
## As the knowledge base grows

This evaluation is small: 10 documents produced the following knowledge on each side.

| | Anthropic Wiki | Context |
| --- | ---: | ---: |
| Knowledge | 179 Markdown files | [14 knowledge pages](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/), packaged as 26 files |
| Size | 1.07 MB | 450 KB package; pages of 17–32 KB |
| Where an answer starts | `_index.md`, 40.7 KB | a search over the pages, after a 9 KB query procedure |

```mermaid
xychart-beta
  title "Knowledge built from the same 10 documents (KB)"
  x-axis ["Anthropic Wiki", "Anthropic Wiki index", "Context package"]
  y-axis "KB" 0 --> 1100
  bar [1070, 40.7, 450]
```

The following is reasoning from the two designs, not something this evaluation measured. The wiki's index lists every node, so it grows with the knowledge base. An answerer that starts from the index reads more of it as the base grows, especially once code knowledge with many modules, symbols and files is added; queries get slower and more expensive, and the right node gets harder to find. Context does not need the agent to read a whole index before it answers: the agent searches the knowledge directly and opens the pages it finds, which is meant to keep the reading per answer bounded as the knowledge base grows. How Context performs on a production codebase is covered in [Knowledge Evaluation vs LLM-Wiki](knowledge-retrieval.md).
<!-- /context:section -->

<!-- context:section id="building" -->
## Why the Context build takes longer, and what it buys

The Anthropic Wiki build reads the documents twice, once to extract and once to analyze, and its sub-agents write into shared files at the same time, so edits often conflict and are retried. Context reads the documents once into notes, plans the articles and drafts them from those notes.

Context's steps run in sequence. About 8 minutes go to capturing sources, review, versioning and packaging, steps the Anthropic Wiki build does not have. Most of the remaining time goes to four drafting batches: each batch is drafted and its citations are checked against frozen source snapshots before the next one starts. Running the batches in parallel was not tried.

What the extra time buys is what a team needs to keep knowledge correct as it changes:

- every section cites line ranges in the sources, checked against frozen snapshots before a batch is accepted;
- articles are planned, drafted in gated batches, then reviewed and approved before they become knowledge;
- a knowledge map controls navigation, and each release gets a version and a changelog;
- the result is a package with a query skill and an inventory that maps every file back to approved knowledge and its sources.

The Anthropic Wiki build writes straight into a memory directory with no gate, version, package or citation check. The [build page](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/#/build?s=slower) shows where the minutes go, and the [knowledge site Context built](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/) shows the result. The corpus, prompts, transcripts and scripts are in the [repository](https://github.com/context4ai/benchmark-context-vs-anthropic-wiki).
<!-- /context:section -->
