---
tags: [deep-learning, regularization, data]
status: complete
---

# Data Augmentation

## Intuition
Apply label-preserving (or label-adjusting) transformations to training inputs so the model sees more variety and learns invariances it should have.

## Methods
| Method | Operation | Label handling |
|---|---|---|
| Geometric/photometric | Flip, crop, rotate, color jitter | Unchanged |
| Cutout | Mask a random square region (DeVries and Taylor 2017) | Unchanged |
| Mixup | $\tilde x=\lambda x_i+(1-\lambda)x_j$, $\lambda\sim\text{Beta}(\alpha,\alpha)$ (Zhang et al. 2018) | $\tilde y=\lambda y_i+(1-\lambda)y_j$ |
| CutMix | Paste a patch from another image (Yun et al. 2019) | Mix labels by patch area |
| RandAugment | Random ops from a pool with two global magnitudes (Cubuk et al. 2020) | Unchanged |
| SpecAugment | Time and frequency masking and warping of spectrograms (Park et al. 2019) | Unchanged |
| Text/other | Back-translation, token masking, noise | Task-dependent |

## Principles
- Augmentation encodes prior knowledge; it must preserve the label under the domain's real variations (a flipped digit "6" is not a "6"; flipping X-rays may break anatomical meaning).
- Apply only to training data; test-time augmentation, if used, averages predictions over augmented views.
- Stronger augmentation increases effective data and reduces variance, but too much shifts the training distribution away from test ([[Underfitting Playbook]]).
- Mixup-type methods produce soft labels and tend to improve calibration but can reduce confidence too much ([[Calibration]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Train accuracy low, val higher | Augmentation hard in train only | Evaluate train data without augmentation | Expected; reduce strength if underfitting |
| Label noise from transforms | Non-label-preserving ops | View augmented samples | Remove op |
| Eval mismatch | Different resize/crop in eval | [[Train-Test Mismatch]] | Align pipelines |
| Randomness hurts reproducibility | Unseeded workers | Seeds in loaders | [[Reproducibility and Seed Variance]] |

## Pitfalls
Augment after splitting; augmented copies of the same image must not cross splits ([[Leakage Detection]]). Always visualize a batch of augmented examples.

## References
- Zhang et al. (2018). mixup: Beyond Empirical Risk Minimization. ICLR.
- Yun et al. (2019). CutMix. ICCV.
- Cubuk et al. (2020). RandAugment. CVPR Workshops.
- Park et al. (2019). SpecAugment. Interspeech.

## Links
Related: [[Dropout and Variants]], [[Overfitting Playbook]].
