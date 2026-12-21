---
tags: [learning-theory, ntk, infinite-width]
status: complete
---

# Neural Tangent Kernel and Lazy Training

## Linearization
For a network $f(x;\theta)$, first-order Taylor expansion around initialization: $f(x;\theta)\approx f(x;\theta_0)+\nabla_\theta f(x;\theta_0)^\top(\theta-\theta_0)$ ([[Taylor Expansion]]). The **neural tangent kernel** is $\Theta(x,x')=\nabla_\theta f(x;\theta)^\top\nabla_\theta f(x';\theta)$.

## Infinite-width result
Jacot, Gabriel and Hongler (2018): for networks in the NTK parameterization, as width $\to\infty$ the kernel at initialization converges to a deterministic $\Theta_\infty$ and stays constant during training. Under gradient flow on squared loss, the function evolves as $\dot f_t(x)=-\sum_i\Theta_\infty(x,x_i)(f_t(x_i)-y_i)$: linear dynamics equivalent to kernel regression with $\Theta_\infty$. Training converges to a global minimum of an overparameterized network (Du et al. 2019; Allen-Zhu et al. 2019 for sufficiently wide nets). Convergence rate of mode $i$ is governed by eigenvalue $\lambda_i$ of the kernel Gram matrix: large-eigenvalue (smooth) components are learned first ([[Eigendecomposition]]).

## Lazy training
Chizat, Oyallon and Bach (2019): any model enters a "lazy" regime when the output scale is large relative to parameter changes (e.g. small learning rate, large init scale): parameters barely move and the linearization is accurate, while features do not change.

## Feature learning contrast
In practice, finite-width networks with standard parameterization learn features: the kernel changes during training and performance exceeds NTK predictions on many tasks (e.g. image classification gaps). Mean-field and $\mu$P parameterizations keep feature learning at infinite width ([[Mean-Field Theory of Neural Networks]], [[Weight Initialization]]).

## Uses and limits
Provides global-convergence and spectral-bias insight, a baseline kernel; infinite-width networks as Gaussian processes at initialization (NNGP). Not a faithful model of feature learning, transfer, or why deep networks beat kernels.

## Links
Related: [[Implicit Regularization]], [[Double Descent and Interpolation]].
