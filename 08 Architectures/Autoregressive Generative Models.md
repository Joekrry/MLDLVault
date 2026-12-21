---
tags: [architectures, generative, autoregressive]
status: complete
---

# Autoregressive Generative Models

## Factorization
Chain rule: $p(x)=\prod_{i=1}^dp(x_i\mid x_{<i})$ over an ordering of variables ([[Probability Axioms and Conditioning]]). Each conditional is modeled by a network with a causal structure; training maximizes exact log-likelihood by teacher forcing; sampling is sequential ($d$ network evaluations).

## Examples
- **PixelRNN/PixelCNN** (van den Oord et al. 2016): raster-order pixel generation with masked convolutions (mask enforces that pixel $i$ sees only previous pixels); gated PixelCNN, PixelCNN++ (discretized logistic mixture).
- **WaveNet:** dilated causal convolutions over audio samples ([[1D and 3D Convolutions and TCNs]]).
- **Language models:** decoder-only transformers over tokens ([[Decoder-only Transformers]]); image/audio tokenized with VQ codes then modeled autoregressively (DALL·E, Parti, [[Variational Autoencoders]]).
- **NADE/MADE**: masked autoencoders for density estimation.

## Properties
Tractable exact likelihood and easy evaluation (bits per dimension, perplexity); expressive; training parallel across positions. Sampling slow (sequential), errors compound (exposure bias); ordering matters for images; no natural latent representation; long sequences are costly. Speedups: caching, speculative decoding, parallel decoding via flows or distillation.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Blind-spot in masked conv | Mask design | Receptive field map | Two-stack gated PixelCNN |
| Slow sampling | Sequential | Latency | Cache, parallelize, distill |
| Quality drift in long samples | Exposure bias | Rollout metrics | Scheduled sampling, tempering |

## Links
Related: [[Normalizing Flows]], [[Sequence-to-Sequence Models]].
