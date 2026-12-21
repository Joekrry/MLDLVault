---
tags: [systems, serving, latency]
status: complete
---

# Inference Serving

## Metrics
**Latency** (p50/p95/p99 end-to-end, time-to-first-token for LLMs), **throughput** (requests or tokens per second), cost per request, GPU/CPU utilization, availability. Latency–throughput trade-off: batching increases throughput and latency.

## Techniques
- **Batching:** static batching (wait for a full batch or timeout), **dynamic batching** (server groups concurrent requests), **continuous/in-flight batching** for autoregressive LLMs (requests join/leave each decode step; [[KV Cache and Inference Optimization]]). Batching raises arithmetic intensity of memory-bound ops ([[Roofline Model]]).
- **Model optimization:** compile/graph optimizers (TensorRT, ONNX Runtime, XLA/torch.compile), kernel fusion, quantization/pruning/distillation ([[Model Compression]]), mixed precision, KV-cache management and speculative decoding ([[Decoding Strategies]]).
- **Parallelism for large models:** tensor/pipeline parallel serving ([[Model Pipeline and Tensor Parallelism]]).
- **Caching:** result/prefix caching, embedding caches; **warm-up** to avoid cold-start (model load, compilation) latency.
- **Architecture:** online (real-time API), batch/offline, streaming; autoscaling on request rate or queue depth; load balancing, request queuing with admission control and timeouts; separate prefill and decode pools for LLMs.
- **Serving stacks:** Triton Inference Server, TorchServe, vLLM, TGI, KServe, cloud endpoints.

## Reliability and operations
Input validation and schema checks, fallbacks (default/previous model/rules), rate limiting, observability (latency, errors, input/output statistics; [[Monitoring and Drift Detection]]), model versioning and safe rollout ([[Model Deployment Patterns]]), consistency between training and serving preprocessing ([[Training-Serving Skew]]).

## Capacity planning
Estimate per-request compute and memory; choose instance types by memory capacity and bandwidth; headroom for peaks; cost per 1k tokens.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| p99 latency spikes | Queueing, long requests, cold starts | Latency breakdown | Admission control, warm pools |
| Low GPU utilization | Small batches | Batch size distribution | Dynamic batching |
| OOM under load | KV cache growth | Memory vs concurrency | Paged cache, limits |

## Links
Related: [[Profiling and Bottleneck Diagnosis]], [[Production Degradation]].
