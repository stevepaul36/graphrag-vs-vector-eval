# Guidebook — Graph-Based Retrieval vs Vector Search: A Fair Comparison

_Living design doc. Update it as each milestone lands._

## 1. Problem
GraphRAG papers report big wins on public benchmarks, but a knowledge graph is the most expensive retrieval component to build and keep fresh. A company needs to know whether the gain survives on its own corpus — and comparisons are easy to rig by accident (e.g. one side gets a reranker, the other doesn't).

## 2. Goal and success criteria
Build a HippoRAG-2-style graph retriever and a strong vector baseline over the same corpus, change one component at a time (reranker, chunking, embedding model), judge every retrieved passage with a calibrated LLM judge, and test differences for significance.

**Done means:** every milestone below is merged, results in `results/` are reproducible from one command, and the project page shows real numbers with confidence intervals.

## 3. Architecture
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

## 4. Components
| Component | Responsibility |
|---|---|
| Corpus loader | Chunk a public enterprise-like corpus; keep stable passage IDs. |
| Vector baseline | Dense (bge/e5) + BM25 hybrid, the realistic production setup. |
| Graph retriever | LLM triple extraction → entity graph → personalized PageRank to passages. |
| Matched reranker | Same cross-encoder on both arms so the comparison is apples to apples. |
| Judge + stats | Pool top-k from both systems, judge each passage once, paired significance tests. |

## 5. Data (public only)
- Public enterprise-style corpora: BEIR subsets (FiQA, TREC-COVID), the Enron email corpus, or a company wiki dump (e.g. GitLab handbook).
- ~150 real-style user questions; a human-labelled subset to calibrate the LLM judge.

## 6. Evaluation
- MAP, nDCG@10, Recall@k on pooled judgments
- Judge–human agreement (Cohen's kappa)
- Graph build cost (tokens, $, hours) and query latency
- Significance: paired bootstrap 95% CI

Conventions shared across all my projects:
- Repeat each run (≥3 seeds or resamples) and report 95% confidence intervals.
- Log tokens, dollars and latency for every LLM call.
- Any LLM judge gets a human-labelled calibration sample and an agreement score.
- One command reproduces every table: `python -m experiments.run --config experiments/<name>.yaml`.

## 7. Milestones
1. **M1** – Corpus + question set + vector/BM25 baseline
2. **M2** – Graph construction pipeline with cost logging
3. **M3** – Pooled LLM judging + human calibration sample
4. **M4** – Ablations one component at a time
5. **M5** – Cost/benefit report and recommendation page

## 8. Tech stack
Python, HippoRAG/own implementation, NetworkX, igraph, bge/e5 embeddings, BM25 (Pyserini), cross-encoder reranker, LLM judge

## 9. Risks and mitigations
| Risk | Mitigation |
|---|---|
| Public data is easier than the real enterprise setting | Say so plainly; design the pipeline so data swaps in through one loader |
| LLM API cost grows with sweeps | Cache every call by hash; small pilot before full runs; local models where possible |
| Unfair baselines | Change one component at a time; give the baseline the same reranker/budget |

## 10. How this connects to my background
Directly reuses my LLM-as-judge and confidence-interval tooling from the Multimodal LLM Benchmark Suite, plus my Elasticsearch hybrid ranking experience.

## 11. Interview talking points
- What the bottleneck is and how I measured it, not just which model I used.
- The fairest baseline I could build, and what changed when I made it fair.
- Cost, latency and reliability numbers alongside accuracy.

## 12. Attribution
Inspired by the public abstract of University of Toronto MScAC project 1556 (partner: Mash). This is an independent re-implementation on public data; it is not affiliated with or endorsed by Mash.
