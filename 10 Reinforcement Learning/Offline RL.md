---
tags: [reinforcement-learning, offline, batch]
aliases: [Offline Reinforcement Learning]
status: complete
---

# Offline RL

## Setting
Learn a policy from a **fixed dataset** $\mathcal D$ of transitions collected by (unknown) behavior policies, with no further environment interaction (batch RL). Valuable when exploration is costly or unsafe (healthcare, robotics, recommendation, dialogue) ([[Offline versus Online Evaluation]]).

## Core problem: distribution shift
Standard off-policy algorithms query $Q(s',a')$ for actions $a'$ not in the dataset (**out-of-distribution actions**); the max operator in the Bellman backup exploits positive approximation errors, and without environment feedback to correct them, errors compound: Q-values blow up and the policy picks erroneously "good" OOD actions ([[Function Approximation and the Deadly Triad]], [[Q-Learning]]). Importance-sampling alternatives have exponential variance in horizon ([[Monte Carlo Methods in RL]]).

## Approaches
| Family | Idea | Methods |
|---|---|---|
| **Policy constraint** | Keep the learned policy near the behavior policy | BCQ (generative model of actions), BEAR, TD3+BC (add behavior-cloning term, simple and strong) |
| **Value pessimism / conservatism** | Lower-bound Q-values of OOD actions | **CQL** (Kumar et al. 2020): add regularizer $\alpha(\mathbb E_{s,a\sim\mu}Q-\mathbb E_{(s,a)\sim\mathcal D}Q)$ pushing down Q on policy actions and up on dataset actions |
| **Implicit/in-sample** | Never evaluate OOD actions | **IQL** (Kostrikov et al. 2022): learn $V$ by expectile regression on dataset actions, then advantage-weighted policy extraction |
| **Model-based pessimism** | Penalize rewards by model uncertainty | MOPO, MOReL ([[Model-Based RL]]) |
| **Sequence modeling** | Condition a transformer on returns-to-go | Decision Transformer ([[Decoder-only Transformers]]) |
| **Behavior cloning variants** | Filter or weight demonstrations | %BC ([[Imitation Learning and Inverse RL]]) |

## Practice and evaluation
Dataset quality/coverage determines achievable performance (D4RL benchmark: random, medium, expert, replay, mixed); hyperparameter selection without online evaluation is hard (off-policy evaluation noisy; need conservative choices and validation criteria); compare with behavior cloning baselines.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Q-values explode | OOD action exploitation | Q on policy vs dataset actions | Conservatism, constraints |
| Policy worse than behavior | Extrapolation error | Return vs dataset | Stronger regularization |
| Hyperparameter sensitivity | No online validation | Cross-method agreement | Conservative defaults, OPE |

## Links
Related: [[Bias in Recommender Feedback]], [[Reward Models and Preference Data]].
