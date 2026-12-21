---
tags: [unsupervised, clustering, graph]
status: complete
---

# Spectral Clustering

## Algorithm
1. Build a similarity graph (Gaussian kernel $W_{ij}=e^{-\lVert x_i-x_j\rVert^2/2\sigma^2}$ or $k$-NN graph).
2. Form the Laplacian $L=D-W$, or normalized $L_{sym}=I-D^{-1/2}WD^{-1/2}$ ([[Graph Linear Algebra]]).
3. Compute the $k$ eigenvectors with smallest eigenvalues; stack as columns of $U\in\mathbb R^{n\times k}$ (row-normalize for $L_{sym}$).
4. Cluster rows of $U$ with k-means ([[k-Means and k-Means++]]).

## Why it works: graph cuts
A good partition cuts few edges. Normalized cut $\text{Ncut}(A,B)=\frac{\text{cut}(A,B)}{\text{vol}(A)}+\frac{\text{cut}(A,B)}{\text{vol}(B)}$ (Shi and Malik 2000) is NP-hard; relaxing the discrete indicator to real vectors turns it into the generalized eigenproblem $Lv=\lambda Dv$, whose second eigenvector (Fiedler vector) approximates the optimal bipartition ([[Eigendecomposition]]). With $k$ components of a graph, the $k$ smallest eigenvectors span cluster indicators. Related to random-walk and Cheeger bounds ([[Stochastic Processes]]).

## Properties
Finds non-convex clusters (rings, moons) that k-means cannot; the embedding makes them separable. Cost: eigendecomposition $O(n^3)$ dense (sparse Lanczos for $k$ vectors), plus $O(n^2)$ similarity matrix. Out-of-sample extension needs Nystrom.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Unstable clusters | Kernel width $\sigma$ wrong or graph disconnected | Eigengap, components | Tune $\sigma$, $k$-NN graph |
| Choosing $k$ | Unknown | Eigengap heuristic: largest gap among eigenvalues | Gap statistic |
| Imbalanced tiny clusters | Ratio-cut bias, outliers | Cluster sizes | Normalized variant, remove outliers |
| Memory | Dense $W$ | $n$ | Sparse graph, Nystrom |

## Links
Related: [[Hierarchical Clustering]], [[Clustering Failure Modes]].
