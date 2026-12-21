---
tags: [linear-algebra, foundations]
status: complete
---

# Vectors and Vector Spaces

## Intuition
Vectors are objects that can be added and scaled; data points, parameters, gradients and embeddings are all vectors, so geometry of vector spaces is the geometry of ML.

## Definitions
A real vector space $V$ is closed under addition and scalar multiplication (with the usual axioms). Key notions:
- **Linear combination / span:** $\operatorname{span}\{v_i\}=\{\sum_ic_iv_i\}$.
- **Linear independence:** $\sum c_iv_i=0\Rightarrow c_i=0$ for all $i$.
- **Basis:** an independent spanning set; every vector has unique coordinates in it. All bases have the same size, the **dimension** $\dim V$.
- **Subspace:** a subset closed under both operations (contains 0). Intersections of subspaces are subspaces; unions generally are not.

## Mathematics
Dimension formula for subspaces $U,W$: $\dim(U+W)=\dim U+\dim W-\dim(U\cap W)$. Changing basis with invertible $P$ changes coordinates $x\mapsto P^{-1}x$ without changing the vector. $\mathbb R^n$ has the standard basis $e_i$; function spaces (polynomials, kernels' RKHS) are infinite-dimensional vector spaces.

## Relations
Inner products turn vector spaces into geometry ([[Norms and Inner Products]]); linear maps between them are matrices ([[Matrices and Linear Maps]]).

## Pitfalls
- More features than examples ($d>n$) means the data span at most an $n$-dimensional subspace: underdetermined fits ([[Matrices and Linear Maps]]).
- Nearly dependent features cause ill-conditioning ([[Condition Number and Numerical Linear Algebra]]).
- In high dimensions, random vectors are nearly orthogonal and distances concentrate, which affects nearest-neighbor methods.

## Links
Related: [[Embeddings and Representations]].
