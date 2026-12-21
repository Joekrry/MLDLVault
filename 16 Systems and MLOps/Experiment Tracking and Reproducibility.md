---
tags: [mlops, experiments, reproducibility]
status: complete
---

# Experiment Tracking and Reproducibility

## What to record
For every run: **code** version (git commit, diff for uncommitted changes), **config** (all hyperparameters, resolved defaults), **data** version and splits ([[Dataset Documentation and Versioning]]), **environment** (library versions, container image, hardware, CUDA/driver), **seeds** ([[Pseudo-Random Numbers and Reproducibility]]), **metrics** over time (train/validation loss, gradient norms, learning rate; [[Activation and Gradient Monitoring]]), **artifacts** (checkpoints, predictions, plots), system metrics (throughput, memory), run notes and parent/child links.

## Tools and practice
Trackers (MLflow, Weights & Biases, TensorBoard, Neptune, Aim) with queryable run tables; config management (Hydra, YAML with schema); data/model versioning (DVC, model registries); containers/lock files for environments; deterministic scripts and fixed entry points; automated pipelines. Name runs meaningfully, tag by experiment group, log final metrics for comparison, keep a changelog of decisions.

## Reproducibility levels
Bitwise (same hardware, deterministic kernels), statistical (same distribution of results across seeds), conceptual (same conclusion with independent implementation). Report seed variance and compare methods under equal tuning budgets ([[Reproducibility and Seed Variance]], [[Hyperparameter Sensitivity Analysis]]). Many failures to reproduce come from unreported details (data preprocessing, early-stopping criteria, evaluation protocol, test-set tuning; [[Benchmark Design and Test Set Reuse]]).

## Organizational practice
Treat experiment logs as research record; avoid overwriting runs; separate exploration from confirmatory runs (preregister key comparisons); hold out final test evaluation; document negative results; checklists for submissions (e.g. ML reproducibility checklist).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Cannot rerun a past result | Missing config/data/code version | Log everything automatically |
| Results differ across machines | Nondeterminism, library versions | Pin environments, deterministic mode |
| Cherry-picked best run | Selective reporting | Report distribution over seeds |

## Links
Related: [[Training Loop Anatomy]], [[ML Pipelines and Feature Stores]].
