---
tags: [unsupervised, dimensionality-reduction, pca]
status: complete
---

# Principal Component Analysis

## Intuition
Find the orthogonal directions along which data vary most, and keep the top few.

## Derivation (variance maximization)
Center data $X\in\mathbb R^{n\times d}$, covariance $S=\frac1{n-1}X^\top X$. Maximize projected variance $w^\top Sw$ s.t. $\lVert w\rVert=1$; by the Rayleigh quotient ([[Eigendecomposition]]) the optimum is the top eigenvector of $S$ with value $\lambda_1$; subsequent components are the next eigenvectors, orthogonal. Keeping $k$ components retains fraction $\sum_{i\le k}\lambda_i/\sum\lambda_i$ of variance.

## Reconstruction view
Equivalently, minimize $\sum_i\lVert x_i-WW^\top x_i\rVert^2$ over $W\in\mathbb R^{d\times k}$ with orthonormal columns: the optimum is the same top-$k$ subspace (Pythagoras: variance kept + error = total). By Eckart-Young, the best rank-$k$ approximation of $X$ ([[Singular Value Decomposition]]).

## Computation
SVD of centered $X=U\Sigma V^\top$: components $V$, scores $U\Sigma$, variances $\sigma_i^2/(n-1)$. Never form $S$ when $d$ is large; use truncated/randomized SVD. Scale features first if units differ (PCA on correlation matrix); center always.

## Choosing $k$
Scree plot, cumulative explained variance (e.g. 90–95%), cross-validated reconstruction, parallel analysis (compare to random data), or noise-based thresholds (Marchenko-Pastur edge, [[Random Matrices]]).

## Uses and limits
Compression, denoising, decorrelation/whitening ($z=\Lambda^{-1/2}V^\top x$), visualization, preprocessing. Linear only; variance is not relevance (the discriminative direction may have low variance); sensitive to outliers and scaling; components are sign-ambiguous; assumes second-order structure suffices.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| PC1 dominated by one feature | Unscaled features | Loadings | Standardize |
| Useful signal in discarded PCs | Variance ≠ relevance | Supervised check | Keep more, supervised method ([[Linear and Quadratic Discriminant Analysis]]) |
| Outliers drive components | Non-robust | Score outliers | Robust PCA |
| Nonlinear structure | Linearity | Curved scatter | [[Kernel PCA]], [[UMAP]] |

## Links
Related: [[Probabilistic PCA and Factor Analysis]], [[Matrix Factorizations]].
