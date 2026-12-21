---
tags: [architectures, cnn, modernization]
status: complete
---

# ConvNeXt

## Idea
Liu et al. (2022) "A ConvNet for the 2020s": start from a ResNet-50 and apply, step by step, design choices from Vision Transformers and modern training to see how far a pure convolutional network can go ([[ResNet and DenseNet]], [[Vision Transformers]]).

## Modernizations (cumulative)
- **Training recipe:** AdamW, longer schedule (300 epochs), strong augmentation (mixup, CutMix, RandAugment), label smoothing, stochastic depth, EMA ([[Data Augmentation]], [[Label Smoothing]], [[Stochastic Depth]], [[Weight Averaging]]) — accounts for a large part of the gain.
- **Macro design:** stage compute ratio (3:3:9:3), "patchify" stem ($4\times4$ stride-4 conv).
- **ResNeXt-style** grouped/depthwise convolution with increased width.
- **Inverted bottleneck** (like transformer MLP, expansion ×4).
- **Large kernels:** $7\times7$ depthwise convolutions, moved up in the block.
- **Micro design:** GELU instead of ReLU, fewer activations and norms, LayerNorm instead of BatchNorm, separate downsampling layers ([[Activation Functions]], [[Layer Norm RMSNorm Group Norm Instance Norm]]).
Result: ConvNeXt-T/S/B/L match or beat Swin Transformers at similar FLOPs on ImageNet, COCO and ADE20K; ConvNeXt V2 adds masked-autoencoder pretraining and global response normalization.

## Takeaways
Much of the transformer advantage came from training recipes and block design, not attention itself; convolutions retain efficiency and inductive bias at moderate data scale ([[Inductive Bias and Occam Razor]]).

## Failure modes and pitfalls
| Symptom | Likely cause | Fix |
|---|---|---|
| Underperformance with old recipe | Missing modern training | Use AdamW, strong augmentation |
| Slow depthwise 7×7 on some hardware | Memory-bound | Benchmark, kernel choices |

## Links
Related: [[EfficientNet and Scaling]], [[Classic CNNs]].
