---
tags: [systems, compute, estimation]
status: complete
---

# Training Cost and Compute Estimation

## FLOPs per token
Dense transformer with $N$ parameters (non-embedding): forward $\approx2N$ FLOPs/token (each parameter does one multiply-add); backward $\approx4N$; so training $\approx6N$ FLOPs per token and total compute $C\approx6ND$ for $D$ tokens (Kaplan et al. 2020; [[Capacity and Parameter Counting]], [[Scaling Laws]]). Add attention term $\approx12\,L\,h\,s$ per token ($L$ layers, width $h$, context $s$) when $s$ is comparable to $h$ ([[Complexity and FLOP Counting]]). Activation recomputation adds ~33% ([[Gradient Checkpointing and Memory Accounting]]). Inference: $\approx2N$ FLOPs/token (decode is memory-bound; [[Roofline Model]]).

## Time and cost
$$\text{GPU-hours}=\frac{6ND}{\text{MFU}\times P_{peak}\times3600}.$$
Example: $N=7\text{B}$, $D=1\text{T}$ tokens → $4.2\times10^{22}$ FLOPs; on a GPU with $P_{peak}=3\times10^{14}$ FLOP/s (BF16) at 40% MFU ($1.2\times10^{14}$ effective): $3.5\times10^8$ s ≈ 97k GPU-hours; with 1,000 GPUs ≈ 4 days. Multiply by price per GPU-hour for monetary cost; include experiments, failed runs and restarts (often 2–5× the final run), evaluation, data processing, storage and networking.

## Planning
Choose $N,D$ under a compute budget ([[Scaling Laws]]); estimate throughput from small-scale profiling and scale with parallel efficiency ([[Data Parallelism]], [[Distributed Training Communication]]); inference-cost-aware sizing (smaller model trained longer); energy and carbon ($\text{kWh}=\text{GPU-hours}\times\text{power}\times\text{PUE}$).

## Pitfalls
MFU assumptions (optimistic MFU misestimates time); counting embeddings or MoE total vs active parameters ([[Mixture of Experts]]); ignoring sequence-length effects; data and tokenization differences between "tokens"; hardware failures and checkpoints; vendor peak numbers are for dense matmuls in ideal conditions.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Run takes 2× longer than estimate | Overestimated MFU, comms overhead | Profile ([[Profiling and Bottleneck Diagnosis]]) |
| Budget overrun | Unplanned experiments | Reserve ablation budget |

## Links
Related: [[LLM Evaluation]], [[Mixed Precision Training]].
