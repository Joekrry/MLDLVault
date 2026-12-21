---
tags: [diagnostics, shortcuts, robustness]
status: complete
---

# Spurious Correlations and Shortcut Learning

## Phenomenon
Models exploit features that correlate with labels in the training data but are not causally or semantically related to the task, failing when the correlation breaks (Geirhos et al. 2020, "Shortcut learning"). Examples: background (water for waterbirds), hospital markers or scanner artifacts in medical images, watermarks, texture instead of shape, lexical overlap and negation words in NLI (hypothesis-only baselines succeed), annotation artifacts, position/length cues, demographic proxies.

## Why
Gradient-based training learns the simplest predictive features first ("simplicity bias"; Shah et al. 2020; [[Implicit Regularization]]); ERM minimizes average loss, which rewards any predictive cue; confounding in data collection ([[Causal Inference Basics]]).

## Detection
- **Group/slice evaluation** where the spurious cue and label disagree (e.g. waterbirds on land): large worst-group gap ([[Subgroup Performance Gaps]], [[Error Analysis and Slice Discovery]]).
- **Counterfactual/ablation tests:** mask or randomize the suspected cue, swap backgrounds, shuffle words; see whether predictions change ([[Sanity Checks for Models]]).
- **Attribution/saliency** maps highlighting irrelevant regions (with caution: saliency is not a faithful explanation).
- **Input-only/partial-input baselines** (hypothesis-only, background-only); simple models achieving surprisingly high accuracy.
- Compare in-distribution vs out-of-distribution accuracy; train on shuffled labels vs features.

## Mitigation
Collect balanced or counterfactual data; data augmentation breaking the cue (background mixing, cut-paste); **group DRO** (worst-group loss, Sagawa et al. 2020); reweighting minority groups (JTT: upweight training errors, Liu et al. 2021); invariant risk minimization (limited success in practice); last-layer retraining on a small group-balanced set (DFR, Kirichenko et al. 2023) ; remove or neutralize the cue; stronger pretraining; early stopping of ERM models used as bias detectors.

## Pitfalls
Group labels may be unknown; some cues are partly causal; mitigations can hurt average accuracy; ERM-learned shortcuts in pretrained features are hard to remove.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Strong in-distribution, weak OOD | Shortcut | Counterfactual data, group methods |
| Saliency on background | Context cue | Cue ablation tests |
| Worst-group accuracy collapse | Minority group conflict | DRO, reweighting |

## Links
Related: [[Distribution Shift Detection]], [[Train-Test Mismatch]].
