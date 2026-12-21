---
tags: [architectures, transformers, long-context]
status: complete
---

# Long Context Methods

## Problem
Quadratic attention cost, KV cache growth, and failure of positions never seen in training limit context length.

## Position extrapolation and extension
- **RoPE scaling:** position interpolation compresses positions by $L'/L$ so they stay within the trained range; NTK-aware scaling and YaRN rescale frequencies non-uniformly (keep high-frequency dimensions, interpolate low-frequency), usually followed by short fine-tuning on long sequences ([[Positional Encodings]]).
- **ALiBi** and relative biases extrapolate more gracefully.
- Continued pretraining on long documents, with data mixes containing genuinely long-range dependencies.

## Efficient architectures
Sliding-window/local attention with global tokens (Longformer, Mistral's sliding window, attention sinks that keep initial tokens, StreamingLLM), sparse and linear attention, SSMs and hybrids ([[Attention Complexity and Efficient Attention]], [[State Space Models and Mamba]]), KV-cache compression and quantization ([[Multi-Query and Grouped-Query Attention]]), ring/sequence parallelism for training across devices.

## Retrieval and memory
Retrieval-augmented generation selects relevant passages instead of reading everything; recurrent memory transformers, compressive memory, summarization hierarchies ([[Memory-Augmented Networks]]).

## Evaluation caveats
Advertised context length is not usable context: models show "lost in the middle" degradation (Liu et al. 2023), where information in the middle of long inputs is used worse than at the ends; needle-in-a-haystack tests are easy and overstate ability; use multi-hop, aggregation and long-document QA benchmarks (e.g. RULER-style tasks) ([[Evaluating Generative Models]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Perplexity explodes past train length | Position out-of-distribution | PPL vs length | RoPE scaling, fine-tune |
| Ignores mid-context facts | Position bias | Position-sweep test | Training on long data, retrieval |
| Memory/latency blowup | KV cache | Cache size | GQA, quantization, windowing |

## Links
Related: [[Decoder-only Transformers]], [[1D and 3D Convolutions and TCNs]].
