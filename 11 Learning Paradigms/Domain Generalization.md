---
tags: [paradigms, generalization, invariance]
status: complete
---

# Domain Generalization

## Setting
Train on several **source domains** (environments) with **no access to the target domain** (unlabeled or labeled); generalize to unseen domains (new hospitals, devices, styles). Unlike domain adaptation, no target data are used for training ([[Domain Adaptation]]).

## Approaches
- **Empirical risk minimization (ERM)** on pooled domains: surprisingly strong baseline (Gulrajani and Lopez-Paz 2021, "In search of lost domain generalization": with fair model selection (DomainBed), ERM matches or beats most specialized methods).
- **Invariance learning:** learn features whose relationship with labels is stable across environments: domain-adversarial training, MMD alignment, CORAL; **Invariant Risk Minimization** (Arjovsky et al. 2019): find a representation such that the optimal classifier on top is the same in all environments (practical IRMv1 penalty: gradient of the risk w.r.t. a dummy classifier scale). Motivated by causal invariance ([[Causal Inference Basics]]).
- **Distributionally robust optimization:** minimize worst-domain/group risk (Group DRO; [[Subgroup Performance Gaps]]), VREx (variance of risks across environments).
- **Data augmentation and style randomization:** domain randomization, mixing styles/statistics (MixStyle) ([[Data Augmentation]]).
- **Large-scale pretraining and ensembling:** robust representations (CLIP) and weight averaging improve out-of-distribution accuracy more than specialized algorithms ([[Weight Averaging]], [[CLIP and Vision-Language Models]]).
- Meta-learning approaches (MLDG) ([[Meta-Learning]]).

## Critiques
IRM and many invariance methods fail to beat ERM when tuned fairly; they rely on assumptions (sufficient environment diversity, invariant features observable) rarely met; IRM can fail in non-linear settings (Rosenfeld et al. 2021); model selection without target data is the crux (train-domain validation, leave-one-domain-out). Spurious correlations that are stable across all training domains cannot be removed ([[Spurious Correlations and Shortcut Learning]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Large drop on unseen domain | Domain-specific features | Leave-one-domain-out | Augmentation, diversity |
| Method gains vanish with tuning | Weak baselines | DomainBed protocol | Fair comparison |
| Invariance penalty destroys accuracy | Too strong penalty | Tradeoff sweep | Anneal |

## Links
Related: [[Transfer Learning and Fine-tuning]], [[Dataset Shift Taxonomy]].
