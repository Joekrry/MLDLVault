---
tags: [trustworthy-ml, interpretability, saliency]
status: complete
---

# Gradient-Based Attribution

Explain a differentiable model's output by the gradient of the output with respect to the input or intermediate activations ([[Matrix Calculus]], [[Automatic Differentiation]]).

## Methods
| Method | Definition | Notes |
|---|---|---|
| **Vanilla saliency** | $\lvert\partial f_c/\partial x\rvert$ (Simonyan et al. 2014) | Local sensitivity; noisy; saturates |
| **Gradient × input** | $x\odot\nabla_xf$ | Linear-model-like attribution |
| **SmoothGrad** | Average gradients over noisy copies of $x$ | Reduces visual noise |
| **Integrated Gradients** (Sundararajan et al. 2017) | $\text{IG}_i=(x_i-x_i')\int_0^1\frac{\partial f(x'+\alpha(x-x'))}{\partial x_i}d\alpha$ along a path from baseline $x'$ | Satisfies **completeness** ($\sum_i\text{IG}_i=f(x)-f(x')$) and sensitivity; approximate the integral with 20–300 steps; baseline choice (black image, zeros, blur, noise) matters |
| **DeepLIFT / LRP** | Backward propagation of contributions with rules | Compare to reference activations |
| **Grad-CAM** (Selvaraju et al. 2017) | Weight last-conv feature maps by globally pooled gradients, ReLU: $L=\text{ReLU}\big(\sum_k\alpha_kA^k\big)$, $\alpha_k=\frac1Z\sum_{ij}\partial y^c/\partial A^k_{ij}$ | Coarse class-discriminative heatmap; Grad-CAM++, ScoreCAM |
| **Attention rollout / transformer attribution** | Combine attention and gradients | See [[Attention as Explanation Debate]] |

## Caveats
- **Saturation:** gradients vanish where the function is flat even for important features (IG addresses via path integral).
- **Sanity checks** (Adebayo et al. 2018): some methods (e.g. guided backprop) produce nearly identical maps with randomized weights, acting as edge detectors; test by randomizing parameters/labels.
- **Faithfulness evaluation:** deletion/insertion curves, ROAR (retraining after removing features); baseline dependence; adversarial fragility (small perturbations alter attributions without changing predictions; Ghorbani et al. 2019).
- Heatmaps are plausible but not necessarily causal ([[Interpretability Overview]], [[Spurious Correlations and Shortcut Learning]] for shortcut detection use).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Noisy maps | Gradient noise | Visual | SmoothGrad, IG |
| Map unaffected by weight randomization | Method independent of model | Sanity test | Use passing methods |
| Different baselines, different results | Baseline sensitivity | Multiple baselines | Average, justify |

## Links
Related: [[SHAP and Shapley Values]], [[Convolution Operation]].
