---
tags: [paradigms, distillation, compression]
status: complete
---

# Knowledge Distillation

## Idea
Train a (usually smaller) **student** to mimic a **teacher**, transferring knowledge beyond hard labels (Hinton et al. 2015; Buciluă et al. 2006).

## Soft targets and temperature
Teacher logits $z^T$, student $z^S$; softened distributions $p_i=\frac{\exp(z_i/T)}{\sum_j\exp(z_j/T)}$. Loss: $\mathcal L=(1-\alpha)\,\text{CE}(y,\sigma(z^S))+\alpha T^2\,\mathrm{KL}\big(p^T_{(T)}\Vert p^S_{(T)}\big)$ ([[KL Divergence]]); the $T^2$ factor compensates gradient scaling. Soft targets convey **dark knowledge**: relative probabilities of wrong classes (similarity structure) provide a richer signal than one-hot labels, acting like data-dependent label smoothing ([[Label Smoothing]]).

## Variants
- **Feature/intermediate distillation:** match hidden activations or attention maps (FitNets, attention transfer, TinyBERT).
- **Relational distillation:** match pairwise similarities.
- **Self-distillation / born-again networks:** student same architecture as teacher; often improves accuracy; iterating.
- **Online/mutual distillation:** peers teach each other.
- **LLM distillation:** train on teacher-generated outputs (sequence-level), reasoning traces, logits; DistilBERT (MLM + cosine + KL); synthetic instruction data ([[Synthetic Data]], [[Fine-tuning and Instruction Tuning]], [[Chain-of-Thought and Reasoning Models]]).
- **Data-free distillation** (synthesized inputs); distillation of ensembles into a single model ([[Ensemble Diversity Theory]]).
- **Diffusion/flow distillation** to few-step samplers ([[Diffusion Models]]).

## Practice
Larger temperature when teacher is confident; use unlabeled data for distillation (teacher labels abundant data; [[Semi-Supervised Learning]]); student capacity gap: very large teacher-student gaps can hurt (use intermediate "teacher assistants"); a teacher trained with label smoothing yields poorer distillation (Müller et al. 2019). Evaluate student vs same-size model trained from scratch and vs teacher; consider latency and memory ([[Model Compression]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Student worse than scratch baseline | Poor temperature/α, capacity gap | Ablate $T,\alpha$ | Tune, assistant teacher |
| Inherits teacher biases/errors | Imitation | Error overlap | Mix hard labels |
| Teacher too confident | Overconfidence | Teacher calibration | Temperature scale teacher |

## Links
Related: [[Parameter-Efficient Fine-Tuning]], [[Transfer Learning and Fine-tuning]].
