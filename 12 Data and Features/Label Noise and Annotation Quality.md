---
tags: [data, labels, annotation]
status: complete
---

# Label Noise and Annotation Quality

Detection and mitigation procedures are in [[Label Noise Diagnosis]]; this note covers measurement and annotation design.

## Inter-annotator agreement
- **Percent agreement** is inflated by chance agreement.
- **Cohen's kappa** (two raters): $\kappa=\frac{p_o-p_e}{1-p_e}$, with $p_e$ the agreement expected by chance from marginal label frequencies; $\kappa\approx0.6$–0.8 substantial, $>0.8$ near-perfect (conventional, context dependent). **Fleiss' kappa** for multiple raters; **Krippendorff's alpha** handles missing ratings and different scales.
- Low agreement signals ambiguous guidelines, hard items or subjective tasks; **disagreement is information** (distribution over labels, soft labels, subjective NLP such as toxicity).
- Agreement bounds model accuracy: the ceiling ($\approx$ human-level; [[Baselines and Human-Level Performance]], [[Establishing Baselines and Bayes Error Estimates]]).

## Noise models
Symmetric (uniform flips), class-conditional (transition matrix $T_{ij}=P(\tilde y=j\mid y=i)$), instance-dependent. Estimating $T$ from anchor points or model predictions enables loss correction (forward/backward correction) ([[Surrogate Losses and Calibration]]). Annotator-specific confusion models (Dawid-Skene) aggregate multiple labels by EM, weighting reliable annotators ([[Expectation Maximization]]).

## Improving quality
Clear, tested guidelines with examples and edge cases; pilot rounds and adjudication; qualification tests and gold questions; multiple annotators per item with aggregation (majority vote, Dawid-Skene), more labels on uncertain items; interface design; auditing a sample; consensus review for test sets; track annotator drift; model-assisted labeling with human verification (watch automation bias); document protocol ([[Dataset Documentation and Versioning]]).

## Cost-quality trade-off
Noisy labels in training can be tolerated at moderate rates with large data and robust training, but noise in **test** labels corrupts evaluation and rankings (Northcutt et al. 2021, [[Benchmark Design and Test Set Reuse]]): invest in clean validation/test sets.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Low $\kappa$ | Ambiguous task/guidelines | Revise guidelines, soft labels |
| Systematic annotator bias | Demographic/cultural effects | Diverse annotators, audits |
| Model ceiling below expectations | Noise floor | Estimate noise rate |

## Links
Related: [[Spurious Correlations and Shortcut Learning]], [[Reward Models and Preference Data]].
