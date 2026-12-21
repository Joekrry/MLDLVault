---
tags: [architectures, generative, representation]
status: complete
---

# Autoencoders

## Basic model
Encoder $z=f_\phi(x)$ and decoder $\hat x=g_\theta(z)$ trained to reconstruct the input: $\min\lVert x-g(f(x))\rVert^2$ (or cross-entropy for binary data). Unsupervised representation learning; the bottleneck forces compression. A linear autoencoder with squared loss learns the PCA subspace ([[Principal Component Analysis]]).

## Variants (preventing the identity map)
| Variant | Mechanism |
|---|---|
| Undercomplete | $\dim z<\dim x$ |
| Sparse | L1 or KL sparsity penalty on activations (overcomplete OK); modern sparse autoencoders on LLM activations for interpretability |
| Denoising (Vincent et al. 2008) | Reconstruct clean $x$ from corrupted $\tilde x$; learns the data manifold's score direction (links to [[Score Matching and Score-Based Models]]) |
| Contractive | Penalize Jacobian norm $\lVert\partial f/\partial x\rVert_F^2$: local invariance |
| Masked autoencoders | Reconstruct masked patches/tokens (BERT, MAE) |

## Uses and limits
Dimensionality reduction, denoising, anomaly detection by reconstruction error (can reconstruct anomalies too well if capacity is high, [[One-Class SVM]] alternatives), pretraining, compression, learned image tokenizers for latent diffusion ([[Latent Diffusion]]). The latent space of a plain autoencoder is unstructured: sampling random $z$ gives garbage; variational autoencoders regularize it into a distribution ([[Variational Autoencoders]]). Perfect reconstruction does not imply useful features.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Copies input (identity) | Excess capacity | Test on corrupted data | Bottleneck, noise, sparsity |
| Blurry reconstructions | MSE averages modes | Visual | Perceptual/adversarial loss |
| Anomalies reconstructed well | Generalizes too broadly | ROC on anomalies | Constrain capacity |
| Dead/duplicated latents | Poor sparsity tuning | Activation stats | Tune penalty |

## Links
Related: [[Sparse Coding and Dictionary Learning]], [[Embeddings and Representations]].
