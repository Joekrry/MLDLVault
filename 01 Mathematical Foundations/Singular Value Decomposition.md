---
tags: [linear-algebra, svd, low-rank]
status: complete
---

# Singular Value Decomposition

## Definition
Any $A\in\mathbb R^{m\times n}$ factors as $A=U\Sigma V^\top$ with $U\in\mathbb R^{m\times m}$, $V\in\mathbb R^{n\times n}$ orthogonal and $\Sigma$ diagonal with $\sigma_1\ge\sigma_2\ge\dots\ge0$. Equivalently $A=\sum_i\sigma_iu_iv_i^\top$.

## Derivation
$A^\top A$ is symmetric PSD, so $A^\top A=V\Lambda V^\top$ with $\lambda_i\ge0$; set $\sigma_i=\sqrt{\lambda_i}$ and $u_i=Av_i/\sigma_i$ for $\sigma_i>0$. Then $u_i$ are orthonormal and $Av_i=\sigma_iu_i$. Hence singular values are square roots of eigenvalues of $A^\top A$ (and $AA^\top$). Facts: $\operatorname{rank}A=\#\{\sigma_i>0\}$, $\lVert A\rVert_2=\sigma_1$, $\lVert A\rVert_F^2=\sum\sigma_i^2$, $\kappa(A)=\sigma_1/\sigma_{\min}$.

## Eckart-Young-Mirsky
The best rank-$k$ approximation in both spectral and Frobenius norm is the truncation $A_k=\sum_{i\le k}\sigma_iu_iv_i^\top$, with errors $\lVert A-A_k\rVert_2=\sigma_{k+1}$ and $\lVert A-A_k\rVert_F^2=\sum_{i>k}\sigma_i^2$.

## Link to PCA
For centered data $X\in\mathbb R^{n\times d}$ with SVD $X=U\Sigma V^\top$, covariance $\frac1{n-1}X^\top X=V\frac{\Sigma^2}{n-1}V^\top$: principal directions are columns of $V$, explained variances $\sigma_i^2/(n-1)$, and scores $U\Sigma$ ([[Principal Component Analysis]]). Pseudo-inverse: $A^+=V\Sigma^+U^\top$ ([[Determinants and Inverses]]).

## Uses
Low-rank compression, LoRA-style adaptation, latent semantic analysis, recommender factorization, stable least squares, numerical rank, weight spectra analysis.

## Failure modes and pitfalls
| Symptom | Likely cause | Fix |
|---|---|---|
| Components dominated by scale | Features not standardized | Standardize before SVD |
| Signs/rotations unstable across runs | SVD unique only up to sign; repeated $\sigma$ | Fix sign convention; avoid interpreting individual vectors with equal $\sigma$ |
| Cost too high | Full SVD $O(\min(mn^2,m^2n))$ | Truncated or randomized SVD |

## Links
Related: [[Eigendecomposition]], [[Matrix Factorizations]], [[Norms and Inner Products]].
