---
tags: [supervised, bayesian, kernels, nonparametric]
status: complete
---

# Gaussian Processes

## Definition
A GP is a distribution over functions such that any finite set of values is jointly Gaussian: $f\sim\mathcal{GP}(m,k)$, mean $m(x)$ (often 0), covariance (kernel) $k(x,x')$ ([[Multivariate Gaussian]], [[Kernel Trick and Mercer Theorem]]). The kernel encodes assumptions: smoothness (Matern), length scale, periodicity.

## Regression
Observations $y=f(x)+\varepsilon$, $\varepsilon\sim\mathcal N(0,\sigma^2)$. Conditioning the joint Gaussian gives the posterior at test points $x_*$:
$$\mu_*=k_*^\top(K+\sigma^2I)^{-1}y,\qquad\operatorname{Var}_*=k(x_*,x_*)-k_*^\top(K+\sigma^2I)^{-1}k_*.$$
The mean equals kernel ridge regression ([[Kernel Ridge Regression]]); the variance quantifies uncertainty and grows away from data. Computation via Cholesky: $O(n^3)$ time, $O(n^2)$ memory ([[Positive Definite Matrices]]).

## Hyperparameters and marginal likelihood
Maximize $\ln p(y\mid X,\theta)=-\tfrac12y^\top(K+\sigma^2I)^{-1}y-\tfrac12\ln\lvert K+\sigma^2I\rvert-\tfrac n2\ln2\pi$: data fit plus automatic complexity penalty (Occam), differentiable in kernel parameters; can have local optima ([[Bayes Theorem and Conjugate Priors]]).

## Classification and scaling
Non-Gaussian likelihoods (classification) need approximate inference (Laplace, EP, variational). Scaling: inducing-point sparse GPs (FITC, variational SVGP, $O(nm^2)$), structured kernels, KISS-GP, conjugate-gradient methods with GPU (GPyTorch).

## Uses
Small-data regression with uncertainty, Bayesian optimization ([[Hyperparameter Optimization]]), surrogate modeling, wide-network limits (NNGP, [[Neural Tangent Kernel and Lazy Training]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Overconfident away from data | Wrong kernel (e.g. stationary assumptions) | Calibration of intervals | Better kernel, nonstationary |
| Length scale collapses | Noise misattributed | Marginal likelihood surface | Priors on hyperparameters |
| Numerical failure | Near-singular $K$ | Cholesky errors | Jitter |
| Intractable $n$ | $O(n^3)$ | Size | Sparse GP |

## Links
Related: [[Radial Basis Function Networks]], [[Maximum A Posteriori and Bayesian Inference]].
