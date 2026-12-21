---
tags: [optimization, momentum]
status: complete
---

# Momentum and Nesterov

## Intuition
Accumulate a velocity of past gradients so consistent directions speed up and oscillating directions cancel, like a heavy ball rolling down a valley.

## Definitions
Heavy ball (Polyak 1964): $v_{t+1}=\beta v_t+g_t$, $\theta_{t+1}=\theta_t-\eta v_{t+1}$ (PyTorch convention; others write $v\leftarrow\beta v-\eta g$). Typically $\beta=0.9$.
Nesterov: evaluate the gradient at the look-ahead point, $v_{t+1}=\beta v_t+\nabla f(\theta_t-\eta\beta v_t)$, $\theta_{t+1}=\theta_t-\eta v_{t+1}$.

## Mathematics
With constant gradient $g$, velocity converges to $g/(1-\beta)$, so the effective step is $\eta/(1-\beta)$: $\beta=0.9$ multiplies the step by 10. When changing $\beta$, rescale $\eta$ (or use the dampened form $(1-\beta)g$).
On a quadratic with eigenvalue $\lambda$, the heavy-ball recursion is a linear second-order system; with optimal $\eta,\beta$ the rate is $\frac{\sqrt\kappa-1}{\sqrt\kappa+1}$ per step, versus $\frac{\kappa-1}{\kappa+1}$ for GD ([[Convergence Rates]]). Nesterov's method achieves $O(1/t^2)$ on smooth convex functions (Nesterov 1983), optimal for first-order methods; in the stochastic setting, acceleration gains are limited by gradient noise, and momentum acts mostly as a variance-averaging and effective-LR device.

## Variants and relations
Adam's first moment is an exponential moving average, a normalized momentum ([[Adam and AdamW]]). Large-batch and distributed training use momentum correction for schedules.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Overshooting, oscillation | $\beta$ or $\eta$ too high | Loss oscillation | Lower $\beta$/$\eta$ |
| Instability after raising $\beta$ | Effective LR increased $1/(1-\beta)$ | Rescale LR | Co-tune |
| Slow response to schedule changes | Velocity lag | Time scale $1/(1-\beta)$ | Shorter memory |

## References
- Polyak (1964). Some methods of speeding up the convergence of iteration methods.
- Nesterov (1983). A method for solving the convex programming problem with convergence rate $O(1/k^2)$.
- Sutskever et al. (2013). On the importance of initialization and momentum in deep learning. ICML.

## Links
Prerequisites: [[Gradient Descent]]. Related: [[Stochastic Gradient Descent]].
