---
tags: [optimization, batch-size]
status: complete
---

# Mini-batch and Batch Size Effects

## Trade-off
Larger batches reduce gradient noise (variance $\propto1/B$) and use hardware efficiently, but each step costs more and, beyond a point, gives diminishing returns per example processed.

## Critical batch size
McCandlish et al. (2018) define the gradient noise scale $\mathcal B_{\text{noise}}=\frac{\operatorname{tr}(\Sigma)}{\lVert G\rVert^2}$ ($G$ the true gradient, $\Sigma$ the per-example gradient covariance). Below roughly $\mathcal B_{\text{noise}}$, doubling the batch nearly halves the steps needed (perfect scaling); above it, returns diminish. $\mathcal B_{\text{noise}}$ grows as training proceeds and the true gradient shrinks, so late training tolerates larger batches.

## Learning-rate scaling
- **Linear scaling rule:** multiply $\eta$ by $k$ when the batch is multiplied by $k$ (Goyal et al. 2017), with warmup; motivated by the SGD update over $k$ small steps $\approx$ one step on a $k$-times larger batch when gradients change little.
- **Square-root scaling** is often used for adaptive optimizers (noise-based argument). Both are heuristics that fail past the critical batch size ([[Large Batch Training]]).

## Other effects
- BatchNorm statistics depend on per-device batch ([[Batch Normalization]]).
- Small batches add noise that can regularize; there is evidence that generalization differences at large batch can be largely removed by retuning LR and schedule (Shallue et al. 2019).
- Gradient accumulation emulates large batches without extra memory ([[Training Loop Anatomy]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Worse results after raising batch | LR not rescaled, no warmup | LR vs batch | Scale and warm up |
| No speedup from more devices | Beyond critical batch | Steps vs batch curve | Smaller batch |
| BN results change across hardware | Per-device batch changed | Local batch size | Sync BN, GroupNorm |

## References
- Goyal et al. (2017). Accurate, Large Minibatch SGD. arXiv:1706.02677.
- McCandlish et al. (2018). An Empirical Model of Large-Batch Training. arXiv:1812.06162.
- Shallue et al. (2019). Measuring the effects of data parallelism on neural network training. JMLR.

## Links
Related: [[Stochastic Gradient Descent]], [[Learning Rate Selection]], [[Batch Size and BatchNorm Pitfalls]].
