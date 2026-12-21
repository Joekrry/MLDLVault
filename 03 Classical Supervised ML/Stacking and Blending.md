---
tags: [supervised, ensembles, stacking]
status: complete
---

# Stacking and Blending

## Stacking
Train a **meta-learner** on the predictions of base models (Wolpert 1992). To avoid leakage, base predictions used to train the meta-learner must be **out-of-fold**: for $K$ folds, each example's base prediction comes from a model that did not see it ([[Cross-Validation]]). Test-time base predictions come from models trained on all data (or the average of fold models). The meta-learner is typically simple (regularized linear/logistic regression with non-negative weights, small GBM) to avoid overfitting.

## Blending
Simpler variant: hold out a validation split; base models trained on the rest, meta-learner fit on holdout predictions. Cheaper but wastes data and has noisier weights.

## Why it works
Combines diverse models whose errors partially cancel ([[Ensemble Diversity Theory]]); the meta-learner learns which model to trust where.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Stack looks great in CV, poor on test | Leakage: in-fold base predictions, tuning on same folds | Re-split pipeline audit ([[Leakage Detection]]) | Nested out-of-fold |
| No gain over best base | Highly correlated models | Prediction correlation | More diverse bases |
| Meta-learner overfits | Complex meta, small data | Weights, validation | Regularize, simpler meta |
| Distribution mismatch of base predictions train vs test | Different training sizes | Distribution of preds | Use fold models for test |

## Pitfalls
Using test data to choose ensemble members; temporal data needs forward-chaining folds ([[Time Series Forecasting Failure Modes]]); inference cost multiplies.

## Links
Related: [[Bagging and Variance Reduction]], [[Gradient Boosting]].
