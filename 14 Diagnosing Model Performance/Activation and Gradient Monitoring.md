---
tags: [diagnostics, monitoring, logging]
status: complete
---

# Activation and Gradient Monitoring

## What to log
Cheap scalar summaries per step or every $k$ steps; histograms less often.
| Quantity | Healthy range / interpretation |
|---|---|
| Loss (train, validation) | Smooth decline; compare to initial value ([[Initialization Diagnosis]]) |
| Global gradient norm | Stable order of magnitude; spikes precede loss spikes ([[Loss Spikes and Instability]]) |
| Per-layer gradient norm and relative to weight norm | Similar across layers ([[Gradient Pathology Diagnosis]]) |
| Update-to-weight ratio | ~$10^{-3}$ heuristic ([[Update-to-Weight Ratio]]) |
| Activation mean/std per layer | Roughly constant across depth; no collapse to 0 or blow-up |
| Fraction of zero activations (ReLU) | Not near 0% or 100% ([[Dead ReLUs and Saturated Units]]) |
| Weight norms per layer | No unbounded growth; with weight decay, stable ([[Weight Decay in Deep Networks]]) |
| Learning rate, loss scale | As scheduled ([[Learning Rate Diagnosis]]) |
| Attention entropy/logit magnitude (transformers) | Not collapsing to one-hot or uniform ([[Transformer Failure Modes]]) |
| Fraction of clipped steps | Low ([[Gradient Clipping]]) |
| Throughput, memory | Detect data-loading/numerical regressions |
| Fraction of non-finite values | Zero ([[NaN and Inf Losses]]) |

## Implementation
Forward/backward hooks on modules, or built-in logging in experiment trackers; log aggregated statistics (mean, std, max, percentile) rather than full tensors; sample a fixed monitoring batch for comparable activation statistics; keep overhead low (sync only when logging).

## Reading the logs
Trends and ratios matter more than absolute values. Compare against a known-good run. Alert on discontinuities: sudden jumps in gradient norm, activation std, or loss; correlate with batch indices and LR schedule events. Layer-wise histograms over time reveal drift (saturation, dead units).

## Pitfalls
Logging too often slows training; statistics computed on training mode (BatchNorm/dropout) differ from eval; per-batch statistics are noisy (smooth with moving averages); logging only the loss hides root causes.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Cannot localize failure | Insufficient logging | Add per-layer stats |
| Overhead large | Histograms every step | Reduce frequency |

## Links
Related: [[Training Debugging Playbook]], [[Reproducibility and Seed Variance]].
