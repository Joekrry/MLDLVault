---
tags: [diagnostics, reinforcement-learning, failure-modes]
status: complete
---

# RL Failure Modes and Debugging

## Common failures
| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Reward bugs / misspecification** | Reward function does not encode the intended goal; agent exploits loopholes (specification gaming) | Watch rollouts; inspect high-reward episodes | Fix reward, constraints, human review ([[Goodhart Law and Metric Gaming]]) |
| **Sparse reward / exploration failure** | Never reaches rewarding states | Return stays at baseline; state coverage | Reward shaping (potential-based), curiosity, demonstrations, curricula |
| **Instability / divergence** | Bootstrapping + off-policy + function approximation ("deadly triad"), overestimation | Q-values growing unboundedly; loss spikes | Target networks, double Q-learning, smaller LR, gradient clipping, normalization |
| **High variance gradients** | Monte Carlo returns | Return and gradient variance | Baselines, GAE, larger batches ([[Monte Carlo Estimation]]) |
| **Policy collapse / entropy collapse** | Premature determinism | Entropy of policy falls to ~0 early | Entropy bonus, KL/trust region |
| **Catastrophic forgetting / non-stationarity** | Data distribution shifts as policy changes | Performance oscillates | Replay buffers, slower updates |
| **Seed sensitivity** | Large variance across seeds (Henderson et al. 2018) | Many seeds (≥5–10), report intervals | Report distributions, statistical tests ([[Reproducibility and Seed Variance]]) |
| **Implementation details dominate** | Reward/observation normalization, advantage normalization, clipping, network init, learning-rate annealing (Engstrom et al. 2020, Huang et al. 2022) | Compare with reference implementation | Match known-good settings |
| **Hyperparameter sensitivity** | $\gamma$, GAE $\lambda$, entropy coefficient, LR | Sweeps | Tune with equal budgets |
| **Off-policy evaluation unreliability** | Importance weights | Variance of weights | Doubly robust, careful validation ([[Offline versus Online Evaluation]]) |
| **Sim-to-real gap** | Simulator mismatch | Real vs sim performance | Domain randomization |

## Debugging procedure
1. Start with a trivial environment known solvable (e.g. CartPole/bandit); verify the agent learns.
2. Unit-test components: reward function, termination handling (time-limit truncation vs true terminal), observation/action scaling, advantage computation, discounting.
3. Overfit one episode / fixed small environment.
4. Log: episode return and length, policy entropy, value loss and value-prediction vs return, KL to old policy, gradient norm, clipping fraction, Q-value magnitudes ([[Activation and Gradient Monitoring]]).
5. Compare to a reference implementation; ablate one detail at a time ([[Ablation Studies]]).
6. Evaluate deterministically in separate evaluation episodes over many seeds.

## Links
Related: [[RLHF]], [[Training Debugging Playbook]].
