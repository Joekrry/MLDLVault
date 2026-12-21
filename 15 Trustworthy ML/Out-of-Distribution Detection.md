---
tags: [trustworthy-ml, ood, detection]
status: complete
---

# Out-of-Distribution Detection

Detect inputs that differ from the training distribution (new classes, covariate shift, corrupted or adversarial inputs) so the system can abstain or alert. Background and failure behavior of softmax models: [[Overconfidence and OOD Behavior]]; shift types: [[Dataset Shift Taxonomy]].

## Score-based detectors (pretrained classifier)
| Method | Score $S(x)$ (high = in-distribution) |
|---|---|
| **MSP** baseline (Hendrycks and Gimpel 2017) | $\max_k\text{softmax}_k$ |
| **ODIN** | Temperature-scaled max softmax with small input perturbation |
| **Energy** (Liu et al. 2020) | $T\ln\sum_ke^{z_k/T}$ (negative free energy); better aligned with density than softmax ([[Energy-Based Models]]) |
| **Mahalanobis** (Lee et al. 2018) | Distance to nearest class Gaussian in feature space ([[Multivariate Gaussian]]) |
| **kNN** in normalized embedding space | Distance to $k$-th nearest training embedding ([[k-Nearest Neighbors]]) |
| **ReAct, ASH, DICE** | Activation clipping/pruning to reduce overconfidence |
| **Ensemble/Bayesian uncertainty** | Predictive entropy or mutual information ([[Uncertainty Quantification]]) |
| **Outlier exposure** | Train with auxiliary OOD data |
| **Generative density** | Often unreliable (flows/VAEs can assign higher likelihood to OOD data; [[Normalizing Flows]]) |

## Evaluation
Choose ID and OOD datasets (CIFAR-10 vs SVHN is "far-OOD"; CIFAR-10 vs CIFAR-100 "near-OOD" is much harder); metrics: AUROC, AUPR, FPR at 95% TPR ([[ROC and AUC]]). Benchmarks (OpenOOD) show that no method dominates; post-hoc scores' ranking changes with model, pretraining, and dataset; large pretrained models improve detection; avoid tuning on the test OOD set.

## Related tasks
Open-set recognition, novelty/anomaly detection ([[Isolation Forest]], [[Anomaly Detection in Time Series]]), selective classification (reject option), covariate-shift detection with two-sample tests ([[Distribution Shift Detection]]), LLM out-of-scope detection.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| High false alarm on benign shift | Semantic vs covariate shift conflated | Shift taxonomy | Define what counts as OOD |
| Method fails on near-OOD | Feature overlap | Near-OOD AUROC | Better features, ensembles |
| Threshold unstable in deployment | Prior shift of OOD rate | Alert rate | Calibrate on live data |

## Links
Related: [[Adversarial Examples]], [[Conformal Prediction]].
