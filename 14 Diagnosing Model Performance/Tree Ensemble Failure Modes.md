---
tags: [diagnostics, trees, failure-modes]
status: complete
---

# Tree Ensemble Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Boosting overfit** | Too many trees/deep trees fit noise; noisy labels get memorized | Validation loss vs number of trees ([[Early Stopping]]) | Early stopping, shrinkage, shallow trees, subsampling, regularization ([[Gradient Boosting]]) |
| **Extrapolation failure** | Piecewise-constant: predictions plateau outside the training range | Predict on inputs beyond training range; time trends | Detrend/model trend separately, linear leaves/linear trees, features as differences |
| **Categorical leakage via target encoding** | Encoding computed with the row's own label | Large gap CV vs holdout | Out-of-fold/ordered target statistics ([[XGBoost LightGBM CatBoost]], [[Leakage Detection]]) |
| **High-cardinality ID bias** | Splits on IDs memorize training rows | Feature importance dominated by IDs | Drop IDs, frequency encoding, regularization |
| **Biased impurity importance** | MDI favors continuous/high-cardinality features, computed on training data | Compare with permutation importance ([[Random Forests]]) | Permutation/SHAP importance on holdout |
| **Correlated features** | Importance diluted/split; permutation creates unrealistic data | Grouped importance | Group features, conditional importance |
| **Poor probability calibration** | Averaged leaf frequencies; boosting pushes to extremes | Reliability diagram ([[Calibration Failures]]) | Calibrate |
| **Instability** | Small data changes alter tree structure | Variance across seeds/bootstraps | Bagging, more trees |
| **Class imbalance** | Majority-dominated splits | Per-class metrics | Class weights, tuned thresholds ([[Class Imbalance Failure Modes]]) |
| **Distribution shift sensitivity** | Hard splits with thresholds, no smooth extrapolation | Drift monitoring | Retraining, monotonic constraints |
| **Feature-engineering gaps** | Can't easily learn ratios/linear combos of features | Residual structure | Engineer interactions, rotations |
| **Missing value handling mismatch** | Different default direction between train/serve | Train-serve checks | Consistent pipeline ([[Train-Test Mismatch]]) |
| **Leaf-wise growth overfit (LightGBM)** | Unbalanced deep trees on small data | `num_leaves` vs data | Limit leaves, min data per leaf |

## Diagnostic workflow
Plot validation curves vs trees/depth/learning rate; compare with a linear model baseline; audit feature importance (permutation) and encodings; test extrapolation on shifted ranges; check calibration.

## Links
Related: [[Decision Trees]], [[Deep Learning for Tabular Data]].
