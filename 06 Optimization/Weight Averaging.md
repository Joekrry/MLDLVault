---
tags: [optimization, averaging, generalization]
status: complete
---

# Weight Averaging

## Methods
| Method | Definition |
|---|---|
| Polyak-Ruppert averaging | Average iterates $\bar\theta_T=\frac1T\sum_t\theta_t$; asymptotically optimal rate for SGD in convex problems (Polyak and Juditsky 1992) |
| EMA | $\theta^{\text{EMA}}\leftarrow\beta\theta^{\text{EMA}}+(1-\beta)\theta$, $\beta$ from 0.99 to 0.99999; evaluate the EMA weights |
| SWA | Average weights from several late points with a constant or cyclical LR (Izmailov et al. 2018); recompute BN statistics afterwards |
| Model soups | Average fine-tuned models from the same pretrained init with different hyperparameters (Wortsman et al. 2022) |
| Checkpoint averaging | Average the last $k$ checkpoints |

## Why it works
SGD with a large LR bounces within a low-loss basin; the average sits nearer the center, with lower loss, reducing noise like a lower LR ([[Stochastic Gradient Descent]]). Averaging works only when iterates lie in the same linearly connected basin ([[Loss Landscape Geometry]]): true from a shared pretrained init or late in one run, false for independently trained from-scratch models without alignment.

## Practice
- EMA is nearly free and improves final accuracy and stability; evaluate EMA weights and checkpoint both.
- BatchNorm: recompute running statistics for averaged weights.
- With warmup-stable-decay schedules, averaging during the stable phase approximates decay ([[Learning Rate Schedules]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Averaged model much worse | Iterates in different basins | Loss along the interpolation | Average later, same trajectory |
| EMA lags | $\beta$ too large for run length | Window $1/(1-\beta)$ | Shorter window, warm up $\beta$ |
| Wrong BN statistics | Stale running stats | Eval vs train mode | Recompute |

## References
- Polyak and Juditsky (1992). Acceleration of stochastic approximation by averaging. SIAM J. Control Optim.
- Izmailov et al. (2018). Averaging weights leads to wider optima and better generalization. UAI.
- Wortsman et al. (2022). Model soups. ICML.

## Links
Related: [[Sharpness-Aware Minimization]], [[Early Stopping]].
