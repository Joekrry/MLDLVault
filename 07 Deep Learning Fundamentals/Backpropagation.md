---
tags: [deep-learning, autodiff, math]
status: complete
---

# Backpropagation

## Setup
A feedforward network with layers $l=1,\dots,L$:
$$z^l = W^l a^{l-1}+b^l,\qquad a^l=\phi(z^l),\qquad a^0=x,$$
and a scalar loss $\mathcal L(a^L,y)$. Define the **error signal** $\delta^l := \partial\mathcal L/\partial z^l$.

## The four equations
| | Equation |
|---|---|
| BP1 (output layer) | $\delta^L=\nabla_{a^L}\mathcal L\odot\phi'(z^L)$ |
| BP2 (recursion) | $\delta^l=\big((W^{l+1})^\top\delta^{l+1}\big)\odot\phi'(z^l)$ |
| BP3 (bias) | $\partial\mathcal L/\partial b^l=\delta^l$ |
| BP4 (weights) | $\partial\mathcal L/\partial W^l=\delta^l\,(a^{l-1})^\top$ |

**Derivation of BP2** (chain rule through the next layer):
$$\delta^l_j=\sum_k\frac{\partial\mathcal L}{\partial z^{l+1}_k}\frac{\partial z^{l+1}_k}{\partial z^l_j}=\sum_k\delta^{l+1}_k\,W^{l+1}_{kj}\,\phi'(z^l_j).$$
BP4 follows from $\partial z^l_i/\partial W^l_{ij}=a^{l-1}_j$. For a batch, sum (or average) the per-example outer products.

## Softmax + cross-entropy
With $p=\mathrm{softmax}(z)$ and one-hot $y$, $\mathcal L=-\sum_k y_k\log p_k$ and $\partial p_k/\partial z_j=p_k(\delta_{kj}-p_j)$:
$$\frac{\partial\mathcal L}{\partial z_j}=-\sum_k y_k(\delta_{kj}-p_j)=p_j-y_j\quad(\text{since }\textstyle\sum_k y_k=1).$$
So $\delta^L=p-y$. The same form holds for sigmoid + binary cross-entropy. This is why frameworks fuse these operations (and why you must not apply softmax twice).

## Reverse-mode view
Backprop is reverse-mode automatic differentiation: each backward step multiplies the incoming gradient by the transpose Jacobian of a layer (a vector-Jacobian product, VJP). For a scalar loss and many parameters, one reverse sweep yields all gradients; forward mode would need one sweep per parameter direction. See [[Automatic Differentiation]].

**Cost.** For dense layers the backward pass computes two matrix products per layer (gradient w.r.t. activations and w.r.t. weights), each about the cost of the forward product, so backward is roughly 2x forward FLOPs and a full step roughly 3x forward. **Memory.** Activations $a^l$ (or $z^l$) must be kept until the backward pass; [[Gradient Checkpointing and Memory Accounting]] trades recomputation for memory.

## Minimal NumPy example (row-vector convention, ReLU hidden layer)
```python
import numpy as np

def forward(X, W1, b1, W2, b2):
    Z1 = X @ W1 + b1              # (n, h)
    A1 = np.maximum(Z1, 0)
    Z2 = A1 @ W2 + b2             # (n, c) logits
    Z2 = Z2 - Z2.max(1, keepdims=True)   # stable softmax
    P = np.exp(Z2); P /= P.sum(1, keepdims=True)
    return Z1, A1, P

def backward(X, Y, Z1, A1, P, W2):        # Y one-hot (n, c)
    n = X.shape[0]
    dZ2 = (P - Y) / n                     # softmax + CE, mean over batch
    dW2, db2 = A1.T @ dZ2, dZ2.sum(0)
    dA1 = dZ2 @ W2.T
    dZ1 = dA1 * (Z1 > 0)                  # ReLU derivative
    dW1, db1 = X.T @ dZ1, dZ1.sum(0)
    return dW1, db1, dW2, db2
```

## Verifying gradients
Central difference for a parameter $\theta_i$: $\dfrac{\mathcal L(\theta+h e_i)-\mathcal L(\theta-h e_i)}{2h}$. Use float64, $h\approx10^{-5}$ to $10^{-7}$, and compare by relative error $\lvert g_a-g_n\rvert/\max(\lvert g_a\rvert,\lvert g_n\rvert)$. See [[Gradient Checking]].

## Common bugs
- Gradients accumulate across steps unless zeroed.
- Detaching a tensor, in-place edits, or `no_grad` silently cut the graph.
- Non-differentiable ops (argmax, rounding, sampling) block gradients; use straight-through or reparameterization estimators ([[Sampling Methods]]).
- ReLU is not differentiable at 0; frameworks pick a subgradient (usually 0).
- Mixing the loss reduction (sum vs mean) changes the effective learning rate.
- Train/eval mode mismatch for dropout and batch norm.

## Links
Related: [[Chain Rule and Computational Graphs]], [[Matrix Calculus]], [[Vanishing and Exploding Gradients]], [[Computational Graphs and Autodiff in Practice]], [[Training Debugging Playbook]].
