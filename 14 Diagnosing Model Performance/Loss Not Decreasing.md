---
tags: [diagnostics, optimization, debugging]
status: complete
---

# Loss Not Decreasing

Training loss stays flat, or decreases only to a value near the initial loss. Work from cheapest check to most expensive; most causes are bugs or learning-rate problems, not model limitations.

## Triage
1. Compare the starting loss to the expected value ($\ln C$ for $C$-class cross-entropy with balanced classes). A very different value points to the loss, labels or output scale ([[Initialization Diagnosis]]).
2. Try to overfit one batch. If it cannot, the problem is in the code or optimization, not the data volume ([[Training Debugging Playbook]]).
3. Log the gradient norm. Zero or tiny gradients and large gradients call for different fixes.

## Symptom table
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Loss exactly constant, gradient norm 0 | Detached graph, frozen parameters, parameters not in optimizer, dead activations | `requires_grad`, optimizer parameter list, `no_grad` blocks, [[Dead ReLUs and Saturated Units]] | Fix wiring; change activation or init |
| Loss constant, gradients tiny | Vanishing gradients, saturated units, learning rate too small | Per-layer gradient norms ([[Gradient Pathology Diagnosis]]); [[Vanishing and Exploding Gradients]] | Better init, normalization, residual connections, raise LR |
| Loss oscillates or rises | Learning rate too high | Lower LR by 3 to 10x; LR range test ([[Learning Rate Diagnosis]]) | Lower LR, warmup, clipping |
| Loss drops to the class prior then stops | Model ignores inputs: wrong or misaligned labels, input not reaching model, shuffled labels | Input-only and shuffled-label sanity checks ([[Sanity Checks for Models]]); view batches | Fix data pairing |
| Loss decreases very slowly | Ill-conditioning, poor scaling of inputs or targets, weak optimizer settings | Standardize inputs and targets; compare optimizers ([[Plateaus and Slow Convergence]]) | Normalize, tune optimizer |
| Loss stalls only with regularization on | Regularization too strong | Disable regularizers and retry | Reduce weight decay or dropout |
| Softmax/sigmoid applied twice, wrong loss input | Loss expects logits | Read the loss API | Pass raw logits |
| Train loss falls, metric does not | Metric or label-encoding bug, class imbalance | Compute metric on training batch by hand | Fix metric; see [[Class Imbalance Failure Modes]] |

## Pitfalls
- Changing several things at once hides the cause. Change one, log it.
- "Not decreasing" is judged on a smoothed curve; per-batch loss is noisy, especially with small batches.

## Links
Related: [[Learning Rate Diagnosis]], [[Loss Spikes and Instability]], [[NaN and Inf Losses]].
