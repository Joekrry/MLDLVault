---
tags: [architectures, gnn, theory]
status: complete
---

# Expressive Power and the WL Test

## Weisfeiler-Leman test
1-WL color refinement: initialize each node's color from its label; repeatedly replace it by a hash of (own color, multiset of neighbor colors); two graphs are deemed non-isomorphic if their color histograms ever differ. It distinguishes most graphs but fails on regular graphs (e.g. a 6-cycle versus two triangles; all nodes have degree 2).

## Message passing = at most 1-WL
Xu et al. (2019) and Morris et al. (2019): any message-passing GNN is at most as powerful as 1-WL at distinguishing graphs (node neighborhoods with identical color multisets get identical embeddings). It is **as powerful** if the aggregation and update functions are **injective** on multisets: **GIN** (graph isomorphism network) uses $h_v'=\text{MLP}\big((1+\epsilon)h_v+\sum_{u\in\mathcal N(v)}h_u\big)$; sum aggregation is injective on countable multisets whereas mean and max lose multiplicity or distribution information ([[Graph Neural Network Foundations]], [[Universal Approximation Theory]]).

## Beyond 1-WL
- **Higher-order GNNs** ($k$-WL, $k$-GNNs): operate on $k$-tuples; cost $O(n^k)$.
- **Positional/structural encodings** (random features, Laplacian eigenvectors, subgraph counts) break symmetry ([[Graph Transformers]]).
- **Subgraph GNNs** (run GNNs on node-deleted subgraphs), substructure counting, equivariant models with higher-order tensors.
- Random node features give universality in expectation but hurt generalization.
Expressiveness gains often cost efficiency; practical benchmarks rarely need the full power.

## Limits
Cannot count triangles, detect cycles, or distinguish regular graphs with plain message passing. Expressive power says what *can* be separated, not what is learned or generalizes ([[Generalization Gap]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Different graphs get same embedding | 1-WL limit | WL-equivalence check | Positional encodings, higher-order |
| Mean aggregation loses degree | Non-injective | Test with degree-sensitive tasks | Sum aggregation |

## Links
Related: [[Over-smoothing and Over-squashing]], [[GraphSAGE and GAT]].
