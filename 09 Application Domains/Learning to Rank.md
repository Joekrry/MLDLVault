---
tags: [recsys, ranking, search]
status: complete
---

# Learning to Rank

Train a scoring function $f(x_{qd})$ on query-document (or user-item) features so the induced ordering is good under ranking metrics ([[Ranking Metrics]]).

## Approaches
| Family | Loss | Notes |
|---|---|---|
| Pointwise | Regression/classification on relevance labels | Simple; ignores list structure ([[Regression Loss Functions]]) |
| Pairwise | RankNet $\ln(1+e^{-(s_i-s_j)})$; hinge | Optimizes pairwise accuracy; not top-heavy ([[Ranking and Metric Learning Losses]]) |
| Listwise | ListNet (cross-entropy of top-1 permutation distributions), ListMLE | Closer to list metrics |
| Metric-driven | **LambdaRank/LambdaMART** (Burges): pairwise gradients ("lambdas") scaled by $\lvert\Delta\text{NDCG}\rvert$ of swapping the pair; LambdaMART uses gradient-boosted trees ([[Gradient Boosting]]) | Long-standing strong baseline on feature-based LTR |

Ranking metrics (NDCG, MAP) are piecewise constant in scores, so surrogates are needed; lambda gradients work empirically. Neural LTR: cross-encoder rerankers (BERT-style), listwise attention over candidates, softmax cross-entropy with sampled negatives.

## Data
Graded relevance judgments or clicks. **Clicks are biased:** position bias (higher ranks get more clicks regardless of relevance), trust bias, selection bias; unbiased LTR corrects with inverse propensity weighting ([[Bias in Recommender Feedback]]). Features: query-document match (BM25), freshness, popularity, personalization.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Reproduces current ranking | Position-biased click labels | Result by position | Propensity correction, randomization |
| Offline NDCG up, online flat | Label/metric mismatch | A/B test ([[Offline versus Online Evaluation]]) | Better labels |
| Query-level overfitting | Few queries | Variance across queries | Query-grouped CV |

## Links
Related: [[Two-Tower and Retrieval Models]], [[Retrieval-Augmented Generation]].
