---
tags: [reinforcement-learning, continuous-control, off-policy]
status: complete
---

# DDPG, TD3 and SAC

Off-policy actor-critic methods for **continuous action** spaces, using replay buffers and $Q$-critics.

## DDPG
Deep deterministic policy gradient (Lillicrap et al. 2016): deterministic actor $\mu_\theta(s)$, critic $Q_\phi(s,a)$ trained by TD with target networks ($\theta',\phi'$ updated by Polyak averaging $\tau\approx0.005$): $y=r+\gamma Q_{\phi'}(s',\mu_{\theta'}(s'))$. Actor ascends the **deterministic policy gradient** $\nabla_\theta J=\mathbb E[\nabla_aQ_\phi(s,a)\vert_{a=\mu(s)}\nabla_\theta\mu_\theta(s)]$ (Silver et al. 2014; [[Policy Gradient Theorem]]). Exploration via added noise. Brittle: Q overestimation and hyperparameter sensitivity.

## TD3
Fujimoto et al. (2018): (1) **clipped double Q-learning**: two critics, target uses $\min(Q_{1},Q_{2})$ to counter overestimation ([[Q-Learning]]); (2) **delayed policy updates** (update actor/targets every 2 critic steps); (3) **target policy smoothing** (clipped noise added to target actions, regularizing the critic against sharp peaks).

## SAC
Haarnoja et al. (2018): **maximum-entropy RL**, $J=\mathbb E\sum_t[r_t+\alpha\mathcal H(\pi(\cdot\mid s_t))]$: stochastic actor (squashed Gaussian), soft Bellman backup $y=r+\gamma\big(\min_iQ_i(s',a')-\alpha\ln\pi(a'\mid s')\big)$, actor loss $\mathbb E[\alpha\ln\pi(a\mid s)-\min_iQ_i(s,a)]$ with reparameterized actions ([[Sampling Methods]]); temperature $\alpha$ tuned automatically to target entropy. Benefits: better exploration, robustness, sample efficiency, stable across seeds; the optimal policy $\pi\propto\exp(Q/\alpha)$ ([[Energy-Based Models]], [[Maximum Entropy Principle]]).

## Practice
High replay ratios (update-to-data) increase sample efficiency but risk overestimation and loss of plasticity (resets, normalization help); action scaling/squashing; observation normalization; reward scale interacts with $\alpha$; evaluation without exploration noise; distributional critics, REDQ (ensembles).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Q-value overestimation, collapse | Max bias, bootstrapping | Q vs MC returns | Clipped double Q, smaller LR |
| Policy stuck at action bounds | Bad scaling/saturation | Action histogram | Squash, rescale |
| Poor exploration | Noise too small/entropy low | Visitation | Tune $\alpha$/noise |
| Unstable at high replay ratio | Plasticity loss | Dormant neurons | Resets, normalization |

## Links
Related: [[DQN and Extensions]], [[Actor-Critic Methods]].
