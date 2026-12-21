---
tags: [architectures, generative, energy-based]
status: complete
---

# Energy-Based Models

## Definition
$p_\theta(x)=\frac{e^{-E_\theta(x)}}{Z_\theta}$ with energy network $E_\theta(x)\in\mathbb R$ and intractable $Z_\theta=\int e^{-E_\theta}dx$: maximally flexible density models (LeCun et al. 2006; Gibbs/Boltzmann distributions, [[Markov Random Fields]], [[Maximum Entropy Principle]]).

## Maximum likelihood gradient
$\nabla_\theta\ln p_\theta(x)=-\nabla_\theta E_\theta(x)+\mathbb E_{x'\sim p_\theta}[\nabla_\theta E_\theta(x')]$: lower energy of data, raise energy of model samples. The negative phase requires sampling from $p_\theta$ via MCMC/Langevin ([[MCMC]], [[Langevin Dynamics]]).

## Training methods
- **Contrastive divergence** (Hinton 2002): start the chain at data and run $k$ steps; biased; persistent CD keeps chains across updates; modern deep EBMs use Langevin with replay buffers (Du and Mordatch 2019) and regularize energy magnitudes.
- **Noise-contrastive estimation** (Gutmann and Hyvärinen 2010): logistic regression discriminating data from noise samples with a known density; the model's $\ln Z$ is learned as a parameter ([[Ranking and Metric Learning Losses]] for InfoNCE relation).
- **Score matching** avoids $Z$: fit $\nabla_x\ln p$ ([[Score Matching and Score-Based Models]]).

## Properties
Compositional (sum energies to combine models), flexible, classifier/generator unification (JEM: a classifier's logits define an energy). Hard to train: instability, mixing failures of MCMC, spurious modes, and unreliable likelihood estimates.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Energy diverges | Imbalanced pos/neg phases | Energy magnitudes | Regularize, clip |
| Samples don't resemble data | Short-run MCMC mismatch | Sampler diagnostics | Longer chains, buffer |
| Mode missing | Poor mixing | Mode coverage | Tempering |

## Links
Related: [[Boltzmann Machines and RBMs]], [[Diffusion Models]].
