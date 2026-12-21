---
tags: [architectures, cnn, segmentation]
status: complete
---

# U-Net

## Architecture
Ronneberger et al. (2015), for biomedical segmentation: a symmetric **encoder-decoder** with **skip connections**. The contracting path repeats two $3\times3$ convs + ReLU then $2\times2$ max pooling, doubling channels; the expanding path upsamples ($2\times2$ up-conv), **concatenates** the corresponding encoder feature map (cropped), and applies two convs. A final $1\times1$ conv gives per-pixel class scores. Encoder features supply fine spatial detail; the decoder supplies context.

## Why skip connections
Downsampling gains context but loses localization; concatenating high-resolution encoder features recovers boundaries and gives short gradient paths ([[Pooling and Downsampling]], [[Transposed Convolution and Upsampling]]). Works with few training images using heavy augmentation (elastic deformations) and weighted loss emphasizing borders ([[Data Augmentation]]).

## Variants
Padded convolutions (same size), batch norm/residual blocks, attention gates, U-Net++ (dense skips), 3D U-Net, nnU-Net (self-configuring pipeline, strong baseline). The same shape is the backbone of **diffusion models**: a U-Net with time-step embedding, residual blocks, and self-attention at low resolutions predicts noise ([[Diffusion Models]], [[Latent Diffusion]]).

## Losses and metrics
Cross-entropy, Dice loss $1-\frac{2\lvert P\cap G\rvert}{\lvert P\rvert+\lvert G\rvert}$ for class imbalance ([[Classification Loss Functions]]); evaluate with IoU, Dice, boundary metrics ([[Classification Metrics]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Blurry/missed small structures | Excess downsampling | Feature map sizes | Fewer pools, dilation |
| Class imbalance (tiny foreground) | Loss dominated by background | Per-class IoU | Dice/focal, sampling |
| Tile seams at inference | Boundary context loss | Overlap-tile strategy | Overlap and blend |
| Overfit on small data | Few images | Validation curve | Augmentation, pretrained encoder |

## Links
Related: [[ResNet and DenseNet]], [[Autoencoders]].
