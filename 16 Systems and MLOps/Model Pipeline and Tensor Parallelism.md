---
tags: [systems, distributed, parallelism]
status: complete
---

# Model, Pipeline and Tensor Parallelism

Needed when a model (or its activations) does not fit on one device ([[Data Parallelism]] replicates the full model).

## Pipeline parallelism (inter-layer)
Partition layers into **stages** on different devices; pass activations forward and gradients backward between stages. Naive execution leaves devices idle ("pipeline bubble"). **Micro-batching** (GPipe, Huang et al. 2019) splits a batch into $m$ micro-batches pipelined through stages; bubble fraction $\approx\frac{p-1}{m+p-1}$ for $p$ stages. Schedules: GPipe (all forward then all backward; high activation memory), **1F1B** (PipeDream; alternate forward/backward to limit memory), interleaved schedules (Megatron) with virtual stages reduce bubbles at more communication. Balancing stage compute; communication is only boundary activations (cheap, works across slower links/nodes).

## Tensor (intra-layer) parallelism
Split individual matrices across devices. **Megatron-LM** (Shoeybi et al. 2019) for a transformer MLP $Y=\phi(XA)B$: split $A$ by columns and $B$ by rows, so each device computes a partial result with **one all-reduce** per MLP block in forward (and one in backward); attention heads are partitioned across devices (each head independent), with one all-reduce after the output projection. Needs high-bandwidth links (NVLink within a node); typical degree 2–8. **Sequence parallelism** shards LayerNorm/dropout activations along the sequence axis, reducing activation memory; **context parallelism/ring attention** for long sequences ([[Long Context Methods]]).

## Combining (3D/4D parallelism)
Tensor parallel within a node, pipeline across nodes, data parallel across replicas (plus expert parallelism for MoE; [[Mixture of Experts]]); sharded states ([[ZeRO and FSDP]]). Choose degrees to fit memory and maximize MFU given interconnect topology ([[Distributed Training Communication]], [[Training Cost and Compute Estimation]]).

## Trade-offs
| Method | Communication | Memory | Complexity |
|---|---|---|---|
| Data | Gradients (all-reduce) | Full replica | Low |
| Tensor | Activations, per layer, latency-sensitive | Sharded weights/activations | Medium |
| Pipeline | Boundary activations | Sharded layers | Bubble, scheduling |
| FSDP/ZeRO | Parameter all-gathers | Sharded everything | Medium |

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Idle GPUs | Pipeline bubbles/imbalance | Utilization timeline | More micro-batches, rebalance |
| Slow tensor parallel across nodes | Slow interconnect | Comm time | Keep TP within node |
| Numerical differences vs single GPU | Different reduction orders | Compare losses | Accept/verify tolerance |

## Links
Related: [[Gradient Checkpointing and Memory Accounting]], [[Profiling and Bottleneck Diagnosis]].
