---
tags: [architectures, gnn, sampling, attention]
status: complete
---

# GraphSAGE and GAT

## GraphSAGE
Hamilton et al. (2017): **inductive** node embeddings by sampling a fixed number of neighbors and aggregating:
$h_v^{(l)}=\sigma\big(W\cdot[h_v^{(l-1)}\,\Vert\,\operatorname{AGG}(\{h_u^{(l-1)}:u\in\mathcal S(v)\})]\big)$, followed by $\ell_2$ normalization. Aggregators: mean, LSTM (on random ordering), max-pool. Sampling (e.g. 25 and 10 neighbors in two layers) bounds per-node cost and memory, enabling mini-batch training on large graphs and generalization to unseen nodes/graphs ([[Graph Neural Network Foundations]]). Concatenating self and neighbor representations (rather than averaging them together) separates ego and neighborhood information, which helps on heterophilous graphs.

## GAT
Veličković et al. (2018): learn attention weights over neighbors: $e_{vu}=\text{LeakyReLU}\big(a^\top[Wh_v\Vert Wh_u]\big)$, $\alpha_{vu}=\operatorname{softmax}_u(e_{vu})$, $h_v'=\sigma\big(\sum_u\alpha_{vu}Wh_u\big)$; multi-head attention concatenated/averaged ([[Self-Attention and Multi-Head Attention]]). Weights depend on features, not graph structure (unlike GCN's fixed degree weights). Known issue: the attention in GAT is **static**: the ranking of neighbors is the same for all queries; GATv2 (Brody et al. 2022) applies the nonlinearity after combining to get dynamic attention.

## Trade-offs
Sampling gives variance (and bias) in estimates and nondeterministic inference; attention adds cost and can overfit; benefits over GCN are task-dependent.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Neighbor explosion | Many layers, no sampling | Receptive field size | Sample per layer |
| Attention uniform | Weak signal | Attention entropy | Better features, GATv2 |
| Inconsistent predictions | Random neighbor sampling | Variance across runs | Full neighborhood at inference |

## Links
Related: [[Graph Convolutional Networks]], [[Graph Transformers]].
