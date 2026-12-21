---
tags: [architectures, rnn, gating]
status: complete
---

# LSTM

## Architecture
Hochreiter and Schmidhuber (1997); forget gate added by Gers et al. (2000). State: cell $c_t$ and hidden $h_t$. With $[h_{t-1},x_t]$ input:
$$f_t=\sigma(W_f[h_{t-1},x_t]+b_f),\quad i_t=\sigma(W_i[\cdot]+b_i),\quad o_t=\sigma(W_o[\cdot]+b_o),\quad\tilde c_t=\tanh(W_c[\cdot]+b_c),$$
$$c_t=f_t\odot c_{t-1}+i_t\odot\tilde c_t,\qquad h_t=o_t\odot\tanh(c_t).$$
Forget gate $f$ decides what to keep, input gate $i$ what to write, output gate $o$ what to expose.

## Gradient flow
The cell update is additive: $\frac{\partial c_t}{\partial c_{t-1}}=\operatorname{diag}(f_t)$ (plus small terms through gates). Gradients along the cell path are multiplied by forget-gate values; with $f\approx1$ they pass nearly unchanged, an "error carousel" mitigating vanishing gradients ([[Vanishing and Exploding Gradients]], [[Residual Connections]] analogue). Initialize forget-gate bias to about 1 so memory is retained at the start (Jozefowicz et al. 2015).

## Properties
4× the parameters of a vanilla RNN of the same size: $4(n_h(n_h+n_x)+n_h)$. Variants: peephole connections, coupled input/forget gate, projection layers; compare with GRU ([[GRU]]). Gradient clipping still needed for exploding gradients. Architecture search found few consistent improvements over the standard cell (Greff et al. 2017, LSTM: A Search Space Odyssey: forget gate and output activation matter most).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Forgets quickly | Forget gate near 0 | Gate statistics | Bias init $\approx1$ |
| Exploding loss | Large gradients | Norm | Clipping |
| Slow | Sequential | Throughput | cuDNN fused kernels, truncation |
| Overfitting small data | Large hidden size | Validation | Dropout (variational), weight decay |

## Links
Related: [[Recurrent Neural Networks]], [[Backpropagation Through Time]].
