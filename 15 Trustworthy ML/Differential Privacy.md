---
tags: [trustworthy-ml, privacy, differential-privacy]
status: complete
---

# Differential Privacy

## Definition
A randomized mechanism $\mathcal M$ is $(\varepsilon,\delta)$-differentially private if for all neighboring datasets $D,D'$ (differing in one individual's record) and all output sets $S$: $P[\mathcal M(D)\in S]\le e^\varepsilon P[\mathcal M(D')\in S]+\delta$ (Dwork et al. 2006). Smaller $\varepsilon$ means stronger privacy; $\delta$ is a small failure probability ($\ll1/n$). The output distribution barely changes when any single person's data is added/removed, bounding what an adversary (even with side information) can infer, including membership inference ([[Privacy Attacks]]). **Post-processing** cannot weaken DP; **composition**: privacy loss accumulates across queries.

## Mechanisms
Global sensitivity $\Delta f=\max_{D\sim D'}\lVert f(D)-f(D')\rVert$. **Laplace** mechanism: add $\text{Lap}(\Delta_1f/\varepsilon)$ noise gives $\varepsilon$-DP; **Gaussian** mechanism: add $\mathcal N(0,\sigma^2)$ with $\sigma\ge\Delta_2f\sqrt{2\ln(1.25/\delta)}/\varepsilon$ gives $(\varepsilon,\delta)$-DP (for $\varepsilon<1$); exponential mechanism for discrete selection; randomized response (local DP) ([[Common Continuous Distributions]]).

## DP-SGD
Abadi et al. (2016): for each minibatch, compute **per-example gradients**, **clip** each to norm $C$ (bounds sensitivity), average/sum, add Gaussian noise $\mathcal N(0,\sigma^2C^2I)$, step ([[Stochastic Gradient Descent]], [[Gradient Clipping]]). Privacy cost accumulates over steps; Poisson subsampling with rate $q$ **amplifies** privacy. **Privacy accounting:** moments accountant/Rényi DP (RDP) or $f$-DP/PRV accountants track $(\varepsilon,\delta)$ for given noise multiplier $\sigma$, $q$, steps $T$; typical reported $\varepsilon\in[1,10]$ (meaningfulness depends on $\delta$ and threat model).

## Utility and practice
DP degrades accuracy, especially for small datasets and large models; remedies: pretraining on public data then DP fine-tuning, large batch sizes, tuning clip norm, parameter-efficient fine-tuning ([[Parameter-Efficient Fine-Tuning]]), group normalization instead of BatchNorm (BN couples examples; [[Batch Normalization]]), augmentation multiplicity, per-layer clipping. Costs: per-example gradients (memory/time), hyperparameter tuning consumes privacy budget (or is done on public data). Also DP in federated learning (user-level DP; [[Federated Learning]]), synthetic data with DP ([[Synthetic Data]]), analytics (US Census).

## Cautions
$\varepsilon$ is an upper bound on worst-case leakage; large $\varepsilon$ gives little guarantee; unit of privacy (example vs user) must match the threat; implementation bugs (floating-point, unclipped paths) void guarantees; DP does not hide a population-level attribute or protect against misuse of aggregate conclusions.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Accuracy collapses | Noise too large for data size | $\sigma$, batch size | Larger batches, pretraining |
| $\varepsilon$ explodes | Too many steps | Accountant output | Fewer steps, higher noise |
| Guarantee at wrong granularity | Example-level DP, user contributes many records | Unit of privacy | User-level DP |

## Links
Related: [[Data Poisoning and Backdoors]], [[Trustworthy ML]].
