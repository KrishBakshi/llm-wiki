---
title: Crawfish Index
type: index
updated: 2026-04-16
---

# Crawfish Index

Master catalog of everything in the vault. Crawfish updates this on every operation — ingest, draft, park, brainstorm, or new page creation.
**Start every query here.** Read this first, then drill into the relevant pages.

---

## Concepts

AI/ML concepts, mental models, and ideas as relational nodes.

_No concept pages yet. Ingest a source or run `brainstorm [topic]` to populate this._

<!-- Entry format:
- [[attention-mechanism]] — Self-attention, multi-head variants, positional encodings (2 sources)
- [[rag]] — Retrieval-Augmented Generation — patterns, tradeoffs, implementations (3 sources)
-->

---

## Entities

People, organizations, models, tools, and platforms.

_No entity pages yet._

<!-- Entry format:
- [[openai]] — GPT series, organizational history, key moves (2 sources)
- [[anthropic]] — Claude series, constitutional AI, safety work (1 source)
-->

---

## Research

Deep-dives, literature reviews, and concept explorations.

_No research pages yet. Ingest a paper or run `research [topic]` to start._

<!-- Entry format:
- [[inference-scaling]] — Scaling laws at inference time, test-time compute research (1 source)
-->

---

## Ideas

Parked sparks and brainstormed threads.

_No ideas yet. Run `park [idea]` or `brainstorm [topic]` to start._

<!-- Entry format:
- [[idea-agent-memory-as-graph]] — parked 2026-04-16 — status: parked
- [[brainstorm-llm-tooling]] — brainstormed 2026-04-16 — relational: [[rag]], [[agents]]
-->

---

## Projects

What Krish is building or has shipped. Crawfish tracks progress and surfaces connections.

_No projects yet. Run `project new [name]` to start one._

<!-- Entry format:
- [[project-crawfish-vault]] — active — last updated 2026-04-16
- [[project-rag-pipeline]] — shipped 2026-04-10
-->

---

## Content

Drafted X posts and LinkedIn pieces. Grounded in sources, not hallucinated.

_No content drafted yet. Run `draft x [topic]` or `draft linkedin [topic]`._

<!-- Entry format:
- [[2026-04-x-inference-scaling]] — X thread — draft — 2026-04-16
- [[2026-04-linkedin-rag-explainer]] — LinkedIn — draft — 2026-04-16
-->

---

## Source Summaries

One page per ingested source — articles, papers, scrapes, and anything Krish drops into `raw/`.

_No sources ingested yet. Drop a file into `raw/` and run `ingest [filename]`._

<!-- Entry format:
- [[summary-attention-is-all-you-need]] — Vaswani et al. 2017 — ingested 2026-04-16
- [[summary-vicky-2026-04-ideas-dump]] — Notion export — ingested 2026-04-16
-->

---

## Comparisons & Analysis

Relational maps, tradeoff analyses, cross-concept connections.

_No comparison pages yet. These are filed from `relate` or `query` operations._

<!-- Entry format:
- [[rag-vs-fine-tuning]] — tradeoffs for production LLM systems — filed 2026-04-16
-->

---

## Stats

| Metric | Count |
|--------|-------|
| Concept pages | 0 |
| Entity pages | 0 |
| Research pages | 0 |
| Idea pages | 0 |
| Project pages | 0 |
| Content drafts | 0 |
| Source summaries | 0 |
| Comparison pages | 0 |
| **Total pages** | **0** |
| Sources in `raw/` | 0 |

_Last updated: 2026-04-16 (restructure — Crawfish v1)_

---

## Quick Commands

| What Krish says | What Crawfish does |
|---|---|
| `ingest [file]` | Reads source, creates summary + concept/entity pages |
| `draft x [topic]` | Drafts an X post from wiki knowledge |
| `draft linkedin [topic]` | Drafts a LinkedIn piece from wiki knowledge |
| `park [idea]` | Captures and files a raw idea |
| `brainstorm [topic]` | Generates angles, relational nodes, project/content seeds |
| `project new [name]` | Starts a new project page |
| `relate [A] [B]` | Finds bridges and tensions between two topics |
| `query [question]` | Answers from wiki with citations |
| `notion [action]` | Fetch, write, comment, or retrieve in Notion directly via Notion CLI |
| `lint` | Health check — contradictions, orphans, gaps |
| `status` | Summary of vault state |
