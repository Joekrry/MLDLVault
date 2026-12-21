---
tags: [paradigms, pu-learning, weak-supervision]
status: complete
---

# Positive-Unlabeled Learning

## Setting
Only positive examples are labeled; the remaining data are **unlabeled** (a mixture of positives and negatives). Occurs in medical diagnosis (confirmed diagnoses), fraud, record linkage, bioinformatics (known gene associations), implicit-feedback recommendation ([[Collaborative Filtering and Matrix Factorization]]), anomaly/novelty settings.

## Assumptions
- **SCAR** (selected completely at random): labeled positives are a random sample of all positives, with labeling probability $c=P(s=1\mid y=1)$ constant (Elkan and Noto 2008). Then $P(y=1\mid x)=\frac{P(s=1\mid x)}{c}$: train a classifier of labeled vs unlabeled (the "nontraditional classifier") and rescale by $c$ (estimated from held-out labeled positives).
- Class prior $\pi=P(y=1)$ known or estimated (mixture proportion estimation).
- Selection bias (SAR) settings: labeling depends on features (needs propensity modeling).

## Risk estimators
Since negatives are unobserved, rewrite the risk using the unlabeled marginal $p(x)=\pi p_P(x)+(1-\pi)p_N(x)$:
$$R(f)=\pi\,\mathbb E_P[\ell(f,+1)]+\mathbb E_U[\ell(f,-1)]-\pi\,\mathbb E_P[\ell(f,-1)]$$
(unbiased PU estimator, du Plessis et al. 2014/2015). With flexible models, the negative-risk term $\mathbb E_U[\ell(f,-1)]-\pi\mathbb E_P[\ell(f,-1)]$ can become **negative** (overfitting). **nnPU** (Kiryo et al. 2017) clamps it: $\max\big(0,\cdot\big)$ with gradient correction, enabling deep PU learning ([[Surrogate Losses and Calibration]], [[Classification Loss Functions]]).

## Other approaches
Two-step methods (identify reliable negatives, then train), biased SVM, probabilistic/EM-based models, self-training ([[Semi-Supervised Learning]]), generative PU (GAN-based).

## Evaluation
True negatives unknown, so metrics need care: use held-out labeled positives to estimate recall; $F_1$-like criteria with class prior ([[Classification Metrics]]); sensitivity to $\pi$ misspecification.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Negative empirical risk, overfitting | Flexible model, unbiased estimator | Track negative-risk term | nnPU |
| Wrong threshold | Misestimated prior $\pi$ | Sensitivity | Estimate $\pi$ carefully |
| Biased labeling | SCAR violated | Labeled vs population features | Propensity weighting |

## Links
Related: [[Weak Supervision and Noisy Labels]], [[Anomaly Detection in Time Series]].
