---
tags: [supervised, ensembles, trees]
status: complete
---

# Random Forests

## Algorithm
Bagged decision trees ([[Bagging and Variance Reduction]]) with **random feature subsets** at each split: consider only $m_{try}$ randomly chosen features (typically $\sqrt d$ for classification, $d/3$ for regression) (Breiman 2001). Trees are grown deep (low bias). Randomizing features lowers the correlation $\rho$ between trees, reducing the $\rho\sigma^2$ floor of the ensemble variance ([[Expectation Variance and Covariance]]).

## Properties
- Strong default for tabular data, little tuning, handles mixed features, nonlinear interactions, robust to outliers in features, parallel training.
- OOB error as built-in validation; proximity measures.
- Generalization error bounded in terms of tree strength and correlation (Breiman 2001); consistent under conditions.
- Prediction by averaging cannot extrapolate beyond training targets.

## Feature importance
**Impurity-based (MDI):** total impurity decrease from splits on a feature; biased toward high-cardinality and continuous features, and computed on training data. **Permutation importance:** drop in OOB/validation score when a feature is shuffled; better but misleading with correlated features (shuffling creates unrealistic samples; importance splits among correlated features) ([[Hypothesis Testing and p-values]] caveats). SHAP-based alternatives need care. Importance does not imply causal effect.

## Hyperparameters
Number of trees (more is better, diminishing), $m_{try}$, min samples per leaf/max depth (regularize noisy data), class weights.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Miscalibrated probabilities | Averaging of leaf frequencies | Reliability diagram ([[Calibration]]) | Calibrate |
| Poor on sparse/high-dim text | Few informative features per split | Compare linear | Linear models |
| Importance dominated by ID/noisy continuous | MDI bias | Use permutation | Remove |
| Large model size | Deep trees × many | Memory | Limit depth, leaves |

## Links
Related: [[Gradient Boosting]], [[Tree Ensemble Failure Modes]].
