---
tags: [evaluation, classification, ranking]
status: complete
---

# ROC and AUC

## Definition
The ROC curve plots TPR against FPR as the threshold varies. The area under it, AUC, equals the probability that a randomly chosen positive is scored above a randomly chosen negative (ties count half):
$$\text{AUC}=\Pr\big(s(X^+)>s(X^-)\big)+\tfrac12\Pr\big(s(X^+)=s(X^-)\big),$$
which is the normalized Mann-Whitney $U$ statistic (Hanley and McNeil 1982). Random scoring gives 0.5; a perfect ranking gives 1.

## Properties
- Depends only on the ranking of scores, so it is invariant to monotone transformations and says nothing about calibration ([[Calibration]]).
- Invariant to class prevalence, because TPR and FPR condition on the true class. This is a strength for comparing models across datasets and a weakness when the cost of false positives depends on the many negatives.
- Computable in $O(n\log n)$ by sorting.

## Pitfalls under imbalance
With very few positives, a small FPR corresponds to many false positives. A model can have AUC 0.95 and a precision of a few percent at useful recall. Use [[Precision-Recall Curves and Average Precision]] when positives are rare and precision matters. Also:
- Two models with equal AUC can differ greatly in the region of the curve relevant to the application; consider partial AUC or TPR at a fixed FPR.
- AUC can be below 0.5 only if the scores are anti-correlated: a value near 0.5 on a model that "should work" often indicates label or sign errors.
- Comparisons need uncertainty: DeLong's method or bootstrap ([[Confidence Intervals for Metrics]]).
- Multi-class AUC requires one-vs-rest or one-vs-one averaging ([[Multi-class Averaging]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| AUC near 1.0 unexpectedly | Leakage | [[Leakage Detection]] | Remove leaking feature |
| High AUC, bad deployed behavior | Wrong operating region, miscalibration | Inspect curve at target FPR | Tune threshold ([[Confusion Matrix and Thresholding]]) |
| AUC near 0.5 | Label bug, weak signal | Flip-sign test, [[Sanity Checks for Models]] | Fix labels |

## References
- Hanley and McNeil (1982). The meaning and use of the area under a ROC curve. Radiology.
- Fawcett (2006). An introduction to ROC analysis. Pattern Recognition Letters.

## Links
Related: [[Classification Metrics]].
