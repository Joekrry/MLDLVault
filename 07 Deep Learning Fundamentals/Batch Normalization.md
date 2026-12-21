---
tags: [deep-learning, normalization]
status: complete
---

# Batch Normalization

## Intuition
Rescale each feature using statistics of the current mini-batch so that layer inputs stay in a well-behaved range, then let the network relearn any scale and shift it needs.

## Definition and setup
For a feature over a mini-batch $\{x_i\}_{i=1}^m$ (per channel for convolutions, over batch and spatial positions):
$$\mu_B=\tfrac1m\sum x_i,\quad\sigma_B^2=\tfrac1m\sum(x_i-\mu_B)^2,\quad\hat x_i=\frac{x_i-\mu_B}{\sqrt{\sigma_B^2+\epsilon}},\quad y_i=\gamma\hat x_i+\beta.$$
$\gamma,\beta$ are learned. During training, running averages $\mu_{\text{run}}\leftarrow(1-\rho)\mu_{\text{run}}+\rho\mu_B$ are tracked (same for variance); at evaluation these fixed statistics replace batch statistics, so the layer is a deterministic affine map (Ioffe and Szegedy 2015).

## Why it helps
The original claim, reduction of "internal covariate shift", is not supported by later evidence. Santurkar et al. (2018) find that BN makes the loss landscape smoother (better Lipschitz behavior of loss and gradients), enabling larger learning rates. BN also makes a layer's output invariant to the scale of its incoming weights, so the effective learning rate on those weights depends on their norm; this interacts with weight decay ([[Weight Decay in Deep Networks]]). Batch statistics add noise, giving a mild regularization effect.

## Hyperparameters and complexity
Momentum $\rho$ of the running statistics, $\epsilon$, placement (before or after activation), and zero-initializing $\gamma$ of the last BN in a residual branch ([[Residual Connections]]). Overhead is small; at inference BN can be folded into the preceding linear or convolution layer.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Good train, poor eval | Train/eval discrepancy: running stats differ from batch stats | Evaluate in train mode vs eval mode | Tune $\rho$; recompute stats; [[Batch Size and BatchNorm Pitfalls]] |
| Degradation at small batch | Noisy batch statistics | Batch size per device | [[Layer Norm RMSNorm Group Norm Instance Norm]] (GroupNorm), sync BN |
| Different results by batch composition | Examples interact through batch stats | Shuffle test | Eval mode, avoid batch-dependent layers |
| Fine-tuning drifts | Running stats updated on small shifted data | Freeze BN stats | Set BN to eval mode |
| Sequence models | Variable lengths, padding in statistics | Mask | Use LayerNorm |

## Pitfalls and caveats
Do not apply weight decay to $\gamma,\beta$ by default. In distributed training, per-device statistics differ from global ones unless synchronized. Statistics leak across examples in a batch, which matters for some self-supervised and contrastive setups.

## References
- Ioffe and Szegedy (2015). Batch Normalization. ICML.
- Santurkar et al. (2018). How does batch normalization help optimization? NeurIPS.

## Links
Related: [[Initialization Diagnosis]], [[Train-Test Mismatch]].
