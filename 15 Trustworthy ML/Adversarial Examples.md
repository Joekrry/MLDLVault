---
tags: [trustworthy-ml, robustness, adversarial]
status: complete
---

# Adversarial Examples

## Definition
Inputs $x'=x+\delta$ with small perturbation $\lVert\delta\rVert_p\le\epsilon$ (imperceptible for images; $\ell_\infty$ commonly 8/255) that cause misclassification (Szegedy et al. 2014; Goodfellow et al. 2015). Existence in standard-trained deep networks is ubiquitous.

## Attacks (white-box)
- **FGSM:** $x'=x+\epsilon\operatorname{sign}(\nabla_x\mathcal L(f(x),y))$: one step along the gradient sign, the linearization of loss maximization under $\ell_\infty$ ([[Norms and Inner Products]]).
- **PGD** (Madry et al. 2018): iterate gradient ascent steps with projection onto the $\epsilon$-ball and random start ([[Projected and Constrained Gradient Methods]]); considered the standard first-order attack.
- **C&W:** optimization-based minimal-perturbation attack; DeepFool; AutoAttack (ensemble of parameter-free attacks, the benchmark standard).
- **Targeted vs untargeted; $\ell_0,\ell_1,\ell_2,\ell_\infty$ threat models; physical attacks** (patches, stickers, 3D objects), spatial/semantic perturbations.

## Black-box and transfer
Adversarial examples **transfer** across models with similar training data (Papernot et al.), enabling attacks via surrogate models; query-based attacks estimate gradients (zeroth-order, [[Zeroth-Order and Evolutionary Optimization]]) or search decision boundaries. In NLP: word substitutions, character edits; jailbreaks and prompt injection against LLMs ([[Tool Use and Agents]]).

## Why they exist
High-dimensional linearity (Goodfellow): many small coordinated changes add up ($\epsilon\lVert w\rVert_1$); reliance on **non-robust features** that are predictive but brittle (Ilyas et al. 2019); proximity of data to decision boundaries in high dimension ([[Curse of Dimensionality]]); lack of robustness is also data-limited (Schmidt et al. 2018).

## Evaluation pitfalls
**Gradient masking** (obfuscated gradients; Athalye et al. 2018) gives false robustness: defenses must be evaluated with adaptive attacks; report attack strength and threat model; use AutoAttack. Defense: [[Adversarial Training and Certified Robustness]].

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Robust accuracy collapses | Standard training | PGD test | Adversarial training |
| Defense looks strong vs FGSM only | Gradient masking | Adaptive attacks | Proper evaluation |
| Robustness doesn't transfer to other norms | Threat-model specificity | Multi-norm eval | Multi-norm training |

## Links
Related: [[Out-of-Distribution Detection]], [[Data Poisoning and Backdoors]].
