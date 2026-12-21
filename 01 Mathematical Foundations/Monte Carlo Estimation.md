---
tags: [probability, monte-carlo, variance-reduction]
status: complete
---

# Monte Carlo Estimation

## Estimator
$\mathbb E_p[f(X)]\approx\hat\mu=\frac1n\sum f(x_i)$, $x_i\sim p$. Unbiased, with $\operatorname{Var}(\hat\mu)=\sigma_f^2/n$, so error $\propto1/\sqrt n$ regardless of dimension ([[Law of Large Numbers and CLT]]).

## Variance reduction
- **Control variates:** use $g$ with known mean $\mu_g$: $\hat\mu_{cv}=\frac1n\sum[f(x_i)-c(g(x_i)-\mu_g)]$; optimal $c=\operatorname{Cov}(f,g)/\operatorname{Var}(g)$ gives variance factor $(1-\rho_{fg}^2)$.
- **Antithetic variates:** pair $x$ with a negatively correlated twin.
- **Importance sampling** ([[Sampling Methods]]), stratification, quasi-Monte Carlo (low-discrepancy sequences).
- **Rao-Blackwellization:** replace $f$ by $\mathbb E[f\mid Y]$ to reduce variance (law of total variance, [[Expectation Variance and Covariance]]).

## Gradients of expectations
**Score-function (REINFORCE) estimator:** $\nabla_\phi\mathbb E_{p_\phi}[f(z)]=\mathbb E[f(z)\nabla_\phi\ln p_\phi(z)]$. Works for discrete and non-differentiable $f$ but has high variance; subtract a baseline $b$ (control variate): $\mathbb E[(f-b)\nabla\ln p_\phi]$ remains unbiased since $\mathbb E[\nabla\ln p_\phi]=0$ ([[Policy Gradient Methods]]). Compare with the reparameterization estimator, which usually has lower variance when applicable ([[Sampling Methods]]).

## Practical
Report standard errors, use multiple chains/seeds; autocorrelation in MCMC reduces effective sample size.

## Pitfalls
Rare-event estimation needs importance sampling; heavy tails break $1/\sqrt n$ behavior; the baseline must not depend on the sampled action to stay unbiased.

## Links
Related: [[Concentration Inequalities]], [[Variational Autoencoders]].
