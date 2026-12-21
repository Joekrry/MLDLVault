---
tags: [optimization, sgd]
status: complete
---

# Stochastic Gradient Descent

## Definition
Replace the full gradient by an unbiased estimate from one example or a mini-batch $B$: $\theta_{t+1}=\theta_t-\eta_tg_t$, $g_t=\frac1{\lvert B\rvert}\sum_{i\in B}\nabla\ell_i(\theta_t)$, $\mathbb E[g_t]=\nabla f(\theta_t)$ (Robbins and Monro 1951).

## Noise
The estimator has covariance $\Sigma/\lvert B\rvert$ (per-example gradient covariance $\Sigma$, sampling without replacement ignoring the finite-population correction). Noise is multiplied by $\eta$: the stationary spread of the iterate scales roughly like $\eta\Sigma/\lvert B\rvert$. At a minimum the full gradient vanishes but the stochastic gradient does not, so a constant $\eta$ converges only to a neighborhood.

## Step-size conditions
Robbins-Monro: $\sum_t\eta_t=\infty$ and $\sum_t\eta_t^2<\infty$ (e.g. $\eta_t\propto1/t$) ensure convergence for convex problems. For nonconvex objectives with bounded gradient-variance $\sigma^2$, with $\eta\propto1/\sqrt T$, $\min_t\mathbb E\lVert\nabla f\rVert^2=O(1/\sqrt T)$ (Ghadimi and Lan 2013). With constant $\eta$ and strong convexity, error contracts linearly down to a floor $\propto\eta\sigma^2/\mu$.

## Practical SGD
- Shuffle each epoch (sampling without replacement); typically slightly better than with replacement.
- Constant LR with decay schedules ([[Learning Rate Schedules]]), usually with momentum ([[Momentum and Nesterov]]).
- Noise is partly beneficial: it helps escape saddles and is associated with generalization, though the link to flat minima is debated ([[Flat versus Sharp Minima]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Loss noisy, no convergence | $\eta$ too large for batch | Lower $\eta$ or raise batch | Decay LR |
| Different runs diverge from each other | Noise, init | [[Reproducibility and Seed Variance]] | Average, schedule |
| Poor on sparse/heterogeneous features | Single global LR | Per-coordinate gradient scales | [[AdaGrad and RMSProp]] |
| Biased gradients | Non-IID batches, incorrect weighting | Batch composition | Proper shuffling |

## Links
Prerequisites: [[Gradient Descent]]. Related: [[Mini-batch and Batch Size Effects]].

## References
- Robbins and Monro (1951). A stochastic approximation method.
- Ghadimi and Lan (2013). Stochastic first- and zeroth-order methods for nonconvex stochastic programming. SIAM J. Optim.
