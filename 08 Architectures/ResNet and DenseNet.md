---
tags: [architectures, cnn, skip-connections]
status: complete
---

# ResNet and DenseNet

## ResNet
He et al. (2016): a block computes $y=x+F(x)$ with $F$ two $3\times3$ convs (basic) or the 1×1–3×3–1×1 bottleneck ([[Inception and Bottlenecks]]), batch norm after each conv ([[Residual Connections]], [[Batch Normalization]]). Down-sampling blocks use stride 2 with a projection shortcut. Depths 18, 34, 50, 101, 152. The identity path fixes the **degradation problem** (deeper plain nets had higher training error) by making identity easy to represent and giving gradients a direct path. ResNet-50: ~25.6M parameters, ~4.1 GFLOPs at 224². Pre-activation (BN-ReLU-conv) ordering gives cleaner identity flow; ResNet-D, ResNeXt (grouped convolutions, cardinality), Wide ResNet (width over depth), and "ResNet strikes back" training recipes (Wightman et al. 2021) improve accuracy substantially through training, not architecture.

## DenseNet
Huang et al. (2017): each layer receives the **concatenation** of all preceding feature maps, $x_l=H_l([x_0,\dots,x_{l-1}])$, with growth rate $k$ new channels per layer. Benefits: feature reuse, strong gradient flow, parameter efficiency (narrow layers, $k\approx12$–32). Costs: memory-heavy (concatenations stored; mitigate with shared memory allocations/checkpointing) and slower in practice despite fewer FLOPs; transition layers (1×1 conv + pooling) between dense blocks.

## Depth scaling
Residual nets scale to hundreds of layers; beyond some depth returns diminish and width/resolution scaling is more efficient ([[EfficientNet and Scaling]]). Behavior as an ensemble of paths (Veit et al. 2016).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Degradation in plain deep nets | Optimization | Residual connections |
| OOM with DenseNet | Concatenation memory | Memory-efficient implementation, checkpointing |
| Shape errors at stage changes | Shortcut mismatch | Projection shortcut |

## Links
Related: [[Classic CNNs]], [[Vanishing and Exploding Gradients]].
