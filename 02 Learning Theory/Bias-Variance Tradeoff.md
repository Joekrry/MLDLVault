---
tags: [learning-theory, generalization, diagnostics]
status: complete
---

# Bias-Variance Tradeoff

## Intuition
A trained model is a random object: a different training set gives a different fitted function. Expected test error splits into three parts:
- **Bias**: error from the model's average prediction being systematically off (the class cannot represent the truth, or is over-regularized).
- **Variance**: error from the prediction changing from one training set to the next.
- **Noise**: error no model can remove.

## Setup
Data are generated as $y = f(x) + \varepsilon$ with $\mathbb{E}[\varepsilon]=0$, $\mathrm{Var}(\varepsilon)=\sigma^2$, and $\varepsilon$ independent of the training set $D$. A learner maps $D$ to $\hat f_D$. Define the average predictor $\bar f(x) = \mathbb{E}_D[\hat f_D(x)]$.

## Derivation (squared loss, fixed $x$)
Write
$$y - \hat f_D(x) = \underbrace{(f(x)-\bar f(x))}_{a} + \underbrace{(\bar f(x)-\hat f_D(x))}_{b} + \varepsilon .$$
Square and take $\mathbb{E}_{D,\varepsilon}$. Cross terms vanish:
- $\mathbb{E}[ab] = a\,\mathbb{E}_D[\bar f-\hat f_D] = 0$ because $a$ is constant in $D$ and $\mathbb{E}_D[\hat f_D]=\bar f$.
- $\mathbb{E}[a\varepsilon]=\mathbb{E}[b\varepsilon]=0$ because $\varepsilon$ is independent of $D$ and has mean zero.

Result:
$$\mathbb{E}\big[(y-\hat f_D(x))^2\big] = \underbrace{(f(x)-\bar f(x))^2}_{\text{Bias}^2} + \underbrace{\mathbb{E}_D\big[(\hat f_D(x)-\bar f(x))^2\big]}_{\text{Variance}} + \underbrace{\sigma^2}_{\text{Noise}} .$$
Averaging over $x\sim p(x)$ gives expected test MSE.

## Worked example: ridge regression (fixed design)
Model $y = X\beta + \varepsilon$, $\mathrm{Cov}(\varepsilon)=\sigma^2 I$, estimator $\hat\beta_\lambda = (X^\top X+\lambda I)^{-1}X^\top y$.

- Mean: $\mathbb{E}[\hat\beta_\lambda] = (X^\top X+\lambda I)^{-1}X^\top X\,\beta$.
- Bias: $\mathbb{E}[\hat\beta_\lambda]-\beta = -\lambda (X^\top X+\lambda I)^{-1}\beta$.
- Covariance: $\sigma^2 (X^\top X+\lambda I)^{-1}X^\top X (X^\top X+\lambda I)^{-1}$.

With the SVD $X = UDV^\top$ and singular values $d_i$, in the $V$ basis (coordinates $\tilde\beta_i$):
- bias of coordinate $i$: $-\dfrac{\lambda}{d_i^2+\lambda}\tilde\beta_i$
- variance of coordinate $i$: $\sigma^2\dfrac{d_i^2}{(d_i^2+\lambda)^2}$

At $\lambda=0$ the variance is $\sigma^2/d_i^2$, which is huge along directions with small $d_i$ (ill-conditioned directions). Increasing $\lambda$ damps exactly those directions, trading a little bias for a large variance reduction. See [[Ridge Regression]] and [[Regularization as MAP Estimation]].

## Diagnosing from error numbers
Compare against a reference level (human-level performance or a Bayes-error estimate; see [[Establishing Baselines and Bayes Error Estimates]]).

| Quantity | How to compute | Large value means |
|---|---|---|
| Avoidable bias | train error - reference error | underfitting |
| Variance | validation error - train error | overfitting / too little data |
| Validation overfit | test error - validation error | too many tuning rounds on the validation set |
| Shift | deployment error - test error | data distribution differs |

| Regime | Train error | Val error | Typical levers |
|---|---|---|---|
| High bias | high | about equal to train | larger model, better features, less regularization, longer or better optimization |
| High variance | low | much higher than train | more data, regularization, augmentation, ensembling or bagging, smaller model, early stopping |
| Both | high | higher still | fix bias first, then variance |

More data does not fix bias. A larger model alone does not fix variance. Bagging reduces variance without raising bias much (see [[Bagging and Variance Reduction]]).

## Estimating bias and variance empirically
Train $K$ models on bootstrap resamples (or different seeds and data subsets). At each test point compute the mean prediction across models and the spread around it. The spread estimates variance. Bias cannot be separated cleanly from noise $\sigma^2$ when only noisy labels are available.

## Caveats
- **Other losses**: 0-1 loss for classification does not decompose additively in the same way; several competing definitions exist (Kong and Dietterich 1995, Domingos 2000).
- **Source of variance**: in deep learning, randomness from initialization and data order also contributes to variance, not only the training sample.
- **The U-shaped curve is not universal**: past the interpolation threshold, test error can fall again (double descent). See [[Double Descent and Interpolation]].

## Links
Prerequisites: [[Expectation Variance and Covariance]], [[Supervised Learning Formalism]]. Related: [[Learning Curves]], [[Generalization Gap]], [[Underfitting Playbook]], [[Overfitting Playbook]].

## References
- Geman, Bienenstock, Doursat (1992), Neural Networks and the Bias/Variance Dilemma.
- Hastie, Tibshirani, Friedman, The Elements of Statistical Learning, chapter 7.
- Belkin et al. (2019), Reconciling modern machine-learning practice and the classical bias-variance trade-off, PNAS.
- Nakkiran et al. (2019), Deep Double Descent.
