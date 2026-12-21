---
tags: [architectures, attention]
status: complete
---

# Attention Mechanism

## Idea
Compute a context vector as a weighted average of values, with weights given by the relevance of each key to a query: a soft, differentiable lookup.

## Formulation
Query $q$, keys $k_i$, values $v_i$: scores $e_i=a(q,k_i)$, weights $\alpha=\operatorname{softmax}(e)$, output $\sum_i\alpha_iv_i$.
| Score function | $a(q,k)$ |
|---|---|
| Additive (Bahdanau) | $w^\top\tanh(W_qq+W_kk)$ |
| Multiplicative (Luong) | $q^\top Wk$ |
| Dot-product | $q^\top k$ |
| Scaled dot-product | $q^\top k/\sqrt{d_k}$ |

## Why scale by $\sqrt{d_k}$
If components of $q,k$ are independent with zero mean and unit variance, $q^\top k$ has variance $d_k$. Large-magnitude scores push softmax into saturated regions with tiny gradients; dividing by $\sqrt{d_k}$ restores unit variance (Vaswani et al. 2017) ([[Expectation Variance and Covariance]]).

## Properties
Weights are a distribution (nonnegative, sum to 1), giving interpretability (with caveats: attention weights are not necessarily faithful explanations, Jain and Wallace 2019). Permutation-equivariant in keys/values: order information must be injected ([[Positional Encodings]]). Cost $O(n_qn_kd)$ ([[Attention Complexity and Efficient Attention]]). Masks set scores to $-\infty$ before the softmax for padding or causality.

## Origin
Bahdanau et al. (2015) in seq2seq translation: alignments between target and source words, removing the encoder bottleneck ([[Sequence-to-Sequence Models]]). Related: pointer networks, neural Turing machine addressing ([[Memory-Augmented Networks]]), modern Hopfield networks ([[Hopfield Networks and Associative Memory]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Attention collapses to uniform or one token | Poor scaling/training | Entropy of weights | Scaling, init, normalization |
| NaNs in softmax | Fully masked rows, overflow | Masks | Stable softmax ([[Numerical Stability Tricks]]) |
| Treating weights as explanation | Misinterpretation | Ablation | Use attribution methods |

## Links
Related: [[Self-Attention and Multi-Head Attention]], [[Recurrent Neural Networks]].
