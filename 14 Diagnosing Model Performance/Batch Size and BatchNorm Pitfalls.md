---
tags: [diagnostics, normalization, batch-size]
status: complete
---

# Batch Size and BatchNorm Pitfalls

## BatchNorm train-eval discrepancy
In training, BN normalizes with the **current batch** statistics and updates running averages; in evaluation it uses the running averages ([[Batch Normalization]]). Problems:
- **Forgotten mode switch:** evaluating in train mode (batch-dependent, noisy outputs) or training in eval mode (statistics frozen) ([[Training Loop Anatomy]]).
- **Stale or mismatched running statistics:** momentum too high or too few steps; statistics computed under augmentation but test data differ; fine-tuning on a small shifted dataset corrupts pretrained statistics; weights changed after statistics collected (EMA/averaged weights, SWA need statistics recomputation, [[Weight Averaging]]).
- **Distribution shift** between train and test inputs makes running statistics wrong ([[Train-Test Mismatch]]).

## Small or non-IID batches
Batch statistics from few examples are noisy (batch of 2–8): degraded accuracy. Non-IID batches (all one class, sequential frames, sorted data) bias statistics, so train and test behavior differ. Per-device batch matters in data-parallel training (the effective BN batch is the local batch unless synced).

## Cross-example leakage
BN couples examples in a batch: predictions depend on batch composition; leaks information in contrastive/self-supervised setups (positives and negatives share statistics; shuffled-BN trick in MoCo) and at test time batch-level dependence is a deployment hazard.

## Diagnosis
1. Evaluate the model on the training set in eval mode; if error is far above logged train error, suspect statistics.
2. Compare outputs for the same input in different batch compositions (train mode).
3. Compare running mean/variance with statistics recomputed on a clean pass over training or test data.

## Remedies
Sufficient per-device batch (≥16–32) or **SyncBN**; **GroupNorm/LayerNorm** for small batches and sequence models ([[Layer Norm RMSNorm Group Norm Instance Norm]]); recompute statistics before evaluation; freeze BN (eval mode) during fine-tuning with small data; lower BN momentum; shuffle batches; ghost batch norm for large-batch training ([[Large Batch Training]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Eval accuracy much lower than train | Wrong running stats / mode | Recompute stats, check `eval()` |
| Accuracy depends on test batch size | Using batch stats at test | Eval mode |
| Collapse at small batch | Noisy stats | GroupNorm |

## Links
Related: [[Learning Rate Diagnosis]], [[Training Debugging Playbook]].
