---
tags: [probabilistic-models, inference, latent-variable]
status: complete
---

# Expectation Maximization

## Problem
Maximize the marginal likelihood $\ln p(x\mid\theta)=\ln\sum_zp(x,z\mid\theta)$ of a model with latent $z$. The log of a sum prevents closed forms.

## Derivation via the ELBO
For any distribution $q(z)$, by Jensen ([[Convex Sets and Functions]]):
$$\ln p(x\mid\theta)=\underbrace{\mathbb E_q[\ln p(x,z\mid\theta)]+H(q)}_{\mathcal F(q,\theta)}+\mathrm{KL}\big(q\Vert p(z\mid x,\theta)\big)\ge\mathcal F(q,\theta).$$
- **E-step:** $q^{(t+1)}=p(z\mid x,\theta^{(t)})$ sets the KL to zero, making the bound tight at $\theta^{(t)}$.
- **M-step:** $\theta^{(t+1)}=\arg\max_\theta\mathbb E_{q^{(t+1)}}[\ln p(x,z\mid\theta)]$.
**Monotonicity:** $\ln p(x\mid\theta^{(t+1)})\ge\mathcal F(q^{(t+1)},\theta^{(t+1)})\ge\mathcal F(q^{(t+1)},\theta^{(t)})=\ln p(x\mid\theta^{(t)})$. So the likelihood never decreases; convergence to a stationary point (local maximum or saddle), not necessarily global ([[KL Divergence]]).

## Examples
Gaussian mixtures ([[Gaussian Mixture Models and EM]]), HMMs (Baum-Welch, [[Hidden Markov Models]]), factor analysis ([[Probabilistic PCA and Factor Analysis]]), missing data. Exponential-family complete-data likelihoods give M-steps in closed form via expected sufficient statistics ([[Exponential Family]]).

## Variants
Generalized EM (partial M-step that increases $\mathcal F$), incremental/online EM, MAP-EM (priors), variational EM (restrict $q$ to a tractable family when the posterior is intractable, [[Variational Inference]]), Monte Carlo EM (sample the E-step, [[MCMC]]).

## Properties
Linear (often slow) convergence, rate set by the fraction of missing information; sensitive to initialization (use multiple restarts); each iteration is cheap and monotone, no step size.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Different results per init | Local optima | Restarts, good init |
| Likelihood unbounded | Degenerate solutions (e.g. variance $\to0$) | Priors/regularization |
| Very slow near optimum | Large missing information | Acceleration, direct gradient ascent |
| Non-identifiability | Label switching, rotation | Constraints |

## Links
Related: [[Maximum Likelihood Estimation]], [[Maximum A Posteriori and Bayesian Inference]].
