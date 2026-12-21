---
tags: [linear-algebra, numerics, conditioning]
status: complete
---

# Condition Number and Numerical Linear Algebra

## Condition number
$\kappa(A)=\lVert A\rVert\lVert A^{-1}\rVert=\sigma_{\max}/\sigma_{\min}$ (2-norm). For $Ax=b$ with perturbation $\delta b$: $\frac{\lVert\delta x\rVert}{\lVert x\rVert}\le\kappa(A)\frac{\lVert\delta b\rVert}{\lVert b\rVert}$. A solver loses about $\log_{10}\kappa$ digits of accuracy; double precision has about 16 digits ([[Floating Point Arithmetic]]).

## Consequences
- Normal equations square the condition number: $\kappa(A^\top A)=\kappa(A)^2$; prefer QR or SVD for least squares ([[Orthogonality and Projections]]).
- Gradient descent convergence slows with $\kappa$ of the Hessian: iterations $O(\kappa\log\frac1\varepsilon)$ ([[Convergence Rates]]); conjugate gradient improves to $\sqrt\kappa$ ([[Conjugate Gradient]]).
- Highly correlated features make $X^\top X$ ill-conditioned; ridge adds $\lambda I$, giving $\kappa=\frac{\sigma_{\max}^2+\lambda}{\sigma_{\min}^2+\lambda}$.

## Remedies
Standardize features, regularize, preconditioning (diagonal scaling, incomplete Cholesky), use factorizations rather than explicit inverses, mixed-precision iterative refinement.

## Ill-posedness
Problems where small data changes cause large solution changes (deconvolution, inverse problems) need regularization (Tikhonov/ridge, truncated SVD).

## Pitfalls
Large $\kappa$ with exactly representable data may still solve fine; $\kappa$ bounds worst-case error. Do not compute determinants or explicit inverses to test singularity.

## Links
Related: [[Singular Value Decomposition]], [[Numerical Stability Tricks]].
