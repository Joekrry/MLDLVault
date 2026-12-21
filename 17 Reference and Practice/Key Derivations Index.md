---
tags: [reference, derivations, index]
status: complete
---

# Key Derivations Index

Where each major derivation lives (step by step, per [[Conventions]]).

## Foundations
| Result | Note |
|---|---|
| Normal equations, projection | [[Orthogonality and Projections]], [[Linear Regression]] |
| Rank-nullity, fundamental theorem | [[Matrices and Linear Maps]] |
| Cauchy-Schwarz | [[Norms and Inner Products]] |
| SVD from $A^\top A$; Eckart-Young; PCA link | [[Singular Value Decomposition]], [[Principal Component Analysis]] |
| Spectral theorem, Rayleigh quotient, power iteration | [[Eigendecomposition]] |
| Sherman-Morrison-Woodbury | [[Determinants and Inverses]] |
| Gradient identities via differentials | [[Matrix Calculus]] |
| Change of variables for densities | [[Integration and Change of Variables]] |
| KKT, SVM dual | [[Constrained Optimization and Duality]], [[Support Vector Machines]] |
| Maximum entropy gives the exponential family | [[Maximum Entropy Principle]] |
| MLE equals cross-entropy minimization | [[Maximum Likelihood Estimation]], [[Entropy and Cross-Entropy]] |
| Cramér-Rao bound | [[Fisher Information and Cramer-Rao Bound]] |
| Markov, Chebyshev, Chernoff, Hoeffding | [[Concentration Inequalities]] |
| Rejection sampling, importance sampling, reparameterization | [[Sampling Methods]] |

## Learning theory
Bias-variance decomposition ([[Bias-Variance Tradeoff]]); finite-class PAC bound ([[PAC Learning]]); Sauer lemma ([[VC Dimension]]); Rademacher generalization bound ([[Rademacher Complexity]]); stability bound ([[Stability and Generalization]]); PAC-Bayes ([[PAC-Bayes Bounds]]); margin bound ([[Margin Theory]]); surrogate-loss calibration ([[Surrogate Losses and Calibration]]); perceptron mistake bound ([[Perceptron]], [[Online Learning and Regret]]); NTK linearization ([[Neural Tangent Kernel and Lazy Training]]).

## Classical ML
Ridge SVD view and effective df ([[Ridge Regression]]); lasso soft-thresholding ([[Lasso and Sparsity]]); logistic gradient/Hessian and IRLS ([[Logistic Regression]]); LDA decision rule ([[Linear and Quadratic Discriminant Analysis]]); kernel ridge dual ([[Kernel Ridge Regression]]); GP posterior ([[Gaussian Processes]]); AdaBoost exponential-loss view ([[AdaBoost]]); XGBoost leaf weights and split gain ([[XGBoost LightGBM CatBoost]]); ambiguity decomposition ([[Ensemble Diversity Theory]]).

## Unsupervised and probabilistic
k-means convergence ([[k-Means and k-Means++]]); EM monotonicity via ELBO ([[Expectation Maximization]], [[Gaussian Mixture Models and EM]]); PPCA MLE ([[Probabilistic PCA and Factor Analysis]]); Kalman filter ([[Kalman Filter and State-Space Models]]); forward-backward and Viterbi ([[Hidden Markov Models]]); CAVI update ([[Variational Inference]]); Metropolis-Hastings, HMC leapfrog ([[MCMC]], [[Hamiltonian Monte Carlo]]); Dirichlet process stick-breaking ([[Nonparametric Bayes]]).

## Optimization
Descent lemma and rates ([[Gradient Descent]], [[Convergence Rates]]); SGD step conditions ([[Stochastic Gradient Descent]]); Adam bias correction ([[Adam and AdamW]]); Newton and natural gradient ([[Second-Order Methods]]); conjugate gradient ([[Conjugate Gradient]]); ISTA/prox ([[Proximal Methods and ISTA]]); ADMM ([[ADMM]]).

## Deep learning
Backprop equations and softmax-CE gradient ([[Backpropagation]]); variance-preserving init ([[Weight Initialization]]); vanishing gradients ([[Vanishing and Exploding Gradients]]); CNN gradients and im2col ([[CNN Backpropagation]]); BPTT ([[Backpropagation Through Time]]); LSTM gradient flow ([[LSTM]]); attention scaling ([[Attention Mechanism]]); ELBO/reparameterization for VAEs ([[Variational Autoencoders]]); optimal GAN discriminator ([[Generative Adversarial Networks]]); DDPM loss ([[Diffusion Models]]); GCN renormalization ([[Graph Convolutional Networks]]); Hopfield-attention equivalence ([[Hopfield Networks and Associative Memory]]).

## RL and alignment
Bellman contraction ([[Bellman Equations]]); policy gradient theorem ([[Policy Gradient Theorem]]); GAE ([[Actor-Critic Methods]]); trust-region bound ([[Trust Region Methods]]); potential-based shaping ([[Reward Shaping and Specification]]); DPO from RLHF optimum ([[Direct Preference Optimization and Variants]]); Bradley-Terry reward model ([[Reward Models and Preference Data]]).

## Evaluation, privacy, systems
Optimal threshold from costs ([[Confusion Matrix and Thresholding]]); Brier decomposition ([[Probabilistic Scoring Rules]]); conformal coverage ([[Conformal Prediction]]); Gaussian mechanism and DP-SGD ([[Differential Privacy]]); ring all-reduce cost ([[Distributed Training Communication]]); 6ND compute ([[Training Cost and Compute Estimation]]); roofline ([[Roofline Model]]).

## Links
Related: [[Formula Cheatsheet]], [[Paper Reading List]].
