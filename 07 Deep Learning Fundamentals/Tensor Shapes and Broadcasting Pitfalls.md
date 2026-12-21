---
tags: [deep-learning, debugging, numerics]
status: complete
---

# Tensor Shapes and Broadcasting Pitfalls

Broadcasting aligns shapes from the trailing dimension and expands size-1 axes. It is convenient and a major source of silent bugs: the code runs, but computes the wrong thing.

## Rules
Two shapes are compatible if, aligning from the right, each pair of dimensions is equal or one is 1 (a missing leading dimension counts as 1). The result takes the larger size per axis.

## Classic bugs
| Bug | Example | Consequence |
|---|---|---|
| Prediction $(n,)$ minus target $(n,1)$ | `(pred - y)` | Result $(n,n)$; loss averages $n^2$ differences |
| Wrong axis for softmax/mean | `softmax(x, dim=0)` instead of class dim | Normalizes over batch |
| Mask shape | Mask $(n,)$ applied to $(n,T)$ | Aligns with $T$ axis, not batch |
| Bias addition | Bias $(d,)$ added to $(d,n)$ tensor | Error or wrong alignment if $d=n$ |
| `view`/`reshape` mixing dims | Flatten order wrong | Features and batch scrambled |
| Channel-first vs channel-last | NCHW vs NHWC | Wrong axes normalized/convolved |
| Scalar vs tensor reductions | `mean` over all dims | Hides per-example losses |
| Integer division, dtype | Labels as float, indices as int | Silent casting, wrong loss |

## Defensive practice
- Assert shapes at module boundaries and name axes in comments or with named-axis tools.
- Use unusual sizes (batch 3, features 5, sequence 7) in tests so accidental alignments fail.
- Check that changing batch size does not change per-example outputs (in eval mode).
- Verify the loss on a hand-computed tiny example and that the initial loss matches $\ln C$ ([[Training Debugging Playbook]]).
- Check gradients on a tiny network ([[Gradient Checking]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Loss decreases but predictions constant | Broadcast loss against mean | Print shapes | Match shapes |
| Metrics invariant to model changes | Reduction over wrong axis | Per-example loss | Fix reduction |
| Works only at one batch size | Batch axis confused with feature axis | Change batch size | Fix axes |

## Links
Related: [[Regression Loss Functions]], [[Computational Graphs and Autodiff in Practice]].
