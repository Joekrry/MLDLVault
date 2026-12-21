---
tags: [optimization, learning-rate]
status: complete
---

# Learning Rate Selection

## Why it dominates
The learning rate sets the step scale; most other hyperparameters have smaller effect. Optimal values span orders of magnitude across models, optimizers and batch sizes.

## Procedure
1. **LR range test** (Smith 2017): increase $\eta$ exponentially over a short run; pick a value somewhat below where loss starts to rise rapidly. Heuristic, as the loss curve at one stage is not the whole run.
2. **Log-scale sweep:** grid factors of about 3 over a fixed short budget, then refine. The optimum should be interior ([[Learning Rate Diagnosis]]).
3. Tune jointly with the schedule and warmup ([[Learning Rate Schedules]]); a peak LR is only meaningful with its schedule.
4. Re-tune after changing batch size, optimizer, width or depth.

## Typical ranges (starting points, not rules)
| Setting | Peak LR |
|---|---|
| SGD + momentum, CNN, batch 256 | around 0.1 |
| Adam/AdamW, small networks | $10^{-4}$ to $10^{-3}$ |
| Adam, transformer pretraining | $10^{-4}$ to $10^{-3}$, falling with model width |
| Fine-tuning pretrained models | $10^{-5}$ to $10^{-4}$ |

## Scaling with width and batch
Optimal LR for standard parameterization shrinks with width; $\mu$P is designed to make it transfer across widths ([[Weight Initialization]]). With batch size, see [[Mini-batch and Batch Size Effects]].

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Best LR at sweep edge | Range too narrow | Sweep plot | Extend grid |
| LR good on short runs, bad on long | Short-horizon bias favors large LR early | Longer confirmation | Validate at full length |
| Sensitive to seed | LR near stability edge | Variance across seeds | Pick slightly lower |

## References
- Smith (2017). Cyclical Learning Rates. WACV.

## Links
Related: [[Gradient Descent]], [[Hyperparameter Optimization]], [[Training Debugging Playbook]].
