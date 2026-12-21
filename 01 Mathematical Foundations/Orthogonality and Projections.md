---
tags: [linear-algebra, least-squares]
status: complete
---

# Orthogonality and Projections

## Definitions
Vectors are orthogonal if $\langle x,y\rangle=0$. A matrix $Q$ with orthonormal columns satisfies $Q^\top Q=I$; if square, $Q$ is orthogonal and $Q^{-1}=Q^\top$, preserving lengths and angles.

## Projection onto a subspace
For $A$ with independent columns, the projection of $b$ onto $\mathcal C(A)$ is $p=A\hat x$ where $\hat x$ solves the **normal equations** $A^\top A\hat x=A^\top b$, giving $P=A(A^\top A)^{-1}A^\top$ with $P^2=P=P^\top$.
**Derivation:** minimizing $\lVert Ax-b\rVert^2$ has gradient $2A^\top(Ax-b)=0$. Equivalently the residual $b-A\hat x\perp\mathcal C(A)$. The minimizer is unique iff $A$ has full column rank; this is ordinary least squares ([[Maximum Likelihood Estimation]]).

## Gram-Schmidt and QR
Orthogonalize columns sequentially: $q_k\propto a_k-\sum_{j<k}\langle q_j,a_k\rangle q_j$. Result $A=QR$ with $R$ upper triangular. Classical Gram-Schmidt loses orthogonality numerically; modified Gram-Schmidt or Householder reflections are stable. Solving least squares via QR ($R\hat x=Q^\top b$) avoids forming $A^\top A$, whose condition number is $\kappa(A)^2$ ([[Condition Number and Numerical Linear Algebra]]).

## Pitfalls
- Normal equations are unstable for ill-conditioned $A$; use QR or SVD ([[Singular Value Decomposition]]).
- Rank-deficient $A$ makes $A^\top A$ singular; use the pseudo-inverse or ridge ([[Determinants and Inverses]]).

## Links
Prerequisites: [[Norms and Inner Products]]. Related: [[Matrix Factorizations]].
