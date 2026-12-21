---
tags: [trustworthy-ml, safety, alignment]
status: complete
---

# AI Safety and Alignment Basics

## Scope
Ensuring AI systems behave as intended and avoid harm, from near-term reliability and misuse to long-term concerns about highly capable systems. Overlaps with robustness, interpretability, fairness and security ([[Trustworthy ML]]).

## Core problems
- **Specification:** objectives are hard to write completely; proxies get gamed (**reward hacking/specification gaming**; [[Reward Shaping and Specification]], [[Goodhart Law and Metric Gaming]]). Outer alignment (is the objective right?) vs inner alignment (does the learned system pursue it? goal misgeneralization, deceptive behavior).
- **Robustness and distribution shift:** failures out of distribution ([[Overconfidence and OOD Behavior]], [[Adversarial Examples]]).
- **Oversight and evaluation:** supervising systems that exceed human ability on a task: scalable oversight (debate, recursive reward modeling, AI-assisted evaluation), weak-to-strong generalization experiments, evaluating without ground truth ([[Reward Models and Preference Data]]).
- **Interpretability for assurance:** understanding internals to detect hidden objectives or unsafe behavior ([[Mechanistic Interpretability]]).
- **Misuse and security:** jailbreaks, prompt injection, dual-use capabilities (cyber, bio), data poisoning ([[Data Poisoning and Backdoors]], [[Tool Use and Agents]]).
- **Agentic risks:** power-seeking and instrumental convergence arguments, side effects, deceptive alignment, autonomy with tool access.

## Techniques in practice
Preference-based post-training ([[RLHF]], [[Direct Preference Optimization and Variants]]), constitutional AI / RLAIF (model critiques against written principles), safety fine-tuning and refusal training (note: can be eroded by further fine-tuning; [[LLM Fine-tuning Failure Modes]]), adversarial **red-teaming** (human and automated), capability and dangerous-capability evaluations, monitoring and anomaly detection in deployment ([[Production Degradation]]), sandboxing, least-privilege tool permissions, human-in-the-loop checkpoints, staged release and incident response, model cards and documentation ([[Dataset Documentation and Versioning]]).

## Evaluation challenges
Absence of failures is not proof of safety; benchmarks saturate and can be gamed or contaminated ([[LLM Evaluation]]); need threat models, coverage metrics, and worst-case rather than average-case analysis; sleeper-agent results show safety training may not remove hidden behaviors; governance and regulation (risk-based frameworks) complement technical work.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Aligned on tests, unsafe under novel prompts | Narrow safety training | Red-team coverage | Broader adversarial data |
| Reward model exploited | Proxy gaming | Human spot checks | KL, better RMs |
| Safety erodes after fine-tuning | Catastrophic forgetting | Safety eval post-FT | Mix safety data, monitor |

## Links
Related: [[Hallucination and Factuality]], [[Uncertainty Quantification]].
