---
tags: [numerics, complexity, compute]
status: complete
---

# Complexity and FLOP Counting

## Counting convention
A multiply-add is 2 FLOPs. Matrix multiply $(m\times k)(k\times n)$: $2mkn$ FLOPs. Big-O hides constants that matter in practice.

## Layer costs
| Layer | Forward FLOPs | Parameters |
|---|---|---|
| Linear $d_{in}\to d_{out}$, batch $B$ | $2Bd_{in}d_{out}$ | $d_{in}d_{out}$ |
| Conv $k\times k$, $C_{in}\to C_{out}$, output $H\times W$ | $2C_{in}C_{out}k^2HW$ | $C_{in}C_{out}k^2$ |
| Self-attention, length $T$, width $d$ | $\approx8Td^2+4T^2d$ (projections + scores/values) | $4d^2$ |
| MLP block (ratio 4) | $16Td^2$ | $8d^2$ |
| Embedding lookup | $\approx0$ | $Vd$ |
Attention is $O(T^2)$ in length; at long context it dominates over the $O(Td^2)$ projections. Training costs about $3\times$ forward ([[Backpropagation]]); dense transformers $\approx6ND$ FLOPs for $N$ parameters and $D$ tokens ([[Capacity and Parameter Counting]]).

## Compute versus memory
**Arithmetic intensity** $=$ FLOPs / bytes moved. Operations with low intensity (elementwise ops, layernorm, softmax, small-batch matmul) are memory-bandwidth bound: speed is set by bytes, not FLOPs (roofline model). Fusing kernels and larger tiles help. Large matmuls are compute-bound.

## Algorithmic complexity examples
Dense linear solve $O(n^3)$; SVD $O(mn\min(m,n))$; $k$-NN brute force $O(nd)$ per query; kernel methods $O(n^2)$ memory, $O(n^3)$ time; Cholesky $\tfrac13n^3$.

## Pitfalls
FLOPs ignore memory traffic, parallelism and kernel efficiency, so lower FLOPs does not imply lower latency; hardware peak is rarely reached (model FLOPs utilization of about 30 to 50% is typical in published large-scale training runs, e.g. 46.2% reported for PaLM 540B; small or memory-bound workloads reach far less).

## Links
Related: [[Floating Point Arithmetic]], [[Matrix Calculus]].
