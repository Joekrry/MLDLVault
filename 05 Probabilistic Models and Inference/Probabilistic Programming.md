---
tags: [probabilistic-models, software, inference]
status: complete
---

# Probabilistic Programming

## Idea
Write a generative model as a program with random choices and observed data; the system supplies automatic inference. Separates model specification from inference algorithm: the user writes $p(x,z)$, the engine computes $p(z\mid x)$.

## Systems
| System | Inference | Notes |
|---|---|---|
| Stan | HMC/NUTS, variational (ADVI), Laplace | Static models, strong diagnostics; continuous parameters |
| PyMC | NUTS, VI, SMC | Python, uses JAX/PyTensor backends |
| NumPyro / Pyro | NUTS, SVI, MCMC | JAX/PyTorch; amortized and deep generative models ([[Stochastic Variational Inference]]) |
| TensorFlow Probability, Turing.jl, Gen | Various | Programmable inference |
Languages differ in supporting dynamic control flow, discrete variables, and user-programmable inference.

## Inference engines
Automatic differentiation provides gradients for HMC and reparameterized VI ([[Automatic Differentiation]], [[Hamiltonian Monte Carlo]]); transformations constrain parameters to the real line (log, logit) with Jacobian corrections ([[Integration and Change of Variables]]); message passing for conjugate structure ([[Factor Graphs and Belief Propagation]]); sequential Monte Carlo for dynamic models ([[Particle Filters]]).

## Workflow (Bayesian workflow, Gelman et al. 2020)
Prior predictive checks, fit, convergence diagnostics ($\hat R$, ESS, divergences, [[MCMC]]), posterior predictive checks, model comparison (LOO-CV via PSIS, WAIC), sensitivity analysis, iterate.

## Pitfalls
Black-box inference can fail silently (poor mixing, funnels, multimodality); priors matter; discrete latent variables hinder HMC (marginalize them); large data may require approximations; automatic inference does not fix a bad model.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Divergences | Posterior geometry | Reparameterize ([[Hierarchical Bayesian Models]]) |
| Prior-dominated posterior | Weak data | Check prior predictive |
| Slow sampling | Large data/complex model | VI, subsampling, reparameterization |

## Links
Related: [[Bayesian Neural Networks]], [[Bayesian Optimization]].
