---
tags: [diagnostics, fairness, evaluation]
status: complete
---

# Subgroup Performance Gaps

## Measuring
Compute metrics stratified by group $g$ (demographic, geography, device, language, class): accuracy, TPR/FPR, precision, calibration, error rate, with confidence intervals ([[Classification Metrics]], [[Confidence Intervals for Metrics]]). Gaps: $\max_g-\min_g$ metric, ratios, worst-group accuracy. Intersectional groups (e.g. gender × skin tone) reveal larger disparities hidden by marginal groups (Buolamwini and Gebru 2018) but have small samples.

## Fairness criteria (observational)
Demographic parity ($P(\hat Y=1\mid G)$ equal), equalized odds (TPR and FPR equal across groups), equal opportunity (TPR equal), predictive parity/calibration within groups. These cannot all hold simultaneously when base rates differ (Kleinberg et al. 2017; Chouldechova 2017), so choose by context and harms ([[Trustworthy ML]]).

## Causes of gaps
Under-representation or lower data quality for a group; label bias; feature distribution differences (proxies); distribution shift; model capacity allocation; spurious correlations ([[Spurious Correlations and Shortcut Learning]]); threshold shared across groups with different score distributions ([[Confusion Matrix and Thresholding]]).

## Mitigation
More/better data for weak groups; reweighting or group-DRO (minimize worst-group loss; Sagawa et al. 2020; needs strong regularization to avoid memorizing small groups); per-group thresholds or post-processing; calibration per group ([[Calibration]]); fairness-constrained learning; evaluation on balanced test sets. Group labels may be unavailable or sensitive; consider legal constraints.

## Pitfalls
Small groups give noisy gaps; fairness metrics depend on label quality; "fairness through unawareness" fails with proxies; improving worst-group performance may lower average accuracy (or sometimes not); gaps may reflect real base-rate differences versus measurement bias.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Large group gap | Data/label disparity | Stratified error analysis | Targeted data, group-DRO |
| Gap hidden in aggregate | Averaging | Intersectional slices | Report worst-group |
| Mitigation overfits small group | Small $n$ | Group train vs val | Regularize, more data |

## Links
Related: [[Error Analysis and Slice Discovery]], [[Class Imbalance Failure Modes]].
