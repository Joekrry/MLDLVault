---
tags: [evaluation, classification, imbalance]
status: complete
---

# Precision-Recall Curves and Average Precision

## Definition
The PR curve plots precision against recall as the threshold varies. Average precision (AP) summarizes it as the step-wise sum
$$\text{AP}=\sum_k (R_k-R_{k-1})\,P_k,$$
where $(P_k,R_k)$ are precision and recall at the $k$-th distinct threshold. This differs from trapezoidal area under the PR curve, which interpolates linearly and can be over-optimistic (Davis and Goadrich 2006); libraries differ, so state the formula used.

## When PR is preferred to ROC
Precision depends on prevalence $\pi$:
$$\text{precision}=\frac{\pi\cdot\text{TPR}}{\pi\cdot\text{TPR}+(1-\pi)\cdot\text{FPR}}.$$
When negatives vastly outnumber positives, FPR can be tiny while FP count swamps TP, which the ROC curve hides ([[ROC and AUC]]). PR curves expose it. Use PR when the positive class is rare and false positives are costly.

## Properties
- The baseline for AP is the prevalence $\pi$ (a random scorer), not 0.5; always report it.
- AP is not comparable across datasets with different prevalence.
- The curve is not necessarily monotone: precision can fall and rise as the threshold lowers.
- Both axes ignore true negatives.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| AP differs between libraries | Interpolation convention | Read the docs | Fix one definition |
| Noisy PR curve | Few positives | Bootstrap bands ([[Confidence Intervals for Metrics]]) | Pool folds, more data |
| Strong AUC, weak AP | Rare positives, high-score negatives | Inspect top-ranked false positives | [[Error Analysis and Slice Discovery]] |

## References
- Davis and Goadrich (2006). The relationship between precision-recall and ROC curves. ICML.

## Links
Related: [[Classification Metrics]], [[Ranking Metrics]], [[Class Imbalance Failure Modes]].
