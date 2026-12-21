---
tags: [optimization, theory, sharpness]
status: complete
---

# Edge of Stability

## Classical stability limit
For gradient descent with step $\eta$ on a quadratic, the iteration is stable only if the largest Hessian eigenvalue satisfies $\lambda_{\max}<2/\eta$ ([[Gradient Descent]]). Classical analysis would therefore expect training to keep sharpness below $2/\eta$.

## Observation
Cohen et al. (2021) report that during full-batch gradient descent on neural networks, sharpness $\lambda_{\max}(\nabla^2\mathcal L)$ rises ("progressive sharpening") until it reaches about $2/\eta$, then hovers at or just above that value while the loss continues to decrease non-monotonically over longer time scales. For adaptive optimizers the relevant quantity is the **preconditioned sharpness**, the top eigenvalue of $P^{-1}H$; Cohen et al. (2022, "Adaptive gradient methods at the edge of stability") find it equilibrates near the stability threshold of the optimizer with its preconditioner frozen, which for Adam with heavy-ball momentum $\beta_1=0.9$ is $(2+2\beta_1)/((1-\beta_1)\eta)=38/\eta$. Adaptive methods can therefore move into regions of high (unpreconditioned) curvature that plain gradient descent cannot enter.

## Why it matters
- Large learning rates remain stable through self-stabilization: a cubic term in the dynamics pushes sharpness down when it exceeds $2/\eta$ (Damian et al. 2023).
- Sharpness at convergence is set by the learning rate, linking LR to implicit regularization ([[Flat versus Sharp Minima]]).
- It helps explain non-monotone loss and spikes at high LR ([[Loss Spikes and Instability]]).

## Scope and caveats
Established empirically mainly for full-batch and moderately large-batch training with standard architectures. With small-batch SGD, sharpness typically stays below $2/\eta$ and noise dominates; the picture is more complicated. Mechanistic theories exist for specific settings only.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Loss non-monotone but trending down | Edge-of-stability dynamics | Track $\lambda_{\max}$ with Hessian-vector power iteration versus $2/\eta$ | Expected; reduce LR if undesired |
| Divergence | Sharpness far above $2/\eta$ after a sudden change | Spectrum versus LR | Lower LR, warmup |

## References
- Cohen et al. (2021). Gradient descent on neural networks typically occurs at the edge of stability. ICLR.
- Damian, Nichani and Lee (2023). Self-stabilization: the implicit bias of gradient descent at the edge of stability. ICLR.

## Links
Related: [[Loss Landscape Geometry]], [[Learning Rate Diagnosis]].
