---
tags: [nlp, alignment, reinforcement-learning]
status: complete
---

# RLHF

## Pipeline (Christiano et al. 2017; Ziegler et al. 2019; Ouyang et al. 2022, InstructGPT)
1. **SFT:** supervised fine-tuning on demonstrations gives reference policy $\pi_{ref}$ ([[Fine-tuning and Instruction Tuning]]).
2. **Reward model** from human preference comparisons ([[Reward Models and Preference Data]]).
3. **RL optimization** of the policy $\pi_\theta$ (the language model) against the reward with a **KL penalty** to $\pi_{ref}$:
$$\max_\theta\ \mathbb E_{x,\ y\sim\pi_\theta}\big[r_\phi(x,y)\big]-\beta\,\mathrm{KL}\big(\pi_\theta(\cdot\mid x)\Vert\pi_{ref}(\cdot\mid x)\big).$$
Equivalent to rewarding $r_\phi-\beta\ln\frac{\pi_\theta}{\pi_{ref}}$ per sample ([[KL Divergence]]). The optimum is $\pi^*\propto\pi_{ref}\exp(r/\beta)$.

## PPO
Proximal Policy Optimization (Schulman et al. 2017): clipped surrogate objective $\mathbb E\min\big(\rho_tA_t,\operatorname{clip}(\rho_t,1-\epsilon,1+\epsilon)A_t\big)$, $\rho_t=\frac{\pi_\theta}{\pi_{old}}$, with a learned value function and GAE advantages ([[Policy Gradient Methods]], [[Monte Carlo Estimation]]). Sequence treated as an episode with token-level actions, reward at the end (plus per-token KL). Requires four models in memory (policy, reference, reward, value): heavy and unstable.

## Variants
REINFORCE-style / RLOO and GRPO (group relative advantages from multiple samples per prompt, no value network), rejection sampling/best-of-$n$ fine-tuning, online DPO ([[Direct Preference Optimization and Variants]]). RL from verifiable rewards (math, code unit tests) replaces the learned reward for reasoning ([[Chain-of-Thought and Reasoning Models]]).

## Pitfalls
Reward hacking, mode collapse/lower output diversity, KL coefficient tuning, instability from high-variance advantage estimates, alignment tax on capabilities, sycophancy from preference data ([[Hallucination and Factuality]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Reward rises, quality falls | Overoptimization | Held-out human eval | Higher $\beta$, early stop |
| KL explodes/policy degenerates | Too large LR/clip | KL curve | Smaller steps |
| Diversity drops | Mode seeking | Entropy of outputs | Entropy bonus, KL |

## Links
Related: [[Fine-tuning and Instruction Tuning]], [[RL Failure Modes and Debugging]].
