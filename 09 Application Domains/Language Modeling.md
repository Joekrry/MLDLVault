---
tags: [nlp, language-models]
status: complete
---

# Language Modeling

## Task
Assign probabilities to token sequences: $p(w_{1:T})=\prod_tp(w_t\mid w_{<t})$ ([[Probability Axioms and Conditioning]]). Trained by maximum likelihood = minimizing cross-entropy of next-token predictions ([[Entropy and Cross-Entropy]]).

## $n$-gram models
Approximate with $p(w_t\mid w_{t-n+1:t-1})$ estimated by counts $\frac{c(w_{t-n+1:t})}{c(w_{t-n+1:t-1})}$. Sparsity requires smoothing (add-$\alpha$, Good-Turing, interpolation, backoff, Kneser-Ney, the strongest classical method). Storage grows with $n$; no generalization across similar words.

## Neural language models
Bengio et al. (2003): embeddings plus MLP; then RNN/LSTM LMs, and transformers ([[Recurrent Neural Networks]], [[Decoder-only Transformers]]). Embeddings share statistical strength across similar words.

## Perplexity
$\text{PPL}=\exp\big(-\frac1T\sum_t\ln p(w_t\mid w_{<t})\big)=2^{H}$: the model's effective branching factor per token; lower is better. Caveats: depends on tokenization (subword vs word PPL not comparable), dataset and context length; convert to bits-per-byte for cross-tokenizer comparison; strongly correlated with but not identical to downstream quality ([[LLM Evaluation]]).

## Variants
Autoregressive (causal) vs masked ([[Masked Language Modeling and BERT]]); conditional LMs (translation, captioning); character-level and byte-level LMs ([[Text Preprocessing and Tokenization]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Low perplexity, poor generations | Decoding, exposure bias | Sample quality | [[Decoding Strategies]] |
| Test perplexity inflated | Data contamination or domain shift | Overlap checks | Held-out domain |
| Zero probability | No smoothing | Unseen $n$-grams | Smoothing |

## Links
Related: [[Pretraining Objectives]], [[Scaling Laws]].
