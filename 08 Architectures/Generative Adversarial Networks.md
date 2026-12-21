---
tags: [architectures, generative, adversarial]
status: complete
---

# Generative Adversarial Networks

## Game
Generator $G$ maps noise $z\sim p(z)$ to samples; discriminator $D$ outputs the probability that input is real. Minimax (Goodfellow et al. 2014):
$$\min_G\max_D\ \mathbb E_{x\sim p_{data}}[\ln D(x)]+\mathbb E_{z}[\ln(1-D(G(z)))].$$

## Optimal discriminator and divergence
For fixed $G$ with sample density $p_g$: $D^*(x)=\frac{p_{data}(x)}{p_{data}(x)+p_g(x)}$ (pointwise maximization). Substituting, the generator minimizes $-\ln4+2\,\mathrm{JS}(p_{data}\Vert p_g)$, minimized iff $p_g=p_{data}$ ([[f-Divergences and Jensen-Shannon]]). In practice, the **non-saturating** generator loss $-\ln D(G(z))$ is used because $\ln(1-D)$ saturates early in training.

## Training dynamics
Simultaneous gradient play on a two-player game; no loss decrease guarantee; rotation/cycling dynamics around equilibria; Nash equilibrium need not be reached. Tricks: alternating updates (often more $D$ steps), two-timescale learning rates, label smoothing, instance noise, spectral normalization, gradient penalties, Adam with $\beta_1=0.5$, DCGAN architecture guidelines ([[Weight and Spectral Normalization]]).

## Failure modes
- **Mode collapse:** generator covers few modes.
- **Vanishing gradients:** when $D$ is too good, supports of $p_g$ and $p_{data}$ nearly disjoint (JS saturated, [[Wasserstein and Optimal Transport]]).
- Non-convergence/oscillation; sensitivity to hyperparameters; evaluation difficulty ([[Evaluating Generative Models]]).
See [[GAN Variants]] and [[GAN Training Failures]].

## Strengths
Sharp samples; fast one-pass sampling; implicit density (no likelihood). Largely displaced by diffusion models for image synthesis, but used for super-resolution, domain translation, real-time generation, and as perceptual losses.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| $D$ loss → 0 | Discriminator dominates | Loss curves | Regularize $D$, instance noise |
| Repeated similar samples | Mode collapse | Diversity metrics | Variants, minibatch features |
| Oscillating quality | Dynamics | FID across checkpoints | EMA of generator weights |

## Links
Related: [[Variational Autoencoders]], [[Normalizing Flows]].
