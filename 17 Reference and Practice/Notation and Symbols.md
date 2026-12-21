---
tags: [reference, notation]
status: complete
---

# Notation and Symbols

Conventions used across the vault. Individual notes re-define symbols when they depart from these.

## Data and models
| Symbol | Meaning |
|---|---|
| $n$, $d$ | Number of examples; input dimension (features) |
| $x\in\mathbb R^d$, $X\in\mathbb R^{n\times d}$ | Single input (column vector); design matrix with examples as rows |
| $y$, $\hat y$ | Target/label; prediction |
| $\mathcal D$, $\mathcal D_{tr}$, $\mathcal D_{val}$, $\mathcal D_{te}$ | Data distribution/dataset, splits |
| $f_\theta$, $h$ | Model with parameters $\theta$; hypothesis in a class $\mathcal H$ |
| $K$, $C$ | Number of classes (also clusters, experts); number of channels |
| $p(\cdot)$, $q(\cdot)$ | True/model density; $q$ often approximate (variational) distribution |
| $\pi$ | Class prior or mixing weight; in RL a policy $\pi(a\mid s)$ |
| $z$ | Latent variable; also logits/pre-activations when stated |
| $\mathbb E$, $\operatorname{Var}$, $\operatorname{Cov}$ | Expectation, variance, covariance |

## Optimization
| Symbol | Meaning |
|---|---|
| $\mathcal L$, $\ell$ | Total (empirical) loss; per-example loss |
| $R(h)$, $\hat R_S(h)$ | Population (true) risk; empirical risk on sample $S$ |
| $\theta$, $w$, $b$ | Parameters, weights, bias |
| $\eta$, $\alpha$ | Learning rate (SGD); step size/Adam learning rate ($\alpha$ in [[Adam and AdamW]]) |
| $\lambda$ | Regularization strength (also eigenvalue; context decides) |
| $g_t=\nabla\mathcal L(\theta_t)$ | Gradient at step $t$; $H=\nabla^2\mathcal L$ Hessian |
| $L$, $\mu$, $\kappa=L/\mu$ | Smoothness constant, strong convexity, condition number ([[Convergence Rates]]) |
| $\beta_1,\beta_2,\epsilon$ | Adam hyperparameters |

## Linear algebra and calculus
Vectors are columns, bold avoided; $A^\top$ transpose; $A^{-1}$, $A^+$ inverse and pseudo-inverse; $I$ identity; $\operatorname{tr}$, $\det$; $\lVert\cdot\rVert_p$ norms ($\lVert\cdot\rVert$ is $\ell_2$ unless stated; $\lVert\cdot\rVert_F$ Frobenius); $\sigma_i$ singular values (also standard deviation and sigmoid when stated: sigmoid is $\sigma(z)=1/(1+e^{-z})$); $\lambda_i$ eigenvalues; $\odot$ elementwise product; $\otimes$ Kronecker product; $\mathbb 1[\cdot]$ indicator. Jacobian $J_{ij}=\partial y_i/\partial x_j$ (numerator layout; [[Matrix Calculus]]). Inline math uses `$...$`; inside tables use `\lvert x\rvert` rather than `|x|`.

## Probability and information
$\mathcal N(\mu,\Sigma)$ Gaussian; $\text{Bern}$, $\text{Cat}$, $\text{Dir}$, $\text{Beta}$; $\mathrm{KL}(p\Vert q)$ KL divergence; $H(p)$ entropy, $H(p,q)$ cross-entropy; $I(X;Y)$ mutual information; $\Phi,\phi$ standard normal CDF/PDF; $\ln$ is the natural log (bits use $\log_2$ explicitly).

## Deep learning
$h^{l}$ or $a^l$ activations of layer $l$; $W^l,b^l$ layer parameters ([[Backpropagation]]); $\delta^l=\partial\mathcal L/\partial z^l$; $\phi$ activation function; $B$ batch size; $T$ sequence length (or time steps); $d_{model}$ (or $d$) hidden width; $d_k,d_v$ key/value dims; $Q,K,V$ queries, keys, values ([[Self-Attention and Multi-Head Attention]]); $\tau$ temperature.

## Reinforcement learning
$s,a,r$; $\mathcal S,\mathcal A$; $P(s'\mid s,a)$; $\gamma$ discount; $G_t$ return; $V^\pi,Q^\pi,A^\pi$; $\delta_t$ TD error; $\rho_t$ importance ratio ([[Markov Decision Processes]]).

## Statistics and evaluation
$\alpha$ significance level (or Adam LR, context), $\beta$ Type II error, $\delta$ failure probability, $\varepsilon$ accuracy/privacy parameter; $\text{TP},\text{FP},\text{FN},\text{TN}$ confusion counts ([[Classification Metrics]]); $\hat\theta$ estimator; $\bar x$ sample mean.

## Typographic conventions
Wikilinks use note titles; file names equal titles ([[Conventions]]); citations name author and year; sections omitted when not applicable.

## Links
Related: [[Glossary]], [[Formula Cheatsheet]].
