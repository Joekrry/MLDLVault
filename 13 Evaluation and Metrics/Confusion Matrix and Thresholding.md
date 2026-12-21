---
tags: [evaluation, classification, decision-theory]
status: complete
---

# Confusion Matrix and Thresholding

## Setup
A scoring model outputs $s(x)$, ideally an estimate of $p(y=1\mid x)$. A decision rule predicts positive when $s(x)\ge t$. Each threshold $t$ yields one confusion matrix ([[Classification Metrics]]); sweeping $t$ traces the curves in [[ROC and AUC]] and [[Precision-Recall Curves and Average Precision]].

## Cost-sensitive optimal threshold
Let $c_{FP}$ and $c_{FN}$ be the costs of a false positive and false negative, with zero cost for correct decisions. Predict positive when expected cost of doing so is lower:
$$(1-p)\,c_{FP}<p\,c_{FN}\iff p>t^*=\frac{c_{FP}}{c_{FP}+c_{FN}}.$$
If $s$ is a calibrated probability ([[Calibration]]), use $t^*$ directly. With equal costs, $t^*=0.5$. If the training prior differs from the deployment prior $\pi'$ versus $\pi$, adjust the odds by the factor $\frac{\pi'/(1-\pi')}{\pi/(1-\pi)}$ or shift the threshold accordingly.

## Choosing an operating point
1. Fix constraints from the application (minimum recall, maximum false-alarm rate, review capacity).
2. Pick $t$ on a validation set, not the test set; then report test metrics at that $t$.
3. Re-check the operating point when prevalence or score distribution shifts ([[Distribution Shift Detection]]).
- Maximizing $F_1$ over $t$ is a choice of implicit costs, not a neutral default.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Good AUC, poor metrics at $t=0.5$ | Scores uncalibrated or prior shifted | Reliability diagram | Recalibrate, tune $t$ |
| Threshold unstable across folds | Few positives, flat score distribution | Variance of $t$ across bootstrap | Smooth; choose by constraint |
| Fixed-recall precision unstable | Small positive count | Confidence interval | More data or report a range |

## Links
Related: [[Metric Selection and Business Alignment]], [[Probabilistic Scoring Rules]].
