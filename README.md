# Graph-Based Retrieval vs Vector Search: A Fair Comparison

> Does GraphRAG actually beat production vector search on a real corpus once the comparison is fair?

**Live page:** https://graphrag-vs-vector-eval.onrender.com
**Guidebook:** [docs/GUIDEBOOK.md](docs/GUIDEBOOK.md)
**Status:** architecture and plan done; implementation in progress.

## What this project is
GraphRAG builds a knowledge graph (entities and how they relate) over a document collection and searches the graph instead of only comparing text embeddings. Papers report big gains, but graphs are expensive to build and keep up to date. A company needs to know whether the gain is real on its kind of data and whether the comparison was fair. A common mistake is giving one system a reranker and not the other. This project builds both systems on the same corpus, changes one component at a time, and tests whether the differences are statistically significant.

## How my version differs from the original
The original compared against one company's production search on its private corpus. Mine uses an open multi-hop news corpus, includes the graph build cost ($, tokens, minutes) in the verdict, and publishes the full ablation table.

## Plan
A vs B with the matched reranker is the headline. Run once without the reranker to show how an unfair comparison flips the conclusion.

**First deliverable (MVP):** MAP / nDCG@10 / Recall@10 for A and B, with and without the matched reranker, with CIs and graph build time.

## Repository layout
```
docs/GUIDEBOOK.md   architecture, data, evaluation plan, milestones
site/index.html     project page served on Render (static)
src/                implementation (added milestone by milestone)
experiments/        configs and run scripts
results/            outputs, tables and figures
render.yaml         Render static-site blueprint
```

## Quick start
```bash
python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e .
```

## Attribution
Independent project by Allwin Steve Paul J on different open data. Inspired by the public abstract of University of Toronto MScAC project 1556 (partner: Mash). Not affiliated with or endorsed by Mash or the original project team.
