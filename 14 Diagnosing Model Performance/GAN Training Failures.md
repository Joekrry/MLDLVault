---
tags: [diagnostics, gan, failure-modes]
status: complete
---

# GAN Training Failures

| Failure | Description | Diagnosis | Mitigation |
|---|---|---|---|
| **Mode collapse / partial collapse** | Generator covers few modes or outputs near-identical samples | Visual diversity, nearest-neighbor/diversity metrics, recall metric ([[Evaluating Generative Models]]) | Minibatch discrimination, WGAN-GP, unrolled GANs, more diverse training signals ([[GAN Variants]]) |
| **Discriminator dominance** | $D$ perfectly separates; $G$ gradients vanish (JS saturation, disjoint supports) | $D$ loss $\to0$, $D(G(z))\to0$, gradient norm of $G$ | Instance noise, $R_1$ penalty, spectral normalization, non-saturating loss, weaker $D$ ([[f-Divergences and Jensen-Shannon]]) |
| **Generator dominance** | $D$ fooled trivially; no learning signal | $D$ accuracy ~50% too early | Stronger $D$, learning-rate balance |
| **Oscillation / non-convergence** | Simultaneous gradient dynamics cycle around equilibria | Sample quality fluctuates across checkpoints | Two-timescale updates, EMA of generator weights, consistent regularization |
| **Training collapse after progress** | Divergence late in training | FID spikes | Gradient penalties, lower LR |
| **Poor loss/metric correlation** | GAN loss isn't a quality measure (except WGAN critic estimate) | Compare loss vs FID | Use FID/precision-recall, human checks |
| **Artifacts** | Checkerboard, texture sticking, aliasing | Visual inspection | Resize-conv, alias-free architectures ([[Transposed Convolution and Upsampling]]) |
| **Overfitting of $D$ / memorization (small data)** | $D$ memorizes training set | Validation $D$ accuracy | Differentiable augmentation (DiffAugment/ADA) |
| **Sensitivity to hyperparameters/seeds** | Wide variance | Multi-seed FID (Lucic et al. 2018) | Report variance |
| **Metric gaming** | FID tied to Inception features | Complementary metrics | Multiple metrics |

## Diagnostic workflow
Log $D(x)$ and $D(G(z))$ means, losses, gradient norms for both, sample grids at fixed noise, FID/PR over time ([[Activation and Gradient Monitoring]]); check normalization in $D$ (avoid batch statistics mixing real and fake), learning rates, Adam $\beta_1=0.5$, architecture capacity balance.

## Links
Related: [[Generative Adversarial Networks]], [[Wasserstein and Optimal Transport]].
