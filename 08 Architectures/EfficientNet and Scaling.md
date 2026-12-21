---
tags: [architectures, cnn, scaling]
status: complete
---

# EfficientNet and Scaling

## Compound scaling
Tan and Le (2019): scale network **depth** $d=\alpha^\phi$, **width** $w=\beta^\phi$ and **resolution** $r=\gamma^\phi$ together with a compound coefficient $\phi$, under $\alpha\beta^2\gamma^2\approx2$ (so FLOPs, $\propto dw^2r^2$, grow by about $2^\phi$). Constants ($\alpha=1.2,\beta=1.1,\gamma=1.15$) found by small grid search on a baseline. Scaling a single dimension saturates quickly; balancing all three is more efficient.

## Architecture
EfficientNet-B0 was found by neural architecture search with a multi-objective reward (accuracy and FLOPs): MBConv blocks (inverted residual from MobileNetV2, with squeeze-and-excitation, [[Depthwise Separable Convolutions and MobileNet]], [[Neural Architecture Search]]), swish activation. B1–B7 are scaled by $\phi$. EfficientNetV2 adds fused-MBConv (early stages), progressive learning (growing resolution and regularization) and smaller training times.

## Scaling laws context
Compound scaling anticipates scaling-law thinking: accuracy/loss follow power laws in compute, parameters and data ([[Capacity and Parameter Counting]]); compute-optimal sizing depends on all three ([[Complexity and FLOP Counting]]). Gains come from both architecture and training recipe; comparisons need equal training budgets.

## Pitfalls
Reported FLOP efficiency does not equal latency or memory efficiency (depthwise convs, large activations at high resolution); transfer behavior and robustness differ from accuracy; larger resolution raises activation memory strongly.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Large model slower than expected | Memory-bound ops, activation size | Profile; fused ops |
| Overfit at large $\phi$ | Insufficient data/regularization | Stronger augmentation, stochastic depth ([[Stochastic Depth]]) |

## Links
Related: [[ConvNeXt]], [[ResNet and DenseNet]].
