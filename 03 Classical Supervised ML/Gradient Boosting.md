---
tags: [supervised, ensembles, boosting]
status: complete
---

# Gradient Boosting

## Idea
Gradient boosting (Friedman 2001) builds an additive model $F_M(x)=\sum_{m=1}^M\nu\,\gamma_mh_m(x)$ by **functional gradient descent**: minimize $\sum\ell(y_i,F(x_i))$ over functions.

## Algorithm
Start $F_0=\arg\min_c\sum\ell(y_i,c)$. For $m=1..M$:
1. Pseudo-residuals $r_{im}=-\partial\ell(y_i,F(x_i))/\partial F(x_i)\big|_{F_{m-1}}$ (negative gradient; for squared loss, ordinary residuals $y-F$).
2. Fit a small regression tree $h_m$ to $r_{im}$.
3. Line search for leaf values $\gamma_m=\arg\min\sum\ell(y_i,F_{m-1}+\gamma h_m)$.
4. $F_m=F_{m-1}+\nu\gamma_mh_m$, learning rate (shrinkage) $\nu$.
Works for any differentiable loss (logistic, Huber, quantile, ranking) ([[Gradient Descent]], [[Regression Loss Functions]]); with exponential loss it recovers AdaBoost ([[AdaBoost]]).

## Regularization
Shrinkage $\nu\in[0.01,0.3]$ (smaller needs more trees; best generalization), tree depth (3 to 8 controls interaction order), subsampling rows (stochastic gradient boosting) and columns, minimum leaf size, L1/L2 on leaf values, early stopping on validation ([[Early Stopping]]).

## Properties
Strong on tabular data; bias-reducing (contrast with bagging); sequential so training is harder to parallelize; sensitive to noisy labels with unbounded losses; cannot extrapolate beyond leaf values.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Validation worsens with more trees | Overfitting | Validation curve in $M$ | Early stopping, smaller $\nu$ |
| Train loss low, val high | Deep trees, small data | Depth | Shallow trees, subsample |
| Noisy labels memorized | Many trees, weak regularization | [[Label Noise Diagnosis]] | Robust loss, regularize |
| Categorical leakage | Target encoding | [[Leakage Detection]] | Ordered encoding ([[XGBoost LightGBM CatBoost]]) |

## Links
Related: [[Random Forests]], [[Stacking and Blending]].
