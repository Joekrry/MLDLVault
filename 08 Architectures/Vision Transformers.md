---
tags: [architectures, transformers, vision]
status: complete
---

# Vision Transformers

## ViT
Dosovitskiy et al. (2021): split an image into non-overlapping $P\times P$ patches (e.g. 16×16), flatten and linearly project each to a token (equivalently a strided convolution), prepend a learnable **[CLS]** token, add position embeddings (learned 1D; 2D-aware variants), and feed to a standard transformer encoder; classify from [CLS] (or mean pool) ([[Transformer Encoder-Decoder]], [[Positional Encodings]]). Sequence length $(H/P)^2$ (196 for 224² with P=16); ViT-B/16 ≈ 86M parameters.

## Inductive bias and data
ViT lacks built-in locality and translation equivariance, so with small data (ImageNet-1k alone) it underperforms comparable CNNs; with large-scale pretraining (JFT-300M, ImageNet-21k) it matches or exceeds them. Strong augmentation and regularization (DeiT: distillation token, RandAugment, mixup/CutMix, stochastic depth) make training on ImageNet-1k competitive ([[Data Augmentation]], [[Stochastic Depth]], [[Inductive Bias and Occam Razor]]).

## Variants
Swin Transformer (shifted windowed attention, hierarchical stages, linear complexity in image size), PVT, MViT; ViT for dense tasks via hierarchical features; self-supervised pretraining (MAE: mask 75% of patches and reconstruct, DINO/DINOv2, [[Self-Supervised Learning]]); CLIP image encoders; ViT registers (extra tokens absorb artifact attention). Comparisons with [[ConvNeXt]] show training recipe matters as much as architecture.

## Costs and issues
Attention is $O(n^2)$ in patches; higher resolution requires position-embedding interpolation; small patches improve accuracy but raise cost ([[Attention Complexity and Efficient Attention]]). Patch size trades resolution and compute.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Poor on small datasets | Weak inductive bias | Learning curve vs CNN | Pretraining, augmentation, hybrids |
| Resolution mismatch at fine-tune | Position embeddings | Resolution | Interpolate embeddings |
| Attention artifacts | High-norm tokens | Attention maps | Registers |
| Training instability | LR, no warmup | Loss | Warmup, layer scale |

## Links
Related: [[Classic CNNs]], [[Self-Attention and Multi-Head Attention]].
