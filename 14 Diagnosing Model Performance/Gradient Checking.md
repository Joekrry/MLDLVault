---
tags: [diagnostics, gradients, testing]
status: complete
---

# Gradient Checking

## Purpose
Verify that analytic gradients (backprop or hand-written backward passes, custom autograd functions) match numerical derivatives ([[Backpropagation]], [[Computational Graphs and Autodiff in Practice]]).

## Finite differences
Central difference: $\frac{\partial f}{\partial\theta_i}\approx\frac{f(\theta+he_i)-f(\theta-he_i)}{2h}$, error $O(h^2)$ (forward difference is $O(h)$). Step $h\approx10^{-5}$ to $10^{-7}$ in float64; truncation error falls with $h$ but rounding error ($\approx\epsilon_{mach}/h$) rises ([[Floating Point Arithmetic]]). Use directional derivatives for large models: check $\frac{f(\theta+hv)-f(\theta-hv)}{2h}$ against $g^\top v$ for random $v$.

## Comparison
Relative error $\frac{\lVert g_{an}-g_{num}\rVert}{\max(\lVert g_{an}\rVert,\lVert g_{num}\rVert,\epsilon)}$. Rules of thumb (float64): $<10^{-7}$ good, $10^{-7}$–$10^{-5}$ inspect, $>10^{-3}$ likely a bug. In float32 expect only ~$10^{-3}$–$10^{-4}$; so run checks in double precision on small networks and small batches ([[Numerical Stability Tricks]]).

## Practical rules
- Use a tiny model, few examples, float64, deterministic mode (no dropout/augmentation, fixed batchnorm mode).
- Avoid non-differentiable points: ReLU kinks, max/argmax ties, absolute value at 0; random inputs usually avoid exact kinks, but step $h$ crossing a kink gives mismatches.
- Include regularization terms in the loss being differentiated.
- Check components separately (layer by layer) to localize the failing op; frameworks provide `gradcheck` utilities.
- Compare also against an independent implementation (autodiff vs manual).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Large mismatch everywhere | Wrong backward formula / transposition | Check each op; shapes ([[Matrix Calculus]]) |
| Mismatch at a few coordinates | Kinks, ties, subgradients | Move away from non-smooth points |
| Mismatch only in float32 | Precision | Use float64 |
| Mismatch only with dropout/BN | Randomness/mode | Disable or freeze |

## Links
Related: [[Gradient Pathology Diagnosis]], [[Training Debugging Playbook]].
