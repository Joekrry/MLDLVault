---
tags: [numerics, randomness, reproducibility]
status: complete
---

# Pseudo-Random Numbers and Reproducibility

## Generators
Computers produce deterministic pseudo-random streams from a seed. Common generators: Mersenne Twister (period $2^{19937}-1$, not cryptographic), PCG, Philox/Threefry (counter-based, parallel-friendly; used on GPUs and in JAX). Samples from other distributions come from uniform bits via transforms ([[Sampling Methods]]).

## Seeding and streams
Same seed, same code, same hardware and libraries gives the same stream. Pitfalls:
- Parallel workers/processes sharing or copying one generator state produce **identical** or correlated streams (e.g. data-loader workers duplicating augmentations); derive independent streams with spawned seeds or counter-based generators (`SeedSequence`, JAX key splitting).
- Seeding with consecutive integers is fine for good modern generators but not for weak ones.
- Frameworks keep separate RNG states (Python, NumPy, CPU, each GPU); seed them all.

## Determinism versus randomness
Floating-point addition is non-associative, so parallel reductions and some GPU kernels (atomic adds in scatter/index_add, certain convolution algorithms, nondeterministic backward passes) give run-to-run differences even with fixed seeds ([[Floating Point Arithmetic]]). Deterministic modes (`torch.use_deterministic_algorithms`) trade speed for repeatability; results can still differ across hardware or library versions.

## Practice
Log seeds, library versions, hardware; report variance across several seeds rather than one ([[Reproducibility and Seed Variance]]); fix data-split seeds separately from model seeds; for debugging, run on one device with fixed order ([[Training Debugging Playbook]]).

## Pitfalls
Using `random` default global state implicitly; reseeding inside loops; cherry-picking a lucky seed; believing determinism removes sampling variance.

## Links
Related: [[Monte Carlo Estimation]], [[Training Loop Anatomy]].
