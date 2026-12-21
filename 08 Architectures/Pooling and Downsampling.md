---
tags: [architectures, cnn, pooling]
status: complete
---

# Pooling and Downsampling

## Purpose
Reduce spatial resolution (cost, memory), enlarge the receptive field, and add small-shift invariance.

## Operations
- **Max pooling:** $y=\max_{(u,v)\in\text{window}}x$; keeps the strongest activation; gradient routes only to the argmax location. Typical $2\times2$, stride 2.
- **Average pooling:** window mean; gradient spreads evenly.
- **Global average pooling:** average each channel over all positions, replacing large fully connected heads (Network-in-Network, ResNet); reduces parameters and yields a fixed-size vector for any input size.
- **Strided convolution:** learnable downsampling; used in modern all-convolutional designs (Springenberg et al. 2015) ([[Convolution Operation]]).
- Others: $L^p$ pooling, stochastic pooling, attention pooling, learned/patch merging (Swin).

## Effects and caveats
Pooling is not truly shift-invariant: with stride $>1$ and no low-pass filtering, outputs alias, and small shifts can change predictions (Azulay and Weiss 2019); anti-aliased pooling (blur then subsample) restores stability (Zhang 2019). Max pooling discards position and spatial relations within the window; some work argues strided convolutions suffice. For dense prediction, downsampling loses detail, recovered via skip connections or upsampling ([[U-Net]], [[Transposed Convolution and Upsampling]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Small objects lost | Aggressive early downsampling | Feature map sizes | Less stride, dilation |
| Predictions flip under 1-pixel shift | Aliasing | Shift consistency test | Anti-aliased pooling |
| Variable-size inputs break head | Flatten + FC | Input size | Global pooling |

## Links
Related: [[Classic CNNs]], [[Vision Transformers]].
