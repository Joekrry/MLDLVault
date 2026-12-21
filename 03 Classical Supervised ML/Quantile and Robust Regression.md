---
tags: [supervised, robust, quantile]
status: complete
---

# Quantile and Robust Regression

## Quantile regression
Estimate the conditional $\tau$-quantile by minimizing the pinball loss $\rho_\tau(r)=\max(\tau r,(\tau-1)r)$ with $r=y-w^\top x$ (Koenker and Bassett 1978). $\tau=0.5$ gives median regression (least absolute deviations). Solved as a linear program or by subgradient methods; gives prediction intervals via two quantiles and models heteroscedasticity ([[Regression Loss Functions]]). Quantile crossing can occur across separately fitted $\tau$; enforce monotonicity.

## Robust M-estimators
Replace squared loss by $\rho(r)$ with bounded influence: Huber ($\tfrac12r^2$ for $\lvert r\rvert\le\delta$, linear beyond), Tukey bisquare (redescending, constant for large $\lvert r\rvert$, nonconvex). Fit by IRLS with weights $w_i=\psi(r_i)/r_i$ and a robust scale estimate (MAD). Breakdown point of OLS is 0; of the median 50%.

## RANSAC
Repeat: sample a minimal subset, fit a model, count inliers within a tolerance; keep the model with most inliers, refit on them. Handles gross outliers (up to 50%+ contamination) and is popular in geometry; needs a tolerance and enough iterations $N\ge\frac{\ln(1-p)}{\ln(1-\epsilon_{in}^s)}$ for inlier fraction $\epsilon_{in}$ and sample size $s$.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| OLS fit dominated by few points | Outliers/leverage | Cook's distance ([[Regression Diagnostics]]) | Robust loss |
| Robust fit biased with asymmetric noise | Median ≠ mean | Residual skew | Choose estimand deliberately |
| Quantile fits cross | Independent fits | Plot quantiles | Joint/constrained fit |
| RANSAC unstable | Tolerance, few iterations | Repeat with seeds | Tune threshold |

## Links
Related: [[Linear Regression]], [[Regression Metrics]].
