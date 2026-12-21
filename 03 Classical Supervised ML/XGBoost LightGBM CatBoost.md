---
tags: [supervised, ensembles, boosting, software]
status: complete
---

# XGBoost, LightGBM and CatBoost

Gradient boosting implementations ([[Gradient Boosting]]) that differ in algorithmic choices.

## XGBoost (Chen and Guestrin 2016)
Uses a **second-order Taylor expansion** of the loss: for a tree with leaf values $w_j$, objective $\approx\sum_j\big[G_jw_j+\tfrac12(H_j+\lambda)w_j^2\big]+\gamma T$, with $G_j=\sum_{i\in j}g_i$, $H_j=\sum_{i\in j}h_i$ (first and second derivatives, [[Second-Order Methods]]). Optimal leaf $w_j^*=-\frac{G_j}{H_j+\lambda}$; split gain $=\tfrac12\Big[\frac{G_L^2}{H_L+\lambda}+\frac{G_R^2}{H_R+\lambda}-\frac{G^2}{H+\lambda}\Big]-\gamma$. Built-in L2 and complexity penalties, learned default direction for missing values, histogram or exact split finding, column subsampling.

## LightGBM (Ke et al. 2017)
Histogram-based splits (bin features, cheap gradient histograms), **leaf-wise** (best-first) tree growth rather than level-wise (lower loss per leaf but can overfit; control with `num_leaves`, min data per leaf), GOSS (keep large-gradient examples, subsample small ones), exclusive feature bundling for sparse features. Very fast on large data.

## CatBoost (Prokhorenkova et al. 2018)
**Ordered target statistics** for categorical features: encode each example using only preceding examples in a random permutation, avoiding target leakage; **ordered boosting** reduces prediction shift; symmetric (oblivious) trees. Strong defaults on categorical-heavy data.

## Practical choices
All three give similar accuracy when tuned; differences in speed, memory, categorical handling. Key tuning: learning rate and number of trees (with early stopping), depth or leaves, regularization (min child weight, lambda), subsampling.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Overfit on small data | Leaf-wise growth, too many leaves | Val curve | Fewer leaves, more min data |
| Target leakage with encoded categories | Naive target encoding | CV vs holdout | Ordered encoding |
| Different results across libraries | Defaults, binning | Configs | Match settings |
| Train-serve skew | Missing-value handling differences | [[Train-Test Mismatch]] | Align preprocessing |

## Links
Related: [[Tree Ensemble Failure Modes]], [[Decision Trees]].
