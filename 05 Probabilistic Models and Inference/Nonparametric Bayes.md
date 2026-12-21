---
tags: [probabilistic-models, bayesian, nonparametric]
status: complete
---

# Nonparametric Bayes

Bayesian models whose number of parameters can grow with the data: priors over infinite-dimensional objects (distributions, functions, feature sets).

## Dirichlet process
$G\sim\text{DP}(\alpha,G_0)$: a random distribution with base measure $G_0$ and concentration $\alpha$; draws are discrete with probability one. **Stick-breaking construction** (Sethuraman): $v_k\sim\text{Beta}(1,\alpha)$, $\pi_k=v_k\prod_{j<k}(1-v_j)$, atoms $\theta_k\sim G_0$, $G=\sum\pi_k\delta_{\theta_k}$.
**Chinese restaurant process:** integrating out $G$, the $n$-th item joins existing cluster $k$ with probability $\frac{n_k}{n-1+\alpha}$ or starts a new cluster with probability $\frac\alpha{n-1+\alpha}$ (rich-get-richer); number of clusters grows as about $\alpha\ln n$.
**DP mixture model:** $x_i\sim F(\theta_i)$, $\theta_i\sim G$: infinite mixture where the number of components is inferred (Gibbs sampling, variational truncation) ([[Gaussian Mixture Models and EM]], [[Choosing the Number of Clusters]]). Hierarchical DP shares clusters across groups (topic models without fixing $K$, [[Topic Models]]).

## Indian buffet process
Prior over binary feature-assignment matrices with unbounded latent features (each customer samples existing dishes proportional to popularity, plus new ones): infinite latent feature models (Griffiths and Ghahramani).

## Gaussian processes
GPs are nonparametric priors over functions ([[Gaussian Processes]]).

## Practical notes
Posterior inference cost and sensitivity to $\alpha$ and $G_0$; consistency of the number of clusters is not guaranteed for misspecified models (Miller and Harrison show that the posterior on the number of clusters of Dirichlet process and Pitman-Yor mixtures is inconsistent for data from a finite mixture, though the models remain good for density estimation; a prior on the number of components restores consistency); truncation (stick-breaking at $K_{\max}$) works for VI.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Many tiny spurious clusters | DP overestimates clusters | Mixture of finite mixtures, priors on $\alpha$ |
| Slow Gibbs | Poor mixing | Split-merge moves, VI |
| Sensitive to base measure | Prior influence | Sensitivity analysis |

## Links
Related: [[Bayes Theorem and Conjugate Priors]], [[MCMC]].
