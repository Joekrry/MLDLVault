---
tags: [diagnostics, capacity, generalization]
status: complete
---

# Capacity Probing

## Goal
Determine whether poor performance is due to insufficient capacity, optimization failure, or data limitations, by testing how well the model/optimizer can fit data of controlled difficulty.

## Experiments
1. **Fit a small subset / the full training set:** if the model cannot reach near-zero training loss on a small subset, capacity or optimization is inadequate ([[Underfitting Playbook]]).
2. **Random-label fitting** (Zhang et al. 2017): modern networks can fit random labels, showing that capacity exceeds the sample size; the time to fit increases with noise. If the model cannot fit random labels, it likely lacks capacity (or optimizes poorly) for the data size. Validation accuracy remains at chance ([[Overparameterization and Lottery Ticket]], [[Rademacher Complexity]]: fitting noise measures capacity).
3. **Scaling width and depth:** train several sizes and plot training and validation error vs parameters ([[Validation Curves]]): training error should fall as capacity increases; if validation improves with size, underfitting or capacity-limited; if it worsens or stays flat while training falls, variance-limited ([[Double Descent and Interpolation]]). Include data-size scaling to separate data from model limitation ([[Learning Curves]], [[Scaling Laws]]).
4. **Add capacity cheaply:** double width; if training loss falls substantially, optimization works and capacity was limiting.
5. **Synthetic tasks with known complexity** (e.g. parity, copying, lookups) to test architectures' representational limits.

## Interpretation
| Observation | Suggests |
|---|---|
| Cannot overfit small subset | Bug or severe optimization/capacity problem |
| Fits subset, not full data | Capacity limit or optimization time |
| Fits random labels fast | Capacity ample; regularization drives generalization |
| Larger models keep improving val | Capacity/data-limited regime (scaling) |
| Larger models overfit more | Need data/regularization |

## Pitfalls
Capacity is not parameter count ([[Capacity and Parameter Counting]]); optimization hyperparameters must be retuned with size; random-label fitting depends on training time and regularization; non-monotone behaviors near interpolation.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Cannot fit even 10 examples | Bug | [[Training Debugging Playbook]] |
| Fit requires huge epochs | Weak optimizer settings | LR/optimizer tuning |

## Links
Related: [[Sanity Checks for Models]], [[Bias-Variance Diagnosis in Practice]].
