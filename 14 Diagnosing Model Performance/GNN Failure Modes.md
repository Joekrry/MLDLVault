---
tags: [diagnostics, gnn, failure-modes]
status: complete
---

# GNN Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Over-smoothing** | Repeated aggregation makes node embeddings similar | Embedding variance / Dirichlet energy vs depth; accuracy drops with layers | Fewer layers, residual/jumping connections, normalization, decoupled propagation ([[Over-smoothing and Over-squashing]]) |
| **Over-squashing** | Long-range information funneled through bottlenecks | Performance on long-range synthetic tasks; sensitivity decay | Graph rewiring, global nodes, graph transformers ([[Graph Transformers]]) |
| **Leakage in splits** | Random edge/node splits leak neighborhood or label information (neighbors in training have test labels; test edges visible in message passing) | Compare transductive vs inductive splits; check edge-level leakage (link prediction: remove test edges from the message-passing graph) | Temporal/node-disjoint splits; proper masking ([[Leakage Detection]]) |
| **Homophily assumption failure** | Averaging neighbors hurts on heterophilous graphs | Edge homophily ratio; MLP baseline outperforms GNN | Separate ego/neighbor weights, higher-order neighbors, attention ([[GraphSAGE and GAT]]) |
| **Limited expressiveness** | 1-WL bound; can't count cycles, distinguish regular graphs | Synthetic isomorphism/counting tests | Positional encodings, higher-order GNNs ([[Expressive Power and WL Test]]) |
| **Scalability / neighborhood explosion** | $L$-hop neighborhoods grow exponentially | Memory/time per batch | Sampling, Cluster-GCN, precomputation |
| **Sampling variance** | Stochastic neighbor sampling at inference | Prediction instability across runs | Full neighborhoods at inference |
| **Degree bias** | Low-degree nodes underperform (little information) | Metrics by degree | Reweighting, augmentation |
| **Train-test graph shift** | Different size/structure of test graphs (size generalization) | Performance vs graph size | Size-invariant design, normalization |
| **Evaluation issues** | Small benchmarks, fixed splits, hyperparameter tuning variance (Shchur et al. 2018) | Many random splits and seeds | Proper protocol ([[Reproducibility and Seed Variance]]) |
| **Feature dominance** | Node features sufficient; graph structure adds little | Ablate edges | Simpler model |

## Diagnostic workflow
Baselines: MLP on node features, label propagation, feature-only models; vary depth; stratify metrics by degree, homophily and component; check split construction; verify permutation equivariance with a node-relabeling test.

## Links
Related: [[Graph Neural Network Foundations]], [[Graph Convolutional Networks]].
