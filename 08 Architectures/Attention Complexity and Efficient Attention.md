---
tags: [architectures, attention, efficiency]
status: complete
---

# Attention Complexity and Efficient Attention

## Cost
Standard attention: scores $QK^\top\in\mathbb R^{n\times n}$ cost $O(n^2d)$ time and $O(n^2)$ memory per head; FFN costs $O(nd^2)$, so attention dominates when $n\gtrsim d$ ([[Complexity and FLOP Counting]]). Training memory for stored score matrices is the main bottleneck; inference cost is dominated by memory bandwidth reading the KV cache.

## FlashAttention
(Dao et al. 2022.) Exact attention made **IO-aware**: tile $Q,K,V$ into blocks held in fast SRAM, compute softmax incrementally with the online-softmax recurrence (running max and sum), and never materialize the $n\times n$ matrix in GPU HBM; backward recomputes scores. Memory becomes $O(n)$, wall-clock 2–4× faster, mathematically identical. Later versions improve parallelism and low precision. The speedup comes from reducing memory traffic ([[Floating Point Arithmetic]]).

## Approximate methods
| Approach | Idea | Examples |
|---|---|---|
| Sparse/local patterns | Attend to windows, strides, global tokens: $O(nw)$ | Sparse Transformer, Longformer, BigBird |
| Low-rank / kernel (linear) | $\operatorname{softmax}(QK^\top)\approx\phi(Q)\phi(K)^\top$, reassociate $\phi(Q)(\phi(K)^\top V)$: $O(nd^2)$ | Linformer, Performer, linear attention (Katharopoulos et al.) |
| Hashing/clustering | Attend to similar items | Reformer, Routing Transformer |
| Recurrent/state | Constant-size state | [[State Space Models and Mamba]] |
| KV-cache reduction | Fewer KV heads, eviction, quantization | [[Multi-Query and Grouped-Query Attention]] |
Approximations often lose quality on tasks requiring precise retrieval; exact FlashAttention is the standard.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| OOM at long context | $n^2$ memory | FlashAttention, chunking |
| Quality loss with linear attention | Approximation | Hybrid models, exact local + global |
| Fused kernel numerical mismatch | Low precision accumulations | Use FP32 accumulators |

## Links
Related: [[Self-Attention and Multi-Head Attention]], [[Long Context Methods]].
