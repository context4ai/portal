# Benchmark: Context vs Anthropic Wiki

Source: the public benchmark website <https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/> (results, method and evidence in English and Chinese; add `?lang=zh` for Chinese), its repository <https://github.com/context4ai/benchmark-context-vs-anthropic-wiki>, and the knowledge site Context built for it <https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/>. Website pages: overview `#/overview`, accuracy `#/results` (error evidence `#/results?s=evidence`), build `#/build` (why Context builds slower `#/build?s=slower`), answering `#/toolcalls`, cost `#/cost`, method `#/method`, questions `#/questions`, scoring `#/scoring`, data and reproduction `#/reproduce`.

## What is compared

Two ways of turning the same documents into a knowledge base that agents answer from, on the same questions, models and judge.

- **Anthropic Wiki**: the knowledge-wiki quickstart from Anthropic's Managed Agents examples (`anthropics/claude-quickstarts`, `managed-agents/knowledge-wiki` at commit 4a4224b), replicated locally. Claude Code sub-agents stand in for Managed Agents threads and a directory stands in for the memory store. The official prompts and the official 25-batch split are used unchanged. A Sonnet lead runs Haiku sub-agents: 25 extractors, 1 resolver, 25 analyzers, 1 organizer. Output: a wiki of 179 Markdown files (1.07 MB) with entity, relation, metric and open-question files, an index and a red-flag digest.
- **Context**: the community edition (`@c4a/context` 0.7.109 from npm). A Sonnet main session runs the Context workflow with Haiku sub-agents: 9 note-takers and 14 article drafters; plan and review gates were delegated to the session. Output: 14 approved knowledge pages in 4 categories, packaged as a knowledge package of 26 files (450 KB).
- Both builds ran on the same day, in parallel, in the same Claude Code environment.

## Setup

- Corpus: the quickstart's core tier, the same 10 documents as the official recorded build: 8 public SEC EDGAR filings about the Squarespace take-private (two 10-Ks, a 10-Q, the annual proxy, the merger proxy, three 8-Ks) plus 2 synthetic notes (an analyst note and a data-provider extract), used as-is.
- Questions: the notebook's 10 public questions (4 demo, 6 held-out), with grading criteria derived from its notes; the official 21-question benchmark and rubric are not public.
- Answers: every question answered 3 times by Claude Haiku 5.5 and 3 times by Claude Sonnet 5.5 per side, each by a fresh sub-agent with the same analyst prompt (only the paragraph describing the knowledge differs): 120 answers. The Context answerer follows Context's query procedure (`context-inspect-search`) on local files; it may trace a registered source document, and none of the 120 answers needed to.
- Judge: Claude Opus 5.5, blind, no background on the systems, PASS/FAIL per criterion. Main score = must criteria passed (citation included) out of 100, averaged over the 3 answers per question, then over the 10 questions. Each answer also gets one level: fully solved, partially solved, substantive error or unsolved.
- Cost: token counts from the transcripts, priced at official list prices.

## Results

| Side · answer model | Main score | Fully solved | Partially solved | Substantive error | Cost / answer | Time / answer |
| --- | --- | --- | --- | --- | --- | --- |
| Anthropic Wiki · Haiku | 97.4 | 25/30 | 3 | 2 | $0.0106 | 36.5 s |
| Context · Haiku | 96.0 | 22/30 | 4 | 4 | $0.0073 | 28.0 s |
| Anthropic Wiki · Sonnet | 96.9 | 24/30 | 2 | 4 | $0.1024 | 23.8 s |
| Context · Sonnet | 96.9 | 26/30 | 2 | 2 | $0.1019 | 25.1 s |

| Build | Anthropic Wiki | Context |
| --- | --- | --- |
| Duration | 48.8 min | 62.2 min |
| Haiku sub-agents | 52 | 23 |
| Cost | $13.26 | $12.72 |
| Output | 179 Markdown files, 1.07 MB | 14 reviewed pages; package of 26 files, 450 KB |

## Findings

