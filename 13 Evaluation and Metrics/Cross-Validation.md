---
tags: [evaluation, model-selection, resampling]
status: complete
---

# Cross-Validation

## Idea
Estimate generalization error by repeatedly training on part of the data and testing on the rest. In $k$-fold CV, split into $k$ folds; for each fold, train on the other $k-1$ and test on it; average the $k$ scores.
$$\widehat{\text{Err}}_{CV}=\frac1k\sum_{j=1}^k\frac1{|F_j|}\sum_{i\in F_j}L\big(y_i,\hat f^{-F_j}(x_i)\big).$$

## Choices
- $k$ trades bias against variance and cost: small $k$ trains on less data (pessimistic estimate); $k=5$ or $10$ is the usual compromise; leave-one-out is nearly unbiased but costly and can have high variance for unstable learners.
- **Stratified:** preserve class proportions per fold; use for classification, especially imbalanced.
- **Group:** keep all samples of one group (patient, user, session, document) in one fold; required whenever samples within a group are correlated.
- **Time series:** use forward chaining (train on past, test on later block) with a gap if features look back; never shuffle ([[Time Series Forecasting Failure Modes]]).
- **Repeated CV** with different splits reduces split noise.

## Nested CV
If CV is used to select hyperparameters, the selected score is optimistically biased. Use an outer loop for performance estimation and an inner loop for selection; the inner loop sees only the outer training portion.

## Leakage rules
Every data-dependent step (scaling, imputation, feature selection, target encoding, oversampling) must be fitted inside each training fold only; use a pipeline. See [[Leakage Detection]] and [[Train-Test Mismatch]].

## Uncertainty
Fold scores are correlated because training sets overlap, so the naive standard error of the mean underestimates uncertainty. Bengio and Grandvalet (2004) show no unbiased estimator of the variance of $k$-fold CV exists. See [[Statistical Comparison of Models]].

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| CV score much better than held-out test | Leakage, group overlap, time overlap | Audit pipeline; group structure | Group or time split |
| High variance across folds | Small data, rare classes | Per-fold scores | Stratify, repeat |
| Selected model disappoints | Selection bias | Compare nested vs plain | Nested CV |

## References
- Bengio and Grandvalet (2004). No unbiased estimator of the variance of K-fold cross-validation. JMLR.

## Links
Related: [[Validation Curves]], [[Train-Validation-Test Gap Interpretation]].
