---
tags: [diagnostics, gradients, optimization]
status: complete
---

# Gradient Pathology Diagnosis

## What to measure
Per-layer (or per-parameter-tensor) gradient norms $\lVert g_l\rVert_2$ and **relative** gradient scale $\lVert g_l\rVert/\lVert\theta_l\rVert$ at several steps (initialization, early, mid-training), plus global norm. Log in aggregate (mean/percentiles over steps), not a single batch.

## Healthy patterns
Gradient norms of similar order across layers (within roughly one to two orders of magnitude), no systematic monotone decay or growth with depth, global norm that decreases slowly and fluctuates with noise as training proceeds ([[Update-to-Weight Ratio]]).

## Pathologies
| Pattern | Likely cause | Check | Fix |
|---|---|---|---|
| Norm shrinks toward input layers (ratio $\ll10^{-3}$) | Vanishing gradients: saturating activations, deep plain stacks, small init | Layer-wise profile; activation saturation ([[Dead ReLUs and Saturated Units]]) | ReLU/GELU, He init, normalization, residual connections ([[Vanishing and Exploding Gradients]]) |
| Norm grows toward input or over time | Exploding gradients, recurrence, large LR | Global norm spikes, loss spikes | Clipping, init, lower LR ([[Gradient Clipping]]) |
| One layer has far larger/smaller norm | Scale mismatch (e.g. embeddings, output layer) | Per-layer table | Per-layer LR, init scaling |
| Zero gradients for some tensors | Detached graph, dead units, unused params | `p.grad is None` count | Fix wiring ([[Computational Graphs and Autodiff in Practice]]) |
| Gradient noise dominates | Small batch, noisy loss | Signal-to-noise: $\lVert\bar g\rVert^2$ vs variance across batches | Larger batch, smaller LR ([[Mini-batch and Batch Size Effects]]) |
| NaN/Inf gradients | Overflow, bad op | First bad step ([[NaN and Inf Losses]]) | Stable ops, loss scaling |

## Procedure
1. Gradient check a tiny model against finite differences ([[Gradient Checking]]).
2. Profile per-layer norms at init and after 100 steps.
3. Compare to a known-good configuration (e.g. smaller depth) to localize the layer.
4. Re-profile after each fix; change one factor at a time.

## Pitfalls
Raw gradient norm depends on loss scale, parameterization and batch normalization (scale-invariant weights have gradients inversely proportional to weight norm); compare relative to weight norms. Adaptive optimizers change effective step sizes, so large gradients do not directly mean large updates ([[Adam and AdamW]]).

## Links
Related: [[Activation and Gradient Monitoring]], [[Training Debugging Playbook]].
