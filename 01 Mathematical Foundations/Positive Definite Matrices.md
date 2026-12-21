---
tags: [linear-algebra, psd, covariance]
status: complete
---

# Positive Definite Matrices

## Definitions
Symmetric $A$ is positive semidefinite (PSD) if $x^\top Ax\ge0$ for all $x$, positive definite (PD) if $>0$ for $x\ne0$. Equivalent: all eigenvalues $\ge0$ (resp. $>0$); $A=B^\top B$ for some $B$; all principal minors nonnegative (positive for PD, Sylvester).

## Where they appear
- **Gram matrices** $K_{ij}=\langle x_i,x_j\rangle$ are PSD; a kernel is valid iff all its Gram matrices are PSD (Mercer; [[Kernel Trick and Mercer Theorem]]).
- **Covariance matrices** $\Sigma=\mathbb E[(x-\mu)(x-\mu)^\top]$ are PSD ([[Expectation Variance and Covariance]]).
- Hessians at minima; Fisher information ([[Fisher Information and Cramer-Rao Bound]]).

## Cholesky
For PD $A$, $A=LL^\top$ with $L$ lower triangular; cost $\tfrac13n^3$, half of LU. Uses: solving systems, $\log\det A=2\sum\log L_{ii}$, sampling $x=\mu+L z$ with $z\sim\mathcal N(0,I)$ ([[Multivariate Gaussian]]). Failure of Cholesky signals non-PD (often numerical); add jitter $A+\epsilon I$.

## Schur complement
For $M=\begin{pmatrix}A&B\\B^\top&D\end{pmatrix}$ with $A\succ0$: $M\succeq0\iff D-B^\top A^{-1}B\succeq0$. Gives Gaussian conditionals ([[Multivariate Gaussian]]) and block inverses.

## Loewner order
$A\succeq B$ iff $A-B\succeq0$. Preconditioners and trust regions use this order ([[Second-Order Methods]]).

## Pitfalls
Sample covariance with $n<d$ is singular (rank $\le n-1$). Estimated kernel or covariance matrices can lose PSD-ness through numerical error or missing data; project eigenvalues to $\ge0$.

## Links
Related: [[Eigendecomposition]], [[Convex Sets and Functions]].
