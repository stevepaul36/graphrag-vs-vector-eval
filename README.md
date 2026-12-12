# Graph-Based Retrieval vs Vector Search: A Fair Comparison

> Does GraphRAG actually beat production vector search on a real corpus once the comparison is fair?

**Live page:** https://graphrag-vs-vector-eval.onrender.com
**Guidebook:** [docs/GUIDEBOOK.md](docs/GUIDEBOOK.md)
**Status:** architecture and plan done; implementation in progress.

## Problem
GraphRAG papers report big wins on public benchmarks, but a knowledge graph is the most expensive retrieval component to build and keep fresh. A company needs to know whether the gain survives on its own corpus — and comparisons are easy to rig by accident (e.g. one side gets a reranker, the other doesn't).

## Goal
Build a HippoRAG-2-style graph retriever and a strong vector baseline over the same corpus, change one component at a time (reranker, chunking, embedding model), judge every retrieved passage with a calibrated LLM judge, and test differences for significance.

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
Independent re-implementation by Allwin Steve Paul J, using public data only. Inspired by the public abstract of University of Toronto MScAC project 1556 (partner: Mash). Not affiliated with or endorsed by Mash or the original project team.
