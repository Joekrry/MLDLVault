---
tags: [probability, bayesian]
status: complete
---

# Bayes' Theorem and Conjugate Priors

## Bayes' theorem
$p(\theta\mid D)=\frac{p(D\mid\theta)p(\theta)}{p(D)}$, posterior = likelihood × prior / evidence, with $p(D)=\int p(D\mid\theta)p(\theta)d\theta$. **Posterior predictive:** $p(x^*\mid D)=\int p(x^*\mid\theta)p(\theta\mid D)d\theta$, averaging over parameter uncertainty.

## Conjugacy
A prior is conjugate if the posterior has the same form, giving closed-form updates.
| Likelihood | Prior | Posterior |
|---|---|---|
| Bernoulli/Binomial ($k$ successes in $n$) | Beta($a,b$) | Beta($a+k,\,b+n-k$) |
| Categorical/Multinomial | Dirichlet($\alpha$) | Dirichlet($\alpha+\text{counts}$) |
| Poisson | Gamma($a,b$) | Gamma($a+\sum x,\,b+n$) |
| Gaussian, known $\sigma^2$, unknown mean ($\mu_0,\tau_0^2$) | Gaussian | precision adds: $\frac1{\tau_n^2}=\frac1{\tau_0^2}+\frac n{\sigma^2}$; mean is precision-weighted |

## Beta-Binomial example
Prior Beta(1,1) (uniform), data 7 heads in 10 flips: posterior Beta(8,4), mean $8/12$. Posterior mean $\frac{a+k}{a+b+n}$ interpolates the prior mean and the MLE $k/n$; prior parameters act as pseudo-counts.

## Behavior
With enough data the posterior concentrates around the MLE, independent of the prior (Bernstein-von Mises, under regularity). With little data, the prior matters. The MAP estimate and L2/L1 penalties arise from Gaussian/Laplace priors ([[Regularization as MAP Estimation]], [[Maximum A Posteriori and Bayesian Inference]]).

## Pitfalls
Conjugacy is convenience, not truth; prior choice and sensitivity analysis matter. The evidence $p(D)$ is intractable for most models, requiring MCMC or variational inference ([[Variational Inference]]).

## Links
Related: [[Exponential Family]], [[Probability Axioms and Conditioning]].
