---
tags: [supervised, generative, classification]
status: complete
---

# Naive Bayes

## Model
Assume features are conditionally independent given the class: $p(x\mid y)=\prod_jp(x_j\mid y)$. Classify with $\arg\max_k\ln\pi_k+\sum_j\ln p(x_j\mid k)$ ([[Probability Axioms and Conditioning]], [[Bayes Theorem and Conjugate Priors]]). Reduces a $d$-dimensional density estimation to $d$ one-dimensional ones: $O(d)$ parameters per class, trained by counting.

## Variants
| Variant | $p(x_j\mid y)$ | Use |
|---|---|---|
| Gaussian | $\mathcal N(\mu_{jk},\sigma_{jk}^2)$ | Continuous features |
| Multinomial | Word-count multinomial | Text |
| Bernoulli | Binary presence | Short text |
| Categorical | Table per feature | Discrete |

## Smoothing
Zero counts yield zero probability for entire documents. Laplace/additive smoothing: $\hat p(x_j=v\mid k)=\frac{n_{jvk}+\alpha}{n_k+\alpha V}$, the posterior mean under a symmetric Dirichlet prior (MAP/Bayes, [[Bayes Theorem and Conjugate Priors]]). Work in log space ([[Numerical Stability Tricks]]).

## Why it works despite wrong assumption
Independence is rarely true, so probabilities are badly calibrated (overconfident, pushed to 0/1) but the argmax decision can still be right if dependencies affect all classes similarly (Domingos and Pazzani 1997). High bias, low variance: good with little data and many features, strong baseline for text. Becomes a logistic-regression-form linear classifier for exponential-family variants; Discriminative models usually win with more data (Ng and Jordan 2001).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Overconfident probabilities | Correlated features double counted | Reliability diagram ([[Calibration]]) | Recalibrate |
| Dominated by many redundant features | Dependence | Feature correlations | Feature selection |
| Zero-frequency collapse | No smoothing | Counts | Smoothing |

## Links
Related: [[Linear and Quadratic Discriminant Analysis]], [[Logistic Regression]].
