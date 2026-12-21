---
tags: [paradigms, self-supervised, contrastive]
status: complete
---

# Contrastive Learning

## Objective
Learn an encoder $f$ so that positive pairs (two views of the same instance, or matched modalities) have high similarity and negatives low. **InfoNCE** (van den Oord et al. 2018): for anchor $q$, positive $k^+$ and $N-1$ negatives,
$$\mathcal L=-\ln\frac{\exp(\text{sim}(q,k^+)/\tau)}{\sum_{j=1}^N\exp(\text{sim}(q,k_j)/\tau)},$$
a softmax cross-entropy identifying the positive among $N$ candidates ([[Ranking and Metric Learning Losses]]). It lower-bounds mutual information: $I(q;k^+)\ge\ln N-\mathcal L$, so the bound cannot exceed $\ln N$ and larger $N$ allows tighter estimates ([[Mutual Information]]); but looser connection to performance (Tschannen et al. 2020).

## Components
- **Positives:** augmentations of the same image (random resized crop, color jitter, blur), temporally adjacent frames, image-text pairs, nearby audio segments, same-class samples (supervised contrastive).
- **Negatives:** in-batch (SimCLR; needs large batches, e.g. 4k–8k), **memory queue with momentum encoder** (MoCo), hard-negative mining. **False negatives** (other samples of the same semantic class) hurt; debiased contrastive losses.
- **Temperature $\tau$:** small $\tau$ emphasizes hard negatives and uniformity but increases sensitivity to false negatives; typical 0.05–0.5.
- **Projection head:** an MLP between representation and loss; discard it for downstream use (improves representation quality).
- **Alignment and uniformity** (Wang and Isola 2020): the loss encourages aligned positives and a uniform distribution of embeddings on the hypersphere.

## Uses
Self-supervised vision ([[Self-Supervised Vision]]), CLIP-style multimodal learning ([[CLIP and Vision-Language Models]]), sentence embeddings (SimCSE), retrieval ([[Two-Tower and Retrieval Models]]), audio, graphs.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Poor features, trivial solution | Easy positives (shortcut: color histogram) | Augmentation ablation | Stronger augmentations |
| Degrades with small batches | Too few negatives | Batch-size sweep | Queue (MoCo), more negatives |
| Semantically similar items pushed apart | False negatives | Class overlap | Debiasing, supervised contrastive |
| Dimensional collapse | Embedding spans low-rank subspace | Singular spectrum | Regularization, larger projector |

## Links
Related: [[Non-Contrastive Self-Supervised Methods]], [[Self-Supervised Learning]].
