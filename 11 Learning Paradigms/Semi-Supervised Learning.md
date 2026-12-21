---
tags: [paradigms, semi-supervised]
status: complete
---

# Semi-Supervised Learning

## Setting
A small labeled set $\mathcal D_L$ and a large unlabeled set $\mathcal D_U$ from related distributions. Useful when labels are expensive. Gains require assumptions linking $p(x)$ to $p(y\mid x)$: **smoothness/cluster** (points in the same cluster share labels; decision boundaries lie in low-density regions), **manifold** (data on a low-dimensional manifold; [[Manifold Hypothesis]]).

## Methods
- **Pseudo-labeling / self-training:** predict labels on unlabeled data, keep confident ones (threshold $\tau$), train on them (Lee 2013). Risk of **confirmation bias**: errors reinforce themselves; mitigate with thresholds, calibration ([[Calibration]]), curriculum, noise-robust losses.
- **Consistency regularization:** predictions should be invariant to perturbations: $\min\,\mathbb E_{x\in U}\,d\big(f(x),f(\text{aug}(x))\big)$ (Pi-model, Mean Teacher with EMA targets (Tarvainen and Valpola 2017), virtual adversarial training, UDA with strong augmentation) ([[Data Augmentation]], [[Weight Averaging]]).
- **FixMatch** (Sohn et al. 2020): pseudo-label from a weakly augmented view (keep if confidence $>\tau\approx0.95$) and train the strongly augmented view (RandAugment/CutOut) to match it; simple and strong, with matching variants FlexMatch/FreeMatch (adaptive thresholds).
- **Graph-based:** label propagation over a similarity graph ([[Graph Linear Algebra]]); GNN-based.
- **Generative/entropy minimization:** minimize prediction entropy on unlabeled data, VAE-based models ([[Variational Autoencoders]]).
- Modern default: **pretrain with self-supervision, then fine-tune** on labeled data ([[Self-Supervised Learning]]), possibly combined with pseudo-labeling.

## When it helps
Few labels per class, unlabeled data from the same distribution, clustered structure. Can hurt if unlabeled data come from a different distribution or classes (open-set), or the assumptions fail (Oliver et al. 2018: evaluate against a strong supervised baseline with equal tuning and realistic class mismatch).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Accuracy worse than supervised | Confirmation bias, class mismatch | Pseudo-label accuracy; OOD fraction | Higher threshold, filter OOD |
| Class collapse in pseudo-labels | Imbalance | Pseudo-label class histogram | Distribution alignment |
| Sensitive to augmentations | Consistency design | Ablate | Tune strength |

## Links
Related: [[Active Learning]], [[Weak Supervision and Noisy Labels]].
