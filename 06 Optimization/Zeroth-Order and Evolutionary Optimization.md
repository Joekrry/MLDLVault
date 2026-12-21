---
tags: [optimization, derivative-free, evolution]
status: complete
---

# Zeroth-Order and Evolutionary Optimization

These methods use only function evaluations, not gradients. They apply when $f$ is non-differentiable, a black box, a simulator, or has discrete outcomes.

## Random-direction gradient estimates
With smoothing $\mu$ and direction $u\sim\mathcal N(0,I)$, $\hat g=\frac{f(x+\mu u)-f(x)}{\mu}u$ is an unbiased estimate of the gradient of the Gaussian-smoothed objective $f_\mu(x)=\mathbb E_uf(x+\mu u)$. Variance grows with dimension $n$, so rates degrade by about a factor of $n$ relative to first-order methods (Nesterov and Spokoiny 2017).

## Evolution strategies
- **NES and OpenAI ES:** maximize $\mathbb E_{\epsilon}[F(\theta+\sigma\epsilon)]$ using the score-function estimate $\nabla_\theta\approx\frac1{N\sigma}\sum_iF(\theta+\sigma\epsilon_i)\epsilon_i$ (Wierstra et al. 2014; Salimans et al. 2017). Highly parallel; competitive with RL on some control tasks but far less sample-efficient than gradient methods when gradients exist.
- **CMA-ES** (Hansen): maintains a multivariate Gaussian over candidates, updating mean and covariance from the best samples; rank-based, so invariant to monotone transformations of $f$. Strong for non-convex, ill-conditioned black-box problems up to a few hundred dimensions.
- **Genetic algorithms, differential evolution, simulated annealing, Nelder-Mead:** other derivative-free searchers.

## Use in ML
Hyperparameter and architecture search ([[Hyperparameter Optimization]]), policy search in RL ([[Policy Gradient Methods]]), black-box and discrete optimization, memory-efficient fine-tuning with zeroth-order estimates.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Noisy, slow in high dimension | Variance $\propto n$ | Dimension | Use gradients, low-dimensional subspace |
| Premature convergence | Population too small, step-size collapse | Diversity | Larger population, restarts |
| Noisy objective misleads selection | Stochastic evaluations | Repeat evaluations | Average, rank-based updates |

## References
- Nesterov and Spokoiny (2017). Random gradient-free minimization of convex functions. Found. Comput. Math.
- Salimans et al. (2017). Evolution strategies as a scalable alternative to reinforcement learning. arXiv:1703.03864.
- Hansen (2016). The CMA evolution strategy: a tutorial. arXiv:1604.00772.

## Links
Related: [[Gradient Descent]], [[Coordinate Descent]].
