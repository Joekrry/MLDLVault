---
tags: [unsupervised, clustering, density]
status: complete
---

# Mean Shift

## Idea
Find modes of a kernel density estimate by hill climbing ([[Kernel Density Estimation]]). With kernel profile $g$ and bandwidth $h$, the mean-shift vector at $x$:
$$m(x)=\frac{\sum_ix_i\,g(\lVert\frac{x-x_i}h\rVert^2)}{\sum_ig(\lVert\frac{x-x_i}h\rVert^2)}-x,$$
which is proportional to $\nabla\hat p(x)/\hat p(x)$ (Fukunaga and Hostetler 1975; Comaniciu and Meer 2002). Iterate $x\leftarrow x+m(x)$ from each starting point until convergence (a mode); points converging to the same mode form a cluster. For a Gaussian kernel the iteration is an EM-like fixed point and converges.

## Properties
No $k$ required (number of modes emerges), arbitrary cluster shapes, no assumption on cluster geometry; the only main parameter is bandwidth $h$ (larger gives fewer clusters). Applications: image segmentation, tracking. Cost $O(n^2)$ per iteration without acceleration (seeding/binning helps).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Too many/too few clusters | Bandwidth | Vary $h$ | Estimate $h$ by CV or $k$-NN rule |
| Slow | $O(n^2)$ | $n$ | Bin seeding, subsample |
| Poor in high $d$ | KDE degrades | Dimension | Reduce dimension |
| Spurious modes | Noise at small $h$ | Mode stability | Larger $h$ |

## Links
Related: [[DBSCAN and HDBSCAN]], [[k-Means and k-Means++]].
