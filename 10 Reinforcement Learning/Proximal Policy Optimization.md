---
tags: [reinforcement-learning, ppo]
status: complete
---

# Proximal Policy Optimization

## Clipped objective
With probability ratio $\rho_t(\theta)=\frac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{old}}(a_t\mid s_t)}$ and advantage $\hat A_t$ (GAE; [[Actor-Critic Methods]]):
$$L^{CLIP}(\theta)=\mathbb E_t\Big[\min\big(\rho_t\hat A_t,\ \operatorname{clip}(\rho_t,1-\epsilon,1+\epsilon)\hat A_t\big)\Big],\quad\epsilon\approx0.2.$$
When $\hat A>0$, the objective stops increasing once $\rho>1+\epsilon$; when $\hat A<0$, once $\rho<1-\epsilon$: a pessimistic bound that removes the incentive to move the policy far from the data-collecting policy, a first-order surrogate for the trust region ([[Trust Region Methods]]; Schulman et al. 2017). The full loss adds a value-function loss and entropy bonus: $L=L^{CLIP}-c_1(V_\theta-V^{targ})^2+c_2H[\pi_\theta]$.

## Algorithm
Collect $N$ parallel environments × $T$ steps with $\pi_{old}$; compute GAE advantages; run $K$ epochs (typically 3–10) of minibatch SGD/Adam on the same batch; repeat. Reuses data several times (more sample efficient than vanilla policy gradient), simple, robust: the default for many applications (robotics, games, RLHF; [[RLHF]]).

## Implementation details that matter
Engstrom et al. (2020) and Huang et al. (2022) ("37 implementation details") showed that performance depends heavily on: advantage normalization per minibatch; observation and reward normalization/clipping; orthogonal initialization with small final-layer scale; learning-rate annealing; value-function clipping (disputed benefit); separate actor/critic networks or careful sharing; gradient-norm clipping (0.5); Adam $\epsilon=10^{-5}$; handling truncation vs termination; an optional early stop of the update epochs when the KL to the old policy exceeds a threshold (used in some implementations, not part of the baseline-faithful list in Huang et al.). Clipping does not strictly enforce a trust region: ratios can exceed the clip range, so monitor KL and clip fraction ([[Activation and Gradient Monitoring]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Policy collapse | LR too high/too many epochs | KL, clip fraction | Fewer epochs, smaller LR |
| Value function lags | Poor critic training | Explained variance | Larger value LR, normalization |
| Entropy collapse | Weak entropy bonus | Entropy | Increase $c_2$ |
| Seed sensitivity | Implementation details | Compare to reference | Match standard settings ([[RL Failure Modes and Debugging]]) |

## Links
Related: [[Policy Gradient Theorem]], [[Direct Preference Optimization and Variants]].
