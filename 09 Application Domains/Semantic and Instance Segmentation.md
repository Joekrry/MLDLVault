---
tags: [vision, segmentation]
status: complete
---

# Semantic and Instance Segmentation

## Task variants
- **Semantic:** label every pixel with a class (no instance identity).
- **Instance:** detect each object and give its pixel mask.
- **Panoptic:** unify both: each pixel gets a class and, for "things", an instance ID (Kirillov et al. 2019), scored by panoptic quality PQ $=$ SQ × RQ.

## Semantic segmentation models
**FCN** (Long et al. 2015): replace fully connected layers with convolutions, upsample coarse score maps with transposed convolutions and skip fusion ([[Transposed Convolution and Upsampling]]). **U-Net** encoder-decoder with skips ([[U-Net]]); **DeepLab** (atrous/dilated convolutions to keep resolution, atrous spatial pyramid pooling for multi-scale context, CRF refinement in v1/v2); PSPNet pyramid pooling; HRNet maintains high-resolution streams; transformer models (SegFormer, Mask2Former, [[Vision Transformers]]).

## Instance and panoptic
**Mask R-CNN** (He et al. 2017): Faster R-CNN plus a per-RoI mask head, with RoIAlign (bilinear sampling, avoids quantization misalignment) ([[Object Detection]]). Mask2Former and MaskFormer treat segmentation as mask classification: a set of queries each predict a mask and class, trained with bipartite matching, handling semantic/instance/panoptic with one architecture. **SAM** (Segment Anything, Kirillov et al. 2023): promptable segmentation (points, boxes, text) foundation model trained on 1B masks.

## Losses and metrics
Per-pixel cross-entropy (class-weighted), Dice/IoU loss for imbalance ([[Classification Loss Functions]]); metrics: mean IoU $=\frac1C\sum_c\frac{TP_c}{TP_c+FP_c+FN_c}$, pixel accuracy (dominated by large classes), boundary F-score, instance AP, PQ ([[Classification Metrics]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Rough/blobby boundaries | Low-res features | Boundary metric | Skip connections, high-res branches, refinement |
| Rare classes ignored | Imbalance | Per-class IoU | Class-balanced/Dice loss |
| Instance merges in crowds | Weak separation | Instance AP | Query-based methods |
| Annotation noise at borders | Label ambiguity | Inter-annotator IoU | Trimap, tolerance metrics |

## Links
Related: [[Pooling and Downsampling]], [[Image Classification Pipeline]].
