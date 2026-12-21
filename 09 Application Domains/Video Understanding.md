---
tags: [vision, video, temporal]
status: complete
---

# Video Understanding

## Data and challenges
Video adds time: $T\times H\times W\times3$. Cost grows linearly with frames; redundancy between frames; long-range temporal structure; large labeled datasets are expensive (Kinetics, Something-Something, AVA, Ego4D). Tasks: action recognition, temporal action localization, video captioning/QA, tracking, video prediction/generation.

## Architectures
- **Two-stream networks** (Simonyan and Zisserman 2014): RGB stream + optical-flow stream, late fusion.
- **3D CNNs:** C3D, **I3D** (inflate pretrained 2D ImageNet kernels into 3D by replicating over time), SlowFast (slow pathway at low frame rate for semantics, fast pathway at high rate for motion) ([[1D and 3D Convolutions and TCNs]]); (2+1)D factorized convolutions (spatial then temporal), TSM (temporal shift module: shift part of channels along time at near-zero cost).
- **Video transformers:** TimeSformer (divided space-time attention), ViViT, VideoSwin, MViT, VideoMAE (masked autoencoding with very high mask ratio, 90%) ([[Vision Transformers]], [[Attention Complexity and Efficient Attention]]).
- Video-language models: sample frames + LLM; video diffusion/world models ([[Latent Diffusion]]).

## Training considerations
Frame sampling (uniform, segment-based), clip length and stride, temporal augmentation (speed, jitter), multi-clip/multi-crop testing; memory-heavy so use gradient checkpointing and lower resolution.

## Dataset biases
Many action benchmarks are solvable from **static scene context** (e.g. "swimming" from water), so image models do well; temporal reasoning requires datasets where motion matters (Something-Something) ([[Spurious Correlations and Shortcut Learning]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Frame-shuffled input gives same accuracy | Model ignores temporal order | Shuffle test | Motion-sensitive data/models |
| OOM | Long clips | Memory | Subsample, factorize |
| Poor long-video understanding | Short clips | Length ablation | Memory, hierarchical models |

## Links
Related: [[Object Detection]], [[Self-Supervised Vision]].
