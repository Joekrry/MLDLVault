---
tags: [data, features, selection]
status: complete
---

# Feature Selection

Reduce the feature set to improve generalization, speed, interpretability and cost. Especially valuable when $p$ is large relative to $n$ ([[Sample Size and Dimensionality Heuristics]]).

## Families
| Family | Method | Notes |
|---|---|---|
| **Filter** | Score each feature independently: variance threshold, correlation, $\chi^2$, ANOVA $F$, mutual information ([[Mutual Information]]) | Fast, model-agnostic; ignores interactions and redundancy |
| **Wrapper** | Search subsets by model performance: forward selection, backward elimination, recursive feature elimination (RFE), genetic search | Captures interactions; expensive; overfits the selection criterion |
| **Embedded** | Selection during training: L1/lasso, elastic net ([[Lasso and Sparsity]]), tree importance, group lasso, sparse neural networks | Efficient |
| **Stability/ensemble** | Stability selection (frequency of selection across subsamples; Meinshausen and Bühlmann 2010), Boruta (compare to shadow features) | More reliable subsets |

## Cautions
- **Selection must be inside cross-validation.** Choosing features using all labels, then cross-validating, leaks the labels and gives severely optimistic estimates when $p\gg n$ ([[Data Leakage]], [[Cross-Validation]]).
- Correlated features: importance is split or unstable; selected set not unique ([[Multicollinearity]]).
- Importance measures: impurity-based is biased; use permutation or SHAP on held-out data ([[Random Forests]]).
- Selection changes error estimates and invalidates classical p-values after selection ([[Multiple Testing Corrections]]).
- Sometimes regularization alone beats explicit selection.

## Procedure
Remove constants/duplicates and obvious leaks → filter by simple criteria → embedded/wrapper search within nested CV → check stability across folds → validate on a holdout.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Selected features differ across folds | Instability, correlation | Selection frequency | Stability selection, group features |
| Performance drops on holdout | Selection overfit | Nested CV | Fewer candidates |
| Drops causally important variables | Predictive ≠ causal | Domain review | Domain-guided selection |

## Links
Related: [[Feature Engineering]], [[Principal Component Analysis]].
