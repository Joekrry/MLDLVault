---
tags: [diagnostics, rnn, failure-modes]
status: complete
---

# RNN Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Vanishing gradients / short memory** | Repeated Jacobian products shrink; effective horizon of tens of steps | Dependency-distance synthetic tasks (copy, adding problem); gradient norm vs lag ([[Backpropagation Through Time]]) | LSTM/GRU, orthogonal init, skip connections, attention ([[LSTM]], [[Vanishing and Exploding Gradients]]) |
| **Exploding gradients** | Spectral radius >1 | Loss/gradient-norm spikes, NaN | Gradient clipping, init, lower LR ([[Gradient Clipping]]) |
| **Exposure bias** | Teacher forcing trains on gold prefixes; at test conditions on own errors | Gap between teacher-forced and free-running metrics | Scheduled sampling, sequence-level training, noise ([[Sequence-to-Sequence Models]]) |
| **State leakage across sequences** | Hidden state not reset between independent samples (stateful training) | Results depend on batch order | Reset state at boundaries |
| **Padding contamination** | Padded steps change state or bidirectional pass reads padding | Compare padded/unpadded outputs | Masks, packed sequences ([[Bidirectional and Deep RNNs]]) |
| **Truncation artifacts** | Truncated BPTT limits credit horizon; state/gradient mismatch | Performance vs truncation length | Longer windows, stateful carry |
| **Slow training** | Sequential dependence | Throughput | Convolutional/transformer models, cuDNN fused kernels |
| **Fixed-size bottleneck in seq2seq** | Single vector summarizes input | Accuracy vs source length | Attention ([[Attention Mechanism]]) |
| **Repetition/degeneration in generation** | Greedy decoding on RNN LMs | Repeat rate | Sampling, coverage ([[Decoding Strategies]]) |
| **Dropout misuse** | Independent masks per step destroy memory | Performance vs dropout | Variational (shared mask) dropout |
| **Initial hidden state sensitivity** | Zero state mismatch with long histories | First-step errors | Learned initial state, burn-in |

## Diagnostic workflow
Overfit a short sequence; test synthetic long-range tasks to measure memory; log gradient norm vs time step ([[Gradient Pathology Diagnosis]]); compare with a convolutional/transformer baseline to decide whether recurrence is the limit.

## Links
Related: [[Recurrent Neural Networks]], [[GRU]].
