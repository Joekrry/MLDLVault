---
tags: [evaluation, calibration, uncertainty]
status: complete
---

# Calibration

## Definition
A probabilistic classifier is **calibrated** if among examples given predicted probability $\hat p$, the fraction of positives is $\hat p$: $\Pr(Y=1\mid\hat p=p)=p$ for all $p$. For multi-class, confidence calibration requires $\Pr(\hat Y=Y\mid\hat c=c)=c$ where $\hat c$ is the top predicted probability.

## Measuring
- **Reliability diagram:** bin predictions, plot observed frequency against mean predicted probability; the diagonal is perfect.
- **Expected calibration error:** $\text{ECE}=\sum_{b=1}^B\frac{n_b}{n}\lvert\text{acc}_b-\text{conf}_b\rvert$. It depends on the binning (number and scheme), is biased for small $n$, and ignores within-bin structure; report the binning and confidence intervals ([[Confidence Intervals for Metrics]]).
- **Proper scoring rules** (log loss, Brier) include a calibration term ([[Probabilistic Scoring Rules]]) and avoid binning.

## Recalibration methods
Fit on held-out calibration data, never on the training set used for the model.
| Method | Form | Notes |
|---|---|---|
| Temperature scaling | $\text{softmax}(z/T)$, one scalar $T$ fit by minimizing NLL | Preserves argmax, so accuracy is unchanged; effective for modern networks (Guo et al. 2017) |
| Platt scaling | $\sigma(a s+b)$ | Two parameters; suits sigmoid-shaped distortion (Platt 1999) |
| Isotonic regression | Monotone step function | Flexible; needs more data, can overfit small sets |
| Histogram binning | Piecewise constant | Simple; coarse |

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Overconfident (curve below diagonal) | Overparameterized training to near-zero loss; no regularization | Reliability diagram, NLL rising while accuracy flat | Temperature scaling, label smoothing, ensembles |
| Underconfident | Heavy regularization, mixup, ensembling | Reliability diagram | Recalibrate |
| Calibrated in-distribution, not under shift | Distribution shift | Calibration on shifted data | [[Distribution Shift Detection]], [[Overconfidence and OOD Behavior]] |
| ECE changes with bins | Binning noise | Vary bins | Use adaptive bins; add NLL |

## Pitfalls
- Calibration is not accuracy: a constant predictor at the base rate is perfectly calibrated and useless; pair with discrimination ([[ROC and AUC]]).
- Calibrate per subgroup if group-level reliability matters ([[Subgroup Performance Gaps]]).

## References
- Platt (1999). Probabilistic outputs for support vector machines.
- Guo et al. (2017). On calibration of modern neural networks. ICML.

## Links
Related: [[Calibration Failures]], [[Confusion Matrix and Thresholding]].
