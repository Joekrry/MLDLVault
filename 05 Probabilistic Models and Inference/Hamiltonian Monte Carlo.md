---
tags: [probabilistic-models, mcmc, sampling]
status: complete
---

# Hamiltonian Monte Carlo

## Idea
Augment the target $\pi(q)\propto e^{-U(q)}$ with momentum $p\sim\mathcal N(0,M)$ and simulate Hamiltonian dynamics for $H(q,p)=U(q)+\tfrac12p^\top M^{-1}p$: $\dot q=M^{-1}p$, $\dot p=-\nabla U(q)$. The dynamics conserve $H$, preserve volume and are reversible, so long trajectories produce distant, high-acceptance proposals, avoiding random-walk behavior ([[MCMC]], [[Differential Equations Basics]]).

## Algorithm
1. Resample momentum $p\sim\mathcal N(0,M)$.
2. Integrate $L$ **leapfrog** steps of size $\epsilon$: $p\leftarrow p-\tfrac\epsilon2\nabla U(q)$; $q\leftarrow q+\epsilon M^{-1}p$; $p\leftarrow p-\tfrac\epsilon2\nabla U(q)$ (symplectic, second order, reversible).
3. Metropolis accept with probability $\min(1,e^{H(q,p)-H(q',p')})$, correcting discretization error.
Needs gradients of $\ln\pi$ (autodiff, [[Automatic Differentiation]]); scales as $O(d^{5/4})$ gradient evaluations per effective sample versus $O(d^2)$ for random-walk MH.

## Tuning and NUTS
Performance depends on $\epsilon$ (acceptance rate target around 0.65–0.8), trajectory length $L$, and mass matrix $M$ (should approximate the posterior covariance). **NUTS** (Hoffman and Gelman 2014) adapts trajectory length by building a binary tree until the path makes a U-turn, with dual-averaging step-size adaptation; the default in Stan and PyMC.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Divergent transitions | Funnel geometry (hierarchical models), too large $\epsilon$ | Divergence count | Reparameterize (non-centered), lower step size |
| Low ESS | Poor mass matrix, correlated | ESS/s | Adapt mass matrix |
| Fails for discrete variables | Needs gradients | Model | Marginalize or other samplers |
| Slow per iteration | Expensive gradients | Profile | Subsample cautiously (biased) |

## Links
Related: [[Langevin Dynamics]], [[Hierarchical Bayesian Models]].
