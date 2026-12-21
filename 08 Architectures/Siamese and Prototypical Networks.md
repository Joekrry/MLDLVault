---
tags: [architectures, few-shot, metric-learning]
status: complete
---

# Siamese and Prototypical Networks

## Siamese networks
Two (or more) branches with **shared weights** embed inputs; a similarity/distance between embeddings decides whether inputs match (Bromley et al. 1993; Koch et al. 2015 one-shot verification). Trained with contrastive or triplet loss, or binary cross-entropy on pair differences ([[Ranking and Metric Learning Losses]]). Uses: verification (faces, signatures), retrieval, one-shot classification by nearest neighbor in embedding space, self-supervised learning (SimSiam, BYOL, [[Self-Supervised Learning]]). Shared weights ensure symmetry and consistent embeddings; the quality depends on the sampling of pairs/negatives.

## Prototypical networks
(Snell et al. 2017.) For few-shot classification with support set $S_k$ per class $k$, compute the **prototype** $c_k=\frac1{\lvert S_k\rvert}\sum_{x\in S_k}f_\phi(x)$ and classify a query by softmax over negative squared Euclidean distances: $p(y=k\mid x)=\frac{\exp(-\lVert f_\phi(x)-c_k\rVert^2)}{\sum_{k'}\exp(-\lVert f_\phi(x)-c_{k'}\rVert^2)}$. Trained **episodically**: sample few-way, few-shot tasks from training classes so that train and test conditions match. With Euclidean (a Bregman divergence) distance, the prototype is the optimal class representative (equivalent to a mixture-density view) ([[Exponential Family]]). Matching networks use attention over support examples; relation networks learn the metric.

## Evaluation and caveats
Few-shot benchmarks (miniImageNet) are sensitive to backbone and pretraining: simple baselines (pretrained embedding + linear classifier or kNN) match or beat many meta-learning methods (Chen et al. 2019; Tian et al. 2020), so report strong baselines ([[Meta-Learning]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Embedding collapse | No negatives/weak loss | Embedding variance | Contrastive terms |
| Poor transfer to new classes | Domain gap | Cross-domain test | Pretraining, adaptation |
| Sensitivity to support examples | Noisy prototypes | Variance over supports | More shots, robust prototypes |

## Links
Related: [[k-Nearest Neighbors]], [[Embeddings and Representations]].
