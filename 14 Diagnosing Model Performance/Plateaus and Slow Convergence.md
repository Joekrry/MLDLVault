---
tags: [diagnostics, optimization, convergence]
status: complete
---

# Plateaus and Slow Convergence

## Types
- **Early plateau at the chance loss, then sudden drop** (common in transformers and algorithmic tasks): the network learns a trivial predictor first, then a feature/circuit "clicks"; may last thousands of steps; related to saddles and symmetry breaking.
- **Loss stuck without escaping:** dead units, vanishing gradients, bad initialization ([[Loss Not Decreasing]]).
- **Slow steady decrease:** ill-conditioning, too-small LR, noise-dominated updates.
- **Late plateaus** in validation while training loss falls: overfitting, not an optimization problem ([[Overfitting Playbook]]).

## Causes
1. **Saddles and flat regions:** gradients near zero; noise and momentum escape eventually; Hessian has near-zero eigenvalues ([[Loss Landscape Geometry]]).
2. **Ill-conditioning:** wide Hessian spectrum, large condition number: rate depends on $\kappa$ ([[Convergence Rates]]); unscaled inputs/targets worsen it.
3. **Learning rate:** too small to make progress; schedule decays too early ([[Learning Rate Schedules]]).
4. **Gradient noise** larger than signal at large LR; batch too small ([[Mini-batch and Batch Size Effects]]).
5. **Capacity/optimization mismatch:** poor architecture trainability (no residuals/normalization).
6. **Loss-landscape features of the task** (e.g. grokking-type delayed generalization with weight decay).

## Diagnosis and remedies
| Check | Interpretation | Fix |
|---|---|---|
| Gradient norm tiny | Vanishing/saddle | Init, normalization, residuals, larger LR |
| Gradient norm moderate but loss flat | Noise or curvature | Larger batch, LR schedule, optimizer change |
| Standardize inputs/targets | Conditioning | Normalize |
| Compare optimizers (SGD+momentum vs Adam) | Preconditioning needs | Adam/Shampoo ([[Preconditioned Optimizers]]) |
| LR sweep | LR-limited | Raise LR with warmup |
| Larger/wider model | Optimization easier in wide nets | Widen |
| Curriculum/pretraining | Hard objective | Easier subtasks |

Warm restarts or a temporary LR increase can kick the iterate out of a flat region; momentum helps through flat valleys ([[Momentum and Nesterov]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Plateau then abrupt improvement | Delayed feature learning | Patience, longer training |
| Plateau at chance forever | Bug (labels, wiring) | [[Training Debugging Playbook]] |

## Links
Related: [[Learning Rate Diagnosis]], [[Gradient Pathology Diagnosis]].
