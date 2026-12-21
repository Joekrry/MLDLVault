---
tags: [deep-learning, losses, classification]
status: complete
---

# Classification Loss Functions

## Definitions
For logits $z$, $p=\text{softmax}(z)$, label $y$:
| Loss | Formula | Notes |
|---|---|---|
| Cross-entropy | $-\ln p_y$ | Negative log-likelihood; strictly proper ([[Probabilistic Scoring Rules]]); gradient $p-\mathbf 1_y$ ([[Backpropagation]]) |
| Binary cross-entropy | $-y\ln\sigma(z)-(1-y)\ln(1-\sigma(z))$ | Compute from logits with the stable form $\max(z,0)-zy+\ln(1+e^{-\lvert z\rvert})$ |
| Hinge | $\max(0,1-yz)$, $y\in\{\pm1\}$ | Margin loss (SVM); not a probability |
| Squared hinge | $\max(0,1-yz)^2$ | Smooth variant |
| Focal | $-(1-p_y)^\gamma\ln p_y$ | Down-weights easy examples; used for dense detection with heavy imbalance (Lin et al. 2017) |
| Label-smoothed CE | Cross-entropy with soft targets | See [[Label Smoothing]] |

## Derivation: cross-entropy gradient
With $\mathcal L=-\ln p_y$ and $p_j=e^{z_j}/\sum_ke^{z_k}$: $\mathcal L=-z_y+\ln\sum_ke^{z_k}$, so $\partial\mathcal L/\partial z_j=-\mathbb 1[j=y]+p_j$. Large when the model is confidently wrong, vanishing when correct; the unbounded loss encourages margins to grow on separable data.

## Practical points
- Use the fused log-softmax/cross-entropy; computing $\log(\text{softmax})$ separately underflows. PyTorch `CrossEntropyLoss` takes logits, not probabilities.
- Class imbalance: reweight classes, resample, or adjust logits by the log prior; thresholds are better fixed after training ([[Confusion Matrix and Thresholding]], [[Class Imbalance Failure Modes]]).
- Multi-label problems: independent sigmoids with BCE, not softmax.
- Cross-entropy trained to near zero tends toward overconfidence ([[Calibration]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Initial loss $\ne\ln C$ | Wrong init scale, label bug | [[Initialization Diagnosis]] | Fix output scale/labels |
| Softmax applied before CE | Double softmax | Read loss API | Pass logits |
| Loss inf/NaN | $\ln0$ from manual probability | [[NaN and Inf Losses]] | Use logits-based loss |
| Majority-class collapse | Imbalance | Per-class recall | Reweight, focal, resample |
| Noisy labels dominate | Unbounded loss on mislabeled points | [[Label Noise Diagnosis]] | Robust loss, smoothing |

## References
- Lin et al. (2017). Focal Loss for Dense Object Detection. ICCV.

## Links
Related: [[Regression Loss Functions]], [[Ranking and Metric Learning Losses]].
