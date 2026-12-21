---
tags: [moc]
---

# Deep Learning Fundamentals

Backpropagation, activations, losses, initialization, normalization, regularization, training-loop mechanics.

Progress: 24 of 24 notes written. `[x]` = written, `[ ]` = planned.

Back to [[Home]] | [[Master Plan]]

## Topics

- [x] [[Multilayer Perceptrons]] - architecture, parameter counts, expressivity
- [x] [[Backpropagation]] - derivation, four equations, softmax-CE gradient, code, pitfalls
- [x] [[Computational Graphs and Autodiff in Practice]] - tapes, detach, in-place ops, hooks
- [x] [[Activation Functions]] - sigmoid, tanh, ReLU, Leaky ReLU, ELU, GELU, SiLU, softplus, GLU variants
- [x] [[Regression Loss Functions]] - MSE, MAE, Huber, log-cosh, quantile
- [x] [[Classification Loss Functions]] - cross-entropy, BCE, focal, hinge, label smoothing
- [x] [[Ranking and Metric Learning Losses]] - contrastive, triplet, InfoNCE
- [x] [[Weight Initialization]] - Xavier, He, orthogonal, Fixup, mu-P
- [x] [[Vanishing and Exploding Gradients]] - analysis, initialization derivation, remedies
- [x] [[Batch Normalization]] - mechanics, train versus eval, why it helps, pitfalls
- [x] [[Layer Norm RMSNorm Group Norm Instance Norm]] - when each is used
- [x] [[Weight and Spectral Normalization]] - reparameterization, Lipschitz control
- [x] [[Residual Connections]] - identity paths, gradient flow, ensemble view
- [x] [[Dropout and Variants]] - inverted dropout, DropConnect, spatial dropout, MC dropout
- [x] [[Weight Decay in Deep Networks]] - L2 versus decoupled decay, interaction with normalization
- [x] [[Data Augmentation]] - mixup, CutMix, Cutout, RandAugment, SpecAugment
- [x] [[Early Stopping]] - criteria, patience, relation to regularization
- [x] [[Label Smoothing]] - effect on logits and calibration
- [x] [[Stochastic Depth]] - DropPath, depth regularization
- [x] [[Overparameterization and Lottery Ticket]] - pruning findings, interpretations
- [x] [[Embeddings and Representations]] - lookup tables, geometry, similarity
- [x] [[Capacity and Parameter Counting]] - FLOPs, memory, activations versus parameters
- [x] [[Training Loop Anatomy]] - forward, loss, backward, step, eval, checkpointing
- [x] [[Tensor Shapes and Broadcasting Pitfalls]] - silent shape bugs
