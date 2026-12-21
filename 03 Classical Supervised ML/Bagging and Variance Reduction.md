---
tags: [supervised, ensembles, variance]
status: complete
---

# Bagging and Variance Reduction

## Method
Bootstrap aggregation (Breiman 1996): draw $B$ bootstrap samples, train a model on each, average predictions (regression) or vote (classification) ([[Bootstrap and Resampling]]). Each bootstrap sample contains about 63.2% distinct points; the rest are out-of-bag (OOB) and give a free validation estimate.

## Variance of an average
For $B$ identically distributed predictors with variance $\sigma^2$ and pairwise correlation $\rho$:
$$\operatorname{Var}\Big(\frac1B\sum\hat f_b\Big)=\rho\sigma^2+\frac{1-\rho}B\sigma^2.$$
Averaging removes the second term as $B\to\infty$ but not the correlated part $\rho\sigma^2$ ([[Expectation Variance and Covariance]]). So bagging helps most for high-variance, low-bias learners (deep trees), and gains saturate in $B$ (more trees never overfit in the sense of variance, but cost grows). Bias is unchanged (slightly larger due to sampling).

## When it helps
Unstable learners where small data changes alter predictions: unpruned trees, neural nets; little help for stable ones (linear models, $k$-NN with large $k$). Reducing $\rho$ by additional randomization leads to random forests ([[Random Forests]]).

## OOB error
Predict each point using only trees that did not train on it; average error approximates leave-one-out/CV error without a held-out set (valid when the bootstrap resembles the test distribution).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| No gain from bagging | Low-variance base learner | Compare single vs bagged | Use more flexible base |
| High correlation among members | Same strong features dominate | Prediction correlation | Feature subsampling |
| Slow inference | Many models | Latency | Distill, fewer trees |

## Links
Related: [[Decision Trees]], [[Ensemble Diversity Theory]].
