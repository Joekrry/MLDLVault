---
tags: [architectures, cnn, history]
status: complete
---

# Classic CNNs

| Model | Year | Key ideas | Notes |
|---|---|---|---|
| LeNet-5 (LeCun et al.) | 1998 | Conv + subsampling + FC; tanh; digit recognition | ~60k parameters |
| AlexNet (Krizhevsky et al.) | 2012 | ReLU, dropout, data augmentation, GPU training, local response norm | ImageNet top-5 error ~15.3% vs ~26% runner-up; ~60M parameters; sparked deep learning boom |
| VGG (Simonyan and Zisserman) | 2014 | Only $3\times3$ convolutions, stacked; depth 16–19 | Simple, uniform; ~138M parameters (mostly FC layers); heavy compute |
| GoogLeNet | 2014 | Inception modules, 1×1 bottlenecks | See [[Inception and Bottlenecks]] |
| ResNet | 2015 | Residual connections enabling 50–152+ layers | See [[ResNet and DenseNet]] |

## Lessons
- **Depth with small kernels:** two $3\times3$ layers cover a $5\times5$ field with fewer parameters and extra nonlinearity ([[Convolution Operation]]).
- **ReLU** (vs saturating tanh/sigmoid) and good initialization speed training ([[Activation Functions]], [[Weight Initialization]]).
- **Regularization** matters: dropout in FC layers, augmentation, weight decay ([[Dropout and Variants]], [[Data Augmentation]]).
- **Parameter distribution:** FC layers dominate parameters in AlexNet/VGG, convolutions dominate FLOPs; later designs replace FC with global average pooling ([[Pooling and Downsampling]]).
- **Depth limit:** plain stacks beyond ~20 layers degrade training accuracy (degradation problem), solved by residual connections ([[Residual Connections]]).

## Pitfalls
Original LRN/pretraining tricks are obsolete; quoted accuracies depend on test protocols (single/multi-crop); compare by FLOPs and parameters, not only accuracy ([[Capacity and Parameter Counting]]).

## Links
Related: [[Depthwise Separable Convolutions and MobileNet]], [[CNN Failure Modes]].
