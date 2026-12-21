---
tags: [architectures, generative, diffusion]
status: complete
---

# Latent Diffusion

## Idea
Rombach et al. (2022): run diffusion in the compressed latent space of a pretrained autoencoder instead of pixel space. Stage 1: train an autoencoder (KL- or VQ-regularized, with perceptual and adversarial losses) mapping images $x\in\mathbb R^{H\times W\times3}$ to latents $z$ with spatial downsampling factor $f=4$–8 and few channels. Stage 2: train the diffusion model on $z$ ([[Variational Autoencoders]], [[Diffusion Models]], [[Autoencoders]]). Sampling: denoise in latent space, decode once. Compute drops by about $f^2$ with little loss in quality, enabling high-resolution synthesis on modest hardware (Stable Diffusion).

## Conditioning
Cross-attention layers in the denoising U-Net (or transformer) attend to conditioning embeddings: text via a frozen text encoder (CLIP, T5), also layouts, class labels, images; concatenation for image-to-image/inpainting/super-resolution; classifier-free guidance for strength control; adapters for fine control (ControlNet, LoRA, IP-Adapter) ([[Self-Attention and Multi-Head Attention]], [[U-Net]], [[Transformer Encoder-Decoder]]).

## Design points
Latent scale normalization (rescale to unit variance), autoencoder quality bounds final fidelity (fine detail, text, small faces limited by decoder), perceptual compression versus semantic generation split, noise schedule and resolution shift, DiT/flow-matching backbones in newer systems ([[Flow Matching and Rectified Flow]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Fine details/text garbled | Autoencoder information loss | Reconstruction of test images | Better/larger-latent autoencoder |
| Prompt ignored | Weak conditioning, low guidance | Guidance sweep | Increase guidance, better text encoder |
| Artifacts at new resolution | Train/test resolution mismatch | Resolution | Multi-resolution training |
| Memorization/copying | Data duplication | Retrieval check | Deduplicate |

## Links
Related: [[Evaluating Generative Models]], [[Diffusion Model Failure Modes]].
