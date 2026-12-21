---
tags: [deep-learning, regularization, calibration]
status: complete
---

# Label Smoothing

## Definition
Replace the one-hot target by $y^{\text{LS}}_k=(1-\varepsilon)\,\mathbb 1[k=y]+\varepsilon/K$ for $K$ classes (Szegedy et al. 2016). Typical $\varepsilon=0.1$. The loss is
$$\mathcal L=(1-\varepsilon)\big(-\ln p_y\big)+\varepsilon\Big(-\tfrac1K\textstyle\sum_k\ln p_k\Big),$$
a mixture of the usual cross-entropy and a penalty pulling predictions toward uniform ([[Classification Loss Functions]]).

## Effect on logits
With the optimal smoothed target, cross-entropy is minimized at finite logit gaps: the correct-class probability tends to $1-\varepsilon+\varepsilon/K$ rather than 1, so logits stop growing without bound. Müller et al. (2019) show it also tightens class clusters in the penultimate layer, erasing information about similarity between classes there, which can hurt knowledge distillation from a smoothed teacher.

## Effects
- Reduces overconfidence and often improves test calibration for the top class ([[Calibration]]), but over-smoothing makes predictions underconfident.
- Often a small accuracy gain on image classification and machine translation; the gain is task-dependent.
- Adds robustness to noisy labels modestly ([[Label Noise Diagnosis]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Underconfident probabilities | $\varepsilon$ too large | Reliability diagram | Lower $\varepsilon$, recalibrate |
| Poor student after distillation | Teacher trained with smoothing | Compare with unsmoothed teacher | Unsmoothed teacher |
| Log loss worse than accuracy suggests | Mismatch of target and eval | Evaluate NLL | Temperature scaling |

## Pitfalls
Initial loss value changes (not $\ln K$); check expected value when using [[Training Debugging Playbook]].

## References
- Szegedy et al. (2016). Rethinking the Inception architecture for computer vision. CVPR.
- Muller, Kornblith and Hinton (2019). When does label smoothing help? NeurIPS.

## Links
Related: [[Overconfidence and OOD Behavior]], [[Dropout and Variants]].
