---
tags: [architectures, cnn, efficiency, mobile]
status: complete
---

# Depthwise Separable Convolutions and MobileNet

## Factorization
A standard $k\times k$ convolution $C_{in}\to C_{out}$ costs $k^2C_{in}C_{out}$ multiply-adds per output position. **Depthwise separable** splits it into (1) a depthwise $k\times k$ convolution, one filter per channel ($k^2C_{in}$), and (2) a pointwise $1\times1$ convolution mixing channels ($C_{in}C_{out}$). Cost ratio:
$$\frac{k^2C_{in}+C_{in}C_{out}}{k^2C_{in}C_{out}}=\frac1{C_{out}}+\frac1{k^2}.$$
For $k=3$, $C_{out}$ large: about 8–9× fewer operations and parameters ([[Convolution Operation]], [[Capacity and Parameter Counting]]). Spatial and cross-channel correlations are assumed separable.

## MobileNets
- **MobileNetV1** (Howard et al. 2017): stacks of depthwise separable blocks; width multiplier $\alpha$ and resolution multiplier $\rho$ trade accuracy for cost.
- **MobileNetV2** (Sandler et al. 2018): **inverted residual** with linear bottleneck: expand channels ($1\times1$, factor $t\approx6$), depthwise $3\times3$, project back with a linear (no ReLU) $1\times1$, with a skip connection between the thin bottlenecks ([[Residual Connections]]).
- **MobileNetV3:** NAS-found, squeeze-and-excitation, hard-swish ([[Neural Architecture Search]], [[Activation Functions]]).
Related: Xception, ShuffleNet (channel shuffle with group convolutions), EfficientNet ([[EfficientNet and Scaling]]).

## Practical caveats
Low FLOPs do not guarantee low latency: depthwise convolutions have low arithmetic intensity and are memory-bound on GPUs, so speedups are smaller than FLOP ratios suggest ([[Complexity and FLOP Counting]]); quantization-sensitive; measure on target hardware.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Fast in FLOPs, slow on device | Memory-bound depthwise ops | Benchmark on hardware |
| Accuracy drop after quantization | Wide dynamic range in depthwise weights | Per-channel quantization, QAT |
| Underfit small models | Aggressive width reduction | Wider multiplier |

## Links
Related: [[Inception and Bottlenecks]], [[Model Compression]].
