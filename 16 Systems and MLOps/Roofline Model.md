---
tags: [systems, performance, modeling]
status: complete
---

# Roofline Model

## Model
Attainable performance (FLOP/s) is limited by peak compute $P_{peak}$ and by memory bandwidth $B$ times **arithmetic intensity** $I=\frac{\text{FLOPs}}{\text{bytes moved}}$ (Williams et al. 2009):
$$P=\min\big(P_{peak},\ B\cdot I\big).$$
The **ridge point** $I^*=P_{peak}/B$ separates **memory-bound** ($I<I^*$) from **compute-bound** ($I>I^*$) regimes. Example: a GPU with 300 TFLOP/s (BF16 tensor) and 2 TB/s has $I^*=150$ FLOP/byte.

## Computing intensity for ML ops
- **Matmul** $(m\times k)(k\times n)$ in 2-byte dtype: FLOPs $2mkn$; bytes $\approx2(mk+kn+mn)$; for large square matrices $I\approx n/3$ FLOP/byte grows with size: compute-bound if big enough ([[Complexity and FLOP Counting]]).
- **Decode-phase LLM inference** ($m=1$ token, matrix-vector): $I\approx1$ FLOP/byte (each weight is read once per token): firmly memory-bound; batching raises $m$ and intensity ([[KV Cache and Inference Optimization]]).
- **Elementwise, layernorm, softmax, activation:** $I<1$: bandwidth-bound; fuse them.
- **Attention** (standard): materializing $n\times n$ scores makes it memory-bound; FlashAttention improves intensity by tiling ([[Attention Complexity and Efficient Attention]]).
- Convolutions: depends on channels/kernel; depthwise convs are low-intensity ([[Depthwise Separable Convolutions and MobileNet]]).

## Use
Predict achievable speed, decide optimizations (compute-bound: use tensor cores/lower precision/reduce FLOPs; memory-bound: fuse kernels, quantize to reduce bytes, increase batch, recompute cheap ops), explain why FLOP reductions do not reduce latency ([[GPU Architecture and Performance Basics]]). Extended rooflines include cache levels and network bandwidth (communication roofline; [[Distributed Training Communication]]).

## Caveats
Idealized (perfect overlap, peak rates rarely achieved); ignores latency and launch overheads; intensity depends on cache reuse and implementation.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Speed far below roof | Poor kernels/occupancy | Profiler | Tune, fuse |
| Quantization gives no speedup | Compute-bound or dequantization overhead | Intensity | Kernels with fused dequant |
| More FLOPs same time | Memory-bound op | Roofline position | Reduce bytes |

## Links
Related: [[Mixed Precision Training]], [[Profiling and Bottleneck Diagnosis]].
