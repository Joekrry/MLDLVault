---
tags: [reinforcement-learning, trpo, natural-gradient]
status: complete
---

# Trust Region Methods

## Motivation
Policy gradient steps in parameter space can change the policy drastically (a small $\theta$ change can mean a large behavior change), causing performance collapse that is hard to recover from because data come from the current policy. Constrain the **policy-space** change.

## Performance difference and surrogate
For any two policies: $J(\pi')-J(\pi)=\mathbb E_{s\sim d^{\pi'},a\sim\pi'}[A^\pi(s,a)]$ (Kakade and Langford). Replace $d^{\pi'}$ by $d^\pi$ to get the surrogate $L_\pi(\pi')=J(\pi)+\mathbb E_{s\sim d^\pi,a\sim\pi}\big[\frac{\pi'(a\mid s)}{\pi(a\mid s)}A^\pi(s,a)\big]$, accurate to first order near $\pi$. A bound: $J(\pi')\ge L_\pi(\pi')-C\,\max_s\mathrm{KL}(\pi\Vert\pi')$ (Schulman et al. 2015), giving monotonic improvement guarantees.

## Natural policy gradient
Steepest ascent under the KL metric: $\Delta\theta\propto F^{-1}\nabla J$, with $F$ the Fisher information matrix of the policy (Kakade 2002; [[Fisher Information and Cramer-Rao Bound]], [[Second-Order Methods]]); invariant to parameterization.

## TRPO
Maximize $L_{\theta_{old}}(\theta)$ s.t. $\bar{\mathrm{KL}}(\theta_{old}\Vert\theta)\le\delta$ (e.g. 0.01). Solve with a quadratic approximation of the KL ($\tfrac12\Delta\theta^\top F\Delta\theta$): step direction $s=F^{-1}g$ via **conjugate gradient** with Fisher-vector products ([[Conjugate Gradient]]), step scaled to meet the constraint, followed by backtracking line search on the true constraint and surrogate. Stable but complex and costly; not compatible with some architectures (shared parameters, dropout).

## Successors
PPO approximates the trust region with a clipped objective — see [[Proximal Policy Optimization]]; ACKTR (K-FAC natural gradient, [[Preconditioned Optimizers]]); MPO and REPS (KL-constrained EM-style updates); RLHF uses KL penalties to a reference policy ([[RLHF]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Line search always fails | Poor advantage estimates | More samples |
| Too conservative progress | $\delta$ small | Tune $\delta$ |
| Cost per iteration high | CG iterations | Fewer CG steps |

## Links
Related: [[Policy Gradient Theorem]], [[KL Divergence]].
