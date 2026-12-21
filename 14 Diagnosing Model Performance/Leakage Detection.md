---
tags: [diagnostics, data, leakage]
status: complete
---

# Leakage Detection

**Data leakage:** information unavailable at prediction time (or from the test set) influences training or model selection, inflating evaluation.

## Types
| Type | Example |
|---|---|
| **Target leakage** | Feature derived from the label or recorded after the outcome (e.g. "treatment given" predicting disease; account closed date predicting churn) |
| **Train-test contamination** | Preprocessing fit on all data (scaling, imputation, feature selection, PCA, target encoding) before splitting; duplicates across splits ([[Duplicate and Near-Duplicate Detection]]) |
| **Temporal leakage** | Random split of time-ordered data; features using future values ([[Time Series Forecasting Failure Modes]]) |
| **Group leakage** | Same patient/user/session/object in train and test ([[Cross-Validation]]) |
| **Selection/tuning leakage** | Hyperparameters and models chosen using test scores; repeated test reuse ([[Benchmark Design and Test Set Reuse]]) |
| **Benchmark contamination** | Test data present in pretraining corpora ([[LLM Evaluation]]) |

## Warning signs
Suspiciously high performance (AUC near 1 on a hard problem; [[ROC and AUC]]); a single feature with dominant importance; validation much better than a proper later holdout or production; performance collapse at deployment; training and test errors both implausibly low; model works with only ID-like or timestamp features.

## Detection procedures
1. **Feature audit:** for each feature, ask when it becomes available and whether it can encode the label; inspect top features by importance and single-feature AUC.
2. **Shuffled-label / input-only baselines:** model should fail on randomized labels ([[Sanity Checks for Models]]).
3. **Split audit:** check overlap of IDs, groups, near-duplicates, time ranges; train/test distinguishability by adversarial validation ([[Distribution Shift Detection]]).
4. **Pipeline audit:** fit transformers only on training folds (use pipelines); nested CV for model selection.
5. **Temporal holdout:** re-evaluate on genuinely later data.

## Remedies
Rebuild features with point-in-time correctness; split by group/time; fit all preprocessing inside folds; deduplicate; limit test-set use.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| CV >> production | Leakage or shift | Re-split by time/group |
| One feature near-perfect | Target proxy | Remove/lag feature |
| Offline gains vanish online | Training-serving skew | [[Production Degradation]] |

## Links
Related: [[Train-Test Mismatch]], [[Train-Validation-Test Gap Interpretation]].
