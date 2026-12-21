---
tags: [optimization, linear-algebra, krylov]
status: complete
---

# Conjugate Gradient

## Problem
Minimize $f(x)=\tfrac12x^\top Ax-b^\top x$ with $A\succ0$, equivalent to solving $Ax=b$, using only matrix-vector products.

## Algorithm
Start $x_0$, $r_0=b-Ax_0$, $p_0=r_0$. For $k=0,1,\dots$:
$$\alpha_k=\frac{r_k^\top r_k}{p_k^\top Ap_k},\quad x_{k+1}=x_k+\alpha_kp_k,\quad r_{k+1}=r_k-\alpha_kAp_k,$$
$$\beta_k=\frac{r_{k+1}^\top r_{k+1}}{r_k^\top r_k},\quad p_{k+1}=r_{k+1}+\beta_kp_k.$$
Directions are $A$-conjugate: $p_i^\top Ap_j=0$ for $i\ne j$.

## Properties
- Exact in at most $n$ steps (exact arithmetic); in practice, converges well before.
- $x_k$ minimizes $f$ over $x_0+\mathcal K_k(A,r_0)$, the Krylov subspace $\operatorname{span}\{r_0,Ar_0,\dots,A^{k-1}r_0\}$.
- Error bound: $\lVert x_k-x^*\rVert_A\le2\Big(\frac{\sqrt\kappa-1}{\sqrt\kappa+1}\Big)^k\lVert x_0-x^*\rVert_A$, the same $\sqrt\kappa$ dependence as accelerated methods ([[Convergence Rates]]).
- Also clusters of eigenvalues speed it: if $A$ has $r$ distinct eigenvalues, it finishes in $r$ steps.
- Preconditioned CG solves $M^{-1}Ax=M^{-1}b$ with $M\approx A$.

## Nonlinear CG
Replace $r$ by $-\nabla f$ and choose $\beta_k$ (Fletcher-Reeves, Polak-Ribiere) with a line search; used as a generic optimizer for smooth deterministic problems.

## Use in ML
Solving linear systems (ridge regression, Gaussian processes, Newton steps in Hessian-free optimization: [[Second-Order Methods]]). Needs only Hessian-vector products.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Residual stagnates | Loss of conjugacy in floating point, ill-conditioning | Residual vs iterations | Preconditioner, restart |
| $p^\top Ap\le0$ | $A$ not positive definite | Curvature sign | Truncate or damp |

## References
- Hestenes and Stiefel (1952). Methods of conjugate gradients for solving linear systems.
- Shewchuk (1994). An introduction to the conjugate gradient method without the agonizing pain.

## Links
Related: [[Gradient Descent]], [[Quasi-Newton and L-BFGS]].
