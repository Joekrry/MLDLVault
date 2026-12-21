---
tags: [architectures, rnn]
status: complete
---

# Bidirectional and Deep RNNs

## Bidirectional RNNs
Run one RNN forward and one backward over the sequence; concatenate states $h_t=[\overrightarrow h_t;\overleftarrow h_t]$ (Schuster and Paliwal 1997). Each position sees both past and future context: effective for tagging, recognition, encoding. **Not usable for autoregressive generation or streaming** (needs the full sequence; leaks the future) ([[Recurrent Neural Networks]]). Output dimension doubles.

## Deep (stacked) RNNs
Layer $l$ takes layer $l-1$'s hidden states as input: $h_t^{(l)}=f(W^{(l)}h_t^{(l-1)}+U^{(l)}h_{t-1}^{(l)})$. Adds hierarchical abstraction; 2–4 layers typical, more layers become hard to train. Techniques: **residual connections** between layers (as in GNMT, [[Residual Connections]]), layer normalization ([[Layer Norm RMSNorm Group Norm Instance Norm]]), variational (shared-mask) dropout between layers ([[Dropout and Variants]]), highway connections. Depth in time (unrolling) differs from depth across layers.

## Use
Bi-LSTM-CRF for sequence labeling ([[Structured Prediction]]), ELMo (bidirectional language-model features), speech recognition encoders. Largely superseded by transformer encoders (BERT-style bidirectional attention, [[Transformer Encoder-Decoder]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Train/test mismatch in generation | Used backward context at test | Unidirectional decoder |
| Vanishing gradients through layers | Depth | Residual/highway |
| Padding corrupts backward pass | Reverse over padded tail | Pack sequences with lengths |

## Links
Related: [[LSTM]], [[GRU]].
