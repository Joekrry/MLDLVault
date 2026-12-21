---
tags: [unsupervised, clustering]
status: complete
---

# k-Means and k-Means++

## Objective
Partition $n$ points into $k$ clusters minimizing within-cluster sum of squares: $J=\sum_{j=1}^k\sum_{x_i\in C_j}\lVert x_i-\mu_j\rVert^2$. NP-hard in general.

## Lloyd's algorithm
Alternate: (1) assign each point to the nearest centroid; (2) set each centroid to the mean of its points. Each step cannot increase $J$ (the mean minimizes squared distance to a set, [[Expectation Variance and Covariance]]), $J$ is bounded below, and there are finitely many partitions, so it converges, but only to a **local** minimum. Cost per iteration $O(nkd)$. It is the hard-assignment limit of EM for Gaussian mixtures with shared spherical covariance as variance $\to0$ ([[Gaussian Mixture Models and EM]]).

## Initialization: k-means++
Choose the first center uniformly; then choose each next center with probability $\propto D(x)^2$, the squared distance to the nearest chosen center (Arthur and Vassilvitskii 2007). Guarantees $\mathbb E[J]\le8(\ln k+2)J^*$. Standard practice: k-means++ plus several restarts, keep the lowest $J$.

## Assumptions and limits
Implicitly assumes roughly spherical, similar-size, similar-density clusters; Euclidean distance, so features must be standardized ([[Norms and Inner Products]]); sensitive to outliers (means); $k$ must be chosen ([[Choosing the Number of Clusters]]). Variants: k-medoids (robust), mini-batch k-means (large data), spherical k-means (cosine), kernel k-means ([[Kernel Trick and Mercer Theorem]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Different runs, different clusters | Local minima | Compare $J$ across seeds | k-means++, restarts |
| Empty clusters | Bad init | Cluster sizes | Reinitialize |
| Splits one elongated cluster / merges blobs | Non-spherical shapes | Visualize | GMM, spectral, DBSCAN |
| Dominated by large-scale feature | Unscaled features | Feature variance | Standardize |
| High $d$ distances uninformative | [[Curse of Dimensionality]] | Reduce dimension | PCA first |

## Links
Related: [[Clustering Evaluation]], [[Clustering Failure Modes]].
