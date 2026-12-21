---
tags: [systems, profiling, performance]
status: complete
---

# Profiling and Bottleneck Diagnosis

## Method
Measure before optimizing: identify which resource limits step time: **compute, memory bandwidth, host-device transfer, input pipeline, communication, synchronization, or Python/launch overhead** ([[Roofline Model]], [[GPU Architecture and Performance Basics]]). Optimize the largest contributor (Amdahl's law), re-measure.

## Tools
| Tool | Shows |
|---|---|
| Framework profilers (PyTorch Profiler, TensorBoard/Perfetto trace, JAX profiler) | Per-op CPU/GPU time, kernel timeline, memory |
| NVIDIA Nsight Systems | System timeline: CPU threads, CUDA API, kernel launches, memcpy, NCCL |
| Nsight Compute | Per-kernel metrics: achieved occupancy, memory throughput, tensor-core utilization, roofline position |
| `nvidia-smi`, DCGM | GPU utilization, power, memory (utilization % only says a kernel ran, not efficiency) |
| Memory snapshots | Allocation history, peak, fragmentation ([[Gradient Checkpointing and Memory Accounting]]) |
| `py-spy`, cProfile | Python hotspots |
| nccl-tests, comm traces | Collective bandwidth ([[Distributed Training Communication]]) |

## Reading a trace
- **Gaps between GPU kernels** → CPU-bound launch overhead, data waits, or synchronization (`.item()`, `.cpu()`, `print` of tensors).
- **Many tiny kernels** → fuse (compile, fused ops, CUDA graphs).
- **Long memcpy H2D** → pin memory, async copy, bigger batches ([[Efficient Data Loading]]).
- **NCCL kernels not overlapped with compute** → bucket sizes, overlap settings, topology.
- **Dominant elementwise/normalization kernels** → memory-bound; fuse or reduce precision.
- **Straggler ranks** → per-rank timelines differ.
Compute **MFU** (achieved model FLOPs / peak) to know headroom ([[Training Cost and Compute Estimation]]).

## Practice
Warm up before timing (compilation, cudnn autotune, caches); synchronize before timers (GPU ops are asynchronous); profile a few steady-state steps, not the first; use representative batch sizes and sequence lengths; one change at a time; track throughput (samples or tokens/s) and memory in experiments ([[Experiment Tracking and Reproducibility]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Timer shows impossibly fast steps | Asynchronous execution not synchronized | `cuda.synchronize()` |
| Profile differs from production | Small batch/short sequences | Realistic inputs |
| Optimizing the wrong thing | Skipped measurement | Profile first |

## Links
Related: [[Mixed Precision Training]], [[Inference Serving]].
