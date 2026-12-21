---
tags: [architectures, sequence-models, ssm]
status: complete
---

# State Space Models and Mamba

## Linear state-space layer
Continuous system $h'(t)=Ah(t)+Bx(t)$, $y(t)=Ch(t)$; discretized (e.g. zero-order hold with step $\Delta$): $h_t=\bar Ah_{t-1}+\bar Bx_t$, $y_t=Ch_t$ ([[Differential Equations Basics]], [[Kalman Filter and State-Space Models]]). Two equivalent computations: **recurrent** (constant memory per step, fast inference) and **convolutional**: $y=x*\bar K$ with kernel $\bar K=(C\bar B,C\bar A\bar B,\dots)$, computed by FFT in $O(n\log n)$ for parallel training (linear time-invariant systems).

## S4
(Gu et al. 2022.) Structured parameterization of $A$ (HiPPO initialization derived from optimal polynomial projection of the input history; diagonal-plus-low-rank structure) enables stable long-range memory and efficient kernel computation; strong results on Long Range Arena. S4D/S5/DSS simplify to diagonal $A$.

## Mamba
(Gu and Dao 2023.) **Selective** SSM: make $\Delta$, $B$, $C$ functions of the input, so the model can choose what to remember or ignore (content-based reasoning, e.g. selective copying) — but this breaks time-invariance and the convolutional form. Computed with a hardware-aware **parallel scan** keeping state in fast SRAM; blocks combine a gated MLP with the selective SSM; linear time in sequence length and constant-memory generation. Mamba-2 relates SSMs to attention via structured state-space duality.

## Comparison with transformers
Linear scaling and small inference state versus quadratic attention ([[Attention Complexity and Efficient Attention]]). Weaker at exact recall/in-context retrieval from long contexts (finite-state bottleneck); hybrid models mixing attention and SSM layers are common. Training/efficiency advantages are workload-dependent.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Poor recall of exact tokens | Compressed state | Retrieval/needle tests | Hybrid with attention |
| Numerical instability | Eigenvalues near 1, low precision | State norms | Constrain $A$, fp32 scan |
| Slow without custom kernels | Scan implementation | Throughput | Fused kernels |

## Links
Related: [[Recurrent Neural Networks]], [[Long Context Methods]].
