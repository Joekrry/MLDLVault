---
tags: [trustworthy-ml, interpretability, attention]
status: complete
---

# Attention as Explanation Debate

## The question
Attention weights $\alpha$ over inputs are easy to visualize ([[Attention Mechanism]]). Do they **explain** model predictions, i.e. identify the inputs responsible for the output?

## Evidence against
Jain and Wallace (2019), "Attention is not Explanation": (1) attention weights correlate weakly with gradient-based and leave-one-out feature importance; (2) one can construct **very different attention distributions** that yield the same prediction (adversarial attention), so weights are not unique determinants. Additional issues: attention gives weights over **hidden states that already mix information** from other tokens through earlier layers (token identity is diffused across positions), multi-head and multi-layer composition, value-vector norms matter (a large weight on a small-norm value contributes little; Kobayashi et al. 2020), attention to special tokens ([CLS], separators) serves as a no-op sink.

## Evidence for / nuance
Wiegreffe and Pinter (2019), "Attention is not not Explanation": the claim depends on the definition of explanation; adversarial distributions found without training the model end to end are not equally "natural"; they test with learned adversarial models and show attention provides plausible (not necessarily exclusive) explanations. Attention can still be informative as one view of information routing, especially in single-layer, recurrent-attention models; **faithfulness vs plausibility** distinction ([[Interpretability Overview]]).

## Better alternatives for transformers
Attention rollout/flow (propagate through layers), gradient-weighted attention, **attribution with value norms**, input-attribution methods (IG, SHAP; [[Gradient-Based Attribution]], [[SHAP and Shapley Values]]), causal interventions such as **activation patching/attention knockout** that ablate heads or edges and measure output change ([[Mechanistic Interpretability]]).

## Practical advice
Do not present raw attention heatmaps as explanations of decisions; validate with interventions (mask high-attention tokens and check output change); use for exploratory analysis of head behavior (induction heads, syntactic heads).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Attention highlights irrelevant tokens | Sink tokens/other mechanisms | Value-norm weighting, ablation | Use attribution methods |
| Masking top-attended tokens changes nothing | Attention ≠ importance | Deletion test | Different explanation method |

## Links
Related: [[Self-Attention and Multi-Head Attention]], [[Transformer Failure Modes]].
