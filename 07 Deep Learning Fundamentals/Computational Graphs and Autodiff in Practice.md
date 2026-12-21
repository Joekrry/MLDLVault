---
tags: [deep-learning, autodiff, practice]
status: complete
---

# Computational Graphs and Autodiff in Practice

## Intuition
A framework records the operations applied to tensors as a graph and replays it backward to get gradients. Most autodiff bugs come from silently breaking, or silently keeping, that graph.

## Definition and setup
Each operation node stores what its backward function needs (inputs or outputs). Reverse mode multiplies upstream gradients by the operation's vector-Jacobian product ([[Backpropagation]]). PyTorch builds the graph dynamically during the forward pass (define-by-run); `backward()` frees saved tensors by default, so a second backward through the same graph needs `retain_graph=True`.

## Practical mechanics
| Concern | Behavior |
|---|---|
| Gradient accumulation | `.grad` is **added to** on each backward; call `zero_grad` each step (or intentionally accumulate for large effective batches) |
| `detach()` / `no_grad` | Cut the graph; no gradient flows to earlier ops. Correct for evaluation and target networks; a bug if used by accident in training |
| In-place ops | Overwriting a tensor needed by backward raises a version-counter error; in-place on leaf tensors requiring grad is disallowed |
| Non-differentiable ops | `argmax`, rounding, indexing by predictions have zero or undefined gradient; use relaxations or straight-through estimators |
| Hooks | Forward and backward hooks inspect or modify activations and gradients ([[Activation and Gradient Monitoring]]) |
| Higher-order | `create_graph=True` keeps the backward graph for Hessian-vector products |
| Checkpointing | Recompute activations in backward to save memory ([[Gradient Checkpointing and Memory Accounting]]) |
| Compiled/functional | JIT and function-transform systems trace code; Python control flow and side effects can be baked in at trace time |

## Hyperparameters and complexity
Memory scales with the stored activations of the graph; keeping references to loss tensors across steps (for logging) retains the whole graph. Log `loss.item()` instead.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Parameter not updating | Detached, not in optimizer, `requires_grad=False` | `p.grad is None`; optimizer param groups | Fix wiring ([[Loss Not Decreasing]]) |
| Memory grows every step | Storing tensors with graph attached | Accumulating `loss` instead of `loss.item()` | Detach for logging |
| "modified by an inplace operation" | In-place op on a saved tensor | Error trace | Use out-of-place op |
| Gradients differ from numeric | Custom backward bug | [[Gradient Checking]] | Fix VJP |
| Silent wrong gradients | Shared module in train mode twice, stale `.grad` | Reset and test | Zero gradients |

## Pitfalls and caveats
Gradients through a non-smooth function (ReLU at 0, max, abs) take a subgradient chosen by convention. Straight-through estimators are heuristics without an exact gradient interpretation.

## Links
Related: [[Training Loop Anatomy]], [[Automatic Differentiation]].
