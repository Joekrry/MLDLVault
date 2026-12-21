---
tags: [probabilistic-models, optimization, gaussian-process]
status: complete
---

# Bayesian Optimization

## Problem
Minimize an expensive black-box function $f$ (no gradients, noisy evaluations, e.g. hyperparameter tuning, experimental design) with few evaluations ([[Hyperparameter Optimization]]).

## Loop
1. Fit a probabilistic **surrogate** to observations $D_t$: usually a Gaussian process giving mean $\mu(x)$ and variance $\sigma^2(x)$ ([[Gaussian Processes]]); alternatives: random forests (SMAC), TPE, Bayesian neural nets.
2. Maximize an **acquisition function** $a(x)$ to choose the next point; evaluate $f$; update.

## Acquisition functions
For minimization with incumbent best $f^*$ and $z=\frac{f^*-\mu(x)}{\sigma(x)}$:
- **Probability of improvement:** $\Phi(z)$.
- **Expected improvement:** $\mathbb E[\max(f^*-f(x),0)]=\sigma(x)\,[z\Phi(z)+\phi(z)]$ (closed form for GPs).
- **Lower confidence bound:** $\mu(x)-\kappa\sigma(x)$ (UCB for maximization), with $\kappa$ trading exploration/exploitation; regret bounds for GP-UCB (Srinivas et al. 2010).
- **Thompson sampling**, **knowledge gradient**, entropy-search methods; parallel/batch variants (q-EI).
The acquisition is cheap, multimodal; optimize by multi-start gradient or random search.

## Practical issues
GP cost $O(n^3)$ limits to hundreds–thousands of evaluations; high dimension ($>20$) is hard (use trust regions TuRBO, random embeddings); kernel and noise hyperparameters matter; categorical/conditional spaces need special kernels; noisy objectives require noisy-EI; initial design (Sobol/random) before modeling.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Over-exploits local region | Too little exploration | Raise $\kappa$, EI jitter |
| Surrogate misfit | Wrong kernel/warping | Log-transform, ARD kernel |
| No better than random | High dimension, noise | Fewer parameters, other methods |

## Links
Related: [[Learning Rate Selection]], [[Zeroth-Order and Evolutionary Optimization]].
