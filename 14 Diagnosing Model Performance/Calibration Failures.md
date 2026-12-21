---
tags: [diagnostics, calibration, uncertainty]
status: complete
---

# Calibration Failures

See [[Calibration]] for definitions and methods; this note is the diagnostic procedure.

## Diagnose
1. **Reliability diagram** on held-out data: bin predicted confidence, plot accuracy per bin; curve below the diagonal means **overconfident**, above means **underconfident**. Use equal-mass bins when predictions cluster near 1; include bin counts and intervals.
2. **Scores:** ECE (binning-dependent, report the scheme), NLL and Brier (proper, [[Probabilistic Scoring Rules]]), per-class and per-group calibration ([[Subgroup Performance Gaps]]).
3. **Check which split:** calibration is usually measured in-distribution; also test on shifted data ([[Distribution Shift Detection]]).
4. **Separate calibration from discrimination:** AUC/accuracy unchanged by monotone recalibration ([[ROC and AUC]]).

## Common causes
| Pattern | Cause | Fix |
|---|---|---|
| Overconfident | Overparameterized nets trained to near-zero loss, no regularization, long training with cross-entropy; NLL rising while accuracy flat (Guo et al. 2017) | Temperature scaling, label smoothing, ensembles, weight decay, early stopping |
| Underconfident | Heavy regularization, mixup/label smoothing, ensembling, bagged trees averaging | Recalibrate (temperature $<1$) |
| Miscalibrated tails | Boosted trees, SVM scores (not probabilities) | Platt/isotonic |
| Good in-distribution, bad under shift | Covariate shift | Recalibrate on target data, uncertainty-aware methods ([[Overconfidence and OOD Behavior]]) |
| Calibration differs by group | Data imbalance | Group-wise calibration |
| Reweighted/resampled training | Prior distortion | Prior correction ([[Class Imbalance Failure Modes]]) |

## Fixes
Fit a recalibration map on a held-out calibration set (not the training set and not the final test set): temperature scaling (1 parameter, preserves ranking), Platt scaling, isotonic regression (needs ample data), histogram binning, Dirichlet calibration for multiclass. Re-check after changing the model, data or threshold. Evaluate on a separate test set.

## Pitfalls
ECE with few samples is biased; improving ECE by binning tricks; calibrated probabilities are not accurate decisions; label noise affects calibration estimates.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Confidence 99% but accuracy 80% | Overfit, overconfident | Temperature scaling |
| Temperature fitted on val, test miscalibrated | Shift or overfitting temp | Larger calibration set |

## Links
Related: [[Confusion Matrix and Thresholding]], [[Bayesian Neural Networks]].
