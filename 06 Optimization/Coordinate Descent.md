---
tags: [optimization, coordinate-descent]
status: complete
---

# Coordinate Descent

## Idea
Minimize over one coordinate (or block) at a time while holding the rest fixed: $x_i\leftarrow\arg\min_zf(x_1,\dots,z,\dots,x_n)$. Order is cyclic, random, or greedy (Gauss-Southwell: pick the largest gradient entry).

## Properties
- Each update is a one-dimensional problem, often closed form (for example, the Lasso update is soft-thresholding of a correlation).
- Randomized coordinate descent on smooth strongly convex $f$ converges linearly in expectation (Nesterov 2012), with rate depending on coordinate-wise smoothness constants $L_i$.
- Cheap per iteration: updating one coordinate of a linear model costs $O(\text{nnz of that column})$ with maintained residuals.
- Converges for convex objectives of the form smooth $+$ separable nonsmooth ($f(x)+\sum_ig_i(x_i)$); can fail on nonsmooth non-separable objectives, where coordinate minima are not optimal.

## Where used
Lasso and elastic net (glmnet; Friedman et al. 2010), SVM dual (LIBLINEAR), matrix factorization (alternating least squares is a block version), sparse and large-scale linear models. Not used for deep network training, where coordinates interact and gradients for all weights come from one backward pass.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Slow with correlated features | Strong coupling between coordinates | Feature correlation | Blocks, preconditioning |
| Stuck on nonsmooth non-separable $f$ | Coordinate-wise minima not stationary | Compare to full-gradient method | Other solver |
| Cyclic order poor | Order-dependent | Randomize | Random permutation each pass |

## References
- Nesterov (2012). Efficiency of coordinate descent methods on huge-scale optimization problems. SIAM J. Optim.
- Friedman, Hastie and Tibshirani (2010). Regularization paths for generalized linear models via coordinate descent. J. Stat. Softw.

## Links
Related: [[Proximal Methods and ISTA]], [[Gradient Descent]].
