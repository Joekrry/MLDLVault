---
tags: [diagnostics, reproducibility, evaluation]
status: complete
---

# Reproducibility and Seed Variance

Two separate questions: can I rerun and get the same result (determinism), and how much does the result change across random seeds (variance)? Comparisons between methods are only meaningful relative to the second.

## Sources of randomness
Weight initialization, data order and shuffling, dropout and augmentation, data splits, nondeterministic GPU kernels (atomic adds, some convolution algorithms), and distributed-training reduction order.

## Determinism
- Fix seeds for Python, NumPy and the framework; seed data-loader workers.
- Enable deterministic algorithms where available (in PyTorch, `torch.use_deterministic_algorithms(True)`, with cuBLAS workspace configuration), accepting a speed cost. Results can still differ across hardware or library versions.
- Bitwise reproducibility is for debugging ([[Training Debugging Playbook]], [[NaN and Inf Losses]]); it does not remove variance.

## Measuring seed variance
Train $n$ runs that differ only in seed (typically 3 to 10; more when effects are small) and report the mean and spread. For a metric with per-seed values $x_1,\dots,x_n$:
$$\bar x=\frac1n\sum_i x_i,\qquad s^2=\frac1{n-1}\sum_i(x_i-\bar x)^2,\qquad \text{SE}=\frac{s}{\sqrt n}.$$
A confidence interval uses $\bar x\pm t_{n-1,\,0.975}\,\text{SE}$. Standard deviation describes run-to-run spread; standard error describes uncertainty in the mean. State which is reported.

## Comparing two methods
- Differences smaller than the seed spread are not evidence of improvement. Use paired comparisons (same seeds or same splits) and a suitable test, or a bootstrap over seeds and test examples; see [[Statistical Comparison of Models]].
- Separate seed variance from test-set sampling variance; both contribute.
- Tune hyperparameters with the same budget for each method, and avoid picking the best seed after seeing test results ([[Hyperparameter Sensitivity Analysis]]).
- Reinforcement learning is often especially seed-sensitive (Henderson et al. 2018); see [[RL Failure Modes and Debugging]].

## Pitfalls
- Reporting the best of $k$ seeds is biased upward.
- Few seeds give wide uncertainty: with $n=3$, $t_{2,0.975}\approx4.30$.

## References
- Henderson et al. (2018). Deep Reinforcement Learning that Matters. AAAI.
- Bouthillier et al. (2021). Accounting for Variance in Machine Learning Benchmarks. MLSys.

## Links
Related: [[Ablation Studies]], [[When Metrics Disagree]].
