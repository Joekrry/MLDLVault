---
tags: [nlp, alignment, preference]
status: complete
---

# Reward Models and Preference Data

## Preference data
Annotators compare two (or rank several) model responses to a prompt and mark the preferred one; pairs $(x,y_w,y_l)$. Cheaper and more consistent than writing demonstrations, capturing criteria hard to specify (helpfulness, tone, safety). Sources: human annotators, AI feedback (RLAIF, constitutional prompts), implicit signals (user edits, thumbs).

## Bradley-Terry model
Assume preference probability $P(y_w\succ y_l\mid x)=\sigma\big(r(x,y_w)-r(x,y_l)\big)$ for a scalar reward $r$. Fit a reward model $r_\phi$ (a language model with a scalar head on the final token) by maximizing the log-likelihood:
$$\mathcal L(\phi)=-\mathbb E_{(x,y_w,y_l)}\ln\sigma\big(r_\phi(x,y_w)-r_\phi(x,y_l)\big),$$
a logistic regression on reward differences ([[Logistic Regression]]); only differences are identifiable (rewards defined up to a per-prompt constant). Accuracy on held-out pairs is typically only 65–75% because annotators disagree.

## Problems
- **Label noise and disagreement:** inter-annotator agreement ~70–80%; heterogeneous preferences averaged into one scalar ([[Label Noise Diagnosis]]).
- **Biases:** length, formatting, sycophancy, confident tone, position (first answer preferred).
- **Reward hacking / overoptimization:** optimizing against a proxy reward increases proxy score while true quality eventually declines (Gao et al. 2023; [[Goodhart Law and Metric Gaming]]); mitigated by KL regularization to the reference model, reward ensembles, early stopping, fresh preference data.
- **Distribution shift:** reward model is accurate near the data it was trained on; the policy drifts off-distribution during RL.
- Process reward models score reasoning steps rather than outcomes ([[Chain-of-Thought and Reasoning Models]]).

## Evaluation
Pairwise accuracy, calibration of preference probabilities ([[Calibration]]), reward-bench-style evaluations, correlation with human judgments, downstream policy quality.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Policy outputs get longer | Length bias in reward | Reward vs length | Length control/normalization |
| High RM score, poor human rating | Overoptimization | Human spot checks | KL penalty, early stop |
| RM accuracy near chance | Noisy labels | Agreement stats | Better guidelines, filter |

## Links
Related: [[RLHF]], [[Direct Preference Optimization and Variants]].
