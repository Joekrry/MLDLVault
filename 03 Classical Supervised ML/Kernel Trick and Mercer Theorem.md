---
tags: [supervised, kernels, rkhs]
status: complete
---

# Kernel Trick and Mercer's Theorem

## Kernel trick
Many algorithms depend on data only through inner products $x_i^\top x_j$. Replace them by $k(x,x')=\langle\phi(x),\phi(x')\rangle$ for a feature map $\phi$ into a (possibly infinite-dimensional) space, without computing $\phi$. Example: $k(x,x')=(x^\top x'+1)^2$ corresponds to all degree-$\le2$ monomials.

## Valid kernels (Mercer)
$k$ is a valid kernel iff it is symmetric and positive semidefinite: every Gram matrix $K_{ij}=k(x_i,x_j)$ is PSD ([[Positive Definite Matrices]]). Mercer's theorem: a continuous PSD kernel on a compact domain has an expansion $k(x,x')=\sum_i\lambda_i\psi_i(x)\psi_i(x')$ with $\lambda_i\ge0$, giving $\phi(x)=(\sqrt{\lambda_i}\psi_i(x))_i$.
Construction rules: sums, products, positive scalings, compositions with functions ($k(f(x),f(x'))$), and exponentials of kernels are kernels.
| Kernel | Form |
|---|---|
| Linear | $x^\top x'$ |
| Polynomial | $(x^\top x'+c)^p$ |
| RBF/Gaussian | $\exp(-\lVert x-x'\rVert^2/2\ell^2)$ (infinite-dimensional $\phi$) |
| Laplace | $\exp(-\lVert x-x'\rVert/\ell)$ |
| Matern | Controls smoothness of sample functions |

## RKHS and representer theorem
Each kernel defines a reproducing kernel Hilbert space $\mathcal H_k$ with $f(x)=\langle f,k(x,\cdot)\rangle$. **Representer theorem** (Kimeldorf and Wahba; Schölkopf et al.): the minimizer of $\sum_i\ell(y_i,f(x_i))+\lambda\lVert f\rVert_{\mathcal H}^2$ has the form $f(x)=\sum_{i=1}^n\alpha_ik(x_i,x)$, so an infinite-dimensional problem reduces to $n$ coefficients ([[Kernel Ridge Regression]], [[Support Vector Machines]]).

## Cost and scaling
Gram matrix $O(n^2)$ memory, solves $O(n^3)$. Approximations: Nystrom, random Fourier features (Rahimi and Recht 2007), inducing points ([[Gaussian Processes]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Overfit/underfit with RBF | Bandwidth wrong | Validation over $\ell$ | Median heuristic, tune |
| Non-PSD Gram | Invalid or noisy kernel | Eigenvalues | Project PSD, add jitter |
| Memory blow-up | Large $n$ | $n^2$ | Low-rank approximation |

## Links
Related: [[Neural Tangent Kernel and Lazy Training]], [[Radial Basis Function Networks]].
