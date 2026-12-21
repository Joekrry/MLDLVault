---
tags: [architectures, generative, flows]
status: complete
---

# Normalizing Flows

## Change of variables
An invertible differentiable map $x=f_\theta(z)$ from a simple base density $p_Z$ (e.g. Gaussian) gives an **exact** density:
$$\ln p_X(x)=\ln p_Z(f^{-1}(x))+\ln\Big\lvert\det\frac{\partial f^{-1}}{\partial x}\Big\rvert=\ln p_Z(z)-\sum_k\ln\Big\lvert\det\frac{\partial f_k}{\partial z_{k-1}}\Big\rvert$$
for a composition $f=f_K\circ\dots\circ f_1$ ([[Integration and Change of Variables]]). Trained by maximum likelihood directly; sampling by pushing base samples forward. Designs must make inversion and the log-determinant cheap ($O(d)$ instead of $O(d^3)$, [[Determinants and Inverses]]).

## Architectures
- **Coupling layers** (NICE, RealNVP, Glow): split $x=(x_a,x_b)$; $y_a=x_a$, $y_b=x_b\odot\exp(s(x_a))+t(x_a)$. Jacobian triangular, $\ln\lvert\det\rvert=\sum s(x_a)$, inverse trivial; $s,t$ arbitrary networks. Alternate which half is transformed; Glow adds invertible $1\times1$ convolutions and ActNorm.
- **Autoregressive flows** (MAF, IAF): triangular Jacobian by autoregressive structure; one direction fast, the other sequential.
- **Residual flows, continuous flows** (neural ODEs / FFJORD, [[Neural ODEs]]; [[Flow Matching and Rectified Flow]]) and spline flows.

## Properties and limits
Exact likelihood, exact latent inference, stable training; but invertibility requires $\dim z=\dim x$ (no dimensionality reduction), forcing large models; sample quality of image flows lags diffusion/GANs; uniform dequantization is needed for discrete data (bits per dimension); off-manifold density issues; flows can assign higher likelihood to out-of-distribution data (e.g. SVHN > CIFAR-10; Nalisnick et al. 2019) ([[Overconfidence and OOD Behavior]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| NaN/Inf in log-det | Unbounded scales | $s$ range | Bound with tanh/softplus |
| High likelihood on OOD | Dominated by local pixel statistics | OOD test | Don't use likelihood alone |
| Poor samples | Limited expressiveness | Samples | Deeper coupling stacks, multi-scale |

## Links
Related: [[Variational Autoencoders]], [[Autoregressive Generative Models]].
