---
tags: [linear-algebra, graphs, spectral]
status: complete
---

# Graph Linear Algebra

## Matrices of a graph
For an undirected graph with adjacency $A$ and degree matrix $D=\operatorname{diag}(A\mathbf 1)$:
- **Laplacian** $L=D-A$; **normalized Laplacian** $\mathcal L=I-D^{-1/2}AD^{-1/2}$; random-walk matrix $P=D^{-1}A$.

## Properties
$x^\top Lx=\sum_{(i,j)\in E}A_{ij}(x_i-x_j)^2\ge0$, so $L$ is PSD: eigenvalues $0=\lambda_1\le\lambda_2\le\dots$. The multiplicity of eigenvalue 0 equals the number of connected components. $\lambda_2$ (algebraic connectivity, Fiedler value) measures how well connected the graph is; its eigenvector gives a spectral bipartition. Cheeger inequality: $\frac{\lambda_2}2\le h(G)\le\sqrt{2\lambda_2}$ for the (normalized) conductance $h$.

## Spectral clustering
Embed nodes with the $k$ smallest eigenvectors of $\mathcal L$ (rows normalized) and run $k$-means ([[Spectral Clustering]], [[k-Means and k-Means++]]). It relaxes the normalized-cut problem.

## Graph signal processing and GNNs
Eigenvectors of $L$ are Fourier modes on the graph; low eigenvalues are smooth signals. Graph convolution applies a polynomial filter $\sum_k\theta_kL^k$; GCN uses the renormalized $\tilde D^{-1/2}\tilde A\tilde D^{-1/2}$ (Kipf and Welling 2017), a low-pass filter whose repeated application causes over-smoothing ([[GNN Failure Modes]]).

## Random walks and PageRank
The stationary distribution of $P$ for a connected non-bipartite graph is $\pi_i\propto d_i$ ([[Stochastic Processes]]). PageRank adds teleportation, giving the principal eigenvector of $\alpha P^\top+(1-\alpha)\frac1n\mathbf 1\mathbf 1^\top$.

## Pitfalls
Choice of Laplacian normalization changes results; disconnected graphs have multiple zero eigenvalues; eigendecomposition scales $O(n^3)$, so use sparse methods (Lanczos).

## Links
Related: [[Eigendecomposition]], [[Positive Definite Matrices]].
