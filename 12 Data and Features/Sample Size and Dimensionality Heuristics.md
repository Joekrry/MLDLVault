---
tags: [data, sample-size, heuristics]
status: complete
---

# Sample Size and Dimensionality Heuristics

Rules of thumb are starting points; actual needs depend on signal strength, noise, model class and effect size.

## Common heuristics
| Rule | Context | Limits |
|---|---|---|
| **10 events per variable** (EPV) | Logistic/Cox regression (Peduzzi et al. 1996) | Not universal; overfitting and optimism can persist; modern guidance (Riley et al.) computes minimum sample size from expected shrinkage, outcome prevalence and $R^2$ |
| $n\ge5$–10 per parameter | Linear regression | Heuristic; depends on $R^2$ |
| $n\gg p$ | Classical statistics | Regularized and overparameterized methods work with $p\ge n$ ([[Double Descent and Interpolation]]) |
| Images: ~1000 per class from scratch; far fewer with pretraining | Deep learning | Transfer learning changes requirements ([[Transfer Learning]]) |
| Validation/test: enough for the needed metric precision | Evaluation | $\text{SE}\approx\sqrt{p(1-p)/n}$ ([[Confidence Intervals for Metrics]]) |
| Neural scaling | Loss decreases as power law in data | ([[Scaling Laws]]) |
| Power analysis | Experiments | ([[Statistical Power and Sample Size]]) |

## Dimensionality
Sample complexity grows with effective dimension: parametric: $\propto d/\varepsilon^2$ for generalization ([[VC Dimension]]); nonparametric: exponential in dimension ([[Curse of Dimensionality]]); sparse models: $n\gtrsim s\ln(p/s)$ for $s$ relevant features ([[Lasso and Sparsity]], [[Sparse Coding and Dictionary Learning]]); low intrinsic dimension reduces requirements ([[Manifold Hypothesis]]).

## Empirical approach
Use **learning curves**: train on increasing fractions of the data and extrapolate validation error ([[Learning Curves]], [[Establishing Baselines and Bayes Error Estimates]]): if the curve is still falling, more data helps; if converged with a gap to the target, change model/features. Power-law fits $\varepsilon(n)=\varepsilon_\infty+an^{-b}$ with caution. Cross-validation variance indicates data adequacy ([[Cross-Validation]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Model overfits despite rule satisfied | Rule too optimistic | Learning curves, regularization |
| Unstable CV scores | Small evaluation set | More data, repeated CV |
| Too many features for data | $p\gg n$ | Selection/regularization ([[Feature Selection]]) |

## Links
Related: [[Supervised Learning Formalism]], [[Train Validation Test Splits]].
