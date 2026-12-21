---
tags: [architectures, gnn, transformers]
status: complete
---

# Graph Transformers

## Idea
Apply global self-attention over all nodes (each node can attend to every other), instead of restricting to neighbors, addressing long-range dependencies and over-squashing ([[Over-smoothing and Over-squashing]], [[Self-Attention and Multi-Head Attention]]). Because attention treats nodes as an unordered set, **structural information must be injected**.

## Positional/structural encodings
- **Laplacian eigenvector encodings:** use the first $k$ nontrivial eigenvectors as node coordinates (Dwivedi and Bresson 2021); sign and basis ambiguity requires random sign flips at training or sign-invariant networks (SignNet) ([[Graph Linear Algebra]], [[Eigendecomposition]]).
- **Random-walk encodings** (RWSE): return probabilities of $k$-step random walks.
- **Degree/centrality encodings, shortest-path distance biases** added to attention logits (Graphormer, Ying et al. 2021), edge features as biases.
- **Hybrid GPS** (Rampášek et al. 2022): parallel local message passing and global attention per layer.

## Cost
Dense attention is $O(n^2)$ in nodes, limiting graph size; use sparse/linear attention (BigBird-style, Performer, [[Attention Complexity and Efficient Attention]]) or hierarchical pooling.

## Evidence
Strong on molecular property benchmarks (e.g. Graphormer on OGB-LSC), though gains over well-tuned message passing are task-dependent; with limited data, the lack of locality bias can hurt ([[Inductive Bias and Occam Razor]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Ignores graph structure | Weak encodings | Ablate encodings | Add structural biases |
| Eigenvector sign instability | Basis ambiguity | Different runs | Sign augmentation/invariant nets |
| OOM | $n^2$ attention | Graph size | Sparse attention, partition |

## Links
Related: [[GraphSAGE and GAT]], [[Expressive Power and WL Test]].
