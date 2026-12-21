---
tags: [nlp, alignment, preference-optimization]
status: complete
---

# Direct Preference Optimization and Variants

## Derivation
The KL-regularized RLHF objective has the closed-form optimum $\pi^*(y\mid x)=\frac1{Z(x)}\pi_{ref}(y\mid x)\exp\big(\frac1\beta r(x,y)\big)$ ([[RLHF]]). Invert: $r(x,y)=\beta\ln\frac{\pi^*(y\mid x)}{\pi_{ref}(y\mid x)}+\beta\ln Z(x)$. Substituting into the Bradley-Terry likelihood, the partition term cancels in reward differences, giving the **DPO loss** (Rafailov et al. 2023):
$$\mathcal L_{DPO}=-\mathbb E\Big[\ln\sigma\Big(\beta\ln\frac{\pi_\theta(y_w\mid x)}{\pi_{ref}(y_w\mid x)}-\beta\ln\frac{\pi_\theta(y_l\mid x)}{\pi_{ref}(y_l\mid x)}\Big)\Big].$$
A supervised, classification-style loss on preference pairs: no reward model, no sampling or RL loop, only policy and a frozen reference. The implicit reward is $\beta\ln(\pi_\theta/\pi_{ref})$.

## Variants
| Method | Change |
|---|---|
| IPO | Squared-error objective avoiding overfitting to deterministic preferences |
| KTO | Uses binary good/bad labels via prospect-theory-inspired utility |
| ORPO / SimPO | Reference-free (length-normalized average log-probability margin) |
| cDPO, robust DPO | Label-noise robustness |
| Online/iterative DPO | Sample from the current policy, label with RM or judge, repeat |
| Step-DPO | Step-level preferences for reasoning |

## Comparison with RLHF
DPO is simpler, cheaper and more stable, with comparable results on many benchmarks; but it is **offline** (limited by the support of the preference data), can reduce likelihood of *both* chosen and rejected responses, shows length/verbosity bias, and may underperform online RL on reasoning and harder tasks (Xu et al. 2024; Ivison et al. 2024). The data distribution mismatch (off-policy) matters; on-policy data helps.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Chosen-response likelihood falls | Loss only enforces margin | Log-probs of chosen | Add SFT term, regularizers |
| Verbose outputs | Length exploitation | Length distribution | Length normalization (SimPO) |
| Overfits preference noise | Deterministic label assumption | Validation margin | IPO/cDPO, early stop |

## Links
Related: [[Reward Models and Preference Data]], [[Fine-tuning and Instruction Tuning]].
