---
tags: [paradigms, federated, privacy, distributed]
status: complete
---

# Federated Learning

## Setting
Train a shared model over data that remain on many clients (phones, hospitals, silos) without centralizing raw data (McMahan et al. 2017). Motivations: privacy, regulation, bandwidth. **Cross-device** (millions of unreliable clients, few rounds each) versus **cross-silo** (few reliable institutions).

## FedAvg
Each round: server samples clients; each runs $E$ local epochs of SGD from the global weights $w_t$ on its data, returning $w^k_{t+1}$; server aggregates $w_{t+1}=\sum_k\frac{n_k}{n}w^k_{t+1}$ ([[Stochastic Gradient Descent]]). Communication-efficient (many local steps per round). Extensions: server optimizers (FedAdam, FedOpt), compression/quantization of updates, secure aggregation (cryptographic masking so server sees only sums).

## Heterogeneity
**Non-IID data** across clients (label skew, feature skew, quantity skew) causes **client drift**: local models converge to different local optima, so averaging degrades or slows convergence ([[Dataset Shift Taxonomy]]). Remedies: FedProx (proximal term $\frac\mu2\lVert w-w_t\rVert^2$), SCAFFOLD (control variates correct drift), momentum/server learning rates, personalization (local fine-tuning, mixtures, per-client heads) ([[Transfer Learning and Fine-tuning]], [[Multi-task Learning]]), clustered FL. System heterogeneity: stragglers, dropouts, device capability.

## Privacy
Raw data stay local, but **updates leak information**: gradient inversion attacks reconstruct training examples; membership inference. Combine with **differential privacy** (clip client updates and add noise; [[Differential Privacy]]) and secure aggregation; privacy-utility trade-off.

## Evaluation
Held-out clients (generalization to new clients) and local validation; fairness across clients ([[Subgroup Performance Gaps]]); report communication rounds, bytes, compute per client.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Slow/unstable convergence | Non-IID drift | Client-update divergence | FedProx, SCAFFOLD, fewer local steps |
| Poor on some clients | Heterogeneity | Per-client accuracy | Personalization |
| Privacy leakage | Plain updates | Attack tests | DP, secure aggregation |
| Stragglers dominate | System heterogeneity | Round times | Asynchronous/partial participation |

## Links
Related: [[ADMM]], [[Distributed Training]].
