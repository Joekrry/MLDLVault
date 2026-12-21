---
tags: [linear-algebra, inverses]
status: complete
---

# Determinants and Inverses

## Determinant
$\det A$ is the signed volume-scaling factor of the map $x\mapsto Ax$. Properties: $\det(AB)=\det A\det B$, $\det A^\top=\det A$, $\det A=\prod\lambda_i$, and $A$ is invertible iff $\det A\ne0$. For density transformations, $\lvert\det J\rvert$ appears ([[Integration and Change of Variables]]). $\log\det$ is computed stably from a Cholesky or LU factorization, not from $\det$ itself.

## Inverses
$A^{-1}$ exists iff square with full rank. In practice, solve $Ax=b$ by factorization rather than forming $A^{-1}$ (faster and more accurate).

## Pseudo-inverse
The Moore-Penrose pseudo-inverse $A^+$ with SVD $A=U\Sigma V^\top$ is $A^+=V\Sigma^+U^\top$, where $\Sigma^+$ inverts nonzero singular values. $x=A^+b$ is the minimum-norm least-squares solution. For full column rank, $A^+=(A^\top A)^{-1}A^\top$; for full row rank, $A^+=A^\top(AA^\top)^{-1}$. This is the limit of ridge regression as $\lambda\to0^+$.

## Identities
**Sherman-Morrison:** $(A+uv^\top)^{-1}=A^{-1}-\frac{A^{-1}uv^\top A^{-1}}{1+v^\top A^{-1}u}$.
**Woodbury:** $(A+UCV)^{-1}=A^{-1}-A^{-1}U(C^{-1}+VA^{-1}U)^{-1}VA^{-1}$. Useful when $A$ is easy to invert and the update has low rank, e.g. inverting $(\lambda I+X^\top X)$ ($d\times d$) via an $n\times n$ system when $n<d$, and in GP and Kalman updates.
**Block inverse** uses the Schur complement ([[Positive Definite Matrices]]).

## Pitfalls
Determinant of a large matrix over/underflows. A tiny determinant does not mean near-singular, since scaling changes it; judge by the condition number ([[Condition Number and Numerical Linear Algebra]]).

## Links
Related: [[Singular Value Decomposition]], [[Matrices and Linear Maps]].
