---
tags: [statistics, bayesian, map]
status: complete
---

# Maximum A Posteriori and Bayesian Inference

## MAP
$\hat\theta_{\text{MAP}}=\arg\max_\theta p(\theta\mid D)=\arg\max[\ln p(D\mid\theta)+\ln p(\theta)]$. It is penalized MLE: Gaussian prior gives L2, Laplace prior gives L1 ([[Regularization as MAP Estimation]]). With a flat prior, MAP equals MLE ([[Maximum Likelihood Estimation]]).

## Full Bayesian inference
Keep the whole posterior $p(\theta\mid D)\propto p(D\mid\theta)p(\theta)$ ([[Bayes Theorem and Conjugate Priors]]); predict by averaging: $p(x^*\mid D)=\mathbb E_{\theta\mid D}[p(x^*\mid\theta)]$. This accounts for parameter uncertainty and tends to be better calibrated than a point estimate. Posterior summaries: mean, median, credible intervals ([[Confidence and Credible Intervals]]). Model comparison by evidence $p(D\mid M)$ penalizes complexity automatically (Occam factor).

## Approximations
Laplace approximation: Gaussian at the MAP with covariance $(-\nabla^2\ln p(\theta\mid D))^{-1}$ ([[Taylor Expansion]]); variational inference ([[Variational Inference]]); MCMC ([[Markov Chain Monte Carlo]]).

## Pitfalls
- MAP is not invariant under reparameterization: the density mode moves with the Jacobian ([[Integration and Change of Variables]]); posterior mean and credible intervals behave better.
- In high-dimensional posteriors the mode is atypical (mass lies in a shell), so MAP can be misleading.
- Priors matter with small data; check prior sensitivity. Improper priors can give improper posteriors.

## Links
Related: [[Estimators Bias and Consistency]], [[Bayesian Deep Learning]].
