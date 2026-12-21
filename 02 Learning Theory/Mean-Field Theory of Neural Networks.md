---
tags: [learning-theory, mean-field, infinite-width]
status: complete
---

# Mean-Field Theory of Neural Networks

## Two-layer mean-field limit
Write a width-$m$ network as an average over neurons: $f(x)=\frac1m\sum_{j=1}^m\sigma_*(x;\theta_j)=\int\sigma_*(x;\theta)\,d\rho_m(\theta)$ with empirical measure $\rho_m$ over neuron parameters. As $m\to\infty$ and with the $1/m$ output scaling, SGD/GD dynamics converge to a Wasserstein gradient flow of a functional of the distribution $\rho_t$: $\partial_t\rho_t=\nabla\cdot(\rho_t\nabla\Psi(\theta;\rho_t))$ (Mei, Montanari and Nguyen 2018; Chizat and Bach 2018; Rotskoff and Vanden-Eijnden 2018). The limit is a nonlinear (McKean-Vlasov type) PDE; each neuron moves, so features are learned, unlike the NTK regime ([[Neural Tangent Kernel and Lazy Training]], [[Wasserstein and Optimal Transport]]).

## Scaling and parametrization
The output scaling $1/m$ (mean-field) versus $1/\sqrt m$ (NTK) separates feature-learning from kernel behavior. $\mu$P (Yang and Hu 2021) generalizes this to deep networks: it prescribes initialization and learning-rate scaling with width so that every layer's features learn at a width-independent rate, and hyperparameters (learning rate) transfer across widths ([[Weight Initialization]], [[Learning Rate Selection]]).

## Results and limits
Global convergence holds under conditions (e.g. convex functional with proper initialization, Chizat and Bach 2018), but extension to deep, finite-width, practical networks is partial. The mean-field limit describes the infinite-width limit; finite-width corrections and the effect of depth need additional theory. Also related: signal propagation and "edge of chaos" analyses via mean-field kernels for initialization ([[Vanishing and Exploding Gradients]]).

## Links
Related: [[Universal Approximation Theory]], [[Implicit Regularization]].
