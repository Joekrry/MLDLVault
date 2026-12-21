---
tags: [moc]
---

# Classical Supervised ML

Linear and generalized linear models, kernel methods, SVMs, GPs, trees, bagging, boosting and other non-deep supervised methods.

Progress: 32 of 32 notes written. `[x]` = written, `[ ]` = planned.

Back to [[Home]] | [[Master Plan]]

## Linear Models

- [x] [[Linear Regression]] - OLS, normal equations, geometry, Gauss-Markov
- [x] [[Ridge Regression]] - closed form, SVD view, shrinkage, effective degrees of freedom
- [x] [[Lasso and Sparsity]] - L1 penalty, soft-thresholding, LARS, selection consistency
- [x] [[Elastic Net]] - grouped selection, correlated features
- [x] [[Regularization as MAP Estimation]] - Gaussian prior gives L2, Laplace prior gives L1, weight decay
- [x] [[Logistic Regression]] - derivation, convexity, separability, Newton and IRLS
- [x] [[Softmax Regression]] - multiclass likelihood, gradient
- [x] [[Generalized Linear Models]] - exponential-family link, canonical links
- [x] [[Perceptron]] - algorithm, convergence theorem
- [x] [[Polynomial Regression and Basis Expansion]] - features, conditioning, Runge phenomenon
- [x] [[Splines and GAMs]] - smoothing splines, additive models
- [x] [[Quantile and Robust Regression]] - pinball loss, Huber, RANSAC
- [x] [[Linear and Quadratic Discriminant Analysis]] - generative derivation, Fisher criterion
- [x] [[Naive Bayes]] - conditional independence, smoothing, variants

## Instance and Kernel Methods

- [x] [[k-Nearest Neighbors]] - distance metrics, curse of dimensionality, consistency
- [x] [[Kernel Trick and Mercer Theorem]] - RKHS, kernel construction, representer theorem
- [x] [[Support Vector Machines]] - hard and soft margin, hinge loss, dual, support vectors
- [x] [[Kernel Ridge Regression]] - dual form, link to GPs
- [x] [[Support Vector Regression]] - epsilon-insensitive loss
- [x] [[Gaussian Processes]] - priors over functions, kernels, marginal likelihood, scaling approximations
- [x] [[Radial Basis Function Networks]] - centers, widths, relation to kernels

## Trees and Ensembles

- [x] [[Decision Trees]] - CART, Gini, entropy, pruning, instability
- [x] [[Bagging and Variance Reduction]] - bootstrap aggregation, variance of averages with correlation
- [x] [[Random Forests]] - decorrelation, OOB error, feature importance caveats
- [x] [[AdaBoost]] - exponential loss, weight updates, margin view
- [x] [[Gradient Boosting]] - functional gradient descent, shrinkage, subsampling
- [x] [[XGBoost LightGBM CatBoost]] - second-order splits, histograms, ordered target encoding
- [x] [[Stacking and Blending]] - out-of-fold predictions, leakage risks
- [x] [[Ensemble Diversity Theory]] - ambiguity decomposition, correlation of errors

## Other Supervised Topics

- [x] [[Multiclass and Multilabel Strategies]] - one-vs-rest, one-vs-one, ECOC, label powerset
- [x] [[Structured Prediction]] - CRFs, structured SVM
- [x] [[Survival Analysis]] - censoring, Kaplan-Meier, Cox model
