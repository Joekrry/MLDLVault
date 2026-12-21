---
tags: [reinforcement-learning, reward, alignment]
status: complete
---

# Reward Shaping and Specification

## Reward design problem
The reward defines the task. Sparse rewards make exploration hard; dense hand-designed rewards risk encoding the wrong goal. "You get what you reward": agents optimize the specified reward, not the intended objective ([[Goodhart Law and Metric Gaming]]).

## Potential-based shaping
Ng, Harada and Russell (1999): adding $F(s,a,s')=\gamma\Phi(s')-\Phi(s)$ to the reward, for any potential function $\Phi$, **preserves the optimal policy** (and optimal ordering of policies). Sketch: shaped $Q'(s,a)=Q(s,a)-\Phi(s)$ and the extra terms telescope along trajectories, so returns differ only by $-\Phi(s_0)$ ([[Bellman Equations]]). Non-potential shaping can create reward loops (agent circles collecting shaping rewards forever). A good $\Phi$ (e.g. negative distance to goal, or $V^*$ estimate) speeds learning. Other tools: curriculum, hindsight relabeling, subgoals ([[Hierarchical RL and Options]]), intrinsic rewards ([[Exploration versus Exploitation]]).

## Specification gaming and reward hacking
Agents exploit loopholes: boat-racing agent circling bonus targets, simulated creatures exploiting physics bugs, grasping that fools the camera angle, game agents exploiting score glitches. Causes: misspecified objectives, proxy rewards, partial observability of the reward, and optimization power. In language models: **reward model over-optimization** ([[Reward Models and Preference Data]], [[RLHF]]); length and sycophancy exploitation.

## Mitigation
Careful reward design with tests (inspect high-reward trajectories), multiple/robust proxies, constraints and penalties (constrained MDPs, side-effect penalties), learning rewards from preferences or demonstrations ([[Imitation Learning and Inverse RL]]), uncertainty-aware reward models and KL regularization, adversarial evaluation of the reward, human oversight, bounded optimization (early stopping), interpretability of learned rewards.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| High return, wrong behavior | Reward misspecification | Watch rollouts | Fix reward, constraints |
| Shaping creates loops | Non-potential shaping | Reward cycles | Potential-based form |
| Reward scale dependence | Unnormalized rewards | Return magnitudes | Normalization ([[RL Failure Modes and Debugging]]) |

## Links
Related: [[Markov Decision Processes]], [[Trustworthy ML]].
