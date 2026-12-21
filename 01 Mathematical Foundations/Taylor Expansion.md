---
tags: [calculus, approximation, optimization]
status: complete
---

# Taylor Expansion

## Statement
For $f\in C^2$ near $x$:
$$f(x+d)=f(x)+\nabla f(x)^\top d+\tfrac12d^\top\nabla^2f(x)d+o(\lVert d\rVert^2).$$
With a Lipschitz Hessian, the remainder is $O(\lVert d\rVert^3)$; with $L$-smoothness, $\lvert f(x+d)-f(x)-\nabla f^\top d\rvert\le\frac L2\lVert d\rVert^2$. One variable: $f(x+h)=\sum_k\frac{f^{(k)}(x)}{k!}h^k+R_n$.

## Uses
- **Gradient descent:** minimize the first-order model plus $\frac1{2\eta}\lVert d\rVert^2$ to get $d=-\eta\nabla f$ ([[Gradient Descent]]).
- **Newton's method:** minimize the second-order model to get $d=-H^{-1}g$ ([[Second-Order Methods]]).
- **Conditions for minima:** $\nabla f=0$ and $H\succeq0$ (necessary), $H\succ0$ (sufficient).
- **Delta method:** $\operatorname{Var}(g(X))\approx g'(\mu)^2\sigma^2$ ([[Estimators Bias and Consistency]]).
- **Sensitivity/influence:** loss change under parameter or data perturbation; Laplace approximation of posteriors ([[Maximum A Posteriori and Bayesian Inference]]).
- **Activations:** $\ln(1+x)\approx x$, $e^x\approx1+x$ underpin [[Numerical Stability Tricks]].

## Pitfalls
The approximation is local: step sizes beyond the radius where the quadratic model is valid (curvature changes) overshoot ([[Edge of Stability]]). For nonsmooth functions (ReLU nets), second-order terms are zero almost everywhere, so Hessian-based reasoning only describes local piecewise structure.

## Links
Related: [[Multivariable Calculus]], [[Convex Sets and Functions]].
