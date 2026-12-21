---
tags: [unsupervised, manifold-learning, embedding]
status: complete
---

# Isomap, LLE and MDS

## Classical MDS
Given pairwise distances $D$, find coordinates reproducing them. With squared distances, double-centering $B=-\tfrac12HD^{(2)}H$ ($H$ the centering matrix) gives a Gram matrix; top-$k$ eigenvectors scaled by $\sqrt\lambda$ yield the embedding ([[Eigendecomposition]]). With Euclidean $D$ it equals PCA ([[Principal Component Analysis]]). Metric/nonmetric MDS minimize a stress function iteratively.

## Isomap
(Tenenbaum, de Silva and Langford 2000.) Build a $k$-NN or $\varepsilon$ graph, compute **geodesic distances** as shortest paths in the graph, then apply classical MDS. Recovers isometric manifolds (e.g. the Swiss roll unrolled) where Euclidean distance would shortcut across folds. Sensitive to **short-circuit** edges from noise or wrong $k$, requires a convex, connected manifold; cost $O(n^3)$ (all-pairs paths and eigendecomposition).

## Locally Linear Embedding
(Roweis and Saul 2000.) (1) Reconstruct each point from its $k$ neighbors: weights $W$ minimizing $\sum_i\lVert x_i-\sum_jW_{ij}x_j\rVert^2$ s.t. rows sum to 1 (local least squares). (2) Find low-dim $y_i$ preserving the same weights: minimize $\sum_i\lVert y_i-\sum_jW_{ij}y_j\rVert^2$, solved by the bottom eigenvectors of $(I-W)^\top(I-W)$. Sparse eigenproblem; preserves local geometry. Variants: Hessian LLE, modified LLE, Laplacian eigenmaps (graph Laplacian eigenvectors, [[Graph Linear Algebra]]).

## Comparison and failure modes
| Method | Preserves | Weakness |
|---|---|---|
| MDS | Pairwise distances | Linear only if Euclidean |
| Isomap | Geodesic distances | Short circuits, convexity |
| LLE | Local linear reconstruction | Noise sensitive, collapse |
| t-SNE/UMAP | Local neighborhoods | Global layout unreliable ([[t-SNE]], [[UMAP]]) |
Common issues: choice of neighbors $k$, disconnected neighbor graphs, intrinsic dimension misestimated ([[Manifold Hypothesis]]), no out-of-sample map without extensions.

## Links
Related: [[Kernel PCA]], [[Spectral Clustering]].
