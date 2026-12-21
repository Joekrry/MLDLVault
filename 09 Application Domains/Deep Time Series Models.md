---
tags: [time-series, deep-learning]
status: complete
---

# Deep Time Series Models

| Model | Idea |
|---|---|
| **DeepAR** (Salinas et al. 2020) | Autoregressive LSTM shared across many related series, outputs parameters of a likelihood (Gaussian, negative binomial for counts); probabilistic forecasts by sampling ([[LSTM]], [[Common Discrete Distributions]]) |
| **N-BEATS** (Oreshkin et al. 2020) | Stack of fully connected blocks with backward/forward residual links producing forecast and "backcast"; pure MLP, strong on M4 ([[Multilayer Perceptrons]]) |
| **Temporal Fusion Transformer** (Lim et al. 2021) | Variable selection networks, LSTM encoder-decoder, interpretable multi-head attention, quantile outputs; handles static, known-future and observed covariates |
| **Informer / Autoformer** | Efficient or decomposition-based attention for long horizons ([[Attention Complexity and Efficient Attention]]) |
| **PatchTST** (Nie et al. 2023) | Series split into patches as transformer tokens, channel-independent; improves long-horizon forecasting ([[Vision Transformers]] analogue) |
| **DLinear** (Zeng et al. 2023) | One linear layer on trend/seasonal decomposition; matched or beat many transformer variants on long-horizon benchmarks |
| Foundation models (TimesFM, Chronos, Moirai) | Pretrained on large corpora for zero-shot forecasting; Chronos tokenizes values and uses language-model training |

## When deep models help
Many related series (global models), rich covariates, long histories, cross-series patterns. Less advantage on a few short series where statistical baselines dominate. Compare with tuned boosted trees and linear models ([[Time Series Forecasting with ML]]).

## Training notes
Window sampling with history length $L$; per-series scaling (instance normalization, RevIN) handles level shifts; quantile or likelihood losses for uncertainty ([[Regression Loss Functions]]); rolling-origin backtests and proper probabilistic scores. Benchmark caveat: many long-horizon datasets are small, normalized and strongly seasonal, which flatters simple models.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Linear baseline matches deep model | Little nonlinear structure | DLinear/naive comparison | Simplify |
| Overfits small series | Capacity | Learning curve | Global model, regularization |
| Poor interval calibration | Misspecified likelihood | Coverage test | Quantile loss, conformal calibration |
| Level shifts break model | No instance normalization | Scale sensitivity | RevIN |

## Links
Related: [[Recurrent Neural Networks]], [[Transformer Failure Modes]].
