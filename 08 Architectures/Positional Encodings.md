---
tags: [architectures, transformers, position]
status: complete
---

# Positional Encodings

Self-attention is permutation equivariant, so position must be encoded ([[Self-Attention and Multi-Head Attention]]).

## Absolute
- **Sinusoidal** (Vaswani et al. 2017): $PE_{(t,2i)}=\sin(t/10000^{2i/d})$, $PE_{(t,2i+1)}=\cos(\cdot)$, added to token embeddings. Fixed; relative offsets are linear functions of encodings ($PE_{t+\Delta}$ = rotation of $PE_t$ per frequency); extrapolation to longer lengths is poor in practice.
- **Learned** embeddings per position (BERT, GPT-2): flexible but limited to the trained length.

## Relative
- **Relative position biases** (Shaw et al. 2018; T5): learned scalar added to attention logits depending on offset $i-j$ (bucketed).
- **RoPE** (Su et al. 2021): rotate query and key vectors in 2D subspaces by an angle proportional to position: $q_m\to R_{m}q_m$, $k_n\to R_nk_n$ with $R_m=\operatorname{blockdiag}(\text{rot}(m\theta_i))$, $\theta_i=10000^{-2i/d}$. The dot product $(R_mq)^\top(R_nk)=q^\top R_{n-m}k$ depends only on relative offset, with no added parameters and no change to value vectors. Used in LLaMA-family models; extension methods (position interpolation, NTK-aware scaling, YaRN) rescale frequencies to extend context ([[Long Context Methods]]).
- **ALiBi** (Press et al. 2022): add a head-specific linear penalty $-m_h\lvert i-j\rvert$ to logits; no position embeddings; extrapolates to longer lengths than trained.
- No positional encoding (NoPE) in decoder-only models can learn position implicitly via causal masking, with mixed results.

## Considerations
Extrapolation beyond training length, efficiency with KV cache (RoPE applied to keys before caching), multi-dimensional positions for images ([[Vision Transformers]]) and graphs ([[Graph Transformers]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Degrades past training length | Unseen positions | RoPE scaling, ALiBi, continued training |
| Bag-of-words behavior | Position info lost/weak | Verify encodings added |
| Off-by-one in caching | Position offsets with KV cache | Track absolute positions |

## Links
Related: [[Decoder-only Transformers]], [[Transformer Encoder-Decoder]].
