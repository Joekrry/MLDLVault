---
tags: [diagnostics, clustering, failure-modes]
status: complete
---

# Clustering Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Scale sensitivity** | Distance-based methods dominated by large-range features | Feature variances; cluster membership changes after scaling | Standardize, feature weighting ([[Norms and Inner Products]]) |
| **Shape assumptions** | k-means/GMM assume convex/ellipsoidal clusters; fail on rings, moons, elongated clusters | Visualize in 2D projections | Spectral, DBSCAN/HDBSCAN, kernel methods ([[Spectral Clustering]], [[DBSCAN and HDBSCAN]]) |
| **Unequal density/size** | k-means splits large clusters, merges small | Cluster size distribution | GMM, HDBSCAN |
| **Wrong $k$** | No ground truth; criteria disagree | Elbow/silhouette/gap/stability ([[Choosing the Number of Clusters]]) | Multiple criteria, domain input |
| **Local minima** | Initialization | Variation of objective across seeds | k-means++, restarts ([[k-Means and k-Means++]]) |
| **Curse of dimensionality** | Distances concentrate | Nearest/farthest ratio | Dimensionality reduction, feature selection ([[Curse of Dimensionality]]) |
| **Outliers** | Distort means, create singleton clusters | Cluster sizes | Robust methods, noise label |
| **Mixed data types** | Euclidean on categorical | Odd structure | Gower distance, k-prototypes |
| **Chaining (single linkage)** | Noise bridges | Dendrogram | Ward/average ([[Hierarchical Clustering]]) |
| **Embedding artifacts** | t-SNE/UMAP produce apparent clusters | Cluster in original space, vary parameters | Don't cluster visual embeddings blindly ([[t-SNE]], [[UMAP]]) |
| **Unstable results** | Small data changes alter clusters | Bootstrap stability | Consensus clustering |
| **Evaluation invalidity** | Internal metrics favor compact clusters; external labels not the structure | Multiple metrics ([[Clustering Evaluation]]) | Task-based validation |
| **Spurious clusters in noise** | Algorithms always return clusters | Compare to null/random data (gap statistic) | Statistical testing |

## Diagnostic workflow
Standardize and inspect features, project to 2D (PCA first, with caveats), try several algorithms and compare agreement (ARI between solutions), test stability by subsampling, interpret clusters through feature profiles.

## Links
Related: [[Gaussian Mixture Models and EM]], [[Mean Shift]].
