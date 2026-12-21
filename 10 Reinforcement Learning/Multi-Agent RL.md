---
tags: [reinforcement-learning, multi-agent, game-theory]
status: complete
---

# Multi-Agent RL

## Setting
Several agents act in a shared environment: a **Markov game** $(\mathcal S,\{\mathcal A_i\},P,\{R_i\})$. Settings: **cooperative** (shared reward: team tasks), **competitive** (zero-sum: games), **mixed** (general-sum: negotiation, traffic). Partial observability is common (Dec-POMDP) ([[Markov Decision Processes]]).

## Core difficulties
- **Non-stationarity:** from each agent's view, the environment changes as others learn, violating the Markov assumption and invalidating convergence results of single-agent methods.
- **Credit assignment:** which agent's action caused the team reward?
- **Scalability:** joint action space grows exponentially with the number of agents.
- **Equilibria:** objective is not maximization but equilibrium concepts (Nash, correlated, Stackelberg); multiple equilibria; coordination problems.
- Exploration, communication, generalization to new partners (ad-hoc teamwork).

## Approaches
- **Independent learners** (independent Q-learning/PPO): simple baseline, often competitive but ignores non-stationarity.
- **Centralized training, decentralized execution (CTDE):** critics see global information during training; policies use local observations: MADDPG (centralized critics), COMA (counterfactual baseline for credit assignment), **MAPPO**.
- **Value decomposition (cooperative):** VDN ($Q_{tot}=\sum_iQ_i$), QMIX (monotonic mixing network so $\arg\max$ decomposes), QTRAN.
- **Self-play and populations:** train against copies/past versions: AlphaGo/AlphaZero, OpenAI Five, AlphaStar (league training with exploiters), fictitious play, PSRO; CFR and regret minimization for imperfect-information games (poker: Libratus, Pluribus) ([[Online Learning and Regret]]).
- **Communication learning** (CommNet, DIAL); opponent modeling; mean-field approximations for many agents; LLM-based multi-agent systems ([[Tool Use and Agents]]).

## Evaluation
Cross-play and population-play, exploitability (distance from Nash), robustness to unseen partners, per-agent returns; high variance and strong dependence on implementation ([[Reproducibility and Seed Variance]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Cycling policies | Non-transitive games | Win-rate matrices | Population methods |
| Lazy agent (free riding) | Credit assignment | Per-agent contribution | Counterfactual baselines |
| Poor generalization to new partners | Convention overfitting | Cross-play | Population diversity |

## Links
Related: [[Actor-Critic Methods]], [[Generative Adversarial Networks]] (two-player game).
