---
tags: [paradigms, domain-adaptation, shift]
status: complete
---

# Domain Adaptation

## Setting
Labeled **source** domain $P_S(x,y)$ and unlabeled (or sparsely labeled) **target** domain $P_T(x)$ with shift ([[Dataset Shift Taxonomy]]). Goal: low target error.

## Theory
Ben-David et al.: target error $\le$ source error $+\ d_{\mathcal H\Delta\mathcal H}(P_S,P_T)+\lambda^*$, where the divergence measures how well a classifier can distinguish domains and $\lambda^*$ is the best joint error. So reduce source error while making features **domain-indistinguishable**, provided a good joint hypothesis exists ($\lambda^*$ small). Aligning marginals can hurt if labels shift (class-conditional misalignment).

## Methods
- **Importance weighting** for covariate shift: weight source samples by $\frac{P_T(x)}{P_S(x)}$, estimated with a domain classifier ([[Sampling Methods]]).
- **Discrepancy minimization:** minimize MMD or CORAL (covariance alignment) between source and target features ([[Wasserstein and Optimal Transport]]).
- **Adversarial (DANN**, Ganin et al. 2016): domain classifier on features with a gradient reversal layer, so the feature extractor learns domain-invariant features while predicting labels; related to GANs ([[Generative Adversarial Networks]]). Conditional alignment (CDAN) and class-aware versions.
- **Pseudo-labeling/self-training on target** ([[Semi-Supervised Learning]]); entropy minimization; test-time adaptation (adapt BatchNorm statistics or minimize entropy at test time: TENT).
- **Image-to-image translation** (CycleGAN) to map source to target style.
- **Unsupervised vs semi-supervised** DA: few target labels dramatically help (fine-tune; [[Transfer Learning and Fine-tuning]]).

## Evaluation caveats
Model selection without target labels is hard; reported gains often depend on target-validation hyperparameter tuning (using target labels contradicts the setting); compare with strong baselines (pretraining, source-only with augmentation). Gains are less robust than papers suggest (Gulrajani and Lopez-Paz 2021 for generalization).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Alignment hurts accuracy | Label shift / class mismatch | Class-conditional alignment, partial DA |
| Adversarial training unstable | GAN dynamics | Gradient penalty, schedule |
| No gain over source-only | Small shift or strong features | Stronger pretraining |

## Links
Related: [[Domain Generalization]], [[Distribution Shift Detection]].
