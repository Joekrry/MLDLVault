---
tags: [probability, sampling, monte-carlo]
status: complete
---

# Sampling Methods

## Inverse CDF
If $U\sim\text{Uniform}(0,1)$ then $X=F^{-1}(U)$ has CDF $F$ ([[Random Variables and Distributions]]). Example: $X=-\ln(U)/\lambda$ is Exponential($\lambda$). Gaussian samples: Box-Muller $z=\sqrt{-2\ln u_1}\cos(2\pi u_2)$.

## Rejection sampling
To sample from $p\propto\tilde p$, find proposal $q$ and $M$ with $\tilde p\le Mq$. Draw $x\sim q$, $u\sim U(0,1)$; accept if $u\le\tilde p(x)/(Mq(x))$. Acceptance rate is $\int\tilde p/M$; in high dimension $M$ grows exponentially, so it becomes useless.

## Importance sampling
$\mathbb E_p[f]=\mathbb E_q[f\,w]$ with $w=p/q$; estimate $\frac1n\sum f(x_i)w(x_i)$ with $x_i\sim q$. Self-normalized version handles unnormalized $p$ (biased, consistent). Variance is finite only if $q$ has heavier tails than $p\lvert f\rvert$; diagnose with effective sample size $\text{ESS}=\frac{(\sum w_i)^2}{\sum w_i^2}$. Off-policy RL and counterfactual evaluation use it ([[Offline versus Online Evaluation]]).

## Reparameterization trick
Write $z=g_\phi(\epsilon)$ with $\epsilon\sim p(\epsilon)$ independent of $\phi$ (e.g. $z=\mu+\sigma\epsilon$). Then $\nabla_\phi\mathbb E_{p_\phi}[f(z)]=\mathbb E_\epsilon[\nabla_\phi f(g_\phi(\epsilon))]$, low-variance pathwise gradient used in VAEs ([[Variational Autoencoders]]). Not available for discrete variables (use score function, [[Monte Carlo Estimation]], or Gumbel-softmax relaxation).

## MCMC
For intractable normalizers, build a Markov chain with stationary distribution $p$ ([[Markov Chain Monte Carlo]], [[Stochastic Processes]]).

## Pitfalls
Importance weights can be dominated by a few samples; rejection fails in high dimensions; pseudo-random generators need seeding ([[Pseudo-Random Numbers and Reproducibility]]).

## Links
Related: [[Integration and Change of Variables]].
