---
tags: [unsupervised, anomaly-detection, density]
status: complete
---

# Local Outlier Factor

## Idea
A point is an outlier if its local density is much lower than that of its neighbors (Breunig et al. 2000). Handles datasets with clusters of different density, where a global distance threshold fails.

## Definitions
For parameter $k$: $k$-distance $d_k(p)$ = distance to the $k$-th nearest neighbor; neighborhood $N_k(p)$; **reachability distance** $\text{reach-dist}_k(p,o)=\max\{d_k(o),d(p,o)\}$ (smooths fluctuations). **Local reachability density** $\text{lrd}_k(p)=\Big(\frac{\sum_{o\in N_k(p)}\text{reach-dist}_k(p,o)}{\lvert N_k(p)\rvert}\Big)^{-1}$. Then
$$\text{LOF}_k(p)=\frac{1}{\lvert N_k(p)\rvert}\sum_{o\in N_k(p)}\frac{\text{lrd}_k(o)}{\text{lrd}_k(p)}.$$
$\text{LOF}\approx1$: density similar to neighbors (inlier); $\gg1$: outlier.

## Practice
Choose $k$ larger than the minimum cluster size to be flagged as outliers (e.g. 10–50); cost $O(n^2)$ or $O(n\log n)$ with indexes; `novelty` mode scores new points against training data. Needs a meaningful distance; scale features. Thresholding: top fraction or LOF $>1.5$ as rough heuristic, tuned with validation if any labels exist ([[Confusion Matrix and Thresholding]]).

## Limitations
Sensitive to $k$ and to high dimension ([[Curse of Dimensionality]]); scores not comparable across datasets; duplicates produce infinite density (handled by jitter or distinct counts); memory for neighbor lists.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Small anomaly clusters missed | $k$ smaller than cluster size | Increase $k$ |
| Infinite/NaN scores | Duplicate points | Remove duplicates, add jitter |
| Noisy in high $d$ | Distances concentrate | Reduce dimension |

## Links
Related: [[Isolation Forest]], [[DBSCAN and HDBSCAN]].
