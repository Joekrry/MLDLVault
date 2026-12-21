---
tags: [learning-theory, bayes-error]
status: complete
---

# Bayes Optimal Predictor and Irreducible Error

## Classification
For 0-1 loss the optimal classifier predicts the most probable class: $h^*(x)=\arg\max_yp(y\mid x)$, with Bayes error $R^*=\mathbb E_x[1-\max_yp(y\mid x)]$. No classifier, however complex, beats it. **Proof sketch:** for fixed $x$, the conditional error of predicting $\hat y$ is $1-p(\hat y\mid x)$, minimized by the mode.

## Other losses
Squared loss: optimal predictor is the conditional mean $\mathbb E[y\mid x]$, with irreducible error $\mathbb E[\operatorname{Var}(y\mid x)]$ (the $\sigma^2$ term in the decomposition of [[Bias-Variance Tradeoff]]). Absolute loss: conditional median; pinball loss: conditional quantile ([[Regression Loss Functions]]). Log loss: the true conditional distribution, with risk equal to the conditional entropy $H(Y\mid X)$ ([[Entropy and Cross-Entropy]]).

## Sources of irreducible error
Intrinsic randomness, label noise, and missing features: the Bayes error depends on the features available (adding informative features lowers it). Class-conditional overlap is the typical cause.

## Estimating and using it
Estimates via human performance, label disagreement, duplicate-conflict rates, or nearest-neighbor bounds ([[Establishing Baselines and Bayes Error Estimates]]). It sets the target for avoidable bias ([[Bias-Variance Diagnosis in Practice]]).

## Pitfalls
A model's training error below the Bayes error indicates overfitting or leakage, not a better model, since in expectation no model can have lower true error ([[Leakage Detection]]). With finite data, the Bayes predictor is only approximated.

## Links
Related: [[Supervised Learning Formalism]], [[Surrogate Losses and Calibration]].
