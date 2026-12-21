---
tags: [unsupervised, clustering, density]
status: complete
---

# DBSCAN and HDBSCAN

## DBSCAN
Parameters $\varepsilon$ (radius) and MinPts. A point is a **core point** if at least MinPts points (including itself) lie within $\varepsilon$; **border** points lie within $\varepsilon$ of a core point but are not core; others are **noise** (Ester et al. 1996). Clusters are maximal sets of density-connected points: expand from a core point through neighbors' neighborhoods. Finds arbitrary-shaped clusters, labels outliers, needs no $k$. Complexity $O(n\log n)$ with spatial indexing, $O(n^2)$ otherwise.

## Parameter sensitivity
A single global $\varepsilon$ cannot handle clusters of varying density: small $\varepsilon$ fragments or marks sparse clusters as noise; large $\varepsilon$ merges dense ones. Heuristic: plot sorted $k$-distance graph (distance to $k$-th nearest neighbor with $k=$MinPts$-1$) and choose $\varepsilon$ at the knee; MinPts $\ge d+1$ (often $2d$). Distances degrade in high dimensions ([[Curse of Dimensionality]]); border-point assignment can depend on order.

## HDBSCAN
Builds a hierarchy over all $\varepsilon$ using mutual reachability distance $\max\{\text{core}_k(a),\text{core}_k(b),d(a,b)\}$ and a minimum spanning tree ([[Hierarchical Clustering]]), then extracts the most **stable** clusters from the condensed tree by persistence (Campello et al. 2013; McInnes et al. 2017). Handles variable density, main parameter is minimum cluster size; provides soft membership/outlier scores.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Everything noise | $\varepsilon$ too small | $k$-distance plot | Increase $\varepsilon$ |
| One merged cluster | $\varepsilon$ too large | Cluster count | Decrease $\varepsilon$ |
| Variable-density clusters broken | Single $\varepsilon$ | Density per cluster | HDBSCAN |
| Poor in high $d$ | Distance concentration | Reduce dimension first | PCA/UMAP ([[UMAP]]) |

## Links
Related: [[Mean Shift]], [[k-Means and k-Means++]].
