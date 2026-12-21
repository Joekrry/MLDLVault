---
tags: [architectures, transformers, normalization]
status: complete
---

# Pre-LN versus Post-LN

## Definitions
- **Post-LN** (original Transformer): $x_{l+1}=\text{LN}(x_l+\text{Sublayer}(x_l))$.
- **Pre-LN**: $x_{l+1}=x_l+\text{Sublayer}(\text{LN}(x_l))$, with a final LN before the output head.

## Gradient scale
Xiong et al. (2020) show that for Post-LN at initialization the expected gradient norm of parameters near the output layer is large (scales with depth) while earlier layers get smaller gradients, so large learning rates are unstable and **warmup is essential**; Pre-LN keeps gradient norms roughly uniform across layers, allowing training without warmup or with larger LR. Pre-LN creates a clean identity path from output to input in the residual stream ([[Residual Connections]], [[Layer Norm RMSNorm Group Norm Instance Norm]]).

## Trade-offs
Pre-LN: more stable, easier to scale to deep models; but the residual stream norm grows with depth and later layers contribute relatively less ("representation collapse" of upper layers); final quality sometimes slightly worse than a well-tuned Post-LN. Post-LN can reach better performance at moderate depth when carefully tuned.
**Hybrids:** DeepNorm (Wang et al. 2022: Post-LN with scaled residual and initialization for 1000-layer transformers), sandwich/peri-LN (norm before and after sublayer), QK-norm, ResiDual, Pre-LN with scaled initialization ([[Weight Initialization]]). Large language models almost universally use Pre-LN (with RMSNorm).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Post-LN diverges at start | No warmup | Early loss | Warmup, lower LR |
| Pre-LN activations grow with depth | Residual accumulation | Norm per layer | Scale branches, final norm |
| Deep layers contribute little | Pre-LN dilution | Layer ablation | Hybrid norms |

## Links
Related: [[Transformer Encoder-Decoder]], [[Learning Rate Schedules]].
