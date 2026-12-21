---
tags: [vision, tasks]
status: complete
---

# Other Vision Tasks

## Pose estimation
Locate keypoints (joints, facial landmarks). **Top-down** (detect people, then single-person pose per crop: HRNet) versus **bottom-up** (detect all keypoints, group with part affinity fields: OpenPose). Heatmap regression (Gaussian peak per keypoint) outperforms direct coordinate regression for localization; metrics: PCK, OKS-based AP (COCO keypoints). 3D pose from monocular video via lifting; SMPL body models.

## OCR and document understanding
Pipeline: text detection (DBNet, CRAFT), recognition (CRNN with CTC loss; attention/transformer decoders such as TrOCR; [[Speech Recognition]] shares CTC), layout analysis. End-to-end document models (LayoutLM, Donut, multimodal LLMs) read forms, tables and charts; metrics: character/word error rate, edit distance, field-level $F_1$. Challenges: handwriting, low resolution, complex layouts, multilingual scripts.

## Depth estimation
Monocular depth: predict per-pixel depth from one image. Ill-posed (scale ambiguity); supervised with LiDAR or self-supervised via view synthesis between frames (Monodepth2: photometric reprojection loss + smoothness). Scale-invariant losses (Eigen et al. 2014); zero-shot relative-depth models (MiDaS, Depth Anything) trained on mixed datasets. Metrics: AbsRel, RMSE, $\delta<1.25$.

## Others
Optical flow (RAFT: all-pairs correlation volume + iterative GRU updates), image super-resolution/denoising/inpainting (CNNs, GANs, diffusion; [[Generative Adversarial Networks]], [[Diffusion Models]]), face recognition (metric learning with ArcFace-type margin losses, [[Ranking and Metric Learning Losses]]), image retrieval, visual tracking, anomaly detection in manufacturing, medical imaging (class imbalance, small data, domain shift; [[U-Net]]), remote sensing.

## Cross-cutting issues
Annotation cost, domain shift between datasets and deployment ([[Distribution Shift Detection]]), fairness (face recognition performance gaps across demographics; [[Subgroup Performance Gaps]]), evaluation protocol differences, privacy.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Keypoints jitter/swap left-right | Occlusion, symmetry | Per-joint error | Temporal smoothing, context |
| OCR fails on unusual fonts/layout | Domain gap | Error by script/layout | Augment, fine-tune |
| Depth scale errors | Ambiguity | Scale-aligned vs absolute metrics | Metric depth training |

## Links
Related: [[Semantic and Instance Segmentation]], [[Object Detection]].
