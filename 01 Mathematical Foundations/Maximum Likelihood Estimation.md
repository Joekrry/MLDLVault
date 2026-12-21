---
tags: [statistics, estimation, loss-functions]
status: complete
---

# Maximum Likelihood Estimation

## Definition
For i.i.d. data $x_1,\dots,x_n$ from $p(x\mid\theta)$:
$$\hat\theta_{\text{MLE}} = \arg\max_\theta \prod_{i=1}^n p(x_i\mid\theta) = \arg\min_\theta\; \underbrace{-\sum_{i=1}^n \log p(x_i\mid\theta)}_{\text{negative log-likelihood (NLL)}} .$$
For supervised learning use the conditional $p(y\mid x,\theta)$.

## Equivalence with cross-entropy and KL
Let $\hat p$ be the empirical distribution. Then
$$\frac1n \mathrm{NLL}(\theta) = -\mathbb{E}_{\hat p}[\log p_\theta] = H(\hat p, p_\theta) = H(\hat p) + \mathrm{KL}(\hat p\,\|\,p_\theta).$$
$H(\hat p)$ does not depend on $\theta$, so minimizing NLL = minimizing cross-entropy = minimizing $\mathrm{KL}(\hat p\|p_\theta)$. See [[Entropy and Cross-Entropy]] and [[KL Divergence]].

## Noise model determines the loss
| Assumed $p(y\mid x)$ | Per-example NLL (up to constants) | Resulting loss |
|---|---|---|
| Gaussian $\mathcal N(f_\theta(x),\sigma^2)$ | $\frac{(y-f_\theta(x))^2}{2\sigma^2}$ | MSE |
| Laplace$(f_\theta(x), b)$ | $\frac{\lvert y-f_\theta(x)\rvert}{b}$ | MAE |
| Bernoulli$(\mathrm{sigmoid}(z))$ | $-y\log p-(1-y)\log(1-p)$ | binary cross-entropy |
| Categorical$(\mathrm{softmax}(z))$ | $-\log p_{y}$ | cross-entropy |
| Gaussian with predicted $\mu_\theta(x),\sigma_\theta^2(x)$ | $\frac{(y-\mu)^2}{2\sigma^2}+\frac12\log\sigma^2$ | heteroscedastic Gaussian NLL |
| Poisson$(\lambda_\theta(x))$ | $\lambda - y\log\lambda$ (+ const) | Poisson NLL |

Choosing a loss is choosing a noise model. MSE is sensitive to outliers because the Gaussian has light tails; MAE corresponds to heavier Laplace tails.

## Properties (under regularity conditions)
- **Consistency**: $\hat\theta\to\theta_0$ if the model is correctly specified and $\theta_0$ is identifiable.
- **Asymptotic normality**: $\sqrt n(\hat\theta-\theta_0)\to\mathcal N\big(0, I(\theta_0)^{-1}\big)$ with $I$ the Fisher information. See [[Fisher Information and Cramer-Rao Bound]].
- **Asymptotic efficiency**: attains the Cramer-Rao bound as $n\to\infty$.
- **Invariance**: if $\hat\theta$ is the MLE then $g(\hat\theta)$ is the MLE of $g(\theta)$.
- **Finite-sample bias is possible**: the Gaussian variance MLE $\hat\sigma^2=\frac1n\sum(x_i-\bar x)^2$ has expectation $\frac{n-1}{n}\sigma^2$.

## Failure modes
- **Misspecification**: $\hat\theta$ converges to the parameter minimizing $\mathrm{KL}(p_{\text{data}}\|p_\theta)$ within the model family, not to the truth.
- **Unbounded likelihood**: in Gaussian mixtures, a component centered on one point with variance $\to0$ sends the likelihood to infinity. See [[Gaussian Mixture Models and EM]].
- **Separable data**: in [[Logistic Regression]] with linearly separable classes the MLE does not exist ($\lVert w\rVert\to\infty$). Regularize.
- **Small $n$ / many parameters**: high variance. Add a prior: [[Maximum A Posteriori and Bayesian Inference]], [[Regularization as MAP Estimation]].
- **Numerical**: $\log 0$. Work in log space; see [[Numerical Stability Tricks]].

## Diagnostics
- Sanity-check the initial loss against the loss of predicting the marginal distribution (see [[Training Debugging Playbook]]).
- Compare achieved NLL with the label entropy baseline; a model barely below it has learned little.
- A Gaussian-NLL model whose predicted variance collapses or explodes signals optimization or outlier problems.

## Links
Related: [[Estimators Bias and Consistency]], [[Exponential Family]], [[Generalized Linear Models]], [[Classification Loss Functions]], [[Regression Loss Functions]].
