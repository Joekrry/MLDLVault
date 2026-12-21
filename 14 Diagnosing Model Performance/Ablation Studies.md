---
tags: [diagnostics, experiments, methodology]
status: complete
---

# Ablation Studies

## Purpose
Establish which components of a system causally contribute to performance by removing or replacing them while holding everything else fixed.

## Design
1. **Define the full system and baseline** precisely (code, data, budget).
2. **Change one factor at a time** (remove a module, replace with a simple alternative, vary a hyperparameter); optionally full-factorial or fractional-factorial designs when interactions are expected ([[Hyperparameter Sensitivity Analysis]]).
3. **Match compute and tuning:** ablated variants must receive the same training budget and a fair hyperparameter search; otherwise gaps reflect tuning, not the component. Include parameter- or FLOP-matched controls (a bigger variant improves simply from capacity; [[Capacity and Parameter Counting]]).
4. **Replace, don't just remove:** swap a component for a null alternative (identity, random, mean) to keep shapes and parameter counts comparable.
5. **Repeat across seeds** and report means with uncertainty; differences smaller than seed variance are not findings ([[Reproducibility and Seed Variance]], [[Statistical Comparison of Models]]).
6. **Use validation data** for choosing components; report final test results once ([[Benchmark Design and Test Set Reuse]]).
7. **Test generality:** across datasets/scales; effects at small scale may vanish at large scale (many "tricks" do not transfer).

## Types
Component removal, data ablation (remove data subsets or features), architecture search over modules, training-recipe ablations (augmentation, schedule), input ablations (modalities, positional info), post-hoc "lesion" experiments on trained networks (zero out neurons/heads; careful: models can compensate).

## Pitfalls
Interactions (component A only helps with B); confounded changes (a "remove X" that also changes parameter count); cherry-picked ablations; reporting only supportive ones; evaluation noise; **HARKing** after seeing results; stale baselines.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Component "helps" only with default LR | Tuning confound | Retune each variant |
| Ablation gap within noise | Seed variance | More seeds |
| Conclusions flip at scale | Scale-dependence | Scale test |

## Links
Related: [[Goodhart Law and Metric Gaming]], [[Model Performance Diagnosis Flowchart]].
