---
tags: [reference, exercises, practice]
status: complete
---

# Exercises and Problem Sets

Selected exercises by area; short answers follow each set. Work them before reading the answers.

## Set A: Linear algebra and optimization
1. Show that for a symmetric PSD $A$ the minimizer of $\tfrac12x^\top Ax-b^\top x$ satisfies $Ax=b$, and give the condition under which gradient descent with step $\eta$ converges.
2. A quadratic has Hessian eigenvalues $\{1,100\}$. What is the largest stable step size, and the best contraction factor of gradient descent?
3. Derive the gradient of $\lVert Xw-y\rVert^2+\lambda\lVert w\rVert^2$ and the effective degrees of freedom of ridge regression.

**Answers.** (1) Gradient $Ax-b=0$; converges if $0<\eta<2/\lambda_{\max}$. ([[Gradient Descent]]) (2) $\eta<2/100=0.02$; best fixed step $2/(L+\mu)=2/101$ gives factor $\frac{\kappa-1}{\kappa+1}=\frac{99}{101}\approx0.980$. ([[Convergence Rates]]) (3) $2X^\top(Xw-y)+2\lambda w$; $\text{df}=\sum_i\frac{\sigma_i^2}{\sigma_i^2+\lambda}$. ([[Ridge Regression]])

## Set B: Probability and information
1. A test has sensitivity 90% and false-positive rate 5%; prevalence is 2%. Compute $P(\text{disease}\mid+)$.
2. Show $H(p,q)=H(p)+\mathrm{KL}(p\Vert q)$ and conclude minimizing cross-entropy over $q$ minimizes KL.
3. How many i.i.d. samples guarantee error below 0.02 with probability 0.95 for a $[0,1]$ variable mean (Hoeffding)?

**Answers.** (1) $\frac{0.9\cdot0.02}{0.9\cdot0.02+0.05\cdot0.98}=\frac{0.018}{0.018+0.049}\approx0.269$. ([[Probability Axioms and Conditioning]]) (2) Expand $-\sum p\ln q=-\sum p\ln p+\sum p\ln(p/q)$; $H(p)$ does not depend on $q$. ([[KL Divergence]]) (3) $2e^{-2n\varepsilon^2}\le0.05\Rightarrow n\ge\frac{\ln(40)}{2\cdot0.0004}\approx4611$. ([[Concentration Inequalities]])

## Set C: Classical ML
1. Why does the $\ell_1$ penalty produce exact zeros while $\ell_2$ does not?
2. A logistic regression is trained on perfectly separable data without regularization. What happens to $\lVert w\rVert$ and the loss?
3. Bagging $B$ models with variance $\sigma^2$ and pairwise correlation $\rho$: what is the ensemble variance and its limit?

**Answers.** (1) The $\ell_1$ ball has corners on the axes (non-differentiable at 0), so optima often sit there; soft-thresholding zeros coefficients with $\lvert z\rvert<\lambda$ ([[Lasso and Sparsity]]). (2) $\lVert w\rVert\to\infty$, loss $\to0$; direction converges to the max-margin solution ([[Logistic Regression]], [[Implicit Regularization]]). (3) $\rho\sigma^2+\frac{1-\rho}B\sigma^2\to\rho\sigma^2$ ([[Bagging and Variance Reduction]]).

## Set D: Deep learning
1. For softmax followed by cross-entropy, derive $\partial\mathcal L/\partial z_j$.
2. With He initialization, what is $\operatorname{Var}(W)$ for a ReLU layer with $n_{in}$ inputs and why?
3. Compute the number of parameters of a conv layer with $C_{in}=64$, $C_{out}=128$, kernel $3\times3$ with bias, and the output size for input 32, $k=3$, $p=1$, $s=2$.
4. Why divide attention scores by $\sqrt{d_k}$?

**Answers.** (1) $p_j-y_j$ ([[Backpropagation]]). (2) $2/n_{in}$: ReLU zeroes half the pre-activations, halving the second moment ([[Weight Initialization]]). (3) $128(64\cdot9+1)=73{,}856$ parameters; output $\lfloor(32+2-2-1)/2\rfloor+1=16$ ([[Convolution Operation]]). (4) Dot products of unit-variance vectors have variance $d_k$; scaling keeps softmax out of saturation ([[Attention Mechanism]]).

## Set E: Evaluation and diagnostics
1. A classifier has 99% accuracy on data with 1% positives. What baseline matches it and which metrics would you report?
2. Training loss 0.05, validation loss 0.80 on a small dataset. Diagnose and list three fixes in order.
3. Test AUC is 0.99 on a hard problem. What do you check first?

**Answers.** (1) Always predicting negative; report recall, precision, PR-AUC, MCC ([[Classification Metrics]]). (2) High variance/overfitting: more data/augmentation, early stopping, regularization or smaller model ([[Overfitting Playbook]]). (3) Leakage and duplicates ([[Leakage Detection]]).

## Set F: RL and systems
1. Show the Bellman optimality operator is a $\gamma$-contraction in the sup norm (sketch).
2. A 7B-parameter model trains on 1T tokens. Estimate FLOPs and GPU-hours at 40% utilization of a 300 TFLOP/s GPU.
3. Memory (bytes) for parameters and Adam states of a 1B-parameter model in mixed precision?

**Answers.** (1) $\lvert\max_af-\max_ag\rvert\le\max_a\lvert f-g\rvert$ and $P$ is non-expansive, giving factor $\gamma$ ([[Bellman Equations]]). (2) $6ND=4.2\times10^{22}$ FLOPs; effective $1.2\times10^{14}$ FLOP/s → $3.5\times10^8$ s ≈ 97k GPU-hours ([[Training Cost and Compute Estimation]]). (3) About 16 GB (2+2+4+8 bytes/param) before activations ([[Gradient Checkpointing and Memory Accounting]]).

## Links
Related: [[Concept Question Bank]], [[Code Recipes]].
