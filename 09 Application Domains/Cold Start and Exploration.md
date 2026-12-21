---
tags: [recsys, bandits, exploration]
status: complete
---

# Cold Start and Exploration

## Cold start
New users/items lack interactions, so collaborative signals are missing. Remedies: **content-based features** (text/image embeddings, metadata, onboarding questions), hybrid models (features + latent factors, feature towers in [[Two-Tower and Retrieval Models]]), popularity/trending priors, transfer from related domains, meta-learning for fast adaptation ([[Meta-Learning]]), and **active exploration** to gather feedback.

## Multi-armed bandits
Exploration-exploitation trade-off: pick an arm (item), observe reward, minimize regret ([[Online Learning and Regret]]).
- **$\varepsilon$-greedy:** explore uniformly with probability $\varepsilon$.
- **UCB:** choose $\arg\max_a\hat\mu_a+\sqrt{2\ln t/n_a}$, optimism under uncertainty; regret $O(\sqrt{KT\ln T})$ ([[Concentration Inequalities]]).
- **Thompson sampling:** sample parameters from the posterior and act greedily; Bernoulli arms with Beta priors draw $\theta_a\sim\text{Beta}(\alpha_a,\beta_a)$ and play the largest ([[Bayes Theorem and Conjugate Priors]]). Strong in practice.
- **Contextual bandits:** reward depends on context $x$; LinUCB (linear reward model with confidence ellipsoids), linear/neural Thompson sampling.

## Practice
Exploration costs short-term engagement (use guardrails); delayed and noisy rewards; non-stationarity (discounting, sliding windows); batch updates; log propensities so offline evaluation is possible later ([[Bias in Recommender Feedback]]); combine with RL for long-term value.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Never finds better items | Insufficient exploration | Item exposure distribution | Raise exploration, UCB/TS |
| Over-exploration hurts metrics | Too much randomization | Online metric | Anneal, guardrails |
| Non-stationarity breaks estimates | Preference drift | Reward over time | Discounting, windows |

## Links
Related: [[Collaborative Filtering and Matrix Factorization]], [[Bayesian Optimization]].
