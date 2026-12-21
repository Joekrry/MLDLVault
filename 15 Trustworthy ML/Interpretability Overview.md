---
tags: [trustworthy-ml, interpretability]
status: complete
---

# Interpretability Overview

## Goals
Understanding **what a model does and why**, to debug failures, detect shortcuts, satisfy regulation, build trust, and support scientific insight. Distinguish **interpretability** (the model's structure is understandable) from **explainability** (post-hoc explanations of an opaque model). Needs depend on audience (developer, domain expert, affected person) and decision stakes.

## Taxonomy
| Axis | Options |
|---|---|
| **Intrinsic vs post-hoc** | Intrinsic: linear/sparse models, short trees, GAMs ([[Splines and GAMs]]), rule lists, concept-bottleneck models. Post-hoc: explain a trained black box |
| **Global vs local** | Global: overall behavior (feature importance, partial dependence). Local: a single prediction (LIME, SHAP) |
| **Model-agnostic vs specific** | Agnostic: permutation importance, LIME, SHAP; specific: TreeSHAP, Grad-CAM, circuits |
| **Output type** | Feature attributions, examples/prototypes, counterfactuals, concepts, natural-language rationales, mechanisms |

## Quality criteria
- **Faithfulness (fidelity):** does the explanation reflect what the model actually computes? Test with deletion/insertion curves, ablations, and sanity checks (randomizing weights should change attributions; Adebayo et al. 2018 found some saliency methods insensitive to model parameters).
- **Stability/robustness:** similar inputs should give similar explanations (LIME, gradients can be unstable).
- **Plausibility ≠ faithfulness:** explanations that look reasonable to humans may not be correct; confirmation bias.
- Human-grounded evaluation (does the explanation help users predict the model or catch errors?), functionally-grounded proxies (Doshi-Velez and Kim 2017).

## Cautions
Rudin (2019) argues to prefer inherently interpretable models for high-stakes decisions rather than explaining black boxes; explanation methods can be fooled (adversarial manipulation of LIME/SHAP, Slack et al. 2020); attributions describe correlation inside the model, not causation in the world ([[Causal Inference Basics]]); explanations can create false confidence.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Different methods disagree | Different definitions/baselines | Compare faithfulness metrics, report assumptions |
| Explanations unchanged under randomization | Method insensitive | Sanity checks |
| Users over-trust explanations | Plausibility bias | Human studies, uncertainty |

## Links
Related: [[Feature Importance and Permutation Importance]], [[Mechanistic Interpretability]], [[Representation Probing]].
