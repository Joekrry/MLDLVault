---
tags: [numerics, stability, practice]
status: complete
---

# Numerical Stability Tricks

## Log-sum-exp
$\ln\sum_ie^{x_i}=m+\ln\sum_ie^{x_i-m}$ with $m=\max_ix_i$: all exponents $\le0$, so no overflow and at least one term equals 1, avoiding underflow of the sum.

## Stable softmax and cross-entropy
$\text{softmax}(x)_i=\frac{e^{x_i-m}}{\sum_je^{x_j-m}}$ (invariant to shifts). Compute cross-entropy from logits as $-x_y+\text{logsumexp}(x)$ rather than $\ln(\text{softmax})$, which can produce $\ln0$ ([[Classification Loss Functions]]). Binary: $\ln(1+e^{-\lvert z\rvert})+\max(z,0)-zy$.

## Small and large arguments
`log1p(x)` $=\ln(1+x)$ and `expm1(x)` $=e^x-1$ are accurate for tiny $x$ where $1+x$ rounds; stable sigmoid uses $\frac1{1+e^{-x}}$ for $x\ge0$ and $\frac{e^x}{1+e^x}$ for $x<0$; `softplus(x)` $=\max(x,0)+\text{log1p}(e^{-\lvert x\rvert})$.

## Epsilon and clamping
Add $\epsilon$ inside square roots and denominators ($\sqrt{v+\epsilon}$ vs $\sqrt v+\epsilon$ differ, and in Adam it affects update size, [[Adam and AdamW]]); clamp probabilities away from 0/1 only when the exact stable form is unavailable.

## Work in log space
Multiply probabilities as sums of logs (HMMs, mixtures: log-sum-exp over components); parameterize variances as $\log\sigma^2$ or softplus; compute $\log\det$ via Cholesky ([[Positive Definite Matrices]]).

## Other
Use QR/SVD instead of normal equations; normalize vectors before cosine similarity with epsilon; compute norms in FP32; stable variance by Welford's algorithm rather than $\mathbb E[x^2]-\mathbb E[x]^2$.

## Pitfalls
Fixing a NaN by adding epsilon can hide a real bug; epsilon placement changes gradients; different frameworks fuse operations differently ([[Training Debugging Playbook]]).

## Links
Related: [[Floating Point Arithmetic]], [[NaN and Inf Losses]].
