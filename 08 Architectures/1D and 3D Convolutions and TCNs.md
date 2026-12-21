---
tags: [architectures, cnn, sequences, video]
status: complete
---

# 1D and 3D Convolutions and TCNs

## 1D convolution
Kernels slide along one axis (time, tokens): for sequence $x\in\mathbb R^{T\times C}$, $y_t=\sum_{m}W_mx_{t+m}$. Used for audio, sensors, text (character/word CNNs), time series. Cost $O(TkC^2)$, parallel over positions (unlike RNNs).

## Causal and dilated convolutions
**Causal convolution:** pad on the left only, so $y_t$ depends on $x_{\le t}$ (no future leakage); needed for autoregressive prediction and streaming. **Dilated convolution:** kernel taps spaced $d$ apart; stacking layers with dilations $1,2,4,\dots,2^{L-1}$ gives receptive field growing **exponentially** with depth: $\approx(k-1)(2^L-1)+1$ ([[Convolution Operation]]).
**WaveNet** (van den Oord et al. 2016): stacks of gated, dilated causal convolutions with residual and skip connections for raw audio generation ([[Autoregressive Generative Models]]).
**Temporal convolutional networks (TCN)** (Bai et al. 2018): causal dilated residual blocks; compared to LSTMs on sequence benchmarks, TCNs often match or beat them, train in parallel, and have stable gradients, with the caveat of memory for long histories during inference (needs buffering of the receptive field) ([[Recurrent Neural Networks]]).

## 3D convolution
Kernels $k_t\times k_h\times k_w$ over (time, height, width) or volumetric data (CT/MRI): C3D, I3D (inflating 2D kernels to 3D), (2+1)D convolutions factorizing spatial and temporal parts. Cost grows by factor $k_t$ and memory by sequence length; video models often use two-stream or transformer approaches ([[Vision Transformers]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Future information leaks | Symmetric padding | Gradient w.r.t. future inputs | Causal padding |
| Insufficient history | Receptive field short | Compute field | More dilation/depth |
| Gridding artifacts | Dilation rate patterns skip inputs | Hybrid dilation | Mix rates |
| 3D model memory | Volume/time | Activation memory | Subsample, factorize |

## Links
Related: [[Depthwise Separable Convolutions and MobileNet]], [[Long Context Methods]].
