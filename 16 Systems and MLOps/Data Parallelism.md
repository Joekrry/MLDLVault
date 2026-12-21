---
tags: [systems, distributed, parallelism]
aliases: [Distributed Training]
status: complete
---

# Data Parallelism

## Idea
Replicate the model on $K$ workers; split each global batch into $K$ shards; each computes gradients on its shard; **synchronize gradients** (average via all-reduce); every replica applies the identical update, staying in sync. Mathematically equals large-batch SGD with batch $K\cdot B_{local}$ ([[Mini-batch and Batch Size Effects]], [[Large Batch Training]]).

## Implementation
**Synchronous** all-reduce (PyTorch DDP, Horovod): gradients bucketed and all-reduced in the **background overlapping with backward computation**; communication volume per step $\approx2N\cdot\frac{K-1}K$ bytes per GPU for ring all-reduce ([[Distributed Training Communication]]). Asynchronous parameter-server variants suffer staleness and are rarely used for large models. Memory: each replica holds full parameters, gradients and optimizer states, which limits model size ([[ZeRO and FSDP]] shards these).

## Scaling behavior
Throughput scales near-linearly while communication is hidden behind compute; efficiency drops when communication time exceeds backward compute (small models, slow interconnect, small per-GPU batch). Batch size grows with workers, so beyond the critical batch size, extra workers give diminishing returns ([[Mini-batch and Batch Size Effects]]); scale the learning rate with warmup ([[Learning Rate Schedules]]).

## Practical issues
- Data sharding with distinct shuffles per worker and per-epoch reseeding ([[Efficient Data Loading]], [[Pseudo-Random Numbers and Reproducibility]]).
- **BatchNorm statistics** per replica unless SyncBN ([[Batch Size and BatchNorm Pitfalls]]).
- Gradient accumulation for larger effective batch ([[Training Loop Anatomy]]).
- **Stragglers** and failures: synchronous steps wait for the slowest worker; checkpoint/restart; elastic training.
- Determinism: reduction order changes floating-point sums ([[Floating Point Arithmetic]]).
- Unused parameters and rank-divergent control flow cause hangs.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Poor scaling | Comm-bound | Timeline overlap | Larger local batch, bucketing, faster interconnect |
| Replicas diverge | Different seeds/data/non-sync ops | Parameter checksums | Fix sync |
| Hang | Mismatched collective calls | Logs per rank | Ensure same code path |

## Links
Related: [[Model Pipeline and Tensor Parallelism]], [[Federated Learning]].
