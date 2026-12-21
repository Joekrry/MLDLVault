---
tags: [supervised, linear-models, regularization]
status: complete
---

# Ridge Regression

## Definition
$\hat w_\lambda=\arg\min\lVert y-Xw\rVert^2+\lambda\lVert w\rVert^2=(X^\top X+\lambda I)^{-1}X^\top y$, always invertible for $\lambda>0$. Equivalent to MAP with Gaussian prior $w\sim\mathcal N(0,\tau^2I)$, $\lambda=\sigma^2/\tau^2$ ([[Regularization as MAP Estimation]]). Do not penalize the intercept; standardize features.

## SVD view
With $X=U\Sigma V^\top$ ([[Singular Value Decomposition]]): $\hat w_\lambda=\sum_i\frac{\sigma_i}{\sigma_i^2+\lambda}(u_i^\top y)v_i$. Each component is shrunk by $\frac{\sigma_i^2}{\sigma_i^2+\lambda}\in(0,1)$: directions with small singular values (high variance, noise-dominated) are shrunk most; large-variance directions barely. Fitted values: $\hat y=\sum_i\frac{\sigma_i^2}{\sigma_i^2+\lambda}u_iu_i^\top y$. $\lambda\to0$ gives OLS (or min-norm); $\lambda\to\infty$ gives $0$.

## Effective degrees of freedom
$\text{df}(\lambda)=\operatorname{tr}\big(X(X^\top X+\lambda I)^{-1}X^\top\big)=\sum_i\frac{\sigma_i^2}{\sigma_i^2+\lambda}$, decreasing from $d$ to 0. It measures model complexity continuously.

## Bias and variance
Ridge introduces bias but reduces variance, and for some $\lambda>0$ lowers MSE below OLS (Hoerl and Kennard 1970): the original bias-variance tradeoff example ([[Bias-Variance Tradeoff]]). Condition number $\frac{\sigma_{\max}^2+\lambda}{\sigma_{\min}^2+\lambda}$ improves ([[Condition Number and Numerical Linear Algebra]]).

## Choosing $\lambda$
Cross-validation over a log grid, or closed-form leave-one-out via the hat matrix $H_\lambda$: $\text{LOO}=\frac1n\sum\big(\frac{y_i-\hat y_i}{1-H_{ii}}\big)^2$ ([[Cross-Validation]], [[Validation Curves]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Best $\lambda$ at grid edge | Grid too narrow | CV curve | Extend grid |
| Unequal shrinkage by feature scale | Unstandardized features | Feature stds | Standardize |
| Needs sparse model | L2 never zeroes weights | Coefficient path | Lasso ([[Lasso and Sparsity]]) |

## Links
Related: [[Elastic Net]], [[Kernel Ridge Regression]].
