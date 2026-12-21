---
tags: [deep-learning, losses, representation-learning]
status: complete
---

# Ranking and Metric Learning Losses

These losses shape an embedding space $f_\theta(x)$ so that similar items are close and dissimilar ones far, or so that relevant items are ranked above irrelevant ones.

## Definitions
Let $d(a,b)=\lVert f(a)-f(b)\rVert$ or cosine similarity $s(a,b)$.
| Loss | Form | Notes |
|---|---|---|
| Contrastive (pairwise) | $y\,d^2+(1-y)\max(0,m-d)^2$ | Pulls positives, pushes negatives past margin $m$ (Hadsell et al. 2006) |
| Triplet | $\max(0,\,d(a,p)-d(a,n)+m)$ | Anchor, positive, negative (Schroff et al. 2015) |
| Pairwise ranking (hinge/logistic) | $\ln(1+e^{-(s_i-s_j)})$ for item $i$ preferred over $j$ | Surrogate for ranking metrics ([[Ranking Metrics]]) |
| InfoNCE | $-\ln\frac{\exp(s(q,k^+)/\tau)}{\sum_{j}\exp(s(q,k_j)/\tau)}$ | Softmax over one positive and many negatives (Oord et al. 2018); temperature $\tau$ |

## Mathematics
InfoNCE is cross-entropy over which candidate is the positive. It lower-bounds mutual information: $I(q;k^+)\ge\ln N-\mathcal L_{\text{InfoNCE}}$ for $N$ candidates, so the bound saturates at $\ln N$ and larger batches or more negatives are needed for high-information pairs. The temperature controls how sharply hard negatives are emphasized: small $\tau$ concentrates gradient on the hardest negatives.

## Practical points
- Negatives drive quality: in-batch negatives, memory banks, hard-negative mining. Too-hard negatives (including false negatives that are actually similar) can destabilize training or collapse embeddings.
- Normalize embeddings when using cosine similarity.
- Triplet mining needs care: semi-hard negatives, batch-hard strategies.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Embeddings collapse to a point | No negatives or weak repulsion | Embedding variance, rank | More negatives, variance regularization |
| Training stalls early | Too many easy triplets | Fraction of zero-loss triplets | Hard/semi-hard mining |
| Unstable with hard mining | Noisy labels, false negatives | Inspect hardest pairs | Soften mining |
| Metric good in training batches, poor retrieval | Different negative distribution | Retrieval metric on full index | Larger-pool evaluation |

## References
- Hadsell, Chopra and LeCun (2006). Dimensionality reduction by learning an invariant mapping. CVPR.
- Schroff et al. (2015). FaceNet. CVPR.
- Oord, Li and Vinyals (2018). Representation Learning with Contrastive Predictive Coding. arXiv:1807.03748.

## Links
Related: [[Embeddings and Representations]], [[Classification Loss Functions]].
