---
tags: [paradigms, few-shot, zero-shot]
status: complete
---

# Few-shot and Zero-shot Learning

## Few-shot
Learn new classes/tasks from $K$ labeled examples per class ($N$-way $K$-shot). Views:
- **Metric view:** embed examples; classify by distance to class prototypes or neighbors ([[Siamese and Prototypical Networks]], [[k-Nearest Neighbors]]).
- **Optimization view:** a learned initialization adapts with few gradient steps ([[Meta-Learning]]).
- **Transfer view:** pretrained features + linear probe or fine-tuning with strong regularization ([[Transfer Learning and Fine-tuning]]): a strong baseline.
- **In-context view:** large language/multimodal models condition on demonstrations in the prompt without weight updates ([[Prompting and In-Context Learning]]).
Evaluation: episodes sampled from held-out classes, mean accuracy with 95% confidence intervals over many episodes ([[Confidence Intervals for Metrics]]); report backbone and pretraining data.

## Zero-shot
Predict classes with **no labeled examples**, using auxiliary semantic information: attributes, class names/descriptions embedded in a shared space.
- **Attribute/embedding-based** (DeViSE, ALE): map images and class semantic vectors (word embeddings, attributes) into a common space; classify by nearest class embedding ([[Word Embeddings]]).
- **CLIP-style:** contrastive image-text pretraining; zero-shot classification by text prompts of class names ([[CLIP and Vision-Language Models]]).
- **LLM zero-shot:** instruction following ([[Fine-tuning and Instruction Tuning]]).
- **Generalized ZSL:** test on both seen and unseen classes; models are biased toward seen classes (calibrated stacking, generative approaches synthesizing unseen features).

## Pitfalls
Benchmark class leakage: ImageNet-pretrained backbones have seen "novel" classes (hubness, contamination); prompt sensitivity; calibration of confidence; hubness in high-dimensional embedding spaces; evaluation on easy splits.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Few-shot accuracy high variance | Small support sets | Episode variance | Many episodes, CIs |
| Unseen classes under-predicted (GZSL) | Seen-class bias | Seen vs unseen accuracy | Calibration |
| Prompt wording changes results | Text encoder sensitivity | Template ensemble | Prompt ensembling |

## Links
Related: [[Multimodal Fusion]], [[Embeddings and Representations]].
