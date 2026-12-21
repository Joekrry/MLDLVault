---
tags: [linear-algebra, spectral]
status: complete
---

# Eigendecomposition

## Definitions
$Av=\lambda v$ with $v\ne0$: $\lambda$ is an eigenvalue, $v$ an eigenvector; eigenvalues are roots of $\det(A-\lambda I)=0$. $\operatorname{tr}A=\sum\lambda_i$, $\det A=\prod\lambda_i$. If $A$ has $n$ independent eigenvectors, $A=V\Lambda V^{-1}$ (diagonalizable). Not all matrices are (defective Jordan blocks); eigenvalues may be complex for non-symmetric real matrices.

## Spectral theorem
A real symmetric matrix has real eigenvalues and orthonormal eigenvectors: $A=Q\Lambda Q^\top$. Proof idea: induct by splitting off one eigenpair, using that symmetry makes the orthogonal complement invariant.

## Rayleigh quotient
$R(x)=\frac{x^\top Ax}{x^\top x}\in[\lambda_{\min},\lambda_{\max}]$, with extrema at eigenvectors. This underlies PCA (top eigenvector of the covariance maximizes projected variance; [[Singular Value Decomposition]]) and Courant-Fischer min-max.

## Power iteration
$x_{k+1}=Ax_k/\lVert Ax_k\rVert$ converges to the dominant eigenvector at rate $\lvert\lambda_2/\lambda_1\rvert^k$ if $\lvert\lambda_1\rvert>\lvert\lambda_2\rvert$ and $x_0$ has a component along $v_1$. Used for spectral norm estimates ([[Weight and Spectral Normalization]]), PageRank, and Hessian top eigenvalues via Hessian-vector products ([[Loss Landscape Geometry]]).

## Functions of matrices
$f(A)=Qf(\Lambda)Q^\top$: powers, $A^{-1}$, matrix exponential, square roots; $A^k$ is dominated by large $\lvert\lambda\rvert$, which explains exploding or vanishing signals in recurrent networks ([[Vanishing and Exploding Gradients]]).

## Pitfalls
Eigenvectors of non-symmetric matrices can be extremely sensitive to perturbation (non-normal matrices); use singular values for stability analysis. Eigenvalues of a Hessian from minibatches are noisy.

## Links
Related: [[Positive Definite Matrices]], [[Random Matrices]], [[Graph Linear Algebra]].
