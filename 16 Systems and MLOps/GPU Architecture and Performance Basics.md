---
tags: [systems, gpu, performance]
status: complete
---

# GPU Architecture and Performance Basics

## Execution model
A GPU has many **streaming multiprocessors (SMs)**, each running thousands of lightweight threads grouped in **warps** (32 threads executing in lockstep, SIMT). Kernels launch a grid of thread blocks scheduled onto SMs; high occupancy hides memory latency. **Branch divergence** within a warp serializes paths.

## Memory hierarchy (fastest/smallest to slowest/largest)
| Level | Scope | Typical scale |
|---|---|---|
| Registers | per thread | tens of KB per SM |
| Shared memory / L1 | per SM (programmer-managed) | ~100–200 KB per SM, TB/s-class bandwidth |
| L2 cache | whole GPU | tens of MB |
| HBM (global memory) | whole GPU | tens to ~100+ GB, 1–5 TB/s |
| Host (CPU) memory via PCIe/NVLink | across devices | far slower (tens to hundreds of GB/s) |
Efficient kernels maximize reuse in registers/shared memory (tiling) and coalesce global-memory accesses.

## Compute units
**CUDA cores** execute scalar FP32/INT32 ops; **tensor cores** execute small matrix-multiply-accumulate tiles (e.g. $16\times16$) at far higher throughput in FP16/BF16/TF32/FP8/INT8, accumulating in FP32; throughput is an order of magnitude above CUDA-core FP32. Matrix dimensions should be multiples of 8/16/64 to use tensor cores efficiently ([[Floating Point Arithmetic]], [[Mixed Precision Training]]).

## Performance principles
- **Memory-bound vs compute-bound** operations ([[Roofline Model]]): elementwise ops, layernorm, softmax are bandwidth-bound; large matmuls compute-bound.
- **Kernel fusion** reduces round trips to HBM (FlashAttention, fused optimizers; [[Attention Complexity and Efficient Attention]]).
- **Launch overhead** matters for many tiny kernels (CUDA graphs, `torch.compile`, operator fusion).
- **Host-device transfers** and synchronization stalls (`.item()`, `.cpu()` in the training loop) serialize execution.
- Utilization: model FLOPs utilization (MFU) = achieved model FLOPs / peak; roughly 30–50% in published large-model training runs (PaLM 540B reported 46.2%; counting rematerialization its hardware utilization was 57.8%).
- Multi-GPU: interconnect bandwidth (NVLink within node, InfiniBand across nodes) ([[Distributed Training Communication]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Low GPU utilization | Data loading, small kernels, sync | Profiler timeline ([[Profiling and Bottleneck Diagnosis]]) | Fuse, batch, async loading |
| OOM | Activations/optimizer state | Memory accounting ([[Gradient Checkpointing and Memory Accounting]]) | Checkpointing, sharding |
| Tensor cores unused | Dtype/shape misalignment | Kernel names | Pad dims, use BF16 |

## Links
Related: [[Complexity and FLOP Counting]], [[KV Cache and Inference Optimization]].
