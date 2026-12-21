---
tags: [diagnostics, data, pipelines]
status: complete
---

# Train-Test Mismatch

Validation or deployment performance is much worse than expected although training behaves well, and the cause is that the model sees differently processed inputs at evaluation time. This is a pipeline bug, distinct from true distribution shift ([[Distribution Shift Detection]]) and from overfitting ([[Overfitting Playbook]]).

## Detect
- Push a handful of validation examples through the training pipeline and the serving pipeline; compare tensors elementwise. They should match up to floating-point error.
- Compare feature and activation summary statistics (mean, std, min, max, missing rate) between training and evaluation inputs.
- Evaluate the model on training data in eval mode. If error is much higher than the logged training error, the eval path differs ([[Batch Size and BatchNorm Pitfalls]]).

## Common sources
| Source | Example | Fix |
|---|---|---|
| Normalization statistics | Computed on the test set, recomputed per batch, or different constants at serve time | Fit on training data only; store and reuse |
| Augmentation | Random crop or noise left on in eval, or eval resize differs from train resize | Separate train and eval transforms; align resolution |
| Train/eval mode | Dropout or BatchNorm in the wrong mode | Call `eval()`; check running statistics |
| Preprocessing code paths | Different image decoder, tokenizer version, color order (RGB vs BGR), interpolation | Single shared function or library |
| Feature computation | Offline batch features vs online features, time-travel in features | Single feature definition; see [[Production Degradation]] |
| Splitting | Leakage inflates validation, so test looks worse | [[Leakage Detection]] |
| Label handling | Different label mapping or threshold | Version and test the mapping |

## Pitfalls
- A mismatch can be small per example but systematic, and still cost several accuracy points.
- Fix by sharing code and unit-testing equality, not by comparing aggregate metrics alone.

## Links
Related: [[Train-Validation-Test Gap Interpretation]], [[Model Performance Diagnosis Flowchart]].
