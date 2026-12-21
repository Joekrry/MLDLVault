---
tags: [optimization, second-order, quasi-newton]
status: complete
---

# Quasi-Newton and L-BFGS

## Idea
Approximate the (inverse) Hessian from successive gradient differences instead of computing it ([[Second-Order Methods]]).

## Secant condition
With $s_t=\theta_{t+1}-\theta_t$ and $y_t=g_{t+1}-g_t$, require $B_{t+1}s_t=y_t$ (the Hessian acts on $s_t$ as the observed gradient change). For a quadratic, $y=Hs$ exactly.

## BFGS
Update the inverse approximation $H_t$ (rank-two): with $\rho=1/(y^\top s)$,
$$H_{t+1}=(I-\rho sy^\top)H_t(I-\rho ys^\top)+\rho ss^\top.$$
It preserves positive definiteness if the curvature condition $y^\top s>0$ holds, which a Wolfe line search guarantees. Superlinear local convergence; $O(n^2)$ memory.

## L-BFGS
Store only the last $m$ pairs $(s_i,y_i)$ (typically $m=5$ to $20$) and compute $H_tg$ by the two-loop recursion in $O(mn)$ time and memory (Liu and Nocedal 1989).

## Use and limits
- Excellent for smooth, deterministic, moderate-scale problems (logistic regression, CRFs, full-batch fine-tuning).
- Stochastic mini-batches break the secant information: noise in $y_t$ makes $y^\top s$ unreliable; stochastic variants (oLBFGS, SQN) exist, but are rarely standard for deep networks.
- Needs line search; use strong Wolfe conditions.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Line search fails | Non-smooth objective, noise | Function/gradient consistency | Use deterministic loss |
| Stalls | $y^\top s\le0$ pairs skipped | Curvature condition counts | Damped BFGS |
| Poor with minibatches | Stochastic gradients | Use full batch | Different optimizer |

## References
- Liu and Nocedal (1989). On the limited memory BFGS method. Math. Programming.
- Nocedal and Wright (2006). Numerical Optimization.

## Links
Related: [[Conjugate Gradient]], [[Gradient Descent]].
