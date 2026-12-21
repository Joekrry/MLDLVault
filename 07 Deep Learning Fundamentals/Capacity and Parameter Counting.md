---
tags: [deep-learning, compute, memory]
status: complete
---

# Capacity and Parameter Counting

## Parameters
| Layer | Parameters |
|---|---|
| Linear $n_{\text{in}}\to n_{\text{out}}$ | $n_{\text{out}}(n_{\text{in}}+1)$ |
| Conv, kernel $k\times k$, $C_{\text{in}}\to C_{\text{out}}$ | $C_{\text{out}}(C_{\text{in}}k^2+1)$ |
| Embedding | $Vd$ |
| BatchNorm / LayerNorm over $C$ features | $2C$ learned (BN also $2C$ buffers) |
| Transformer block (width $d$, MLP ratio 4, no biases) | about $12d^2$: $4d^2$ attention + $8d^2$ MLP |

## FLOPs
A multiply-add counts as 2 FLOPs. Linear layer forward: $2\,n_{\text{in}}n_{\text{out}}$ per example. Conv forward: $2\,C_{\text{in}}C_{\text{out}}k^2HW$ for an output $H\times W$. Training step $\approx3\times$ forward (backward about twice forward; [[Backpropagation]]). For dense transformers, training compute is about $6ND$ FLOPs for $N$ parameters and $D$ tokens (Kaplan et al. 2020).

## Memory during training
- **Parameters** $\times$ bytes per value.
- **Gradients:** same size as parameters.
- **Optimizer state:** SGD with momentum 1 extra copy; Adam 2 extra copies ([[Adam and AdamW]]). Mixed-precision training commonly keeps fp32 master weights.
- **Activations:** stored for backward, proportional to batch size $\times$ layer widths $\times$ depth; frequently the dominant term for CNNs and long-context transformers ([[Gradient Checkpointing and Memory Accounting]]).
Example: Adam with fp32 states for a 1B-parameter model: weights 4 GB + grads 4 GB + two states 8 GB = about 16 GB before activations.

## Capacity versus parameter count
Parameters are a crude proxy for capacity: weight sharing (convolution), sparsity, architecture and training procedure determine what can be learned ([[Overparameterization and Lottery Ticket]]). Compute-matched comparisons require reporting FLOPs and data, not parameters alone.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Out of memory | Activations, batch size, optimizer state | Memory profiler | Smaller batch, checkpointing, mixed precision |
| Parameter count surprises | Embedding or output layer dominates | Per-module count | Tie weights, factorize |
| FLOPs low but slow | Memory-bound ops | Profile | Fuse kernels |

## References
- Kaplan et al. (2020). Scaling Laws for Neural Language Models. arXiv:2001.08361.

## Links
Related: [[Multilayer Perceptrons]], [[Training Loop Anatomy]].
