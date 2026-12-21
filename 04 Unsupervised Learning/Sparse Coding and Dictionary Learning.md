---
tags: [unsupervised, sparsity, dictionary-learning]
status: complete
---

# Sparse Coding and Dictionary Learning

## Problem
Represent signals $x\in\mathbb R^d$ as sparse combinations of dictionary atoms: $x\approx D\alpha$ with $D\in\mathbb R^{d\times K}$ (often overcomplete, $K>d$) and $\lVert\alpha\rVert_0$ small. Sparse coding (given $D$): $\min_\alpha\tfrac12\lVert x-D\alpha\rVert^2+\lambda\lVert\alpha\rVert_1$, a lasso problem ([[Lasso and Sparsity]], [[Proximal Methods and ISTA]]), or $\ell_0$ via greedy methods (matching pursuit, orthogonal matching pursuit).

## Dictionary learning
Learn $D$ and codes from data: $\min_{D,\{\alpha_i\}}\sum\tfrac12\lVert x_i-D\alpha_i\rVert^2+\lambda\lVert\alpha_i\rVert_1$ s.t. $\lVert d_k\rVert\le1$. Alternate: sparse coding step (lasso/OMP) and dictionary update. **K-SVD** (Aharon et al. 2006): update each atom and its coefficients by a rank-1 SVD of the residual restricted to signals using that atom ([[Singular Value Decomposition]]). Olshausen and Field (1996): applied to natural image patches, learned atoms resemble localized, oriented edge filters (like V1 receptive fields). Related to ICA and NMF ([[Independent Component Analysis]], [[Nonnegative Matrix Factorization]]).

## Compressed sensing
If $x$ is $s$-sparse and measurements $y=\Phi x$ with $m\gtrsim s\ln(d/s)$ random measurements satisfy the restricted isometry property, then $\ell_1$ minimization $\min\lVert x\rVert_1$ s.t. $\Phi x=y$ recovers $x$ exactly (Candès, Romberg and Tao; Donoho 2006) ([[Random Projections and Johnson-Lindenstrauss]]). Basis: convex relaxation of $\ell_0$.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Atoms collapse/duplicate | Overcomplete, poor init | Normalize, replace unused atoms |
| Codes not sparse | $\lambda$ small | Raise $\lambda$ |
| Slow coding | Iterative solvers per sample | Learned encoders (LISTA), amortization |
| Non-recovery | Insufficient measurements/coherent $D$ | Check coherence, $m$ |

## Links
Related: [[Matrix Factorizations]], [[Autoencoders]].
