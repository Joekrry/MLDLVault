---
tags: [architectures, cnn, convolution]
status: complete
---

# Convolution Operation

## Intuition
Slide a small learned filter over the input, computing a dot product at each location: the same weights are reused everywhere (weight sharing), and each output depends only on a local patch (locality), giving translation equivariance.

## Definition
Deep learning "convolution" is cross-correlation: for input $x$ and kernel $w$ of size $k$ (1D), $y_i=\sum_{m=0}^{k-1}w_mx_{i+m}+b$. (True convolution flips the kernel; the learned weights make the distinction irrelevant.) For 2D with $C_{in}$ input channels and $C_{out}$ filters: $y_{o,i,j}=b_o+\sum_{c}\sum_{u,v}w_{o,c,u,v}\,x_{c,\,si+u,\,sj+v}$.

## Output size
With input size $n$, kernel $k$, padding $p$, stride $s$, dilation $d$: 
$$n_{out}=\Big\lfloor\frac{n+2p-d(k-1)-1}s\Big\rfloor+1.$$
"Same" padding ($s=1$) uses $p=\frac{d(k-1)}2$; "valid" uses $p=0$. Parameters $C_{out}(C_{in}k^2+1)$; FLOPs $\approx2C_{in}C_{out}k^2H_{out}W_{out}$ ([[Capacity and Parameter Counting]]).

## Receptive field
Output unit's receptive field grows with depth: $r_l=r_{l-1}+(k_l-1)\prod_{i<l}s_i$ (for dilated kernels, use effective $k_{eff}=d(k-1)+1$). Stacking $L$ $3\times3$ layers gives $2L+1$ receptive field with fewer parameters than a single large kernel ($2\cdot9C^2$ vs $25C^2$ for 5×5). The effective receptive field is Gaussian-shaped and smaller than the theoretical one (Luo et al. 2016).

## Properties
Equivariance: shifting the input shifts the output (up to boundaries and stride); invariance only after pooling/global aggregation. Strided convolution and dilation change resolution and context. 1×1 convolution mixes channels per position ([[Inception and Bottlenecks]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Shape mismatch | Padding/stride arithmetic | Output-size formula | Compute explicitly |
| Border artifacts | Zero padding | Edge activations | Reflect padding, crop |
| Aliasing under stride | No anti-alias filter | Shift sensitivity | Blur-pool (Zhang 2019) |
| Not shift-invariant in practice | Strided ops | Shift test | Anti-aliased downsampling |

## Links
Related: [[Pooling and Downsampling]], [[CNN Backpropagation]].
