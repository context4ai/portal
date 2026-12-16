---
title: Evaluating Your Knowledge Base
description: How to design an evaluation of a knowledge base on real questions —
  what to measure, building and freezing questions and per-question guides,
  running, blind grading, finding causes and reporting — and how to hand the
  design to an Agent.
type: Guide
timestamp: 2026-12-16T03:10:47.677Z
---
# Evaluating Your Knowledge Base

<!-- context:section id="goal" -->
Answer quality and speed reflect both your knowledge (accuracy, completeness, evidence links) and the surrounding setup (model, runtime, retrieval plan, tool execution). A rigorous evaluation benchmarks your knowledge base against a baseline or earlier version on **real user questions**, then inspects raw traces to diagnose *why* answers failed or slowed down.

Follow this design guide — or hand it directly to an Agent — to plan your evaluation. Exact scoring, calibration, statistics, and timing formulas live in [Scoring and Timing Standard](./evaluation-standard.md); see a complete worked example in [Knowledge Evaluation vs LLM-Wiki](../../architecture/benchmark/knowledge-retrieval.md).

```mermaid
flowchart LR
  set["1 Questions<br/>and guides"] --> freeze["2 Freeze<br/>conditions"]
  freeze --> run["3 Run and<br/>keep evidence"]
  run --> grade["4 Blind<br/>grading"]
  grade --> review["5 Review and<br/>attribute"]
  review --> report["6 Publish with<br/>limits"]
```
<!-- /context:section -->

<!-- context:section id="scope" -->
## What you are measuring

