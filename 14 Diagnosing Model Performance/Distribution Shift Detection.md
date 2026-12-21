---
tags: [diagnostics, data, shift]
status: complete
---

# Distribution Shift Detection

## Types
- **Covariate shift:** $p(x)$ changes, $p(y\mid x)$ same.
- **Label (prior) shift:** $p(y)$ changes, $p(x\mid y)$ same.
- **Concept drift:** $p(y\mid x)$ changes.
- Also temporal drift, selection bias, subpopulation shift, new classes (open-set).

## Detection methods
| Method | Idea |
|---|---|
| **Univariate tests** | Two-sample KS test (continuous), $\chi^2$ (categorical), compare means/quantiles; correct for multiple testing ([[Multiple Testing Corrections]]) |
| **Population Stability Index (PSI)** | $\sum_b(p_b-q_b)\ln\frac{p_b}{q_b}$ over bins (a symmetrized KL; [[KL Divergence]]); rule of thumb from credit-scorecard practice: <0.1 stable, 0.1–0.25 moderate, >0.25 large shift; a convention without formal statistical basis that ignores sample size and number of bins, so use it to trigger investigation, not as proof |
| **Distance/divergence measures** | MMD, Wasserstein, JS divergence on features or embeddings ([[Wasserstein and Optimal Transport]], [[f-Divergences and Jensen-Shannon]]) |
| **Adversarial validation** | Train a classifier to distinguish training from test/production samples; AUC $\approx0.5$ means similar, high AUC means shift; feature importances show which features differ ([[ROC and AUC]]) |
| **Model-output monitoring** | Shifts in prediction distribution, confidence, uncertainty ([[Overconfidence and OOD Behavior]]) |
| **Performance monitoring** | Direct accuracy when labels arrive; label-free estimates via confidence-based or importance-weighted estimates |
| **Embedding-space drift** | Monitor distances/density in a pretrained feature space for images/text |

## Responses
Retrain on recent data; importance weighting with density ratios $w(x)=p_{test}(x)/p_{train}(x)$ estimated by a domain classifier (covariate shift); prior correction for label shift (e.g. black-box shift estimation using the confusion matrix); domain adaptation or augmentation; robust training; abstention on OOD inputs; monitoring and alerting ([[Production Degradation]]).

## Pitfalls
Statistical tests flag tiny but irrelevant shifts at large $n$; many univariate tests give false alarms; shift in features irrelevant to the model is harmless; absence of detected covariate shift does not rule out concept drift; thresholds should relate to performance impact.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Val good, test/production bad | Shift | Adversarial validation AUC | Reweight/retrain |
| Many alarms, no impact | Over-sensitive tests | Link to performance | Impact-based thresholds |
| Silent degradation | Concept drift | Delayed label eval | Periodic relabeling |

## Links
Related: [[Train-Test Mismatch]], [[Leakage Detection]].
