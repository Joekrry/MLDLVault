---
tags: [probabilistic-models, bayesian, multilevel]
status: complete
---

# Hierarchical Bayesian Models

## Idea
Groups $j=1..J$ (schools, users, hospitals) have parameters $\theta_j$ drawn from a common population distribution with **hyperparameters** $\phi$: $y_{ij}\sim p(y\mid\theta_j)$, $\theta_j\sim p(\theta\mid\phi)$, $\phi\sim p(\phi)$. Between "complete pooling" (one parameter for all) and "no pooling" (independent per group), it provides **partial pooling**.

## Partial pooling
For normal data with group mean $\theta_j\sim\mathcal N(\mu,\tau^2)$ and sampling variance $\sigma_j^2=\sigma^2/n_j$, the posterior mean of $\theta_j$ is a precision-weighted compromise:
$$\hat\theta_j=\frac{\bar y_j/\sigma_j^2+\mu/\tau^2}{1/\sigma_j^2+1/\tau^2}.$$
Groups with little data shrink more toward the population mean $\mu$; large groups barely shrink ([[Bayes Theorem and Conjugate Priors]]). This is James-Stein-like shrinkage ([[Estimators Bias and Consistency]]) and equals the ridge/mixed-effects (random-intercept) solution ([[Ridge Regression]]). Eight-schools example (Rubin 1981; Gelman et al.) illustrates it.

## Inference
Posterior over $(\theta,\phi)$ via MCMC/HMC ([[Hamiltonian Monte Carlo]]) or VI; empirical Bayes estimates $\phi$ by marginal likelihood and plugs it in (cheaper, understates uncertainty). Weakly informative priors on scale parameters ($\tau$) are important: flat priors on $\tau$ can yield improper or misleading posteriors with few groups.

## Geometry and reparameterization
When $\tau$ is small, "funnel" posterior geometry causes divergences; use **non-centered parameterization** $\theta_j=\mu+\tau\eta_j$, $\eta_j\sim\mathcal N(0,1)$.

## Uses
Multilevel regression, A/B tests across segments, recommender cold-start, small-area estimation, meta-analysis.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Divergences/funnel | Centered parameterization | Non-centered |
| Over-shrinkage | Misspecified population distribution | Heavier-tailed population prior |
| $\tau$ poorly identified | Few groups | Informative prior |

## Links
Related: [[Maximum A Posteriori and Bayesian Inference]], [[Subgroup Performance Gaps]].
