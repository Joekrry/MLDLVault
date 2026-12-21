---
tags: [linear-algebra, factorization]
status: complete
---

# Matrix Factorizations

| Factorization | Form | Requirement | Use |
|---|---|---|---|
| LU | $PA=LU$ | Square (pivoting for stability) | Solve linear systems, determinant; cost $\tfrac23n^3$ |
| QR | $A=QR$ | Any $m\ge n$ | Least squares, orthogonalization ([[Orthogonality and Projections]]) |
| Cholesky | $A=LL^\top$ | PD | Gaussians, GPs ([[Positive Definite Matrices]]) |
| Eigendecomposition | $A=Q\Lambda Q^\top$ | Symmetric | Spectral analysis ([[Eigendecomposition]]) |
| SVD | $A=U\Sigma V^\top$ | Any | Low rank, PCA ([[Singular Value Decomposition]]) |
| NMF | $A\approx WH$, $W,H\ge0$ | Nonnegative $A$ | Parts-based, interpretable factors |
| CP | $\mathcal T\approx\sum_r a_r\circ b_r\circ c_r$ | Tensor | Multiway data |
| Tucker | $\mathcal T\approx\mathcal G\times_1U_1\times_2U_2\times_3U_3$ | Tensor | Compression |

## NMF
Minimize $\lVert A-WH\rVert_F^2$ s.t. $W,H\ge0$ via multiplicative updates (Lee and Seung 2001), $H\leftarrow H\odot\frac{W^\top A}{W^\top WH}$ (elementwise), monotonically non-increasing loss. The problem is nonconvex and non-unique; results depend on initialization.

## Low-rank factorization in ML
Matrix factorization for recommendation, $\hat r_{ui}=p_u^\top q_i$, minimized by ALS or SGD ([[Recommender Systems]]); LoRA parameterizes updates as $\Delta W=BA$ with small rank.

## Pitfalls
CP rank is NP-hard to determine and best low-rank tensor approximations may not exist (degeneracy); Tucker is not unique up to rotations; rank selection requires validation ([[Validation Curves]]).

## Links
Related: [[Matrices and Linear Maps]], [[Tensors and Einsum]].
