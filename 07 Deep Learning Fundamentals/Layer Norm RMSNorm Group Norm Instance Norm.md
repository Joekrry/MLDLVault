---
tags: [deep-learning, normalization]
status: complete
---

# Layer Norm, RMSNorm, Group Norm and Instance Norm

These normalize over different axes and, unlike [[Batch Normalization]], compute statistics per example, so they behave the same in training and evaluation.

## Definitions
For a feature tensor with batch $N$, channels $C$, spatial/sequence positions $S$:
| Method | Statistics over | Typical use |
|---|---|---|
| BatchNorm | $N$ and $S$, per channel | CNNs with large batches |
| LayerNorm | all features of one token or example ($C$, and $S$ in some CNN variants) | Transformers, RNNs |
| InstanceNorm | $S$ per example and channel | Style transfer, generation |
| GroupNorm | $S$ and a group of channels per example | CNNs with small batches (Wu and He 2018) |
| RMSNorm | root mean square over features, no mean subtraction | Recent language models (Zhang and Sennrich 2019) |

LayerNorm: $\text{LN}(x)=\gamma\odot\frac{x-\mu}{\sqrt{\sigma^2+\epsilon}}+\beta$ with $\mu,\sigma^2$ over the feature dimension (Ba et al. 2016).
RMSNorm: $\text{RMS}(x)=\gamma\odot\frac{x}{\sqrt{\tfrac1d\sum x_i^2+\epsilon}}$; cheaper (no mean, no $\beta$), and empirically comparable to LayerNorm.

## Placement in transformers
Post-LN (normalize after the residual add) trains poorly at depth without warmup; Pre-LN (normalize inside the residual branch) gives better-behaved gradients at initialization (Xiong et al. 2020) but can let the residual stream grow with depth. See [[Transformer Failure Modes]] and [[Residual Connections]].

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Training unstable in deep Post-LN | Large gradients near output at init | Gradient norms by layer | Pre-LN, warmup |
| Normalizing over a feature with real scale information | Information removed | Ablate | Different axis |
| GroupNorm sensitive to group count | Choice of groups | Sweep | Typical 32 groups, or $C/g$ divisibility |
| Instance norm removes global contrast | Per-image statistics erased | Task need | Use other norm |

## Pitfalls
Epsilon placement and dtype matter in low precision; compute statistics in fp32 ([[Mixed Precision Failures]]).

## References
- Ba, Kiros and Hinton (2016). Layer Normalization. arXiv:1607.06450.
- Wu and He (2018). Group Normalization. ECCV.
- Zhang and Sennrich (2019). Root Mean Square Layer Normalization. NeurIPS.
- Xiong et al. (2020). On layer normalization in the transformer architecture. ICML.

## Links
Related: [[Weight and Spectral Normalization]].
