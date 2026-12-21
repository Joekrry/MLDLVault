---
tags: [reinforcement-learning, imitation, irl]
status: complete
---

# Imitation Learning and Inverse RL

Learn from expert demonstrations $\{(s,a)\}$ instead of reward signals.

## Behavior cloning (BC)
Supervised learning $\min_\theta\mathbb E_{(s,a)\sim\mathcal D_E}[-\ln\pi_\theta(a\mid s)]$ ([[Classification Loss Functions]], [[Regression Loss Functions]]). Simple and data-efficient to start. **Compounding errors:** small mistakes lead to states outside the expert distribution (covariate shift), where the policy is poorly trained; error grows **quadratically** with horizon, $O(\varepsilon T^2)$ (Ross and Bagnell 2010) ([[Dataset Shift Taxonomy]]). Multimodal experts need expressive action models (mixture density, diffusion policies, transformers; [[Diffusion Models]]).

## DAgger
Dataset Aggregation (Ross et al. 2011): run the current policy, query the expert for correct actions on visited states, aggregate and retrain; reduces error to linear in $T$. Requires an interactive expert.

## Inverse RL
Infer the **reward function** explaining expert behavior, then optimize a policy under it (ill-posed: many rewards fit). **Maximum-entropy IRL** (Ziebart 2008) models trajectories $P(\tau)\propto\exp(R_\psi(\tau))$ and matches feature expectations ([[Maximum Entropy Principle]]); requires solving RL in an inner loop. Rewards generalize better than policies across dynamics.

## Adversarial imitation
**GAIL** (Ho and Ermon 2016): train a discriminator to distinguish expert from policy state-action pairs; use its output as reward for RL (matches occupancy measures; related to JS divergence; [[Generative Adversarial Networks]], [[f-Divergences and Jensen-Shannon]]); AIRL, discriminator-actor-critic; sample-efficient off-policy variants. GAN training instabilities apply ([[GAN Training Failures]]).

## Related
Learning from preferences/human feedback ([[RLHF]], [[Reward Models and Preference Data]]); offline RL with BC regularization ([[Offline RL]]); demonstrations for hard exploration ([[Exploration versus Exploitation]]); LLM supervised fine-tuning is behavior cloning on text ([[Fine-tuning and Instruction Tuning]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Policy drifts off-distribution | Compounding error | Rollout vs demo states | DAgger, noise injection |
| Averages modes of multimodal expert | Unimodal regression | Action distribution | Mixture/diffusion/discrete policies |
| Inconsistent demonstrations | Expert variance | Demo analysis | Filter, condition on context |

## Links
Related: [[Markov Decision Processes]], [[Reward Shaping and Specification]].
