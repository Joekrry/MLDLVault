---
tags: [diagnostics, numerical-stability, debugging]
status: complete
---

# NaN and Inf Losses

Once a NaN or Inf appears it propagates to every parameter through the next update, so the aim is to find the first bad step, not the step where training visibly broke.

## Locate the first bad step
1. Rerun deterministically ([[Reproducibility and Seed Variance]]) and save the batch index at which the loss first becomes non-finite.
2. Check for non-finite values in order: input batch, forward activations, loss, gradients, parameters. In PyTorch, `torch.autograd.set_detect_anomaly(True)` reports the operation that produced a NaN in the backward pass (slow; use only for debugging); forward hooks can check activations layer by layer.
3. Inspect whether the gradient norm grew over preceding steps (divergence) or was finite until a single step (a bad operation or a bad sample).

## Common causes
| Cause | Mechanism | Fix |
|---|---|---|
| Learning rate too high | Weights diverge, activations overflow | Lower LR, warmup, gradient clipping ([[Learning Rate Diagnosis]], [[Gradient Clipping]]) |
| $\log 0$, $0/0$, $\sqrt{x}$ at $x\le0$, division by tiny value | Unprotected numerics | Use fused stable ops (`log_softmax`, `BCEWithLogitsLoss`, log-sum-exp); add epsilon where the math allows |
| Bad data | NaN/Inf in inputs or targets, empty batch, all-masked attention row | Validate data; drop or fix samples |
| Exploding gradients | Deep or recurrent nets with large weights | Clipping, better init, normalization ([[Vanishing and Exploding Gradients]]) |
| fp16 overflow (max about 65504) | Activations or loss exceed range | Dynamic loss scaling, bf16, keep reductions in fp32 ([[Mixed Precision Failures]]) |
| Adam with tiny second moment | Large step when gradient suddenly changes | Raise $\epsilon$, lower $\beta_2$, clip ([[Adam and AdamW]]) |
| Variance parameter reaches 0 | Gaussian likelihood or normalization collapses | Parameterize through softplus or $\exp$ with a floor |

## Pitfalls
- Clipping or skipping steps with NaN gradients can mask a real bug. Log how often it happens.
- A NaN only on one device or at one batch size can come from a data shard or a padded tail batch.

## Links
Related: [[Loss Spikes and Instability]], [[Loss Not Decreasing]], [[Training Debugging Playbook]].
