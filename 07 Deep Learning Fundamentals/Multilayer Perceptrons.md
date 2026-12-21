---
tags: [deep-learning, architectures, fundamentals]
status: complete
---

# Multilayer Perceptrons

## Intuition
An MLP alternates linear maps with elementwise nonlinearities, so each layer re-represents its input and the last layer reads off a prediction. Without nonlinearities the stack collapses into a single linear map.

## Definition and setup
Layers $a^l=\phi(W^la^{l-1}+b^l)$ with $W^l\in\mathbb R^{n_l\times n_{l-1}}$ ([[Backpropagation]]). The output layer uses a task-specific link (identity, sigmoid, softmax).

**Parameter count:** $\sum_{l=1}^L n_l(n_{l-1}+1)$. Example: $784\to256\to10$ has $256\cdot785+10\cdot257=203{,}530$ parameters. Forward FLOPs per example are about $2\sum_l n_ln_{l-1}$ (one multiply and one add per weight).

## Mathematics
- **Without nonlinearity:** $W^2(W^1x+b^1)+b^2=(W^2W^1)x+(W^2b^1+b^2)$, a linear map.
- **Universal approximation:** a one-hidden-layer network with a non-polynomial continuous activation can approximate any continuous function on a compact set to arbitrary accuracy as width grows (Cybenko 1989; Hornik 1991; Leshno et al. 1993). It states existence only: no bound on width, nothing about whether gradient descent finds the weights or whether they generalize.
- **Depth versus width:** there are functions that deep ReLU networks represent with polynomially many units but shallow ones need exponentially many (Telgarsky 2016). Representational efficiency, not representability, is the argument for depth.
- ReLU networks compute piecewise-linear functions; the number of linear regions can grow exponentially with depth (Montufar et al. 2014).

## Hyperparameters and complexity
Depth, width, activation ([[Activation Functions]]), initialization ([[Weight Initialization]]), normalization, dropout and weight decay. Memory is dominated by parameters plus stored activations ($\propto$ batch size $\times\sum n_l$); see [[Capacity and Parameter Counting]].

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Cannot fit tiny subset | Bug, LR, dead units | [[Training Debugging Playbook]] | Fix wiring, LR |
| Underfits | Too narrow/shallow, too much regularization | [[Underfitting Playbook]] | Add capacity |
| Poor on tabular data vs trees | Weak inductive bias for unordered, heterogeneous features | Compare with boosted trees (Grinsztajn et al. 2022) | Use trees or tuned MLP with embeddings |
| Unstable deep MLP | Gradient scaling | [[Vanishing and Exploding Gradients]] | Init, normalization, [[Residual Connections]] |

## Pitfalls and caveats
Inputs should be standardized; MLPs are not invariant to feature scale. Permutation of hidden units gives equivalent networks, so weights are not unique.

## Links
Prerequisites: [[Backpropagation]]. Related: [[Embeddings and Representations]].

## References
- Cybenko (1989). Approximation by superpositions of a sigmoidal function.
- Hornik (1991). Approximation capabilities of multilayer feedforward networks. Neural Networks.
- Telgarsky (2016). Benefits of depth in neural networks. COLT.
- Montufar et al. (2014). On the number of linear regions of deep neural networks. NeurIPS.
- Grinsztajn, Oyallon and Varoquaux (2022). Why do tree-based models still outperform deep learning on typical tabular data? NeurIPS.
