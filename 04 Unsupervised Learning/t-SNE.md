---
tags: [unsupervised, visualization, manifold]
status: complete
---

# t-SNE

## Method
t-distributed stochastic neighbor embedding (van der Maaten and Hinton 2008) maps high-dimensional points to 2D/3D preserving local neighborhoods.
- High-dim affinities: $p_{j\mid i}=\frac{\exp(-\lVert x_i-x_j\rVert^2/2\sigma_i^2)}{\sum_{k\ne i}\exp(-\lVert x_i-x_k\rVert^2/2\sigma_i^2)}$, with $\sigma_i$ set per point so the **perplexity** $2^{H(P_i)}$ equals a target (effective number of neighbors, typical 5–50); symmetrize $p_{ij}=\frac{p_{j\mid i}+p_{i\mid j}}{2n}$.
- Low-dim affinities with a Student-$t$ (1 d.o.f.) kernel: $q_{ij}\propto(1+\lVert y_i-y_j\rVert^2)^{-1}$; heavy tails let moderate distances in high-dim map to large ones in 2D, relieving crowding.
- Minimize $\mathrm{KL}(P\Vert Q)$ by gradient descent ([[KL Divergence]]): $\frac{\partial C}{\partial y_i}=4\sum_j(p_{ij}-q_{ij})(y_i-y_j)(1+\lVert y_i-y_j\rVert^2)^{-1}$. The forward KL heavily penalizes placing neighbors far apart but tolerates placing non-neighbors close: local structure preserved, global structure not.
Speedups: Barnes-Hut ($O(n\log n)$), FFT-based interpolation; PCA to ~50 dims first.

## Interpretation pitfalls
- **Cluster sizes and distances between clusters are not meaningful**; densities are equalized. Inter-cluster distance and relative position can be arbitrary.
- Results depend on perplexity, learning rate, iterations, initialization (PCA init preserves more global structure), and random seed; run several settings (Wattenberg et al. 2016, "How to use t-SNE effectively").
- Spurious clusters from random data at low perplexity; stretched or split clusters at wrong settings.
- Non-parametric: no out-of-sample map. Not a clustering method; do not run density-based inference on the embedding without care.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Ball / pinched shapes | Too few iterations, high learning rate | More iterations, tune learning rate |
| Fragmented clusters | Perplexity too low | Raise perplexity |
| Global layout arbitrary | Method property | PCA init, [[UMAP]], interpret locally |

## Links
Related: [[Isomap LLE and MDS]], [[Manifold Hypothesis]].
