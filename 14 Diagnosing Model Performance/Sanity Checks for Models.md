---
tags: [diagnostics, testing, sanity]
status: complete
---

# Sanity Checks for Models

Cheap tests that catch bugs and leakage before trusting results.

| Check | Procedure | Expectation | If violated |
|---|---|---|---|
| **Overfit a tiny subset** | Train on 1 batch/10–100 examples without regularization | Near-zero training loss | Bug in model/loss/labels/optimizer ([[Training Debugging Playbook]]) |
| **Initial loss** | Compare to chance value | $\ln C$ etc. | Output scale/labels ([[Initialization Diagnosis]]) |
| **Random-label test** | Shuffle labels, train | Training can fit (given capacity) but validation stays at chance (Zhang et al. 2017) | Validation above chance means leakage ([[Leakage Detection]]) |
| **Shuffled/permuted inputs** | Shuffle features or tokens, or break correspondence between inputs and labels | Performance collapses to chance | If not, labels leak through other channels |
| **Input-only baselines** | Train on partial input (hypothesis-only NLI, background-only images, ID/timestamp-only) | Should be weak | If strong: shortcuts ([[Spurious Correlations and Shortcut Learning]]) |
| **Constant/majority baseline and simple model** | Compare to prior, linear/GBDT | Model should beat them | Else no signal or bug ([[Baselines and Human-Level Performance]]) |
| **Determinism and seeds** | Rerun with same seed | Same results | Nondeterminism ([[Reproducibility and Seed Variance]]) |
| **Invariance/equivariance tests** | Apply transformations the model should be invariant to | Stable outputs | Pipeline bug or fragility |
| **Batch independence** | Output of one example unchanged by batch composition in eval mode | Identical | BatchNorm/mode bug ([[Batch Size and BatchNorm Pitfalls]]) |
| **Eval on training data in eval mode** | Compare to logged train metric | Close | Train/eval mismatch ([[Train-Test Mismatch]]) |
| **Gradient check** | Finite differences on small model | Match | Backward bug ([[Gradient Checking]]) |
| **Data visualization** | View decoded samples with labels after all transforms | Correct pairing | Label/preprocessing bug |
| **Parameter update test** | Check parameters change each step and gradients non-zero | Yes | Frozen/detached ([[Computational Graphs and Autodiff in Practice]]) |
| **Shape/range assertions** | Unit tests on tensor shapes, dtype, value ranges | Hold | [[Tensor Shapes and Broadcasting Pitfalls]] |

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Random-label validation above chance | Duplicates/leakage | Audit splits |
| Fits shuffled labels slowly but to zero | Normal (memorization) | Expected |

## Links
Related: [[Capacity Probing]], [[Model Performance Diagnosis Flowchart]].
