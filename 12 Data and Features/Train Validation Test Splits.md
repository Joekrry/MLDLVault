---
tags: [data, evaluation, splitting]
status: complete
---

# Train, Validation and Test Splits

## Roles
Train: fit parameters. Validation: choose hyperparameters/models/early stopping. Test: single final estimate. Typical proportions 60–80/10–20/10–20, but absolute sizes matter: validation and test must be large enough for narrow intervals ([[Confidence Intervals for Metrics]], [[Statistical Power and Sample Size]]). With small data use cross-validation with a final holdout or nested CV ([[Cross-Validation]]).

## Split strategies
| Strategy | When | Notes |
|---|---|---|
| **Random** | i.i.d. data, no groups | Default; unsafe with dependence |
| **Stratified** | Classification, especially imbalanced | Preserve class (or class × group) proportions |
| **Grouped** | Repeated measures: patients, users, devices, documents, scenes, molecules/scaffolds | All items of a group in one split to avoid leakage |
| **Temporal** | Time-dependent prediction | Train on past, validate/test on later (rolling origin); never shuffle ([[Time Series Forecasting with ML]]) |
| **Spatial/domain-based** | Geographic or domain transfer | Block CV; hold out regions/domains |
| **Adversarial/extrapolation splits** | Test generalization to new conditions | Hold out novel scaffolds, classes, compositions |
| **Deduplicated** | Web data | Split by duplicate cluster ([[Duplicate and Near-Duplicate Detection]]) |

## Rules
1. Split **before** any fitted preprocessing, feature selection, target encoding or resampling ([[Data Leakage]]); use pipelines.
2. Mirror deployment: the validation/test relationship to training should match the relationship between production and training (e.g. future data, new users).
3. Fix the split (seed, saved IDs) for reproducibility ([[Reproducibility and Seed Variance]]); version splits ([[Dataset Documentation and Versioning]]).
4. Keep the test set untouched during development; refresh when adaptively overused ([[Benchmark Design and Test Set Reuse]]).
5. Report the split protocol with results.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Validation >> test | Selection on validation, or shift | Compare distributions | Fresh holdout |
| CV optimistic | Group/time leakage | Audit groups | Group/time splits |
| Rare class absent in a split | Small data, no stratification | Class counts | Stratify, merge, more data |

## Links
Related: [[Train-Validation-Test Gap Interpretation]], [[Leakage Detection]].
