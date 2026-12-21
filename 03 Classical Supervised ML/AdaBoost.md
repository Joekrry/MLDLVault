---
tags: [supervised, ensembles, boosting]
status: complete
---

# AdaBoost

## Algorithm
Binary labels $y\in\{\pm1\}$, weak learners $h_t$ (e.g. decision stumps) (Freund and Schapire 1997). Initialize weights $w_i=1/n$. For $t=1..T$:
1. Fit $h_t$ minimizing weighted error $\epsilon_t=\sum_iw_i\mathbb 1[h_t(x_i)\ne y_i]$.
2. $\alpha_t=\tfrac12\ln\frac{1-\epsilon_t}{\epsilon_t}$.
3. $w_i\leftarrow w_ie^{-\alpha_ty_ih_t(x_i)}$, normalize.
Output $H(x)=\operatorname{sign}\sum\alpha_th_t(x)$. Misclassified points gain weight; the next learner focuses on them.

## Exponential-loss view
AdaBoost is stagewise additive modeling that minimizes exponential loss $\sum e^{-y_iF(x_i)}$ with $F=\sum\alpha_th_t$ (Friedman, Hastie and Tibshirani 2000): given $F_{t-1}$, the optimal $(\alpha_t,h_t)$ in closed form are exactly the steps above. The population minimizer is $F^*(x)=\tfrac12\ln\frac{P(y=1\mid x)}{P(y=-1\mid x)}$ ([[Surrogate Losses and Calibration]]). Training error drops exponentially: $\le\prod_t2\sqrt{\epsilon_t(1-\epsilon_t)}\le e^{-2\sum\gamma_t^2}$ with edge $\gamma_t=\tfrac12-\epsilon_t$.

## Margin view
Test error often keeps decreasing after training error reaches zero because margins $yF(x)/\sum\alpha_t$ keep growing ([[Margin Theory]]); explanation is partial.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Sensitive to label noise/outliers | Exponential loss weights mislabeled points ever higher | Weight concentration | Robust boosting, LogitBoost, [[Gradient Boosting]] with logistic loss |
| Overfit with complex learners | Weak learner too strong | Validation vs $T$ | Stumps, early stopping |
| Poor probabilities | Exponential loss | [[Calibration]] | Calibrate |

## Links
Related: [[Gradient Boosting]], [[Online Learning and Regret]].
