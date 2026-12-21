---
tags: [trustworthy-ml, fairness, mitigation]
status: complete
---

# Bias Mitigation

Interventions to reduce unfair disparities ([[Fairness Definitions and Metrics]]), grouped by pipeline stage.

## Pre-processing (change the data)
Reweighing (weight examples so $A$ and $Y$ appear independent; Kamiran and Calders), resampling, relabeling/massaging labels, suppressing or transforming features (disparate impact remover), learning fair representations (encoders that remove information about $A$; adversarial removal), collecting more representative data ([[Data Collection and Sampling Bias]]), counterfactual data augmentation (swap gendered terms in text).

## In-processing (change the learning)
Constrained optimization (minimize loss s.t. fairness constraints such as demographic-parity or equalized-odds gap bounds; reductions approach of Agarwal et al. 2018 turning constrained learning into cost-sensitive classification; [[Constrained Optimization and Duality]]), regularization penalties on dependence between predictions and $A$, **adversarial debiasing** (adversary predicts $A$ from the representation or score; main model minimizes task loss while defeating the adversary; [[Domain Adaptation]] analogy), **group DRO** (minimize worst-group loss; [[Spurious Correlations and Shortcut Learning]]), fairness-aware boosting/trees.

## Post-processing (change the outputs)
Group-specific thresholds to equalize TPR or selection rates (Hardt et al. 2016: optimal derived classifiers achieving equalized odds from scores; [[Confusion Matrix and Thresholding]]), score calibration per group ([[Calibration]]), reject-option classification near the boundary. No retraining needed, but requires access to $A$ at decision time (possibly legally restricted).

## Trade-offs and cautions
Fairness-accuracy trade-offs vary; improving one criterion can worsen others (impossibility); group labels may be unavailable, noisy, or sensitive; mitigation applied to biased labels may bake in measurement bias; **fairness gerrymandering** (satisfy constraints on coarse groups but not intersections); mitigation can reduce performance for all groups ("leveling down"); effects change under distribution shift ([[Dataset Shift Taxonomy]]); technical fixes do not replace governance, stakeholder input, and monitoring ([[Production Degradation]]). For LLMs: debiasing via data curation, instruction tuning, preference optimization, evaluation suites (BBQ, bias probes) ([[Reward Models and Preference Data]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Disparity reappears in production | Shift/feedback loop | Monitor by group | Retrain, audits |
| Overall accuracy collapses | Over-constrained | Pareto frontier | Relax constraints |
| Adversary unstable | GAN-like training | Adversary accuracy | Regularize |

## Links
Related: [[Subgroup Performance Gaps]], [[Causal Machine Learning]].
