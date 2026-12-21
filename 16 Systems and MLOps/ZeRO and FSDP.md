---
tags: [systems, distributed, memory]
status: complete
---

# ZeRO and FSDP

## Redundancy in data parallelism
Pure [[Data Parallelism]] stores parameters, gradients and optimizer states on every replica: with Adam in mixed precision about $16N$ bytes ([[Gradient Checkpointing and Memory Accounting]]). ZeRO (Rajbhandari et al. 2020) removes the redundancy by **sharding** these states across the $K$ data-parallel workers.

## ZeRO stages
| Stage | Sharded | Per-GPU memory (states) |
|---|---|---|
| ZeRO-1 | Optimizer states | $\approx4N+\frac{12N}{K}$ bytes |
| ZeRO-2 | + gradients (reduce-scatter instead of all-reduce) | $\approx2N+\frac{14N}{K}$ |
| ZeRO-3 | + parameters (all-gather on demand per layer) | $\approx\frac{16N}K$ |
Communication: stages 1–2 match data parallelism (volume $2N$); stage 3 adds parameter all-gathers in forward and backward (about $1.5\times$ the volume). Memory shrinks nearly linearly in $K$ enabling models much larger than one GPU.

## FSDP
PyTorch **Fully Sharded Data Parallel** implements the ZeRO-3 idea: parameters are sharded; before each layer's forward/backward, the shard group **all-gathers** the full layer weights, computes, then frees them (reshard); gradients are **reduce-scattered** so each worker keeps its gradient shard and updates its optimizer shard. Wrapping policy (per transformer block), prefetching to overlap all-gathers with compute, mixed-precision and activation-checkpointing integration, CPU offload (ZeRO-Offload/Infinity: optimizer states or parameters to CPU/NVMe at a bandwidth cost). Hybrid sharding (shard within a node, replicate across nodes) reduces cross-node traffic.

## Considerations
Higher communication than plain DDP (needs good interconnect); checkpointing sharded state requires gather or sharded checkpoint formats; interaction with tensor/pipeline parallelism ([[Model Pipeline and Tensor Parallelism]]); numerical determinism; optimizer behavior unchanged (mathematically equivalent to data parallel). Frameworks: DeepSpeed, FSDP, JAX sharding (pjit/GSPMD).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Slow due to all-gathers | Poor overlap/slow network | Comm timeline | Prefetch, larger blocks, hybrid shard |
| OOM at gather peak | Large layer unsharded | Peak memory | Finer wrapping |
| Checkpoint restore fails | Mismatched sharding | World size | Resharding tools |

## Links
Related: [[Distributed Training Communication]], [[Mixed Precision Training]].