1. Accuracy is level on this question set. Across 60 answers per side, 49 (Anthropic Wiki) vs 48 (Context) are fully solved, 5 vs 6 partially solved, 6 vs 6 substantive errors, none unsolved. Paired per-question differences (Context minus Wiki) are −1.4 ± 6.0 with Haiku and 0.0 ± 2.8 with Sonnet (95% intervals), not significant. Nine of the ten questions are answered almost perfectly by both sides, so the set is near its ceiling. For a fair comparison the benchmark keeps exactly the 10 questions the official quickstart publishes, with criteria derived from its notes, and adds none of its own; testers who reproduce it can add their own questions (see the website's data and reproduction page, `#/reproduce`).
2. q04 (FY2025 revenue, which does not exist after the October 2024 take-private) separates the sides most. Every answer said the figure is not in the knowledge; the criteria also expect the reason (post-closing financials would be needed). Context answers left that out in 6 of 6 cases, Anthropic Wiki in 3 of 6.
3. The errors differ in kind, not number. Anthropic Wiki: naming an individual although the question forbids it (2, q03), the superseded $44.00 price presented as current (2, q03), an absence claim although the sources hold the fact (1), another factual error (1). Context: naming an individual (4, all q10), an absence claim (1, q03), another factual error (1). Most errors are about following the question's extra instructions, not wrong figures.
4. Answering with Haiku, Context is 31% cheaper ($0.0073 vs $0.0106) and about 8.5 s faster per answer: 6.3 vs 7.5 tool calls, 31 KB vs 56 KB of knowledge read (the wiki's `_index.md` alone is 40 KB), about 199k vs 294k prompt tokens. 14 dense topic pages of 17–32 KB put the facts for a question in one or two places; the wiki spreads them over 179 files. With Sonnet both sides cost $0.102 per answer and take 24–25 s. 52–67% of an answer's cost is the sub-agent's fixed cache writes on both sides, so absolute costs are about 1.6–1.9 times the official notebook's figures.
5. Build cost is close and Context is slower: $12.72 vs $13.26, fewer than half as many sub-agents (23 vs 52), but 62.2 vs 48.8 minutes. The Anthropic Wiki side reads the corpus twice (extractors, then analyzers) and its shared-file writes often conflict and are retried; Context reads it once into notes. About 8 minutes go to capture, review, versioning and packaging; most of the rest to four sequential drafting batches whose citations are validated against frozen sources before the next batch starts (parallel batches were not tried).
6. What the extra build time buys: frozen source snapshots and validated line-range citations, planned and gated batches, review and approval, a knowledge map, SemVer versions with a changelog, and a package with a query skill and a build inventory. The Anthropic Wiki build writes straight into a memory directory with no gate, version, package or citation check.

## Limitations

- One build per side and one domain. For fairness only the official quickstart's 10 published questions are used (its 21-question benchmark is not public), and most are answered at full marks, so intervals are wide and results are exploratory. Testers can add their own questions when reproducing it.
- The official rubric is unpublished; criteria were derived from the notebook's public notes, and four rulings made during grading are recorded with the keys.
- One model judge, no human calibration; citation styles differ, so grading cannot be fully blind.
- The Anthropic Wiki side runs on Claude Code sub-agents, not the Managed Agents runtime; absolute time and cost are not comparable with the official figures (23 min, $16.02 for the recorded build), but both sides ran in the same environment.
- The official evaluation (21 questions, two judges) reports 91.9 ± 0.7 for Claude Haiku 5.5 from the wiki at $0.0056 an answer and 92.6 ± 0.6 for Claude Sonnet 5.5 from the wiki at $0.064; it uses different questions, criteria and judges, so it is not comparable with these results.
- The benchmark uses only Context's text-processing capability, to match what the quickstart evaluates; code repositories, online documents, notes and session summaries are outside its scope.

## Answering detail by model

From the benchmark's tool-call analysis (`analysis/answer-toolcalls.json`, website answering page `#/toolcalls`), mean per answer:

| Side · model | Tool calls | Knowledge read | Main reads |
| --- | ---: | ---: | --- |
| Anthropic Wiki · Haiku | 7.5 | 56 KB | index map 1.9 times (21.9 KB of the 40.7 KB `_index.md`), red-flag digest 1.0 (11.6 KB), search 1.6 (15.4 KB), wiki page 1.0 (7.3 KB) |
| Context · Haiku | 6.3 | 31 KB | query procedure 1.0 (9.2 KB), search 1.8 (11.5 KB), knowledge page 1.0 (7.7 KB), workspace map 0.5 (2.7 KB) |
| Anthropic Wiki · Sonnet | 5.3 | 25 KB | index map 1.1 (10.3 KB), search 1.2 (5.6 KB), red-flag digest 0.5 (3.2 KB), wiki page 0.5 (5.5 KB) |
| Context · Sonnet | 5.5 | 26 KB | query procedure 1.0 (9.3 KB), search 1.6 (8.0 KB), knowledge page 0.9 (9.0 KB) |

- The gap is largest with Haiku. Context's query procedure (`context-inspect-search`) tells the agent to search the approved knowledge with business terms and symbols and not to download the whole navigation as a prerequisite, so the model goes straight to a reviewed, organized page. The quickstart's analyst rules start from the wiki's `_index.md`; Haiku opens that 40 KB index about twice per answer and almost always reads the red-flag digest. Sonnet, a stronger model, reads selectively on both sides and costs about the same.
- The advantage is in cost and speed (fewer calls, less reading), not accuracy. With Haiku alone, Context fully solved 22 of 30 with 4 substantive errors, the Anthropic Wiki 25 of 30 with 2; overall accuracy is comparable.

## Knowledge size

| | Anthropic Wiki | Context |
| --- | ---: | ---: |
| Files | 179 Markdown files | 14 knowledge pages (package of 26 files) |
| Size | 1.07 MB | 450 KB package; pages 17–32 KB each |
| Entry point an answer starts from | `_index.md`, 40.7 KB | search over the pages; 9 KB query procedure |

Design consequence (reasoning from the two designs, not measured in this benchmark, whose corpus is only 10 documents): the wiki's index lists every node, so it grows with the knowledge base, and an index-first answerer reads more of it as the base grows, especially once code knowledge with many symbols and files is added. That raises query cost and time and makes the right node harder to find. Context does not require reading a whole index before answering; the agent searches the knowledge directly, which is meant to keep per-answer reading bounded as the knowledge base grows.

## About time

Times depend on network latency, API load and the test machine. Both sides ran at the same time on the same machine and network: the two builds started 11 s apart, and so did the two answer runs, so the comparison between the sides holds. Absolute times are not comparable with the official figures, which were recorded on Managed Agents, possibly in a faster environment.
