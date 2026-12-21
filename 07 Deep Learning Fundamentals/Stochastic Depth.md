---
tags: [deep-learning, regularization, residual-networks]
status: complete
---

# Stochastic Depth

## Idea
During training, randomly skip entire residual branches so that the network trains at a random shorter depth; at test time use the full depth (Huang et al. 2016). The identity skip connection makes this possible ([[Residual Connections]]).

## Mechanics
For block $l$: $x_{l+1}=x_l+b_l\,F_l(x_l)$, with $b_l\sim\text{Bernoulli}(p_l)$. Survival probability usually decays linearly with depth, from 1 at the first block to $p_L$ (for example 0.5) at the last. At test time, scale the branch output by $p_l$ (or equivalently scale during training by $1/p_l$, as in "DropPath" implementations) so expected activations match.

## Effects
- Regularizes and acts like an ensemble of networks of different depth.
- Shortens the expected training depth, reducing compute and improving gradient flow.
- Standard in modern vision and transformer recipes (with rates growing with model size).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Underfitting | Drop rate too high | Training loss ([[Underfitting Playbook]]) | Lower max drop rate |
| Eval mismatch | Missing rescaling at inference | Mode and scaling | Verify train/eval equivalence |
| Little effect in shallow nets | Few blocks | Compare | Drop only deep stages |
| Batch-level vs sample-level drop confusion | Mask shared across batch | Implementation | Per-sample masks |

## Links
Related: [[Dropout and Variants]], [[Overfitting Playbook]].

## References
- Huang et al. (2016). Deep Networks with Stochastic Depth. ECCV.
