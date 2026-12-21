---
tags: [multimodal, fusion]
status: complete
---

# Multimodal Fusion

Combine information from several modalities (text, image, audio, video, tabular, sensors).

## Strategies
| Strategy | Description | Pros/cons |
|---|---|---|
| **Early fusion** | Concatenate raw inputs or low-level features into one model | Captures low-level interactions; needs alignment, large input |
| **Late fusion** | Separate unimodal models, combine predictions (averaging, stacking; [[Stacking and Blending]]) | Modular, robust to missing modalities; misses cross-modal interaction |
| **Intermediate/joint** | Fuse learned representations (concatenation + MLP, gated/bilinear/tensor fusion, FiLM conditioning) | Flexible |
| **Cross-attention** | One modality's tokens query another's (Flamingo, Perceiver); or a unified token sequence in one transformer ([[Self-Attention and Multi-Head Attention]]) | Powerful; costly, data-hungry |
| **Contrastive alignment** | Separate encoders into a shared space ([[CLIP and Vision-Language Models]]) | Zero-shot retrieval; weak joint reasoning |
| **Adapter bridging** | Frozen unimodal encoders + learned connector into an LLM ([[Parameter-Efficient Fine-Tuning]]) | Efficient |

## Challenges
- **Modality dominance/imbalance:** the model leans on the easiest modality (often text), undertraining others (gradient modulation, modality dropout).
- **Missing modalities** at test time: train with modality dropout; late fusion is more robust.
- **Alignment and synchronization** (audio-video timing), differing sampling rates and noise.
- **Shortcuts:** language priors in VQA answer without looking at the image ([[Spurious Correlations and Shortcut Learning]]).
- **Evaluation:** report unimodal ablations to show each modality contributes.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Multimodal no better than unimodal | Modality dominance, noisy fusion | Unimodal baselines | Balanced training, modality dropout |
| Fails when a modality is absent | Co-adaptation | Test with dropped modality | Dropout during training |
| Hallucinated visual content | Language prior | Grounding test | Grounded training |

## Links
Related: [[Deep Learning for Tabular Data]], [[Embeddings and Representations]].
