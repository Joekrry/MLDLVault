---
tags: [supervised, linear-models, multiclass]
status: complete
---

# Softmax Regression

## Model
For $K$ classes with weights $w_k$: $P(y=k\mid x)=\frac{e^{w_k^\top x}}{\sum_je^{w_j^\top x}}$ (multinomial logistic regression). Binary case reduces to logistic regression with $w=w_1-w_0$ ([[Logistic Regression]]). The parameters are overparameterized: adding a common vector to all $w_k$ does not change probabilities; fix $w_K=0$ or use regularization.

## Likelihood and gradient
NLL (cross-entropy) $=-\sum_i\ln p_{i,y_i}$. Gradient w.r.t. $w_k$: $\sum_i(p_{ik}-\mathbb 1[y_i=k])x_i$ ([[Backpropagation]], derived from $\partial\mathcal L/\partial z=p-y$). The objective is convex; the Hessian blocks are $\sum_ip_{ik}(\delta_{kj}-p_{ij})x_ix_i^\top$, positive semidefinite. Optimize by Newton/L-BFGS or SGD.

## Properties
Decision regions are convex polytopes (linear boundaries between classes). Maximum-entropy interpretation: the softmax model matches expected feature counts ([[Maximum Entropy Principle]]). It is the output layer of deep classifiers.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Non-identifiable weights | Redundant parameterization | Weight drift | Regularize or fix reference class |
| Overflow in exp | Large logits | Max logit | Stable log-softmax ([[Numerical Stability Tricks]]) |
| Poor rare-class recall | Imbalance | Per-class metrics ([[Multi-class Averaging]]) | Class weights |
| Independence of irrelevant alternatives | Softmax property | Similar classes | Hierarchical or other models |

## Links
Related: [[Multiclass and Multilabel Strategies]], [[Classification Loss Functions]].
