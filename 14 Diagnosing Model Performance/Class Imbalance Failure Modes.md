---
tags: [diagnostics, data, imbalance]
status: complete
---

# Class Imbalance Failure Modes

## Symptoms
High accuracy but near-zero recall on the minority class (majority-class collapse); predicted probabilities for the rare class always small; unstable minority metrics; training loss dominated by majority examples ([[Classification Metrics]]).

## Why failures occur
- The loss is a sum over examples, so the optimum favors the majority prior; accuracy is uninformative (always predicting the majority gets $1-\pi$).
- Minority examples provide few gradient signals; overfitting to them (memorization) with oversampling duplicates.
- Default threshold 0.5 is wrong for skewed priors and asymmetric costs ([[Confusion Matrix and Thresholding]]).
- Evaluation noise: with few positives, metrics have wide uncertainty ([[Confidence Intervals for Metrics]]); ROC-AUC looks fine while precision is poor ([[ROC and AUC]], [[Precision-Recall Curves and Average Precision]]).

## Remedies
| Approach | Notes |
|---|---|
| Threshold moving after training | Cheapest; models trained on the natural distribution remain calibrated and the threshold is chosen by cost/metric |
| Class weights / cost-sensitive loss | Weight minority loss by inverse frequency; changes probabilities (needs recalibration) ([[Classification Loss Functions]]) |
| Resampling | Oversample minority (risk overfitting), undersample majority (information loss); SMOTE interpolates minority points (can create unrealistic samples, fails in high dimension; apply inside CV folds only) |
| Focal loss | Down-weights easy examples ([[Classification Loss Functions]]) |
| Logit adjustment | Add $\ln\pi_k$ terms to logits (long-tailed learning) |
| Better features/more data/augmentation for rare class | Often most effective |
| Ensembling/balanced bagging, anomaly-detection framing for extreme imbalance | ([[Isolation Forest]]) |

## Evaluation advice
Report PR curves, recall at fixed precision, per-class metrics; keep the test set at natural prevalence; stratified splits; use calibration after reweighting ([[Calibration]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Majority-class collapse | Imbalance | Weights, threshold |
| Inflated metrics after oversampling | Duplicates leak across folds | Resample inside training folds |
| Probabilities miscalibrated | Reweighting | Recalibrate |

## Links
Related: [[Multiclass and Multilabel Strategies]], [[Subgroup Performance Gaps]].
