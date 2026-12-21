---
tags: [supervised, linear-models, regularization]
status: complete
---

# Elastic Net

## Definition
$\min\frac1{2n}\lVert y-Xw\rVert^2+\lambda\big[\alpha\lVert w\rVert_1+\tfrac{1-\alpha}2\lVert w\rVert_2^2\big]$ (Zou and Hastie 2005). $\alpha=1$ is lasso, $\alpha=0$ ridge. Strictly convex for $\alpha<1$, so the solution is unique.

## Why
Lasso's weaknesses: with a group of highly correlated features it keeps one at random and is unstable; it selects at most $n$ variables when $d>n$. The L2 term induces a **grouping effect**: strongly correlated features get similar coefficients, so they enter or leave together. The ridge component also stabilizes the solution when $X^\top X$ is ill-conditioned ([[Condition Number and Numerical Linear Algebra]]).

## Solving
Coordinate descent with update $w_j\leftarrow\frac{S(\tilde z_j,\lambda\alpha)}{1+\lambda(1-\alpha)}$ where $S$ is soft-thresholding ([[Lasso and Sparsity]], [[Coordinate Descent]]); equivalent to a lasso on augmented data. Priors view: product of Gaussian and Laplace ([[Regularization as MAP Estimation]]).

## Tuning
Two hyperparameters, $\lambda$ (log grid) and $\alpha$ (a few values, e.g. 0.1, 0.5, 0.9, 1) by cross-validation ([[Cross-Validation]]). Standardize inputs first.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Too many correlated features retained | $\alpha$ small | Coefficient path | Raise $\alpha$ |
| Double shrinkage biases coefficients | Naive elastic net | Rescale by $(1+\lambda(1-\alpha))$ in original paper | Use refit |
| Slow CV | Two-parameter grid | Warm starts along path | Coarse $\alpha$ grid |

## Links
Related: [[Ridge Regression]], [[Generalized Linear Models]].
