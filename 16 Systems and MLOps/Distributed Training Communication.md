---
tags: [systems, distributed, communication]
status: complete
---

# Distributed Training Communication

## Collectives
| Operation | Meaning | Use |
|---|---|---|
| **All-reduce** | Every worker ends with the sum (or mean) of all inputs | Gradient synchronization ([[Data Parallelism]]) |
| **Reduce-scatter** | Sum then each worker gets one shard | Sharded gradients ([[ZeRO and FSDP]]) |
| **All-gather** | Every worker collects all shards | Parameter gathering |
| **Broadcast / reduce / all-to-all** | one-to-all, all-to-one, personalized exchange | Initialization, MoE routing ([[Mixture of Experts]]) |
All-reduce = reduce-scatter + all-gather.

## Cost model
Latency–bandwidth ($\alpha$–$\beta$) model: time $=\alpha+n/\beta$ for a message of $n$ bytes. **Ring all-reduce** with $K$ workers: each worker sends/receives $\frac{2(K-1)}{K}n\approx2n$ bytes in $2(K-1)$ steps: bandwidth-optimal and independent of $K$ for large messages, but latency grows linearly with $K$. **Tree/double-binary-tree** algorithms have logarithmic latency (better for small messages and many nodes); hierarchical schemes reduce within a node over NVLink then across nodes. All-reduce of a 1B-parameter FP16 gradient (2 GB) over a 100 GB/s effective link takes ~40 ms.

## Topology and hardware
Intra-node: NVLink/NVSwitch (hundreds of GB/s per GPU); inter-node: InfiniBand/RoCE (tens of GB/s per GPU; ~10× slower), so place communication-heavy parallelism (tensor) inside nodes and lower-volume ones (data, pipeline) across ([[Model Pipeline and Tensor Parallelism]]). Libraries: NCCL, MPI, Gloo.

## Overlap and reduction
Overlap communication with computation (bucketed gradient all-reduce during backward; prefetching all-gathers); reduce volume: gradient compression (quantization, top-$k$ sparsification with error feedback; PowerSGD low-rank), lower-precision gradients, local SGD/infrequent synchronization (federated-style; [[Federated Learning]]), larger local batches/accumulation.

## Diagnosing
Profile communication share of step time ([[Profiling and Bottleneck Diagnosis]]); measure achieved vs peak bus bandwidth (nccl-tests); scale tests (weak/strong scaling efficiency).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Scaling efficiency collapses across nodes | Inter-node bandwidth | NCCL bandwidth test | Hierarchical comm, overlap |
| Hangs/timeouts | Mismatched collectives, failed node | Per-rank logs | Watchdogs, elastic restart |
| Stragglers | Heterogeneous/slow GPU | Per-rank step time | Replace node |

## Links
Related: [[ADMM]], [[Stochastic Gradient Descent]].
