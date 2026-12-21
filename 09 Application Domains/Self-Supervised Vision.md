---
tags: [vision, self-supervised, representation]
status: complete
---

# Self-Supervised Vision

Learn visual representations from unlabeled images by solving a pretext task, then reuse features (linear probe, fine-tune).

## Contrastive instance discrimination
**SimCLR** (Chen et al. 2020): two augmented views of an image are positives, other images in the batch negatives; NT-Xent/InfoNCE loss $-\ln\frac{\exp(s(z_i,z_j)/\tau)}{\sum_{k\ne i}\exp(s(z_i,z_k)/\tau)}$ with a projection head ([[Ranking and Metric Learning Losses]]). Requires large batches and strong augmentation (random-resized crop + color jitter are critical). **MoCo** (He et al. 2020): momentum-encoder queue of negatives decouples batch size from the number of negatives.

## Non-contrastive (no negatives)
**BYOL** (Grill et al. 2020): predict the target network's embedding of another view, with an EMA target and predictor; **SimSiam**: stop-gradient suffices; **DINO** (Caron et al. 2021): self-distillation with a centered and sharpened teacher over a multi-crop scheme, yields strong ViT features with emergent segmentation in attention maps; DINOv2 scales with curated data. Collapse avoidance via asymmetry (predictor, stop-gradient, EMA), centering/sharpening, or **VICReg/Barlow Twins** (variance/covariance regularization) ([[Siamese and Prototypical Networks]]).

## Masked image modeling
**MAE** (He et al. 2022): mask 75% of patches, encode visible patches only with a ViT, reconstruct masked pixels with a light decoder: efficient and scalable ([[Vision Transformers]], [[Autoencoders]]); BEiT predicts discrete visual tokens. Good for fine-tuning; weaker linear-probe accuracy than contrastive methods.

## Evaluation
Linear probe or kNN accuracy on ImageNet, fine-tuning, transfer to detection/segmentation, few-shot ([[Representation Probing]]). Augmentation choice encodes invariances (shaping what features are learned); results sensitive to recipe.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Representation collapse | No negatives/regularizer | Embedding variance/rank | Predictor, centering, VICReg |
| Poor linear probe, good fine-tune | MIM-style features | Probe vs finetune | Expected; use fine-tuning |
| Features ignore needed invariance/info | Augmentation mismatch | Downstream test | Adjust augmentations |

## Links
Related: [[CLIP and Vision-Language Models]], [[Embeddings and Representations]].
