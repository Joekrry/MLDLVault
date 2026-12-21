---
tags: [diagnostics, learning-rate, heuristic]
status: complete
---

# Update-to-Weight Ratio

## Definition
For a parameter tensor $\theta$ and the update $\Delta\theta$ applied in a step (learning rate times the optimizer's direction), the ratio $r=\frac{\lVert\Delta\theta\rVert}{\lVert\theta\rVert}$ (often reported as $\log_{10}r$ per layer). It measures how large each step is relative to the parameter scale, independent of gradient scale.

## Heuristic
Karpathy's rule of thumb (CS231n lecture notes; widely repeated, not re-sourced here and not from a published study): around $10^{-3}$ per step is a sensible regime for many networks; $\ll10^{-3}$ suggests too small a learning rate (parameters barely move), $\gg10^{-2}$ suggests too large. It is a heuristic: appropriate values vary with optimizer, layer type, normalization, batch size and training stage; weights in normalized layers can tolerate different ratios because outputs are scale invariant ([[Batch Normalization]], [[Weight Decay in Deep Networks]]).

## Use
Track $\log_{10}r$ for each layer through training: expect similar values across layers (the lines roughly parallel), decreasing as the learning rate decays. A layer far below the others learns slowly (initialization or per-layer LR issue); far above is unstable. With Adam, per-coordinate update magnitudes are about $\eta$ regardless of gradient scale, so the ratio $\approx\eta\sqrt{n_{params}}/\lVert\theta\rVert$ ([[Adam and AdamW]]).

## Procedure
1. Log $\lVert\Delta\theta\rVert/\lVert\theta\rVert$ per tensor each $k$ steps.
2. If all layers are low: raise LR (or fix scale); if erratic or large: lower LR/warm up ([[Learning Rate Diagnosis]]).
3. If one layer is an outlier, check its initialization and learning-rate multiplier.

## Pitfalls
Parameters initialized near zero (biases) produce huge ratios without being a problem; the ratio of tensors vs total; exclude biases/norm scales or interpret separately. It does not detect poor directions, only step size.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Ratio $\sim10^{-5}$ everywhere | LR too small | Increase LR |
| Ratio $\sim10^{-1}$, loss unstable | LR too large | Lower LR |
| One layer inconsistent | Init/LR multiplier | Per-layer tuning |

## Links
Related: [[Activation and Gradient Monitoring]], [[Gradient Pathology Diagnosis]].
