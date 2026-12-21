---
tags: [architectures, gnn, graphs]
status: complete
---

# Graph Neural Network Foundations

## Setting
A graph $G=(V,E)$ with node features $x_v$ (and optional edge features), tasks at node, edge or graph level. Neighbor ordering is arbitrary, so models must be **permutation equivariant** (node outputs) or **invariant** (graph outputs).

## Message passing
(Gilmer et al. 2017.) For layer $l$:
$$m_v^{(l)}=\operatorname{AGG}\big(\{\!\{\,M^{(l)}(h_u^{(l-1)},h_v^{(l-1)},e_{uv}):u\in\mathcal N(v)\}\!\}\big),\qquad h_v^{(l)}=U^{(l)}\big(h_v^{(l-1)},m_v^{(l)}\big).$$
AGG is a permutation-invariant function over the multiset of neighbor messages (sum, mean, max). After $L$ layers a node's representation depends on its $L$-hop neighborhood. Graph-level readout: invariant pooling (sum/mean/attention/set2set) over nodes ([[Multilayer Perceptrons]] as $M,U$).

## Design considerations
- **Aggregation:** sum is the most expressive (counts multiplicities, [[Expressive Power and WL Test]]) but scale-sensitive; mean normalizes degree; max is robust.
- **Depth:** few layers (2–4) are typical; deeper stacks suffer over-smoothing/over-squashing ([[Over-smoothing and Over-squashing]]).
- **Skip connections, normalization** help; sampling for large graphs ([[GraphSAGE and GAT]]).
- Equivariance/invariance as inductive bias, analogous to convolution ([[Inductive Bias and Occam Razor]]).

## Task types and pitfalls
Transductive (one graph, node labels) versus inductive (new graphs). Evaluation leakage: random edge splits leak neighborhood information; use proper train/val/test splits (temporal or node-disjoint) ([[GNN Failure Modes]], [[Leakage Detection]]). Heterophily: many GNNs assume connected nodes share labels.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| GNN no better than MLP | Features dominate; heterophily | MLP baseline | Different architecture, features |
| Performance drops with depth | Over-smoothing | Embedding similarity | Skip connections, fewer layers |
| Memory blow-up | Neighborhood explosion | Batch size | Sampling |

## Links
Related: [[Graph Convolutional Networks]], [[Graph Linear Algebra]].
