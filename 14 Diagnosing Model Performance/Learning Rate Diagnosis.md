---
tags: [diagnostics, optimization, learning-rate]
status: complete
---

# Learning Rate Diagnosis

The learning rate is the most sensitive hyperparameter and the most frequent cause of training failure. Diagnose it before touching architecture.

## Read the loss curve
| Pattern | Reading | Action |
|---|---|---|
| Loss rises, oscillates wildly, or goes NaN | LR too high | Lower by 3 to 10x ([[NaN and Inf Losses]]) |
| Loss falls smoothly but very slowly, no plateau reached | LR too low | Raise by 3 to 10x |
| Fast early drop, then noisy plateau well above achievable loss | LR too high late in training | Decay the LR ([[Learning Rate Schedules]]) |
| Loss falls, then jumps at the start of training | No warmup with adaptive optimizer | Add warmup |
| Training loss falls after every decay step | LR was limiting; schedule matters | Tune decay point and shape |

## LR range test
Start from a very small LR and increase it exponentially over a short run, plotting loss against LR (Smith 2017). Good peak LRs lie on the descending part, often about one order of magnitude below where the loss begins to rise or blow up. This is a heuristic starting point; see [[Learning Rate Selection]].

## Update-to-weight ratio
For each parameter tensor, track $\lVert\Delta\theta\rVert/\lVert\theta\rVert$ per step. A commonly cited rule of thumb is about $10^{-3}$; far below suggests too small an LR, far above too large. It is a heuristic and varies with optimizer and layer type ([[Update-to-Weight Ratio]]).

## Interactions
- **Batch size:** larger batches generally tolerate and need larger LRs; linear and square-root scaling rules are approximations that break at large batch ([[Large Batch Training]]).
- **Optimizer:** Adam-type optimizers have LR in parameter units, roughly independent of gradient scale; SGD LR depends on gradient scale ([[Adam and AdamW]]).
- **Weight decay and normalization:** with normalization layers the effective LR depends on weight norm, so decay and LR interact.
- **Warmup:** needed more for adaptive optimizers and deep transformers.

## Checks
Sweep LR on a log grid (e.g. factors of $\sqrt{10}$) with a short fixed budget; the optimum should be interior to the sweep. If the best value sits at an edge, extend the grid.

## References
- Smith (2017). Cyclical Learning Rates for Training Neural Networks. WACV.

## Links
Related: [[Loss Spikes and Instability]], [[Loss Not Decreasing]], [[Training Debugging Playbook]].
