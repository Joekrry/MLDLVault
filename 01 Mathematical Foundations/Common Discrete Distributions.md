---
tags: [probability, distributions, discrete]
status: complete
---

# Common Discrete Distributions

| Distribution | PMF | Mean | Variance | Use |
|---|---|---|---|---|
| Bernoulli($p$) | $p^x(1-p)^{1-x}$ | $p$ | $p(1-p)$ | Binary label |
| Binomial($n,p$) | $\binom nxp^x(1-p)^{n-x}$ | $np$ | $np(1-p)$ | Count of successes |
| Categorical($\pi$) | $\prod_k\pi_k^{[x=k]}$ | | | Class label ([[Classification Loss Functions]]) |
| Multinomial($n,\pi$) | $\frac{n!}{\prod x_k!}\prod\pi_k^{x_k}$ | $n\pi_k$ | $n\pi_k(1-\pi_k)$ | Word counts |
| Poisson($\lambda$) | $\frac{\lambda^xe^{-\lambda}}{x!}$ | $\lambda$ | $\lambda$ | Event counts, rare events |
| Geometric($p$) | $(1-p)^{x-1}p$ | $1/p$ | $(1-p)/p^2$ | Trials until first success |
| Negative binomial | | | var $>$ mean | Overdispersed counts |

## Relations
Binomial$\to$Poisson as $n\to\infty$, $np=\lambda$ fixed; sum of independent Bernoullis is Binomial; Poisson sum is Poisson; Binomial is approximately Gaussian for large $n$ ([[Law of Large Numbers and CLT]]). Categorical is the one-hot case of Multinomial with $n=1$; softmax parameterizes $\pi$.

## Estimation
MLE of Bernoulli $p$ is the sample mean; of Poisson $\lambda$ the sample mean ([[Maximum Likelihood Estimation]]). Conjugate priors: Beta for Bernoulli/Binomial, Dirichlet for Categorical/Multinomial, Gamma for Poisson ([[Bayes Theorem and Conjugate Priors]]).

## Pitfalls
Count data with variance larger than mean violates Poisson (use negative binomial). Zero-inflation needs a mixture. Categorical models over large vocabularies need sampled or hierarchical softmax.

## Links
Related: [[Exponential Family]], [[Common Continuous Distributions]].
