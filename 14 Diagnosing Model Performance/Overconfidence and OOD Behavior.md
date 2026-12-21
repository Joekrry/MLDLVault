---
tags: [diagnostics, ood, uncertainty]
status: complete
---

# Overconfidence and OOD Behavior

## The problem
Softmax networks often assign high confidence to inputs far from the training distribution (novel classes, corrupted or adversarial inputs, nonsense): softmax confidence is not a reliable measure of familiarity. ReLU networks are piecewise linear, so logits grow along rays away from the data (Hein et al. 2019), producing arbitrarily confident predictions far from training data. Likelihood models (flows, VAEs, autoregressive) may assign **higher** likelihood to OOD data (e.g. SVHN under a CIFAR-10 model; Nalisnick et al. 2019; [[Normalizing Flows]]).

## Detection methods
| Method | Score |
|---|---|
| Max softmax probability (Hendrycks and Gimpel 2017) | Baseline: lower max-softmax signals OOD |
| ODIN | Temperature scaling + input perturbation |
| Energy score | $-T\ln\sum_ke^{z_k/T}$ ([[Energy-Based Models]]) |
| Mahalanobis distance | Class-conditional Gaussians in feature space ([[Multivariate Gaussian]]) |
| kNN distance in embedding space | Non-parametric ([[k-Nearest Neighbors]]) |
| Ensembles / MC dropout / Bayesian methods | Predictive disagreement or entropy ([[Bayesian Neural Networks]]) |
| Outlier exposure | Train with auxiliary OOD data to output uniform predictions |
| Generative model density / reconstruction error | Often unreliable ([[Autoencoders]]) |

## Evaluating
Build ID/OOD test sets (near-OOD semantic shifts are much harder than far-OOD), report AUROC, AUPR and FPR@95%TPR for detection; check calibration ([[Calibration Failures]]); avoid choosing OOD sets that are trivially different.

## Mitigation
Abstain/reject option with thresholds ([[Confusion Matrix and Thresholding]]); ensembles and better-calibrated training; input validation; retrieval of similar training examples; human fallback; monitor input distribution in production ([[Distribution Shift Detection]], [[Production Degradation]]).

## Pitfalls
OOD detectors tuned on specific OOD sets generalize poorly; detection performance can degrade with model scale or pretraining differently; distinguishing covariate shift (still answerable) from semantic shift (unanswerable).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Confident wrong predictions on novel inputs | Softmax overconfidence | OOD score, abstention |
| Detector works on benchmarks, fails live | Dataset-specific tuning | Realistic OOD validation |
| Density model prefers OOD | Local pixel statistics | Don't rely on likelihood alone |

## Links
Related: [[Label Smoothing]], [[Ensemble Diversity Theory]].
