---
tags: [supervised, nonparametric, smoothing]
status: complete
---

# Splines and GAMs

## Regression splines
Piecewise polynomials of degree $m$ joined at **knots** with continuity of derivatives up to order $m-1$ (cubic: $C^2$). Represented with a B-spline or truncated-power basis, $f(x)=\sum_jw_jB_j(x)$, fit by least squares ([[Polynomial Regression and Basis Expansion]]). Local support avoids global oscillation; knot number/location controls flexibility. Natural splines are linear beyond boundary knots to reduce edge variance.

## Smoothing splines
Minimize $\sum(y_i-f(x_i))^2+\lambda\int f''(x)^2dx$. The unique minimizer over all twice-differentiable functions is a natural cubic spline with knots at the data points ([[Calculus of Variations]]); it is a ridge-type smoother with effective degrees of freedom $\operatorname{tr}(S_\lambda)$ ([[Ridge Regression]]). $\lambda$ selected by (generalized) cross-validation ([[Cross-Validation]]).

## Generalized additive models
$g(\mathbb E[y])=\alpha+\sum_jf_j(x_j)$ with each $f_j$ a smooth function (spline) (Hastie and Tibshirani). Keeps interpretability (each feature's partial effect is plottable) and handles nonlinear effects; fit by backfitting or penalized IRLS ([[Generalized Linear Models]]). Extensions: pairwise interaction terms (GA²M, explainable boosting machines).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Wiggly fit | Too many knots / small $\lambda$ | Smoothness plot | Increase penalty |
| Misses interactions | Additive assumption | Residuals vs interaction | Add interaction terms, trees |
| Bad boundary behavior | Edge variance | Confidence bands | Natural splines |
| Concurvity | Correlated smooth terms | Concurvity measure | Reduce terms |

## Links
Related: [[Kernel Ridge Regression]], [[Gradient Boosting]].
