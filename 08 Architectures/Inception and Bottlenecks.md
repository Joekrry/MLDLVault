---
tags: [architectures, cnn, efficiency]
status: complete
---

# Inception and Bottlenecks

## 1×1 convolutions
A $1\times1$ convolution is a per-position linear map across channels: it changes channel count ($C_{in}\to C_{out}$, $C_{in}C_{out}$ parameters) and adds nonlinearity without spatial mixing (Lin et al. 2014, Network in Network).

## Bottleneck cost analysis
Replace a $3\times3$ conv $C\to C$ (cost $9C^2$) by $1\times1$ ($C\to C/4$), $3\times3$ ($C/4\to C/4$), $1\times1$ ($C/4\to C$): $\frac{C^2}4+\frac{9C^2}{16}+\frac{C^2}4\approx1.06C^2$, about 8× cheaper. ResNet-50/101/152 use this design (256→64→64→256) to afford depth ([[ResNet and DenseNet]]).

## Inception module
Parallel branches at the same layer — $1\times1$, $1\times1\to3\times3$, $1\times1\to5\times5$, pool$\to1\times1$ — concatenated along channels (Szegedy et al. 2015, GoogLeNet). The network learns which scales matter; $1\times1$ reductions before expensive convolutions keep cost low. GoogLeNet: 22 layers, ~6.8M parameters vs AlexNet's ~60M, with auxiliary classifiers.

## Later versions
Inception-v2/v3: factorize $n\times n$ into $1\times n$ then $n\times1$ and $5\times5$ into two $3\times3$; label smoothing and batch norm ([[Label Smoothing]], [[Batch Normalization]]). Inception-v4/Inception-ResNet add residual connections. Xception replaces modules by depthwise separable convolutions ([[Depthwise Separable Convolutions and MobileNet]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Too aggressive channel reduction | Bottleneck information loss | Wider bottleneck |
| Complex hand-designed topology hard to scale | Module design | Regular design (ResNet, [[EfficientNet and Scaling]]) |

## Links
Related: [[Classic CNNs]], [[Convolution Operation]].
