---
tags: [moc]
---

# Systems and MLOps

GPU performance, distributed training, memory, compression, serving, monitoring, reproducibility.

Progress: 19 of 19 notes written. `[x]` = written, `[ ]` = planned.

Back to [[Home]] | [[Master Plan]]

## Topics

- [x] [[GPU Architecture and Performance Basics]] - SMs, memory hierarchy, tensor cores
- [x] [[Roofline Model]] - compute-bound versus memory-bound
- [x] [[Mixed Precision Training]] - FP16 versus BF16, loss scaling
- [x] [[Gradient Checkpointing and Memory Accounting]] - where memory goes
- [x] [[Training Cost and Compute Estimation]] - FLOPs per token, 6ND approximation
- [x] [[Data Parallelism]] - gradient synchronization
- [x] [[Model Pipeline and Tensor Parallelism]] - partitioning strategies
- [x] [[ZeRO and FSDP]] - sharded states
- [x] [[Distributed Training Communication]] - all-reduce, bandwidth, topology
- [x] [[Efficient Data Loading]] - input pipeline bottlenecks
- [x] [[Profiling and Bottleneck Diagnosis]] - tools, reading traces
- [x] [[Model Compression]] - pruning, quantization (PTQ, QAT), distillation
- [x] [[Inference Serving]] - batching, latency and throughput
- [x] [[Experiment Tracking and Reproducibility]] - configs, seeds, artifacts
- [x] [[ML Pipelines and Feature Stores]] - orchestration, consistency
- [x] [[Model Deployment Patterns]] - shadow, canary, rollback
- [x] [[Monitoring and Drift Detection]] - data, prediction, performance monitoring
- [x] [[Training-Serving Skew]] - causes and checks
- [x] [[Technical Debt in ML Systems]] - hidden dependencies, feedback loops
