---
tags: [paradigms, continual-learning, forgetting]
aliases: [Continual Learning]
status: complete
---

# Continual Learning and Catastrophic Forgetting

## Problem
Learn from a non-stationary stream of tasks/data sequentially without losing earlier knowledge. Standard SGD on new data overwrites weights important for old tasks: **catastrophic forgetting** (McCloskey and Cohen 1989). The goal balances **stability** (retain) and **plasticity** (learn new), plus forward/backward transfer.

## Scenarios
Task-incremental (task identity known at test), domain-incremental (same classes, shifting domain), **class-incremental** (new classes arrive, must discriminate among all seen classes without task ID: hardest) (van de Ven and Tolias 2019).

## Methods
| Family | Idea | Examples |
|---|---|---|
| **Regularization** | Penalize changes to important parameters | **EWC** (Kirkpatrick et al. 2017): $\mathcal L=\mathcal L_{new}+\frac\lambda2\sum_iF_i(\theta_i-\theta^*_{i})^2$ with diagonal Fisher information $F_i$ ([[Fisher Information and Cramer-Rao Bound]]); synaptic intelligence, LwF (distillation of old outputs; [[Knowledge Distillation]]) |
| **Replay/rehearsal** | Store exemplars (or generate pseudo-samples) from old tasks and mix into training | Experience replay, iCaRL, generative replay, gradient-based memory (A-GEM); usually the strongest approach |
| **Architectural** | Allocate new capacity per task | Progressive networks, PackNet masks, adapters/LoRA per task ([[Parameter-Efficient Fine-Tuning]], [[Hypernetworks]]) |
| **Optimization-based** | Constrain updates to preserve old gradients | GEM, orthogonal gradient projection |
| **Pretraining-based** | Large pretrained models forget less; prompt/adapter methods (L2P) | ([[Transfer Learning and Fine-tuning]]) |

## Evaluation
Average accuracy over tasks, **backward transfer** (change on old tasks), forward transfer, forgetting measure; report memory budget and compute; beware task-ID leakage and benchmark artifacts. Replay with a small buffer is a strong baseline.

## Related
LLM fine-tuning forgetting ([[LLM Fine-tuning Failure Modes]]); loss of plasticity in long-running networks (dormant units, [[Dead ReLUs and Saturated Units]]); online learning ([[Online Learning and Regret]]); concept drift ([[Production Degradation]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Old-task accuracy collapses | No retention mechanism | Per-task accuracy matrix | Replay, regularization |
| Bias toward newest classes | Class-incremental imbalance | Logit bias per class | Balanced finetuning |
| Memory/compute growth | Architectural methods | Parameter count | Compression |

## Links
Related: [[Meta-Learning]], [[Multi-task Learning]].
