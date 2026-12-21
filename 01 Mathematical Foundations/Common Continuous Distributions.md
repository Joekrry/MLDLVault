---
tags: [probability, distributions, continuous]
status: complete
---

# Common Continuous Distributions

| Distribution | Density | Mean / variance | Role |
|---|---|---|---|
| Uniform($a,b$) | $\frac1{b-a}$ | $\frac{a+b}2$, $\frac{(b-a)^2}{12}$ | Base for sampling |
| Gaussian($\mu,\sigma^2$) | $\frac1{\sqrt{2\pi\sigma^2}}e^{-(x-\mu)^2/2\sigma^2}$ | $\mu,\sigma^2$ | Noise, CLT, priors |
| Laplace($\mu,b$) | $\frac1{2b}e^{-\lvert x-\mu\rvert/b}$ | $\mu,2b^2$ | L1 prior, robust loss |
| Exponential($\lambda$) | $\lambda e^{-\lambda x}$ | $1/\lambda$, $1/\lambda^2$ | Waiting times; memoryless |
| Gamma($k,\theta$) | $\frac{x^{k-1}e^{-x/\theta}}{\Gamma(k)\theta^k}$ | $k\theta$, $k\theta^2$ | Positive quantities, precision priors |
| Beta($a,b$) | $\frac{x^{a-1}(1-x)^{b-1}}{B(a,b)}$ | $\frac a{a+b}$ | Probabilities |
| Dirichlet($\alpha$) | $\propto\prod x_k^{\alpha_k-1}$ | $\alpha_k/\alpha_0$ | Distributions on the simplex |
| Student-$t$($\nu$) | heavy tails | var $\frac\nu{\nu-2}$ for $\nu>2$ | Robust modeling |
| Log-normal | $\exp$ of a Gaussian | | Positive skewed data |

## Relations
Sum of independent Gaussians is Gaussian; Gaussian squared gives $\chi^2$ (a Gamma); ratio of Gaussian to scaled $\chi$ gives Student-$t$ (Gaussian with Gamma-distributed precision, a scale mixture); Dirichlet marginals are Beta; Exponential is Gamma with $k=1$.
Gaussian is the maximum-entropy distribution given mean and variance ([[Maximum Entropy Principle]]); L2 and L1 penalties correspond to Gaussian and Laplace priors ([[Regularization as MAP Estimation]]).

## Pitfalls
Heavy-tailed data (Student-$t$ with small $\nu$, Cauchy at $\nu=1$) break Gaussian assumptions and moment-based estimators. Gaussian likelihood on bounded or positive data mis-specifies tails. Densities above 1 are fine.

## Links
Related: [[Multivariate Gaussian]], [[Exponential Family]], [[Common Discrete Distributions]].
