---
tags: [paradigms, self-supervised, representation]
status: complete
---

# Self-Supervised Learning

## Idea
Create supervision from the data itself via a **pretext task** that requires understanding structure, then reuse the learned representation for downstream tasks with few labels. Labels are free, so models scale to huge unlabeled corpora.

## Families
| Family | Pretext task | Examples |
|---|---|---|
| **Predictive/generative** | Predict part of the input from the rest | Next-token and masked LM ([[Language Modeling]], [[Masked Language Modeling and BERT]]); masked image modeling (MAE); autoencoders ([[Autoencoders]]); autoregressive pixels/audio |
| **Contrastive** | Pull together different views of the same sample, push apart others | SimCLR, MoCo, CPC, CLIP ([[Contrastive Learning]]) |
| **Non-contrastive** | Predict one view's embedding from another without negatives | BYOL, SimSiam, DINO, VICReg ([[Non-Contrastive Self-Supervised Methods]]) |
| **Classical pretext tasks** | Rotation prediction, jigsaw, colorization, relative patch position | Early vision SSL; weaker than modern methods |
| **Multimodal alignment** | Match paired modalities | CLIP ([[CLIP and Vision-Language Models]]) |

## Why representations transfer
Solving the pretext task requires modeling semantics and structure; invariances are set by augmentations (contrastive) or masking choices; information-theoretic views: maximize mutual information between views ([[Mutual Information]], [[Information Bottleneck]]), though empirical success is not fully explained by MI bounds (Tschannen et al. 2020).

## Evaluation
Linear probe, kNN, fine-tuning, few-shot transfer, robustness ([[Representation Probing]]); comparisons require matching compute, architecture and augmentation. Pretext-task loss is a poor proxy for downstream quality.

## Pitfalls
Augmentation choices encode assumptions (color jitter hurts color-dependent tasks); representation collapse; dataset bias in unlabeled data; compute cost; domain mismatch between pretraining and target.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Collapse (constant embeddings) | Missing negatives/regularizer | Embedding rank/variance | Contrastive terms, predictor, VICReg |
| Good pretext loss, poor transfer | Task too easy / shortcuts | Probe accuracy | Harder pretext, better augmentation |
| Poor probe, good fine-tune | MIM-style features | Compare probes | Fine-tune |

## Links
Related: [[Self-Supervised Vision]], [[Semi-Supervised Learning]], [[Transfer Learning and Fine-tuning]].
