---
tags: [learning-theory, overfitting, interpolation]
status: complete
---

# Benign Overfitting

## Definition
Benign overfitting: a predictor that fits (interpolates) noisy training data perfectly yet achieves near-optimal test risk (Bartlett, Long, Lugosi and Tsigler 2020).

## Linear regression analysis
For minimum-norm interpolation with Gaussian features and covariance $\Sigma$ with eigenvalues $\lambda_i$, the excess risk has a bias part (approximation of the signal in the top directions) and a variance part. Interpolation is benign when:
- **Effective ranks** are right: a few large eigenvalues carry the signal ("spikes"), and many small eigenvalues form a high-dimensional "tail" with effective rank much larger than $n$.
- The tail absorbs the label noise: noise is fit by spreading small weights across many low-variance directions, adding little variance to predictions.
Thus overparameterization in the right covariance structure acts as implicit regularization. With isotropic features, interpolation is not benign for fixed $p/n$ (variance does not vanish); benign cases need $p\gg n$ with slowly decaying spectra.

## Beyond linear
Results exist for kernels (ridgeless), random features, and some two-layer networks; for general deep networks the picture is empirical (networks fit random labels, [[Overparameterization and Lottery Ticket]], and still generalize on real data). Related regimes: tempered overfitting (test error grows with noise but remains bounded) versus catastrophic overfitting (low-dimensional or poorly structured data), per Mallinar et al. 2022.

## Pitfalls
Benign depends on data spectrum, noise level and metric (classification can be benign when regression is not); do not infer that fitting noise is always harmless: with noisy labels and small models near $p\approx n$, interpolation is harmful ([[Double Descent and Interpolation]]).

## Links
Related: [[Implicit Regularization]], [[Overfitting Playbook]].
