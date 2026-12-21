---
tags: [trustworthy-ml, interpretability, concepts]
status: complete
---

# Concept-Based Explanations

Explain models using **human-meaningful concepts** (stripes, "wheel", "medical history") rather than pixels or raw features.

## TCAV
Testing with Concept Activation Vectors (Kim et al. 2018): collect examples of a concept and random counterexamples; train a linear classifier in a layer's activation space; its normal vector is the **concept activation vector** $v_C$. Sensitivity of class $k$ to concept $C$: directional derivative $S_{C,k,l}(x)=\nabla h_{l,k}(f_l(x))\cdot v_C^l$. **TCAV score** = fraction of class-$k$ inputs with positive sensitivity; test significance against random CAVs with t-tests. Gives global, quantitative answers ("is 'stripes' important to 'zebra'?") and detects bias (e.g. gender concepts in "doctor"). Limits: need concept examples; linear separability assumption; layer choice; CAV quality depends on probe set ([[Representation Probing]]).

## Concept bottleneck models
Koh et al. (2020): predict **concepts** $c=g(x)$ (annotated attributes), then label from concepts $y=h(c)$: the prediction is explained by the concept values, and experts can **intervene** (correct a mispredicted concept at test time to change the output). Requires concept annotations; trade-off in accuracy when concepts are incomplete; concept leakage through soft concept probabilities (joint training lets the bottleneck encode extra information). Variants: post-hoc CBMs using language models and CLIP to define concepts (label-free CBMs), concept embedding models.

## Other approaches
Automated concept discovery (ACE: segment and cluster image patches), network dissection (units aligned with labeled concepts), prototype-based models (ProtoPNet: "this looks like that"), natural-language neuron descriptions, SAE features as concepts ([[Mechanistic Interpretability]]), counterfactual explanations (minimal change to flip a prediction; recourse).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Concept not learned linearly | Nonlinear encoding | CAV accuracy | Nonlinear concept probes |
| CBM accuracy drop | Incomplete concept set | Compare to black box | Residual channel, more concepts |
| Spurious concept (correlated with another) | Dataset confounding | Concept correlations | Balanced concept data |

## Links
Related: [[Interpretability Overview]], [[Multimodal Fusion]], [[CLIP and Vision-Language Models]].
