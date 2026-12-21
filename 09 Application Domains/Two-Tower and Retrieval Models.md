---
tags: [recsys, retrieval, embeddings]
status: complete
---

# Two-Tower and Retrieval Models

## Architecture
Industrial recommenders use cascades: **candidate generation** (hundreds from millions), then ranking ([[Learning to Rank]]), then re-ranking. A **two-tower model** has a user/context tower $f(u)\in\mathbb R^d$ and an item tower $g(i)\in\mathbb R^d$; score $s(u,i)=f(u)^\top g(i)$. Item embeddings are precomputed and indexed for **approximate nearest neighbor** search (HNSW, ScaNN, FAISS IVF-PQ), so retrieval is sublinear ([[k-Nearest Neighbors]], [[Embeddings and Representations]]). Limitation: user-item interaction only through a dot product (no cross features).

## Training
Sampled softmax / InfoNCE: $-\ln\frac{\exp(s(u,i^+)/\tau)}{\sum_{j\in\mathcal N}\exp(s(u,j)/\tau)}$ ([[Ranking and Metric Learning Losses]]). **Negative sampling** is crucial: in-batch negatives (cheap but biased toward popular items; correct logits by subtracting $\ln p_j$, Yi et al. 2019), uniform random negatives, hard negatives mined from ANN neighbors (risk of false negatives), cross-batch memories; mixed negative sampling combines them.

## Practice
Item and user features (IDs, categoricals, text, content embeddings) help cold start; a separate item tower gives embeddings for new items from features; index rebuild latency; several retrieval sources merged; calibration between retrieval and ranking stages. Evaluate recall@$k$ of the final ranker's positives ([[Ranking Metrics]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Popular-item bias | In-batch sampling bias | Popularity of recommendations | Logit correction, mixed negatives |
| Embedding collapse | Weak negatives | Embedding variance | More/harder negatives |
| Low retrieval recall despite good ranker | Two-tower capacity | Recall of ideal items | Multiple user embeddings, richer interaction |
| Index staleness | Delayed updates | Freshness | Incremental indexing |

## Links
Related: [[Collaborative Filtering and Matrix Factorization]], [[Retrieval-Augmented Generation]].
