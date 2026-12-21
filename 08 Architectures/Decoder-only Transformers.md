---
tags: [architectures, transformers, language-models]
status: complete
---

# Decoder-only Transformers

## Architecture
Stack of blocks of **causally masked** self-attention and FFN, with no encoder or cross-attention (GPT family). Token $t$ attends only to tokens $\le t$: mask $M_{ij}=-\infty$ for $j>i$.

## Objective
Next-token prediction: maximize $\sum_t\ln p_\theta(x_t\mid x_{<t})$ (cross-entropy, [[Classification Loss Functions]]). Teacher forcing gives a loss at every position in parallel from a single pass: very sample-efficient. Perplexity $=\exp(\text{mean NLL})$ ([[Entropy and Cross-Entropy]]). Conditioning on a prompt is just a prefix, so one model handles many tasks by prompting; scaling model size, data and compute improves loss as a power law (Kaplan et al. 2020; Hoffmann et al. 2022 "Chinchilla": compute-optimal training uses roughly 20 tokens per parameter) ([[Capacity and Parameter Counting]]).

## Inference
Autoregressive sampling with a **KV cache**: store keys and values of past tokens, so each new token costs $O(n)$ attention instead of recomputing; cache memory $\propto$ layers × heads × length ([[Multi-Query and Grouped-Query Attention]]). Decoding: greedy, beam, temperature, top-$k$, nucleus (top-$p$) sampling.

## Modern recipe elements
RMSNorm pre-normalization, SwiGLU FFN, rotary position embeddings, no biases, grouped-query attention, tied or untied embeddings, large-batch AdamW with cosine/warmup-stable-decay ([[Layer Norm RMSNorm Group Norm Instance Norm]], [[Activation Functions]], [[Positional Encodings]], [[Adam and AdamW]]).

## Why decoder-only dominates
Simple, unified training objective; scales cleanly; in-context learning emerges with scale; efficient KV caching. Bidirectional encoders still preferred for embeddings/classification at small scale.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Information leak (loss suspiciously low) | Mask bug | Gradient from future tokens | Fix mask |
| Repetition loops | Decoding | n-gram repeats | Sampling, penalties |
| Loss spikes at scale | Instability | [[Loss Spikes and Instability]] | Lower LR, QK-norm, z-loss |
| Degradation at long context | Position extrapolation | Needle tests | [[Long Context Methods]] |

## Links
Related: [[Transformer Encoder-Decoder]], [[LLM Fine-tuning Failure Modes]].
