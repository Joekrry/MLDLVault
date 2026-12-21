---
tags: [trustworthy-ml, fairness, metrics]
status: complete
---

# Fairness Definitions and Metrics

Setup: features $X$, sensitive attribute $A$ (e.g. gender, race), label $Y$, prediction $\hat Y$ (or score $R$). Measurement of gaps in practice: [[Subgroup Performance Gaps]].

## Group fairness criteria
| Criterion | Condition | Intuition |
|---|---|---|
| **Demographic (statistical) parity** | $\hat Y\perp A$: $P(\hat Y=1\mid A=a)$ equal | Equal selection rates (4/5 rule in US employment practice: ratio $\ge0.8$) |
| **Equalized odds** | $\hat Y\perp A\mid Y$: equal TPR **and** FPR | Equal error rates across groups |
| **Equal opportunity** | Equal TPR (for $Y=1$) | Qualified individuals treated equally |
| **Predictive parity** | Equal PPV: $P(Y=1\mid\hat Y=1,A)$ | Positive predictions mean the same across groups |
| **Calibration within groups / sufficiency** | $Y\perp A\mid R$ | Scores mean the same probability for all groups ([[Calibration]]) |
| **Counterfactual fairness** | Prediction unchanged under intervention on $A$ in a causal model (Kusner et al. 2017) | Requires causal assumptions ([[Causal Inference Basics]]) |
| **Individual fairness** | Similar individuals receive similar predictions (Lipschitz condition; Dwork et al. 2012) | Needs a task-specific similarity metric |

## Impossibility results
Kleinberg et al. (2017) and Chouldechova (2017): when base rates differ across groups ($P(Y=1\mid A)$ not equal), a non-perfect classifier **cannot** simultaneously satisfy calibration/predictive parity and equal FPR/FNR (equalized odds). In terms of independence: independence, separation and sufficiency are mutually exclusive in general (Barocas et al.). Hence fairness requires choosing criteria according to context, harm and legal framework; "fair" is not a single metric.

## Choosing and measuring
Which error is costlier (false positives in criminal risk assessment vs false negatives in medical screening)? Are decisions assistive or punitive? Consider legal constraints (disparate treatment vs disparate impact). Report group-wise confusion matrices with confidence intervals; handle intersectional groups; label bias may make "ground truth" itself unfair ([[Data Collection and Sampling Bias]], [[Label Noise and Annotation Quality]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Satisfy one metric, violate another | Impossibility | Compute several criteria | Document the choice |
| Measured disparity noise | Small groups | Intervals | More data, pooled estimates |
| Proxy features reintroduce bias | "Fairness through unawareness" fails | Proxy analysis | Audit correlations |

## Links
Related: [[Bias Mitigation]], [[Trustworthy ML]].
