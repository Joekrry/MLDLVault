---
tags: [moc]
---

# Mathematical Foundations

Linear algebra, calculus, probability, statistics, information theory and numerical computing: every tool the rest of the vault uses.

Progress: 62 of 62 notes written. `[x]` = written, `[ ]` = planned.

Back to [[Home]] | [[Master Plan]]

## Linear Algebra

- [x] [[Vectors and Vector Spaces]] - span, basis, dimension, subspaces, linear independence
- [x] [[Matrices and Linear Maps]] - matrices as operators, rank, null space, column space, rank-nullity
- [x] [[Norms and Inner Products]] - L0, L1, L2, Linf, Frobenius, spectral, nuclear norms; Cauchy-Schwarz; dual norms
- [x] [[Orthogonality and Projections]] - Gram-Schmidt, QR, least-squares projection, normal equations
- [x] [[Determinants and Inverses]] - invertibility, Moore-Penrose pseudo-inverse, Sherman-Morrison-Woodbury
- [x] [[Eigendecomposition]] - eigenvalues and eigenvectors, spectral theorem, power iteration, Rayleigh quotient
- [x] [[Singular Value Decomposition]] - derivation, Eckart-Young low-rank approximation, link to PCA
- [x] [[Positive Definite Matrices]] - PSD, Cholesky, Gram and covariance matrices, Schur complement
- [x] [[Matrix Calculus]] - gradients, Jacobians, Hessians, vector-by-matrix derivatives, trace tricks, common identities
- [x] [[Tensors and Einsum]] - contraction, broadcasting, einsum notation, batching semantics
- [x] [[Matrix Factorizations]] - LU, QR, Cholesky, NMF, CP and Tucker decompositions
- [x] [[Condition Number and Numerical Linear Algebra]] - conditioning, ill-posed systems, conjugate gradient
- [x] [[Random Matrices]] - Marchenko-Pastur, Wigner, spectra of weights and Hessians
- [x] [[Graph Linear Algebra]] - adjacency, Laplacian, spectral graph theory

## Calculus and Analysis

- [x] [[Limits Continuity and Differentiability]] - Lipschitz continuity, smoothness, subgradients
- [x] [[Multivariable Calculus]] - partial and directional derivatives, geometry of the gradient
- [x] [[Chain Rule and Computational Graphs]] - total derivatives, Jacobian products
- [x] [[Taylor Expansion]] - first and second order approximations, use in optimization theory
- [x] [[Integration and Change of Variables]] - Jacobian determinant, density transformation
- [x] [[Convex Sets and Functions]] - first and second order conditions, strong convexity, Jensen inequality
- [x] [[Constrained Optimization and Duality]] - Lagrangian, KKT conditions, strong duality, SVM dual
- [x] [[Calculus of Variations]] - functional derivatives, use in variational inference and EBMs
- [x] [[Differential Equations Basics]] - ODEs, Euler and Runge-Kutta, stability, link to Neural ODEs and diffusion

## Probability

- [x] [[Probability Axioms and Conditioning]] - sample spaces, conditional probability, independence, chain rule
- [x] [[Random Variables and Distributions]] - PMF, PDF, CDF, transformations of variables
- [x] [[Expectation Variance and Covariance]] - linearity, law of total variance, covariance matrices
- [x] [[Common Discrete Distributions]] - Bernoulli, Binomial, Categorical, Multinomial, Poisson, Geometric
- [x] [[Common Continuous Distributions]] - Gaussian, Laplace, Beta, Gamma, Dirichlet, Student-t, Uniform, Exponential
- [x] [[Multivariate Gaussian]] - marginals, conditionals, Mahalanobis distance, whitening
- [x] [[Exponential Family]] - sufficient statistics, natural parameters, log-partition function, conjugacy, GLM links
- [x] [[Bayes Theorem and Conjugate Priors]] - posterior, predictive distributions, Beta-Binomial, Gaussian-Gaussian
- [x] [[Law of Large Numbers and CLT]] - convergence modes, assumptions, rates
- [x] [[Concentration Inequalities]] - Markov, Chebyshev, Chernoff, Hoeffding, Bernstein, McDiarmid
- [x] [[Stochastic Processes]] - Markov chains, stationary distributions, random walks, Brownian motion
- [x] [[Sampling Methods]] - inverse CDF, rejection, importance sampling, reparameterization trick
- [x] [[Monte Carlo Estimation]] - variance reduction, control variates, score-function estimator
- [x] [[Copulas and Dependence]] - correlation versus dependence, rank correlation

## Statistics

- [x] [[Estimators Bias and Consistency]] - bias, variance, MSE, consistency, sufficiency
- [x] [[Maximum Likelihood Estimation]] - likelihood, equivalence with cross-entropy, asymptotics, failure modes
- [x] [[Maximum A Posteriori and Bayesian Inference]] - MAP, full posterior, credible intervals
- [x] [[Fisher Information and Cramer-Rao Bound]] - score, information matrix, efficiency
- [x] [[Hypothesis Testing and p-values]] - Type I and II errors, power, common misreadings
- [x] [[Confidence and Credible Intervals]] - frequentist versus Bayesian interpretation
- [x] [[Bootstrap and Resampling]] - nonparametric bootstrap, jackknife, permutation tests
- [x] [[Multiple Testing Corrections]] - Bonferroni, Holm, Benjamini-Hochberg
- [x] [[Statistical Power and Sample Size]] - effect size, power analysis
- [x] [[Regression Diagnostics]] - residual analysis, leverage, Cook distance, heteroscedasticity, VIF
- [x] [[Causal Inference Basics]] - confounding, Simpson paradox, do-calculus, propensity scores
- [x] [[Time Series Statistics]] - stationarity, autocorrelation, ARIMA

## Information Theory

- [x] [[Entropy and Cross-Entropy]] - definitions, properties, coding interpretation
- [x] [[KL Divergence]] - asymmetry, forward versus reverse KL, mode covering versus mode seeking
- [x] [[Mutual Information]] - definitions, estimation, data-processing inequality
- [x] [[f-Divergences and Jensen-Shannon]] - general family, link to GAN objectives
- [x] [[Wasserstein and Optimal Transport]] - Kantorovich duality, Sinkhorn, WGAN
- [x] [[Minimum Description Length and Compression]] - MDL principle, link to regularization
- [x] [[Information Bottleneck]] - objective, claims and critiques
- [x] [[Maximum Entropy Principle]] - derivation of exponential families

## Numerical Computing

- [x] [[Floating Point Arithmetic]] - FP32, FP16, BF16, FP8, machine epsilon, overflow and underflow
- [x] [[Numerical Stability Tricks]] - log-sum-exp, stable softmax, log1p, expm1, epsilon placement
- [x] [[Automatic Differentiation]] - forward and reverse mode, VJP and JVP, tapes
- [x] [[Complexity and FLOP Counting]] - big-O of layers, memory versus compute
- [x] [[Pseudo-Random Numbers and Reproducibility]] - seeding, determinism, non-deterministic kernels
