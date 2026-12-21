---
tags: [data, missing-data, imputation]
status: complete
---

# Missing Data

## Mechanisms (Rubin)
- **MCAR** (missing completely at random): missingness independent of data; complete-case analysis is unbiased (only less efficient).
- **MAR** (missing at random): missingness depends on observed variables only; likelihood-based and multiple-imputation methods are valid when conditioning on the observed predictors.
- **MNAR** (missing not at random): missingness depends on the unobserved value itself (high earners omit income); needs explicit modeling or sensitivity analysis; not testable from data alone.

## Approaches
| Method | Notes |
|---|---|
| Complete-case deletion | Biased unless MCAR; loses data |
| Mean/median/mode imputation | Shrinks variance, distorts correlations; fine as baseline for trees |
| **Missingness indicators** | Add binary flag per feature; lets models use missingness as signal (informative missingness) |
| Regression/kNN imputation | Uses relationships; underestimates uncertainty |
| **Multiple imputation** (MICE, Rubin) | Create $m$ imputed datasets with draws from the predictive distribution, analyze each, pool with Rubin's rules (within + between variance) |
| Model-based (EM, probabilistic PCA, GP, deep generative imputation) | ([[Expectation Maximization]], [[Probabilistic PCA and Factor Analysis]]) |
| Native handling | Gradient-boosted trees learn default directions ([[XGBoost LightGBM CatBoost]]) |
| Pattern-mixture/selection models, sensitivity analysis | For MNAR |

## ML-specific advice
Fit imputers on training data only ([[Data Leakage]]); impute inside cross-validation folds; keep missingness patterns consistent between training and serving ([[Production Degradation]]); evaluate imputation by masking observed values; do not impute the target; MNAR in labels (e.g. outcomes observed only for treated) is a selection problem ([[Data Collection and Sampling Bias]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Biased estimates after deletion | MAR/MNAR | Compare missing vs observed groups | Imputation, weighting |
| Overconfident intervals | Single imputation | Compare to multiple imputation | MICE |
| Serving errors | Different missing-value encoding | Schema checks | Consistent defaults |

## Links
Related: [[Feature Engineering]], [[Outliers and Robust Preprocessing]].
