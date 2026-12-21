---
tags: [evaluation, classification, multiclass]
status: complete
---

# Multi-class Averaging

For $K$ classes, per-class metrics are computed one-vs-rest, giving counts $TP_k,FP_k,FN_k$. These are combined in one of three ways.

## Averages
| Method | Definition (for precision) | Behavior |
|---|---|---|
| Micro | $\frac{\sum_kTP_k}{\sum_k(TP_k+FP_k)}$ | Pools all decisions; dominated by frequent classes. In single-label multi-class, micro precision = micro recall = accuracy |
| Macro | $\frac1K\sum_k\frac{TP_k}{TP_k+FP_k}$ | Each class counts equally; rare classes matter as much as common ones |
| Weighted | $\sum_k\frac{n_k}{N}P_k$ | Macro weighted by class support; close to accuracy-like behavior |

Macro $F_1$ is the mean of per-class $F_1$, which is not the same as the harmonic mean of macro precision and macro recall.

## Choosing
- Imbalanced classes where rare ones matter: macro, plus the per-class table ([[Classification Metrics]]).
- Interest in overall decision accuracy: micro or accuracy.
- Multilabel tasks: micro and macro both apply, with samples-averaging as an extra option.

## Multi-class AUC
One-vs-rest macro AUC, or one-vs-one (Hand and Till 2001); the former depends on class prior, the latter does not.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Macro metric far below micro | Rare classes fail | Per-class report, confusion matrix | [[Class Imbalance Failure Modes]] |
| Class with zero predictions | Precision undefined | Count predictions per class | State zero-division convention |
| Different libraries disagree | Defaults for averaging and zero division | Specify explicitly | Pin the setting |

## References
- Hand and Till (2001). A simple generalisation of the area under the ROC curve for multiple class classification problems. Machine Learning.

## Links
Related: [[ROC and AUC]], [[Subgroup Performance Gaps]].
