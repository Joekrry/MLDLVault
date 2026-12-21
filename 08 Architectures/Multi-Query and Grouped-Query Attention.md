---
tags: [architectures, attention, inference]
status: complete
---

# Multi-Query and Grouped-Query Attention

## KV cache bottleneck
During autoregressive decoding, keys and values of all previous tokens are cached. Per token the cache holds $2\cdot n_{layers}\cdot n_{kv\text{-}heads}\cdot d_{head}$ values; with multi-head attention ($n_{kv}=n_{heads}$) the cache grows large and decoding becomes memory-bandwidth-bound (reading the cache each step), limiting batch size and throughput.

## Multi-query attention (MQA)
Shazeer (2019): all query heads **share a single** key and value head. KV cache shrinks by a factor $n_{heads}$, speeding up decoding substantially, at some quality loss and training instability.

## Grouped-query attention (GQA)
Ainslie et al. (2023): $G$ groups of query heads share a KV head ($1<G<n_{heads}$): interpolates between MHA ($G=n_{heads}$) and MQA ($G=1$). Achieves near-MHA quality with near-MQA speed; models can be **uptrained** from MHA checkpoints by mean-pooling KV heads and brief continued training. Adopted widely (LLaMA 2 70B, Mistral, etc.).

## Related
Multi-head latent attention (low-rank compressed KV), sliding-window caches, cache quantization and eviction, PagedAttention (virtual-memory-style cache management) ([[Attention Complexity and Efficient Attention]], [[Decoder-only Transformers]]).

## Example
32 layers, 32 heads, $d_{head}=128$, fp16: MHA cache per token $=2\cdot32\cdot32\cdot128\cdot2$ bytes $=0.5$ MB; with 8 KV heads (GQA) $=0.125$ MB: a 4× reduction ([[Capacity and Parameter Counting]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Quality drop with MQA | Single KV head capacity | GQA with more groups |
| Inference still memory-bound | Long context, big batch | Quantize/page KV cache |
| Conversion degradation | Naive head dropping | Mean pooling and uptraining |

## Links
Related: [[Self-Attention and Multi-Head Attention]], [[Long Context Methods]].
