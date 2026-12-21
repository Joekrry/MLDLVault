---
tags: [paradigms, transfer-learning, fine-tuning]
aliases: [Transfer Learning, Fine-tuning]
status: complete
---

# Transfer Learning and Fine-tuning

## Idea
Reuse knowledge from a **source** task/domain (large pretraining) to improve a **target** task with less data or compute. Standard practice in vision and NLP: pretrain on broad data, adapt to specific tasks ([[Self-Supervised Learning]], [[Pretraining Objectives]]).

## Strategies
| Strategy | What changes | When |
|---|---|---|
| **Feature extraction** | Freeze backbone; train a new head (linear probe) | Very small target data; similar domain |
| **Full fine-tuning** | Update all weights, small LR | Moderate data; domain shift |
| **Partial / gradual unfreezing** | Unfreeze top layers first (ULMFiT) | Reduces forgetting |
| **Discriminative LRs** | Smaller LR for lower layers (layer-wise decay) | Standard for transformers |
| **Parameter-efficient** | LoRA, adapters, prompts ([[Parameter-Efficient Fine-Tuning]]) | Many tasks, limited compute |
| **Intermediate-task training** | Fine-tune on a related task first | Domain/task adaptation |
| **Continued pretraining** | Further self-supervised pretraining on target-domain unlabeled data (domain-adaptive pretraining) | Large domain gap |

## Practical guidance
Use preprocessing and normalization matching the pretraining; lower learning rate ($10^{-5}$–$10^{-4}$ for transformers; backbone LR 10× lower than head); warmup; freeze BatchNorm statistics with tiny batches ([[Batch Size and BatchNorm Pitfalls]]); early stopping; reinitialize the head; evaluate with multiple seeds as fine-tuning variance is high on small data ([[Reproducibility and Seed Variance]]); weight-space ensembling/WiSE-FT interpolates between pretrained and fine-tuned weights for robustness.

## When transfer fails (negative transfer)
Source and target too different; spurious pretraining features; catastrophic forgetting ([[Continual Learning and Catastrophic Forgetting]]); pretraining data contamination; license/privacy. Transfer helps most in low-data regimes and shows diminishing gains with abundant target data, where training from scratch can catch up (He et al. 2019, "Rethinking ImageNet pre-training").

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Fine-tuned worse than linear probe | LR too high / forgetting | LR sweep | Lower LR, layer-wise decay |
| Unstable across seeds | Small data | Seed variance | More seeds, regularize |
| Poor target performance | Domain gap | Probe accuracy per layer | Domain-adaptive pretraining |

## Links
Related: [[Domain Adaptation]], [[LLM Fine-tuning Failure Modes]].
