<img src="docs/banner.svg" width="100%" alt="Paper Compass. Find the research ideas few papers have tried.">

<div align="center">

# 🧭 Paper Compass

**Research paper discovery that points to what the literature has not connected yet.**

[![DBMS course project](https://img.shields.io/badge/DBMS-CD252IA-3b82f6?style=flat-square)](#team)
[![RV College of Engineering](https://img.shields.io/badge/RVCE-2025--26-f59e0b?style=flat-square)](#team)
[![Status](https://img.shields.io/badge/status-working%20prototype-22c55e?style=flat-square)]()

<p>
<img src="https://img.shields.io/badge/PostgreSQL%2016-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL 16">
<img src="https://img.shields.io/badge/pgvector-HNSW%20index-1e3a5f?style=for-the-badge" alt="pgvector">
<img src="https://img.shields.io/badge/Neo4j%205-008CC1?style=for-the-badge&logo=neo4j&logoColor=white" alt="Neo4j 5">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
<br>
<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
<br>
<img src="https://img.shields.io/badge/SPECTER2-768--d%20embeddings-143120?style=for-the-badge" alt="SPECTER2">
<img src="https://img.shields.io/badge/OpenAlex-paper%20source-3a2e0f?style=for-the-badge" alt="OpenAlex">
<img src="https://img.shields.io/badge/HDBSCAN-clusters-1e3a5f?style=for-the-badge" alt="HDBSCAN">
</p>

Paper Compass retrieves papers for a research idea, maps how the surrounding work is connected, and flags combinations of methods, tasks, datasets and settings that few papers have tried together. Every flag comes with the papers and sentences behind it.

*A candidate opportunity is a signal for human review, not proof of a research gap.*

</div>

![Paper Compass demo](docs/screenshots/demo.gif)

---

## The Problem

Researchers can find papers easily. What they still do by hand is connect them:

- **Which methods have been tried on which tasks?** The answer is spread across hundreds of abstracts.
- **Search returns lists.** It does not say which combinations are well covered and which are thin.
- **Citation tools show who cites whom**, not which ideas have never met.
- **A thin spot is not always a gap.** Without the evidence next to it, a flag is just a guess.

## What Paper Compass Does

**Pipeline:** Discover → Connect → Map → Detect → Score → Explain

| Step | Description |
|---|---|
| **1. Discover** | Hybrid search over the corpus: SPECTER2 vector search in pgvector plus a keyword baseline, merged by reciprocal rank fusion. Filters for year range, method, task, dataset and setting. |
| **2. Connect** | Exact metadata, citations and entity relationships. PostgreSQL is the authoritative store; Neo4j is a derived projection used for the paper neighbourhood graph. |
| **3. Map** | HDBSCAN clusters over the embeddings, papers per year, emerging and declining elements, and bridge papers that link clusters. |
| **4. Detect** | Counts method × task pairs from *experiments* (a paper that uses a method and a task together), and compares each pair's observed count with the count expected if the two were independent. |
| **5. Score** | Ranks the weak pairs by three normalised signals: sparsity, semantic compatibility and temporal activity. Each signal is shown, and the weights can be changed in the UI. |
| **6. Explain** | A structured evidence chain: papers that support each element, bridge work, and the nearest existing work. Citations in the explanation are checked against the evidence before they are shown. |

> **Design principle:** the database counts and the scoring code decide. A language model, if one is switched on, only phrases the evidence and is never the source of a finding.

---

## Previews

| Candidate opportunities | Evidence and explanation |
|:---:|:---:|
| <img src="docs/screenshots/02-candidates-detail-panel.png" width="100%" alt="Ranked candidate opportunities with the score, observed and expected counts, and three signals" /> | <img src="docs/screenshots/04b-candidates-evidence-drawer.png" width="100%" alt="Evidence drawer with a warning banner, grounded explanation and verified citations" /> |

| Hybrid search | Research graph |
|:---:|:---:|
| <img src="docs/screenshots/03-papers-hybrid-search.png" width="100%" alt="Hybrid search results showing vector and keyword ranks" /> | <img src="docs/screenshots/05-graph.png" width="100%" alt="Neighbourhood of one paper: authors, venue, extracted elements and citations" /> |

| Landscape | Light theme |
|:---:|:---:|
| <img src="docs/screenshots/06-landscape.png" width="100%" alt="Papers per year, clusters and most frequent elements" /> | <img src="docs/screenshots/09-candidates-light.jpg" width="100%" alt="The candidates screen in the light theme" /> |

Dark mode is "Obsidian Observatory" and light mode is "Archival Daylight". The UI also has a command palette, a story page that walks through the corpus, and an address bar that remembers the open screen, opportunity and paper.

---

## Results

Measured on the demo database `pc_demo_opps`. Every figure below comes from a file in this repo; the machine, method and caveats are written out in those files.

**What is in the demo database:** 1,999 papers, each with a SPECTER2 embedding · 1,055 experiments · 11,542 citations · 13 opportunities backed by 252 evidence rows · 20 tables and 12 materialized views · a Neo4j projection of 12,864 nodes and 34,796 relationships.

| What was measured | Result | Source |
|---|---|---|
| HNSW recall@10 against an exact scan, 200 queries | **0.9995** mean; 1 of 200 queries found 9 of 10 | [`docs/measurements.md`](docs/measurements.md) |
| Vector query, index vs exact scan (median, from Python) | **2.48 ms vs 7.04 ms** (about 2.8×); inside the database 0.50 ms vs 4.66 ms | [`docs/measurements.md`](docs/measurements.md) |
| 1-hop and 2-hop citation neighbourhood, recursive CTE vs Cypher (median) | CTE **0.63 / 0.71 ms**, Cypher 2.40 / 2.52 ms. Same papers returned in 60 of 60 cases | [`docs/measurements.md`](docs/measurements.md) |
| Temporal holdout, mean average precision, cutoffs 2020 to 2023 | The three-signal score **0.975** vs 0.488 for random when the label is "first used together after the cutoff" | [`scoring/tuning-pc_pilot.md`](scoring/tuning-pc_pilot.md) |

Two honest notes on these numbers:

- In this setup Cypher was **slower** than the recursive CTE on Postgres. That was measured on one laptop with 1,999 papers, so it says nothing general about the two databases.
- The holdout has only 1 to 10 hits per cutoff, so one swapped rank moves the score by more than the gaps between candidate weightings. We kept the original weights rather than tuning to noise.

---

## Architecture

```mermaid
flowchart LR
    O["OpenAlex API"] --> I["ingest/<br/>fetch, deduplicate,<br/>controlled vocabulary"]
    I --> X["extraction/<br/>rules-v1 experiment tuples<br/>with source sentences"]
    X --> L["db/loaders<br/>vocabulary, papers,<br/>extractions, views"]
    I --> L
    L --> PG[("PostgreSQL 16<br/>+ pgvector<br/>authoritative store")]
    PG -- "idempotent batch sync" --> NG[("Neo4j 5<br/>derived graph")]
    PG --> S["scoring/<br/>counts, signals, ranking,<br/>temporal holdout"]
    PG --> R["rag/<br/>evidence chain,<br/>citation check"]
    NG --> G["graph/<br/>clusters, trends, bridges"]
    S --> A["api/ FastAPI"]
    R --> A
    G --> A
    PG --> A
    A -- "HTTP only" --> U["ui/<br/>React + Vite + TypeScript"]

    classDef store fill:#10151f,stroke:#232a3b,color:#f2f4f8;
    classDef det fill:#143120,stroke:#22c55e,color:#f2f4f8;
    classDef app fill:#1e3a5f,stroke:#3b82f6,color:#f2f4f8;

    class PG,NG store;
    class S,R,G det;
    class A,U app;
```

A shared `paper_id` links all three stores. Neo4j is rebuilt from PostgreSQL, so the two cannot disagree about which papers exist.

**Key modelling decision.** An `experiment` row means a paper used a method, dataset, task and setting *together*. Co-occurrence in an abstract is not enough to say a method was evaluated on a dataset, so every combination count comes from experiments, and each extracted link keeps the sentence it came from.

---

## What's Real vs. Limited

We would rather say this up front.

| Component | Status |
|---|:---:|
| Corpus | 🟢 **Real**: papers, authors, venues and citations from OpenAlex. One domain only: NLP, centred on low-resource machine translation |
| Search | 🟢 **Real**: SPECTER2 embeddings, pgvector HNSW index, keyword baseline, hybrid ranking |
| Extraction | 🟡 **Rules, not a model**: `rules-v1` matches a curated vocabulary of 125 terms (54 methods, 41 datasets, 18 tasks, 12 settings). Only about 10% of extracted tuples name a dataset, so Method × Task is the pair that is scored |
| Extraction accuracy | 🟡 **Not measured against people.** The check set was labelled by two regex passes, so it compares two rule-based systems. A set labelled by people is still to do |
| Scoring | 🟢 **Real**, 🟡 **small corpus**: Method × Task has 399 papers in its universe and 88 observed pairs. Weights were chosen on this corpus and should be re-tuned if it grows |
| Opportunities | 🟡 **Candidates for review.** The holdout shows predictive signal inside this corpus, not that a pair is a real research gap |
| Explanation | 🟢 **Deterministic template** with verified citations. The optional LLM phrasing (`rag/llm_summary.py`) is off by default and has not been shown live; `/rag/query` still answers 501 |
| Neo4j | 🟢 **Real** derived projection, checked against Postgres citation rows |
| Scale | 🟡 **One laptop**, about 2,000 papers. Not tested at larger sizes |

---

## Getting Started

You need Docker, Python 3.12 and Node 22.12 or newer. The commands are PowerShell, as the team developed on Windows.

### 1. Start the databases

```powershell
cd db
Copy-Item .env.example .env      # then set your own passwords
docker compose up -d --build     # PostgreSQL 16 + pgvector, and Neo4j 5
```

### 2. Build the data (or restore a dump)

```powershell
# Fetch papers from OpenAlex, write the controlled vocabulary, extract experiment tuples
python ingest/fetch_openalex.py --query "machine translation low-resource" --count 500 --out ingest/data/papers_pilot.jsonl
python ingest/create_vocabulary.py
python extraction/extract.py --papers ingest/data/papers_pilot.jsonl --vocab ingest/data/vocabulary.jsonl --out extraction/data/extractions_pilot.jsonl

# Check the three data files (a dry run: it does not touch the database)
python ingest/test_pilot_integrity.py

# Load into PostgreSQL in dependency order and refresh the 12 materialized views
cd db
python -m loaders load-all `
  --vocabulary ..\ingest\data\vocabulary.jsonl `
  --papers ..\ingest\data\papers_pilot.jsonl `
  --extractions ..\extraction\data\extractions_pilot.jsonl `
  --refresh
```

The committed `ingest/data/` files already hold the deduplicated pilot corpus (1,975 papers), so you can skip the fetch and extraction and go straight to loading. Loaders can also be run one at a time: `load-vocabulary`, `load-papers`, `load-extractions`, `refresh-views`. Unmapped entities are rejected to `db/rejects/` and never create vocabulary.

Paper embeddings are written by `db/embeddings/` (SPECTER2, about 0.13 s per paper on CPU). It has its own Python 3.12 environment because it needs torch; the steps and the roughly 0.9 GB model download are in [`db/README.md`](db/README.md).

### 3. Prepare the derived data

```powershell
python -m api.prepare_demo       # scores Method x Task, computes clusters, syncs Neo4j
```

### 4. Run the API and the UI

```powershell
# terminal 1: the API on http://127.0.0.1:8000 (interactive docs at /docs)
powershell -File api\run-api.ps1

# terminal 2: the UI on http://127.0.0.1:5173
cd ui
npm ci
npm run dev
```

Check `http://127.0.0.1:8000/health`. Vector and hybrid search work once `query_encoder.loaded` is `true`, which takes under a minute after the API starts. To try the UI without any database, start the API with `PC_API_MOCK=1`; every screen then shows an orange **MOCK DATA** banner.

### Run the tests

```powershell
cd db; python -m pytest                  # schema, loaders, retrieval (needs the database container)
python -m pytest scoring api extraction  # needs requirements-person3.txt; integration tests need the databases
cd ui; npm test                          # Vitest, includes axe accessibility checks
```

---

## Project Structure

```text
ingest/       OpenAlex fetch, deduplication, controlled vocabulary and its provenance
extraction/   rules-v1 extractor, check set, evaluation, accuracy report
db/           init.sql, Dockerfile, compose file, loaders/, retrieval/, embeddings/, tests/
graph/        Neo4j sync, Cypher queries, clusters, trends, bridge papers
scoring/      pair counts, signals, ranking, sensitivity, temporal holdout, tuning
rag/          evidence chain, nearest existing work, citation check, optional LLM phrasing
api/          FastAPI endpoints, request and response schemas, mock mode, demo preparation
ui/           React + Vite + TypeScript + Tailwind single-page app
scripts/      measurement scripts (HNSW recall, citation hops)
docs/         measurements, demo runbook, screenshots
context/      the project context the team built against (see below)
```

---

## Documentation

| Document | What it is |
|---|---|
| [`context/AGENTS.md`](context/AGENTS.md) | Start here: index, hard rules, folder ownership, wording rules |
| [`context/project-context.md`](context/project-context.md) | Problem, positioning, architecture, scope |
| [`context/data-and-contracts.md`](context/data-and-contracts.md) | Schema, Neo4j model, extraction format, opportunity object, API |
| [`context/build-plan.md`](context/build-plan.md) | Ownership, phases, evaluation, risks |
| [`context/decisions-and-progress.md`](context/decisions-and-progress.md) | Decision log and per-person progress |
| [`docs/measurements.md`](docs/measurements.md) | HNSW recall and CTE vs Cypher measurements |
| [`docs/demo-runbook.md`](docs/demo-runbook.md) | The checked demo script, setup checklist and known issues |
| [`scoring/tuning-pc_pilot.md`](scoring/tuning-pc_pilot.md) | Temporal holdout and the choice of weights |
| [`extraction/accuracy_report.md`](extraction/accuracy_report.md) | Extraction coverage and what is not yet measured |
| [`ui/README.md`](ui/README.md) | UI panes, commands, accessibility checks |

Schema and contract changes need a team decision (see the hard rules in [`context/AGENTS.md`](context/AGENTS.md)).

## Known limitations

- **One domain and one pair type.** The corpus is NLP centred on low-resource machine translation, and only Method × Task has enough data to score.
- **Rule-based extraction.** It misses anything outside the vocabulary, and its accuracy has not been checked by people.
- **Duplicate-looking titles remain.** Deduplication merged 25 records; 37 repeated titles are still listed for review in `ingest/repeated-titles-review.md`.
- **Speech translation and quality estimation are thin** (about 7 to 8 papers each), so queries on them return few strong matches. Enriching them is proposed, not done.
- **The LLM explanation path is not live.** The shown explanation is the deterministic template.
- **No authentication.** The API is meant for local use.

---

## Team

DBMS course project (CD252IA), RV College of Engineering, Bengaluru, 2025-26. Guide: Prof. Nitya K.

| Name | Area | GitHub |
|---|---|---|
| Samarth Kulkarni | Data ingestion and extraction | [@SamarthKulkarni-2005](https://github.com/SamarthKulkarni-2005) |
| Samarth P Rao | Database, retrieval and search, UI rework | [@Atomiicradius](https://github.com/Atomiicradius) |
| Samarth Sainath Naik | Scoring, graph and API | [@Sxmxrth05](https://github.com/Sxmxrth05) |
