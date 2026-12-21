---
tags: [systems, data, input-pipeline]
status: complete
---

# Efficient Data Loading

## Problem
The accelerator idles if the input pipeline cannot deliver batches fast enough. Symptoms: low GPU utilization with periodic gaps in the profiler timeline, step time dominated by "data wait" ([[Profiling and Bottleneck Diagnosis]]).

## Pipeline stages and bottlenecks
Storage read → decode (JPEG/video/text tokenization) → augmentation/transform → batching/collation → host-to-device copy. Bottlenecks: slow or remote storage (network filesystems, object stores), many small files (metadata overhead), CPU-bound decoding/augmentation, Python overhead/GIL, insufficient prefetching, unbalanced shards.

## Remedies
- **Parallel workers** (`num_workers`, process pools) and **prefetching** so the next batches are prepared while the GPU computes; `pin_memory` and asynchronous host-to-device copies.
- **Sharded sequential formats** instead of millions of small files: WebDataset/TFRecord/Parquet/MDS shards, memory-mapped arrays, tokenized binary token streams for LLMs ([[Text Preprocessing and Tokenization]]).
- **Caching** preprocessed data (tokenization, resized images); local NVMe caches for remote data.
- **GPU-side decoding/augmentation** (NVIDIA DALI, torchvision on GPU), lower-resolution decoding, efficient image formats.
- **Streaming/shuffling:** shuffle buffers or shard-level plus sample-level shuffling; deterministic, resumable loaders for fault tolerance ([[Reproducibility and Seed Variance]]); seeding workers distinctly ([[Pseudo-Random Numbers and Reproducibility]]).
- **Batching:** length-bucketing/packing sequences to reduce padding waste; dynamic batching.
- Distributed: each rank reads disjoint shards ([[Data Parallelism]]).

## Correctness concerns
Shuffling quality affects convergence (sequential shard reads without global shuffling bias batches); duplicate samples across ranks; augmentation randomness per worker; ensure train/eval transforms differ ([[Train-Test Mismatch]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| GPU idle waiting | CPU/storage bound | Data-wait time | More workers, caching, sharded format |
| Memory blow-up in workers | Large prefetch/queue | RSS | Reduce prefetch factor |
| Biased batches | Poor shuffling | Batch statistics | Shuffle buffers, shard shuffling |

## Links
Related: [[Training Loop Anatomy]], [[Dataset Documentation and Versioning]].
