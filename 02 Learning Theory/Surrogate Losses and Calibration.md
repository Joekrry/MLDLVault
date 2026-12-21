---
tags: [learning-theory, surrogate-loss, consistency]
status: complete
---

# Surrogate Losses and Calibration

## Why surrogates
0-1 loss $\mathbb 1[\operatorname{sign}f(x)\ne y]$ is nonconvex and non-differentiable; minimizing it is NP-hard in general. Replace it with a convex margin loss $\phi(yf(x))$:
| Loss | $\phi(m)$ |
|---|---|
| 0-1 | $\mathbb 1[m\le0]$ |
| Hinge | $\max(0,1-m)$ |
| Logistic | $\ln(1+e^{-m})$ |
| Exponential | $e^{-m}$ |
| Squared | $(1-m)^2$ |
All except 0-1 are convex upper bounds (up to scaling) on 0-1 loss.

## Classification calibration
A surrogate is **classification-calibrated** if minimizing its conditional risk over $f$ yields predictions with the same sign as the Bayes classifier (for $\eta(x)=P(y=1\mid x)\ne\frac12$). Bartlett, Jordan and McAuliffe (2006): a convex $\phi$ is calibrated iff differentiable at 0 with $\phi'(0)<0$. Logistic, exponential, squared and hinge qualify. Moreover, excess 0-1 risk is bounded by a function of excess surrogate risk: $R_{0\text{-}1}(f)-R^*\le\psi^{-1}(R_\phi(f)-R_\phi^*)$ (e.g. $\le\sqrt{2\cdot\text{excess}}$ for squared/exponential/logistic; $=$ excess for hinge), giving **Bayes consistency**: surrogate risk $\to$ optimal implies 0-1 risk $\to$ optimal.

## Probability estimation
Logistic minimizer: $f^*(x)=\ln\frac{\eta}{1-\eta}$ (log-odds); squared loss gives $2\eta-1$; exponential gives $\tfrac12\ln\frac\eta{1-\eta}$; hinge gives $\operatorname{sign}(2\eta-1)$ and so does not estimate probabilities. Proper losses are those whose minimizers recover $\eta$ ([[Probabilistic Scoring Rules]]).

## Pitfalls
Consistency is asymptotic and over all measurable $f$; with restricted classes and finite data, surrogate choice affects outcomes (outlier sensitivity of exponential loss, robustness of bounded losses under label noise, [[Label Noise Diagnosis]]). Multiclass calibration is more subtle than binary.

## Links
Related: [[Classification Loss Functions]], [[Margin Theory]].
