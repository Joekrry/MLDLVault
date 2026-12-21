---
tags: [architectures, rnn, gating]
status: complete
---

# GRU

## Architecture
Cho et al. (2014), a simplified gated recurrent unit with two gates and no separate cell state:
$$z_t=\sigma(W_z[h_{t-1},x_t]),\quad r_t=\sigma(W_r[h_{t-1},x_t]),\quad\tilde h_t=\tanh(W[r_t\odot h_{t-1},x_t]),$$
$$h_t=(1-z_t)\odot h_{t-1}+z_t\odot\tilde h_t.$$
Update gate $z$ interpolates between keeping the old state and adopting the candidate; reset gate $r$ controls how much past state enters the candidate. The convex combination gives $\partial h_t/\partial h_{t-1}\approx\operatorname{diag}(1-z_t)$ along the direct path: gradients preserved when $z\approx0$ (like LSTM's forget gate with input = 1 − forget).

## Comparison with LSTM
Fewer parameters: $3(n_h(n_h+n_x)+n_h)$ vs 4 for LSTM; faster; no output gate or separate memory cell, so the whole state is exposed. Empirically comparable accuracy; neither consistently wins (Chung et al. 2014; Greff et al. 2017); LSTMs may do better on tasks needing precise counting/long memory, GRUs on smaller data ([[LSTM]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Fails on long memory tasks | Update-gate saturation | Init biases, LSTM, attention |
| Exploding gradients | Recurrence | Clipping |
| Unstable on small data | Overparameterization | Dropout, smaller size |

## Links
Related: [[Recurrent Neural Networks]], [[Sequence-to-Sequence Models]].
