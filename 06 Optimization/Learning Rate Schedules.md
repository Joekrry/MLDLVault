---
tags: [optimization, learning-rate, schedules]
status: complete
---

# Learning Rate Schedules

A schedule varies $\eta_t$ over training. High early LR makes fast progress; low late LR reduces noise and converges closer to a minimum ([[Stochastic Gradient Descent]]).

## Common schedules
| Schedule | Definition |
|---|---|
| Constant | $\eta_t=\eta_0$ |
| Step decay | Multiply by $\gamma$ (e.g. 0.1) at fixed epochs |
| Exponential | $\eta_t=\eta_0\gamma^t$ |
| Inverse-sqrt | $\eta_t\propto1/\sqrt t$ (with warmup; used in the original Transformer) |
| Cosine | $\eta_t=\eta_{\min}+\tfrac12(\eta_0-\eta_{\min})\big(1+\cos\frac{\pi t}{T}\big)$ (Loshchilov and Hutter 2017) |
| Linear decay | $\eta_t=\eta_0(1-t/T)$ |
| One-cycle | Warm up to a peak, then anneal far below the start (Smith and Topin 2019) |
| Warmup-stable-decay | Warmup, long constant phase, short final decay; allows flexible training length |
| Cyclic / warm restarts | Periodic resets of cosine or triangular cycles |

## Warmup
Linearly increase $\eta$ from near 0 over the first steps (hundreds to thousands). Needed because Adam's second-moment estimate and early gradients are unreliable, and because large-batch or deep transformer training diverges at full LR initially (Goyal et al. 2017; Liu et al. 2020 for RAdam argument). See [[Adam Variants]].

## Final decay
Annealing to a small LR typically gives a large drop in loss at the end (noise reduction). The decay horizon needs the total step budget known in advance for cosine/linear; warmup-stable-decay and weight averaging ([[Weight Averaging]]) avoid fixing it early.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Spike at start | No warmup | Early loss | Add warmup ([[Loss Spikes and Instability]]) |
| Plateau then drop at each step decay | LR limiting | Curves | Decay earlier or more smoothly |
| Early-stopped cosine run underperforms | Schedule assumes full length | Final LR | Complete decay, or switch schedule |
| Scheduler stepped at wrong cadence | Per-epoch vs per-step | Log LR | Fix `sched.step()` ([[Training Loop Anatomy]]) |

## References
- Loshchilov and Hutter (2017). SGDR: Stochastic Gradient Descent with Warm Restarts. ICLR.
- Smith and Topin (2019). Super-convergence. SPIE.

## Links
Related: [[Learning Rate Selection]], [[Learning Rate Diagnosis]].
