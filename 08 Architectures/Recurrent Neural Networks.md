---
tags: [architectures, rnn, sequences]
status: complete
---

# Recurrent Neural Networks

## Model
A hidden state carries information across time: $h_t=\phi(W_{hh}h_{t-1}+W_{xh}x_t+b)$, outputs $y_t=W_{hy}h_t$. **Parameter sharing** across time makes the model handle variable-length sequences with fixed parameters. Unrolled over $T$ steps, an RNN is a deep network with tied weights ([[Backpropagation Through Time]]).

## Properties and limits
- Turing complete in principle; in practice the effective memory is short.
- Sequential dependence prevents parallelization over time; training time $O(T)$ sequentially.
- **Gradient problems:** the Jacobian product $\prod_t\frac{\partial h_t}{\partial h_{t-1}}$ involves $W_{hh}^T$; gradient norm scales roughly like $\rho(W_{hh})^T$ (spectral radius), vanishing when $<1$ and exploding when $>1$ ([[Vanishing and Exploding Gradients]], [[Eigendecomposition]]). Mitigations: gating (LSTM, GRU), gradient clipping ([[Gradient Clipping]]), orthogonal/identity initialization (IRNN), layer normalization, residual connections.
- Fixed-size hidden state is an information bottleneck for long inputs, motivating attention ([[Attention Mechanism]]).

## Uses
Language modeling (historical), speech, time series, control; largely replaced by transformers for large-scale text, but still relevant for streaming, low-latency, small-memory settings and recently revived in linear recurrent models and state-space models ([[State Space Models and Mamba]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Loss NaN/exploding | Exploding gradients | Gradient norm | Clipping, init |
| Ignores long-range context | Vanishing gradients | Dependency-distance probes | [[LSTM]]/[[GRU]], attention |
| Slow training | Sequential compute | Throughput | Truncate, batching, convolution/transformer |
| Padding contamination | Variable-length batches | Masks | Pack sequences, masks |

## Links
Related: [[Bidirectional and Deep RNNs]], [[RNN Failure Modes]].
