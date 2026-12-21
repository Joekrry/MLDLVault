---
tags: [paradigms, active-learning, labeling]
status: complete
---

# Active Learning

## Idea
When labels are expensive and unlabeled data plentiful, let the learner **choose which examples to label**, aiming for the best model with the fewest labels.

## Loop
Train on labeled pool $L$; score unlabeled pool $U$ with an **acquisition function**; label top-$b$ points (batch); add; repeat until budget exhausted.

## Acquisition strategies
| Strategy | Score |
|---|---|
| **Uncertainty sampling** | Least confidence $1-\max_kp_k$, margin $p_{(1)}-p_{(2)}$, or entropy $-\sum p_k\ln p_k$ ([[Entropy and Cross-Entropy]]) |
| **Query by committee** | Disagreement among an ensemble (vote entropy, KL to consensus) ([[Ensemble Diversity Theory]]) |
| **Expected model change / error reduction** | Expected gradient length or future error (expensive) |
| **Bayesian: BALD** | Mutual information between prediction and parameters, $I(y;\theta\mid x)$; uses MC dropout or ensembles ([[Bayesian Neural Networks]], [[Mutual Information]]) |
| **Diversity-based** | Core-set (cover feature space by k-center greedy), clustering-based; avoids redundant batches |
| **Hybrid** | BADGE: gradient embeddings with k-means++ seeding (uncertainty + diversity) |
| Density-weighted | Weight uncertainty by representativeness |

## Practical issues
- **Batch selection** needs diversity; top-$b$ uncertainty selects near-duplicates.
- **Sampling bias:** actively sampled training sets are not i.i.d.; validation set must be random and labeled separately ([[Data Collection and Sampling Bias]]).
- **Cold start** (initial model); pretrained features help ([[Self-Supervised Learning]]).
- **Model/acquisition mismatch**; label noise on hard (uncertain) examples; outliers attract uncertainty sampling.
- Gains in deep learning are mixed, and random sampling is hard to beat in some settings with strong pretraining; compare to a random-labeling baseline with equal budget.
- Annotation interface and cost model (not all labels cost the same).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Worse than random sampling | Redundant or outlier queries | Learning curve vs random | Diversity, density weighting |
| Class imbalance in queried set | Uncertainty concentrates | Class histogram | Stratified/balanced acquisition |
| Cannot validate | Biased labeled pool | Held-out random set | Separate random validation |

## Links
Related: [[Semi-Supervised Learning]], [[Weak Supervision and Noisy Labels]].
