---
tags: [numerics, floating-point, precision]
status: complete
---

# Floating Point Arithmetic

## Representation
IEEE-754: sign, exponent, mantissa; value $(-1)^s\,1.m\times2^{e}$. Relative spacing between neighbors is about $2^{-p}$ ($p$ mantissa bits); **machine epsilon** is the gap above 1.
| Format | Bits (exp/mantissa) | Max | Epsilon | Notes |
|---|---|---|---|---|
| FP64 | 11 / 52 | $1.8\times10^{308}$ | $2.2\times10^{-16}$ | Scientific computing, gradient checks |
| FP32 | 8 / 23 | $3.4\times10^{38}$ | $1.2\times10^{-7}$ | Default training |
| FP16 | 5 / 10 | 65504 | $9.8\times10^{-4}$ | Small range; needs loss scaling |
| BF16 | 8 / 7 | $3.4\times10^{38}$ | $7.8\times10^{-3}$ | FP32 range, low precision; common for training |
| FP8 (E4M3, E5M2) | 4/3 or 5/2 | 448 or 57344 | coarse | Needs per-tensor scaling |

## Error phenomena
- **Rounding:** each operation has relative error up to $\epsilon/2$.
- **Absorption:** $1+10^{-8}=1$ in FP32; summing many small values into a large accumulator loses them (use fp32 accumulation, Kahan or pairwise summation).
- **Catastrophic cancellation:** subtracting near-equal numbers loses significant digits ($\sqrt{x+1}-\sqrt x$ for large $x$; use the conjugate form).
- **Overflow/underflow:** $e^{89}$ overflows FP32; $e^{-104}$ underflows to 0; subnormals lose precision.
- **Non-associativity:** $(a+b)+c\ne a+(b+c)$, so parallel reductions are order-dependent and results vary across hardware or thread counts ([[Pseudo-Random Numbers and Reproducibility]]).
- NaN/Inf propagate ([[NaN and Inf Losses]]).

## Mixed precision
Compute matmuls in FP16/BF16 with FP32 master weights and accumulators; FP16 needs dynamic loss scaling to avoid gradient underflow ([[Mixed Precision Failures]]).

## Pitfalls
Comparing floats with `==`; assuming math identities hold; FP16 loss/softmax/normalization statistics computed in low precision.

## Links
Related: [[Numerical Stability Tricks]], [[Condition Number and Numerical Linear Algebra]].
