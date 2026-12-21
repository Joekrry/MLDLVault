---
tags: [vision, multimodal, contrastive]
status: complete
---

# CLIP and Vision-Language Models

## CLIP
Radford et al. (2021): an image encoder and a text encoder trained on ~400M web image-text pairs with a symmetric **contrastive loss** over a batch of $N$ pairs: the $N\times N$ similarity matrix $S_{ij}=\frac{\langle f(x_i),g(t_j)\rangle}{\tau}$ (embeddings normalized, learned temperature $\tau$); cross-entropy over rows (image→text) and columns (text→image) with matched pairs on the diagonal ([[Ranking and Metric Learning Losses]]). Large batches (32k) provide many negatives.

## Zero-shot transfer
Classify by embedding class prompts ("a photo of a {label}") and choosing the highest similarity: no task-specific training; matches supervised ResNet-50 on ImageNet zero-shot and is notably robust to distribution shift. Prompt engineering and ensembling of templates helps; linear probes on CLIP features are strong. Limitations: weak on counting, spatial relations, fine-grained classes, compositionality (bag-of-words behavior), OCR-like details; biases from web data; typographic attacks.

## Successors and VLMs
OpenCLIP (open data/models), ALIGN (noisy larger data), SigLIP (sigmoid pairwise loss, batch-size insensitive), EVA-CLIP. **Generative VLMs**: connect a (frozen) vision encoder to an LLM via a projector or cross-attention (Flamingo, BLIP-2 Q-Former, LLaVA with linear/MLP projector + visual instruction tuning, GPT-4V-class models) for captioning, VQA, document and chart understanding ([[Multimodal Fusion]], [[Fine-tuning and Instruction Tuning]]). CLIP text encoders condition diffusion models ([[Latent Diffusion]]).

## Evaluation
Zero-shot accuracy across suites, retrieval recall@$k$ (image-text), VQA, hallucination of objects (POPE), compositional benchmarks (Winoground, SugarCrepe); data contamination ([[LLM Evaluation]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Wrong on relations/counting | Global-embedding bag-of-words | Compositional benchmarks | Hard negatives, fine-grained training |
| Prompt sensitivity | Text-encoder sensitivity | Template ablation | Ensembling |
| Biased associations | Web data | Subgroup tests | Mitigation, audits |
| VLM object hallucination | Language prior dominance | POPE-style checks | Grounded training, decoding |

## Links
Related: [[Self-Supervised Vision]], [[Vision Transformers]].
