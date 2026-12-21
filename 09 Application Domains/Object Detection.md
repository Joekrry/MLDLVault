---
tags: [vision, detection]
status: complete
---

# Object Detection

## Task and output
Predict a set of boxes $(x,y,w,h)$ with class labels and confidence scores.

## Two-stage detectors (R-CNN family)
R-CNN (selective-search proposals, CNN features per region), Fast R-CNN (shared feature map, RoI pooling), **Faster R-CNN** (Ren et al. 2015): a **region proposal network** predicts objectness and box offsets for **anchors** (reference boxes at several scales/aspect ratios) at each feature-map location; RoI-aligned features go to classification and box-regression heads. Mask R-CNN adds a mask branch ([[Semantic and Instance Segmentation]]). Feature pyramid networks handle scale.

## One-stage detectors
**YOLO** family, SSD, RetinaNet: predict class and box directly per grid cell/anchor in one pass; faster. Extreme foreground-background imbalance addressed by **focal loss** (RetinaNet; [[Classification Loss Functions]]). Anchor-free: FCOS, CenterNet (keypoint-center + size).

## Box regression and matching
Regress offsets $(t_x,t_y,t_w,t_h)$ relative to anchors with smooth-L1 or IoU-based losses (GIoU, DIoU, CIoU, which give gradients for non-overlapping boxes). Assign anchors as positive when IoU with a ground-truth box $\ge0.5$–0.7 (or dynamic assignment such as SimOTA).

## NMS
Non-maximum suppression: sort by score, keep the best box, discard others with IoU $>$ threshold (0.5), repeat. Duplicate-suppression is hand-designed and hurts crowded scenes; soft-NMS decays scores.

## DETR
Carion et al. (2020): transformer encoder-decoder with learned **object queries** outputs a fixed set of predictions; trained with **bipartite (Hungarian) matching** between predictions and ground truth so each object is predicted once, removing anchors and NMS ([[Transformer Encoder-Decoder]]). Slow convergence addressed by Deformable DETR, DAB-DETR, DINO-DETR; RT-DETR for real time.

## Metrics
Average precision: for each class, precision-recall curve at an IoU threshold, area under it; **mAP@[.5:.95]** (COCO) averages over IoU thresholds 0.5 to 0.95 and classes ([[Precision-Recall Curves and Average Precision]]); AP by object size.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Misses small objects | Downsampling, anchor scale | AP-small | FPN, higher resolution |
| Duplicates/crowd misses | NMS threshold | Crowded-scene AP | Soft-NMS, set-based |
| Poor localization | Loss, box quality | AP@high IoU | IoU losses, cascade |
| Label noise in boxes | Annotation inconsistency | Visual audit | Clean labels |

## Links
Related: [[Convolution Operation]], [[Image Classification Pipeline]].
