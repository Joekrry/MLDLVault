---
tags: [trustworthy-ml, interpretability, local-explanations]
status: complete
---

# LIME

## Method
Local Interpretable Model-agnostic Explanations (Ribeiro et al. 2016). To explain a prediction $f(x)$: (1) **perturb** around $x$ (tabular: sample features from training distribution; text: remove words; images: switch superpixels on/off), (2) query $f$ on perturbed samples $z$, (3) weight samples by proximity $\pi_x(z)=\exp(-D(x,z)^2/\sigma^2)$, (4) fit an interpretable **surrogate** $g$ (sparse linear model, often via lasso or ridge) minimizing $\sum_z\pi_x(z)(f(z)-g(z'))^2+\Omega(g)$ ([[Lasso and Sparsity]], [[Ridge Regression]]). Coefficients of $g$ are the explanation: local feature contributions.

## Properties
Model-agnostic; intuitive output; works across modalities. Local fidelity only: the surrogate approximates $f$ near $x$, not globally.

## Weaknesses
- **Instability:** results depend on random sampling and kernel width $\sigma$ (the neighborhood definition is arbitrary); repeated runs can differ, and neighboring points can get different explanations (Alvarez-Melis and Jaakkola 2018).
- **Off-manifold perturbations:** perturbed samples may be unrealistic (word removal creating nonsense, correlated tabular features sampled independently) where the model behaves unrepresentatively ([[Feature Importance and Permutation Importance]]).
- **Manipulable:** classifiers can detect LIME's perturbation distribution and behave innocuously on it while being biased on real data (Slack et al. 2020).
- No guarantees about fidelity beyond reported $R^2$ of the surrogate; interpretable representation choice (superpixels) shapes the result.
- Compare with SHAP, which has axiomatic properties ([[SHAP and Shapley Values]]).

## Practice
Report surrogate fit, repeat with seeds, tune kernel width, check explanation stability; combine with global checks; avoid presenting as causal ([[Interpretability Overview]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Different explanation each run | Sampling randomness | Repeat runs | More samples, fix seed |
| Explanation contradicts model behavior | Poor local fit | Surrogate $R^2$ | Adjust kernel, features |
| Unrealistic perturbations | Independent sampling | Inspect samples | Conditional/realistic perturbations |

## Links
Related: [[Gradient-Based Attribution]], [[Concept-Based Explanations]].
