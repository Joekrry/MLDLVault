---
tags: [supervised, kernels, regression]
status: complete
---

# Kernel Ridge Regression

## Derivation
Ridge regression in feature space: $\min_f\sum(y_i-f(x_i))^2+\lambda\lVert f\rVert_{\mathcal H}^2$ ([[Ridge Regression]]). By the representer theorem $f=\sum\alpha_ik(x_i,\cdot)$ ([[Kernel Trick and Mercer Theorem]]), giving $\min_\alpha\lVert y-K\alpha\rVert^2+\lambda\alpha^\top K\alpha$ and
$$\hat\alpha=(K+\lambda I)^{-1}y,\qquad f(x)=k(x)^\top\hat\alpha,$$
with $k(x)=(k(x_i,x))_i$. Cost $O(n^3)$ time, $O(n^2)$ memory; the primal form costs $O(m^3)$ for $m$ features (use whichever is smaller; Woodbury identity links them, [[Determinants and Inverses]]).

## Link to Gaussian processes
KRR's prediction equals the GP posterior mean with the same kernel and noise variance $\sigma^2=\lambda$ ([[Gaussian Processes]]). The GP also gives predictive variance and a marginal likelihood for hyperparameters.

## Spectral view
In the eigenbasis of $K$, components are shrunk by $\frac{\mu_i}{\mu_i+\lambda}$ (like ridge): smooth (large-eigenvalue) components kept, rough ones suppressed. Related to the NTK regime of wide networks ([[Neural Tangent Kernel and Lazy Training]]).

## Scaling
Nystrom approximation, random features, conjugate gradient solves ([[Conjugate Gradient]]), inducing points.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Interpolates noise | $\lambda\to0$ with smooth kernel | CV curve | Increase $\lambda$ |
| Poor generalization | Bandwidth mismatch | Grid over $\ell$ | Tune with CV/marginal likelihood |
| Ill-conditioned solve | Near-duplicate points | Condition number | Jitter, larger $\lambda$ |

## Links
Related: [[Support Vector Regression]], [[Radial Basis Function Networks]].
