---
tags: [probabilistic-models, bayesian, deep-learning, uncertainty]
aliases: [Bayesian Deep Learning]
status: complete
---

# Bayesian Neural Networks

## Idea
Place a prior $p(\theta)$ on weights and infer the posterior $p(\theta\mid D)\propto p(D\mid\theta)p(\theta)$; predict by averaging $p(y^*\mid x^*,D)=\int p(y^*\mid x^*,\theta)p(\theta\mid D)d\theta$ ([[Maximum A Posteriori and Bayesian Inference]]). Promises calibrated uncertainty separating **epistemic** (reducible, from limited data) from **aleatoric** (noise) components.

## Approximations
| Method | Idea |
|---|---|
| Laplace approximation | Gaussian at the MAP with (Kronecker-factored/GGN) Hessian ([[Second-Order Methods]]); post-hoc, cheap |
| Variational inference | Mean-field Gaussian weights ("Bayes by Backprop", Blundell et al. 2015, [[Stochastic Variational Inference]]) |
| MC dropout | Dropout at test time as approximate VI (Gal and Ghahramani 2016, [[Dropout and Variants]]); approximation quality debated |
| Deep ensembles | Independently trained networks (Lakshminarayanan et al. 2017); not Bayesian formally but strong in practice ([[Ensemble Diversity Theory]]) |
| SGLD / HMC | Sampling ([[Langevin Dynamics]], [[Hamiltonian Monte Carlo]]); costly |
| SWAG | Gaussian fit to SGD iterates ([[Weight Averaging]]) |

## Challenges
Posterior is highly multimodal (permutation symmetries, many basins) and high-dimensional; prior choice (isotropic Gaussian priors are not obviously sensible and may be poor, Wenzel et al. 2020 "cold posterior effect" where tempering $T<1$ improves accuracy); mean-field VI underestimates uncertainty. Wilson and Izmailov (2020) argue that marginalizing over multiple modes (as ensembles do) matters more than the exact local posterior shape.

## Evaluation
Calibration ([[Calibration]]), negative log-likelihood, out-of-distribution detection, selective prediction, active learning gains; compare against deep-ensemble baselines.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Overconfident OOD | Weak approximation | OOD detection test | Ensembles, better posterior |
| Underfit with VI | KL penalty strong, mean-field | Training loss | KL scaling, richer family |
| Cold posterior effect | Prior/likelihood misspecification | Temperature sweep | Better prior, data augmentation modeling |

## Links
Related: [[Overconfidence and OOD Behavior]], [[Gaussian Processes]].
