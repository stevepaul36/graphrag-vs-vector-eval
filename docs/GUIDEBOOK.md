# Guidebook — Graph-Based Retrieval vs Vector Search: A Fair Comparison

_Living design doc. Update it as each milestone lands._

## 1. The project in plain words
GraphRAG builds a knowledge graph (entities and how they relate) over a document collection and searches the graph instead of only comparing text embeddings. Papers report big gains, but graphs are expensive to build and keep up to date. A company needs to know whether the gain is real on its kind of data and whether the comparison was fair. A common mistake is giving one system a reranker and not the other. This project builds both systems on the same corpus, changes one component at a time, and tests whether the differences are statistically significant.

## 2. What I'm building
Build a light HippoRAG-style entity-graph retriever and a strong hybrid vector baseline over the same open corpus, change one component at a time (reranker, chunking, embedding model), score against gold evidence, and test the differences for significance.

## 3. How my version differs from the original
The original compared against one company's production search on its private corpus. Mine uses an open multi-hop news corpus, includes the graph build cost ($, tokens, minutes) in the verdict, and publishes the full ablation table.

The original project (University of Toronto MScAC, partner Mash) is the inspiration only. **Datasets, domain and implementation here are my own choices**, and no results from the original are reused or claimed.

## 4. Approach options
| Option | What it is |
|---|---|
| **A. Vector + BM25 hybrid baseline** | A realistic production setup: dense embeddings + BM25, fused with reciprocal rank fusion. |
| **B. Entity graph + personalized PageRank (recommended)** | Extract entities per passage (spaCy NER, which is free, or an LLM on a sample), link passages that share entities, and run personalized PageRank from the entities in the question. This is a light, HippoRAG-style approach. |
| **C. LLM triple extraction graph (stretch)** | Richer edges from an LLM. Run it only on a sample to estimate the cost/benefit. |
| **Fairness protocol** | The same cross-encoder reranker on both arms, the same k and the same token budget. Bootstrap 95% CIs and paired permutation tests. |

**Recommended path:** A vs B with the matched reranker is the headline. Run once without the reranker to show how an unfair comparison flips the conclusion.

## 5. Architecture
```mermaid
flowchart LR
  C[(Corpus<br/>~100K passages)] --> E1[Embed + index<br/>vector baseline]
  C --> K[OpenIE triples<br/>LLM extraction]
  K --> G[(Knowledge graph)]
  G --> P[Personalized PageRank<br/>HippoRAG-2 style]
  Q[Questions] --> E1
  Q --> P
  E1 --> RR[Shared reranker]
  P --> RR
  RR --> J[LLM relevance judge<br/>+ human audit sample]
  J --> S[MAP · nDCG@10 · Recall<br/>paired bootstrap / permutation]
```

| Component | Responsibility |
|---|---|
| Corpus loader | Chunk a public enterprise-like corpus; keep stable passage IDs. |
| Vector baseline | Dense (bge/e5) + BM25 hybrid, the realistic production setup. |
| Graph retriever | LLM triple extraction → entity graph → personalized PageRank to passages. |
| Matched reranker | Same cross-encoder on both arms so the comparison is apples to apples. |
| Judge + stats | Pool top-k from both systems, judge each passage once, paired significance tests. |

## 6. Open data
- MultiHop-RAG (2024): ~600 news articles and ~2,500 multi-hop queries with gold evidence, designed for testing RAG across documents.
- BEIR FiQA-2018 (finance Q&A forum): single-hop control set, to show when the graph does not help.

Check each dataset's licence before redistributing anything. Keep raw data out of git (`data/raw/` is ignored) and commit only download scripts.

## 7. Zero-cost plan
Free: spaCy NER for the graph, bge-small embeddings, MiniLM cross-encoder on CPU. Gold evidence in MultiHop-RAG means no LLM judge is needed for the retrieval metrics.

Shared rules across my projects:
- **Local first.** Ollama with Qwen3-4B / Llama-3.2-3B (Q4) fits the 6 GB RTX 3060. Install the CUDA build of torch for GPU work.
- **Free tiers second.** Gemini API free tier or OpenRouter `:free` models, with a hard cap on calls in code. Check current free-tier limits before a run.
- **Cache every LLM call** (hash of model + prompt → response on disk), so reruns cost nothing.
- **Pilot first**: 20 questions end to end before any full run.

## 8. How it's measured
- MAP, nDCG@10, Recall@k on pooled judgments
- Judge–human agreement (Cohen's kappa)
- Graph build cost (tokens, $, hours) and query latency
- Significance: paired bootstrap 95% CI

Conventions:
- Repeat runs (≥3 seeds or bootstrap resamples) and report 95% confidence intervals.
- Log tokens and latency for every model call.
- Any LLM judge gets a human-checked sample and an agreement score.
- One command reproduces every table: `python -m experiments.run --config experiments/<name>.yaml`.

## 9. Scope and timeline (about 5 working days)
**MVP, the version I show companies:** MAP / nDCG@10 / Recall@10 for A and B, with and without the matched reranker, with CIs and graph build time.

**Stretch, only if time remains:** LLM-extracted triples on a 10% sample, with the extrapolated cost.

Full milestone list:
1. **M1** – Corpus + question set + vector/BM25 baseline
2. **M2** – Graph construction pipeline with cost logging
3. **M3** – Pooled LLM judging + human calibration sample
4. **M4** – Ablations one component at a time
5. **M5** – Cost/benefit report and recommendation page

## 10. Tech stack
Python, spaCy, NetworkX, bge-small embeddings, rank-bm25, MiniLM cross-encoder, scipy

## 11. Risks and mitigations
| Risk | Mitigation |
|---|---|
| Open data is easier than a real enterprise setting | Say so plainly; one loader interface so other data swaps in |
| Free-tier limits or rate limits | Cache, pilot small, local model as fallback |
| Unfair baselines | Change one component at a time; give baselines the same reranker/budget |
| Running out of time | Ship the MVP first; stretch goals are optional |

## 12. How this connects to my background
Directly reuses my LLM-as-judge and confidence-interval tooling from the Multimodal LLM Benchmark Suite, plus my Elasticsearch hybrid ranking experience.

## 13. Interview talking points
- What the bottleneck was and how I measured it, not just which model I used.
- The fairest baseline I could build, and what changed when I made it fair.
- Cost, latency and reliability alongside accuracy.
- What I'd do with the company's real data, and why my open-data result is still informative.

## 14. Attribution
Inspired by the public abstract of University of Toronto MScAC project 1556 (partner: Mash). This is an independent implementation on different open data; it is not affiliated with or endorsed by Mash.
