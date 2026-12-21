---
tags: [reference, cheatsheet, formulas]
status: complete
---

# Formula Cheatsheet

## Linear algebra and calculus
- Normal equations: $\hat w=(X^\top X)^{-1}X^\top y$ ([[Linear Regression]]); ridge: $(X^\top X+\lambda I)^{-1}X^\top y$ ([[Ridge Regression]]).
- $\nabla_x(x^\top Ax)=(A+A^\top)x$; $\nabla_X\log\det X=X^{-\top}$ ([[Matrix Calculus]]).
- SVD: $A=U\Sigma V^\top$; best rank-$k$ error $\sigma_{k+1}$ (spectral), $\sum_{i>k}\sigma_i^2$ (Frobenius$^2$) ([[Singular Value Decomposition]]).
- Taylor: $f(x+d)\approx f+g^\top d+\tfrac12d^\top Hd$ ([[Taylor Expansion]]).
- Condition number $\kappa=\sigma_{\max}/\sigma_{\min}$ ([[Condition Number and Numerical Linear Algebra]]).

## Probability and statistics
- Bayes: $p(\theta\mid D)\propto p(D\mid\theta)p(\theta)$ ([[Bayes Theorem and Conjugate Priors]]).
- Total variance: $\operatorname{Var}X=\mathbb E\operatorname{Var}(X\mid Y)+\operatorname{Var}\mathbb E(X\mid Y)$.
- Hoeffding: $P(\lvert\bar X-\mu\rvert\ge\varepsilon)\le2e^{-2n\varepsilon^2}$ for $[0,1]$ variables ([[Concentration Inequalities]]).
- Gaussian conditional: $\mu_a+\Sigma_{ab}\Sigma_{bb}^{-1}(x_b-\mu_b)$, covariance $\Sigma_{aa}-\Sigma_{ab}\Sigma_{bb}^{-1}\Sigma_{ba}$ ([[Multivariate Gaussian]]).
- Standard error of a proportion $\sqrt{p(1-p)/n}$ ([[Confidence Intervals for Metrics]]); two-sample size $n\approx2\sigma^2(z_{1-\alpha/2}+z_{1-\beta})^2/\delta^2$ ([[Statistical Power and Sample Size]]).

## Information theory
$H(p)=-\sum p\ln p$; $H(p,q)=H(p)+\mathrm{KL}(p\Vert q)$; $I(X;Y)=\mathrm{KL}(p_{XY}\Vert p_Xp_Y)$; Gaussian KL to $\mathcal N(0,1)$: $\tfrac12(\mu^2+\sigma^2-\ln\sigma^2-1)$ ([[KL Divergence]]).

## Losses and gradients
- Softmax-CE: $\partial\mathcal L/\partial z=p-y$ ([[Backpropagation]]); sigmoid-BCE same form.
- MSE gradient $2(\hat y-y)$; logistic gradient $X^\top(p-y)$ ([[Logistic Regression]]).
- Initial CE $\ln C$ ([[Initialization Diagnosis]]).

## Optimization
- GD: $\theta\leftarrow\theta-\eta g$; stable if $\eta<2/L$ ([[Gradient Descent]]); rate $(1-1/\kappa)^t$ vs accelerated $(1-1/\sqrt\kappa)^t$ ([[Convergence Rates]]).
- Momentum effective step $\eta/(1-\beta)$ ([[Momentum and Nesterov]]).
- Adam: $m=\beta_1m+(1-\beta_1)g$; $v=\beta_2v+(1-\beta_2)g^2$; $\theta\leftarrow\theta-\alpha\hat m/(\sqrt{\hat v}+\epsilon)$ ([[Adam and AdamW]]).
- Newton $\theta\leftarrow\theta-H^{-1}g$ ([[Second-Order Methods]]).
- Cosine schedule $\eta_t=\eta_{\min}+\tfrac12(\eta_0-\eta_{\min})(1+\cos\frac{\pi t}T)$ ([[Learning Rate Schedules]]).

## Deep learning
- Attention: $\operatorname{softmax}(QK^\top/\sqrt{d_k})V$ ([[Self-Attention and Multi-Head Attention]]).
- LayerNorm: $\gamma\frac{x-\mu}{\sqrt{\sigma^2+\epsilon}}+\beta$; BatchNorm same with batch statistics ([[Batch Normalization]]).
- He init $\operatorname{Var}W=2/n_{in}$; Xavier $2/(n_{in}+n_{out})$ ([[Weight Initialization]]).
- Conv output size $\lfloor\frac{n+2p-d(k-1)-1}s\rfloor+1$ ([[Convolution Operation]]).
- Parameters: linear $n_{out}(n_{in}+1)$; training FLOPs $\approx6ND$ ([[Capacity and Parameter Counting]]).
- Transformer params/layer $\approx12d^2$; Adam mixed-precision memory $\approx16$ bytes/param ([[Gradient Checkpointing and Memory Accounting]]).

## Evaluation
$F_1=\frac{2TP}{2TP+FP+FN}$; $\text{MCC}$; AUC $=P(s^+>s^-)$ ([[Classification Metrics]], [[ROC and AUC]]); NDCG ([[Ranking Metrics]]); Brier $(\hat p-y)^2$ ([[Probabilistic Scoring Rules]]); optimal threshold $c_{FP}/(c_{FP}+c_{FN})$ ([[Confusion Matrix and Thresholding]]).

## Learning theory
Finite-class bound $\sqrt{\ln(2\lvert\mathcal H\rvert/\delta)/(2n)}$ ([[PAC Learning]]); Rademacher $2\mathfrak R_n+\sqrt{\ln(1/\delta)/(2n)}$ ([[Rademacher Complexity]]); perceptron mistakes $\le(R/\gamma)^2$ ([[Perceptron]]).

## RL
Bellman $V^\pi=r+\gamma PV^\pi$; policy gradient $\mathbb E[\nabla\ln\pi\,A]$; GAE $\sum(\gamma\lambda)^l\delta_{t+l}$; PPO clip ([[Bellman Equations]], [[Policy Gradient Theorem]], [[Actor-Critic Methods]], [[Proximal Policy Optimization]]).

## Links
Related: [[Notation and Symbols]], [[Key Derivations Index]].
