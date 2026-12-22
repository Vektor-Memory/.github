<div align="center">

# VEKTOR MEMORY

<img width="480" height="270" alt="VEKTOR Memory preview" src="https://github.com/user-attachments/assets/32c4a591-ae27-427d-a221-7fbc5123de31" />

### Local-first memory for AI agents that lasts between sessions.

[![LongMemEval](https://raw.githubusercontent.com/Vektor-Memory/.github/main/profile/badges/longmemeval.svg)](https://vektormemory.com/research)
[![recall latency](https://raw.githubusercontent.com/Vektor-Memory/.github/main/profile/badges/recall.svg)](https://vektormemory.com/research)
[![license](https://raw.githubusercontent.com/Vektor-Memory/.github/main/profile/badges/license.svg)](https://vektormemory.com/product#pricing)
[![MCP tools](https://raw.githubusercontent.com/Vektor-Memory/.github/main/profile/badges/mcp-tools.svg)](https://vektormemory.com/docs/dxt)

**[Download](https://vektormemory.com/downloads) · [Documentation](https://vektormemory.com/docs) · [Pricing](https://vektormemory.com/product#pricing) · [Slipstream README](https://github.com/Vektor-Memory/Vektor-memory)**

</div>

---

## What we build

AI agents forget everything when a session ends. We build the memory layer that lets them carry context forward. Your memories are stored on your own machine, with no telemetry. If you choose a cloud model, the request and any recalled context go to that provider.

## Slipstream

A memory SDK, CLI and MCP server, with a Windows app.

- Memories in local SQLite, embedded on your machine
- Hybrid recall: BM25 and vector search, fused with Reciprocal Rank Fusion
- A five-layer graph: semantic, causal, temporal, entity and procedural links
- Each write is added, updated, deleted or skipped against existing memories

Commercial licence, from $9 a month. Download it from [vektormemory.com](https://vektormemory.com/downloads).

[Pricing](https://vektormemory.com/pricing) &middot; [Examples](https://vektormemory.com/examples) &middot; [Use cases](https://vektormemory.com/use-cases) &middot; [Library](https://vektormemory.com/research/library)

**New in 2.0.15:** research answers with paper citations, Draft3D (words to printable parts), Desk voice control with approval, personas and groups. [Changelog](https://vektormemory.com/docs/changelog#v2015)

## Cloak

Bundled with Slipstream: SSH with an approval gate and rollback, headless browser fetch, and an AES-256 encrypted credential vault, exposed as MCP tools.

## Open source tools

Apache 2.0. Slipstream itself is not open source.

| Tool | What it does |
|---|---|
| [Vex](https://github.com/Vektor-Memory/Vex) | Migrates memory between vector databases using the `.vmig.jsonl` format |
| [Vek-Sync](https://github.com/Vektor-Memory/Vek-Sync) | Keeps MCP server configs in sync across AI editors |
| [Via](https://github.com/Vektor-Memory/Via) | Shares memory, tasks and context across AI tools |
| [Provenance](https://github.com/Vektor-Memory/Provenance) | Signs and timestamps code, documents and media |
| [Vörwatch](https://github.com/Vektor-Memory/Vorwatch) | Watches a Linux server for signs of compromise, in one bash script |

---

<div align="center">

Benchmark and latency figures are our own measurements; see [method and caveats](https://vektormemory.com/research).

[hello@vektormemory.com](mailto:hello@vektormemory.com) · [Security](https://vektormemory.com/security) · [Privacy](https://vektormemory.com/privacy)

</div>

## LongMemEval, November 2026

All 500 questions, oracle variant, one run.

| Question type | Score |
|---|---|
| Single-session (user) | 95.7% |
| Knowledge updates | 91.7% |
| Single-session (assistant) | 91.1% |
| Temporal reasoning | 91.0% |
| Preference (30 questions) | 86.7% |
| Multi-session counting | 83.8% |
| All | 89.6% |

Answers: GLM-5.3-Flash. Graders: GLM-5.3-Flash and DeepSeek V4.1 Flash, scores averaged. Memories saved with gpt-oss:120b, 30 memories per ordinary question and more for counting and time questions.

Some fixes came from reading earlier misses, so read the score as optimistic. The oracle variant is not comparable with full-variant results. [Setup and limits](https://vektormemory.com/research#benchmark-nov).

## LoCoMo, December 2026

All 1,540 questions (categories 1 to 4), one run, research setup.

| Question type | Score |
|---|---|
| Single-hop | 93.0% |
| Temporal | 89.1% |
| Multi-hop | 74.1% |
| Open-domain | 66.7% |
| All | 87.1% |

Answers: DeepSeek V4.1 Flash. Grader: GLM-5.3-Flash. Memory: local search for up to 150 notes with extra searches written by the model. About 8,300 tokens per answer; median local search 18 ms.

The answering rules were chosen from missed questions in the same set and include steps the app does not use, so read the score as optimistic. [Setup and limits](https://vektormemory.com/research#locomo-2026-12).

