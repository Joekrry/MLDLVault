---
tags: [linear-algebra, foundations]
status: complete
---

# Matrices and Linear Maps

## Intuition
A matrix $A\in\mathbb R^{m\times n}$ represents a linear map $x\mapsto Ax$ from $\mathbb R^n$ to $\mathbb R^m$; columns are images of basis vectors.

## Definitions
- **Column space** $\mathcal C(A)=\{Ax\}$, **null space** $\mathcal N(A)=\{x:Ax=0\}$, **row space** $\mathcal C(A^\top)$, **left null space** $\mathcal N(A^\top)$.
- **Rank** $r=\dim\mathcal C(A)=\dim\mathcal C(A^\top)$ (row rank equals column rank).

## Mathematics
**Rank-nullity:** $\dim\mathcal N(A)+\operatorname{rank}(A)=n$. Proof sketch: extend a basis of $\mathcal N(A)$ to a basis of $\mathbb R^n$; the images of the added vectors are independent and span $\mathcal C(A)$.
**Fundamental theorem:** $\mathcal N(A)\perp\mathcal C(A^\top)$ and $\mathcal N(A^\top)\perp\mathcal C(A)$ in $\mathbb R^n$ and $\mathbb R^m$ respectively, with direct-sum decompositions.
$Ax=b$ is solvable iff $b\in\mathcal C(A)$; the solution set is $x_p+\mathcal N(A)$. Rank inequalities: $\operatorname{rank}(AB)\le\min(\operatorname{rank}A,\operatorname{rank}B)$; $\operatorname{rank}(A^\top A)=\operatorname{rank}(A)$.
A product $AB$ composes maps; matrix multiplication is associative, not commutative.

## ML relevance
Linear layers, design matrices $X\in\mathbb R^{n\times d}$, low-rank structure (LoRA, matrix factorization, [[Singular Value Decomposition]]). Weight updates of rank $r$ restrict changes to an $r$-dimensional subspace.

## Pitfalls
Numerical rank differs from exact rank: tiny singular values make a matrix effectively rank-deficient ([[Condition Number and Numerical Linear Algebra]]). Never decide invertibility from the determinant in floating point.

## Links
Prerequisites: [[Vectors and Vector Spaces]]. Related: [[Orthogonality and Projections]].
