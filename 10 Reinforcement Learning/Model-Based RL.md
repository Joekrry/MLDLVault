---
tags: [reinforcement-learning, model-based, planning]
status: complete
---

# Model-Based RL

Learn (or use) a model of the environment $\hat P(s'\mid s,a),\hat R(s,a)$ and use it for planning or generating training data. Potentially far more **sample efficient** than model-free methods, but model errors compound.

## Uses of a model
- **Dyna** (Sutton 1990): interleave real experience with simulated transitions from the learned model for value/policy updates ([[Q-Learning]], [[Dynamic Programming]]).
- **Planning at decision time:** model-predictive control (MPC): optimize an action sequence over a horizon in the model, execute the first action, replan (random shooting, CEM, MPPI) (PETS: probabilistic ensembles with trajectory sampling).
- **Search:** Monte Carlo tree search with a model or simulator (AlphaGo/AlphaZero).
- **Policy learning through the model:** backpropagate through differentiable dynamics (SVG, Dreamer).

## Algorithms
| Method | Idea |
|---|---|
| **MBPO** (Janner et al. 2019) | Short model rollouts branched from real states feed an off-policy learner (SAC); short horizons limit compounding error ([[DDPG TD3 and SAC]]) |
| **PETS** | Ensemble of probabilistic neural dynamics models + MPC; ensembles separate epistemic from aleatoric uncertainty ([[Bayesian Neural Networks]]) |
| **Dreamer** (Hafner et al.) | Learn a latent world model (RSSM, recurrent state-space model with VAE-style objective; [[Variational Autoencoders]]), train actor-critic purely on imagined latent rollouts |
| **MuZero** (Schrittwieser et al. 2020) | Learn a latent model that predicts only what planning needs (reward, value, policy) and plan with MCTS; no reconstruction; superhuman Atari/Go/chess without known rules |
| **World models for LLM/agents/robotics** | Video prediction as simulators ([[Diffusion Models]]) |

## Challenges
**Model bias/compounding error:** rollouts drift off the data distribution; the policy exploits model errors (optimization against an imperfect simulator is like adversarial examples). Mitigations: short rollouts, ensembles and uncertainty penalties (MOPO; [[Offline RL]]), model-based value expansion, training the model for decision-relevant quality (value-equivalent models). High-dimensional observations need representation learning ([[Self-Supervised Vision]]). Partial observability and stochasticity.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Good in model, poor in env | Model exploitation | Model vs real returns | Short rollouts, ensembles, penalties |
| Model overfit early | Little data | Validation error | Regularization, ensembles |
| Slow planning | Search cost | Latency | Learned policy prior |

## Links
Related: [[Markov Decision Processes]], [[Sim-to-Real Transfer]].
