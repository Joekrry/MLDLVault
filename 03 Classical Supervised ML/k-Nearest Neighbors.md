---
tags: [supervised, instance-based]
status: complete
---

# k-Nearest Neighbors

## Method
Predict from the $k$ training points closest to $x$: majority vote (classification) or mean (regression), optionally weighted by inverse distance. No training; storage and query cost $O(nd)$ brute force, reduced by KD-trees/ball trees (effective at low $d$) or approximate indices (HNSW, product quantization) at scale.

## Distance
Euclidean, Manhattan, cosine, Mahalanobis, or a learned metric ([[Ranking and Metric Learning Losses]]). Features must be scaled ([[Norms and Inner Products]]); irrelevant features add noise.

## Statistical properties
- **Cover and Hart (1967):** the asymptotic 1-NN error is at most $2R^*(1-R^*)\le2R^*$, twice the Bayes error ([[Bayes Optimal Predictor and Irreducible Error]]).
- **Stone (1977):** $k$-NN is universally consistent if $k\to\infty$ and $k/n\to0$.
- Small $k$: low bias, high variance (jagged boundary); large $k$: smoother, higher bias ([[Bias-Variance Tradeoff]]). Choose $k$ by cross-validation (odd $k$ for binary).

## Curse of dimensionality
Distances concentrate and neighborhoods become non-local as $d$ grows; sample size needed grows exponentially unless intrinsic dimension is low ([[Curse of Dimensionality]], [[Manifold Hypothesis]]). Remedies: dimensionality reduction, feature selection, learned embeddings.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Poor accuracy, high $d$ | Distance concentration | Nearest/farthest ratio | Reduce dimension, embed |
| Dominated by one feature | Unscaled features | Feature scales | Standardize |
| Slow queries | Brute force | Latency | ANN index |
| Imbalanced classes outvoted | Majority dominates | Per-class recall | Weighted voting |
| Leakage via duplicates | Test points in train | [[Duplicate and Near-Duplicate Detection]] | Deduplicate |

## Links
Related: [[Kernel Trick and Mercer Theorem]], [[Decision Trees]].
