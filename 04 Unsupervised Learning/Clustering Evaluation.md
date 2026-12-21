---
tags: [unsupervised, clustering, evaluation]
status: complete
---

# Clustering Evaluation

## Internal (no labels)
- **Silhouette:** for point $i$, $a_i$ = mean distance to its own cluster, $b_i$ = smallest mean distance to another cluster; $s_i=\frac{b_i-a_i}{\max(a_i,b_i)}\in[-1,1]$. Average silhouette near 1 means compact, separated clusters; $\le0$ suggests overlap.
- **Davies-Bouldin:** average over clusters of the worst ratio $\frac{s_i+s_j}{d(c_i,c_j)}$ (scatter over separation); lower is better.
- **Calinski-Harabasz:** ratio of between- to within-cluster dispersion; higher is better.
All favor convex, compact clusters, so they mis-score density-based or elongated clusters ([[DBSCAN and HDBSCAN]]).

## External (with reference labels)
- **Rand index** and **Adjusted Rand Index (ARI):** pair-counting agreement, corrected for chance so random labelings score about 0, perfect 1.
- **Mutual information:** NMI $=\frac{I(U;V)}{\text{mean}(H(U),H(V))}$; adjusted mutual information (AMI) corrects for chance ([[Mutual Information]]).
- **Homogeneity, completeness, V-measure**; Fowlkes-Mallows.
Invariant to label permutation.

## Practice
Compare algorithms using several metrics and visualization; assess stability under resampling/perturbation (bootstrap cluster stability); evaluate downstream task performance or domain-expert interpretability. Choosing $k$: [[Choosing the Number of Clusters]].

## Pitfalls
NMI is biased toward more clusters unless adjusted; metrics depend on the distance and scaling; reference labels may not reflect the structure the algorithm should find; high-dimensional distances weaken silhouette ([[Curse of Dimensionality]]).

## Links
Related: [[k-Means and k-Means++]], [[Clustering Failure Modes]].
