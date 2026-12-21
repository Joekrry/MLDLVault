---
tags: [systems, compression, efficiency]
status: complete
---

# Model Compression

Reduce model size, latency, memory and energy with limited accuracy loss.

## Quantization
Map weights/activations from FP32/FP16 to lower precision (INT8, INT4, FP8). Affine quantization: $q=\operatorname{round}(x/s)+z$, dequantize $x\approx s(q-z)$; scale $s$ per tensor, per channel or per group. **Post-training quantization (PTQ):** calibrate ranges on a small dataset; weight-only (GPTQ: layer-wise second-order error minimization; AWQ: protect salient channels by activation-aware scaling) or weight+activation (SmoothQuant migrates activation outliers to weights). **Quantization-aware training (QAT):** simulate quantization in forward with straight-through estimator for gradients ([[Computational Graphs and Autodiff in Practice]]). Outlier activations in transformers (massive activations) are the main difficulty; INT8 usually near-lossless, 4-bit weight-only often acceptable for LLMs ([[Floating Point Arithmetic]], [[Parameter-Efficient Fine-Tuning]] for QLoRA).

## Pruning
Remove weights/structures: **unstructured** magnitude pruning (high sparsity, little speedup without sparse kernels), **structured** (channels, heads, layers; real speedups), N:M sparsity (2:4, hardware-supported). Train-prune-finetune; iterative magnitude pruning; lottery ticket findings ([[Overparameterization and Lottery Ticket]]); pruning LLMs (SparseGPT, Wanda).

## Distillation
Train a smaller student from a teacher ([[Knowledge Distillation]]).

## Other
Low-rank factorization ([[Singular Value Decomposition]]), weight sharing/hashing, efficient architectures ([[Depthwise Separable Convolutions and MobileNet]], [[EfficientNet and Scaling]]), early exit/dynamic computation, KV-cache compression ([[KV Cache and Inference Optimization]]), speculative decoding (speed without changing outputs).

## Practice
Combine methods; evaluate task accuracy **and** calibration, robustness, fairness slices (compression can disproportionately hurt underrepresented long-tail examples and classes, and pruning more than quantization: Hooker et al. 2019); measure real latency/throughput on target hardware (FLOP/bit reductions do not always translate; [[Roofline Model]]); validate numerics against FP baseline ([[Mixed Precision Failures]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Accuracy collapse at INT8 | Activation outliers | Layer-wise error | Per-channel, SmoothQuant, keep sensitive layers in FP16 |
| No speedup after pruning | Unstructured sparsity | Latency | Structured/N:M |
| Rare-class degradation | Compression bias | Per-class metrics | Targeted fine-tuning |

## Links
Related: [[Inference Serving]], [[Efficient Data Loading]].
