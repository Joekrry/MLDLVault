---
tags: [data, imbalance, resampling]
status: complete
---

# Handling Class Imbalance

Diagnostics and failure patterns are in [[Class Imbalance Failure Modes]]; this note covers remedies and their trade-offs.

## Strategies
| Approach | How | Trade-offs |
|---|---|---|
| **Threshold moving** | Train normally on natural distribution; choose decision threshold from costs/validation ([[Confusion Matrix and Thresholding]]) | Simplest; keeps calibrated probabilities |
| **Class weights** | Weight loss by $w_k\propto1/n_k$ (or cost matrix) ([[Classification Loss Functions]]) | No data change; probabilities shift (recalibrate, [[Calibration]]) |
| **Random oversampling** | Duplicate minority examples | Overfitting to duplicates |
| **Random undersampling** | Drop majority examples | Information loss; speeds training |
| **SMOTE** (Chawla et al. 2002) | Synthetic minority points interpolated between a minority example and one of its $k$ nearest minority neighbors; variants Borderline-SMOTE, ADASYN | Can create unrealistic/noisy samples, overlap classes, ineffective in high dimension or with categorical features; for strong classifiers on tabular data, balancing (including SMOTE) generally does not beat tuning the decision threshold, and plain random oversampling performs about as well as SMOTE-like methods (Elor and Averbuch-Elor 2022) |
| **Ensemble/balanced bagging** | Balanced bootstrap per base learner (EasyEnsemble, balanced random forest) | Retains majority information |
| **Focal loss, logit adjustment** | Reduce easy-example dominance; add log-prior to logits | Long-tail learning |
| **Anomaly-detection framing** | One-class/novelty methods for extreme imbalance ([[Isolation Forest]]) | Needs mostly normal data |
| **More minority data / augmentation** | Targeted collection, label rare cases ([[Data Augmentation]]) | Usually most effective |

## Rules
Resample or synthesize **only inside training folds** (never before splitting; [[Data Leakage]]); keep validation/test at natural prevalence; evaluate with PR curves, recall at precision, cost-based metrics ([[Precision-Recall Curves and Average Precision]]); report calibration after rebalancing; consider prior correction: $\text{odds}_{true}=\text{odds}_{model}\cdot\frac{\pi_{true}/(1-\pi_{true})}{\pi_{train}/(1-\pi_{train})}$.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| CV inflated after SMOTE | Resampling before splitting | Pipeline resampling in folds |
| Many false positives after balancing | Priors distorted | Threshold/recalibrate |
| Minority overfit | Duplicated samples | Weights, augmentation |

## Links
Related: [[Multiclass and Multilabel Strategies]], [[Subgroup Performance Gaps]].
