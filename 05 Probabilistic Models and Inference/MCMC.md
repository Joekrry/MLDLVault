---
tags: [probabilistic-models, inference, sampling]
aliases: [Markov Chain Monte Carlo]
status: complete
---

# MCMC

## Idea
Construct a Markov chain whose stationary distribution is the target $\pi(x)$ (known up to normalization), then use its samples ([[Stochastic Processes]]). Ergodic averages converge to expectations (ergodic theorem); the chain needs irreducibility and aperiodicity, and satisfying **detailed balance** $\pi(x)P(x\to y)=\pi(y)P(y\to x)$ is sufficient for stationarity.

## Metropolis-Hastings
Propose $x'\sim q(x'\mid x)$; accept with probability $\alpha=\min\Big(1,\frac{\pi(x')q(x\mid x')}{\pi(x)q(x'\mid x)}\Big)$, else stay. Normalizers cancel. Random-walk proposals: tune the step size, with optimal acceptance about 23% in high dimension, about 44% in one dimension (the 0.234 result is Roberts, Gelman and Gilks 1997, proved for product-form targets; the 1D figure comes from the optimal-scaling literature and has not been re-checked against its source). Too small steps: slow exploration; too large: rejections.

## Gibbs sampling
Cycle through variables, sampling each from its full conditional $p(x_i\mid x_{-i})$ (an MH special case with acceptance 1). Efficient when conditionals are easy (conjugate models, [[Bayes Theorem and Conjugate Priors]]); slow with strongly correlated variables; collapsed Gibbs improves mixing ([[Topic Models]]).

## Diagnostics
- **Burn-in** and thinning (thinning is rarely needed for estimates).
- **Multiple chains** from dispersed starts; Gelman-Rubin $\hat R$ (compare between- and within-chain variance; $\hat R<1.01$ target; rank-normalized split-$\hat R$ preferred).
- **Effective sample size** $\text{ESS}=\frac n{1+2\sum_k\rho_k}$ from autocorrelation ([[Law of Large Numbers and CLT]]); trace plots; divergence checks (HMC).
Convergence cannot be proven from samples; multimodality can hide.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Stuck in one mode | Multimodal target | Tempering, multiple chains, better proposals |
| High autocorrelation | Correlated parameters | Reparameterize, HMC ([[Hamiltonian Monte Carlo]]) |
| $\hat R>1.1$ | Not converged | Longer runs |
| Wrong results silently | Incorrect log-density | Test on known cases |

## Links
Related: [[Sampling Methods]], [[Langevin Dynamics]].
