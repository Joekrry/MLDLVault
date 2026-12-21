---
tags: [paradigms, self-supervised, non-contrastive]
status: complete
---

# Non-Contrastive Self-Supervised Methods

Learn invariance between augmented views **without negative pairs**. The challenge is avoiding **collapse** (a constant embedding trivially minimizes the invariance loss).

## Methods
| Method | Mechanism | Collapse avoidance |
|---|---|---|
| **BYOL** (Grill et al. 2020) | Online network with predictor $q_\theta$ regresses the target network's projection of another view; target = EMA of online | Predictor asymmetry, EMA target, stop-gradient |
| **SimSiam** (Chen and He 2021) | Siamese network with predictor and stop-gradient; no momentum encoder | Stop-gradient (interpreted as alternating optimization, EM-like) |
| **DINO** (Caron et al. 2021) | Student matches teacher's softmax output over prototypes across multi-crop views; teacher is EMA | Centering (prevents one dimension dominating) + sharpening (prevents uniform collapse) |
| **Barlow Twins** (Zbontar et al. 2021) | Make the cross-correlation matrix of the two views' embeddings close to the identity | Redundancy reduction: decorrelates dimensions |
| **VICReg** (Bardes et al. 2022) | Loss = invariance (MSE) + **variance** (keep per-dimension std above a margin) + **covariance** (decorrelate dimensions) | Explicit regularizers |
| **iBOT/DINOv2** | Add masked-image modeling on tokens | Combined objectives |

## Understanding
Why predictor/stop-gradient prevent collapse is only partially explained: analyses of linear models show the predictor aligned with the covariance eigenspace and implicit regularization of dynamics (Tian et al. 2021); dimensional collapse (embeddings occupy a low-dimensional subspace) can occur even without complete collapse (Jing et al. 2022). Equivalences with contrastive methods exist (e.g. decorrelation relates to spectral embedding approaches; [[Contrastive Learning]]).

## Practice
Strong augmentations remain essential; EMA momentum schedules, batch norm placement matter (BN can leak information across the batch); large models and data (DINOv2) produce strong general-purpose features ([[Vision Transformers]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Constant output | Collapse | Embedding std across batch | Stop-gradient/EMA, regularizers |
| Low-rank embeddings | Dimensional collapse | Singular values | VICReg-style covariance penalty |
| Unstable training | EMA/LR mismatch | Loss curve | Tune momentum, LR |

## Links
Related: [[Self-Supervised Learning]], [[Siamese and Prototypical Networks]].
