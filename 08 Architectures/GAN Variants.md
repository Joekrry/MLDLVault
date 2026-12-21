---
tags: [architectures, generative, adversarial]
status: complete
---

# GAN Variants

| Variant | Key change | Why |
|---|---|---|
| DCGAN (Radford et al. 2016) | Strided/transposed convs, batch norm, ReLU/LeakyReLU | Stable convolutional baseline ([[Transposed Convolution and Upsampling]]) |
| LSGAN | Least-squares loss | Non-saturating gradients |
| WGAN (Arjovsky et al. 2017) | Critic estimates Wasserstein-1 distance via Lipschitz critic with weight clipping | Meaningful loss, gradients when supports disjoint ([[Wasserstein and Optimal Transport]]) |
| WGAN-GP (Gulrajani et al. 2017) | Gradient penalty $\lambda\,\mathbb E(\lVert\nabla_{\hat x}D(\hat x)\rVert-1)^2$ on interpolates | Softly enforces 1-Lipschitz; avoids clipping pathologies |
| Spectral normalization (Miyato et al. 2018) | Divide weights by spectral norm | Lipschitz control per layer, cheap ([[Weight and Spectral Normalization]]) |
| Conditional GAN / cGAN | Condition $G,D$ on labels or inputs (pix2pix, CycleGAN for unpaired translation with cycle consistency) | Controllable generation |
| Progressive GAN | Grow resolution gradually | Stable high-resolution synthesis |
| BigGAN | Large batch, truncation trick, class-conditional BN, orthogonal regularization | Scale and fidelity-diversity control |
| StyleGAN (Karras et al.) | Mapping network, style modulation (AdaIN/weight demodulation) at each layer, noise inputs, path-length regularization | Disentangled controllable synthesis, state-of-art faces |
| R1 regularization | Gradient penalty on real data only | Convergence of local dynamics |

## Notes
WGAN's loss correlates with sample quality, unlike vanilla GAN; many reported gains from tuned architectures and regularization rather than the loss. GAN comparisons are sensitive to hyperparameters and compute budget (Lucic et al. 2018, "Are GANs created equal?").

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| WGAN weight clipping instability | Capacity underuse | Gradient penalty/spectral norm |
| Truncation hurts diversity | Trade-off | Tune truncation |
| Texture sticking artifacts | Aliasing (StyleGAN2) | StyleGAN3 alias-free design |

## Links
Related: [[Generative Adversarial Networks]], [[GAN Training Failures]].
