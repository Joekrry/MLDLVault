---
tags: [moc]
---

# Optimization

First- and second-order optimizers, schedules, loss landscapes, large-batch training, hyperparameter search.

Progress: 27 of 27 notes written. `[x]` = written, `[ ]` = planned.

Back to [[Home]] | [[Master Plan]]

## Foundations

- [x] [[Gradient Descent]] - convergence under convexity and smoothness
- [x] [[Convergence Rates]] - sublinear, linear, strong convexity, condition number effects
- [x] [[Stochastic Gradient Descent]] - gradient noise, step-size conditions
- [x] [[Mini-batch and Batch Size Effects]] - critical batch size, linear scaling rule
- [x] [[Momentum and Nesterov]] - heavy ball, acceleration intuition
- [x] [[Learning Rate Selection]] - range test, sensitivity, relationship to batch size
- [x] [[Learning Rate Schedules]] - step, cosine, warmup, one-cycle, warmup-stable-decay
- [x] [[AdaGrad and RMSProp]] - per-parameter scaling
- [x] [[Adam and AdamW]] - moments, bias correction, decoupled weight decay, failure modes
- [x] [[Adam Variants]] - AMSGrad, RAdam, Adafactor, Lion, LAMB, LARS
- [x] [[Second-Order Methods]] - Newton, Gauss-Newton, natural gradient
- [x] [[Quasi-Newton and L-BFGS]] - secant condition, memory-limited updates
- [x] [[Preconditioned Optimizers]] - K-FAC, Shampoo, Muon
- [x] [[Conjugate Gradient]] - quadratic minimization, Krylov subspaces
- [x] [[Coordinate Descent]] - cyclic and randomized
- [x] [[Proximal Methods and ISTA]] - proximal operator, FISTA
- [x] [[ADMM]] - splitting, consensus form
- [x] [[Projected and Constrained Gradient Methods]] - projections, Frank-Wolfe
- [x] [[Gradient Clipping]] - norm and value clipping, effect on convergence

## Landscape and Generalization

- [x] [[Loss Landscape Geometry]] - saddles, minima, Hessian spectrum, mode connectivity
- [x] [[Flat versus Sharp Minima]] - sharpness measures, critiques
- [x] [[Sharpness-Aware Minimization]] - objective, cost
- [x] [[Large Batch Training]] - generalization gap, scaling recipes
- [x] [[Edge of Stability]] - sharpness dynamics under GD
- [x] [[Weight Averaging]] - EMA, SWA, Polyak averaging

## Search and Tuning

- [x] [[Hyperparameter Optimization]] - grid, random, Bayesian, Hyperband, PBT
- [x] [[Zeroth-Order and Evolutionary Optimization]] - CMA-ES, natural evolution strategies
