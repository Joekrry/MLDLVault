---
tags: [evaluation, classification, metrics]
status: complete
---

# Classification Metrics

## Definition and setup
For binary labels with predictions at a fixed threshold, the confusion matrix counts TP, FP, FN, TN ([[Confusion Matrix and Thresholding]]). Let $N=TP+FP+FN+TN$.

## Metrics
| Metric | Formula | Reads as |
|---|---|---|
| Accuracy | $\frac{TP+TN}{N}$ | Fraction correct |
| Precision | $\frac{TP}{TP+FP}$ | Of predicted positives, how many are real |
| Recall (sensitivity, TPR) | $\frac{TP}{TP+FN}$ | Of real positives, how many found |
| Specificity (TNR) | $\frac{TN}{TN+FP}$ | Of real negatives, how many cleared |
| False positive rate | $\frac{FP}{FP+TN}$ | $1-$ specificity |
| $F_\beta$ | $\frac{(1+\beta^2)PR}{\beta^2P+R}$ | Weighted harmonic mean; $\beta>1$ favors recall |
| $F_1$ | $\frac{2TP}{2TP+FP+FN}$ | Harmonic mean of $P$ and $R$ |
| Balanced accuracy | $\tfrac12(\text{TPR}+\text{TNR})$ | Accuracy averaged over classes |
| MCC | $\frac{TP\cdot TN-FP\cdot FN}{\sqrt{(TP+FP)(TP+FN)(TN+FP)(TN+FN)}}$ | Correlation between prediction and label, in $[-1,1]$ |

## Properties
- Accuracy is dominated by the majority class: with 1% positives, always predicting negative scores 99%.
- $F_1$ ignores TN, so it is insensitive to how well negatives are handled and depends on which class is called positive.
- MCC uses all four cells and is $0$ for a constant predictor; it is symmetric in the class labels.
- Precision and recall depend on the class prior: precision changes with prevalence even if the classifier is fixed. TPR and FPR do not.
- All of these require a hard threshold; threshold-free summaries are in [[ROC and AUC]] and [[Precision-Recall Curves and Average Precision]].

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| High accuracy, useless model | Class imbalance | Compare with majority baseline ([[Baselines and Human-Level Performance]]) | Report recall, precision, MCC |
| $F_1$ undefined or 0 | No predicted or no actual positives in a split | Count positives per split | Stratify; define convention explicitly |
| Metric differs across datasets | Different prevalence | Report prevalence | Use TPR/FPR or prevalence-adjusted precision |

## Pitfalls
- Report a metric together with its uncertainty ([[Confidence Intervals for Metrics]]).
- For multiple classes, state the averaging ([[Multi-class Averaging]]).

## Links
Related: [[Metric Selection and Business Alignment]], [[Class Imbalance Failure Modes]].
