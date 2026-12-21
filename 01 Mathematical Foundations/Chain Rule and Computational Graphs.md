---
tags: [calculus, autodiff, graphs]
status: complete
---

# Chain Rule and Computational Graphs

## Chain rule
For $h=f\circ g$: $J_h(x)=J_f(g(x))\,J_g(x)$. For a scalar loss $\mathcal L=f(y)$, $y=g(x)$: $\nabla_x\mathcal L=J_g^\top\nabla_y\mathcal L$.

## Computational graph
A program is a directed acyclic graph of elementary operations $v_k=\phi_k(v_{\text{parents}})$. If a node feeds several children, gradients **sum** over paths: $\frac{\partial\mathcal L}{\partial v}=\sum_{c\in\text{children}}\frac{\partial\mathcal L}{\partial v_c}\frac{\partial v_c}{\partial v}$ (multivariate chain rule). This accounts for residual connections and weight sharing.

## Orders of multiplication
Product of Jacobians $J_L\cdots J_1$: multiplying from the output (a row vector times matrices) costs vector-matrix products, so reverse mode is efficient for scalar loss with many inputs; forward mode multiplies from the input and suits few inputs and many outputs ([[Automatic Differentiation]]).

## Stability
Long Jacobian products have norms that grow or shrink geometrically, so gradients through depth or time explode or vanish ([[Vanishing and Exploding Gradients]]).

## Pitfalls
Non-differentiable nodes cut or distort the flow ([[Computational Graphs and Autodiff in Practice]]); implicit dependencies (e.g. BatchNorm statistics) mean batch examples influence each other.

## Links
Related: [[Backpropagation]], [[Matrix Calculus]].
