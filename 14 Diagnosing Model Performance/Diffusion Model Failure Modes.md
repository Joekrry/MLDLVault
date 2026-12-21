---
tags: [diagnostics, diffusion, failure-modes]
status: complete
---

# Diffusion Model Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Noise-schedule mismatch** | Schedule leaves residual signal at $t=T$ (non-zero terminal SNR) so training sees $x_T\ne$ pure noise but sampling starts from pure noise: mean-brightness bias, washed-out images | Check $\bar\alpha_T$; samples with fixed average brightness | Zero-terminal-SNR schedule with rescaled sampling ([[Diffusion Models]]) |
| **Resolution/SNR mismatch** | Same schedule destroys information faster at higher resolution | Quality drops at higher resolution | Shift schedule with resolution |
| **Guidance artifacts** | High classifier-free guidance scale: oversaturation, low diversity, distorted anatomy; too low: weak prompt adherence | Sweep guidance scale; diversity metrics | Moderate scale, dynamic thresholding, guidance intervals |
| **Few-step sampling artifacts** | Solver discretization error, DDIM/ODE with too few steps | Compare step counts | Better solvers (DPM-Solver), distillation, consistency models ([[Flow Matching and Rectified Flow]]) |
| **Prediction-target pathologies** | $\epsilon$-prediction unstable at high noise/ $x_0$-prediction blurry at low noise | Per-timestep loss | $v$-prediction, loss weighting (min-SNR) |
| **Exposure bias** | Training on true noisy samples, sampling from model's own | Error accumulation | Noise-level offsets, step-aware training |
| **Memorization / copying** | Small or duplicated data | Nearest-neighbor retrieval of generations (Carlini et al. 2023) | Deduplication, regularization ([[Duplicate and Near-Duplicate Detection]]) |
| **Conditioning failures** | Text encoder limits: wrong counts, attribute binding, spatial relations; prompt ignored | Compositional benchmarks | Better encoders, cross-attention control ([[Latent Diffusion]]) |
| **Decoder/autoencoder limits** | Fine detail lost in latent compression (text, hands, faces) | Autoencoder reconstruction quality | Better autoencoder |
| **Training imbalance** | Loss dominated by noise levels | Loss per timestep | Importance sampling over $t$ |
| **EMA/weights issues** | Raw weights noisy | Compare EMA vs raw | Use EMA ([[Weight Averaging]]) |
| **Evaluation reliability** | FID insensitive to prompt adherence/diversity | Multiple metrics ([[Evaluating Generative Models]]) | Human eval, CLIP/other metrics |

## Diagnostic workflow
Check schedule and sampling initialization; log per-timestep loss; visualize samples across guidance scales and step counts; test nearest-neighbor similarity to training data; compare EMA weights; evaluate the autoencoder separately.

## Links
Related: [[Score Matching and Score-Based Models]], [[Overconfidence and OOD Behavior]].
