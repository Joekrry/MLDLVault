---
tags: [probabilistic-models, filtering, monte-carlo]
status: complete
---

# Particle Filters

## Idea
Approximate the filtering distribution $p(x_t\mid y_{1:t})$ of a nonlinear/non-Gaussian state-space model by weighted samples (particles) $\{x_t^{(i)},w_t^{(i)}\}_{i=1}^N$ ([[Kalman Filter and State-Space Models]]).

## Sequential importance resampling
At each step $t$:
1. **Propagate:** sample $x_t^{(i)}\sim q(x_t\mid x_{t-1}^{(i)},y_t)$ (bootstrap filter: the transition prior $p(x_t\mid x_{t-1})$).
2. **Weight:** $w_t^{(i)}\propto w_{t-1}^{(i)}\frac{p(y_t\mid x_t^{(i)})p(x_t^{(i)}\mid x_{t-1}^{(i)})}{q(x_t^{(i)}\mid x_{t-1}^{(i)},y_t)}$; normalize (bootstrap: $w\propto p(y_t\mid x_t)$) ([[Sampling Methods]]).
3. **Resample** when the effective sample size $N_{\text{eff}}=1/\sum(w^{(i)})^2$ falls below a threshold (e.g. $N/2$): draw $N$ particles with replacement according to $w$, reset weights to $1/N$ (multinomial, systematic, stratified resampling).
Estimates $\mathbb E[f(x_t)]\approx\sum w^{(i)}f(x_t^{(i)})$ converge as $N\to\infty$; the marginal likelihood estimate $\prod_t\frac1N\sum_iw_t^{(i)}$ is unbiased (used in particle MCMC).

## Degeneracy and limitations
Without resampling, weights concentrate on one particle (weight degeneracy). Resampling introduces **sample impoverishment** (loss of diversity; path degeneracy: ancestries collapse to one lineage, hurting smoothing). Performance degrades exponentially with state dimension (curse of dimensionality); peaked likelihoods (precise sensors) waste particles, so use a good proposal (e.g. EKF/UKF-based, auxiliary particle filter).

## Uses
Robot localization, tracking, financial volatility models, epidemiology; sequential Monte Carlo for general inference.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| $N_{\text{eff}}$ collapses | Poor proposal, informative observations | Monitor $N_{\text{eff}}$ | Better proposal, more particles |
| Track lost | Particle depletion | Diversity | Roughening, jitter |
| High variance in high $d$ | Dimensionality | State dimension | Rao-Blackwellization, other methods |

## Links
Related: [[Monte Carlo Estimation]], [[Hidden Markov Models]].
