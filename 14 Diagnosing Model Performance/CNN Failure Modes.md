---
tags: [diagnostics, cnn, failure-modes]
status: complete
---

# CNN Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Texture bias** | ImageNet CNNs rely on texture more than shape (Geirhos et al. 2019: texture-shape cue-conflict images classified by texture) | Stylized/cue-conflict tests, shape-only (silhouette) accuracy | Stylized-ImageNet training, augmentation, ViTs/pretraining with more data ([[Spurious Correlations and Shortcut Learning]]) |
| **Aliasing / shift sensitivity** | Strided convolution and pooling subsample without low-pass filtering | Prediction consistency under 1-pixel shifts (Azulay and Weiss 2019) | Anti-aliased downsampling (blur-pool) ([[Pooling and Downsampling]]) |
| **Border/padding effects** | Zero padding leaks absolute position; edge features differ | Accuracy vs object position; padding-mode ablation | Reflect/replicate padding, random shifts/crops ([[Convolution Operation]]) |
| **Limited effective receptive field** | Effective field smaller than theoretical (Gaussian-shaped) | Gradient-based receptive-field maps | Dilation, larger kernels ([[ConvNeXt]]), attention |
| **Adversarial vulnerability** | Small perturbations flip predictions | PGD attack accuracy | Adversarial training, certified methods |
| **Corruption fragility** | Noise, blur, weather degrade accuracy (ImageNet-C) | Corruption benchmarks | Augmentation (AugMix), stronger pretraining |
| **Small-object loss** | Early downsampling | Accuracy vs object size | Higher resolution, FPN ([[Object Detection]]) |
| **Checkerboard artifacts (decoders)** | Transposed convolution overlap | Output frequency pattern | Resize-conv ([[Transposed Convolution and Upsampling]]) |
| **Non-equivariance to rotation/scale** | Convolutions are translation-equivariant only | Rotated test sets | Augmentation, equivariant architectures |
| **Shortcut features (background, watermark)** | Dataset artifacts | Occlusion/saliency tests | Counterfactual data |
| **BatchNorm train-eval gaps** | Running statistics | Train-set eval-mode check | [[Batch Size and BatchNorm Pitfalls]] |
| **Overfitting on small datasets** | Many parameters | Learning curves | Augmentation, transfer learning, dropout ([[Overfitting Playbook]]) |

## Diagnostic workflow
Check preprocessing and training recipe first ([[Image Classification Pipeline]]); evaluate on slices and corruptions; use saliency/occlusion with caution; test shifts, rotations, backgrounds.

## Links
Related: [[Classic CNNs]], [[Vision Transformers]].
