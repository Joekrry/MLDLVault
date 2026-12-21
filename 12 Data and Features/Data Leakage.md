---
tags: [data, leakage, evaluation]
status: complete
---

# Data Leakage

Leakage: information unavailable at deployment influences training or evaluation, producing inflated estimates. The diagnostic procedures are in [[Leakage Detection]]; this note catalogs sources and preventive design.

## Taxonomy
| Type | Mechanism | Prevention |
|---|---|---|
| **Target leakage** | A feature encodes or is derived from the label or from post-outcome events | Define each feature's availability time; point-in-time joins |
| **Temporal leakage** | Future information in training or features; random splits of time-ordered data | Time-based splits and features computed on past windows ([[Time Series Forecasting Failure Modes]]) |
| **Group/identity leakage** | Same entity across splits; rows from one patient in train and test | Group splits ([[Train Validation Test Splits]]) |
| **Preprocessing leakage** | Scaling, imputation, PCA, feature selection, target encoding, oversampling fit on all data | Fit inside training folds only (pipelines) ([[Feature Scaling and Normalization]], [[Categorical Encoding]], [[Feature Selection]]) |
| **Duplicate leakage** | Near-duplicates across splits | Deduplicate ([[Duplicate and Near-Duplicate Detection]]) |
| **Hyperparameter/test-set leakage** | Choices tuned on test data; repeated test reuse | Validation protocol, nested CV |
| **Benchmark contamination** | Evaluation data in pretraining corpora | Decontamination ([[LLM Evaluation]]) |
| **Proxy leakage** | Features highly correlated with label due to data process (hospital IDs, timestamps, file names) | Feature audits |
| **Evaluation-metric leakage** | Using test labels for threshold or calibration | Calibrate on validation |

## Classic examples
Predicting hospital readmission using discharge codes assigned after the outcome; predicting churn using "account closed" flags; fitting normalization on the full dataset; SMOTE before cross-validation splitting (synthetic neighbors of test points in training); selecting top features by correlation with the label on the full data then cross-validating (severe optimism with $p\gg n$; Ambroise and McLachlan 2002).

## Design practices
Document feature provenance and timestamps; build features in a pipeline object fit on training data; unit tests for splits (no overlapping IDs, ordered times); sanity checks (random-label, shuffled-feature tests; [[Sanity Checks for Models]]); holdout from a later period; review suspiciously strong features.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Near-perfect scores | Target leakage | Feature audit |
| CV score >> live | Pipeline/temporal leakage | Rebuild with point-in-time data |

## Links
Related: [[Train-Test Mismatch]], [[Production Degradation]].
