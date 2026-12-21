---
tags: [optimization, stability]
status: complete
---

# Gradient Clipping

## Definitions
- **Norm clipping:** if $\lVert g\rVert>c$, set $g\leftarrow c\,g/\lVert g\rVert$, i.e. $g\min(1,c/\lVert g\rVert)$. Preserves direction (Pascanu et al. 2013). The norm is usually global over all parameters.
- **Value clipping:** clip each entry to $[-c,c]$; changes direction.
- **Adaptive clipping:** threshold relative to a running statistic, or per layer relative to weight norm (AGC, Brock et al. 2021).

## Why it helps
Near an exploding-gradient cliff the step $\eta g$ is huge; clipping bounds it. Under "$(L_0,L_1)$-smoothness", where curvature grows with the gradient norm ($\lVert\nabla^2f\rVert\le L_0+L_1\lVert\nabla f\rVert$), clipped gradient descent can converge faster than unclipped (Zhang et al. 2020). In RNNs it counters exploding gradients ([[Vanishing and Exploding Gradients]]).

## Practice
- Pick $c$ from logged gradient norms (around the median to 90th percentile of unclipped norms); 1.0 is a common value for transformers.
- Clip after unscaling when using loss scaling ([[Mixed Precision Failures]]).
- With Adam, clipping limits the damage of rare spikes to the second-moment estimate ([[Loss Spikes and Instability]]).
- Log the fraction of clipped steps.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Clipping on nearly every step | $c$ too small or LR too high | Clip fraction | Raise $c$, lower LR |
| Spikes persist | Cause is data or numerical | Per-batch replay | [[NaN and Inf Losses]] |
| Slower training | Over-clipped | Compare unclipped | Higher $c$ |
| NaN gradient norm | Non-finite values | Check before clipping | Skip step |

## References
- Pascanu, Mikolov and Bengio (2013). On the difficulty of training recurrent neural networks. ICML.
- Zhang et al. (2020). Why gradient clipping accelerates training. ICLR.
- Brock et al. (2021). High-performance large-scale image recognition without normalization. ICML.

## Links
Related: [[Learning Rate Diagnosis]], [[Adam and AdamW]].
