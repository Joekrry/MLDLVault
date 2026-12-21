---
tags: [deep-learning, representations, embeddings]
status: complete
---

# Embeddings and Representations

## Intuition
An embedding maps a discrete or high-dimensional object to a dense vector so that similar objects are near each other and downstream models can use arithmetic on them.

## Definition
An embedding layer is a lookup table $E\in\mathbb R^{V\times d}$; for token index $i$ it returns row $E_i$, equivalent to $\mathbf e_i^\top E$ with a one-hot $\mathbf e_i$ but without the multiplication. Gradients update only the rows used in the batch. Parameter count is $Vd$, often the largest block in language models.

## Geometry and similarity
- Dot product, cosine similarity $\frac{u^\top v}{\lVert u\rVert\lVert v\rVert}$ and Euclidean distance measure similarity; they differ when norms vary (frequent items often have different norms).
- Embeddings are only defined up to rotation: an orthogonal transform preserves distances and dot products, so individual coordinates have no fixed meaning.
- Analogy structure (word2vec offsets) holds approximately and depends on training data and evaluation choices.
- High-dimensional embeddings can be anisotropic (occupy a narrow cone), so raw cosine similarities are all high.

## Learning embeddings
Trained end to end with the task loss, or with self-supervision (skip-gram, contrastive losses: [[Ranking and Metric Learning Losses]]), or taken from a pretrained model ([[Transfer Learning]]). Embedding dimension: from tens (small vocabularies) to thousands; a heuristic is $d\propto V^{1/4}$, not a rule.

## Probing and evaluating
Use linear probes, nearest-neighbor retrieval and downstream tasks; a probe's accuracy reflects both what is encoded and probe capacity ([[Representation Probing]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Rare items poorly embedded | Few gradient updates | Frequency vs quality | Subword units, hashing, larger LR for rows |
| Dimensional collapse | Embeddings span low-rank subspace | Singular values of embedding matrix | Variance/covariance regularization |
| Index errors or silent wrong rows | Off-by-one, padding index | Check vocab mapping | Verify padding_idx |
| Bias in learned embeddings | Biased data | Association tests | [[Subgroup Performance Gaps]] |

## Links
Related: [[Multilayer Perceptrons]], [[Capacity and Parameter Counting]].
