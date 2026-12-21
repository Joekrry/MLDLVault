---
tags: [vision, classification, training-recipe]
status: complete
---

# Image Classification Pipeline

## Data and preprocessing
Decode, resize (shorter side then center/random crop), scale to $[0,1]$, normalize per channel with dataset mean/std (ImageNet: mean $(0.485,0.456,0.406)$, std $(0.229,0.224,0.225)$). Train and test preprocessing must match ([[Train-Test Mismatch]]); a train/test resolution discrepancy ("FixRes", Touvron et al. 2019): objects appear larger under random-resized-crop training, so testing at somewhat higher resolution helps.

## Training recipe (supervised, ImageNet-style)
Random-resized crop, horizontal flip, then RandAugment/TrivialAugment, mixup/CutMix, random erasing ([[Data Augmentation]]); label smoothing; SGD with momentum and cosine decay or AdamW with warmup; weight decay $\sim10^{-4}$ (SGD) or 0.05 (AdamW); batch size 256–4096 with LR scaling ([[Large Batch Training]]); stochastic depth; EMA of weights; mixed precision; progressive resizing. "ResNet strikes back" (Wightman et al. 2021) shows that a modern recipe raises ResNet-50 top-1 from ~76% to ~80% ([[ResNet and DenseNet]]). Pretrain + fine-tune for small datasets: lower LR on backbone, new head, possibly freeze early layers ([[Transfer Learning]]).

## Inference
Single center crop; **test-time augmentation** (average predictions over flips/crops/scales) gives small gains at multiplicative cost; temperature scaling for calibration ([[Calibration]]); model ensembling.

## Evaluation
Top-1/top-5 accuracy, per-class recall, confusion matrix; robustness to distribution shift (ImageNet-C corruptions, ImageNet-V2, ImageNet-R/Sketch); calibration; fairness slices ([[Subgroup Performance Gaps]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Val accuracy below train by large gap | Overfitting | Learning curves | Augmentation, regularization |
| Accuracy drops in deployment | Preprocessing/domain shift | Pipeline diff | [[Distribution Shift Detection]] |
| Shortcuts (backgrounds, watermarks) | Dataset artifacts | Saliency, counterfactual crops | [[Spurious Correlations and Shortcut Learning]] |
| Class imbalance bias | Rare classes | Per-class metrics | Reweighting, resampling |

## Links
Related: [[Classic CNNs]], [[Vision Transformers]].
