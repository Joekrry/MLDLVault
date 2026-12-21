---
tags: [optimization, batch-size, distributed]
status: complete
---

# Large Batch Training

## Motivation
Large batches enable data parallelism; fewer sequential steps reduce wall-clock time if per-step time does not grow ([[Mini-batch and Batch Size Effects]]).

## Generalization gap
Keskar et al. (2017) observed worse test accuracy at large batch and attributed it to sharp minima. Later work (Hoffer et al. 2017; Goyal et al. 2017; Shallue et al. 2019) shows much of the gap comes from too few updates and untuned LR or schedule: with proper LR scaling, warmup and enough epochs, accuracy can be maintained up to a model- and dataset-dependent critical size.

## Recipe
1. Scale the LR with batch (linear for SGD, often square-root for Adam) as a starting point.
2. Linear warmup over several epochs.
3. Handle normalization statistics per device; consider sync or ghost batch norm.
4. Layer-wise adaptive methods (LARS, LAMB) for very large batches ([[Adam Variants]]).
5. Zero-init the last BN scale in residual branches ([[Residual Connections]]); no weight decay on biases and norm parameters.
6. Tune schedule and training length instead of fixing epochs.

## Limits
Beyond the critical batch size, extra examples per step add little ([[Mini-batch and Batch Size Effects]]). Larger LRs needed at large batch hit stability limits ([[Edge of Stability]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Early divergence | LR too high, no warmup | Early loss | Warmup, lower peak |
| Final accuracy below small-batch | Too few steps | Step count | Train longer, retune LR |
| Speedup far from linear | Communication or beyond critical batch | Throughput; steps to target | Smaller batch |

## References
- Goyal et al. (2017). Accurate, large minibatch SGD: training ImageNet in 1 hour. arXiv:1706.02677.
- Hoffer, Hubara and Soudry (2017). Train longer, generalize better. NeurIPS.
- Keskar et al. (2017). On large-batch training for deep learning. ICLR.

## Links
Related: [[Learning Rate Schedules]], [[Flat versus Sharp Minima]], [[Distributed Training]].
