---
tags: [learning-theory, inductive-bias]
status: complete
---

# Inductive Bias and Occam's Razor

## Inductive bias
The assumptions that let a learner generalize beyond training data ([[No Free Lunch Theorem]]). Two kinds: **restriction bias** (a limited hypothesis class) and **preference bias** (an ordering over hypotheses, e.g. regularization or the implicit preference of an optimizer).

## Examples
| Model | Bias |
|---|---|
| Linear models | Output varies linearly with features |
| CNN | Locality and translation equivariance; weight sharing |
| RNN / sequence models | Sequential order, recurrence |
| Transformer | Weak bias; pairwise token interaction via attention (needs data) |
| GNN | Permutation equivariance on graphs |
| $k$-NN | Nearby points share labels |
| Trees | Axis-aligned, piecewise-constant structure |
| L2/L1 regularization | Small or sparse weights ([[Regularization as MAP Estimation]]) |
| SGD | Preference for simple/low-norm/flat solutions ([[Implicit Regularization]]) |

## Occam's razor
Prefer simpler hypotheses consistent with the data. Justifications: Bayesian evidence automatically penalizes complexity; MDL ties simplicity to short descriptions ([[Minimum Description Length and Compression]]); PAC bounds grow with complexity ([[Uniform Convergence and Generalization Bounds]]). Simplicity is language-relative (parameter count is a poor proxy: a one-parameter function $\sin(\omega x)$ has infinite VC dimension).

## Practical guidance
Match bias to structure: strong bias helps when data is scarce and the bias is correct, hurts when wrong (underfitting, [[Underfitting Playbook]]); weak bias with big data and pretraining scales better. Test bias assumptions with ablations and data-size sweeps ([[Learning Curves]]).

## Links
Related: [[Capacity and Parameter Counting]], [[Structural Risk Minimization]].
