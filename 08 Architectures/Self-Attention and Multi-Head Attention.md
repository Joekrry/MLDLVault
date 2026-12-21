---
tags: [architectures, attention, transformers]
status: complete
---

# Self-Attention and Multi-Head Attention

## Self-attention
For a sequence $X\in\mathbb R^{n\times d}$, project $Q=XW_Q$, $K=XW_K$, $V=XW_V$ with $W_Q,W_K\in\mathbb R^{d\times d_k}$, $W_V\in\mathbb R^{d\times d_v}$; then
$$\text{Attn}(X)=\operatorname{softmax}\!\Big(\frac{QK^\top}{\sqrt{d_k}}+M\Big)V,$$
with mask $M$ ($-\infty$ for disallowed pairs). Every position attends to all others in one layer: path length $O(1)$ between any two tokens (vs $O(n)$ for RNNs), parallel over positions. Output $n\times d_v$; score matrix $n\times n$ ([[Attention Mechanism]]).

## Multi-head attention
$h$ heads, each with its own projections of dimension $d_k=d_v=d/h$; outputs concatenated and projected: $\text{MHA}(X)=\operatorname{concat}(\text{head}_1..\text{head}_h)W_O$. Heads can specialize in different relations (syntax, position, copying, induction heads); total cost similar to one full-dimension head. Shapes: queries $(B,h,n,d_k)$, scores $(B,h,n,n)$, so memory $O(Bhn^2)$ ([[Attention Complexity and Efficient Attention]]).

## Properties
Self-attention is permutation equivariant, so it needs positional information ([[Positional Encodings]]). Not all heads are important: many can be pruned (Michel et al. 2019; Voita et al. 2019). Parameters per layer: $4d^2$ (Q, K, V, O projections) ([[Capacity and Parameter Counting]]). Cross-attention takes $Q$ from one sequence and $K,V$ from another ([[Transformer Encoder-Decoder]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Rank/entropy collapse | Attention logits grow or shrink | Attention entropy per head | QK-norm, logit control ([[Transformer Failure Modes]]) |
| Memory blowup at long $n$ | $n^2$ scores | Memory profile | FlashAttention |
| Causal leakage | Missing mask | Gradient to future tokens | Correct mask |
| Redundant heads | Overparameterization | Head ablation | Pruning, GQA ([[Multi-Query and Grouped-Query Attention]]) |

## Links
Related: [[Decoder-only Transformers]], [[Vision Transformers]].
