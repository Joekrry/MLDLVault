---
tags: [architectures, rnn, seq2seq]
status: complete
---

# Sequence-to-Sequence Models

## Encoder-decoder
Sutskever et al. (2014), Cho et al. (2014): an **encoder** RNN reads source $x_{1:S}$ into a context (final hidden state); a **decoder** RNN generates target $y_{1:T}$ autoregressively: $p(y\mid x)=\prod_tp(y_t\mid y_{<t},x)$, with softmax over vocabulary at each step ([[Recurrent Neural Networks]], [[Probability Axioms and Conditioning]]). Trained by maximum likelihood (cross-entropy) ([[Maximum Likelihood Estimation]]).

## Bottleneck and attention
A single fixed vector must summarize the whole source; quality degrades with length. **Attention** (Bahdanau et al. 2015) lets the decoder compute a weighted sum of all encoder states at each step, removing the bottleneck and giving soft alignments ([[Attention Mechanism]]); generalized into transformers ([[Transformer Encoder-Decoder]]).

## Training and inference
- **Teacher forcing:** feed ground-truth previous tokens during training (fast, stable).
- **Exposure bias:** at inference the model conditions on its own predictions, a distribution it never saw in training, so errors compound. Mitigations: scheduled sampling, sequence-level training (minimum risk, RL), noising.
- **Decoding:** greedy, beam search (width ~4–10; larger beams can reduce quality, favoring short or generic outputs without length normalization), sampling (temperature, top-$k$, nucleus).
- Metrics: BLEU/ROUGE/exact match, human evaluation ([[Evaluating Generative Models]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Repetition/degeneration | Greedy/beam decoding | Output n-gram repeats | Repetition penalty, sampling |
| Truncated or too-short outputs | Beam search length bias | Output length stats | Length normalization |
| Copy errors (names, numbers) | No copy mechanism | Error analysis | Pointer-generator, subwords |
| Quality drops with source length | Bottleneck | BLEU vs length | Attention |

## Links
Related: [[Structured Prediction]], [[RNN Failure Modes]].
