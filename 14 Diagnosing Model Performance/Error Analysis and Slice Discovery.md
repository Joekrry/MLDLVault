---
tags: [diagnostics, error-analysis]
status: complete
---

# Error Analysis and Slice Discovery

## Manual error analysis
Sample 50–200 errors from validation data, tag each with categories (label noise, ambiguous, rare class, specific condition, annotation error, genuine model failure), and count: the largest category with a fixable cause defines priorities ("ceiling analysis": estimate gain if the category were fixed). Compare with correct predictions and with confident errors. Do this on validation, not test, data.

## Slicing
Compute metrics over **slices**: metadata attributes (device, region, language, length, time), data conditions (lighting, noise), classes, confidence bins, and intersections. Compare slice error to overall error with confidence intervals (small slices are noisy; [[Confidence Intervals for Metrics]]); correct for multiple slices ([[Multiple Testing Corrections]]).

## Automated slice discovery
Find coherent subsets with high error without predefined metadata: decision-tree/rule mining on error indicators (Slice Finder, Chung et al. 2019), clustering in embedding space of errors (Domino, Eyuboglu et al. 2022), error-conditioned subgroup search, and language-based descriptions via vision-language models. Validate discovered slices on held-out data (selection effects) and check they are semantically coherent.

## From slices to action
Collect more data for weak slices; targeted augmentation; reweighting/oversampling; fix labels; add features; change thresholds per group; architecture or loss changes; guardrails/abstention. Track slice metrics as regression tests in CI ([[Subgroup Performance Gaps]], [[Production Degradation]]).

## Pitfalls
Fixing a slice can shift errors elsewhere; slices correlated with spurious cues; aggregate metrics hide minority failures; overfitting to the validation set by iterating on errors ([[Benchmark Design and Test Set Reuse]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Mean metric fine, users unhappy | Slice failure | Slice dashboards |
| Discovered slices don't generalize | Selection noise | Hold-out validation |

## Links
Related: [[Label Noise Diagnosis]], [[Spurious Correlations and Shortcut Learning]].
