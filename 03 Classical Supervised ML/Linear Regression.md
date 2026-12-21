---
tags: [supervised, linear-models, regression]
status: complete
---

# Linear Regression

## Intuition
Fit a hyperplane through the data by minimizing squared vertical distances.

## Setup and derivation
Model $y=Xw+\varepsilon$, $X\in\mathbb R^{n\times d}$. OLS minimizes $\lVert y-Xw\rVert^2$. Setting the gradient $-2X^\top(y-Xw)$ to zero gives the **normal equations** $X^\top Xw=X^\top y$, so $\hat w=(X^\top X)^{-1}X^\top y$ when $X$ has full column rank ([[Orthogonality and Projections]], [[Matrix Calculus]]). Geometrically $X\hat w$ is the orthogonal projection of $y$ onto the column space; residuals are orthogonal to every feature. Rank-deficient or $n<d$: use the pseudo-inverse (minimum-norm solution, [[Determinants and Inverses]]). Equivalent to MLE under Gaussian noise ([[Maximum Likelihood Estimation]]).

## Gauss-Markov
If $\mathbb E[\varepsilon]=0$, $\operatorname{Cov}(\varepsilon)=\sigma^2I$ and $X$ is fixed with full rank, OLS is the best linear unbiased estimator (smallest variance among linear unbiased estimators). $\operatorname{Cov}(\hat w)=\sigma^2(X^\top X)^{-1}$; unbiased noise estimate $\hat\sigma^2=\frac{\lVert y-X\hat w\rVert^2}{n-d}$. Biased estimators (ridge) can have lower MSE ([[Estimators Bias and Consistency]]).

## Computation
QR or SVD rather than normal equations ($\kappa$ squares, [[Condition Number and Numerical Linear Algebra]]); cost $O(nd^2)$; SGD for large $n$. Include a bias column; standardize features for regularized variants.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Huge, unstable coefficients | Multicollinearity | VIF, condition number | Ridge, drop features |
| Curved residual pattern | Nonlinearity | Residual vs fitted | Basis expansion ([[Polynomial Regression and Basis Expansion]]) |
| Funnel residuals | Heteroscedasticity | [[Regression Diagnostics]] | Weighted LS, robust SE, transform |
| One point drives the fit | Leverage/outlier | Cook's distance | Robust regression ([[Quantile and Robust Regression]]) |
| Perfect train fit, poor test | $d\ge n$ | Rank | Regularize |

## Pitfalls
Coefficients are not causal ([[Causal Inference Basics]]); extrapolation outside training range is unreliable; $R^2$ increases with features (use adjusted or held-out).

## Links
Related: [[Ridge Regression]], [[Generalized Linear Models]].
