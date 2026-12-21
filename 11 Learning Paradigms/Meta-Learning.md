---
tags: [paradigms, meta-learning]
status: complete
---

# Meta-Learning

## Idea
"Learning to learn": train across many tasks so that adapting to a new task takes few examples or steps. A **meta-training** set of tasks, each with support (train) and query (test) examples; episodic training matches meta-test conditions.

## Approaches
| Family | Idea | Methods |
|---|---|---|
| **Optimization-based** | Learn an initialization/optimizer that adapts quickly | **MAML** (Finn et al. 2017), Reptile, learned optimizers |
| **Metric-based** | Learn an embedding in which nearest-prototype classification works | Prototypical, matching and relation networks ([[Siamese and Prototypical Networks]]) |
| **Model/memory-based** | Recurrent or attention models ingest the support set and predict | MANN, SNAIL, transformers doing in-context learning ([[Memory-Augmented Networks]], [[Prompting and In-Context Learning]]) |
| **Hypernetwork-based** | Generate task-specific weights | ([[Hypernetworks]]) |

## MAML
Find $\theta$ such that one or a few gradient steps on a task's support set give low query loss:
$$\min_\theta\sum_{\mathcal T_i}\mathcal L_{\mathcal T_i}\big(\theta-\alpha\nabla_\theta\mathcal L_{\mathcal T_i}(\theta)\big).$$
The outer gradient involves second derivatives (Hessian-vector products; [[Second-Order Methods]], [[Automatic Differentiation]]); first-order MAML (FOMAML) and Reptile drop them, with small quality loss. Model-agnostic: any gradient-trained model. Costs: nested optimization, instability, sensitivity to inner-loop LR/steps (MAML++ fixes).

## Evidence and critique
Simple baselines (a strong pretrained feature extractor + linear classifier or fine-tuning) match or beat meta-learning on standard few-shot benchmarks (Chen et al. 2019; Tian et al. 2020), so benchmark gains often reflect backbone quality; large pretrained models do few-shot learning in-context without explicit meta-training ([[Few-shot and Zero-shot Learning]]). Meta-learning remains relevant for fast adaptation in RL, personalization, and domain generalization ([[Domain Generalization]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Meta-train/test mismatch | Task distribution shift | Held-out task types | Broader task distribution |
| Overfits to meta-train tasks | Few tasks | Task-level validation | More/diverse tasks |
| Unstable outer loop | Second-order gradients | Gradient norms | First-order, tune inner LR |
| Weak vs pretrained baseline | Baseline strong | Fine-tuning baseline | Use pretraining |

## Links
Related: [[Transfer Learning and Fine-tuning]], [[Cold Start and Exploration]].
