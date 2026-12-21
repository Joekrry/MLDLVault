---
tags: [linear-algebra, norms, geometry]
status: complete
---

# Norms and Inner Products

## Inner product
$\langle x,y\rangle=x^\top y$ on $\mathbb R^n$ (symmetric, bilinear, positive definite). It induces $\lVert x\rVert_2=\sqrt{\langle x,x\rangle}$ and the angle $\cos\theta=\frac{\langle x,y\rangle}{\lVert x\rVert\lVert y\rVert}$.
**Cauchy-Schwarz:** $\lvert\langle x,y\rangle\rvert\le\lVert x\rVert_2\lVert y\rVert_2$. Proof: $0\le\lVert x-ty\rVert^2$ for all $t$; minimize over $t=\langle x,y\rangle/\lVert y\rVert^2$.

## Norms
A norm satisfies $\lVert x\rVert\ge0$ (zero iff $x=0$), $\lVert cx\rVert=\lvert c\rvert\lVert x\rVert$, and the triangle inequality.
| Norm | Definition | Notes |
|---|---|---|
| $\ell_1$ | $\sum\lvert x_i\rvert$ | Promotes sparsity as a penalty |
| $\ell_2$ | $\sqrt{\sum x_i^2}$ | Rotation invariant |
| $\ell_\infty$ | $\max\lvert x_i\rvert$ | Adversarial perturbation budgets |
| $\ell_p$ ($p\ge1$) | $(\sum\lvert x_i\rvert^p)^{1/p}$ | Convex for $p\ge1$ |
| "$\ell_0$" | Number of nonzeros | Not a norm (not homogeneous); nonconvex |
| Frobenius | $\sqrt{\sum A_{ij}^2}=\sqrt{\operatorname{tr}A^\top A}$ | Equals $\ell_2$ of singular values |
| Spectral | $\sigma_{\max}(A)$ | Operator norm induced by $\ell_2$; [[Weight and Spectral Normalization]] |
| Nuclear | $\sum\sigma_i(A)$ | Convex surrogate of rank |

## Mathematics
**Dual norm:** $\lVert y\rVert_*=\sup_{\lVert x\rVert\le1}\langle x,y\rangle$. Duals: $(\ell_1)^*=\ell_\infty$, $(\ell_2)^*=\ell_2$, $(\ell_p)^*=\ell_q$ with $\frac1p+\frac1q=1$; spectral and nuclear norms are dual. **Hölder:** $\lvert\langle x,y\rangle\rvert\le\lVert x\rVert_p\lVert y\rVert_q$. All norms on $\mathbb R^n$ are equivalent, e.g. $\lVert x\rVert_2\le\lVert x\rVert_1\le\sqrt n\lVert x\rVert_2$, but constants depend on $n$.

## Pitfalls
The unit-ball shape drives behavior: the $\ell_1$ ball has corners on axes, which is why $\ell_1$ penalties yield exact zeros ([[Regularization as MAP Estimation]]). Euclidean distance concentrates in high dimensions.

## Links
Prerequisites: [[Vectors and Vector Spaces]]. Related: [[Convex Sets and Functions]].
