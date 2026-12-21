---
tags: [architectures, gnn, failure-modes]
status: complete
---

# Over-smoothing and Over-squashing

## Over-smoothing
Repeated neighborhood averaging makes node representations converge to one another. For linear propagation $H^{(l)}=\hat A^lX$, with $\hat A$ the normalized adjacency whose largest eigenvalue is 1 (eigenvector $\propto\tilde D^{1/2}\mathbf 1$ on a connected graph), $\hat A^l$ converges to a rank-one projector: all nodes' features collapse to a degree-weighted common vector regardless of input (Li et al. 2018; Oono and Suzuki 2020 for nonlinear GCNs). Smoothing is a low-pass filter on the graph spectrum ([[Graph Convolutional Networks]], [[Graph Linear Algebra]]). Diagnose by node-embedding similarity (e.g. mean pairwise cosine) or Dirichlet energy vs depth.

## Over-squashing
Information from an exponentially growing receptive field must pass through fixed-size vectors along bottleneck edges. Alon and Yahav (2021) identified it; Topping et al. (2022) link it to **negative curvature** edges and small effective-resistance connectivity: Jacobian sensitivity $\partial h_v^{(L)}/\partial x_u$ decays when many paths funnel through few edges. Mainly affects tasks requiring long-range interactions.

## Mitigations
| Problem | Remedy |
|---|---|
| Over-smoothing | Residual/jumping-knowledge connections, normalization (PairNorm), DropEdge, fewer layers, decoupled propagation (APPNP/PPNP with personalized-PageRank restart), separate ego and neighbor transforms |
| Over-squashing | Graph rewiring (add edges to relieve bottlenecks, curvature-based/diffusion-based), virtual global node, global attention ([[Graph Transformers]]), wider hidden dims |
Both: choose depth by validation; measure with synthetic long-range tasks.

## Pitfalls
Over-smoothing is not the only reason for deep-GNN failure (training difficulties, overfitting, vanishing gradients also contribute; Zhou et al. 2021); rewiring changes graph semantics.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Accuracy falls with depth | Smoothing/optimization | Embedding variance | See above |
| Long-range tasks fail | Squashing | Synthetic probes | Rewiring, global layers |

## Links
Related: [[Graph Neural Network Foundations]], [[GNN Failure Modes]].
