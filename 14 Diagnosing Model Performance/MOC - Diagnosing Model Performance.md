---
tags: [moc]
---

# Diagnosing Model Performance

Systematic diagnosis: bias-variance, learning curves, optimization failures, data problems, architecture-specific failure modes.

Progress: 54 of 54 notes written. `[x]` = written, `[ ]` = planned.

Back to [[Home]] | [[Master Plan]]

## Core Framework

- [x] [[Model Performance Diagnosis Flowchart]] - master decision tree from symptom to cause to fix
- [x] [[Establishing Baselines and Bayes Error Estimates]] - human-level, simple models, noise floor
- [x] [[Bias-Variance Diagnosis in Practice]] - measuring avoidable bias and variance
- [x] [[Learning Curves]] - size and epoch curves, interpretation patterns, extrapolation
- [x] [[Validation Curves]] - sweeping capacity and regularization
- [x] [[Train-Validation-Test Gap Interpretation]] - what each gap means
- [x] [[Underfitting Playbook]] - ordered remedies
- [x] [[Overfitting Playbook]] - ordered remedies
- [x] [[Training Debugging Playbook]] - step-by-step procedure, expected values, symptom table

## Optimization Failures

- [x] [[Loss Not Decreasing]] - causes and checks
- [x] [[NaN and Inf Losses]] - locating the first bad step
- [x] [[Loss Spikes and Instability]] - Adam beta2, warmup, clipping, data outliers
- [x] [[Gradient Pathology Diagnosis]] - per-layer gradient norm profiling
- [x] [[Dead ReLUs and Saturated Units]] - detection, remedies
- [x] [[Learning Rate Diagnosis]] - too high, too low, schedule problems
- [x] [[Batch Size and BatchNorm Pitfalls]] - train-eval discrepancy, small batch statistics
- [x] [[Initialization Diagnosis]] - initial loss, activation statistics
- [x] [[Gradient Checking]] - finite differences, thresholds
- [x] [[Activation and Gradient Monitoring]] - what to log and healthy ranges
- [x] [[Update-to-Weight Ratio]] - heuristic and interpretation
- [x] [[Plateaus and Slow Convergence]] - saddles, ill-conditioning, LR schedule
- [x] [[Mixed Precision Failures]] - overflow, underflow, loss scaling

## Data-Related Problems

- [x] [[Train-Test Mismatch]] - preprocessing and pipeline discrepancies
- [x] [[Leakage Detection]] - suspiciously good results, feature audits
- [x] [[Label Noise Diagnosis]] - confident learning, loss-based detection
- [x] [[Distribution Shift Detection]] - adversarial validation, PSI, KS tests
- [x] [[Error Analysis and Slice Discovery]] - manual and automated slicing
- [x] [[Subgroup Performance Gaps]] - stratified metrics
- [x] [[Duplicate and Near-Duplicate Detection]] - train-test contamination
- [x] [[Class Imbalance Failure Modes]] - majority collapse, threshold issues
- [x] [[Spurious Correlations and Shortcut Learning]] - detection and mitigation

## Model Behavior

- [x] [[Calibration Failures]] - over- and under-confidence diagnosis
- [x] [[Overconfidence and OOD Behavior]] - detection
- [x] [[Ablation Studies]] - design, controls, pitfalls
- [x] [[Sanity Checks for Models]] - random-label test, shuffled input, input-only baseline
- [x] [[Capacity Probing]] - fit random labels, scaling width and depth
- [x] [[Representation Probing]] - linear probes and their limits
- [x] [[Reproducibility and Seed Variance]] - variance across seeds, significance
- [x] [[Hyperparameter Sensitivity Analysis]] - importance, interactions
- [x] [[When Metrics Disagree]] - resolving conflicting signals

## Architecture-Specific Failure Modes

- [x] [[CNN Failure Modes]] - texture bias, border effects, aliasing
- [x] [[RNN Failure Modes]] - gradient problems, exposure bias
- [x] [[Transformer Failure Modes]] - rank and entropy collapse, loss spikes, long-context degradation
- [x] [[GAN Training Failures]] - mode collapse, discriminator dominance, diagnostics
- [x] [[VAE Failure Modes]] - posterior collapse, blurry samples
- [x] [[Diffusion Model Failure Modes]] - schedule mismatch, guidance artifacts
- [x] [[RL Failure Modes and Debugging]] - reward bugs, instability, seed variance
- [x] [[GNN Failure Modes]] - over-smoothing, leakage in splits
- [x] [[Tree Ensemble Failure Modes]] - boosting overfit, extrapolation, categorical leakage
- [x] [[SVM and Kernel Failure Modes]] - scaling, kernel width, C
- [x] [[Clustering Failure Modes]] - scale sensitivity, shape assumptions
- [x] [[Time Series Forecasting Failure Modes]] - lookahead, nonstationarity
- [x] [[LLM Fine-tuning Failure Modes]] - forgetting, format collapse, overfitting small data
- [x] [[Production Degradation]] - drift, feedback loops, training-serving skew
