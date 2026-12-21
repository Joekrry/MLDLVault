---
tags: [unsupervised, dimensionality-reduction, kernels]
status: complete
---

# Kernel PCA

## Idea
Do PCA in the feature space of a kernel ([[Kernel Trick and Mercer Theorem]]) to capture nonlinear structure, without computing $\phi$ (Schölkopf, Smola and Müller 1998).

## Derivation
In feature space the covariance $C=\frac1n\sum\phi(x_i)\phi(x_i)^\top$ has eigenvectors in the span of $\phi(x_i)$; with Gram matrix $K_{ij}=k(x_i,x_j)$ the problem becomes the eigenproblem $K\alpha=n\lambda\alpha$ (normalize $\alpha$ so $\lambda\alpha^\top\alpha=1$). The projection of a point $x$ on component $j$ is $\sum_i\alpha^{(j)}_ik(x_i,x)$ ([[Eigendecomposition]]).

## Centering
Feature-space data must be centered. Use the centered Gram matrix $\tilde K=HKH$ with $H=I-\frac1n\mathbf 1\mathbf 1^\top$; for test points center their kernel vector with training means.

## Properties
Eigendecomposition $O(n^3)$, $O(n^2)$ memory; out-of-sample projection needs kernel evaluations against all training points; the number of useful components is up to $n$ (not bounded by $d$). Reconstruction (pre-image problem): mapping back to input space is ill-posed and approximate. Kernel choice and bandwidth matter (RBF width: small gives too local, large approaches linear PCA). Related to spectral embedding methods ([[Isomap LLE and MDS]], [[Spectral Clustering]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Components look noisy | Bandwidth too small | Increase width |
| Reduces to linear PCA | Bandwidth too large / linear kernel | Decrease width |
| Memory failure | $n^2$ | Nystrom, random features |

## Links
Related: [[Principal Component Analysis]], [[Kernel Ridge Regression]].
