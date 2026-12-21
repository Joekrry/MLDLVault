---
tags: [optimization, adaptive]
status: complete
---

# AdaGrad and RMSProp

## Idea
Scale each coordinate's step by the history of its gradients: rarely updated or small-gradient coordinates get larger steps.

## AdaGrad (Duchi et al. 2011)
$G_t=\sum_{s\le t}g_s^{\odot2}$, $\theta_{t+1}=\theta_t-\frac{\eta}{\sqrt{G_t}+\epsilon}\odot g_t$. Strong for sparse features (rare features keep large steps). The accumulator only grows, so the effective LR decays monotonically and can stall training in nonconvex deep learning. Regret bounds for online convex optimization scale with $\sum_j\lVert g_{1:T,j}\rVert_2$, which is favorable for sparse data.

## RMSProp (Tieleman and Hinton 2012, lecture slides)
Replace the sum by an exponential moving average: $v_t=\rho v_{t-1}+(1-\rho)g_t^{\odot2}$, $\theta_{t+1}=\theta_t-\frac{\eta}{\sqrt{v_t}+\epsilon}\odot g_t$, $\rho\approx0.9$ to $0.99$. This avoids the vanishing LR. Adam adds momentum on the gradient and bias correction ([[Adam and AdamW]]).

## Properties
- Update magnitude per coordinate is roughly $\eta$ when gradients are consistent, regardless of gradient scale (diagonal rescaling invariance).
- It is a diagonal preconditioner approximating $\operatorname{diag}(\mathbb E[gg^\top])^{-1/2}$; compare [[Preconditioned Optimizers]].

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| AdaGrad stalls | Accumulator too large | Effective LR over time | RMSProp/Adam |
| RMSProp unstable early | $v$ initialized at 0, bias | First steps | Bias correction ([[Adam and AdamW]]) |
| Large step when gradients suddenly grow | $v$ small | Gradient spikes | Clipping, larger $\epsilon$ ([[Gradient Clipping]]) |

## References
- Duchi, Hazan and Singer (2011). Adaptive subgradient methods. JMLR.
- Tieleman and Hinton (2012). Lecture 6.5, RMSProp. Coursera Neural Networks for ML.

## Links
Related: [[Adam Variants]], [[Stochastic Gradient Descent]].
