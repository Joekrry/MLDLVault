---
tags: [reinforcement-learning, hierarchical, options]
status: complete
---

# Hierarchical RL and Options

## Motivation
Long-horizon, sparse-reward tasks are hard for flat policies: credit assignment spans many steps and exploration is inefficient. **Temporal abstraction** lets the agent reason and explore with extended actions (skills), shortening the effective horizon, enabling reuse and transfer ([[Exploration versus Exploitation]]).

## Options framework
(Sutton, Precup, Singh 1999.) An **option** $o=(\mathcal I_o,\pi_o,\beta_o)$: initiation set, intra-option policy, termination probability. A high-level policy chooses among options (and primitive actions); the decision process becomes a **semi-Markov decision process** with variable durations; Bellman equations and Q-learning extend to SMDPs (discount by duration $\gamma^k$; [[Bellman Equations]], [[Q-Learning]]). **Option-critic** (Bacon et al. 2017) learns intra-option policies and terminations end to end by gradients (often collapsing to trivial or single-step options without regularization).

## Other formulations
- **Feudal/goal-conditioned:** manager sets goals (in latent or state space) for a worker; FeUdal Networks, **HIRO** (off-policy, goal relabeling), HAC; goal-conditioned policies with **hindsight experience replay** (relabel failed trajectories with achieved goals).
- **MAXQ** (task hierarchy decomposition), skill discovery without reward: DIAYN (maximize mutual information between skills and states, [[Mutual Information]]), VIC, subgoal discovery via bottleneck states.
- **LLM-based planners** producing sub-tasks executed by low-level policies ([[Tool Use and Agents]]).

## Challenges
Discovering useful hierarchies automatically is hard; non-stationarity of the low level from the high level's view (off-policy correction needed); options may degenerate; benefits shown mostly in specific long-horizon benchmarks; pretraining/skills from demonstrations often more practical ([[Imitation Learning and Inverse RL]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Options terminate every step | No termination cost | Option durations | Deliberation cost, regularization |
| High-level policy unstable | Moving low level | Training curves | Off-policy correction, freeze periodically |
| No benefit over flat policy | Easy task/poor skills | Flat baseline | Better skills, curricula |

## Links
Related: [[Curriculum Learning]], [[Model-Based RL]].
