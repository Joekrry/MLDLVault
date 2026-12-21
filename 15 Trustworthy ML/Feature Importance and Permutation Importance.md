---
tags: [trustworthy-ml, interpretability, importance]
status: complete
---

# Feature Importance and Permutation Importance

## Model-specific importances
Linear models: standardized coefficients (valid only with comparable scales and low collinearity; [[Multicollinearity]]). Trees: impurity-based (mean decrease in impurity): fast but biased toward continuous/high-cardinality features and computed on training data ([[Random Forests]]); split counts/gain in boosting.

## Permutation importance
Breiman (2001), Fisher et al. (2019) "model reliance": measure the increase in loss when a feature's values are **randomly shuffled** in held-out data, breaking its link to the target:
$$\text{PI}_j=\mathbb E\big[L(f,X^{(\pi_j)},y)\big]-L(f,X,y).$$
Model-agnostic, uses a fitted model, reflects the feature's use for prediction on that data. Repeat shuffles for variance estimates; compute on a validation set (not training, which rewards overfit features) ([[Confidence Intervals for Metrics]]).

## Pitfalls
- **Correlated features:** shuffling one creates unrealistic combinations (off-manifold inputs) where the model extrapolates; importance of a redundant pair is split or underestimated (each looks unimportant since the other substitutes). Remedies: group correlated features and permute together, conditional permutation, drop-column (refit) importance, Shapley-based methods ([[SHAP and Shapley Values]]).
- Importance is **not causal** and says nothing about direction or shape; it depends on the model and data ([[Causal Inference Basics]]).
- Importance of a feature the model uses poorly versus a feature that matters in reality can differ; unstable for noisy models; interactions are attributed ambiguously.
- Importance computed on a biased validation set inherits the bias.
- **Drop-column importance** (retrain without the feature) answers a different question: information not available elsewhere; expensive.

## Use
Debugging (unexpected top features may signal leakage; [[Leakage Detection]]), feature selection ([[Feature Selection]]), communication, auditing sensitive features.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Correlated features both ~0 | Redundancy masking | Group permutation | Grouped/conditional importance |
| Importance of ID-like features high | Memorization/leak | Holdout evaluation | Remove, group splits |
| Large variance across shuffles | Few validation samples | Repeats | More data/repeats |

## Links
Related: [[Partial Dependence and ICE]], [[Interpretability Overview]].
