---
tags: [diagnostics, optimization, stability]
status: complete
---

# Loss Spikes and Instability

Training loss jumps up suddenly, then recovers (a spike) or fails to (divergence). Spikes are common in large transformer training and with adaptive optimizers.

## Mechanisms
- **Learning rate too high** for the current curvature: steps overshoot. The edge-of-stability literature (Cohen et al. 2021) observes that full-batch gradient descent trains at sharpness near $2/\eta$, so instability is intrinsic at large LR.
- **Adam second-moment lag.** If gradients are tiny for a while, $v_t$ becomes small; a sudden large gradient then gives a step far larger than $\alpha$ ([[Adam and AdamW]]). With $\beta_2$ near 1, $v$ adapts slowly.
- **Data outliers or bad batches:** corrupted samples, extreme-length sequences, label errors.
- **Numerical issues:** low precision overflow or loss of precision in attention logits or softmax ([[Mixed Precision Failures]]).
- **Architecture-level:** growth of attention logits or output norms ([[Transformer Failure Modes]]).

## Diagnose
| Check | Reads as |
|---|---|
| Plot loss together with gradient norm and update-to-weight ratio ([[Update-to-Weight Ratio]]) | Gradient-norm spike just before the loss spike points to optimization instability |
| Log the batch indices at spikes; replay them | Same batch spikes again at a different time: data. Different batch each time: optimization |
| Compare behavior across seeds and LR | Spikes that vanish at lower LR indicate an LR/curvature issue |
| Per-layer norms ([[Activation and Gradient Monitoring]]) | Locates the layer that blows up |

## Remedies
1. Lower the peak learning rate, or add or lengthen warmup ([[Learning Rate Diagnosis]]).
2. Gradient clipping by global norm ([[Gradient Clipping]]).
3. Lower Adam $\beta_2$ (e.g. 0.95) or raise $\epsilon$.
4. Normalization or architecture changes that bound activation growth; stable softmax and attention-logit control.
5. Skip or filter offending batches; restart from a checkpoint before the spike with different data order.

## Pitfalls
- Clipping that triggers on most steps means the learning rate is effectively set by the clip, not by the schedule.
- Small spikes that fully recover are often harmless; persistent loss increase after a spike is not.

## References
- Cohen et al. (2021). Gradient Descent on Neural Networks Typically Occurs at the Edge of Stability. ICLR.

## Links
Related: [[NaN and Inf Losses]], [[Loss Not Decreasing]], [[Training Debugging Playbook]].
