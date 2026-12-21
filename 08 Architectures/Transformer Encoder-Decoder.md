---
tags: [architectures, transformers]
status: complete
---

# Transformer Encoder-Decoder

## Architecture
Vaswani et al. (2017), "Attention Is All You Need." **Encoder:** $N$ identical layers, each: multi-head self-attention, then position-wise feed-forward network $\text{FFN}(x)=W_2\,\phi(W_1x+b_1)+b_2$ (inner width $4d$), each sublayer wrapped with residual connection and layer normalization ([[Self-Attention and Multi-Head Attention]], [[Residual Connections]], [[Layer Norm RMSNorm Group Norm Instance Norm]]). **Decoder:** $N$ layers of (masked self-attention, **cross-attention** over encoder outputs with queries from the decoder and keys/values from the encoder, FFN). Input embeddings plus positional encodings ([[Positional Encodings]]); output projection and softmax over vocabulary, often tying embedding weights.

## Training and decoding
Teacher forcing with causal mask for decoder self-attention: all target positions computed in parallel. Inference is autoregressive, one token at a time, caching past keys/values (KV cache, [[Multi-Query and Grouped-Query Attention]]). Original recipe: Adam with warmup then inverse-sqrt decay, label smoothing, dropout, checkpoint averaging ([[Learning Rate Schedules]], [[Label Smoothing]]).

## Variants by use
| Type | Examples | Use |
|---|---|---|
| Encoder-only (bidirectional) | BERT | Classification, tagging, embeddings |
| Encoder-decoder | T5, BART, original Transformer | Translation, summarization |
| Decoder-only | GPT | Generation ([[Decoder-only Transformers]]) |

## Cost
Per layer: attention $O(n^2d)$, FFN $O(nd^2)$; parameters about $12d^2$ per layer ([[Capacity and Parameter Counting]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Cross-attention ignores source | Weak conditioning, hallucination | Alignment maps | Coverage, more data |
| Training diverges early | Post-LN without warmup | Loss curve | Warmup, Pre-LN ([[Pre-LN versus Post-LN]]) |
| Exposure bias | Teacher forcing | Rollout error | Scheduled sampling, RL |

## Links
Related: [[Sequence-to-Sequence Models]], [[Transformer Failure Modes]].
