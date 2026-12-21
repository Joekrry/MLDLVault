---
tags: [architectures, transformers, sparsity, scaling]
status: complete
---

# Mixture of Experts

## Idea
Replace a dense FFN by $E$ expert FFNs plus a **router**; each token activates only the top-$k$ experts, so parameters grow with $E$ while per-token compute stays roughly constant ("sparse activation") (Shazeer et al. 2017; Switch Transformer, Fedus et al. 2021; GShard; Mixtral).

## Routing
Router logits $r=W_gx$; gating weights $g=\operatorname{softmax}(r)$ restricted to top-$k$ (renormalized or not); output $y=\sum_{i\in\text{top-}k}g_i\,E_i(x)$. Typical $k=1$ (Switch) or 2. Total parameters $\approx E\times$ dense FFN; active parameters $\approx k\times$.

## Load balancing
Without constraints, the router collapses onto a few experts (rich-get-richer; "expert collapse"). **Auxiliary loss** $\mathcal L_{aux}=\alpha E\sum_if_iP_i$ with $f_i$ the fraction of tokens routed to expert $i$ and $P_i$ the mean router probability (minimized by uniform load); capacity factor (max tokens per expert) with token dropping; noisy gating; **auxiliary-loss-free** bias-adjustment balancing and expert-choice routing (experts pick tokens) in recent models. Router z-loss stabilizes logits.

## Systems and training issues
Expert parallelism requires all-to-all communication; load imbalance and token dropping hurt hardware utilization and quality; training instabilities (router logits, bf16); finetuning can overfit; memory holds all experts even if few are active, so inference needs large memory.

## Quality
At equal active FLOPs, MoE models reach lower loss than dense ones (sparsity as a scaling axis); specialization is often syntactic/lexical rather than clean "topics".

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Expert collapse | Weak balancing | Expert load histogram | Aux loss, balancing bias |
| Dropped tokens | Capacity too low | Drop fraction | Increase capacity factor |
| Instability | Router logits large | Logit magnitudes | z-loss, fp32 router |
| Poor serving efficiency | Memory-bound, imbalance | Throughput | Expert parallelism, batching |

## Links
Related: [[Decoder-only Transformers]], [[Capacity and Parameter Counting]].
