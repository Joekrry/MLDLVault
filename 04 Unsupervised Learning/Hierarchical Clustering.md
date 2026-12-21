---
tags: [unsupervised, clustering]
status: complete
---

# Hierarchical Clustering

## Agglomerative method
Start with each point as a cluster; repeatedly merge the two closest clusters until one remains, producing a **dendrogram**; cut at a height to get $k$ clusters. Needs a pairwise distance and a **linkage** defining cluster-to-cluster distance. Naive cost $O(n^3)$, $O(n^2)$ memory with priority queues, so it does not scale beyond $\sim10^4$ points. (Divisive/top-down is rarer.)

## Linkage
| Linkage | Distance between clusters | Behavior |
|---|---|---|
| Single | min pairwise distance | Chaining; finds elongated shapes; sensitive to noise |
| Complete | max pairwise distance | Compact, similar-diameter clusters; outlier-sensitive |
| Average (UPGMA) | mean pairwise distance | Compromise |
| Ward | increase in within-cluster variance | Compact, similar-size clusters; Euclidean; related to k-means |
Single linkage equals the minimum spanning tree cut.

## Properties
Deterministic; no need to pick $k$ in advance (inspect dendrogram); works with any distance (including non-metric); reveals nested structure. Merges are irreversible (greedy). The cophenetic correlation measures how well the dendrogram preserves distances.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| One giant cluster plus singletons | Single linkage chaining | Dendrogram | Ward/average |
| Outliers form own clusters | Complete/Ward sensitivity | Cluster sizes | Remove outliers |
| Memory error | $O(n^2)$ | $n$ | Subsample, BIRCH, k-means pre-clustering |
| Different results by metric | Scaling | Standardize | Pick metric deliberately |

## Links
Related: [[DBSCAN and HDBSCAN]], [[Clustering Evaluation]].
