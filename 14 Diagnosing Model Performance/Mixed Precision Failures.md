---
tags: [diagnostics, numerics, mixed-precision]
status: complete
---

# Mixed Precision Failures

## Formats
FP16: 5 exponent bits, 10 mantissa; max 65504, smallest normal $\approx6\times10^{-5}$ (subnormals to $\approx6\times10^{-8}$). BF16: 8 exponent bits (FP32 range), 7 mantissa bits (coarser precision). FP8 variants need per-tensor scaling ([[Floating Point Arithmetic]]).

## Failure sources
| Failure | Mechanism | Diagnosis | Fix |
|---|---|---|---|
| **Overflow** (Inf/NaN) in FP16 | Activations, attention logits, losses exceed 65504 | NaN/Inf flags in activations; loss scale shrinking repeatedly | BF16; clip/normalize; compute attention scores/softmax in FP32 |
| **Gradient underflow** | Small gradients round to 0 in FP16 | Fraction of zero gradients; training stalls | **Dynamic loss scaling:** multiply loss by $S$ (e.g. $2^{15}$), unscale gradients before the optimizer; halve $S$ on overflow, grow it periodically |
| **Precision loss in accumulation** | Summing many small terms in low precision (reductions, softmax denominators, normalization statistics, optimizer states) | Results differ from FP32 baseline | FP32 accumulators and master weights; compute norm statistics/softmax in FP32 |
| **Updates absorbed** | Small $\Delta\theta$ added to large weights vanishes in FP16/BF16 | Weights not changing | FP32 master copy of weights ([[Update-to-Weight Ratio]]) |
| **BF16 coarse mantissa** | ~3 significant decimal digits | Loss plateau higher than FP32; slow convergence | Keep sensitive ops (layer norm, softmax, loss, optimizer) in FP32; stochastic rounding |
| **Loss scaling interactions** | Clipping before unscaling, NaN skip hiding bugs | Clip statistics inflated by $S$ | Unscale then clip ([[Gradient Clipping]]) |
| **Inference quantization (INT8/FP8)** | Outliers, activation ranges | Accuracy drop | Per-channel scales, calibration, outlier handling ([[Model Compression]]) |

## Diagnostic procedure
1. Compare loss curves and gradient statistics against an FP32 run on a short budget.
2. Log loss scale, count of skipped steps, and non-finite counts ([[NaN and Inf Losses]], [[Activation and Gradient Monitoring]]).
3. Bisect: run individual layers/ops in FP32 to find the culprit.
4. Check data/labels in half precision (large values).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Repeated "skipped step" warnings | Persistent overflow | BF16, lower LR, normalize |
| Loss worse than FP32 | Precision-sensitive op | FP32 for that op |
| Training diverges only in FP16 | Range | BF16 |

## Links
Related: [[Loss Spikes and Instability]], [[Numerical Stability Tricks]].
