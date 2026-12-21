---
tags: [architectures, cnn, upsampling]
status: complete
---

# Transposed Convolution and Upsampling

## Transposed convolution
The operation whose forward pass is the backward (input-gradient) pass of a convolution: it maps a small feature map to a larger one by multiplying each input value by the kernel and **adding** the shifted copies into the output ([[CNN Backpropagation]]). As a matrix, a convolution is $y=Cx$ and the transposed convolution is $x'=C^\top y$ (not the inverse). Output size for input $n$, kernel $k$, stride $s$, padding $p$: $(n-1)s-2p+k$ (+ output padding). Called "deconvolution" loosely, but it does not invert convolution.

## Checkerboard artifacts
When the kernel size is not divisible by the stride, output pixels receive uneven overlap from kernel taps, producing periodic checkerboard patterns, visible in generated images and amplified in gradients (Odena et al. 2016).
**Remedies:** choose $k$ divisible by $s$; or **resize then convolve**: nearest-neighbor or bilinear upsampling followed by a regular convolution; use sub-pixel convolution (pixel shuffle) (Shi et al. 2016): produce $r^2$ channels then rearrange into an $r$-times larger map.

## Other upsampling
Nearest neighbor, bilinear/bicubic interpolation (fixed, no parameters), learned upsampling (transposed, sub-pixel), unpooling with stored max indices (SegNet), dilated convolutions to avoid downsampling in the first place.

## Uses
Decoders in autoencoders and U-Nets, GAN generators, segmentation, super-resolution, diffusion U-Nets ([[U-Net]], [[Autoencoders]], [[Generative Adversarial Networks]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Checkerboard artifacts | Uneven overlap | Frequency/pattern in output | Resize-convolution |
| Blurry outputs | Interpolation only | Compare learned vs fixed | Learned upsampling plus skips |
| Shape off by one | Output padding | Size formula | Specify output size |

## Links
Related: [[Convolution Operation]], [[Pooling and Downsampling]].
