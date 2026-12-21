---
tags: [reinforcement-learning, deep-rl, value-based]
status: complete
---

# DQN and Extensions

## DQN
Mnih et al. (2015): Q-learning with a deep network $Q_\theta(s,a)$ over high-dimensional inputs (Atari pixels, frame stack of 4). Loss $\mathbb E_{(s,a,r,s')\sim\mathcal D}\big[(r+\gamma\max_{a'}Q_{\theta^-}(s',a')-Q_\theta(s,a))^2\big]$ with two stabilizers against the deadly triad ([[Function Approximation and the Deadly Triad]]):
- **Experience replay:** store transitions in a buffer and sample minibatches uniformly, breaking temporal correlation and reusing data.
- **Target network:** $\theta^-$ is a periodically copied (or Polyak-averaged) lagged copy of $\theta$, making targets quasi-stationary.
Also reward clipping, Huber loss, $\varepsilon$-greedy decay, RMSProp/Adam.

## Extensions (Rainbow combines them; Hessel et al. 2018)
| Extension | Idea |
|---|---|
| **Double DQN** | Select action with online net, evaluate with target net: reduces overestimation ([[Q-Learning]]) |
| **Dueling** | Separate value $V(s)$ and advantage $A(s,a)$ streams: $Q=V+A-\overline A$ |
| **Prioritized replay** | Sample transitions proportional to $\lvert\delta\rvert^\alpha$, with importance-sampling correction |
| **Multi-step returns** | $n$-step targets, faster credit propagation |
| **Distributional RL (C51, QR-DQN)** | Learn the return distribution $Z(s,a)$, not just its mean |
| **Noisy nets** | Parametric noise for exploration |
Others: R2D2 (recurrent), Ape-X (distributed), Agent57, BBF/sample-efficient variants with high replay ratios and resets.

## Practice
Large buffers (1M), update-to-data ratio, target update frequency, learning rate, reward scaling matter; high seed variance ([[Reproducibility and Seed Variance]]); discrete actions only (continuous: [[DDPG TD3 and SAC]]). Plasticity loss: periodic resets help.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Divergence | Triad, too-fast target updates | Q magnitude | Slower targets, Huber loss, clipping |
| No learning | Sparse reward/exploration | Return curve | Exploration bonus ([[Exploration versus Exploitation]]) |
| Overestimation | Max bias | Q vs actual returns | Double DQN |
| Stale buffer data | Off-policy mismatch | Buffer age | Smaller buffer |

## Links
Related: [[Temporal Difference Learning]], [[Dead ReLUs and Saturated Units]] (dormant neurons in RL).
