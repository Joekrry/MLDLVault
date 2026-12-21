---
tags: [optimization, proximal, sparsity]
status: complete
---

# Proximal Methods and ISTA

## Problem
Minimize $F(x)=f(x)+h(x)$ with $f$ smooth (gradient $L$-Lipschitz) and $h$ convex, possibly nonsmooth but with a cheap proximal operator, for example $h=\lambda\lVert x\rVert_1$.

## Proximal operator
$$\operatorname{prox}_{\eta h}(v)=\arg\min_x\Big\{h(x)+\tfrac1{2\eta}\lVert x-v\rVert^2\Big\}.$$
Examples: $h=\lambda\lVert\cdot\rVert_1$ gives soft-thresholding $[\operatorname{prox}(v)]_i=\operatorname{sign}(v_i)\max(\lvert v_i\rvert-\eta\lambda,0)$; $h$ the indicator of a convex set $C$ gives projection onto $C$ ([[Projected and Constrained Gradient Methods]]).

## ISTA and FISTA
Proximal gradient (ISTA for the $\ell_1$ case): $x_{t+1}=\operatorname{prox}_{\eta h}\big(x_t-\eta\nabla f(x_t)\big)$ with $\eta\le1/L$. It is a gradient step on $f$ followed by a prox step handling $h$, and achieves $F(x_t)-F^*=O(1/t)$.
FISTA (Beck and Teboulle 2009) adds Nesterov-style extrapolation before the prox-gradient step and attains $O(1/t^2)$ ([[Momentum and Nesterov]]).

## Why it works
The prox-gradient step minimizes the surrogate $f(x_t)+\nabla f(x_t)^\top(x-x_t)+\frac1{2\eta}\lVert x-x_t\rVert^2+h(x)$, an upper bound on $F$ when $\eta\le1/L$ (descent lemma, [[Gradient Descent]]), giving monotone decrease for ISTA.

## Use
Lasso and elastic net, group sparsity, nuclear norm (singular value thresholding), total variation, sparse coding, constraints. L1 penalties in deep nets via proximal updates give exact zeros, unlike subgradient steps.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Slow | Unknown $L$, small $\eta$ | Backtracking line search | Estimate $L$ adaptively |
| FISTA objective non-monotone | Momentum | Restart scheme | Adaptive restart |
| Solution not sparse | $\lambda$ too small, tolerance | Threshold | Tune $\lambda$ |

## References
- Beck and Teboulle (2009). A fast iterative shrinkage-thresholding algorithm. SIAM J. Imaging Sci.
- Parikh and Boyd (2014). Proximal algorithms. Found. Trends Optim.

## Links
Related: [[Coordinate Descent]], [[ADMM]], [[Regularization as MAP Estimation]].