- **Grade only the final answer delivered to the user:** Is the core conclusion right, and did it deliver what was asked? (Traces diagnose speed/retrieval — Agents don't need to narrate their checks.)
- **Keep quality, end-to-end latency, and visible tool calls separate:** Never blend them into one arbitrary composite score.
- **Remember you compare whole setups:** Prompting, tools, permissions, and runtimes also shift outcomes even with the same model.
- **Draw clear boundaries:** Measuring Q&A on deployed knowledge is distinct from evaluating production/update cost, review effort, and speed.
<!-- /context:section -->

<!-- context:section id="questions" -->
## Step 1: Build and freeze the question set

1. **Sample real user questions:** Preserve original wording and terms (merge related follow-ups into one frozen input, but **never** add hints, source paths, extra keywords, or rubric cues).
2. **Assign stable IDs & track provenance:** Send *only* the raw question text to the Agent — never IDs, prior answers, rubrics, or evidence.
3. **Handle images fairly:** Convert images into faithful text (marking unreadable parts unknown) when setups cannot receive identical images; defer image-dependent questions to a later set.
4. **Separate question classes:** Keep rule explanations, code lookups, and live troubleshooting distinct without silently injecting unseen prod permissions or live requests.
5. **Freeze with a hash:** Separate *regression* questions (already used for tuning) from unseen *held-out* questions to test generalization.
6. **Mirror real usage:** Cover locating APIs/pages, interaction rules, parameters, permissions, versions/call graphs, debugging, and environments.
<!-- /context:section -->

<!-- context:section id="guides" -->
## Step 2: Author a grading guide per question

Give every question its own reference file containing:

- exact frozen input text;
- verification date, pinned source commit, and any remaining unchecked items;
- confirmed facts + conditions under which the conclusion holds;
- required deliverables, acceptable equivalent wordings/paths, and what is **not** required;
- concrete criteria for all four grades + counterexamples that overturn wrong claims;
- evidence locations mapped to facts, plus known gaps.

> Guides verify *facts*, not formatting — never penalize valid answers for different length, headings, or tool order. Reasoning that stayed hidden in traces without reaching the user does not count. Mark unverified deciding facts **pending** instead of borrowing an earlier assistant answer as proof; if a guide proves incomplete later, amend it with evidence instead of failing correct answers.
<!-- /context:section -->

<!-- context:section id="freeze" -->
## Step 3: Freeze comparison conditions

Document and lock every variable that could move the numbers:

- question text, model/reasoning settings, knowledge & code scope, system prompt, tool permissions, region, and dates;
- whether each setup uses **knowledge-only** or **knowledge + source checks** (never let only one side inspect code without disclosing it);
- cache/memory state, concurrency, execution order, and repeats.

Start a fresh task per question with identical input (guides never enter the answering context). **Default protocol:** 3 runs per question, concurrency 1, alternating setup order (recording order or random seed) — disclose any deviation. Version every question/guide/config change into a new results directory without overwriting prior runs.
<!-- /context:section -->

<!-- context:section id="run" -->
## Step 4: Run and preserve raw evidence

Record start/end timestamps, task/session links, complete final answers, and raw tool events for every attempt — never cherry-pick the best run. Exact rules for failures, retries, multi-turn follow-ups, timing markers, and chat-channel overhead live in [Scoring and Timing Standard](./evaluation-standard.md).
<!-- /context:section -->

<!-- context:section id="grade" -->
## Step 5: Grade blind, then review

Grade answers without knowing which setup produced them, checking material errors before coverage to assign one of the four grades (or *pending verification*), then review every error, pending item, and borderline case. Full rules and calibration checks are in [Scoring and Timing Standard](./evaluation-standard.md).
<!-- /context:section -->

<!-- context:section id="causes" -->
## Step 6: Attribute root causes from traces

Numbers show *what* happened; traces show *why*. Unmask setups only **after** grading, then classify each failure from raw tool logs:

- **Wrong or missing knowledge** — fact absent or incorrect in the knowledge base.
- **Omitted condition** — missed branch condition producing an over-generalized answer (turn directly into a revision task).
- **Misjudged search scope** — e.g., claiming "no callers" from a partial checkout.
- **Reasoning or delivery gap** — faulty inference, or the Agent found the fact but forgot to write it to the user.
- **Operational friction** — unreachable evidence, redundant searches, channel overhead, or cold-start waiting.

Remember: logs prove only observed behavior (correlation ≠ causation), more tool calls ≠ deeper rigor, and faster ≠ more accurate.
<!-- /context:section -->

<!-- context:section id="disclose" -->
## Step 7: Publish results with full limits

Report all four grade counts with denominator, mean/P50/P90 latency, visible tool calls, sample & protocol — comparing both **all questions** and the **common solved subset**. Link every question to its answer, guide, grade, timing, and sealed raw package (manifest + hashes).

Explicitly disclose repeats per question (1 run proves nothing about stability), environment/prompt/model/version differences, seen vs. held-out status, grader count & calibration, timing boundaries, and cost estimation method. Tag every projected gain as *measured*, *conditional estimate* (with formula/assumptions), or *untested direction*.
<!-- /context:section -->

<!-- context:section id="deliverables" -->
## Deliverables checklist

A complete business evaluation produces: (1) question set with provenance, (2) adapted scoring standard, (3) one grading guide per question, (4) frozen collection plan, (5) sealed raw-records directory, and (6) summary report with limits. Always freeze questions and criteria before running any Agent, and verify facts against your own sources rather than reusing documentation examples.
<!-- /context:section -->

<!-- context:section id="agent-prompt" -->

## Prompt an Agent to design your evaluation

Hand this template to an Agent (fill in the brackets and review before running anything):

```text
Read these pages of the Context documentation at
https://context4ai.org/context/llms.txt: "Evaluating Your Knowledge Base"
(Practices and Selection), "Scoring and Timing Standard" (Reference) and
"Knowledge Evaluation vs LLM-Wiki" (How It Works › Benchmarks).
Then design an evaluation of [knowledge base or assistant] against [baseline or
earlier version] for [business area].

Produce, without running anything yet:
1. A question document: 20–30 real user questions sampled from [where], each
   with a stable ID, its origin, the frozen input text and its question type.
2. A scoring standard adapted from the documented one: two primary metrics,
   material errors, four grades and pending verification.
3. One guide per question: checked facts with the pinned source version,
   required deliverables, acceptable alternatives, what is not required, grade
   criteria, counterexamples and evidence locations. Mark anything unverified.
4. A collection plan: configurations to freeze, repeats, order or seed,
   concurrency, timeout, timing events and every field to record.
5. A blind-grading and review plan, and the report outline with its limits.

Do not reuse facts from the documentation's examples, do not add hints to the
questions, and list every decision you need from me.
```

<!-- /context:section -->
