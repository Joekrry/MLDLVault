---
tags: [evaluation, ranking, retrieval]
status: complete
---

# Ranking Metrics

For a query, a model returns a ranked list; relevance labels $\text{rel}_i$ (binary or graded) are known for the items.

## Definitions
Let the list be ordered by score and $k$ a cutoff.
| Metric | Definition |
|---|---|
| Precision@$k$ | $\frac{1}{k}\sum_{i\le k}\mathbb 1[\text{rel}_i>0]$ |
| Recall@$k$ | relevant items in top $k$ divided by total relevant |
| Reciprocal rank | $1/\text{rank of first relevant}$; MRR averages over queries |
| Average precision | $\frac1{R}\sum_k P@k\cdot\mathbb 1[\text{rel}_k>0]$, with $R$ the number of relevant items; MAP averages over queries |
| DCG@$k$ | $\sum_{i=1}^k\frac{2^{\text{rel}_i}-1}{\log_2(i+1)}$ (a common gain form; some use $\text{rel}_i$ directly) |
| NDCG@$k$ | DCG@$k$ divided by DCG@$k$ of the ideal ordering, in $[0,1]$ |

## Properties
- NDCG handles graded relevance and discounts lower positions; MAP and MRR assume binary relevance.
- Metrics at cutoff $k$ ignore everything below $k$ and are non-differentiable, so training uses surrogate losses (pairwise, listwise).
- NDCG depends on the gain and discount convention; state it. Queries with no relevant items need a stated convention (often excluded or scored 0).
- Average over queries, not items, so that heavy queries do not dominate.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Metric rises, user satisfaction does not | Offline labels biased by past ranker (position bias, exposure) | Compare with online results ([[Offline versus Online Evaluation]]) | Counterfactual or randomized data |
| Large variance across queries | Few queries, heavy-tailed difficulty | Per-query distribution | Paired tests ([[Statistical Comparison of Models]]) |
| Unlabeled items treated as irrelevant | Incomplete judgments | Pooling coverage | Condensed lists or judged-only metrics |

## Links
Related: [[Precision-Recall Curves and Average Precision]], [[Recommender Systems]].
