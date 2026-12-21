---
tags: [paradigms, weak-supervision, noisy-labels]
status: complete
---

# Weak Supervision and Noisy Labels

## Weak supervision
Generate large training sets from cheap, noisy sources instead of hand labels: **labeling functions** (heuristic rules, patterns, dictionaries, distant supervision from knowledge bases, other models, crowd workers). Data programming (Ratner et al. 2016; Snorkel): write labeling functions $\lambda_j(x)\in\{-1,0,+1\}$ (abstain allowed); a **label model** estimates each function's accuracy and correlations from agreements and disagreements (without ground truth) and produces probabilistic training labels $\tilde y$; train the end model on them (noise-aware loss with soft labels) ([[Expectation Maximization]], [[Label Noise and Annotation Quality]]). The end model generalizes beyond the heuristics' coverage by using features they ignore. Foundation models can act as labeling functions (zero-shot prompting).

## Noisy labels
See [[Label Noise Diagnosis]] for detection. Learning methods:
- **Robust losses:** MAE, symmetric cross-entropy, generalized cross-entropy, truncated losses ([[Classification Loss Functions]], [[Surrogate Losses and Calibration]]).
- **Loss correction:** forward/backward correction with estimated noise transition matrix $T$: minimize $\ell(T^\top p,\tilde y)$ (forward) or $T^{-1}$-corrected loss (backward).
- **Sample selection / small-loss trick:** networks fit clean examples before noisy ones (early-learning phenomenon), so select low-loss samples: **co-teaching** (two networks exchange small-loss samples), DivideMix (mixture model on losses + semi-supervised learning on the "noisy" split) ([[Semi-Supervised Learning]]).
- **Early stopping and regularization** ([[Early Stopping]], [[Label Smoothing]], mixup).
- **Re-labeling/cleaning:** confident learning ([[Label Noise Diagnosis]]).
- **Meta-learning approaches** using a small clean set to reweight examples.

## Practice
Keep a small clean validation set; estimate noise rate; compare against a clean-data upper bound and a naive baseline ([[Baselines and Human-Level Performance]]); real instance-dependent noise is harder than synthetic symmetric noise used in many benchmarks.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Label model accuracy estimates wrong | Correlated labeling functions | Dependency structure | Model dependencies, prune |
| End model mimics heuristics | Features too close to LF signals | Ablate | Different features |
| Memorization of noise late in training | Overfitting | Val curve | Early stopping, robust loss |

## Links
Related: [[Active Learning]], [[Positive-Unlabeled Learning]].
