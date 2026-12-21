---
tags: [systems, precision, training]
status: complete
---

# Mixed Precision Training

Failure analysis is in [[Mixed Precision Failures]]; this note covers the method.

## Rationale
Lower-precision arithmetic halves memory and traffic and runs much faster on tensor cores ([[GPU Architecture and Performance Basics]]). Keep numerically sensitive pieces in FP32.

## Recipe (Micikevicius et al. 2018)
1. Maintain an **FP32 master copy** of weights and optimizer state ([[Adam and AdamW]]).
2. Run forward/backward in FP16 or BF16 copies; activations and gradients low precision.
3. **Loss scaling** (FP16): multiply loss by $S$ so small gradients remain representable; unscale before the optimizer step; dynamic scaling halves $S$ on overflow (skipping the step) and grows it periodically.
4. Accumulate matmuls in FP32; keep reductions (softmax, layernorm statistics, loss) in FP32.

## Formats
| Format | Range/precision | Notes |
|---|---|---|
| FP16 | Max 65504; 10-bit mantissa | Needs loss scaling; overflow risk |
| **BF16** | FP32 range; 7-bit mantissa | No loss scaling; default on modern accelerators |
| TF32 | FP32 range, 10-bit mantissa matmul on tensor cores | Transparent speedup for FP32 code |
| FP8 (E4M3/E5M2) | Very narrow | Needs per-tensor scaling (delayed/current scaling); used for matmuls in large-model training (Micikevicius et al. 2022) |
Low-bit optimizer states (8-bit Adam) and BF16 master weights with stochastic rounding reduce memory further ([[Model Compression]]).

## Memory effect
Parameters 2 bytes + FP32 master 4 + Adam states 8 (FP32) + gradients 2 = about 16 bytes/parameter for mixed-precision Adam ([[Gradient Checkpointing and Memory Accounting]]); not 2 bytes: savings come mostly from activations and compute speed.

## Practice
Use framework autocast (op-level allow/deny lists), GradScaler for FP16, check for NaNs/skipped steps, compare against FP32 early, keep embeddings/logits/loss in FP32 where needed ([[Numerical Stability Tricks]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Divergence only in low precision | Overflow/precision-sensitive op | BF16, FP32 for that op |
| No speedup | Dimensions misaligned, memory-bound | Pad dims, profile |
| Quality gap vs FP32 | Rounding in accumulation | FP32 accumulators |

## Links
Related: [[Floating Point Arithmetic]], [[Loss Spikes and Instability]].
