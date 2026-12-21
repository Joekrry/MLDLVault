---
tags: [supervised, trees]
status: complete
---

# Decision Trees

## CART
Recursively partition feature space by axis-aligned splits $x_j\le t$ (Breiman et al. 1984). Each leaf predicts the majority class (or class distribution) or the mean response. Greedy: at each node choose the split maximizing impurity decrease.

## Impurity
For class proportions $p_k$ in a node: **Gini** $G=1-\sum p_k^2$; **entropy** $H=-\sum p_k\ln p_k$ ([[Entropy and Cross-Entropy]]); misclassification error $1-\max p_k$ (less sensitive for growing). Gain $=G(\text{parent})-\sum_c\frac{n_c}nG(c)$ (information gain for entropy). Regression: variance reduction (squared error). Gini and entropy rarely differ in practice.

## Finding splits
Sort each feature and scan thresholds: $O(nd\log n)$ per node. Categorical features: ordering categories by mean target gives optimal binary splits for squared error/Gini.

## Control and pruning
Fully grown trees interpolate training data (high variance). Control via maximum depth, minimum samples per leaf, minimum gain, or **cost-complexity pruning**: minimize $R(T)+\alpha\lvert T\rvert$ and choose $\alpha$ by CV ([[Structural Risk Minimization]]).

## Properties
Handles mixed types and missing values (surrogate splits), invariant to monotone feature transforms, models interactions, interpretable at small size. Limitations: piecewise-constant (poor extrapolation, stair-step approximation of smooth/diagonal boundaries), **unstable** (small data change alters the tree: high variance), bias in splits favoring high-cardinality features.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Train 100%, test poor | Unpruned | Depth, leaf size | Prune, limit depth |
| Tree changes across folds | High variance | Stability | Bagging ([[Bagging and Variance Reduction]]) |
| Biased toward ID-like features | High-cardinality splits | Importance of IDs | Remove, use gain ratio |
| Misses diagonal boundary | Axis-aligned | Plot | Feature engineering, rotation |

## Links
Related: [[Random Forests]], [[Gradient Boosting]].
