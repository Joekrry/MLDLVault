---
tags: [reference, cheatsheet, debugging]
status: complete
---

# Debugging Cheatsheet

One-page triage. Full procedures: [[Training Debugging Playbook]], [[Model Performance Diagnosis Flowchart]].

## Before training
1. View decoded batches with labels after all transforms. 2. Check shapes, dtypes, ranges, class balance. 3. Splits: no overlapping IDs/groups/duplicates; time order if relevant ([[Train Validation Test Splits]], [[Data Leakage]]). 4. Baselines: majority/mean, linear/GBDT ([[Baselines and Human-Level Performance]]). 5. Expected initial loss ($\ln C$, $\ln2$, $\operatorname{Var}y$) ([[Initialization Diagnosis]]).

## First training run
Overfit 10–100 examples to ~0 loss; if not → bug ([[Sanity Checks for Models]]). Check `zero_grad`, optimizer has all parameters, `train()/eval()`, logits vs probabilities in the loss, label dtype/shape, broadcasting ([[Tensor Shapes and Broadcasting Pitfalls]]).

## Symptom → first checks
| Symptom | Check first | Note |
|---|---|---|
| Loss flat at chance | Labels aligned? gradients nonzero? LR | [[Loss Not Decreasing]] |
| Loss NaN/Inf | First bad step; data; LR; log/div; fp16 | [[NaN and Inf Losses]], [[Mixed Precision Failures]] |
| Loss spikes | Grad norm, LR, warmup, $\beta_2$, bad batches | [[Loss Spikes and Instability]] |
| Train good, val bad | Overfit vs mismatch vs leakage | [[Train-Test Mismatch]], [[Overfitting Playbook]] |
| Train and val both bad | Underfit/optimization | [[Underfitting Playbook]] |
| Eval ≠ train metric in eval mode | BatchNorm/dropout mode, stats | [[Batch Size and BatchNorm Pitfalls]] |
| Suspiciously high score | Leakage, duplicates | [[Leakage Detection]] |
| Good offline, bad online | Skew, shift | [[Training-Serving Skew]], [[Production Degradation]] |
| Unstable across seeds | Variance, LR near edge | [[Reproducibility and Seed Variance]] |
| Majority-class predictions | Imbalance, threshold | [[Class Imbalance Failure Modes]] |
| Slow training | Data loading, small kernels, sync | [[Profiling and Bottleneck Diagnosis]] |
| OOM | Batch, activations, optimizer state | [[Gradient Checkpointing and Memory Accounting]] |

## Always log
Loss (train/val), grad norm, LR, per-layer update ratios and activation stats, clip fraction, throughput, memory ([[Activation and Gradient Monitoring]], [[Update-to-Weight Ratio]]).

## Rules
Change one thing at a time; keep a run log; fix seeds while debugging; compare to a known-good configuration; make the failing case smaller.

## Links
Related: [[Hyperparameter Defaults Cheatsheet]], [[Error Analysis and Slice Discovery]].
