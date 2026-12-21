---
tags: [unsupervised, factorization, parts-based]
status: complete
---

# Nonnegative Matrix Factorization

## Problem
Given $V\in\mathbb R_{\ge0}^{m\times n}$, find $W\in\mathbb R_{\ge0}^{m\times r}$, $H\in\mathbb R_{\ge0}^{r\times n}$ with $V\approx WH$, $r\ll\min(m,n)$. Nonnegativity forbids cancellation, so data are modeled as additive combinations of nonnegative parts (Lee and Seung 1999: parts of faces; topics in documents; spectra components).

## Objectives and algorithms
Squared error $\lVert V-WH\rVert_F^2$ or generalized KL divergence ([[KL Divergence]]). Multiplicative updates (Lee and Seung 2001), for squared error:
$$H\leftarrow H\odot\frac{W^\top V}{W^\top WH},\qquad W\leftarrow W\odot\frac{VH^\top}{WHH^\top}$$
(elementwise), which keep entries nonnegative and do not increase the objective. Alternatives: alternating nonnegative least squares, coordinate descent (HALS), projected gradient ([[Coordinate Descent]], [[Projected and Constrained Gradient Methods]]). Nonconvex jointly (convex in each factor); converges to stationary points.

## Properties
Not unique (rescaling $W$ columns and $H$ rows; rotations of the cone), exact NMF NP-hard in general; uniqueness under separability or sparsity assumptions. Sparsity regularization ($\ell_1$) yields more parts-like factors. KL-NMF relates to probabilistic latent semantic analysis ([[Topic Models]]).

## Choosing $r$ and initialization
Cross-validated reconstruction, stability across runs, or domain meaning. Initialization with NNDSVD (SVD-based) gives deterministic, sparse starts ([[Singular Value Decomposition]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Different factors each run | Nonconvexity | NNDSVD, multiple restarts |
| Dense, non-parts factors | No sparsity | Add L1 |
| Negative-valued data | Not applicable | Shift or other method |
| Slow convergence | Multiplicative updates | HALS/ANLS |

## Links
Related: [[Matrix Factorizations]], [[Sparse Coding and Dictionary Learning]].
