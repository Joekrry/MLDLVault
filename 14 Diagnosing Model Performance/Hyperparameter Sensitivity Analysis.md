---
tags: [diagnostics, hyperparameters, experiments]
status: complete
---

# Hyperparameter Sensitivity Analysis

## Goal
Learn which hyperparameters matter, how strongly, and how they interact, to focus tuning and judge robustness of conclusions.

## Methods
- **One-at-a-time sweeps** around a baseline (log-scale for LR, weight decay, $\epsilon$): cheap but blind to interactions ([[Validation Curves]]).
- **Random search + analysis:** sample all hyperparameters jointly (Bergstra and Bengio 2012: random beats grid because few dimensions matter), then analyze with scatter plots of score vs each parameter, parallel-coordinates plots, and correlation or rank-based importance ([[Hyperparameter Optimization]]).
- **Importance estimators:** fANOVA (functional ANOVA on a random-forest surrogate decomposing variance into main effects and interactions; Hutter et al. 2014), permutation importance on a surrogate, Sobol indices for global sensitivity, SHAP on surrogate models.
- **Interaction probes:** two-dimensional grids for known coupled pairs: LR × batch size/warmup, LR × weight decay, learning rate × $\beta_2$, width × LR ([[Learning Rate Diagnosis]], [[Weight Decay in Deep Networks]], [[Mini-batch and Batch Size Effects]]).
- **Robustness:** performance spread over reasonable ranges; sharpness of the optimum.

## Practical findings (typical)
Learning rate is usually the dominant hyperparameter, followed by schedule/warmup, batch size and weight decay; architecture-width effects and optimizer betas matter in transformers; many others are second-order. Optima shift with scale ([[Scaling Laws]], $\mu$P transfer, [[Weight Initialization]]).

## Reporting
State the search space and budget, report distribution of results over trials (not only the best), include seed variance ([[Reproducibility and Seed Variance]]), and give the sensitivity of the final choice. Compare methods with equal tuning budgets (best-of-$n$ curves vs budget).

## Pitfalls
Importance measured around a bad region is misleading; tuning many hyperparameters on the validation set overfits it ([[Benchmark Design and Test Set Reuse]]); conditional hyperparameters; correlation between parameters confounds importance; noisy objective.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Results unreproducible by others | Narrow tuned optimum | Report sensitivity, robust settings |
| Method A beats B only at B's defaults | Unequal tuning | Equal budget tuning |
| Optimum at search boundary | Space too narrow | Widen |

## Links
Related: [[Ablation Studies]], [[Learning Rate Selection]].
