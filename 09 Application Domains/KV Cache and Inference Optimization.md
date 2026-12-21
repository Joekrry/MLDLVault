---
tags: [nlp, inference, systems]
status: complete
---

# KV Cache and Inference Optimization

## KV cache
Autoregressive generation recomputes attention over previous tokens each step; caching each layer's keys and values reduces per-token compute from $O(n)$ forward passes of the whole prefix to one new token attending over cached $K,V$ ([[Decoder-only Transformers]]). **Memory:** $2\cdot L\cdot n_{kv}\cdot d_{head}\cdot n\cdot b\cdot\text{bytes}$ (layers, KV heads, length, batch). Example: 7B-class model, 32 layers, 32 KV heads, $d_{head}=128$, fp16, 4096 tokens $\approx2$ GB per sequence; so cache, not weights, limits batch size at long context ([[Multi-Query and Grouped-Query Attention]]).

## Two phases
**Prefill:** process the prompt in parallel (compute-bound). **Decode:** one token per step (memory-bandwidth-bound: each step reads all weights and the KV cache). Throughput improves by batching many sequences to amortize weight reads ([[Complexity and FLOP Counting]]).

## Techniques
| Technique | Effect |
|---|---|
| Continuous (in-flight) batching | Insert/remove requests every step; avoids waiting for the longest sequence |
| PagedAttention (vLLM) | Block-based KV allocation like virtual memory; near-zero fragmentation; prefix sharing |
| GQA/MQA, MLA | Smaller cache ([[Multi-Query and Grouped-Query Attention]]) |
| KV quantization/eviction, sliding window, attention sinks | Cache compression |
| Weight quantization (INT8/INT4, GPTQ, AWQ) | Less memory traffic ([[Model Compression]]) |
| FlashAttention, fused kernels | Efficient attention ([[Attention Complexity and Efficient Attention]]) |
| Speculative decoding | Fewer sequential large-model steps ([[Decoding Strategies]]) |
| Tensor/pipeline parallelism | Fit models across GPUs |
| Prefix caching | Reuse cache for shared system prompts |

## Metrics
Time to first token (prefill), inter-token latency, throughput (tokens/s), cost per token, GPU utilization; latency–throughput trade-off set by batch size.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| OOM at long context | KV cache | Memory breakdown | GQA, quantize, page |
| Low GPU utilization | Small batches in decode | Batch size | Continuous batching |
| Quality loss after compression | Aggressive quantization | Eval | Calibrated, mixed precision |

## Links
Related: [[Long Context Methods]], [[Production Degradation]].
