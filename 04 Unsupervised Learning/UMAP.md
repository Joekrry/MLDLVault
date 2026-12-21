---
tags: [unsupervised, visualization, manifold]
status: complete
---

# UMAP

## Method
Uniform Manifold Approximation and Projection (McInnes, Healy and Melville 2018) has a topological motivation: model data as a fuzzy simplicial set (weighted $k$-NN graph) and find a low-dimensional layout with the most similar fuzzy structure.
1. For each point find $k$ nearest neighbors; local distances $\rho_i$ (to nearest neighbor) and scale $\sigma_i$ define edge weights $w_{i\to j}=\exp\!\big(-\frac{\max(0,d_{ij}-\rho_i)}{\sigma_i}\big)$ (so each point is connected to at least one neighbor with weight 1).
2. Symmetrize by fuzzy union: $w=w_{i\to j}+w_{j\to i}-w_{i\to j}w_{j\to i}$.
3. Low-dim similarities $q_{ij}=(1+a\lVert y_i-y_j\rVert^{2b})^{-1}$ with $a,b$ fit to `min_dist`.
4. Minimize cross-entropy between weights, $\sum[w\ln\frac wq+(1-w)\ln\frac{1-w}{1-q}]$, by stochastic gradient descent with negative sampling: attractive forces along edges and repulsive forces from sampled non-neighbors.
The repulsive term (absent in t-SNE's KL) often preserves more global structure; spectral initialization also helps.

## Parameters
`n_neighbors` (local versus global balance; larger gives more global), `min_dist` (tightness of packing; small values give clumps), metric, dimension. Supports supervised/semi-supervised use and out-of-sample `transform`; faster than t-SNE on large data.

## Pitfalls
Same interpretation cautions as t-SNE ([[t-SNE]]): cluster sizes/densities and distances between clusters are not reliable; results depend on parameters and seed; claims of better global preservation are partly due to initialization (Kobak and Linderman 2021); topological theory assumptions (locally uniform data on a manifold) are not guaranteed. Not a substitute for clustering evaluation.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Overlapping/fragmented clusters | `n_neighbors` too small/large | Sweep |
| Artifacts from high dimension | Distance concentration | Preprocess with PCA |
| Inconsistent runs | Stochastic optimization | Fix seed, compare |

## Links
Related: [[Isomap LLE and MDS]], [[Manifold Hypothesis]].
