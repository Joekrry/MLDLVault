---
tags: [reinforcement-learning, actor-critic]
status: complete
---

# Actor-Critic Methods

## Structure
**Actor:** policy $\pi_\theta$. **Critic:** value estimate ($V_\phi$ or $Q_\phi$) used to compute low-variance, bootstrapped learning signals for the actor ([[Policy Gradient Theorem]], [[Temporal Difference Learning]]). Actor update: $\theta\leftarrow\theta+\alpha\,\hat A_t\nabla_\theta\ln\pi_\theta(a_t\mid s_t)$; critic update: regress $V_\phi(s_t)$ toward a TD or $\lambda$-return target. A form of generalized policy iteration ([[Dynamic Programming]]).

## Advantage estimation
One-step: $\hat A_t=\delta_t=r_t+\gamma V(s_{t+1})-V(s_t)$ (low variance, biased by critic error). $n$-step: sum of $n$ rewards plus bootstrapped value. **Generalized advantage estimation** (Schulman et al. 2016):
$$\hat A_t^{GAE(\gamma,\lambda)}=\sum_{l\ge0}(\gamma\lambda)^l\delta_{t+l},$$
an exponentially weighted mix interpolating one-step TD ($\lambda=0$, high bias, low variance) and Monte Carlo ($\lambda=1$, unbiased, high variance); $\lambda\approx0.95$ typical. Normalize advantages per batch.

## Algorithms
- **A2C/A3C** (Mnih et al. 2016): synchronous/asynchronous parallel workers, shared actor-critic network with entropy bonus; $n$-step returns.
- **PPO, TRPO** add constraints on policy change ([[Trust Region Methods]], [[Proximal Policy Optimization]]).
- **IMPALA/V-trace:** off-policy corrections for distributed actors.
- Continuous control: DDPG/TD3/SAC use $Q$-critics with off-policy replay ([[DDPG TD3 and SAC]]).

## Practice
Shared vs separate networks (shared can cause interference; separate more stable), value-loss coefficient, entropy coefficient, learning rates, gradient clipping, observation and reward normalization, many parallel environments for decorrelation.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Critic inaccurate | Poor value fit | Value loss, explained variance | More critic updates, normalization |
| Policy collapse | Large steps/entropy | KL, entropy | PPO clipping, entropy bonus |
| Instability | Actor-critic coupling | Loss curves | Separate networks, smaller LR |

## Links
Related: [[RLHF]], [[RL Failure Modes and Debugging]].
