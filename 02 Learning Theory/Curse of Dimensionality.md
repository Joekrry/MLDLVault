---
tags: [learning-theory, high-dimension]
status: complete
---

# Curse of Dimensionality

## Sample requirements
Nonparametric estimation of a $s$-smooth function in $d$ dimensions has minimax rate $n^{-2s/(2s+d)}$ in squared error; achieving error $\varepsilon$ needs $n\sim\varepsilon^{-(2s+d)/(2s)}$, exponential in $d$. Covering a unit cube at resolution $\epsilon$ needs $\epsilon^{-d}$ cells.

## Geometry of high dimensions
- **Volume concentration:** the volume of the unit ball in $\mathbb R^d$ concentrates near its surface: fraction within radius $1-\epsilon$ is $(1-\epsilon)^d\to0$. Most of the mass of a Gaussian lies on a thin shell of radius $\approx\sqrt d$ ([[Multivariate Gaussian]]).
- **Distance concentration:** for i.i.d. coordinates, $\frac{\text{dist}_{\max}-\text{dist}_{\min}}{\text{dist}_{\min}}\to0$ as $d\to\infty$ (Beyer et al. 1999): nearest and farthest neighbors become similarly far, hurting $k$-NN and kernel methods using Euclidean distance.
- **Near-orthogonality:** random unit vectors have inner products $\sim\mathcal N(0,1/d)$, nearly orthogonal ([[Vectors and Vector Spaces]]).
- Hubness: some points appear in many neighbor lists.

## Remedies
Exploit structure: low intrinsic dimension ([[Manifold Hypothesis]]), sparsity, smoothness, compositionality, symmetry (convolution), strong inductive bias ([[Inductive Bias and Occam Razor]]), dimensionality reduction ([[Singular Value Decomposition]]), learned metrics ([[Embeddings and Representations]]).

## Deep learning
Deep networks work in very high ambient dimension (images with $10^5$ pixels) because natural data have low-dimensional structure and relevant features are local or hierarchical. Parametric norm-based bounds (e.g. linear margin bounds, [[Margin Theory]]) can be dimension-free.

## Pitfalls
"Blessing of dimensionality" also exists (concentration, linear separability: $n$ points in general position in $\mathbb R^d$ with $d\ge n-1$ are separable); intuition from 2D/3D fails.

## Links
Related: [[Rademacher Complexity]], [[Random Matrices]].
