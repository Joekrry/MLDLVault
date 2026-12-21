---
tags: [probabilistic-models, inference, variational]
status: complete
---

# Variational Inference

## Idea
Approximate an intractable posterior $p(z\mid x)$ by the closest member of a tractable family $\mathcal Q$ in KL: $q^*=\arg\min_{q\in\mathcal Q}\mathrm{KL}(q\Vert p(z\mid x))$. Turns inference into optimization.

## ELBO
$\ln p(x)=\text{ELBO}(q)+\mathrm{KL}(q\Vert p(z\mid x))$ with $\text{ELBO}(q)=\mathbb E_q[\ln p(x,z)]-\mathbb E_q[\ln q(z)]=\mathbb E_q[\ln p(x\mid z)]-\mathrm{KL}(q\Vert p(z))$ ([[Expectation Maximization]]). Maximizing the ELBO minimizes the KL; the ELBO lower-bounds the evidence (usable for model comparison, with a gap). Reverse-KL fitting is mode-seeking and underestimates posterior variance ([[KL Divergence]]).

## Mean-field and CAVI
Factorized family $q(z)=\prod_jq_j(z_j)$. Coordinate ascent: the optimal factor satisfies
$$\ln q_j^*(z_j)=\mathbb E_{q_{-j}}[\ln p(x,z)]+\text{const},$$
cycling updates until the ELBO converges (monotone, local optimum). For conditionally conjugate exponential-family models, updates are closed form (natural parameters updated by expected sufficient statistics, [[Exponential Family]]); used in LDA and Bayesian mixtures ([[Topic Models]]).

## Limits
Mean-field ignores posterior correlations, underestimating uncertainty and misestimating marginals; ELBO is non-convex with local optima; tractable $\mathcal Q$ may be too restrictive. Alternatives: structured families, normalizing-flow posteriors, importance-weighted bounds (IWAE), expectation propagation (forward-KL-like).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Overconfident posterior | Mean-field/reverse KL | Compare with MCMC on small problem | Richer $q$ |
| ELBO not monotone | Bug in updates | Check each update | Verify derivation |
| Poor optimum | Local maximum | Multiple inits | Annealing |
| Posterior collapse (VAE) | Strong decoder | KL term near 0 | KL annealing, [[VAE Failure Modes]] |

## Links
Related: [[Stochastic Variational Inference]], [[Calculus of Variations]].
