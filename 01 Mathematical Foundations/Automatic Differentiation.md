---
tags: [numerics, autodiff]
status: complete
---

# Automatic Differentiation

## What it is
Exact derivatives (up to floating-point) of a program by applying the chain rule to elementary operations; neither symbolic differentiation (expression swell) nor finite differences (truncation and rounding error, $O(n)$ evaluations).

## Forward mode
Propagate tangents $\dot v=J\dot x$ alongside values: a **Jacobian-vector product (JVP)**. Dual numbers: $f(x+\dot x\varepsilon)=f(x)+f'(x)\dot x\varepsilon$. One pass gives the derivative along one direction; the full Jacobian needs $n$ passes (inputs). Efficient when inputs are few.

## Reverse mode
Record the computation (tape), then propagate adjoints $\bar v=\partial\mathcal L/\partial v$ backward: a **vector-Jacobian product (VJP)** $\bar x=J^\top\bar y$. One pass gives the gradient of a scalar with respect to all inputs at cost about 2 to 3 times the forward pass, regardless of dimension: the reason backpropagation scales ([[Backpropagation]]). Cost: memory for intermediates; mitigated by checkpointing ([[Gradient Checkpointing and Memory Accounting]]).

## Higher order
Hessian-vector products via forward-over-reverse or reverse-over-reverse in about the cost of a gradient, enabling Hessian-free methods and spectrum estimation ([[Second-Order Methods]], [[Loss Landscape Geometry]]). Full Hessians cost $n$ HVPs.

## Frameworks
PyTorch builds a dynamic tape ([[Computational Graphs and Autodiff in Practice]]); JAX uses composable function transforms (`grad`, `jvp`, `vjp`, `vmap`, `jit`).

## Pitfalls
Non-differentiable ops, control flow depending on values, in-place mutation, and custom backward rules need care; verify with finite differences ([[Gradient Checking]]); gradient through iterative solvers needs implicit differentiation, not unrolling, for efficiency.

## Links
Related: [[Chain Rule and Computational Graphs]], [[Matrix Calculus]].
