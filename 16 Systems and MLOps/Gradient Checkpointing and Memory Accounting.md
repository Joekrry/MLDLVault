---
tags: [systems, memory, training]
status: complete
---

# Gradient Checkpointing and Memory Accounting

## Where memory goes (training)
For $N$ parameters:
| Component | Size |
|---|---|
| Parameters | $N\times$ bytes (2 for BF16, 4 for FP32) |
| Gradients | same as parameters |
| Optimizer state | SGD+momentum: 1 extra copy; **Adam: 2 extra FP32 copies** (8 bytes/param) |
| FP32 master weights (mixed precision) | 4 bytes/param |
| **Activations** | proportional to batch size × sequence length × width × depth; stored for backward |
| Temporary buffers, fragmentation, CUDA context | variable |
Mixed-precision Adam: about **16 bytes/parameter** for states ($2+2+4+8$) before activations: a 7B model needs ~112 GB (hence sharding: [[ZeRO and FSDP]]). Transformer activation memory per layer $\approx34\,sbh+5\,as^2b$ bytes (Korthikanti et al. 2022: sequence length $s$, batch $b$, hidden $h$, heads $a$), dominated by attention scores unless FlashAttention is used ([[Attention Complexity and Efficient Attention]]). Inference memory: weights plus KV cache ([[KV Cache and Inference Optimization]]).

## Gradient (activation) checkpointing
Instead of storing all intermediate activations, store only some **checkpoints** (e.g. each layer's input) and **recompute** the rest during backward (Chen et al. 2016). Memory $O(\sqrt L)$ with segment checkpoints for $L$ layers at the cost of one extra forward pass (~30% more compute; optimal binomial schedules exist). Selective recomputation (recompute only cheap, memory-heavy ops like attention scores) gives most of the saving at lower cost. Trade compute for memory ([[Backpropagation]], [[Computational Graphs and Autodiff in Practice]]).

## Other memory techniques
Mixed precision ([[Mixed Precision Training]]), optimizer-state sharding/offload ([[ZeRO and FSDP]]), gradient accumulation (smaller microbatches; [[Training Loop Anatomy]]), 8-bit optimizers, parameter-efficient fine-tuning ([[Parameter-Efficient Fine-Tuning]]), reversible layers, CPU/NVMe offload, tensor/sequence parallelism ([[Model Pipeline and Tensor Parallelism]]).

## Diagnosis
Profile peak memory (framework memory snapshots), separate static (params/optimizer) from dynamic (activations) usage, check leaks (retained graphs by accumulating losses; [[Computational Graphs and Autodiff in Practice]]), fragmentation.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| OOM at start | Static states | Param/optimizer sizes | Shard, 8-bit Adam |
| OOM grows with batch/length | Activations | Memory vs batch | Checkpointing, smaller microbatch |
| Memory grows each step | Graph retention | Loss accumulation | `.item()`/detach |

## Links
Related: [[Capacity and Parameter Counting]], [[Training Cost and Compute Estimation]].
