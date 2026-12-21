---
tags: [supervised, structured-prediction, crf]
status: complete
---

# Structured Prediction

Predict structured outputs $y$ (sequences, trees, segmentations, alignments) where output parts depend on each other, from $x$.

## Conditional random fields
A CRF models $p(y\mid x)=\frac1{Z(x)}\exp\big(w^\top\Phi(x,y)\big)$ with features decomposing over output parts (e.g. adjacent labels in a chain) (Lafferty et al. 2001). Discriminative: no model of $p(x)$; avoids the label bias problem of locally normalized models. Training maximizes conditional log-likelihood, convex: gradient $=\Phi(x,y)-\mathbb E_{p(y'\mid x)}[\Phi(x,y')]$ (empirical minus expected features, as in [[Exponential Family]]). For linear chains, $Z(x)$ and marginals computed by forward-backward ($O(TK^2)$); Viterbi finds the best sequence. Graphs with cycles need approximate inference ([[Probabilistic Graphical Models]]).

## Structured SVM
Maximum-margin: require $w^\top\Phi(x_i,y_i)\ge w^\top\Phi(x_i,y)+\Delta(y_i,y)-\xi_i$ for all $y$, with task loss $\Delta$ (e.g. Hamming) (Taskar et al. 2004; Tsochantaridis et al. 2005). Exponentially many constraints handled by cutting planes using loss-augmented inference $\arg\max_y[w^\top\Phi+\Delta]$ ([[Support Vector Machines]]).

## Modern practice
Neural CRFs on top of encoders for sequence labeling (BiLSTM/Transformer-CRF), autoregressive and seq2seq models factorize $p(y\mid x)$ with the chain rule ([[Probability Axioms and Conditioning]]) and are trained with token-level cross-entropy; exposure bias arises from teacher forcing.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Inference intractable | Loopy structure | Treewidth | Approximate inference |
| Invalid structures predicted | Local decisions | Constraint violations | CRF/constrained decoding |
| Train-test mismatch | Teacher forcing | Rollout accuracy | Scheduled sampling, sequence-level training |

## Links
Related: [[Multiclass and Multilabel Strategies]], [[Logistic Regression]].
