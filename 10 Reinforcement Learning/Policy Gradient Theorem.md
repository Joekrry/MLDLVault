---
tags: [reinforcement-learning, policy-gradient]
aliases: [Policy Gradient Methods]
status: complete
---

# Policy Gradient Theorem

## Objective
Parameterized stochastic policy $\pi_\theta(a\mid s)$ (softmax over actions or Gaussian for continuous control); maximize $J(\theta)=\mathbb E_{\tau\sim\pi_\theta}[R(\tau)]$, $R(\tau)=\sum_t\gamma^tr_t$.

## Derivation (score-function / likelihood-ratio trick)
$\nabla_\theta J=\nabla_\theta\int p_\theta(\tau)R(\tau)d\tau=\mathbb E_\tau[R(\tau)\nabla_\theta\ln p_\theta(\tau)]$, since $\nabla p=p\nabla\ln p$ ([[Monte Carlo Estimation]]). The trajectory probability $p_\theta(\tau)=\rho_0(s_0)\prod_t\pi_\theta(a_t\mid s_t)P(s_{t+1}\mid s_t,a_t)$: dynamics do not depend on $\theta$, so $\nabla\ln p_\theta(\tau)=\sum_t\nabla\ln\pi_\theta(a_t\mid s_t)$. Using causality (action $a_t$ cannot affect earlier rewards):
$$\nabla_\theta J=\mathbb E_\pi\Big[\sum_t\nabla_\theta\ln\pi_\theta(a_t\mid s_t)\,Q^\pi(s_t,a_t)\Big]$$
(Sutton et al. 1999), the **policy gradient theorem**: no gradient of the state distribution is needed.

## REINFORCE and baselines
Williams (1992): replace $Q^\pi$ by the sampled reward-to-go $G_t$. High variance. Subtracting a **baseline** $b(s_t)$ keeps the estimator unbiased because $\mathbb E_a[\nabla\ln\pi(a\mid s)]=0$; the choice $b=V^\pi(s)$ gives the **advantage** $A=Q-V$ and reduces variance ([[Actor-Critic Methods]]). Variance and sample inefficiency are the main weaknesses; gradients are on-policy (discard old data).

## Properties
Handles continuous actions and stochastic optimal policies; convergence to local optima; plateau-prone; step size sensitive since policy changes alter data distribution; gradient estimate scale depends on reward scale (normalize advantages) ([[RL Failure Modes and Debugging]]). Deterministic policy gradient: $\nabla_\theta J=\mathbb E[\nabla_\theta\mu_\theta(s)\nabla_aQ(s,a)\vert_{a=\mu(s)}]$ ([[DDPG TD3 and SAC]]). Natural gradient/trust region fixes step-size problems ([[Trust Region Methods]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| High-variance learning curves | MC returns | Gradient variance | Baseline, GAE, larger batch |
| Premature convergence | Entropy collapse | Policy entropy | Entropy bonus |
| Unstable steps | Large LR | KL between updates | PPO/TRPO |

## Links
Related: [[Stochastic Variational Inference]] (score-function estimator), [[RLHF]].
