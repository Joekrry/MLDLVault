---
tags: [moc]
---

# Architectures

CNNs, RNNs, attention and transformers, GNNs, generative models (VAE, GAN, flows, diffusion) and others.

Progress: 57 of 57 notes written. `[x]` = written, `[ ]` = planned.

Back to [[Home]] | [[Master Plan]]

## Convolutional

- [x] [[Convolution Operation]] - cross-correlation, stride, padding, dilation, receptive field, output size
- [x] [[Pooling and Downsampling]] - max, average, strided convolution
- [x] [[CNN Backpropagation]] - gradient of convolution, im2col
- [x] [[Classic CNNs]] - LeNet, AlexNet, VGG
- [x] [[Inception and Bottlenecks]] - multi-branch design, 1x1 convolutions
- [x] [[ResNet and DenseNet]] - skip connections, depth scaling
- [x] [[Depthwise Separable Convolutions and MobileNet]] - cost analysis
- [x] [[EfficientNet and Scaling]] - compound scaling
- [x] [[ConvNeXt]] - modernized CNN design
- [x] [[Transposed Convolution and Upsampling]] - checkerboard artifacts
- [x] [[U-Net]] - encoder-decoder with skips
- [x] [[1D and 3D Convolutions and TCNs]] - causal and dilated convolutions

## Recurrent

- [x] [[Recurrent Neural Networks]] - unrolling, hidden state, parameter sharing
- [x] [[Backpropagation Through Time]] - truncated BPTT
- [x] [[LSTM]] - gates, cell state, gradient flow
- [x] [[GRU]] - gates, comparison with LSTM
- [x] [[Bidirectional and Deep RNNs]] - stacking, residuals
- [x] [[Sequence-to-Sequence Models]] - encoder-decoder, teacher forcing, exposure bias

## Attention and Transformers

- [x] [[Attention Mechanism]] - additive, dot-product, scaled dot-product
- [x] [[Self-Attention and Multi-Head Attention]] - queries, keys, values, shapes, scaling factor
- [x] [[Positional Encodings]] - sinusoidal, learned, RoPE, ALiBi
- [x] [[Transformer Encoder-Decoder]] - full architecture, cross-attention
- [x] [[Decoder-only Transformers]] - causal masking, next-token training
- [x] [[Pre-LN versus Post-LN]] - stability, gradient scale
- [x] [[Attention Complexity and Efficient Attention]] - FlashAttention, linear and sparse attention
- [x] [[Multi-Query and Grouped-Query Attention]] - KV cache reduction
- [x] [[Mixture of Experts]] - routing, load balancing, expert collapse
- [x] [[Vision Transformers]] - patching, position embeddings, data requirements
- [x] [[State Space Models and Mamba]] - S4, selective scan
- [x] [[Long Context Methods]] - position extrapolation, retrieval, sliding windows

## Graph

- [x] [[Graph Neural Network Foundations]] - message passing, permutation invariance
- [x] [[Graph Convolutional Networks]] - spectral derivation, normalization
- [x] [[GraphSAGE and GAT]] - sampling, attention on graphs
- [x] [[Graph Transformers]] - positional encodings for graphs
- [x] [[Over-smoothing and Over-squashing]] - causes, mitigations
- [x] [[Expressive Power and WL Test]] - limits of message passing

## Generative

- [x] [[Autoencoders]] - undercomplete, sparse, denoising, contractive
- [x] [[Variational Autoencoders]] - ELBO, reparameterization, beta-VAE
- [x] [[Generative Adversarial Networks]] - minimax game, optimal discriminator, JS divergence
- [x] [[GAN Variants]] - WGAN, WGAN-GP, StyleGAN, spectral normalization
- [x] [[Normalizing Flows]] - change of variables, coupling layers
- [x] [[Autoregressive Generative Models]] - PixelCNN, WaveNet, factorization
- [x] [[Energy-Based Models]] - contrastive divergence, noise-contrastive estimation
- [x] [[Score Matching and Score-Based Models]] - denoising score matching, Langevin sampling
- [x] [[Diffusion Models]] - DDPM, DDIM, noise schedules, classifier-free guidance
- [x] [[Flow Matching and Rectified Flow]] - continuous normalizing flows, simulation-free training
- [x] [[Latent Diffusion]] - autoencoder latents, conditioning
- [x] [[Evaluating Generative Models]] - FID, IS, precision-recall, likelihood, perplexity

## Other

- [x] [[Neural ODEs]] - adjoint method, continuous depth
- [x] [[Hopfield Networks and Associative Memory]] - energy, capacity, modern Hopfield
- [x] [[Boltzmann Machines and RBMs]] - energy-based latent models
- [x] [[Memory-Augmented Networks]] - NTM, differentiable memory
- [x] [[Siamese and Prototypical Networks]] - metric-based few-shot
- [x] [[Hypernetworks]] - networks generating weights
- [x] [[Neural Architecture Search]] - search spaces, strategies, weight sharing
- [x] [[Kolmogorov-Arnold Networks]] - learnable edge functions
- [x] [[Spiking Neural Networks]] - neuron models, surrogate gradients
